# API documentation: <service or endpoint group>

- **Date:** YYYY-MM-DD
- **Verified against:** <commit SHA or "generated from source">
- **Base URL:** <e.g., https://api.example.com/v1>
- **Auth:** <Bearer token / API key / mTLS / none>

## Overview
What this API provides, who it's for, and key capabilities.

## Authentication
- **Scheme:** <Bearer / Basic / API Key / OAuth2>
- **Header / Parameter:** <Authorization: Bearer <token> / X-API-Key>
- **Token acquisition:** <login endpoint, portal, service account>
- **Scopes / permissions:** <required for each endpoint group>

## Rate limits
- **Requests per window:** <e.g., 1000 req / 60s>
- **Headers:** <X-RateLimit-Limit, X-RateLimit-Remaining, Retry-After>
- **Exceeding limit:** <429 response, backoff guidance>

## Error format
```json
{
  "error": {
    "code": "string",
    "message": "human-readable",
    "details": {}
  }
}
```
Common codes: 400, 401, 403, 404, 409, 422, 429, 500, 503.

## Endpoints

### <METHOD> /path/{param}
**Summary:** One-line description.

**Path parameters:**
- `param` (string, required) — description.

**Query parameters:**
- `filter` (string, optional) — description, default.

**Request body:**
```json
{
  "field": "type — description"
}
```

**Response (200):**
```json
{
  "field": "type — description"
}
```

**Errors:** 400, 401, 404.

**Example:**
```bash
curl -X POST "https://api.example.com/v1/path/123" \
  -H "Authorization: Bearer <token>" \
  -d '{"field": "value"}'
```

## Webhooks / Events
Event types, payload schema, delivery guarantees, retry policy, verification.

## SDKs / Client libraries
Links to generated or maintained clients per language.

## Changelog
- YYYY-MM-DD: <version> — <what changed>
