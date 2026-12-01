# API reference — local HTTP contract

**Review date:** 2026-12-01  
**Status:** Source-reviewed, not live-verified  
**Reference implementation:** CineVault TV (Node.js)

This document describes the client-facing HTTP API in CineVault TV. It is not an official MovieBox API specification. The upstream adapter, local HTTP server and consuming application are separate components.

Examples use synthetic titles and identifiers. No live provider credentials or playable media links are included. A compatible fixture server must be running before executing the example requests.

## Contents

1. Base URL and request conventions
2. Endpoint index
3. Common parameters and validation
4. Health and provider metadata
5. Home and catalog sections
6. Title search
7. Title details
8. Seasons and episodes
9. Playback response contract
10. Subtitle and audio models
11. Separately configured live TV metadata
12. Error handling
13. Caching and pagination
14. Client integration examples
15. Contract verification checklist
16. Source references

## 1. Base URL and request conventions

The TV configuration defaults to port 8787. For local development, bind the server to loopback:

```text
http://127.0.0.1:8787
```

The Android reference uses a different embedded server, defaulting to port 3000. Do not assume the Android and TV route names or payloads are interchangeable.

All catalog routes below use GET and URL query parameters. The TV HTTP server also accepts HEAD; HEAD behavior should be tested before relying on it for individual endpoints.

Use percent-encoded query values. For JSON consumers, request application/json and check HTTP status before attempting to render the result.

```http
GET /api/search?q=Demo%20Series&page=1&pageSize=20 HTTP/1.1
Host: 127.0.0.1:8787
Accept: application/json
```

The local server is not itself an authorization system. Protect externally exposed deployments with appropriate access controls. Upstream authorization must be handled by a supported, authorized provider integration on the server.

## 2. Endpoint index

| Method | Path | Required query parameters | Purpose |
| --- | --- | --- | --- |
| GET | /api/health | None | Service and provider readiness |
| GET | /api/meta | None | Provider capabilities and metadata |
| GET | /api/home | None | Catalog sections |
| GET | /api/search | q | Search titles |
| GET | /api/details | id | Detailed title metadata |
| GET | /api/episodes | id | Season and episode metadata |
| GET | /api/playback | id | Authorized playback metadata |
| GET | /api/channels | None | Separately configured channel catalog |
| GET | /api/channel | id | Metadata for an available configured channel |

The TV server has additional media-handling internals. Those are outside this catalog contract and are not a general-purpose remote URL proxy interface.

## 3. Common parameters and validation

The reference router defines the following rules.

| Parameter | Default | Accepted range or format |
| --- | --- | --- |
| page (home) | 1 | Integer clamped to 1–500 |
| page (search) | 1 | Integer clamped to 1–200 |
| pageSize | 20 | Integer clamped to 1–40 |
| type | all | all, movies, series |
| q (search) | None | Nonempty after sanitization; truncated to 80 characters |
| id | None | 1–64 characters: letters, digits, underscore, dot, colon, hyphen |
| ott | Empty | Configured platform filter identifier |
| lang | Empty | Up to 8 characters, lowercased |
| season (episodes) | First available | Supplied value clamped to 1–200 |
| season (playback) | 1 | Integer clamped to 1–200 |
| episode | 1 | Integer clamped to 1–5000 |
| quality | Empty | Up to 24 characters from letters, digits, spaces and selected punctuation |
| resourceId | Omitted | Same identifier format as id |
| audioSubjectId | Omitted | Same identifier format as id |

### Numeric parsing

The reference uses JavaScript parseInt with radix 10. Non-numeric values return the configured fallback; parsed values outside the permitted range are clamped.

Examples:

| Input | Search page result |
| --- | --- |
| Missing | 1 |
| abc | 1 |
| 0 | 1 |
| 201 | 200 |
| 5abc | 5 |

A stricter replacement backend may reject malformed numbers instead. The illustrative server in [BACKEND.md](BACKEND.md) deliberately uses stricter validation, so its negative test expectations differ.

### Text handling

The reference truncates input to the permitted length, replaces ASCII control characters with spaces and trims leading/trailing whitespace.

Use URLSearchParams or an equivalent encoder instead of assembling raw query strings.

### Identifier handling

The local identifier rule is:

```text
^[A-Za-z0-9_.:-]{1,64}$
```

Passing this syntax check does not prove that a title, episode, resource or audio selection exists or that access is authorized. The adapter must validate relationships and permissions separately.

## 4. Health and provider metadata

### GET /api/health

Use health to determine whether the local server is responding and whether its selected provider reports usable configuration.

```bash
curl "http://127.0.0.1:8787/api/health"
```

Illustrative fixture response:

```json
{
  "ok": true,
  "app": "CineVault TV",
  "version": 1,
  "provider": "fixture",
  "demo": true,
  "configured": true,
  "missing": [],
  "ottEnabled": true,
  "serverTime": "2026-12-01T00:00:00.000Z"
}
```

| Field | Meaning |
| --- | --- |
| ok | Local HTTP health result |
| app | Server application name |
| version | Local API/application indicator, not the upstream MovieBox version |
| provider | Selected provider identifier |
| demo | Whether the adapter is a demonstration |
| configured | Whether required configuration is present according to the adapter |
| missing | Missing configuration entries, when reported |
| ottEnabled | Whether platform metadata filtering is enabled |
| serverTime | Server-generated ISO timestamp |

An HTTP 200 with ok=true does not prove live upstream availability. In particular, configured=false indicates the provider is not ready even though the local server responds.

Do not expose sensitive configuration values in health responses.

### GET /api/meta

Returns the active provider's metadata directly. The inspected fixture metadata includes provider, demo, configured, missing, ottFilters, ottEnabled and a descriptive note.

```bash
curl "http://127.0.0.1:8787/api/meta"
```

The contents of ottFilters and additional fields depend on the adapter and configuration. Clients should tolerate unknown fields and absent optional capabilities.

## 5. Home and catalog sections

### GET /api/home

Retrieves grouped catalog cards, not a single flat search result.

```bash
curl "http://127.0.0.1:8787/api/home?page=1&pageSize=20&type=all"
```

| Parameter | Required | Description |
| --- | --- | --- |
| page | No | Page number, default 1 |
| pageSize | No | Requested page size, default 20 |
| type | No | all, movies or series |
| ott | No | Configured platform classification filter |
| lang | No | Language filter input |

The router accepts lang, but its exact filtering behavior depends on the selected adapter. Do not assume every accepted parameter is implemented identically in fixture and live modes.

Example synthetic response shaped like the fixture home result:

```json
{
  "sections": [
    {
      "id": "latest",
      "title": "Latest Releases",
      "items": [
        {
          "id": "demo-film",
          "name": "Demo Film",
          "poster": null,
          "year": "2026",
          "rating": null,
          "isTvShow": false,
          "duration": "90 min",
          "language": "English",
          "languages": ["English"],
          "ott": null
        }
      ]
    }
  ],
  "page": 1,
  "hasMore": false,
  "provider": "fixture",
  "fixture": true
}
```

Section IDs and labels are adapter-dependent. The reference includes latest, trending and language-based sections. An empty section can be omitted. A title may legitimately appear in multiple sections.

For source-reviewed external adapter behavior, the implementation combines catalog results from multiple reads, normalizes and deduplicates them, and reports configuration or authorization failures rather than silently claiming that the catalog is empty.

### Shared catalog card model

| Field | Typical type | Meaning |
| --- | --- | --- |
| id | string | Opaque title identifier |
| name | string | Display title |
| poster | string or null | Artwork reference |
| year | string or null | Four-digit release year when known |
| rating | string or null | Rating display value |
| isTvShow | boolean | Series indicator |
| duration | string or null | Display duration |
| language | string or null | Primary display language |
| languages | array of strings | Available language labels, limited to six in the card mapper |
| ott | string or null | Optional platform classification |

The inspected adapter normalizes absent names to Untitled and zero duration/rating values to unknown where applicable. It drops cards without IDs. Do not infer entitlement to view a title from its catalog presence or OTT classification.

## 6. Title search

### GET /api/search

```bash
curl --get "http://127.0.0.1:8787/api/search" --data-urlencode "q=Demo Series" --data-urlencode "page=1" --data-urlencode "pageSize=20"
```

| Parameter | Required | Default |
| --- | --- | --- |
| q | Yes | None |
| page | No | 1 |
| pageSize | No | 20 |

The local route does not expose a type filter, OTT filter, language filter or suggestion operation for search.

Example response:

```json
{
  "items": [
    {
      "id": "demo-series",
      "name": "Demo Series",
      "poster": null,
      "year": "2026",
      "rating": null,
      "isTvShow": true,
      "duration": null,
      "language": "English",
      "languages": ["English"],
      "ott": null
    }
  ],
  "page": 1,
  "hasMore": false,
  "total": 1,
  "provider": "fixture",
  "fixture": true
}
```

### New search versus older implementations

The source-reviewed TV provider's newer upstream implementation uses a POST body containing keyword, page and pageSize rather than the older GET query approach. The client-facing route remains GET /api/search.

This is an important architectural distinction: clients should not implement upstream authentication or version-specific transport logic themselves. See [SEARCH-V2.md](SEARCH-V2.md). The provider's current acceptance of the newer request has not been independently verified.

### Pagination limitations

The inspected external adapter reports total as the number of normalized cards in the current page and infers hasMore from whether the returned page is full. It is not a verified global count.

The inspected fixture search returns all matching cards, echoes the requested page, and sets hasMore=false. It does not slice results using pageSize. A replacement fixture may deliberately implement more complete pagination, but that is different from the reference.

Do not use total to calculate a definitive page count across adapters without an explicit contract guaranteeing that meaning.

### Empty results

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

This is a successful search with no matches. A blank q instead produces HTTP 400 with bad_query. An upstream authorization or service error should be presented as an error rather than this empty response.

## 7. Title details

### GET /api/details

```bash
curl "http://127.0.0.1:8787/api/details?id=demo-series"
```

The route validates id and returns a normalized subject object. If the provider returns no matching subject, the router responds with HTTP 404 and not_found.

Example synthetic response:

```json
{
  "id": "demo-series",
  "name": "Demo Series",
  "poster": null,
  "year": "2026",
  "rating": null,
  "isTvShow": true,
  "duration": null,
  "language": "English",
  "languages": ["English"],
  "ott": null,
  "description": "An original example used for API documentation.",
  "backdrop": null,
  "genres": ["Adventure"],
  "audioLanguages": [
    {
      "language": "English (Original)",
      "subjectId": "demo-series",
      "resourceId": null,
      "original": true
    }
  ],
  "seasons": [
    { "season": 1, "episodeCount": 3 }
  ],
  "demo": true
}
```

Details extend the catalog card with:

| Field | Meaning |
| --- | --- |
| description | Full title description |
| backdrop | Larger artwork reference |
| genres | Normalized genre labels |
| audioLanguages | Available audio-version metadata |
| seasons | Season number and episode count summaries |

The fixture adapter additionally sets demo=true. Do not require that marker for every real adapter response.

An empty seasons array does not by itself prove a title is a movie; use isTvShow and the available metadata together. Season counts may be incomplete and are not a guarantee that every episode is playable.

## 8. Seasons and episodes

### GET /api/episodes

```bash
curl "http://127.0.0.1:8787/api/episodes?id=demo-series&season=1"
```

| Parameter | Required | Meaning |
| --- | --- | --- |
| id | Yes | Series identifier |
| season | No | Selected season number |

Omitting season passes an internal zero sentinel to the adapter so it can choose the first available season. Supplying a season uses the numeric range 1–200; the route does not offer a separate public season-zero request.

Example synthetic response:

```json
{
  "id": "demo-series",
  "name": "Demo Series",
  "seasons": [
    { "season": 1, "episodeCount": 3 }
  ],
  "season": 1,
  "episodes": [
    { "episode": 1, "title": "Pilot", "duration": "24 min" },
    { "episode": 2, "title": "Second Chapter", "duration": "25 min" },
    { "episode": 12, "title": "Twelfth Chapter", "duration": "" }
  ],
  "fixture": true
}
```

An episode belongs to its enclosing season and title. The normalized episode object uses episode, title and duration. Unlike the illustrative lab server in BACKEND.md, the inspected TV normalizer does not include a season property on every episode object.

The source normalizer accepts numeric lists, comma-separated episode numbers and object metadata. It sorts by numeric episode value. Its count-based fallback creates placeholder episode records with a maximum of 400 entries. This fallback does not establish actual episode availability and may be incomplete for long-running series.

Never assume that an array position is an episode number. For example, the third record above represents episode 12, not episode 3.

### Local episode filtering

Android's EpisodeSearch utility filters already loaded metadata by title or exact season/episode number. This is distinct from catalog search and does not require another network request.

Examples: 2, EP 2, Episode 2, S01E02, 1x02, or a title fragment. Episode 2 must not match episode 12 merely because both contain the digit 2.

## 9. Playback response contract

### GET /api/playback

This route is intended to provide normalized playback metadata for content that the application is authorized to access. A catalog identifier alone is not proof of permission to play content.

| Parameter | Required | Default |
| --- | --- | --- |
| id | Yes | None |
| season | No | 1 |
| episode | No | 1 |
| quality | No | Empty preference |
| resourceId | No | Omitted |
| audioSubjectId | No | Omitted |

Resource and audio identifiers must belong to the requested title and the relevant authorized selection. Syntax validation is insufficient to establish those relationships.

The reference normalizes stream choices and captions into a client-facing object. The following example is a **schema illustration only**, with empty media collections; it is not a successful playable response from the existing adapter:

```json
{
  "id": "demo-series",
  "name": "Demo Series",
  "isTvShow": true,
  "season": 1,
  "episode": 2,
  "live": false,
  "provider": "fixture",
  "fixture": true,
  "streams": [],
  "subtitles": [],
  "audioLanguages": [],
  "audioSubjectId": "demo-series"
}
```

| Field | Meaning |
| --- | --- |
| id, name | Title identity |
| isTvShow | Movie versus series distinction |
| season, episode | Selected episode identity; fixture movies return zero for both |
| live | Live-stream indicator |
| provider, fixture | Adapter and demonstration status |
| streams | Available authorized stream descriptors |
| subtitles | Available caption descriptors |
| audioLanguages | Available audio-version choices |
| audioSubjectId | Selected audio subject identity |

The reference fixture returns null when no streams are available; the router converts that into HTTP 404. An empty array in the schema illustration must not be interpreted as successful playback.

### Stream descriptor model

The inspected normalizer emits quality, url, size and language. It flattens nested resolution metadata, deduplicates by URL and sorts choices by quality rank.

Treat quality labels as descriptive metadata rather than proof of codec, container, resolution or compatibility. Validate the actual media format using authorized test media. Never log or publish sensitive media URLs.

### Update App and unsupported versions

If a response is an update notice rather than the requested media, the client should treat it as a compatibility error. Do not play it as a movie or cache it as successful playback. Update the integration through supported provider mechanisms.

The exact current upstream version requirements and the reported version-update Boolean remain unverified. See [VERSION-COMPATIBILITY.md](VERSION-COMPATIBILITY.md).

## 10. Subtitle and audio models

### Subtitle descriptor

The reference fixture returns subtitle objects with language, lang, url and format.

| Field | Meaning |
| --- | --- |
| language | Human-readable language name |
| lang | Language code or label |
| url | Authorized caption resource reference |
| format | Caption format, such as srt or vtt |

The fixture guesses VTT by the filename suffix and otherwise labels the result SRT; a production adapter should validate the actual format.

Always associate subtitles with the title and episode that produced them. Android's source-reviewed matcher uses explicit season/episode metadata, filename references and verified current-resource association for unlabeled captions. It also rejects reused caption URLs across different episodes.

Normalize language labels before player selection. Persist language preference, not old subtitle URLs. On episode changes, discard obsolete responses and obtain episode-specific captions.

The TV response schema alone does not establish that all Android subtitle safeguards have been ported to the TV adapter. See [SUBTITLE-MATCHING.md](SUBTITLE-MATCHING.md).

### Audio descriptor

The title-details normalizer emits language, subjectId, resourceId and original. The inspected fixture playback audio list emits language, subjectId and original without resourceId.

A dubbed version may have a distinct content identifier rather than being a track within the same media file. Do not assume that switching language means switching a track locally; use the authorized media model and validate title/episode identity.

## 11. Separately configured live TV metadata

The reference TV backend includes a channel catalog configured independently of MovieBox's movie/series catalog.

### GET /api/channels

Optional parameters:

| Parameter | Limit | Meaning |
| --- | --- | --- |
| country | 6 characters | Uppercased country filter |
| category | 40 characters | Channel category |
| q | 60 characters | Channel-name search |

Response contains countries, categories, channels, provider and a note. Channel records contain id, name, logo, category and country.

### GET /api/channel

Accepts a configured channel id and returns channel playback metadata if available, otherwise 404. The inspected channel result contains id, name, live, hls, streams, subtitles and audioLanguages.

No channel URLs or access methods are documented here. Distribution rights, regional availability and provider restrictions apply independently of the local catalog. These routes are not part of an official MovieBox public API.

## 12. Error handling

The local server uses this response envelope:

```json
{
  "error": {
    "code": "bad_query",
    "message": "Search text is required"
  }
}
```

### Source-observed local errors

| Code | HTTP status | Condition |
| --- | --- | --- |
| bad_query | 400 | Empty search query |
| bad_id | 400 | Missing or syntactically invalid ID |
| bad_type | 400 | Unknown content type |
| bad_ott | 400 | Unrecognized configured platform filter |
| bad_quality | 400 | Invalid quality preference |
| not_found | 404 | Unknown route or unavailable result |
| method_not_allowed | 405 | HTTP method not supported |
| rate_limited | 429 | Server rate limit reached |
| empty_catalogue | 502 | External adapter reports no usable catalog for the requested filter |

The source also handles provider_not_configured and provider_unauthorized. Their exact status and diagnostic details should be checked against the selected adapter rather than guessed.

UPSTREAM_UPDATE_REQUIRED is a **proposed** normalized code, not a verified existing provider code.

### Client behavior

- Handle non-2xx status before consuming success fields.
- Show invalid input errors without automatic retries.
- Respect authorization failures, provider limits and Retry-After.
- Use bounded retry only for appropriate transient failures.
- Never turn an error payload into an empty catalog or playable video.

## 13. Caching and pagination

Source-reviewed TV cache configuration:

| Setting | Value |
| --- | --- |
| Default cache TTL | 120,000 ms |
| Maximum cache entries | 160 |
| Default page size | 20 |
| Maximum page size | 40 |

The router stores successful results in a bounded Map. It uses endpoint-specific keys based on relevant parameters; oldest inserted entries are removed when the configured limit is reached. This should not be described as a fully implemented LRU cache.

The playback key includes a 15-second time bucket, which collapses rapid repeated requests. The shared cache expiry is still 120 seconds; the bucket is not an independent 15-second expiry.

Production improvements should include a separate playback expiry policy, permission-aware cache isolation and invalidation on version or account changes. Never cache unauthorized or update-notice responses as successful media.

## 14. Client integration examples

### JavaScript: safe local catalog client

```js
const BASE = 'http://127.0.0.1:8787';

async function searchCatalog(q, page = 1, signal) {
  const url = new URL('/api/search', BASE);
  url.searchParams.set('q', q);
  url.searchParams.set('page', String(page));
  url.searchParams.set('pageSize', '20');

  const timeout = AbortSignal.timeout(10000);
  const response = await fetch(url, {
    headers: { Accept: 'application/json' },
    signal: signal ? AbortSignal.any([signal, timeout]) : timeout
  });
  const data = await response.json();

  if (!response.ok) {
    throw new Error(data.error?.message || 'Catalog request failed');
  }
  if (!Array.isArray(data.items)) {
    throw new Error('Unexpected search response');
  }
  return data;
}
```

This example assumes a modern runtime supporting AbortSignal.timeout and AbortSignal.any. Browser clients also require an appropriate CORS policy when using a different origin.

### Python: standard-library local search

```python
import json
from urllib.parse import urlencode
from urllib.request import urlopen
from urllib.error import HTTPError

base = "http://127.0.0.1:8787"
query = urlencode({"q": "demo", "page": 1, "pageSize": 20})

try:
    with urlopen(f"{base}/api/search?{query}", timeout=10) as response:
        data = json.load(response)
        for item in data.get("items", []):
            print(item.get("id"), item.get("name"))
except HTTPError as exc:
    print("Catalog request failed:", exc.code)
```

These examples use local metadata endpoints only and require no provider credentials.

## 15. Contract verification checklist

These are source-derived expected behaviors, not recorded results of live testing.

| Test | Expected outcome |
| --- | --- |
| GET /api/health | 200, local readiness metadata |
| GET /api/search?q= | 400, bad_query |
| GET /api/search?q=demo&page=abc | Falls back to page 1 in the reference router |
| GET /api/search?q=demo&pageSize=999 | Adapter receives pageSize 40 |
| GET /api/home?type=invalid | 400, bad_type |
| GET /api/details | 400, bad_id |
| GET /api/details?id=unknown | 404 if no matching title |
| GET /api/episodes with unknown series | 404 if adapter returns null |
| GET /api/playback with unavailable authorized media | 404 if adapter returns null |
| GET /api/unknown | 404, not_found |
| POST /api/search | 405, method_not_allowed |
| Caption for episode 12 when playing episode 2 | Rejected by Android episode matcher |

Before releasing a compatible backend, verify response schemas against fixtures, test every error case, test supported version updates, and use only licensed or public-domain media for controlled playback tests. The tutorial server in BACKEND.md has deliberately simplified models and stricter input validation.

## 16. Source references

The following source locations underpin this document:

- [TV HTTP router](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js)
- [TV configuration](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js)
- [TV HTTP server](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/server.js)
- [TV fixture provider](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/fixture.js)
- [TV provider normalization and adapter](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js)
- [TV contract tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/contract.test.js)
- [Android episode search](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/EpisodeSearch.kt)
- [Android subtitle matcher](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitleEpisodeMatcher.kt)

These links follow the reference repositories' main branches and can change. Future revisions should pin exact source commits and record executed test results.

A machine-readable OpenAPI specification is planned separately.

---

[Main README](../README.md) · [Backend creation](BACKEND.md) · [Search V2](SEARCH-V2.md) · [Version compatibility](VERSION-COMPATIBILITY.md) · [Subtitle matching](SUBTITLE-MATCHING.md)
