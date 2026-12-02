# Authentication and authorized sessions

**Status:** Source-reviewed architecture; no live provider credentials or access are supplied here.
**Scope:** Authentication responsibilities in the CineVault TV reference backend and their relationship to the Android client.

The TV backend keeps provider authentication on the server side. Local clients call the backend's catalog API; they do not receive the provider application key, account token, visitor token, signing material or provider session cookie. This guide describes the observed responsibilities and safe test boundary, not a way to bypass provider access controls.

```mermaid
sequenceDiagram
    participant C as Local client
    participant A as TV API / adapter
    participant S as Session manager
    participant P as Authorized provider
    C->>A: GET local catalog or playback route
    A->>S: Request usable session when required
    alt cached session valid
        S-->>A: Existing in-memory session
    else no usable session
        S->>P: Authorized visitor-session request
        P-->>S: Session response
        S-->>A: Session retained in memory
    end
    A->>P: Provider request with server-side auth
    P-->>A: Provider response
    A-->>C: Normalized JSON; no session credential
```

## Responsibilities and lifecycle

| Module | Observed responsibility |
| --- | --- |
| [`loadEnv.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/loadEnv.js) | Loads a private environment file only for keys absent from the process environment; does not print values. |
| [`config.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js) | Reads server, provider, session and signing configuration. |
| [`movieboxSigner.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/auth/movieboxSigner.js) | Creates the server-side authenticated request headers from configured credentials. Details intentionally omitted. |
| [`movieboxSession.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/auth/movieboxSession.js) | Obtains and caches a visitor session, manages expiry and optional account-token preference, and exposes secret-free state. |
| [`moviebox.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) | Calls the authentication modules and maps provider failures into local errors. |
| [`providers/index.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/index.js) | Selects the configured provider; fixture mode is explicit and is not an implicit fallback. |

The source comments and implementation show that catalog calls can operate without a visitor session, while title details, seasons, captions and playback may require one. A usable account token is preferred when configured; a rejected account token is not retried indefinitely. When guest login is enabled, the server obtains a visitor session and retains it in memory. Concurrent session requests share an in-flight login. The cached token is refreshed before its known expiry; if expiry cannot be read, the module uses a bounded fallback lifetime. Tokens are neither persisted to disk nor returned to the local client.

The optional provider cookie is also retained in the backend process. The TV response's `meta` and `health` routes report configuration state without returning the credential itself. Neither a successful health response nor a `configured: true` field guarantees that a specific account is authorized for a title.

## Configuration

Variable names below are verified in the reference `config.js` and `backend/.env.example`. They are configuration names, not values to copy from another user's deployment.

| Variable | Role |
| --- | --- |
| `CVTV_PROVIDER` | Select `fixture` for deterministic local tests or the configured external adapter. |
| `MOVIEBOX_BASE_URL` | Provider service origin. |
| `MOVIEBOX_APP_KEY` | Private provider-issued application credential; required for the configured external adapter. Keep it in a secret manager or protected runtime environment. |
| `MOVIEBOX_SIGNING_ENABLED`, `MOVIEBOX_SIGNING_SCHEME`, `MOVIEBOX_SIGNATURE_VERSION`, `MOVIEBOX_APP_KEY_ENCODING` | Select the server-side signing configuration supported by the adapter. Do not disable authentication against a live provider. |
| `MOVIEBOX_GUEST_LOGIN`, `MOVIEBOX_AUTH_BASE_URL`, `MOVIEBOX_AUTH_HOST` | Control the optional visitor-session lifecycle. |
| `MOVIEBOX_USER_TOKEN` | Optional private account token for authorized account-specific access. |
| `MOVIEBOX_SESSION` | Optional provider session cookie where authorized configuration requires it. |
| `MOVIEBOX_DEVICE_ID`, `MOVIEBOX_GAID`, `MOVIEBOX_APP_ID`, `MOVIEBOX_OFFICIAL_VERSION`, `MOVIEBOX_OFFICIAL_VERSION_CODE`, `MOVIEBOX_OS_VERSION`, `MOVIEBOX_API_SP_CODE`, `MOVIEBOX_REGION`, `MOVIEBOX_HOST`, `MOVIEBOX_SP_CODE`, `MOVIEBOX_VERSION`, `MOVIEBOX_REFERER` | Provider client-profile configuration. Do not log or publish actual deployment identifiers or values. |

See [`ENVIRONMENT.md`](ENVIRONMENT.md) for parsing, defaults and precedence. The names and defaults do not certify a current provider version or authorize access.

## Errors and safe handling

The adapter distinguishes missing configuration (`provider_not_configured`, HTTP 503), session acquisition failure (`provider_session_unavailable`, HTTP 502), a required session (`provider_token_required`, HTTP 502), and rejected authorization (`provider_unauthorized`, HTTP 502). These are local TV-backend mappings, not claims about the upstream provider's stable public error contract. A provider rate limit is reported separately as `provider_rate_limited`.

Do not:

- put an application key, account token, visitor token or cookie in an Android/TV/web bundle;
- log authorization headers, signing inputs, raw cookies or full private environment files;
- return credentials through `/api/meta`, `/api/health`, errors or diagnostic endpoints;
- disable authentication or substitute fixture credentials against a live provider.

Return a clear error and stop automatic retries for invalid credentials or authorization denial. Rotate credentials through the authorized provider workflow if exposed.

## Local mock tests

The reference tests use a local mock provider and test-only fixture configuration. They do not require a live account and do not establish current upstream compatibility. From the TV reference repository, run:

```bash
node --test backend/test/auth.test.js backend/test/contract.test.js backend/test/provider.integration.test.js
```

Tests cover signing-module behavior, rejected unsigned or incorrectly signed mock requests, session acquisition and caching, and the guarantee that the token is not included in client responses. Use the repo's mock server and test-only fixture inputs; never publish those values or replace them with a real user's credentials.

## Known limitations and regression cases

- Session lifetime and provider acceptance can change upstream; live behavior is not guaranteed by mock tests.
- `/api/health` indicates local responsiveness and adapter configuration, not account entitlement or title availability.
- Cookie and visitor-session data are process-local; a restart requires fresh session acquisition.
- Keep account-token rejection, guest-session failure, disabled guest login, concurrent session requests, expiry refresh, credential redaction and fixture mode in regression coverage.

**Verified:** The TV source implements server-side signing/session modules and tests token caching/redaction against a mock.
**Not verified:** Current provider credentials, an officially supported version, or live authorization for any account or title.
