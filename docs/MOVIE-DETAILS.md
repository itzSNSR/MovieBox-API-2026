# Movie and series details

**Status:** TV response normalization and Android models source-reviewed; external metadata quality varies by title.
**Scope:** `GET /api/details`, normalized title data, missing fields and identifiers.

The details endpoint accepts a provider-issued local title identifier and returns a normalized object shared by movie and series screens. The local ID is opaque: retain it for subsequent detail, episode and playback requests rather than deriving it from a title or a poster URL.

```mermaid
flowchart LR
    A[GET /api/details?id=...] --> B[Validate ID]
    B --> C[Provider detail request]
    C --> D[Unwrap provider subject]
    D --> E[Normalize card fields]
    E --> F[Add description, backdrop, genres, audio and seasons]
    F --> G[Normalized details JSON]
```

## Request and example

```bash
curl "http://127.0.0.1:8787/api/details?id=demo-series"
```

Synthetic fixture-shaped response:

```json
{
  "id": "demo-series",
  "name": "Sample Series",
  "poster": null,
  "backdrop": null,
  "year": "2023",
  "rating": "7.4",
  "isTvShow": true,
  "duration": null,
  "language": "English",
  "languages": ["English", "Malayalam"],
  "description": "Synthetic metadata for documentation.",
  "genres": ["Drama"],
  "audioLanguages": [
    {
      "language": "English (Original)",
      "subjectId": "demo-series",
      "resourceId": null,
      "original": true
    }
  ],
  "seasons": [{ "season": 1, "episodeCount": 2 }],
  "demo": true
}
```

The fixture marker is adapter-specific and optional in non-fixture responses.

## Fields and normalization

| Field | Source behavior |
| --- | --- |
| `id`, `name` | ID from `subjectId`/`id`; display name from known title aliases; absent titles use `Untitled`. |
| `poster`, `backdrop` | Selects among poster/cover and horizontal artwork variants. Protocol-relative images are normalized; missing artwork remains `null`. |
| `year` | Uses release-date/time/year metadata and returns the first four-digit year, otherwise `null`. |
| `rating` | Chooses an available rating alias; numeric zero is treated as unknown. The value is display text, not a guaranteed common scale. |
| `genres` | Accepts arrays or comma-separated values; object genre entries use their `name`. |
| `description` | Uses description/desc/summary aliases and defaults to an empty string. |
| `isTvShow` | Explicit subject type takes priority; season/episode hints are used if the type is absent. |
| `duration` | Uses duration/runtime/minute, preserves provider text or appends `min` to numeric values; empty and zero values become unknown. |
| `language`, `languages` | Derived from provider audio-language fields; card language list is limited to six values. |
| `audioLanguages` | Normalized available alternate subject/resource choices, including language, `subjectId`, optional `resourceId` and `original`. |
| `seasons` | Summary of normalized season number and episode count; it can be empty or incomplete. |

The Android model `MovieSubject` contains additional client-specific fields (cast, season list, resource detectors, backdrop/color hints and dubs). These are not all part of the TV `/api/details` response. Do not treat the Android model or raw provider data as the TV API schema.

## Missing metadata and errors

Missing optional metadata must not be interpreted as a zero, false rating or definitive movie classification. In particular, no season summary does not prove a title is a movie. Use `isTvShow` together with detail and episode metadata. A missing title returns HTTP 404 with `not_found`; malformed ID syntax returns HTTP 400 with `bad_id`. Provider timeout, authorization and configuration errors remain distinct failures.

Content availability, image URL lifetime, rating provenance, completeness of cast/genre data and the meaning of provider duration are not guaranteed by this normalization.

**Verified:** `toCard`, `toSubject`, `yearOf`, `ratingOf`, `durationOf`, `posterOf`, `backdropOf`, `dubsOf` and `seasonsSummary` in the TV adapter; Android `MovieSubject` model and `MovieSubjectAdapter.fromJson`.
**Proposed:** A stable rating scale, ISO release-date field, locale-tagged language identifiers and explicit metadata provenance.

Regression tests: numeric/string IDs; missing title and image; protocol-relative and malformed image values; zero rating/duration; multiple genre shapes; movie versus series hints; absent seasons; dub alternatives; unknown optional fields; and details `not_found`.

## Source references

- [TV `moviebox.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) — `detailRequest`, `details`, `toCard`, `toSubject`, `yearOf`, `ratingOf`, `durationOf`, `dubsOf`.
- [TV `api.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js) — details route and ID validation.
- [TV fixture `fixture.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/fixture.js) — synthetic detail response.
- [Android `MovieModels.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/model/MovieModels.kt) — `MovieSubject`, `SeasonInfo`, `EpisodeInfo` and mapping adapter.
- [TV integration tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/provider.integration.test.js).
