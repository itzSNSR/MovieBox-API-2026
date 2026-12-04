# Seasons and episodes

**Status:** TV and Android source behavior reviewed; provider catalog completeness is not guaranteed.
**Scope:** TV `GET /api/episodes`, season/episode normalization and Android's local episode search.

Season metadata and playable episodes are separate facts. The TV adapter reads season information, normalizes explicit episode lists where available and reports sparse numbers without treating array positions as episode numbers. Count-only metadata is weaker: the current TV normalizer may synthesize a bounded list of placeholder episode entries from reported counts.

```mermaid
flowchart TD
    A[Series ID + optional season] --> B[Fetch detail and season metadata]
    B --> C{Explicit episode list?}
    C -->|yes| D[Normalize names, numbers and durations]
    C -->|no| E[Use count metadata, capped fallback]
    D --> F[Sort by numeric episode number]
    E --> F
    F --> G[Return season summary and selected season]
    G --> H[Android EpisodeSearch filters locally]
```

## Request and response

```bash
curl "http://127.0.0.1:8787/api/episodes?id=demo-series&season=1"
```

`id` is required. `season` is optional and when omitted the TV provider chooses the first available season. The route clamps a supplied season to 1–200.

```json
{
  "id": "demo-series",
  "name": "Sample Series",
  "seasons": [
    { "season": 1, "episodeCount": 3 },
    { "season": 2, "episodeCount": 2 }
  ],
  "season": 1,
  "episodes": [
    { "episode": 1, "title": "Pilot", "duration": "24 min" },
    { "episode": 2, "title": "Second chapter", "duration": "" },
    { "episode": 12, "title": "Twelfth chapter", "duration": "" }
  ]
}
```

The example is synthetic; an episode number is an identity, not its array index.

## Normalization, sparsity and limitations

The TV normalizer accepts comma-separated episode numbers, arrays of numeric entries, or episode objects with number/title/duration aliases. Explicit numbers are sorted and preserved, so `[1, 2, 12]` stays sparse. When the explicit pool is empty, the current adapter derives the largest count from `resolutionEpCounts`, `resEpCounts` or per-resolution episode-count fields and creates entries from 1 through that count, capped at 400. Such entries mean only that count metadata implied a range; they do not prove each episode exists or is playable.

The Android `LocalMovieBoxServer` independently handles season-info, extracts explicit episode metadata and has a similarly bounded count-only fallback. Android's `MovieModels.kt` and `EpisodeSearch.episodesFromSeasons` use explicit episode values to build episode IDs; the Android search utility does not make network calls.

Long-running anime with thousands of episodes are a known limit of count-only TV fallback: the local playback route accepts episode numbers through 5000, but the normalizer's fallback stops at 400. The provider may also omit episodes, return only the selected resolutions' count, or use episode numbers that do not begin at one. Prefer explicit lists/cursors from an authorized provider contract; do not infer availability past reported metadata.

## Episode search and exact matching

`EpisodeSearch` supports exact number searches (`1000`, `EP 250`, `Episode 250`, `E250`), season+episode queries (`S02E05`, `2x05`), and case-insensitive title fragments. A season+episode query matches both numbers. An episode-only query matches that exact number across seasons; title fragments match normalized titles. It does not interpret partial numeric input as substring matching.

```kotlin
EpisodeSearch.filter(episodes, "S02E05")
EpisodeSearch.filter(episodes, "1000")
EpisodeSearch.filter(episodes, "Pilot")
```

These are Android utility examples, not HTTP requests.

## Errors, verification and regression tests

Invalid IDs return 400 `bad_id`; an unknown title or season generally yields 404 `not_found`. When the provider gives no usable season data, the TV provider can report `episodes_unavailable` (404), while upstream/network failures remain errors rather than an empty success.

**Verified:** Explicit pool parsing, sorting, count fallback cap, season selection and the Android `EpisodeSearch` functions.
**Proposed:** Cursor-based episode pagination and a completeness marker distinguishing provider-confirmed episode lists from count-derived placeholders.

Regression cases: season 2 episode 5 vs season 1 episode 5; sparse [1,2,12]; duplicate episode numbers; malformed count; count 0; count above 400; anime episode 1000 search; exact `S2E5` and `1x05`; title search; missing season metadata; and ensuring no “not found” is transformed into an empty successful list.

## Source references

- [TV provider `moviebox.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) — `episodePool`, `seasons`, `episodes`.
- [TV local router](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js) — episode route and bounds.
- [Android `LocalMovieBoxServer.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/LocalMovieBoxServer.kt) — season-info mapping and local `/episodes/{id}` route.
- [Android `MovieModels.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/model/MovieModels.kt) — `SeasonInfo`, `EpisodeInfo`, `Episode`.
- [Android `EpisodeSearch.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/EpisodeSearch.kt) and [unit tests](https://github.com/itzSNSR/CineVault/blob/main/app/src/test/java/com/example/util/EpisodeSearchTest.kt).
- [TV contract tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/contract.test.js).
