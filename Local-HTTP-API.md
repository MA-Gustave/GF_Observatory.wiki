# Local read-only HTTP API

**Base:** `http://127.0.0.1:8765/api/v1` by default. All implemented routes are **GET**; all mutating HTTP methods return `405 OBS_READ_ONLY_API`.

| Endpoint | Notes |
|---|---|
| `/health/live` | Process liveness. |
| `/health/ready` | Local state-storage readiness and read-only policy. |
| `/status?batch_id=...` | Selected batch or latest technical overview. |
| `/batches` | Immutable import metadata (not raw operator ZIP locations). |
| `/languages?batch_id=...` | Selected language summaries. |
| `/scenarios?language=Fre&batch_id=...` | Normalized local scenario texts and source statuses. |
| `/matrix?language=Fre&batch_id=...` | Canonical evidence gaps, fourteen signal cells. |
| `/trends?language=Fre` | Technical-only candidate-count changes. |
| `/report` | Stored read-model projection. |
| `/diagnostics` | Sanitized ingestion attempts. |

`batch_id` and `language` are the only supported query parameters. Do not use old planned admin routes; they are not present in rc1.

## Envelope

Success:

```json
{
  "data": {"status": "PILOT_EVIDENCE_ONLY"},
  "meta": {
    "request_id": "req_example",
    "contract_version": "1.0",
    "generated_at": "2026-11-05T00:00:00Z"
  }
}
```

Error:

```json
{
  "error": {
    "code": "OBS_LANGUAGE_OUT_OF_SCOPE",
    "message": "Language outside core-14 policy",
    "request_id": "req_example",
    "details": {}
  }
}
```

These are **illustrative envelope shapes**, not actual responses from the user's machine. Error codes and returned objects vary by route.

## Browser access

- `/` or `/index.html` — local dashboard.
- `/app.js` and `/style.css` — local static assets.

The implementation requires an exact `Host: 127.0.0.1:<port>` header, binds only to `127.0.0.1`, disables response caching, and adds basic CSP/Referrer-Policy/nosniff protections. The local scenarios endpoint **can reveal candidate text** to other software running on the same machine; do not forward the port or place a reverse proxy in front of it.

**Do not put a public site on this API.** Use the separate four-file static export described at [[Static Status Export|Static-Status-Export]].
