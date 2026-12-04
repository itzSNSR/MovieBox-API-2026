# Error codes and retry policy

**Status:** Codes and HTTP mappings below were checked against the TV router/provider/server source. Android has a separate local error envelope.
**Scope:** Existing TV local API failures, upstream mappings and proposed normalized codes.

The TV API responds to JSON route errors using `{ "error": { "code": "...", "message": "..." } }`. The local API may also return plain-text errors for static/media routes. Do not treat all failures as empty search results or empty episode lists.

## Existing source-observed errors

| Code | HTTP | Meaning and typical source |
| --- | ---: | --- |
| `bad_id` | 400 | ID is missing or does not match the permitted local syntax. |
| `bad_type` | 400 | Home type is not `all`, `movies` or `series`. |
| `bad_ott` | 400 | OTT filter is not configured. |
| `bad_quality` | 400 | Quality label fails local syntax validation. |
| `bad_query` | 400 | Search query is empty after sanitization. |
| `bad_audio` | 400 | Audio subject ID is not in this title's available audio choices. |
| `not_found` | 404 | Unknown route/title/series/season/channel or unavailable playback metadata. |
| `episodes_unavailable` | 404 | Adapter has no season or episode data for the title. |
| `no_stream` | 404 | No usable stream metadata was available. |
| `method_not_allowed` | 405 | Local API only accepts GET/HEAD (OPTIONS is handled separately). |
| `provider_not_configured` | 503 | Required provider configuration is missing/invalid. Error may include missing variable names, not values. |
| `provider_token_required` | 502 | Provider requires a session token for this operation. |
| `provider_session_unavailable` | 502 | Visitor session could not be obtained or is disabled. |
| `provider_unauthorized` | 502 | Provider rejected authentication or access. |
| `provider_rate_limited` | 503 | Upstream provider returned a rate-limit response. |
| `upstream_timeout` | 502 | Provider request exceeded its timeout. |
| `upstream_bad_json` | 502 | Provider response could not be parsed as JSON. |
| `upstream_error` | 502 | Other upstream transport/status failure. |
| `empty_catalogue` | 502 | Home adapter could not form catalog sections. |
| `rate_limited` | 429 | Local per-IP API rate limit; `Retry-After` is returned. |
| `server_error` | 500 | Unclassified server-side failure when no specific code exists. |

The route can return 404 `not_found` for an unknown `/api/...` endpoint. `/api/media/{token}` is different: expired/unknown tokens return plain-text 404, and media upstream failure returns plain-text 502. Android's local search and episode routes often return `{code,message}` rather than the TV error envelope; its search provider failure currently maps to 502 with a generic message.

## Empty results versus errors

A successful search with no matches is HTTP 200 and has `items: []`, `hasMore: false`, `total: 0`. An invalid blank query is `bad_query` (400). A timeout, authentication failure, rate limit or malformed response must remain a failure, not a successful empty result. Similarly, missing season metadata is not the same as a successful response with a confirmed empty episode list.

## Recommended retry behavior

| Failure | Client action |
| --- | --- |
| 400 validation errors | Do not retry; correct the request. |
| 404 missing title/episode/stream | Do not repeat unchanged request; refresh catalog/details if identity may be stale. |
| 401/403 or provider authorization/session errors | Do not loop; follow authorized reauthentication/configuration. TV adapter maps provider auth status to local 502. |
| `rate_limited` 429 | Honor `Retry-After`; use bounded jittered backoff and reduce request rate. |
| Provider `provider_rate_limited` 503 | Wait with bounded backoff; avoid synchronized client retries. |
| `upstream_timeout`/`upstream_error` 502 | One bounded retry may be appropriate for idempotent reads; playback should request fresh metadata rather than replaying an expired reference. |
| `upstream_bad_json` | Do not immediately retry in a tight loop; record sanitized diagnostics. |
| `provider_not_configured` 503 | Do not retry until deployment configuration changes. |
| local 500 | Retry sparingly only if operation is idempotent; log request correlation data without secrets. |

The TV adapter source allows one retry for reads and explicitly disables retries for playback. This is existing server behavior, not a client retry mandate.

## Proposed normalized codes (not implemented)

A cross-platform client may translate platform-specific envelopes into application-level categories such as `INVALID_REQUEST`, `NOT_FOUND`, `AUTH_REQUIRED`, `RATE_LIMITED`, `UPSTREAM_TIMEOUT`, `UPSTREAM_UNAVAILABLE`, `PLAYBACK_EXPIRED`, `UPDATE_REQUIRED` and `UNKNOWN`. These names and mappings are **proposals**, not existing local TV codes or confirmed upstream error fields. Version-update Boolean semantics remain unverified; do not add a claimed code based on an assumed flag.

## Regression cases

Test each status/code pair above against fixture/mocked inputs; ensure no credentials, token values, private media URLs or stack traces appear in client messages; preserve `Retry-After`; distinguish empty search from a failed search; ensure JSON error content type for API routes; and test media-route plain-text failures separately.

## Source references

- [TV `routes/api.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js) — validation and route errors.
- [TV `server.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/server.js) — method errors, rate limit, error envelope and status.
- [TV `providers/moviebox.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) — upstream status/timeout mappings and playback failures.
- [TV `movieboxSession.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/auth/movieboxSession.js) — session errors.
- [Android `LocalMovieBoxServer.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/LocalMovieBoxServer.kt) — Android-specific status/envelope handling.
- [TV contract tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/contract.test.js) and [provider integration tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/provider.integration.test.js).
