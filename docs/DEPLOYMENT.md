# Deployment guide

**Status:** Guidance based on the source-reviewed TV Node.js backend; this documentation repository does not include that runnable backend.
**Scope:** Local Windows/Linux development and deployment architecture for a compatible implementation.

The target repository is documentation-only. Deployment instructions below apply to the separate CineVault TV implementation or a backend built to the documented contract. Do not expect `npm start` or a server binary in this repository.

```mermaid
flowchart LR
    C[Android / Windows / TV / web client] -->|HTTPS| R[Reverse proxy]
    R -->|private network| N[Node.js API]
    N --> F[Fixture provider]
    N --> P[Authorized provider]
    N --> M[Bounded cache / media proxy]
    S[Secret manager / service environment] --> N
```

## Runtime and local development

The reference `backend/server.js` uses Node core modules (`http`, `https`, `fs`, `path`, `zlib`) and has no external package requirement for the API server. The source does not declare a minimum Node version. Use a currently maintained Node.js LTS release compatible with the code and validate in the chosen deployment image; do not infer an exact runtime minimum from this guide.

From a checkout of the TV reference repository:

```powershell
# Windows PowerShell, from the repository root
$env:CVTV_PROVIDER = "fixture"
$env:HOST = "127.0.0.1"
$env:PORT = "8787"
node backend/server.js
```

```bash
# Linux, from the repository root
CVTV_PROVIDER=fixture HOST=127.0.0.1 PORT=8787 node backend/server.js
```

Check `http://127.0.0.1:8787/api/health` and `GET /api/home` before connecting a client. The fixture selection is explicit. The documentation-only target repository cannot run these commands itself.

## Environment and secret management

The TV loader reads `backend/.env` or the file named by `CVTV_ENV_FILE`; existing process variables take precedence. The complete, verified variable inventory is in [`ENVIRONMENT.md`](ENVIRONMENT.md). Keep a private environment file outside version control or inject values through the service manager/secret manager. Never bake provider keys, tokens or cookies into container layers, images, logs or client applications.

Set `HOST=127.0.0.1` for local development. The TV reference default binds all interfaces; if deployed, restrict network exposure with host firewall and cloud security groups. A bind address is not authentication.

## Docker and VPS recommendations

No Dockerfile or container build is included in this repository or claimed here. For a separate implementation, use a small maintained Node LTS base image, non-root user, read-only application filesystem where practical, health-check command, resource limits and a secret injection mechanism. Keep session/cache state ephemeral unless a deliberately designed shared session store is required. Do not add credentials using Docker `ARG` or build-time `ENV`.

For a VPS, run under a process supervisor (for example systemd or an equivalent managed service), restart on failure with limits, capture structured non-secret logs, configure backups only for data that is intentionally persistent, and patch the OS/runtime regularly. Keep Node listening on loopback/private interface behind a reverse proxy where possible.

## Reverse proxy, HTTPS, CORS and firewall

Terminate TLS at a maintained reverse proxy and forward only to the backend's private listener. Require HTTPS for remote clients and avoid exposing provider credentials through browser requests. Restrict inbound firewall access to the intended proxy/client network and outbound access to necessary provider/metadata destinations.

The TV server reads `CVTV_ALLOWED_ORIGINS`. The source's empty-list behavior reflects an incoming origin; CORS is not an access-control boundary and does not protect API routes from non-browser clients. Set an explicit allowlist for a separately hosted browser frontend. Use same-origin deployment when feasible. Do not trust `X-Forwarded-For` from arbitrary clients; place the service behind a trusted proxy and configure network access accordingly.

The backend has no user-authentication middleware on its local catalog routes in the inspected source. Before exposing it publicly, add application-level authorization appropriate to the deployment and prevent open relay/media-proxy behavior. The media proxy registers only provider-originated references; preserve that invariant and add destination/redirect restrictions if adapting it.

## Health, resources, cache and bandwidth

`GET /api/health` confirms that the local process responds and reports provider configuration metadata; it is not a provider availability or title-playability guarantee. Add deployment-level readiness checks that do not expose secrets and distinguish local process health from external dependency health.

Source defaults include a 12-second upstream request timeout, a 120-second bounded API cache (160 entries), a 90-request-per-minute local API rate limit, and a media-proxy registry with expiry/entry limits. These are implementation defaults, not load-tested capacity targets. Tune only with measurements and preserve bounded memory. Video traffic dominates bandwidth; media proxying transfers the stream through the server and can increase egress, connection count and CPU/network load. Track concurrent requests, 4xx/5xx rates, response latency and bandwidth without logging sensitive media references.

## Fixture validation and deployment regression

Before any authorized external configuration, run the TV mock/fixture test suite from that reference checkout:

```bash
node --test backend/test/contract.test.js backend/test/auth.test.js backend/test/provider.integration.test.js
```

Validate loopback reachability, health, fixture metadata, catalog routes, CORS allow/deny behavior, HTTPS/proxy headers, rate limiting, secret redaction, process restart, resource limits, media byte-range requests and expiry. Test upstream integration only with authorized credentials in a staging environment.

**Verified:** The TV source uses Node built-ins, provides a local server, supports CORS configuration, health and rate limiting, and implements in-memory caches.
**Proposed:** Container image layout, reverse proxy, firewall, TLS, supervisor, capacity sizing and public-service authorization.

## Source references

- [TV `server.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/server.js) — runtime and HTTP listener.
- [TV `config.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js) — listener, timeout/cache/rate-limit defaults and origins.
- [TV `loadEnv.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/loadEnv.js) and [`.env.example`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/.env.example).
- [TV `mediaProxy.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/mediaProxy.js) — media transfer and Range support.
- [MovieBox-API-2026 `ENVIRONMENT.md`](ENVIRONMENT.md), [`SECURITY.md`](../SECURITY.md), and [`TESTING.md`](TESTING.md).
