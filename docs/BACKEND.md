# Backend creation guide

**Reference platforms:** Node.js (CineVault TV) and Kotlin (CineVault Android)  
**Review date:** 2026-12-01  
**Status:** Source-reviewed architecture with an original, illustrative local fixture implementation. Live provider compatibility is not verified.

This guide explains how to design and create a backend that offers a stable API to Android, desktop and TV clients. Start with synthetic catalog data and implement external integrations only through authorized access. This repository currently contains documentation, not a packaged backend.

## Contents

- [Architecture](#1-architecture)
- [Reference implementation map](#2-reference-implementation-map)
- [Development prerequisites](#3-development-prerequisites)
- [Project setup](#4-project-setup)
- [Environment configuration](#5-environment-configuration)
- [Provider contract](#6-provider-contract)
- [Runnable local fixture example](#7-runnable-local-fixture-example)
- [API testing](#8-api-testing)
- [Authorized provider integration](#9-authorized-provider-integration)
- [Response normalization](#10-response-normalization)
- [Version compatibility](#11-version-compatibility)
- [Search architecture](#12-search-architecture)
- [Episode and subtitle lifecycle](#13-episode-and-subtitle-lifecycle)
- [Caching](#14-caching)
- [Errors and retries](#15-errors-and-retries)
- [Deployment and security](#16-deployment-and-security)
- [Acceptance checklist](#17-acceptance-checklist)

## 1. Architecture

```mermaid
flowchart TD
    UI[Android / desktop / TV] --> HTTP[HTTP API]
    HTTP --> V[Input validation]
    V --> C[Catalog cache]
    C --> P[Provider interface]
    P --> F[Local fixture]
    P --> A[Authorized external adapter]
    F --> N[Response normalization]
    A --> N
    N --> E[JSON response]
    E --> UI
```

Separate provider-specific operations from your local client contract. The UI should not know provider credentials, authentication implementation, transport peculiarities or upstream response structures.

| Layer | Responsibility |
| --- | --- |
| HTTP transport | Accept requests and produce JSON responses |
| Validation | Check IDs, query length, page limits and parameter types |
| Provider interface | Define methods independently of a specific service |
| Adapter | Implement a fixture or an authorized external service |
| Normalization | Map source data to a stable local contract |
| Cache | Reduce duplicate catalog requests |
| Player state | Keep active media, episode, audio and subtitle identities consistent |
| Diagnostics | Record safe error codes, latency and readiness without secrets |

## 2. Reference implementation map

The following locations were inspected in the existing CineVault projects. They are implementation references rather than official MovieBox documentation.

| Existing source | Responsibility |
| --- | --- |
| [TV server.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/server.js) | HTTP server entry point |
| [TV routes/api.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js) | Parameter validation, routing and cache |
| [TV config/config.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js) | Configuration and defaults |
| [TV config/loadEnv.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/loadEnv.js) | Environment loading |
| [TV providers/index.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/index.js) | Provider selection |
| [TV providers/fixture.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/fixture.js) | Local fixture adapter |
| [TV providers/moviebox.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) | Existing provider adapter |
| [TV contract tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/contract.test.js) | Contract regression cases |
| [Android LocalMovieBoxServer.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/LocalMovieBoxServer.kt) | Embedded HTTP server and integration |
| [Android MovieBoxApi.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/MovieBoxApi.kt) | Client API definitions |
| [Android SubtitleEpisodeMatcher.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitleEpisodeMatcher.kt) | Episode-aware captions |
| [Android EpisodeSearch.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/EpisodeSearch.kt) | Local episode metadata filtering |

The Android server defaults to port 3000; the TV server configuration defaults to port 8787. Do not assume their entire route contracts are identical. The API examples below follow the TV-style interface.

## 3. Development prerequisites

For the original local demonstration below:

- A supported Node.js LTS release with built-in fetch and --env-file support (Node.js 22 or newer is sufficient for these examples).
- A terminal: PowerShell, Command Prompt, bash or equivalent.
- A text editor and optionally Git.
- No external provider account, credentials, npm dependencies or public hosting are required for fixture mode.

Verify the runtime:

```bash
node --version
npm --version
git --version
```

Choose a supported Node.js release for deployment; the version used by an existing reference repository may differ.

## 4. Project setup

Create a separate development directory rather than modifying this documentation repository or an existing CineVault application.

```bash
mkdir moviebox-api-lab
cd moviebox-api-lab
npm init -y
```

For the minimal example, create a file named server.js and a private .env file. A larger implementation can split into the following modules:

```text
moviebox-api-lab/
  package.json
  server.js
  config/
    config.js
  routes/
    api.js
  providers/
    index.js
    fixture.js
    authorized.js
  models/
    normalize.js
  services/
    catalogCache.js
    playbackState.js
    subtitleMatcher.js
  test/
    contract.test.js
    fixtures/
  .env
  example.env
  .gitignore
```

This is a proposed architecture, not the file tree currently shipped by MovieBox-API-2026.

Recommended .gitignore:

```gitignore
.env
.env.*
!example.env
node_modules/
coverage/
*.log
```

## 5. Environment configuration

Use the full [example.env](../example.env) and [environment guide](ENVIRONMENT.md) when designing a compatible backend.

Minimal local .env for the tutorial:

```dotenv
CVTV_PROVIDER=fixture
HOST=127.0.0.1
PORT=8787
```

These values are safe defaults for development. The existing TV reference uses port 8787 and normally binds 0.0.0.0; this tutorial deliberately binds loopback.

| Group | Variables |
| --- | --- |
| Runtime | HOST, PORT |
| Adapter selection | CVTV_PROVIDER |
| Allowed origins | CVTV_PUBLIC_ORIGIN, CVTV_ALLOWED_ORIGINS |
| Authorized service | MOVIEBOX_BASE_URL, MOVIEBOX_HOST |
| Supported version | MOVIEBOX_OFFICIAL_VERSION, MOVIEBOX_OFFICIAL_VERSION_CODE, MOVIEBOX_VERSION |
| Credentials | MOVIEBOX_APP_KEY, MOVIEBOX_USER_TOKEN, MOVIEBOX_SESSION |
| Metadata | TMDB_API_KEY, TMDB_REGION |

The example server below only reads HOST, PORT and CVTV_PROVIDER. Other variables belong to the reference adapter and are not implemented by this demonstration. Blank values in the published template are intentional; never fill them with guessed secrets or credentials taken from another client.

## 6. Provider contract

A provider interface should expose stable operations even if the external service changes. Example conceptual interface:

```js
const provider = {
  meta: async () => ({}),
  home: async (params) => ({}),
  search: async (params) => ({}),
  details: async (id) => null,
  episodes: async (id, season) => null,
  playback: async (params) => null
};
```

| Method | Input | Expected output |
| --- | --- | --- |
| meta | none | Adapter name and readiness |
| home | page, pageSize, type | Catalog page |
| search | q, page, pageSize | Search page |
| details | id | Normalized title or null |
| episodes | id, season | Season/episode metadata or null |
| playback | id, season, episode | Authorized playback metadata or null |

Do not invent results on upstream failure. The fixture adapter must be explicitly labeled as a demonstration, not silently used to mask a failed live provider.

## 7. Runnable local fixture example

This original single-file example provides a small synthetic catalog. It implements the main local route names, but it is intentionally not a complete reproduction of the TV contract. It does not fetch external data, use signing credentials, proxy media or provide working MovieBox streams.

Create server.js with the following contents:

```js
'use strict';

const http = require('node:http');

const HOST = process.env.HOST || '127.0.0.1';
const PORT = Number(process.env.PORT || 8787);
const MODE = process.env.CVTV_PROVIDER || 'fixture';

if (!Number.isInteger(PORT) || PORT < 1 || PORT > 65535) {
  throw new Error('PORT must be an integer between 1 and 65535');
}

if (MODE !== 'fixture') {
  throw new Error('This demonstration supports fixture mode only');
}

const catalog = [
  { id: 'demo-film', title: 'Demo Film', type: 'movie', year: 2026 },
  { id: 'demo-series', title: 'Demo Series', type: 'series', year: 2026 }
];

const episodeList = [
  { season: 1, episode: 1, title: 'Pilot' },
  { season: 1, episode: 2, title: 'Second Chapter' },
  { season: 1, episode: 12, title: 'Twelfth Chapter' }
];

function fail(status, code, message) {
  const error = new Error(message);
  error.status = status;
  error.code = code;
  throw error;
}

function intParam(value, fallback, min, max) {
  if (value === null || value === '') return fallback;
  if (!/^\d+$/.test(value)) {
    fail(400, 'bad_number', 'Expected a positive integer');
  }
  const n = Number(value);
  if (!Number.isSafeInteger(n)) {
    fail(400, 'bad_number', 'Integer is out of range');
  }
  return Math.min(max, Math.max(min, n));
}

function idParam(value) {
  if (!/^[A-Za-z0-9_.:-]{1,64}$/.test(value || '')) {
    fail(400, 'bad_id', 'Invalid content id');
  }
  return value;
}

function getTitle(id) {
  const item = catalog.find((entry) => entry.id === id);
  if (!item) fail(404, 'not_found', 'Title not found');
  return item;
}

function paginate(items, page, pageSize) {
  const start = (page - 1) * pageSize;
  return {
    items: items.slice(start, start + pageSize),
    page,
    hasMore: start + pageSize < items.length,
    total: items.length,
    provider: 'fixture',
    fixture: true
  };
}

const provider = {
  meta() {
    return { provider: 'fixture', demo: true, configured: true };
  },

  home({ page, pageSize, type }) {
    const list = catalog.filter((item) =>
      type === 'all' ||
      (type === 'movies' && item.type === 'movie') ||
      (type === 'series' && item.type === 'series')
    );
    return paginate(list, page, pageSize);
  },

  search({ q, page, pageSize }) {
    const needle = q.toLowerCase();
    const hits = catalog.filter((item) =>
      item.title.toLowerCase().includes(needle)
    );
    return paginate(hits, page, pageSize);
  },

  details(id) {
    return { ...getTitle(id), fixture: true };
  },

  episodes(id, season) {
    const item = getTitle(id);
    if (item.type !== 'series' || season !== 1) {
      fail(404, 'not_found', 'Season unavailable');
    }
    return {
      id,
      name: item.title,
      seasons: [{ season: 1, episodeCount: episodeList.length }],
      season,
      episodes: episodeList,
      fixture: true
    };
  },

  playback({ id, season, episode }) {
    const item = getTitle(id);
    if (item.type === 'series' &&
        !episodeList.some((e) =>
          e.season === season && e.episode === episode)) {
      fail(404, 'not_found', 'Episode not found');
    }
    // Synthetic catalog only: no media is supplied.
    fail(404, 'playback_unavailable', 'Fixture has no playable media');
  }
};

function route(path, p) {
  switch (path) {
    case '/api/health':
      return {
        ok: true,
        app: 'MovieBox API lab',
        version: 1,
        ...provider.meta(),
        serverTime: new Date().toISOString()
      };

    case '/api/meta':
      return provider.meta();

    case '/api/home': {
      const type = (p.get('type') || 'all').toLowerCase();
      if (!['all', 'movies', 'series'].includes(type)) {
        fail(400, 'bad_type', 'Invalid content type');
      }
      return provider.home({
        type,
        page: intParam(p.get('page'), 1, 1, 500),
        pageSize: intParam(p.get('pageSize'), 20, 1, 40)
      });
    }

    case '/api/search': {
      const q = (p.get('q') || '')
        .replace(/[\u0000-\u001f\u007f]/g, ' ')
        .trim();
      if (!q || q.length > 80) {
        fail(400, 'bad_query', 'Search requires 1–80 characters');
      }
      return provider.search({
        q,
        page: intParam(p.get('page'), 1, 1, 200),
        pageSize: intParam(p.get('pageSize'), 20, 1, 40)
      });
    }

    case '/api/details':
      return provider.details(idParam(p.get('id')));

    case '/api/episodes':
      return provider.episodes(
        idParam(p.get('id')),
        intParam(p.get('season'), 1, 1, 200)
      );

    case '/api/playback':
      return provider.playback({
        id: idParam(p.get('id')),
        season: intParam(p.get('season'), 1, 1, 200),
        episode: intParam(p.get('episode'), 1, 1, 5000)
      });

    default:
      fail(404, 'not_found', 'Unknown endpoint');
  }
}

function send(res, status, data) {
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Cache-Control': 'no-store',
    'X-Content-Type-Options': 'nosniff'
  });
  res.end(JSON.stringify(data));
}

const server = http.createServer(async (req, res) => {
  try {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      fail(405, 'method_not_allowed', 'Only GET is supported');
    }
    const url = new URL(req.url, 'http://localhost');
    const data = await route(url.pathname, url.searchParams);
    send(res, 200, data);
  } catch (error) {
    const status = error.status || 500;
    send(res, status, {
      error: {
        code: error.code || 'internal_error',
        message: status === 500
          ? 'Internal server error'
          : error.message
      }
    });
  }
});

server.listen(PORT, HOST, () => {
  console.log('Fixture API listening on http://' + HOST + ':' + PORT);
});
```

Run from the directory containing server.js and .env:

```bash
node --env-file=.env server.js
```

The sample deliberately differs from the TV reference in some details: stricter numeric parsing and query length validation, accurate fixture-wide total count, simplified episode objects, no OTT/language filtering, no audio/resource parameters and no playback URLs. It is a starting point for learning the local API design, not a drop-in compatible backend.

## 8. API testing

With the demonstration server running, use curl (curl.exe on Windows PowerShell where curl is aliased):

```bash
curl -i "http://127.0.0.1:8787/api/health"
curl -i "http://127.0.0.1:8787/api/meta"
curl -i "http://127.0.0.1:8787/api/home?page=1&pageSize=20"
curl -i "http://127.0.0.1:8787/api/search?q=demo"
curl -i "http://127.0.0.1:8787/api/details?id=demo-film"
curl -i "http://127.0.0.1:8787/api/episodes?id=demo-series&season=1"
curl -i "http://127.0.0.1:8787/api/playback?id=demo-series&season=1&episode=2"
```

Expected search response for q=demo&page=1&pageSize=1:

```json
{
  "items": [
    {
      "id": "demo-film",
      "title": "Demo Film",
      "type": "movie",
      "year": 2026
    }
  ],
  "page": 1,
  "hasMore": true,
  "total": 2,
  "provider": "fixture",
  "fixture": true
}
```

Expected negative cases:

| Request | HTTP status | Error code |
| --- | --- | --- |
| /api/search?q= | 400 | bad_query |
| /api/search?q=demo&page=abc | 400 | bad_number |
| /api/home?type=unknown | 400 | bad_type |
| /api/details | 400 | bad_id |
| /api/details?id=missing | 404 | not_found |
| /api/episodes?id=demo-series&season=2 | 404 | not_found |
| /api/playback?id=demo-series&episode=2 | 404 | playback_unavailable |
| /unknown | 404 | not_found |
| POST /api/search | 405 | method_not_allowed |

These are expected outcomes from the sample logic, not recorded execution results. For the full source-reviewed TV route specification, see [API-REFERENCE.md](API-REFERENCE.md).

## 9. Authorized provider integration

Once the fixture contract works, introduce a separate adapter for a service that has granted API access and supplied its supported authentication and version documentation.

Recommended development sequence:

1. Confirm authorization, permitted operations and rate limits.
2. Load runtime configuration and validate required fields before enabling the adapter.
3. Implement a bounded request transport with explicit timeouts and safe error mapping.
4. Add catalog and search first, then details and episode metadata.
5. Validate response structures before normalizing them.
6. Implement playback metadata only for media the application is authorized to access.
7. Add tests for authentication expiry, unsupported versions and unavailable resources.

A generic transport for a documented, authorized JSON service can use built-in fetch:

```js
async function fetchAuthorizedJson(url, { token, signal } = {}) {
  const target = new URL(url);
  if (target.protocol !== 'https:') {
    throw new Error('HTTPS required');
  }

  const timeout = AbortSignal.timeout(10000);
  const requestSignal = signal
    ? AbortSignal.any([signal, timeout])
    : timeout;

  const response = await fetch(target, {
    headers: {
      Accept: 'application/json',
      ...(token ? { Authorization: 'Bearer ' + token } : {})
    },
    signal: requestSignal,
    redirect: 'error'
  });

  if (!response.ok) {
    const error = new Error('Authorized service request failed');
    error.status = response.status;
    throw error;
  }

  const type = response.headers.get('content-type') || '';
  if (!type.includes('application/json')) {
    throw new Error('Unexpected response format');
  }
  return response.json();
}
```

This is a generic bearer-token example, not a MovieBox authentication implementation. Only call a fixed, administrator-configured allowlist of authorized origins, never arbitrary client-supplied URLs. A production adapter should also enforce response-size bounds, credential redaction and schema validation.

## 10. Response normalization

Normalize the service response into explicit local models. The following is a proposed schema example using synthetic values:

```json
{
  "id": "demo-series",
  "title": "Demo Series",
  "type": "series",
  "year": 2026,
  "seasons": [
    { "season": 1, "episodeCount": 3 }
  ],
  "audioLanguages": ["en"],
  "fixture": true
}
```

Treat identifiers as opaque strings. Do not parse a content ID as a number if its format is not guaranteed. Preserve season/episode numbers, source provenance and the distinction between movies and series. Keep unknown optional values null or absent rather than inventing metadata.

The existing TV provider includes normalization functions for cards, artwork, subject details, season summaries and stream metadata. This tutorial does not reproduce provider-specific media retrieval logic.

## 11. Version compatibility

**Upstream version and consuming app version are separate.**

The reference configuration exposes MOVIEBOX_OFFICIAL_VERSION, MOVIEBOX_OFFICIAL_VERSION_CODE and MOVIEBOX_VERSION. The current required upstream values and the reported version-update Boolean are not verified in this documentation.

When an unsupported-version notice or update video is received:

- Do not display it as the requested title.
- Invalidate stale playback metadata.
- Return a clear compatibility error and require a supported update.
- Recheck the authorized catalog, search and playback contract after updating.

A proposed local response, not a confirmed provider schema:

```json
{
  "error": {
    "code": "UPSTREAM_UPDATE_REQUIRED",
    "message": "The provider requires a supported client update."
  }
}
```

See [VERSION-COMPATIBILITY.md](VERSION-COMPATIBILITY.md).

## 12. Search architecture

The client-facing contract remains GET /api/search. In the inspected TV adapter, the newer upstream search operation uses a POST body containing keyword, page and pageSize.

Keep that transport distinction inside the authorized adapter. Do not expose provider credentials to clients. The normalized search response should distinguish an empty result from a failed request.

Pagination also requires care: the current reference adapter reports the page's card count as total and infers hasMore from a full page. Do not assume it represents the global number of matches. The local fixture example above has an exact global count because its entire catalog is known.

For UI integration, debounce input, cancel outdated requests and reset page state on query changes. Episode search should operate on already loaded metadata, rather than performing a separate provider search for every keystroke.

See [SEARCH-V2.md](SEARCH-V2.md).

## 13. Episode and subtitle lifecycle

```mermaid
flowchart TD
    A[Select title and episode] --> B[Increment playback generation]
    B --> C[Clear previous subtitle tracks]
    C --> D[Resolve authorized playback metadata]
    D --> E[Check generation and episode identity]
    E --> F[Filter matching subtitle candidates]
    F --> G[Apply language preference]
    G --> H[Attach valid track]
```

The Android SubtitleEpisodeMatcher prioritizes explicit season and episode metadata, then exact filename/title episode references, then verified association with the active resource for unlabeled captions. Its CaptionEpisodeTracker guards against reuse of one caption URL across different episodes.

A recommended additional client safeguard is a generation counter:

```js
let generation = 0;

async function selectEpisode(episode, getMetadata, player) {
  const current = ++generation;
  player.clearSubtitles();

  const metadata = await getMetadata(episode);

  if (current !== generation) return;
  if (metadata.season !== episode.season ||
      metadata.episode !== episode.episode) return;

  player.setMetadata(metadata);
}
```

This is illustrative pseudocode for a client abstraction; clearSubtitles and setMetadata are not built-in browser or Media3 methods.

Persist only the selected language or explicit Off setting. Never reuse a previous episode's subtitle URL simply because its language matches. Subtitle offset adjustments should operate on the caption timeline rather than interrupt the video stream.

Read [SUBTITLE-MATCHING.md](SUBTITLE-MATCHING.md) for detailed source-reviewed matching behavior and limitations.

## 14. Caching

The reference TV router uses a bounded Map cache for successful results. Its configured catalog TTL is 120,000 ms. Its playback key includes a 15-second bucket; that does not itself reduce the shared expiration time.

Recommended production policy:

| Data | Suggested handling |
| --- | --- |
| Home and search | Short TTL, key by all query parameters |
| Title details | Short TTL, key by source and content identity |
| Episode metadata | Key by title and season |
| Playback metadata | Separate short TTL, honor expiry and authorization |
| Captions | Key by title, episode, track identity and timing offset |
| Error or update notice | Never cache as successful media |

Include provider identity and a configuration/version namespace in relevant keys. In a multi-user application, do not share personalized or permission-sensitive cache entries across accounts. Bound cache size and remove expired entries.

The demonstration server does not implement caching.

## 15. Errors and retries

The reference router uses a consistent envelope:

```json
{
  "error": {
    "code": "bad_id",
    "message": "Invalid content id"
  }
}
```

| HTTP status | Handling |
| --- | --- |
| 400 | Correct input; no automatic retry |
| 401 / 403 | Report authorization problem; use supported sign-in |
| 404 | Report unavailable title or endpoint |
| 429 | Respect Retry-After and provider limits |
| 502 / 503 | Report upstream failure; bounded retry when appropriate |
| 504 | Timeout; allow a controlled retry |

Only retry idempotent operations or operations explicitly documented as safe to retry. Use exponential backoff with jitter, a maximum attempt count and an overall timeout. Never retry indefinitely or rotate identities to evade restrictions.

Log timestamps, route names, sanitized error codes, response status and elapsed time. Do not record private keys, user tokens, device identifiers or sensitive URLs.

## 16. Deployment and security

Keep the fixture server local while developing. The tutorial uses no authentication and is not designed to be exposed to the public internet.

For a production deployment:

- Run under an unprivileged service account.
- Store credentials in protected environment variables or a secret manager.
- Enable TLS through a suitable reverse proxy and validate origins.
- Enforce application authorization and rate limits.
- Restrict outbound requests to approved provider origins.
- Apply request/response size limits and timeouts.
- Review dependencies, logs, cache isolation and data retention.
- Deploy only authorized provider integrations and permitted content.

CORS alone is not authentication. Do not expose a generic unrestricted media proxy or accept arbitrary remote URLs from clients.

## 17. Acceptance checklist

- [ ] Server starts with validated configuration.
- [ ] Health reports fixture mode accurately.
- [ ] Invalid IDs and query parameters return consistent JSON errors.
- [ ] Catalog and search pagination behave as documented.
- [ ] Episode 2 remains distinct from episode 12.
- [ ] Stale caption responses are discarded on episode changes.
- [ ] Unsupported-version notices are treated as compatibility errors.
- [ ] Live provider access, if implemented, is explicitly authorized and tested.
- [ ] Secrets and private environment values are absent from commits.
- [ ] Automated contract tests pass before deployment.

This checklist is not a statement that the example has already passed testing.

## Further reading

- [API reference](API-REFERENCE.md)
- [Environment variables](ENVIRONMENT.md)
- [New search](SEARCH-V2.md)
- [Version compatibility](VERSION-COMPATIBILITY.md)
- [Subtitle matching](SUBTITLE-MATCHING.md)
- [Testing checklist](TESTING.md)
- [Security](../SECURITY.md)

Return to the [main README](../README.md).
