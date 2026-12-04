# Changelog

All significant documentation and configuration-template changes to MovieBox API 2026 are recorded here.

This project uses date-based development entries until an explicit release and versioning scheme is established. The dates below follow GitHub commit timestamps (UTC). They describe documentation changes, not MovieBox application releases or official provider API versions.

**Current status:** source-reviewed documentation; no standalone executable backend, live compatibility certification or completed end-to-end playback test.

## Unreleased — 2026-12-02

### Added

- Detailed development history and links to the corresponding GitHub commits.
- Clear distinction between source-reviewed findings, proposed implementation examples and executed tests.
- Release-readiness criteria and a record of unresolved compatibility questions.
- All thirteen Phase 2 deliverables: eleven endpoint/integration guides, an OpenAPI specification and a separate disclaimer.

### Documentation improvements

#### Search V2

[SEARCH-V2.md](docs/SEARCH-V2.md) — [commit 92950b5](https://github.com/itzSNSR/MovieBox-API-2026/commit/92950b5d632537d6a6aa49e8ff0fa8c2abaf12c3)

- Described the newer POST-based upstream catalog search and the stable TV local GET interface.
- Compared the Android and TV response envelopes and empty-query behavior.
- Documented response collection normalization and deduplication by title ID.
- Identified differences in pagination: Android uses available provider pager metadata; TV estimates additional pages from returned card count.
- Explained exact episode-number matching, title filtering and season/episode identifiers.
- Added illustrative client debounce, stale-response handling and mock transport tests.

#### Version compatibility

[VERSION-COMPATIBILITY.md](docs/VERSION-COMPATIBILITY.md) — [commit 0e8b289](https://github.com/itzSNSR/MovieBox-API-2026/commit/0e8b289e06cee14f5cf94b4efb82fb4cf8d07265)

- Separated application releases, local API revisions and provider-supported versions.
- Recorded five source-reviewed version-related environment variable names.
- Documented the Update App placeholder symptom and the presence of dummy-media handling in the Android and TV sources.
- Added proposed compatibility-state classification, error responses and cache invalidation guidance.
- Clarified that the reported version-update Boolean and latest supported upstream values remain unverified.
- Added supported-update and regression-testing procedures without reproducing access-control bypass methods.

#### Subtitle matching

[SUBTITLE-MATCHING.md](docs/SUBTITLE-MATCHING.md) — [commit 0d37205](https://github.com/itzSNSR/MovieBox-API-2026/commit/0d3720518d84e8db2c5aa41ed813b9f34e4c616d)

- Documented the actual Android episode identity matcher, metadata aliases and filename patterns.
- Explained why episode 2 must not match episode 12 and why season identity matters.
- Described the caption URL ownership guard and its limitations.
- Recorded the language-selection order: explicit Off, preferred language, English and first usable fallback when automatic selection is permitted.
- Added recommended playback-generation checks for stale asynchronous responses.
- Explained SRT/WebVTT timing shifts, negative-time clamping and the minimum cue duration.
- Documented adjusted-caption caching and minute-only WebVTT parser limitations.
- Added synthetic examples and cross-platform regression cases.

#### Public environment template

[example.env](example.env) — [commit 95cc542](https://github.com/itzSNSR/MovieBox-API-2026/commit/95cc542ae23c1d541f755e5f2f4d1d65e836db1e)

- Organized configuration into ten documented sections.
- Added the CVTV_ENV_FILE path override to the source-reviewed inventory.
- Recorded 33 unique environment assignments.
- Retained fixture mode, port 8787 and loopback binding for local development.
- Set the optional metadata region to the source-reviewed default, IN.
- Left private credentials and unverified provider-specific values blank.
- Clarified that hard-coded cache and pagination settings are not environment variables in the reference module.

#### Environment guide

[ENVIRONMENT.md](docs/ENVIRONMENT.md) — [commit 9afc613](https://github.com/itzSNSR/MovieBox-API-2026/commit/9afc61324dadbb455e72a3e35a63d3a957df3d7d)

- Explained all 33 variables individually.
- Documented environment-file syntax, process-level precedence and blank-value behavior.
- Explained explicit fixture selection and the absence of automatic provider fallback.
- Added Windows and Linux setup examples, fixture validation, deployment guidance and troubleshooting.
- Recorded source blob identifiers for the reviewed configuration modules.

#### Testing handbook

[TESTING.md](docs/TESTING.md) — [commit 0f3f711](https://github.com/itzSNSR/MovieBox-API-2026/commit/0f3f711060c86df40b4df3e9040a16483833b574)

- Inventoried existing TV and Android test sources.
- Added suggested Node.js and Gradle commands.
- Expanded API, search, pagination, version, subtitle, timing, network, cache and security test matrices.
- Added original local-only JavaScript regression and HTTP smoke-test examples.
- Added an Android, desktop and TV acceptance matrix marked NOT_RUN.
- Defined release gates and test evidence requirements.

#### Security policy

[SECURITY.md](SECURITY.md) — [commit 4986914](https://github.com/itzSNSR/MovieBox-API-2026/commit/4986914e5c46757f4e6f6d6db85e64690b45f75a)

- Added scope, supported-component status and responsible vulnerability reporting guidance.
- Documented credential protection, repository hygiene and incident response.
- Added API validation, authorization, network restrictions, safe rendering and logging recommendations.
- Added deployment safeguards and security acceptance tests.
- Clarified that private vulnerability reporting enablement and independent security testing have not been verified.

#### Phase 2 developer reference

Added [AUTHENTICATION.md](docs/AUTHENTICATION.md), [REQUEST-ARCHITECTURE.md](docs/REQUEST-ARCHITECTURE.md), [HOME-API.md](docs/HOME-API.md), [MOVIE-DETAILS.md](docs/MOVIE-DETAILS.md), [SEASONS-EPISODES.md](docs/SEASONS-EPISODES.md), [VIDEO-PLAYBACK.md](docs/VIDEO-PLAYBACK.md), [AUDIO-TRACKS.md](docs/AUDIO-TRACKS.md), [QUALITY-SELECTION.md](docs/QUALITY-SELECTION.md), [ERROR-CODES.md](docs/ERROR-CODES.md), [DEPLOYMENT.md](docs/DEPLOYMENT.md), [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md), [openapi.yaml](openapi.yaml) and [DISCLAIMER.md](DISCLAIMER.md).

- Documented server-side authorized session handling and safe mock-authentication tests without publishing credentials or access-control workarounds.
- Covered the local HTTP lifecycle, GET-to-upstream-POST search translation, request validation, response normalization, timeouts, caching and Android/TV differences.
- Added home, title, season/episode, playback, audio, quality, error, deployment and troubleshooting references with synthetic examples and regression cases.
- Added an OpenAPI 3.1 description for the TV local routes, including health, metadata, catalog, playback, channel and registered-media routes.
- Updated README navigation, implementation status, repository tree, source references and completed roadmap entries.
- Verified all 33 public `example.env` assignment names against the reference backend configuration/source.
- Validated `openapi.yaml` with Redocly CLI. Validation passes with one informational warning because the repository has not selected a license; no license was invented.
- Ran the reference TV contract, auth and provider-integration tests: 33 passed, 0 failed. The targeted Android Gradle tests were blocked because plugin `com.android.application:9.1.1` could not be resolved; live provider tests were not run.

### Current limitations

- No standalone runnable provider backend has been added to this repository.
- The exact currently supported upstream version and reported version-update Boolean have not been verified.
- The TV reference mock/fixture test suite passed 33 tests during Phase 2; Android test execution was blocked at plugin dependency resolution and live provider tests remain unrun.
- Newly written curl, player and deployment examples are illustrative and have not been independently executed.
- Live authorized playback and device-level acceptance remain untested.
- No independent penetration test or formal security audit has been performed.
- No private credentials or unauthorized media URLs are included in the public configuration template.

## 2026-12-01 — initial documentation expansion

### README

[README.md](README.md) — [commit 89b0440](https://github.com/itzSNSR/MovieBox-API-2026/commit/89b0440df421072568b40dbde31d14b02ba45b04)

- Expanded the project introduction into a developer handbook.
- Added documentation navigation, architecture, backend development workflow and environment setup.
- Summarized local API routes, new search, version compatibility and subtitle matching.
- Added a development roadmap, source references, security notes and disclaimer.
- Clarified the documentation-only status.

### Backend creation guide

[BACKEND.md](docs/BACKEND.md) — [commit 1b26d9d](https://github.com/itzSNSR/MovieBox-API-2026/commit/1b26d9d766d8f11725ce0f3be3623eba9d310ef3)

- Documented the TV and Android backend architecture and reference source locations.
- Added proposed module layout, provider interface and a standalone synthetic Node.js fixture example.
- Added API examples, response normalization, caching, error handling and deployment guidance.
- Distinguished the illustrative fixture server from the actual TV API contract.

### API reference

[API-REFERENCE.md](docs/API-REFERENCE.md) — [commit 272f44d](https://github.com/itzSNSR/MovieBox-API-2026/commit/272f44d0957ea2691ba96ea25155e520a8b9ea5b)

- Expanded the local route inventory and parameter validation rules.
- Documented health, metadata, home, search, title details, episode and playback response structures.
- Added subtitle and audio descriptor explanations and separately configured live TV metadata.
- Recorded cache and pagination limitations.
- Added JavaScript and Python local catalog request examples and contract checks.

## 2026-12-01 — initial documentation baseline

[Commit b3d583f](https://github.com/itzSNSR/MovieBox-API-2026/commit/b3d583f7af7c75c97a031723d0ef27d5a334035f)

Established the original twelve-file documentation baseline:

- README.md
- docs/BACKEND.md
- docs/API-REFERENCE.md
- docs/SEARCH-V2.md
- docs/VERSION-COMPATIBILITY.md
- docs/SUBTITLE-MATCHING.md
- example.env
- docs/ENVIRONMENT.md
- docs/TESTING.md
- SECURITY.md
- CHANGELOG.md
- .gitignore

The initial baseline documented source-reviewed local API routes, version-related configuration, search behavior, subtitle identity and timing. It did not establish live upstream compatibility.

The repository was initialized in [commit f63ad7e](https://github.com/itzSNSR/MovieBox-API-2026/commit/f63ad7ee8df086f31124a7f920555be609a4cec7).

## Commit history

The following entries were verified against the main-branch GitHub commit history before this changelog update.

| Date (UTC) | Commit | Change |
| --- | --- | --- |
| 2026-12-02 03:03 | [4986914](https://github.com/itzSNSR/MovieBox-API-2026/commit/4986914e5c46757f4e6f6d6db85e64690b45f75a) | Security policy |
| 2026-12-02 03:01 | [0f3f711](https://github.com/itzSNSR/MovieBox-API-2026/commit/0f3f711060c86df40b4df3e9040a16483833b574) | Testing handbook |
| 2026-12-02 02:59 | [9afc613](https://github.com/itzSNSR/MovieBox-API-2026/commit/9afc61324dadbb455e72a3e35a63d3a957df3d7d) | Environment guide |
| 2026-12-02 02:55 | [95cc542](https://github.com/itzSNSR/MovieBox-API-2026/commit/95cc542ae23c1d541f755e5f2f4d1d65e836db1e) | Public environment template |
| 2026-12-02 02:53 | [0d37205](https://github.com/itzSNSR/MovieBox-API-2026/commit/0d3720518d84e8db2c5aa41ed813b9f34e4c616d) | Subtitle matching |
| 2026-12-02 02:49 | [0e8b289](https://github.com/itzSNSR/MovieBox-API-2026/commit/0e8b289e06cee14f5cf94b4efb82fb4cf8d07265) | Version compatibility |
| 2026-12-02 02:45 | [92950b5](https://github.com/itzSNSR/MovieBox-API-2026/commit/92950b5d632537d6a6aa49e8ff0fa8c2abaf12c3) | Search V2 |
| 2026-12-01 05:32 | [272f44d](https://github.com/itzSNSR/MovieBox-API-2026/commit/272f44d0957ea2691ba96ea25155e520a8b9ea5b) | API reference |
| 2026-12-01 05:29 | [1b26d9d](https://github.com/itzSNSR/MovieBox-API-2026/commit/1b26d9d766d8f11725ce0f3be3623eba9d310ef3) | Backend guide |
| 2026-12-01 05:25 | [89b0440](https://github.com/itzSNSR/MovieBox-API-2026/commit/89b0440df421072568b40dbde31d14b02ba45b04) | README |
| 2026-12-01 04:58 | [b3d583f](https://github.com/itzSNSR/MovieBox-API-2026/commit/b3d583f7af7c75c97a031723d0ef27d5a334035f) | Initial documentation |
| 2026-12-01 04:55 | [f63ad7e](https://github.com/itzSNSR/MovieBox-API-2026/commit/f63ad7ee8df086f31124a7f920555be609a4cec7) | Initial repository |

See the [live commit history](https://github.com/itzSNSR/MovieBox-API-2026/commits/main/) for subsequent updates, including this changelog commit.

## Planned work

The following is a proposed roadmap, not a released feature list.

| Planned area | Status |
| --- | --- |
| Expand .gitignore | Completed |
| Authentication and request architecture documentation | Completed |
| Home and title details API guides | Completed |
| Season/episode and playback metadata guides | Completed |
| Audio tracks and quality selection guides | Completed |
| Error codes, deployment and troubleshooting | Completed |
| OpenAPI specification for the local contract | Completed |
| Separate disclaimer document | Completed |
| Runnable original fixture project and automated tests | Planned |
| Authorized upstream compatibility validation | Unverified |

## Changelog maintenance

Future entries should include the date, affected files, summary, linked commits and verification status. Record a fix as implemented only when the affected code has actually changed. Mark test results as PASS, FAIL, BLOCKED or NOT_RUN based on execution, not on source inspection alone.

Do not use the documentation revision to imply a supported MovieBox release. No release tag is created by this changelog update.

---

[Main README](README.md) · [Testing handbook](docs/TESTING.md) · [Security policy](SECURITY.md)
