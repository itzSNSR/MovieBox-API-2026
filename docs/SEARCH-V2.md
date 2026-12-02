# Search V2 — catalog and episode search

**Source review:** December 2, 2026  
**Reference platforms:** CineVault TV (Node.js), CineVault Android (Kotlin)  
**Status:** Source-reviewed; live upstream compatibility and the examples below have not been execution-tested.

This guide explains the newer catalog search architecture, the local request/response contract, normalization, pagination, and the separate local episode-search algorithm. It is an independent developer reference, not an official MovieBox API specification.

## Contents

1. Search architecture
2. Old versus newer search
3. TV local request contract
4. Android local request contract
5. Request translation
6. Response normalization
7. Pagination and known differences
8. Search errors and troubleshooting
9. Client implementation
10. Search history and suggestions
11. Local episode search
12. Regression tests
13. Source references

## 1. Search architecture

```mermaid
flowchart TD
    A[User enters title] --> B[Debounce and validate]
    B --> C[Local HTTP search API]
    C --> D[Query-aware cache]
    D --> E[Authorized provider adapter or fixture]
    E --> F[Normalize cards]
    F --> G[Deduplicate by content ID]
    G --> H[Return pagination metadata]
    H --> I[Render results for active query]
```

Search should be treated as a catalog operation. It retrieves metadata, not playback permission, credentials or media URLs. Opening a result is a separate operation using its stable title ID.

Keep transport changes inside the provider adapter so Android, desktop and TV interfaces can continue consuming their own local contracts.

## 2. Old versus newer search

The inspected TV provider adapter contains an explicit change from the older GET-query approach to an upstream POST operation with a JSON body.

| Layer | Older approach | Newer reference implementation |
| --- | --- | --- |
| Upstream transport | GET query | POST JSON |
| Search text | Query parameter | keyword in request body |
| Pagination | Query parameters | page and pageSize in body |
| Authentication | Provider-dependent | Authorized authentication required |
| TV client interface | GET /api/search | GET /api/search remains unchanged |

The source establishes how the current code is written, not that the external service accepts it today. Do not assume an older request is still supported or that the newer request works without authorization.

A local HTTP GET does not mean the server must also issue GET upstream. This is the purpose of the adapter boundary.

## 3. TV local request contract

Base URL in local development:

```text
http://127.0.0.1:8787
```

Endpoint: GET /api/search

| Parameter | Required | Default | Validation |
| --- | --- | --- | --- |
| q | Yes | None | Truncated to 80 characters, ASCII control characters replaced, trimmed |
| page | No | 1 | Integer parsed and clamped to 1–200 |
| pageSize | No | 20 | Integer parsed and clamped to 1–40 |

The TV route uses parseInt; invalid numeric input uses the default and out-of-range numbers are clamped. A partially numeric string such as 5abc parses as 5. A stricter replacement implementation may reject such input, but that would be a contract change.

The route does not implement type, language, OTT or suggestion filters for title search. Those should not be advertised as supported query parameters.

### Example request

```bash
curl --get "http://127.0.0.1:8787/api/search" \
  --data-urlencode "q=Demo Series" \
  --data-urlencode "page=1" \
  --data-urlencode "pageSize=20"
```

Requires a compatible local fixture server. The documentation repository itself does not ship an executable backend.

### Example response

Synthetic example of the TV response envelope:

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

A client should use id to navigate to local title details, not infer media availability from a card. The fixture marker applies to demonstration data.

## 4. Android local request contract

The inspected Android embedded server handles /search and a compatibility alias used by its client. Its default port is 3000.

The Android handler accepts page and pageSize, with perPage as a fallback alias. It defaults to page 1 and page size 20. Page is coerced to at least 1; page size is clamped to 1–40.

Unlike the TV router, the Android handler deliberately returns an empty successful result for a blank query, so the consuming interface can clear search results.

### Android response envelope

Synthetic shape based on the handler:

```json
{
  "code": 0,
  "data": {
    "items": [],
    "list": [],
    "page": 1,
    "hasMore": false,
    "total": 0
  }
}
```

items and list expose the same normalized result collection. They should not be concatenated, because that would duplicate results.

### Comparison

| Behavior | TV router | Android embedded server |
| --- | --- | --- |
| Local default port | 8787 | 3000 |
| Success envelope | Flat JSON | code and data wrapper |
| Empty query | HTTP 400, bad_query | HTTP 200, empty collection |
| Default page size | 20 | 20 |
| Maximum page size | 40 | 40 |
| perPage alias | Not used by local TV search | Supported fallback |
| Maximum page number | 200 | No upper cap in inspected search branch |
| Pagination source | Normalized page length | Provider pager when usable, otherwise page length |

For a cross-platform client, normalize these envelope differences at a single boundary. Do not treat every provider response as the TV schema.

## 5. Request translation

The source-reviewed newer TV adapter converts a local search operation into a POST JSON operation for the authorized upstream provider.

Conceptual request body using synthetic data:

```json
{
  "keyword": "Demo Series",
  "page": 1,
  "pageSize": 20
}
```

Field mapping:

| Local field | Adapter field |
| --- | --- |
| q | keyword |
| page | page |
| pageSize | pageSize |

The current adapter expects provider-specific authorization and service configuration. Use the service's supported access documentation and credentials you are authorized to use. This guide does not supply private signing values, device impersonation configuration or a live upstream request recipe.

### Test the translation without the external service

An original adapter-contract example using a supplied mock transport:

```js
async function searchViaAdapter(params, transport) {
  const { q, page, pageSize } = params;
  return transport({
    operation: 'catalog.search',
    method: 'POST',
    body: {
      keyword: q,
      page,
      pageSize
    }
  });
}
```

The transport in this example is an application abstraction, not an official provider SDK. A test double can capture the body and return synthetic catalog data without any network connection.

## 6. Response normalization

The TV provider's cardsFrom function looks for collections in the following order:

1. data.list
2. data.items
3. data.subjects
4. data.sections
5. data itself, when it is an array

The source handles collections containing direct cards, entries with a subject object and sections containing items. It stops after the first candidate pool that yields raw entries, then maps and deduplicates them.

A subtle limitation: a pool with entries that fail normalization can prevent a later valid pool from being considered. The implementation does not first validate every pool before choosing. The Android handler similarly chooses its first nonempty raw pool, although it additionally unwraps subject objects inside nested items.

### Synthetic input

```json
{
  "data": {
    "sections": [
      {
        "items": [
          { "subjectId": "demo-1", "title": "Demo Film" },
          { "subjectId": "demo-1", "title": "Demo Film" },
          { "subjectId": "demo-2", "title": "Demo Series" }
        ]
      }
    ]
  }
}
```

A normalized result should contain two distinct title IDs.

### Recommended robust normalizer

The following original JavaScript example demonstrates collection extraction and basic card mapping for synthetic fixtures. It intentionally improves some edge cases rather than reproducing every behavior of the reference implementation.

```js
function isRecord(value) {
  return value !== null &&
    typeof value === 'object' &&
    !Array.isArray(value);
}

function unwrapCard(value) {
  if (!isRecord(value)) return null;
  return isRecord(value.subject) ? value.subject : value;
}

function normalizeBasicCard(value) {
  const raw = unwrapCard(value);
  if (!raw) return null;

  const id = String(raw.subjectId ?? raw.id ?? '').trim();
  if (!id) return null;

  return {
    id,
    name: String(raw.title || raw.name || 'Untitled')
  };
}

function normalizeSearchCards(payload) {
  const data = payload?.data;
  const pools = [
    data?.list,
    data?.items,
    data?.subjects,
    data?.sections,
    Array.isArray(data) ? data : null
  ];

  for (const pool of pools) {
    if (!Array.isArray(pool)) continue;

    const rawItems = pool.flatMap((entry) =>
      Array.isArray(entry?.items) ? entry.items : [entry]
    );

    const unique = new Map();
    for (const entry of rawItems) {
      const card = normalizeBasicCard(entry);
      if (card && !unique.has(card.id)) {
        unique.set(card.id, card);
      }
    }

    if (unique.size > 0) return [...unique.values()];
  }

  return [];
}
```

Unlike the inspected reference, this example continues to later pools if an earlier pool contains no valid cards. It also unwraps nested subjects consistently. The example maps only id and name; a complete compatible card must also map the fields described in [API-REFERENCE.md](API-REFERENCE.md).

Never deduplicate by display title alone. Two unrelated films may share a name, and dubbed versions may have distinct identifiers. Maintain provider identity alongside content ID when combining catalogs.

## 7. Pagination and known differences

### TV external adapter

The inspected TV provider returns:

- items: normalized and deduplicated cards
- page: requested page
- hasMore: true when the normalized card count is at least pageSize
- total: count of cards on that page
- provider: adapter identifier

This total is not a verified global result count. A page can become shorter after deduplication or filtering even when the upstream provider has further pages. The full-page heuristic may therefore miss results.

### Android adapter

The Android handler checks data.pager for hasMore and totalCount. When these fields cannot be parsed, it falls back to the same card-count heuristic.

Consequently, Android can have a more accurate load-more indicator than TV when valid pager metadata exists. Conversely, if an upstream pager is absent or incorrect, the fallback remains imperfect.

### TV fixture behavior

The existing fixture adapter returns every matching item, echoes page and sets hasMore=false. It does not actually slice its search results by pageSize.

The original tutorial server in BACKEND.md does implement real fixture pagination, which is a deliberate difference.

### Example page merge

```js
function mergePages(existing, incoming) {
  const byId = new Map(existing.map((card) => [card.id, card]));

  for (const card of incoming) {
    if (card?.id && !byId.has(card.id)) {
      byId.set(card.id, card);
    }
  }

  return [...byId.values()];
}
```

Recommended behavior:

- Reset page and results when the query changes.
- Prevent simultaneous requests for the same page.
- Preserve existing cards if a later page fails.
- Stop loading if the adapter explicitly reports no more results.
- Detect repeated pages with no new IDs rather than requesting indefinitely.
- Distinguish an unknown global total from a known zero count.
- Keep the cache and pagination state scoped to the query and selected provider.

## 8. Search errors and troubleshooting

### Empty input

TV response for an empty search:

```json
{
  "error": {
    "code": "bad_query",
    "message": "Search text is required"
  }
}
```

HTTP status: 400.

Android instead returns a successful empty collection. A client can avoid the discrepancy by clearing local state without sending an empty query.

### Android provider errors

The inspected Android handler accepts numeric response codes 0, 1 and 200 as success; other recognized numeric codes produce a local 502 error. An exception also returns a 502 response.

```json
{
  "code": 502,
  "message": "Search provider unavailable"
}
```

The handler's behavior when a provider code is missing or cannot be parsed is different from an explicit failure code: it attempts normalization. A production adapter should validate the expected response envelope rather than assume every non-error-looking payload is valid.

### Troubleshooting matrix

| Symptom | Likely area to investigate |
| --- | --- |
| Empty search rejected | Local query validation |
| TV works, Android fails | Different client route, response envelope, configuration or adapter revision |
| Android works, TV fails | TV adapter revision, normalization or local configuration |
| First page works, load more stops | pageSize mismatch, pager handling, deduplication |
| Duplicate cards | Repeated IDs, repeated pages or merging both items and list |
| Search returns no cards despite success | Unsupported response structure or a malformed earlier pool |
| Results change after typing | Out-of-order asynchronous responses |
| Provider responds with authorization failure | Supported authorization and configuration |
| Provider requires an update | Supported version compatibility; see version guide |

Check local health, reproduce with a fixture, compare sanitized request metadata and verify the active provider's supported contract. Do not treat authorization errors as an invitation to evade restrictions.

Never log credentials or sensitive resource URLs. Search terms can also reveal user interests, so production logs should minimize or redact them.

## 9. Client implementation

### JavaScript search controller

This example calls the local TV metadata interface, debounces typing and discards stale results. It expects a modern JavaScript runtime and a running compatible server.

```js
function createSearchController({ baseUrl, onResults, onError, onLoading }) {
  let timer;
  let controller;
  let generation = 0;

  function search(input) {
    const current = ++generation;
    clearTimeout(timer);
    controller?.abort();

    const q = input.trim();
    if (!q) {
      onLoading(false);
      onResults([]);
      return;
    }

    timer = setTimeout(async () => {
      controller = new AbortController();
      const signal = AbortSignal.any([
        controller.signal,
        AbortSignal.timeout(10000)
      ]);

      onLoading(true);

      try {
        const url = new URL('/api/search', baseUrl);
        url.searchParams.set('q', q);
        url.searchParams.set('page', '1');
        url.searchParams.set('pageSize', '20');

        const response = await fetch(url, {
          headers: { Accept: 'application/json' },
          signal
        });

        const data = await response.json();

        if (!response.ok) {
          throw new Error(data.error?.message || 'Search failed');
        }

        if (!Array.isArray(data.items)) {
          throw new Error('Unexpected search response');
        }

        if (current === generation) {
          onResults(data.items);
        }
      } catch (error) {
        if (current === generation) {
          onError(error.message);
        }
      } finally {
        if (current === generation) {
          onLoading(false);
        }
      }
    }, 300);
  }

  function dispose() {
    ++generation;
    clearTimeout(timer);
    controller?.abort();
    onLoading(false);
  }

  return { search, dispose };
}
```

The 300 ms debounce is a suggested UI default, not a source-reviewed CineVault setting. The generation counter prevents a slow old request from replacing results for a newer query. This example handles first-page search; a full controller should also implement page loading using the merge rules above.

### Envelope adapter

A shared client can explicitly support either response envelope:

```js
function readSearchPage(payload) {
  const wrapped = payload &&
    typeof payload === 'object' &&
    'code' in payload;

  if (wrapped && payload.code !== 0) {
    throw new Error(payload.message || 'Search failed');
  }

  const page = wrapped ? payload.data : payload;
  const items = page?.items ?? page?.list;

  if (!Array.isArray(items)) {
    throw new Error('Invalid search result');
  }

  return {
    items,
    page: Number(page.page) || 1,
    hasMore: page.hasMore === true,
    total: Number.isFinite(page.total) ? page.total : null
  };
}
```

Check the HTTP status before calling this helper. This is a proposed client abstraction for the inspected local envelopes, not a general upstream response parser.

## 10. Search history and suggestions

The reference TV search route only accepts q, page and pageSize. This document does not establish an official upstream autocomplete contract.

Recommended optional features:

- Store a bounded recent-search list locally.
- Deduplicate repeated queries and let users clear history.
- Display recent terms without making a network request.
- Use a separate supported suggestion operation if one is available.
- Never confuse recent search history with verified trending terms.
- Avoid sending private history to an external service without a clear purpose and appropriate permission.

Search history and suggestion UI are separate features from the core title-search API.

## 11. Local episode search

The Android EpisodeSearch.kt utility operates on previously loaded episode metadata. It does not resolve streams or initiate network requests.

### Supported queries

| Query | Interpretation |
| --- | --- |
| 1000 | Exact episode 1000 |
| Episode 250 | Exact episode 250 |
| EP 250 | Exact episode 250 |
| E250 | Exact episode 250 |
| S2E5 | Season 2, episode 5 |
| S02E05 | Season 2, episode 5 |
| 1x05 | Season 1, episode 5 |
| Chapter | Case-insensitive title fragment |
| Blank | All loaded episodes |

### Matching priority

```mermaid
flowchart TD
    A[Trim query] --> B{Blank?}
    B -->|Yes| C[Keep all episodes]
    B -->|No| D{Season and episode?}
    D -->|Yes| E[Match both numbers exactly]
    D -->|No| F{Episode number only?}
    F -->|Yes| G[Match episode number exactly]
    F -->|No| H[Normalize and compare title fragment]
```

The utility lowercases text with Locale.ROOT and collapses whitespace. Numeric patterns accept up to four episode digits. Season-and-episode patterns accept up to three season digits, with the NxNN form additionally limited to seasons 0–99.

### Portable example

This original JavaScript version demonstrates the same core matching strategy on synthetic episode objects. Its season/episode parsing is intentionally anchored to the entire query, unlike the reference Kotlin season-and-episode patterns, which can find an identifier embedded in a longer string.

```js
function normalizeText(value) {
  return String(value ?? '')
    .trim()
    .toLowerCase()
    .replace(/\s+/g, ' ');
}

function matchesEpisode(episode, query) {
  const q = normalizeText(query);
  if (!q) return true;

  const full = q.match(/^s(\d{1,3})[\s._-]*e(\d{1,4})$/i);
  const cross = q.match(/^(\d{1,2})x(\d{1,4})$/i);
  const pair = full || cross;

  if (pair) {
    return episode.season === Number(pair[1]) &&
      episode.episode === Number(pair[2]);
  }

  const numeric = q.match(/^(?:(?:episode|ep|e)[\s._-]*)?(\d{1,4})$/i);

  if (numeric) {
    return episode.episode === Number(numeric[1]);
  }

  return normalizeText(episode.title).includes(q);
}

function filterEpisodes(episodes, query) {
  return episodes.filter((episode) => matchesEpisode(episode, query));
}
```

### Example metadata

```js
const episodes = [
  { season: 1, episode: 2, title: 'Second Chapter' },
  { season: 1, episode: 12, title: 'Twelfth Chapter' },
  { season: 2, episode: 2, title: 'Return' },
  { season: 1, episode: 1000, title: 'Milestone' }
];

filterEpisodes(episodes, 'S01E02');
// [{ season: 1, episode: 2, title: 'Second Chapter' }]

filterEpisodes(episodes, '2');
// Both episode 2 records, never episode 12.

filterEpisodes(episodes, '1000');
// Only the exact episode 1000.
```

### Flattening season metadata

The Android utility builds a flat list from season metadata and creates a synthetic episode identity using subject ID, season and episode. It keeps provided episode titles, uses an Episode N title when missing, and currently defaults an empty duration to 45 min.

That default is a UI fallback, not confirmed runtime metadata. Prefer an explicit unknown duration in new normalized contracts.

Display labels in the reference use EP N for season numbers at or below 1 and SNN ENN for later seasons. This is a presentation rule; it does not change the underlying episode identity.

### Why it matters for subtitles

Search selects an exact episode; the subtitle matcher must independently verify that a caption belongs to that episode. Do not reuse episode 2 captions for episode 12 or attach an old result after selecting another season.

See [SUBTITLE-MATCHING.md](SUBTITLE-MATCHING.md).

## 12. Regression tests

The existing Android EpisodeSearchTest.kt includes tests for exact numbers, prefixed episode labels, season/episode pairs, title case and whitespace, blank queries, labels and flattening metadata. The TV provider integration tests include a search case using a mock service.

The following are recommended regression cases. The expected outputs are derived from source inspection and proposed behavior, not newly executed tests.

| Test | Expected result |
| --- | --- |
| TV blank q | 400 bad_query |
| Android blank q | Empty successful result |
| Query with spaces and Unicode | Correctly URL-encoded |
| pageSize=999 | Clamped to 40 |
| TV page=abc | Falls back to 1 |
| Duplicate IDs in one pool | One card per ID |
| Empty first pool, valid second pool | Later pool is considered |
| Invalid first pool, valid second pool | Proposed improved normalizer considers later valid pool |
| Android pager.hasMore available | Use parsed provider value |
| Pager unavailable | Documented count heuristic |
| Same page repeatedly returned | Client terminates repeated load-more cycle |
| Slow response for earlier query | Discarded by generation check |
| Provider authorization failure | Error, not an empty catalog |
| Query 10 with episodes 10, 100, 1000 | Only episode 10 |
| Query S02E05 with S01E05 and S02E05 | Only S02E05 |
| Query by title, mixed case | Case-insensitive matching |
| Blank episode query | All loaded episodes |
| Episode selection changes | Old subtitle result discarded |

### Mock transport test example

```js
const assert = require('node:assert/strict');

async function testSearchTranslation() {
  let captured;

  const transport = async (request) => {
    captured = request;
    return { data: { items: [] } };
  };

  await searchViaAdapter(
    { q: 'Demo Series', page: 2, pageSize: 20 },
    transport
  );

  assert.deepEqual(captured.body, {
    keyword: 'Demo Series',
    page: 2,
    pageSize: 20
  });
  assert.equal(captured.method, 'POST');
}
```

Run this only after placing the illustrative searchViaAdapter function from section 5 in the same test module. The example uses a mock operation and needs no external provider access.

## 13. Source references

| Reference | Relevant implementation |
| --- | --- |
| [TV routes/api.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js) | Local search route, validation and caching |
| [TV providers/moviebox.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) | search, cardsFrom, normalized cards |
| [TV fixture.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/fixture.js) | Fixture search behavior |
| [TV provider integration tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/provider.integration.test.js) | Existing mock search test |
| [Android LocalMovieBoxServer.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/LocalMovieBoxServer.kt) | Local search branch, error handling and pager parsing |
| [Android EpisodeSearch.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/EpisodeSearch.kt) | Exact local episode matching |
| [Android EpisodeSearchTest.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/test/java/com/example/util/EpisodeSearchTest.kt) | Existing episode search tests |

Reviewed Android utility blob IDs: EpisodeSearch.kt 77b97e7be2368c9bc86e57ccd1f224cb3606542e; EpisodeSearchTest.kt 7cc951a6f5074e49feb5c150204bb259da7ff9bc. The main-branch links above may change over time.

The exact current upstream version requirements and reported version-update flag are not independently verified. No live credentials, unauthorized media or provider access-control bypass is included.

---

[Main README](../README.md) · [Backend guide](BACKEND.md) · [API reference](API-REFERENCE.md) · [Version compatibility](VERSION-COMPATIBILITY.md) · [Subtitle matching](SUBTITLE-MATCHING.md)
