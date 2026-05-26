# Webhook Events

Suggested webhook event model for Substack to LinkedIn API.

| Event | When it fires |
|---|---|
| `substack.source_imported` | A substack source_imported transition occurs. |
| `linkedin.post_adapted` | A linkedin post_adapted transition occurs. |
| `linkedin.post_scheduled` | A linkedin post_scheduled transition occurs. |
| `linkedin.post_published` | A linkedin post_published transition occurs. |

## Example Payload

```json
{
  "id": "evt_01HZXNEWSLETTER",
  "type": "substack.source_imported",
  "created_at": "2026-05-26T14:00:00Z",
  "data": {
    "source_id": "src_123",
    "schedule_id": "sch_456",
    "platform": "linkedin",
    "status": "queued",
    "narrareach_url": "https://www.narrareach.com/features/automate-substack-to-linkedin"
  }
}
```

## Delivery Rules

- Sign payloads with an HMAC secret.
- Retry non-2xx responses with exponential backoff.
- Include event IDs so consumers can deduplicate.
- Keep platform error details out of public user-facing messages.
