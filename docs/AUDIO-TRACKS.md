# Audio tracks and language selection

**Status:** TV audio metadata normalization and Android subtitle language preferences reviewed; player-level audio switching is not fully validated here.
**Scope:** Audio versions, language labels, subject identity and their interaction with subtitle state.

An alternate dubbed version may be a separate provider subject, not a selectable track embedded in one media file. The TV response exposes `audioLanguages` as choices with language and subject identity. The playback adapter validates an optional `audioSubjectId` against the title's declared options before requesting metadata for that subject.

```mermaid
flowchart LR
    A[Title details] --> B[Available audioLanguages]
    B --> C[User selects language]
    C --> D[Persist language preference]
    D --> E[Request playback with validated audioSubjectId]
    E --> F[New media identity and audio]
    F --> G[Refresh episode-scoped captions]
    G --> H[Restore position only if compatible]
```

## Metadata and request

```json
{
  "audioLanguages": [
    {
      "language": "English (Original)",
      "subjectId": "demo-series",
      "resourceId": null,
      "original": true
    },
    {
      "language": "Malayalam",
      "subjectId": "demo-series-ml",
      "resourceId": null,
      "original": false
    }
  ]
}
```

This is synthetic. A client switches an alternate subject through the local playback route, for example:

```text
GET /api/playback?id=demo-series&season=1&episode=2&audioSubjectId=demo-series-ml
```

`MovieBox` source normalizer `dubsOf` extracts language plus `subjectId` (and optional `resourceId`) from title-level dub metadata. A normalized `original` flag is retained when the source explicitly marks it or its label identifies original audio. A provider may represent audio differently; an absent option is not a cue to guess another subject identifier.

## Language normalization and subtitle compatibility

Normalize labels for display and preference matching, but preserve the source label for presentation. Android `SubtitlePreference.languageTag` maps labels and common codes such as `English (CC)`, `eng` and `en-US` to a primary language tag. It also recognizes native labels used by the app. A subtitle track's language does not prove that the audio version has a matching caption or that the caption belongs to the current episode.

Android's `SubtitlePreference.forEpisode` applies explicit Off first, then the saved language, then English, then another usable track when automatic selection is permitted. For dubbed audio the caller can disable automatic English/fallback selection; a manually preferred subtitle still wins. The persisted preference is a language, not a subtitle URL or prior episode's caption object. The TV backend sorts English captions first for stable ordering but does not implement the Android subtitle preference policy.

## Switching and state restoration

When audio selection changes, treat it as a new media request. Validate the selected subject; replace media metadata; avoid carrying a stream URL across subjects; refresh episode captions for the resulting audio/resource identity; clear any stale in-flight caption/player response; then restore position only if the application has confirmed that the position maps to the new audio version. This is recommended client behavior, not a claim that the TV local API stores or restores playback progress.

Embedded audio tracks are a distinct player concept. The inspected TV normalized response does not enumerate codec-level tracks inside a single stream. Do not present an alternate subject list as proof that the underlying file itself is multi-track.

## Errors, limitations and regression cases

An unlisted `audioSubjectId` returns `bad_audio` (HTTP 400) in the TV adapter. Missing language labels, duplicate aliases and unavailable dubbed versions are possible. Upstream metadata may be incomplete or inconsistent; no canonical language code is guaranteed by the local response.

**Verified:** `dubsOf`, playback validation of listed subject IDs, Android language-tag normalization and selection ordering.
**Proposed:** Explicit BCP-47 audio tags, distinction between embedded tracks and alternate media subjects in the schema, and tested resume-position compatibility for audio switches.

Tests: original/default choice; duplicate language labels; unrecognized language; unavailable subject ID; separate dubbed subject; switching without retaining a previous stream; subtitles absent for the selected dub; manual subtitle preference with automatic captions disabled; Off preference; and position restoration only for a matching media identity.

## Source references

- [TV provider `moviebox.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) — `dubsOf`, `toSubject`, `playback`.
- [TV router `api.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js) — `audioSubjectId` validation.
- [Android `SubtitlePreference.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitlePreference.kt).
- [Android `MovieModels.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/model/MovieModels.kt) — `MovieSubject`, `SubtitleItem`, `StreamItem`.
- [Android `SubtitlePreferenceTest.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/test/java/com/example/util/SubtitlePreferenceTest.kt) and [TV provider integration tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/provider.integration.test.js).
