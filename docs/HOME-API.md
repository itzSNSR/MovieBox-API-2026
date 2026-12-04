# Home catalog API

**Status:** TV provider behavior source-reviewed; upstream results and live catalog availability are not independently certified.
**Scope:** The TV local `GET /api/home` response, home-section generation and fixture behavior.

The home route returns groups of normalized content cards, not one flat ordered list. The TV provider combines several bounded catalog sources, filters by type and optional OTT metadata, removes duplicate title IDs, then emits only non-empty sections.

```mermaid
flowchart TD
    A[GET /api/home parameters] --> B[Validate and normalize]
    B --> C[Fetch trending]
    B --> D[Fetch movie category]
    B --> E[Fetch series category]
    B --> F[Fetch ranking on page 1]
    C --> G[Normalize cards]
    D --> G
    E --> G
    F --> G
    G --> H[Type filter and dedupe by id]
    H --> I[Language / OTT classification]
    I --> J[latest, trending, malayalam, movies, series]
```

## Local request and response

```bash
curl "http://127.0.0.1:8787/api/home?page=1&pageSize=20&type=all"
```

The route accepts `page` (1–500), `pageSize` (1–40, default 20), `type` (`all`, `movies`, `series`), `ott` (configured filter ID) and `lang` (up to 8 characters). The TV router accepts `lang`, but the inspected adapters do not promise identical handling for it.

Synthetic fixture response:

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
          "year": "2024",
          "rating": null,
          "isTvShow": false,
          "duration": "90 min",
          "language": "Malayalam",
          "languages": ["Malayalam", "English"],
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

## Sections and classification

The source adapter can return `latest`, `trending`, `malayalam`, `movies` and `series`. It fetches ranking only for page 1 and forms latest releases from ranking plus category results. Trending is fetched separately. The `type` filter applies to latest and trending pools; Malayalam is derived from titles whose normalized language metadata matches the configured Malayalam aliases (`malayalam`, `mal`, `ml`). The source does not guess language from a title string.

OTT badges are optional enrichment from TMDB. A badge is attached only for a reliable match and the configured region; when the metadata API is not configured, an explanatory `ottUnavailable` message can be returned. OTT filter IDs in the source are `netflix`, `prime`, `hotstar` and `appletv`. They are metadata classifications, not proof of subscription or playback rights.

`toCard` normalizes provider title, artwork, year, rating, type, duration and audio-language metadata. Artwork selection prefers the available poster/cover variants. Release date is reduced to a four-digit year where present; zero rating and duration values are treated as unknown. Cards without a usable ID are dropped.

## Pagination, duplicates and fixture behavior

The TV provider requests page-sized catalog data and deduplicates aggregated sections by stable card ID. Its `hasMore` is inferred from whether a filtered result pool reaches the requested page size; it is not authoritative provider pagination metadata. Results are grouped independently, so the same title may appear in multiple sections by design. An empty section is omitted.

The fixture provider is explicitly selected with `CVTV_PROVIDER=fixture`. It builds deterministic latest, trending and Malayalam sections from synthetic records, applies requested type and OTT filters, and returns `provider: "fixture"` and `fixture: true`. It is not selected automatically when live configuration fails.

## Errors, limits and regression cases

Invalid `type` and unrecognized `ott` values return HTTP 400 (`bad_type`, `bad_ott`). Missing provider configuration returns HTTP 503. If all catalog pools are empty, the TV adapter reports `empty_catalogue` (502) or propagates a provider failure rather than claiming successful empty data. Exact upstream completeness and global total are unknown.

Test type filtering for movies and series; repeated IDs across pools; missing IDs/posters; zero/unknown ratings; Malay aliases and non-Malay titles; page 1 versus later ranking behavior; OTT filtering with and without metadata configuration; and the fixture marker. Verify duplicates are removed within a section while legitimate cross-section appearances remain.

**Verified:** The sections and normalization are implemented in `home`, `fetchTrending`, `fetchCategory`, `fetchRanking`, `dedupe`, `isLanguage`, `toCard` and `applyOtt`.
**Proposed:** Provider-supplied cursors or totals would improve pagination; they are not currently exposed as a verified home contract.

## Source references

- [TV router `api.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js) — local parameters and response caching.
- [TV provider `moviebox.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) — `home`, `fetchTrending`, `fetchCategory`, `fetchRanking`, `dedupe`, `isLanguage`, `toCard`.
- [TV configuration](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js) — page defaults, OTT filters and Malayalam aliases.
- [TV fixture `fixture.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/fixture.js) — deterministic section responses.
- [TV provider integration tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/provider.integration.test.js).
