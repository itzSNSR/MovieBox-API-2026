# MovieBox API 2026

![Status](https://img.shields.io/badge/status-source--reviewed-blue)
![Documentation](https://img.shields.io/badge/project-developer%20reference-purple)
![Backend](https://img.shields.io/badge/reference-Node.js%20%7C%20Kotlin-43853d)
![Year](https://img.shields.io/badge/research-2026-orange)

**An independent developer handbook for MovieBox API integration, backend creation, catalog search, playback compatibility, episode identification and subtitle synchronization.**

This project consolidates technical findings from the CineVault Android and CineVault TV implementations into a single reference for developers maintaining Android, desktop and web/TV clients. It documents the local API contract, explains important implementation decisions and identifies compatibility problems that require further verification.

> **Project status:** This repository currently contains documentation and configuration examples, not a standalone executable backend or an officially supported MovieBox SDK. Source inspection is not equivalent to a successful live API test.

## Table of contents

- [Project goals](#project-goals)
- [Implementation status](#implementation-status)
- [Architecture](#architecture)
- [Backend development workflow](#backend-development-workflow)
- [Environment configuration](#environment-configuration)
- [API reference](#api-reference)
- [Three critical integration topics](#three-critical-integration-topics)
- [Playback and audio](#playback-and-audio)
- [Error handling and caching](#error-handling-and-caching)
- [Documentation index](#documentation-index)
- [Repository structure](#repository-structure)
- [Testing and development roadmap](#testing-and-development-roadmap)
- [Source references](#source-references)
- [Contributing and security](#contributing-and-security)
- [Disclaimer](#disclaimer)

## Project goals

- Explain how to design a backend and expose a consistent API to multiple clients.
- Keep upstream provider compatibility separate from the version of the consuming application.
- Document the updated search implementation and normalize responses across platforms.
- Prevent captions from the wrong episode, preserve language preferences and support subtitle timing adjustments.
- Maintain a reproducible, source-referenced record of environment variables, API contracts and known limitations.
- Make it easier to maintain integrations without repeatedly rediscovering the same implementation details.

The design is intended to be independent of any particular client UI. A desktop, Android or TV application can use the same normalized contract, provided its backend adapter has authorized access to the underlying service.

## Implementation status

**Last documentation review: December 2, 2026.**

| Area | Status | Evidence / limitation |
| --- | --- | --- |
| Local HTTP API | Source-reviewed | CineVault TV router |
| Backend configuration | Source-reviewed | Environment template and configuration module |
| Updated search | Source-reviewed | Newer POST-based provider adapter |
| Episode search | Source-reviewed | Android local metadata filter |
| Subtitle episode matching | Source-reviewed | Android matcher and URL ownership guard |
| Subtitle language preferences | Source-reviewed | Android preference utility |
| Subtitle timing | Source-reviewed | Android SRT/WebVTT timing utility |
| Authentication/session lifecycle | Source-reviewed | Server-side session and safe mock tests; no live credentials |
| Home, details, episodes and playback | Source-reviewed | TV local contract, adapter and deterministic fixtures |
| Quality/audio selection | Source-reviewed with proposed client guidance | Normalization observed; player support varies |
| OpenAPI | Added | Local TV contract with synthetic examples; not an upstream specification |
| Reference regression tests | TV PASS (33); Android BLOCKED | Android plugin resolution failed; live provider not tested |
| Upstream version requirements | Unverified | Exact supported values and reported update flag need confirmation |
| Live upstream playback | Not tested | Requires authorized integration testing |
| Standalone backend in this repository | Planned | Documentation only at present |

**Source-reviewed** means behavior was observed in the referenced source code. It does not mean the provider currently accepts the request or that every code path has passed live testing. **Planned** means a feature or document is proposed, not shipped.

## Architecture

```mermaid
flowchart TD
    A[Android client] --> D[Local HTTP API]
    B[Desktop client] --> D
    C[Web / TV client] --> D
    D --> E[Input validation and routing]
    E --> F[Provider interface]
    F --> G[Authorized provider adapter]
    F --> H[Test fixture adapter]
    G --> I[Response normalization]
    H --> I
    I --> J[Catalog and episode models]
    I --> K[Playback metadata]
    K --> L[Subtitle identity and language selection]
    J --> M[Client UI]
    L --> M
```

The reference TV backend uses Node.js and separates configuration, HTTP routes, provider adapters, response normalization and testing. The Android implementation uses Kotlin with a local HTTP server and dedicated subtitle utilities.

The local API is a compatibility boundary: clients should consume normalized responses rather than depend directly on changing upstream response structures.

## Backend development workflow

### 1. Obtain the documentation

```bash
git clone https://github.com/itzSNSR/MovieBox-API-2026.git
cd MovieBox-API-2026
```

There is no package.json or executable server in this repository yet. Running npm install or npm start here is not a valid setup procedure.

### 2. Design the backend

For a new Node.js implementation, organize modules by responsibility. The following layout is a suggested implementation, not the current repository tree:

```text
backend/
  server.js
  config/
    config.js
    loadEnv.js
  routes/
    api.js
  providers/
    index.js
    fixture.js
    provider.js
  test/
    contract.test.js
    fixtures/
  package.json
  .env
```

Create a fixture adapter first so API development and client integration do not depend on a live external service. Define provider methods for health/metadata, home, search, title details, episodes and playback metadata.

Then implement input validation, response normalization, consistent errors, bounded caching, timeouts and logging. Integrate an external provider only using authorized credentials and access. For the full design workflow, see [BACKEND.md](docs/BACKEND.md).

### 3. Prepare configuration

For a compatible backend that consumes the documented variables, copy the example file into its private environment file.

Linux/macOS:

```bash
cp example.env .env
```

Windows PowerShell:

```powershell
Copy-Item example.env .env
```

Copy or adapt this file into the actual backend directory if developing outside this documentation repository. Never commit the resulting .env file.

### 4. Test the API contract

Start your implemented or reference fixture backend, confirm its health endpoint, then test search, details and episode metadata before adding playback handling.

```bash
curl "http://127.0.0.1:8787/api/health"
curl "http://127.0.0.1:8787/api/search?q=demo&page=1&pageSize=20"
```

These examples require a running compatible server. They do not contact a live MovieBox service.

## Environment configuration

The [example.env](example.env) file lists source-reviewed environment variable names from the TV backend. Its safe development defaults are:

```dotenv
CVTV_PROVIDER=fixture
PORT=8787
HOST=127.0.0.1
CVTV_PUBLIC_ORIGIN=
CVTV_ALLOWED_ORIGINS=
```

| Configuration group | Example variables | Purpose |
| --- | --- | --- |
| Server | PORT, HOST | Local HTTP listener |
| Provider | CVTV_PROVIDER | Select backend adapter |
| Origin | CVTV_PUBLIC_ORIGIN, CVTV_ALLOWED_ORIGINS | Deployment and origin restrictions |
| Service | MOVIEBOX_BASE_URL, MOVIEBOX_HOST | Authorized provider settings |
| Version | MOVIEBOX_OFFICIAL_VERSION, MOVIEBOX_OFFICIAL_VERSION_CODE, MOVIEBOX_VERSION | Upstream compatibility settings |
| Authentication | MOVIEBOX_APP_KEY, MOVIEBOX_USER_TOKEN, MOVIEBOX_SESSION | Authorized authentication configuration |
| Categories | MOVIEBOX_CAT_MOVIES, MOVIEBOX_CAT_SERIES | Catalog configuration |
| Metadata | TMDB_API_KEY, TMDB_REGION | Optional metadata service |

The public example includes configuration names, safe non-secret defaults and placeholders. Real credentials, session values and device identifiers are deliberately excluded. Blank values are not a working live-provider configuration. Exact current version values remain unverified.

See [ENVIRONMENT.md](docs/ENVIRONMENT.md) for the complete variable inventory.

## API reference

These endpoints are **CineVault TV's local API**, not verified official MovieBox public endpoints. The suggested local base URL is `http://127.0.0.1:8787`.

| Method | Endpoint | Parameters | Purpose |
| --- | --- | --- | --- |
| GET | /api/health | — | Server and provider readiness |
| GET | /api/meta | — | Provider metadata |
| GET | /api/home | page, pageSize, type, ott, lang | Catalog browsing |
| GET | /api/search | q, page, pageSize | Title search |
| GET | /api/details | id | Title information |
| GET | /api/episodes | id, season | Season and episode information |
| GET | /api/playback | id, season, episode, quality, resourceId, audioSubjectId | Authorized playback metadata |

### Pagination and validation

- Page defaults to 1. Page size defaults to 20 and is clamped to 1–40.
- Search requires nonempty q, limited to 80 characters, with a maximum page number of 200.
- Home accepts all, movies or series as its type filter.
- Content identifiers are validated before use and must be 1–64 characters from letters, digits, underscore, dot, colon and hyphen.
- Playback defaults to season 1 and episode 1.

### Search response example

Synthetic fixture response:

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

The full parameter reference is in [API-REFERENCE.md](docs/API-REFERENCE.md).

## Three critical integration topics

### 1. Upstream version compatibility and Update App videos

The upstream provider's compatibility version is not the same as the CineVault application version.

A reported problem is receiving an Update App video or notice rather than the selected title when the provider considers a client outdated. This symptom has not been independently reproduced during the documentation review.

Version-related settings observed in the TV configuration include MOVIEBOX_OFFICIAL_VERSION, MOVIEBOX_OFFICIAL_VERSION_CODE and MOVIEBOX_VERSION. The reported Boolean version-update behavior (sometimes described as version update = true) has not been verified; do not treat it as a documented request field or guaranteed fix.

A robust implementation should:

1. Maintain separate version configuration for the application and authorized provider integration.
2. Track supported upstream releases and check compatibility after changes.
3. Validate responses against expected media metadata and detect update notices or incompatible responses.
4. Prevent an update notice from being cached or displayed as the requested movie.
5. Return a clear compatibility error and require a supported update before retrying.
6. Re-test search, catalog, playback and captions following an authorized version update.

A proposed normalized error code is UPSTREAM_UPDATE_REQUIRED; it is not an existing confirmed upstream error code.

Read [VERSION-COMPATIBILITY.md](docs/VERSION-COMPATIBILITY.md).

### 2. Subtitle matching and synchronization

Selecting a subtitle by language alone is insufficient for episodic content. A caption labeled English may belong to a different season or episode.

The Android matcher uses the following evidence order:

1. Explicit season and episode fields.
2. Episode identifiers in decoded filenames, titles or URLs (S01E02, 1x02, Episode 2, EP002).
3. Verified association with the currently playing subject/resource when no episode label exists.

| Playing episode | Candidate caption | Decision |
| --- | --- | --- |
| S01E02 | S01E02.srt | Accept |
| S01E02 | S01E12.srt | Reject |
| S01E02 | S02E02.srt | Reject |
| S01E02 | English.srt from unrelated results | Reject |
| S01E02 | English.srt from verified current resource | Accept |

The Android CaptionEpisodeTracker also rejects a caption URL that was previously claimed by another episode. This guards against an upstream response repeating the first episode's captions. A legitimate shared season pack can also be rejected, which is a known conservative tradeoff.

**Language selection:** explicit Off takes priority, followed by the saved language, English and another valid track. Automatic caption selection may be disabled for dubbed audio. Labels such as English, EN and eng normalize to en.

**Episode changes:** clear stale tracks, fetch fresh episode-specific captions and persist only the user's language preference, not an old caption URL. Use a request generation identifier to discard late results as a recommended improvement.

**Synchronization:** the Android timing utility adjusts supported SRT/WebVTT cue timestamps in milliseconds, caches the adjusted subtitle and leaves the video stream unchanged. Negative times are clamped to zero. Minute-only WebVTT timestamps still require additional testing.

Read [SUBTITLE-MATCHING.md](docs/SUBTITLE-MATCHING.md) for the detailed behavior.

### 3. New search implementation

The source-reviewed TV provider adapter moved its upstream search from the older GET-query approach to a POST request containing a JSON search body with keyword, page and pageSize. Its client-facing endpoint remains GET /api/search.

This separation allows client applications to retain a stable API even when the authorized provider contract changes. Upstream authentication requirements must be handled by the authorized adapter, not by distributing credentials to clients.

The normalized result contains items, page, hasMore, total and provider. In the inspected adapter, total reflects the current page's card count, not a confirmed global result total; hasMore is inferred from whether the page is full.

Recommended client behavior:

- Debounce typing and cancel outdated requests.
- Encode queries correctly and reset pagination for a new search.
- Deduplicate results by stable content identity.
- Distinguish empty results from failed provider requests.
- Keep title search separate from local episode filtering.

The Android episode search supports exact numeric queries, EP 250, S02E05, 2x05 and normalized title fragments. It does not need another network request after episode metadata is loaded.

Read [SEARCH-V2.md](docs/SEARCH-V2.md).

## Playback and audio

The client should consume normalized playback metadata only for content it has permission to access. Keep title, season, episode, resource and audio selection associated with the active playback session. Do not carry an episode's media or subtitle state into another episode.

A future standalone adapter should validate provider-returned formats, list available quality and audio choices, handle expired media metadata and return an explicit unavailable state when no authorized source exists. HLS, DASH and MP4 support should be tested individually rather than assumed from a filename or URL.

See [VIDEO-PLAYBACK.md](docs/VIDEO-PLAYBACK.md), [AUDIO-TRACKS.md](docs/AUDIO-TRACKS.md) and [QUALITY-SELECTION.md](docs/QUALITY-SELECTION.md) for source-verified metadata behavior and explicitly labeled client recommendations. Format support and player lifecycle remain device-specific and are not claimed as live-tested.

## Error handling and caching

The inspected TV router uses a structured error envelope:

```json
{
  "error": {
    "code": "bad_query",
    "message": "Search text is required"
  }
}
```

Use a consistent HTTP status and machine-readable error code. Invalid inputs should not be retried automatically. For transient network failures, use bounded retry and backoff; respect authorization errors and rate limits.

The inspected router caches successful catalog responses, with a configured default TTL of 120,000 milliseconds. Its playback cache key also includes a 15-second time bucket to collapse rapid repeated requests. That bucket is not a guarantee of a 15-second cache-entry expiration; the shared TTL still applies. A future implementation should use a distinct, deliberately short playback TTL and include version and episode identity in relevant cache keys.

Do not log raw session headers, signing credentials or sensitive media URLs.

## Documentation index

| Document | Description |
| --- | --- |
| [BACKEND.md](docs/BACKEND.md) | Backend architecture and creation workflow |
| [API-REFERENCE.md](docs/API-REFERENCE.md) | Local API routes, parameters and response examples |
| [SEARCH-V2.md](docs/SEARCH-V2.md) | Updated search and local episode filtering |
| [VERSION-COMPATIBILITY.md](docs/VERSION-COMPATIBILITY.md) | Version requirements and update-response handling |
| [SUBTITLE-MATCHING.md](docs/SUBTITLE-MATCHING.md) | Caption identity, language selection and timing |
| [AUTHENTICATION.md](docs/AUTHENTICATION.md) | Authorized server-side credentials and session lifecycle |
| [REQUEST-ARCHITECTURE.md](docs/REQUEST-ARCHITECTURE.md) | HTTP lifecycle, validation, translation and caching |
| [HOME-API.md](docs/HOME-API.md) | Home sections, filters, normalization and fixtures |
| [MOVIE-DETAILS.md](docs/MOVIE-DETAILS.md) | IDs and normalized movie/series metadata |
| [SEASONS-EPISODES.md](docs/SEASONS-EPISODES.md) | Season/episode normalization and Android episode search |
| [VIDEO-PLAYBACK.md](docs/VIDEO-PLAYBACK.md) | Authorized playback metadata and player lifecycle |
| [AUDIO-TRACKS.md](docs/AUDIO-TRACKS.md) | Alternate audio subjects and language preferences |
| [QUALITY-SELECTION.md](docs/QUALITY-SELECTION.md) | Stream quality normalization and proposed client policy |
| [ERROR-CODES.md](docs/ERROR-CODES.md) | Existing TV errors and proposed normalized categories |
| [DEPLOYMENT.md](docs/DEPLOYMENT.md) | Local, VPS and reverse-proxy deployment guidance |
| [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Search, episodes, playback, audio and subtitle diagnostics |
| [openapi.yaml](openapi.yaml) | Machine-readable local API specification |
| [ENVIRONMENT.md](docs/ENVIRONMENT.md) | Environment variable inventory |
| [example.env](example.env) | Public configuration template |
| [TESTING.md](docs/TESTING.md) | Regression checklist |
| [SECURITY.md](SECURITY.md) | Responsible handling of security information |
| [DISCLAIMER.md](DISCLAIMER.md) | Independence, media, access and availability disclaimer |
| [CHANGELOG.md](CHANGELOG.md) | Documentation history |

## Repository structure

```text
MovieBox-API-2026/
├── README.md
├── docs/
│   ├── BACKEND.md
│   ├── API-REFERENCE.md
│   ├── SEARCH-V2.md
│   ├── VERSION-COMPATIBILITY.md
│   ├── SUBTITLE-MATCHING.md
│   ├── AUTHENTICATION.md
│   ├── REQUEST-ARCHITECTURE.md
│   ├── HOME-API.md
│   ├── MOVIE-DETAILS.md
│   ├── SEASONS-EPISODES.md
│   ├── VIDEO-PLAYBACK.md
│   ├── AUDIO-TRACKS.md
│   ├── QUALITY-SELECTION.md
│   ├── ERROR-CODES.md
│   ├── DEPLOYMENT.md
│   ├── TROUBLESHOOTING.md
│   ├── ENVIRONMENT.md
│   └── TESTING.md
├── openapi.yaml
├── DISCLAIMER.md
├── example.env
├── .gitignore
├── SECURITY.md
└── CHANGELOG.md
```

## Testing and development roadmap

- [x] Establish public documentation repository.
- [x] Review the existing local API routes and environment names.
- [x] Document the newer search behavior and Android subtitle algorithms.
- [ ] Confirm supported upstream versions and reported update-response behavior through authorized tests.
- [x] Expand authentication, request architecture and endpoint-specific guides.
- [x] Add a machine-readable OpenAPI specification for the local contract.
- [ ] Add original runnable fixture examples and automated regression tests.
- [x] Document deployment, quality selection, audio tracks and playback error handling.
- [ ] Review source provenance and licensing before adding reusable implementation code.

Regression cases include empty search, Unicode input, pagination, exact episode matching, stale subtitles, language switching, timing offsets, incompatible versions, expired playback metadata and failed network requests. See [TESTING.md](docs/TESTING.md).

## Source references

The documentation draws on the following repositories and source locations. These are implementation references rather than official upstream documentation.

**CineVault Android**

- [Repository](https://github.com/itzSNSR/CineVault)
- [LocalMovieBoxServer.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/LocalMovieBoxServer.kt)
- [MovieBoxApi.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/MovieBoxApi.kt)
- [SubtitleEpisodeMatcher.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitleEpisodeMatcher.kt)
- [SubtitlePreference.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitlePreference.kt)
- [SubtitleTimeline.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitleTimeline.kt)
- [EpisodeSearch.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/EpisodeSearch.kt)

**CineVault TV**

- [Repository](https://github.com/itzSNSR/Cine_Vault_WebforTV)
- [API router](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js)
- [Provider adapter](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js)
- [Configuration module](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js)
- [Environment template](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/.env.example)
- [Contract tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/contract.test.js)
- [Authentication session](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/auth/movieboxSession.js)
- [Authentication signer](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/auth/movieboxSigner.js)
- [Fixture provider](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/fixture.js)
- [Media proxy](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/mediaProxy.js)

The linked main branches may change. Future documentation revisions should record exact source commit references and validation dates.

## Contributing and security

Open an issue or pull request for corrections, updated source references or reproducible fixture test cases. State the affected platform, relevant version, expected behavior, actual behavior and whether the finding is source-reviewed or independently tested.

Redact credentials, personal identifiers and sensitive URLs before sharing logs. Never submit a real .env file. See [SECURITY.md](SECURITY.md). No license has been selected for this repository yet; public visibility alone does not grant unrestricted reuse rights.

## Disclaimer

This is an independent technical documentation and interoperability research project. It is not affiliated with, endorsed by or operated by MovieBox or any other content provider. MovieBox is used as a descriptive reference to the service.

This repository does not host or distribute films, episodes, copyrighted subtitle files or provider credentials. Developers are responsible for obtaining authorization for API access and media use, following applicable terms and laws, and respecting access controls. No guarantee of upstream availability or compatibility is made.

---

Maintained by [itzSNSR](https://github.com/itzSNSR). Follow the [changelog](CHANGELOG.md) for documentation updates.
