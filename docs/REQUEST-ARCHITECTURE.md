# HTTP request architecture

**Status:** Source-reviewed architecture; local examples are synthetic and require a compatible server.
**Scope:** TV local HTTP request handling, its provider adapter, and the separate Android embedded-server design.

The local API is an adapter boundary. A client submits a small, stable local request; the server validates it, calls the selected provider implementation, normalizes provider-specific payloads and serializes JSON. Provider credentials and upstream request details remain on the server.

```mermaid
flowchart LR
    C[Android / TV / web client] -->|GET local route| H[Node HTTP server]
    H --> V[Route validation]
    V --> K[Bounded response cache]
    K --> R[Provider router]
    R --> F[Fixture adapter]
    R --> P[Authorized provider adapter]
    P -->|GET or POST as required| U[External provider]
    F --> N[Normalized local model]
    P --> N
    N --> J[JSON serialization]
    J --> C
```

## Request lifecycle

The TV `server.js` parses the URL, applies CORS headers, handles `OPTIONS`, accepts `GET` and `HEAD`, applies an API rate limit, extracts query parameters and invokes `routes/api.js`. The route module validates and bounds inputs before calling `providers.active()`. Successful route results are cached in a bounded in-memory `Map`; errors are returned through a structured JSON envelope. `sendJson` serializes with `JSON.stringify`, sets a JSON content type and prevents caching of HTTP errors.

The local API is GET-based. For example:

```http
GET /api/search?q=Sample%20Series&page=1&pageSize=20 HTTP/1.1
Host: 127.0.0.1:8787
Accept: application/json
```

The Android request path is a separate implementation. `LocalMovieBoxServer.routeRequest` parses its local request and query/body, while `MovieBoxApi` defines Retrofit calls and request interceptors. Android's local routes and response envelopes are not guaranteed to match the TV API exactly.

## GET versus upstream POST

Local `GET /api/search` accepts `q`, `page` and `pageSize`. The TV adapter translates that request into a provider search POST with a JSON body containing `keyword`, `page` and `pageSize`. The provider adapter also attaches the expected host parameter and server-side authorization. This method/body distinction is the core of Search V2; clients should not imitate the provider call.

Android's `LocalMovieBoxServer` likewise posts the normalized search body upstream. The Android Retrofit interface exposes provider-shaped definitions, and the interceptor may rewrite transport details. Treat the embedded Android server and TV backend as independent clients of the source contract, not as interchangeable local APIs.

## Validation and serialization

The TV router uses the following source-reviewed rules:

| Input | Handling |
| --- | --- |
| `id`, `resourceId`, `audioSubjectId` | 1–64 ASCII letters, digits, `_`, `.`, `:`, or `-`; malformed values return `bad_id`. |
| `q` | Control characters replaced with spaces, trimmed and limited to 80 characters; empty result returns `bad_query`. |
| `page` | Integer parsed and clamped by route (home 1–500; search 1–200). |
| `pageSize` | Defaults to 20 and is clamped to 1–40. |
| `type` | `all`, `movies` or `series`. |
| `quality` | Optional, up to 24 characters from a restricted printable set. |
| `ott`, `lang`, channel filters | Bounded and/or checked against configured options as documented in [`API-REFERENCE.md`](API-REFERENCE.md). |

The TV route returns provider objects after normalization; it does not expose raw upstream payloads as the stable response. Missing optional fields may remain `null`, empty arrays or absent fields depending on the operation. Clients should tolerate absent optional metadata and unknown future fields.

```json
{
  "items": [],
  "page": 1,
  "hasMore": false,
  "total": 0,
  "provider": "fixture",
  "fixture": true
}
```

This is a synthetic local search response, not an external provider payload.

## Timeouts, retries, errors and cache

The TV configuration sets provider request timeout to 12 seconds. The provider adapter permits one retry for read operations and sets playback requests to no-retry because media references may expire quickly. Local rate limiting is 90 API requests per IP per 60 seconds and sends `Retry-After` when exceeded. The general successful response cache uses a 120-second TTL and 160-entry bound. Playback cache keys include a 15-second time bucket but use the shared TTL; that bucket is not a guaranteed 15-second expiry. Media proxy entries use their own lifecycle.

Do not convert provider errors into empty successful result arrays. The router and provider preserve configuration, authorization, timeout, malformed JSON, rate-limit and missing-resource failures as errors. See [`ERROR-CODES.md`](ERROR-CODES.md) for exact observed codes and retry guidance.

## Android and TV differences

| Concern | Android reference | TV backend reference |
| --- | --- | --- |
| Local listener | Embedded server in `LocalMovieBoxServer.kt`; documented default port 3000 | Node `http` server; configured default port 8787 |
| Local contract | Android-specific routes and payload wrappers, including `code`/`data` in some responses | `/api/*` routes, mostly normalized top-level JSON |
| Search upstream | Local server posts JSON search fields; `MovieBoxApi.kt` and its interceptors shape network requests | Stable local GET is translated to provider POST in `providers/moviebox.js` |
| Timeout/cache | Android uses separate clients for API and long-lived media transfer; policies differ by call | Provider timeout, API cache and rate limit are configured in Node modules |
| Playback | Android client has Media3-specific behavior and a local playback bridge | TV API returns stream metadata and provides a registered media proxy |

## Error handling and limitations

Local invalid requests generally produce HTTP 400, missing resources HTTP 404, provider readiness errors HTTP 503, and transient upstream failures HTTP 502. Unsupported HTTP methods produce 405. Android routes often use a `{code,message}` envelope; the TV router uses `{error:{code,message}}`. Do not assume one shared error schema across platforms.

**Verified:** TV GET route validation, provider translation, JSON serialization, caching and error mapping; Android's separate embedded server and network adapter.
**Proposed:** A shared client SDK, unified error envelope and explicit provider-operation timeout/circuit-breaker policy.

Regression cases: encoded and Unicode queries; empty or oversized query; invalid IDs; GET route translated to upstream POST; fixture/live provider selection; timeout and rate-limit mapping; no silent empty-success fallback; correct JSON content type; media Range requests; and proof that credentials never reach the client.

## Source references

- [TV `server.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/server.js) — HTTP methods, rate limiting, CORS, JSON output and lifecycle.
- [TV `routes/api.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js) — validation, routes, cache and normalized errors.
- [TV `providers/moviebox.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) — provider calls, timeouts, retry policy and normalizers.
- [TV `providers/fixture.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/fixture.js) — local deterministic adapter.
- [Android `LocalMovieBoxServer.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/LocalMovieBoxServer.kt) and [Android `MovieBoxApi.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/MovieBoxApi.kt).
