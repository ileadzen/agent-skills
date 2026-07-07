---
name: leadzen-events-integration
description: Use when integrating an application (e.g. Helix) with LeadZen as an event producer — sending shipping updates, payment failures, purchases, or any custom event to LeadZen's Public Events API webhook (POST /webhooks/events), or wiring a system's events to trigger LeadZen campaigns, calls, or automations.
---

# LeadZen Events Integration (Producer)

## Overview

LeadZen behaves like an ESP (email/marketing-automation) platform: your system emits **generic, primitive facts** about a lead — a shipment moved, a payment failed, a purchase happened — to a single webhook, and LeadZen owns the "reason to react" (trigger a call, an SMS, a campaign, cancel scheduled calls, complete a goal…) through per-company configuration. As a producer your only job is to `POST` well-formed events. LeadZen decides what they mean.

**Core principle: report facts, don't interpret them.** Emit `shipping.updated` with a `status`, never a `shipping.delayed` event — "delayed" is a reaction LeadZen derives, not something you decide.

## When to Use

- Adding code that notifies LeadZen when something happens in your app (order shipped, payment failed, subscription purchased, case updated…).
- Wiring a system like Helix as an event source for LeadZen retention/campaign flows.
- You need the exact request shape, event names, auth, idempotency, or error handling for `POST /webhooks/events`.

**Not for:** receiving events *from* LeadZen (outbound webhooks), or creating leads (that is `POST /webhooks/leads`).

## Endpoint & Authentication

```
POST https://<leadzen-host>/webhooks/events?token={company_token}
Content-Type: application/json
```

- `token` (query parameter, **required**) — your company's event token. Missing/invalid → `401`.
- Ask LeadZen for: the host, your `token`, and **which event names are enabled for your company** (an event that is not configured/active returns `404`).

## The Event Envelope

| Field | Required | Meaning |
|-------|----------|---------|
| `event` | ✅ | Dot-notation `domain.action` name, e.g. `shipping.updated`. |
| `lead` | ✅ | Object with **at least one** of `lead_id`, `external_id`, `phone`, `email`. |
| `data` | ➖ | Event-specific fields, nested. |
| `external_event_id` | ➖ (recommended) | Your unique id for this event — used for idempotency. Aliases: `id`, `idempotency_key`. |
| `source` | ➖ | Name of the emitting system, e.g. `"helix"`. |
| `occurred_at` | ➖ | ISO-8601 timestamp of when it happened at the source. |
| `version` | ➖ | Contract version string; treated as `"1"` if omitted. |
| `metadata` | ➖ | Arbitrary extra key/values, separate from `data`. |

**Lead resolution priority:** `lead_id` > `external_id` > `phone` > `email` (first match wins, scoped to your company). **No lead is auto-created** — if none of the identifiers match an existing lead, the event fails with `422`. Create leads first via `POST /webhooks/leads` if needed.

### Canonical request

```bash
curl -X POST "https://<leadzen-host>/webhooks/events?token=$LEADZEN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "event": "shipping.updated",
    "external_event_id": "helix_evt_01J...",
    "source": "helix",
    "occurred_at": "2026-07-07T18:00:00Z",
    "lead": { "phone": "+14155551234" },
    "data": { "order_id": "ORD-123", "status": "in_transit", "carrier": "USPS" }
  }'
```

### Success response (`200 OK`)

```json
{
  "success": true,
  "message": "Event processed successfully",
  "data": {
    "event_log_id": 12345,
    "lead_id": "lead_01JE8Z9K2X3Y4Z5",
    "status": "processed_success",
    "actions_executed": [ { "action_type": "update_lead_fields", "result": "success" } ]
  }
}
```

`actions_executed` appears only when the event has at least one configured action.

## Idempotency (do this)

Always send `external_event_id`. A duplicate — same `external_event_id` + same event + same company — returns `200` **without re-running actions**:

```json
{ "success": true, "message": "Duplicate event - already processed",
  "data": { "event_log_id": 12345, "status": "processed_success", "processed_at": "..." } }
```

Without it, your retries double-fire actions (a second call or SMS). Derive a **stable** id from the event itself (e.g. `shipment_{order_id}_{status}`), not a random one per attempt.

## Events you can emit (inbound)

Each must be enabled per-company by LeadZen.

### `payment.failed` — contract enforced (missing fields → `422`)

| `data` field | Required | Type |
|------|----------|------|
| `amount_cents` | ✅ | integer ≥ 0 |
| `failure_reason` | ✅ | string (`insufficient_funds`, `card_declined`, `expired_card`…) |
| `checkout_url` | ✅ | URL to the payment retry page |

### `shipping.updated` — generic (no required fields)

Recommended `data`: `order_id`, `status` (`label_created` | `in_transit` | `out_for_delivery` | `delivered` | `exception`), `carrier`, `tracking_number`, `tracking_url`, `estimated_delivery_at`. Emit the raw status; LeadZen derives "delayed".

### `purchase.completed` — generic

Signals a purchase for goal/follow-up matching. To record revenue/order details for attribution, use the dedicated `POST /webhooks/purchases` endpoint instead.

**Custom events:** any `domain.action` name LeadZen has configured for your company works — put its fields under `data`.

## Errors

| Status | Meaning |
|--------|---------|
| `401` | Bad/missing `token`. |
| `404` | Event name not configured/active for your company (coordinate with LeadZen; usually a safe no-op, not a failure). |
| `422` | Missing `event`; no lead identifier; an enforced-contract field missing; or no lead matched. Body has `message` (+ `errors` per field). |
| `200` (duplicate) | Idempotent replay — already processed. |
| `500` | Unexpected — safe to retry. |

## A minimal producer (TypeScript)

```ts
export async function emitLeadZenEvent(input: {
  event: string;
  lead: { lead_id?: string; external_id?: string; phone?: string; email?: string };
  data?: Record<string, unknown>;
  externalEventId?: string; // stable idempotency key — highly recommended
  source?: string;
  occurredAt?: string;
}): Promise<void> {
  const url = `${process.env.LEADZEN_HOST}/webhooks/events?token=${process.env.LEADZEN_TOKEN}`;
  const res = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      event: input.event,
      external_event_id: input.externalEventId,
      source: input.source ?? "helix",
      occurred_at: input.occurredAt ?? new Date().toISOString(),
      lead: input.lead,
      data: input.data ?? {},
    }),
  });
  if (res.status === 200) return;        // processed, or idempotent replay
  if (res.status === 404) return;        // event not enabled for this company — safe no-op
  if (res.status >= 500) throw new Error(`LeadZen ${res.status} — retry`);
  throw new Error(`LeadZen rejected event (${res.status}): ${await res.text()}`); // 401/422 → fix request
}
```

## Common Mistakes

- **Interpreting instead of reporting.** Send `shipping.updated` + `status`, not `shipping.delayed`. The delay/first-time/etc. logic lives in LeadZen.
- **Omitting `external_event_id`** → retries double-fire actions. Send a stable id.
- **Random idempotency id per retry** → defeats dedup. Derive it from the event (`shipment_{order_id}_{status}`).
- **Assuming lead creation.** No match → `422`. Create the lead via `/webhooks/leads` first if needed.
- **Treating `404` as a hard failure.** It usually means the event isn't enabled for that company — coordinate with LeadZen; don't crash your flow.
- **Event-specific fields at the top level.** Use `data{}`. (Top-level flat still works for legacy senders, but new integrations should nest.)

## Backward Compatibility

Legacy formats still work: flat `event_type` + top-level fields; `event` + nested `lead{}` with top-level fields; snake_case name aliases (`failed_payment` → `payment.failed`, `first_purchase` → `purchase.completed`). New integrations should use the canonical envelope above.
