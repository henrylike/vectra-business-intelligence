# OpenBot Runtime Contract

This document is an implementation contract, not a claim about any specific OpenBot release. Map these requirements to the actual tools and conventions available in the deployed runtime.

## Required capabilities

| Capability | Priority | Purpose |
|---|---|---|
| Web search | Required for automated research | Discover candidate sources |
| Page open/read | Required for verification | Inspect primary sources |
| File write | Strongly recommended | Produce Markdown/JSON/manifests |
| Persistent storage | Strongly recommended | Preserve cases, versions, evidence |
| Image inspection | Recommended | Analyze visible brand assets |
| Date/time | Recommended | Timestamp observations |
| Business/maps lookup | Recommended | Validate local business presence |
| Queue/scheduler | Optional | Background jobs and retries |
| Chatwoot connector | Integration phase | Receive lead and return handoff |

## Suggested input event

```json
{
  "event": "lead.created",
  "event_id": "evt_123",
  "lead_id": "lead_123",
  "contact": {
    "name": "Contact display name",
    "phone": "+55XXXXXXXXXXX"
  },
  "business_hints": {
    "city": "Porto Alegre",
    "state": "RS",
    "instagram_url": null,
    "website_url": null,
    "maps_url": null
  },
  "sales_notes": null,
  "research_depth": "standard"
}
```

## Suggested output event

```json
{
  "event": "business_intelligence.completed",
  "event_id": "evt_123",
  "lead_id": "lead_123",
  "research_case_id": "case_123",
  "status": "DOSSIER_READY",
  "identity_status": "confirmed",
  "artifacts": {
    "markdown": "storage-reference",
    "json": "storage-reference",
    "asset_manifest": "storage-reference"
  },
  "handoff": {
    "sales_summary": "Short summary in Brazilian Portuguese",
    "next_skill": "brand-intelligence",
    "open_questions": []
  }
}
```

## Runtime requirements
- Use an idempotency key based on event ID or lead ID + research version.
- Persist run state and evidence outside volatile chat memory.
- Separate research, storage, and outbound messaging.
- Prevent duplicate processing when the same Chatwoot event arrives through multiple paths.
- Do not send prospect messages from this Skill.
- Retry transient failures with a bounded retry policy and backoff.
- Log tool failures and source access limitations.
- Keep API keys and tokens in secure runtime configuration, never in Skill files.
- Redact full phone numbers and personal details from routine logs.

## Suggested states
`RECEIVED` → `IDENTITY_RESOLUTION` → `RESEARCHING` → `ANALYZING` → `QA` → `DOSSIER_READY`

Alternative terminal states:
`NEEDS_CLIENT_CONFIRMATION`, `PARTIAL_IDENTITY_REVIEW`, `RESEARCH_BLOCKED`, `FAILED_RETRYABLE`.

## Implementation sequence
1. Confirm the exact OpenBot Skill loading format and directory conventions.
2. Inventory actual tools and their schemas.
3. Map tools to capabilities above.
4. Convert event examples into the runtime's actual input/output schemas.
5. Validate storage and idempotency.
6. Test ambiguous identity, inaccessible sources, tool failure, and duplicate events.
7. Only then connect production Chatwoot/Evolution API flows.

Do not invent tool names, APIs, configuration keys, or folder paths.
