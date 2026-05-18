# API Spec

## Status

Prototype / MVP

This API spec is a planning document. Endpoints should be treated as proposed until code and tests are added.

## API Principles

- Validate every request with structured schemas.
- Return JSON responses with clear error messages.
- Require authentication before handling protected business data.
- Avoid logging personally identifiable information.
- Include explanation factors for AI-generated scores, recommendations, or risk outputs.

## Proposed Endpoint

`POST /v1/conversations/message`

### Example Request

```json
{"conversation_id":"demo","message":"How much does this service cost?"}
```

### Example Response

```json
{"reply":"Here is the general pricing information.","lead_capture_suggested":true}
```

## Error Format

```json
{"error":"validation_error","message":"Describe the missing or invalid field","request_id":"demo-request-id"}
```

## Security Requirements

- Add authentication before customer use.
- Keep API keys and provider credentials server-side.
- Rate limit public or webhook-facing endpoints.
- Document data retention and logging behavior before production use.
