# Subtitle matching — episode identity, language and synchronization

**Source review:** December 2, 2026  
**Reference:** CineVault Android (Kotlin / Media3), with TV response-contract notes  
**Status:** Source-reviewed algorithms and existing unit-test cases. Live caption availability and end-to-end player behavior have not been independently tested during this review.

This guide explains the subtitle problem that occurs when a series changes episodes but the player continues displaying dialogue from an earlier episode. The solution is not merely to fetch English captions again: content identity, track selection, asynchronous playback state and subtitle timing must be handled separately.

## Contents

1. Problem definition
2. Source implementation map
3. Caption data model and identity
4. Episode-matching algorithm
5. Filename parsing
6. Caption URL ownership
7. English default and language preferences
8. Episode and audio changes
9. SRT and WebVTT formats
10. Subtitle timing and synchronization
11. Subtitle caching
12. Android, desktop and TV integration
13. Diagnostics and troubleshooting
14. Regression testing
15. Known limitations and source references

## 1. Problem definition

A subtitle track labeled English may belong to the wrong episode. Selecting the first English track without checking its provenance can produce incorrect dialogue even when video playback is correct.

Typical failure modes:

- The application keeps the preceding episode's selected subtitle object.
- A late asynchronous caption response arrives after an episode change.
- A provider repeats one caption reference for multiple episodes.
- Filename matching treats episode 2 as a substring of episode 12.
- A caption refers to the correct episode number but a different season.
- A correct episode caption corresponds to a different edit or release of that episode.
- A language label is not normalized, causing English default selection to fail.
- A correct caption is attached but has an incorrect timing offset.

These failures have different causes. A language preference cannot establish episode identity, and a timing adjustment cannot repair a caption belonging to another episode.

```mermaid
flowchart TD
    A[Select movie or episode] --> B[Clear previous caption state]
    B --> C[Obtain permitted caption metadata]
    C --> D[Validate title and episode identity]
    D --> E[Check caption ownership]
    E --> F[Normalize language labels]
    F --> G[Apply user preference]
    G --> H[Validate caption format]
    H --> I[Apply optional timing offset]
    I --> J[Attach to current playback generation]
```

Only use captions obtained through authorized sources or provided by the user. All example filenames, cue text and identifiers below are synthetic.

## 2. Source implementation map

| Source file | Responsibility |
| --- | --- |
| [SubtitleEpisodeMatcher.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitleEpisodeMatcher.kt) | Explicit metadata, filename parsing, exact matching and caption URL ownership |
| [SubtitlePreference.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitlePreference.kt) | Language normalization and selection |
| [SubtitleTimeline.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitleTimeline.kt) | SRT/VTT timing offsets and adjusted-file caching |
| [EpisodeSearch.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/EpisodeSearch.kt) | Exact local episode selection |
| [SubtitleEpisodeMatcherTest.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/test/java/com/example/util/SubtitleEpisodeMatcherTest.kt) | Matching and ownership tests |
| [SubtitlePreferenceTest.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/test/java/com/example/util/SubtitlePreferenceTest.kt) | English defaults, preferences and episode transitions |
| [SubtitleTimelineTest.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/test/java/com/example/util/SubtitleTimelineTest.kt) | Positive/negative offsets and format preservation |

These utilities establish the reviewed Android behavior. The TV contract includes subtitle descriptors, but the presence of those fields does not prove that all Android safeguards have been implemented on TV.

## 3. Caption data model and identity

The TV fixture contract exposes these subtitle descriptor fields:

| Field | Meaning |
| --- | --- |
| language | Human-readable language label |
| lang | Language code or provider label |
| url | Authorized caption resource reference |
| format | Caption format, such as srt or vtt |

The Android matcher accepts additional metadata when present.

### Recognized explicit metadata aliases

| Identity | Fields, in lookup order |
| --- | --- |
| Season | se, season, seasonNumber, season_number |
| Episode | ep, episode, episodeNumber, episode_number |
| Filename/title evidence | fileName, filename, file_name, name, title, lanName |
| Additional text evidence | url |

Explicit season and episode values must both be available and parseable for the reference to construct a declared pair. Otherwise it tries the text-based evidence.

### Recommended normalized internal model

This is a proposed application model, not a confirmed upstream response:

```json
{
  "titleId": "demo-series",
  "season": 1,
  "episode": 2,
  "trackId": "caption-demo-en-2",
  "language": "English (CC)",
  "languageTag": "en",
  "format": "vtt",
  "fileName": "Demo.S01E02.en.vtt",
  "sourceVerifiedForSelection": true
}
```

Keep source provenance and episode identity even when the UI only displays the language. Scope a caption to the selected title, episode and release or audio version wherever that information is available.

## 4. Episode-matching algorithm

The source-reviewed Android algorithm uses the following priority:

1. Explicit numeric season and episode metadata.
2. The first recognized episode identifier in the configured filename/title fields.
3. An episode identifier parsed from the caption reference.
4. If no identity can be extracted, accept only when the caller has verified that the caption came from the subject/resource actually playing.

When an explicit pair is available, it wins over filename evidence in the existing implementation. An explicit mismatch must not be ignored simply because the caption came from a trusted resource.

### Decision table

| Requested | Evidence | Source verified? | Matcher result |
| --- | --- | --- | --- |
| S01E02 | Explicit season 1, episode 2 | No | Accept |
| S01E02 | Explicit season 1, episode 1 | Yes | Reject |
| S01E02 | S01E02.srt | No | Accept |
| S01E02 | S01E12.srt | Yes | Reject |
| S01E02 | S02E02.srt | Yes | Reject |
| S01E02 | Episode 2.srt | No | Accept episode-only match |
| S01E02 | English.srt | No | Reject |
| S01E02 | English.srt | Yes | Accept |
| S01E02 | 1080p.WEB-DL.x264.srt | No | Reject: no episode evidence |

These are results of the matcher alone, not proof of title identity or permission. The calling layer must separately verify title and source identity.

For movies, the existing matcher returns true if either season or episode is null. This skips episode checks; it is not a general movie-title verifier. A production caller should ensure that missing series metadata cannot accidentally trigger this movie behavior.

### Portable decision function

This original JavaScript example demonstrates the final comparison logic using a normalized reference. The parser is shown separately in section 5.

```js
function acceptsEpisode(ref, expected, verifiedSource) {
  // Explicit movie classification is a recommended improvement.
  if (expected.isMovie === true) {
    return verifiedSource === true;
  }

  if (!Number.isInteger(expected.season) ||
      !Number.isInteger(expected.episode)) {
    return false;
  }

  if (!ref) return verifiedSource === true;

  return ref.episode === expected.episode &&
    (ref.season === null || ref.season === expected.season);
}
```

This is deliberately stricter than the Android reference for movies and incomplete episode metadata. It assumes title verification happens independently.

## 5. Filename parsing

The Android parser decodes URL-encoded text before attempting three patterns. If decoding fails, it uses the original string.

Recognized forms include:

| Example | Season | Episode |
| --- | ---: | ---: |
| Demo.S1E2.en.srt | 1 | 2 |
| Demo.S01E02.en.vtt | 1 | 2 |
| Demo.1x02.en.srt | 1 | 2 |
| Demo.Episode 2.en.srt | Unknown | 2 |
| Demo.EP002.en.srt | Unknown | 2 |
| Demo.E1000.en.srt | Unknown | 1000 |
| Demo.1080p.x264.en.srt | Unknown | Unknown |

The source uses case-insensitive patterns with token boundaries, one to three season digits and one to four episode digits. The NxNN form additionally checks that season is in the range 0–99. Episode-only references use an internal season sentinel of -1.

### Original portable parser

The following example uses null instead of -1 for unknown season. It operates entirely on caption metadata.

```js
function parseEpisodeRef(value) {
  let text = String(value ?? '').trim();
  try {
    text = decodeURIComponent(text.replace(/\+/g, ' '));
  } catch {
    // Keep the original string if percent decoding fails.
  }

  const seasonEpisode =
    /(?<![a-z0-9])s(\d{1,3})[\s._-]*e(\d{1,4})(?!\d)/i;
  const cross =
    /(?<![a-z0-9])(\d{1,3})x(\d{1,4})(?!\d)/i;
  const episodeOnly =
    /(?<![a-z0-9])(?:episode|ep|e)[\s._-]*(\d{1,4})(?!\d)/i;

  let match = text.match(seasonEpisode);
  if (match) {
    return { season: Number(match[1]), episode: Number(match[2]) };
  }

  match = text.match(cross);
  if (match && Number(match[1]) <= 99) {
    return { season: Number(match[1]), episode: Number(match[2]) };
  }

  match = text.match(episodeOnly);
  if (match) {
    return { season: null, episode: Number(match[1]) };
  }

  return null;
}
```

This requires a JavaScript runtime supporting regular-expression lookbehind. Test embedded TV browsers before deploying it, or use an equivalent boundary-aware parser.

A stronger production matcher should detect conflicting evidence across fields and reject or flag ambiguity. The reference selects the first recognized field; it does not compare all aliases for contradictions. Episode-only names also cannot establish season or release identity.

## 6. Caption URL ownership

The reference CaptionEpisodeTracker maintains a synchronized map from the exact caption URL string to a season/episode identity.

- Blank URLs are rejected.
- The first claim records the episode identity.
- Repeated claims by that same episode are accepted.
- Claims by a different episode are rejected.
- release removes an ownership record.

This addresses the case where a provider returns the same generic caption resource for episode 1 and episode 2.

### Synthetic scenario

| Operation | Result |
| --- | --- |
| Claim caption-A for S01E01 | Accepted |
| Claim caption-A again for S01E01 | Accepted |
| Claim caption-A for S01E02 | Rejected |
| Claim caption-B for S01E02 | Accepted |

### Proposed scoped tracker

The existing tracker stores season and episode, not title ID in its ownership value. A new cross-title implementation should include title and provider identity. The following original example uses a stable opaque resource key instead of exposing an actual caption URL:

```js
class CaptionTracker {
  constructor() {
    this.owners = new Map();
  }

  claim(resourceKey, selection) {
    if (!resourceKey || !selection.titleId) return false;

    const identity = JSON.stringify([
      selection.provider,
      selection.titleId,
      selection.season,
      selection.episode
    ]);

    const old = this.owners.get(resourceKey);
    if (old !== undefined) return old === identity;

    this.owners.set(resourceKey, identity);
    return true;
  }

  release(resourceKey) {
    this.owners.delete(resourceKey);
  }

  clear() {
    this.owners.clear();
  }
}
```

Choose a stable, provider-scoped resource identifier from authorized metadata. Do not assume that a URL differing by a temporary token identifies different caption content, and do not strip URL parameters indiscriminately.

The source tracker uses exact URL equality and an in-memory map. It cannot detect identical caption content delivered under different URLs. A legitimate season-wide caption pack may also be rejected if the same resource is returned for several episodes. Supporting shared packs safely requires explicit per-episode mapping.

## 7. English default and language preferences

The Android SubtitlePreference utility normalizes language labels before selecting a track.

### Example language normalization

| Input | Normalized primary tag |
| --- | --- |
| English | en |
| EN | en |
| eng | en |
| English (CC) | en |
| English (OpenSubtitles) | en |
| en-US | en |
| Malayalam / മലയാളം | ml |
| Tamil / தமிழ் | ta |
| Hindi / हिन्दी | hi |
| Bengali / বাংলা | bn |
| French | fr |
| undetermined | und |

The source strips suffixes introduced by parentheses, square brackets, braces or slash, lowercases with Locale.ROOT, converts underscores to hyphens, collapses whitespace and looks up known aliases. It can also accept syntactically plausible two- or three-letter codes. That does not guarantee that every such code is a registered language tag.

### Selection priority

```mermaid
flowchart TD
    A[Current episode tracks] --> B{Explicit Off?}
    B -->|Yes| C[No track]
    B -->|No| D[Discard blank resource references]
    D --> E{Preferred language available?}
    E -->|Yes| F[Select preferred track]
    E -->|No| G{Automatic selection enabled?}
    G -->|No| C
    G -->|Yes| H{English available?}
    H -->|Yes| I[Select English]
    H -->|No| J[First remaining valid track or none]
```

English is the default, not an unconditional override of a user's chosen language. When automatic English selection is disabled for dubbed audio, the source still honors a matching manual preference; otherwise it returns no track. Explicit Off overrides every preference.

### Original selection helper

```js
function selectCaption(tracks, preference, normalizeLanguage) {
  if (preference.off) return null;

  const usable = tracks.filter((track) => track.resourceKey);
  const wanted = normalizeLanguage(preference.language);

  if (wanted) {
    const selected = usable.find(
      (track) => normalizeLanguage(track.language) === wanted
    );
    if (selected) return selected;
  }

  if (preference.allowAutomaticEnglish === false) return null;

  return usable.find(
    (track) => normalizeLanguage(track.language) === 'en'
  ) || usable[0] || null;
}
```

Pass only identity-validated current-episode tracks to this function. The normalizeLanguage callback represents the application's language mapping. This example is not a complete language registry or an exact port of the Kotlin utility.

Preserve the original display label and accessibility metadata separately. Normalizing English (CC) and English to en does not mean those tracks are equivalent in accessibility content.

## 8. Episode and audio changes

Persist a language preference and explicit Off state, not a concrete previous-episode track or URL.

Recommended lifecycle:

1. Increment a playback generation counter on title, episode or relevant audio-version changes.
2. Cancel prior caption requests where possible.
3. Immediately detach the previous track.
4. Obtain caption metadata for the new authorized selection.
5. Check the generation and current selection before applying any response.
6. Match caption identity and enforce ownership.
7. Re-run language selection against only the new tracks.
8. Attach the selected track or keep subtitles off.
9. Keep playback running if no suitable caption exists.

### Original asynchronous example

```js
function createCaptionController(player, getTracks, validate, choose) {
  let generation = 0;
  let pending;

  async function load(selection, preference) {
    const current = ++generation;
    pending?.abort();
    pending = new AbortController();
    const signal = pending.signal;

    player.clearSubtitles();

    if (preference.off) return;

    try {
      const tracks = await getTracks(selection, { signal });
      if (current !== generation || signal.aborted) return;

      const accepted = tracks.filter(
        (track) => validate(track, selection)
      );

      const selected = choose(accepted, preference);
      if (current !== generation || signal.aborted) return;

      if (selected) {
        player.attachSubtitle(selected);
      }
    } catch (error) {
      if (current !== generation || signal.aborted) return;
      player.showSubtitleUnavailable();
    }
  }

  function clear() {
    ++generation;
    pending?.abort();
    player.clearSubtitles();
  }

  return { load, clear };
}
```

This is a recommended client abstraction, not code confirmed to be present in CineVault. Player methods and validation functions are application-defined. If attaching a track itself is asynchronous, its completion must also check the generation.

A source utility that chooses a new track is not enough by itself: the player must actually detach stale subtitle media.

## 9. SRT and WebVTT formats

### SRT example

```srt
1
00:00:10,000 --> 00:00:12,500
This is an original test cue.
```

### WebVTT example

```text
WEBVTT

00:00:10.000 --> 00:00:12.500
This is an original test cue.
```

| Property | SRT | WebVTT |
| --- | --- | --- |
| Typical extension | .srt | .vtt |
| Millisecond separator | Comma | Dot |
| Header | Typically no header | WEBVTT |
| Common MIME type | application/x-subrip | text/vtt |

The TV fixture guesses WebVTT from the filename suffix; otherwise it labels the caption SRT. A production implementation should validate actual file contents and encoding.

WebVTT may contain cue settings, NOTE, STYLE and REGION blocks, as well as minute-only timestamps. A proper parser should preserve those structures. Avoid injecting subtitle text directly into HTML; use the player caption renderer or safe text rendering.

## 10. Subtitle timing and synchronization

SubtitleTimeline.kt creates a shifted local caption file rather than modifying the video stream.

### Offset direction

| Offset | Meaning |
| --- | --- |
| +1000 ms | Display cues one second later |
| -1000 ms | Display cues one second earlier |
| 0 ms | Use original timing |

If subtitles appear before the spoken dialogue, a positive delay can help. If they appear after the dialogue, a negative offset can help.

### Source-reviewed timing algorithm

- Recognize timestamps with hours, minutes, seconds and one to three fractional digits.
- Convert each timestamp into milliseconds.
- Add the requested offset.
- Clamp negative values to zero.
- Ensure the second timestamp is at least 200 ms after the first.
- Preserve comma or dot separators and surrounding text.
- Preserve the input line-ending style for normal LF or CRLF files.
- Return the original string for a zero offset.

A cue shifted fully before zero is retained as a minimum-duration cue rather than dropped by the reference.

### Example calculations

| Original cue | Offset | Result |
| --- | ---: | --- |
| 10.000–12.500 s | +1500 ms | 11.500–14.000 s |
| 10.000–12.500 s | -2000 ms | 8.000–10.500 s |
| 1.000–2.000 s | -5000 ms | 0.000–0.200 s |
| 60.250–62.000 s | +250 ms | 60.500–62.250 s |

### Pure timing helper

```js
function shiftCue(startMs, endMs, offsetMs) {
  if (![startMs, endMs, offsetMs].every(Number.isFinite)) {
    throw new Error('Invalid cue timing');
  }

  if (offsetMs === 0) return { startMs, endMs };

  const start = Math.max(0, startMs + offsetMs);
  const end = Math.max(start + 200, endMs + offsetMs);

  return { startMs: start, endMs: end };
}
```

This demonstrates the arithmetic only. A real SRT or WebVTT parser must validate cue structure and serialize valid timestamp syntax.

The inspected Kotlin transformation looks for lines containing an arrow and hour-bearing timestamps. It is not a complete format parser; minute-only WebVTT timestamps and non-cue text containing an arrow require dedicated tests.

A constant offset cannot correct progressive timing drift caused by different edits, frame rates or release versions. Obtain a matching authorized caption for that release rather than repeatedly applying offsets.

## 11. Subtitle caching

The Android timing utility stores adjusted files in the application's subtitle-timing cache directory.

Source-reviewed cache behavior:

- File identity is derived from caption URL, offset and VTT-versus-SRT selection.
- Existing nonempty cached files are reused.
- A temporary file is written before renaming to the target.
- Unsupported formats, zero offsets, failed downloads or failed writes return null.
- The implementation configures a 12-second connect timeout and 20-second read timeout for caption retrieval.

A null result means no adjusted file is available; it does not mean the player must stop. The caller can keep the current valid unshifted track or disable captions.

Recommended improvements:

| Cache concern | Recommended handling |
| --- | --- |
| Wrong episode reuse | Include title and episode identity in cache scope |
| Different release or audio | Include verified media/release identity |
| Offset changes | Key by signed millisecond offset |
| Caption changes at same reference | Revalidate using version or content identity |
| Disk growth | Bound size and age; clean obsolete entries |
| Concurrent writes | Use unique temporary files and safe replacement |
| Private references | Never expose raw resource URLs in logs or public caches |

Only retrieve files from permitted sources. Validate format and size before parsing; do not offer arbitrary URL or unrestricted local-file access to clients.

## 12. Android, desktop and TV integration

| Platform | Recommended implementation boundary |
| --- | --- |
| Android / Media3 | Normalize language tags, build supported subtitle configurations, detach or replace tracks safely |
| Desktop web player | Use the player's external-caption API and appropriate local or authorized caption sources |
| TV browser | Test text-track support, WebVTT rendering, encoding and remote-control subtitle selection |

For each platform, retain the same semantic order: verify identity, select language, apply optional timing, attach only to the current playback generation.

The Android timing utility returns a file rather than altering the video stream. This architectural separation is useful for other platforms, but it does not guarantee that replacing a subtitle track will be seamless on every player.

Test whether the player preserves playback position, play/pause state and buffer when subtitles are enabled, changed or delayed. A player that requires rebuilding its media item should restore state carefully. Do not claim uninterrupted playback until tested on the target platform.

## 13. Diagnostics and troubleshooting

| Symptom | Check |
| --- | --- |
| Episode 2 shows episode 1 dialogue | Track reset, generation check, exact identity, reused resource |
| Episode 12 is accepted for episode 2 | Substring matching instead of numeric equality |
| Same episode number, wrong season | Season identity and episode-only evidence |
| English exists but another language is selected | Normalized labels, saved preference and automatic-selection policy |
| CC button does nothing | Track availability, supported format and player attachment |
| No caption after switching episodes | Missing valid track, rejected generic resource or stale request |
| Timing is consistently early | Try positive offset on the correct caption |
| Timing is consistently late | Try negative offset on the correct caption |
| Timing drift grows over the episode | Verify media release/edit rather than constant offset |
| Adjusted VTT does not change | Check minute-only timestamps and format support |
| Video restarts when changing captions | Inspect player media-item replacement and state restoration |

The reference matcher includes a diagnostic description containing the normalized language, declared identity and requested season/episode. It deliberately omits the caption URL.

Prefer similarly sanitized diagnostic events: selected title/episode identifiers, language, match reason, format, cache outcome and offset. Do not record raw signed caption URLs or subtitle dialogue.

## 14. Regression testing

Existing Android tests cover episode identity, URL ownership, language normalization, preference selection and basic timing transformations. Their source was inspected; they were not executed during this documentation review.

### Required identity tests

| Case | Expected |
| --- | --- |
| S01E01 caption for S01E02 | Reject |
| S01E02 caption for S01E02 | Accept |
| S01E12 caption for S01E02 | Reject |
| S02E02 caption for S01E02 | Reject |
| E1000 caption for E100 | Reject |
| Generic filename from unverified source | Reject |
| Generic filename from verified current source | Accept under reference rules |
| Explicit metadata disagrees with requested episode | Reject |
| Resolution or codec text without episode reference | No episode match |
| Repeated caption resource for another episode | Reject |
| Explicit metadata conflicts with filename | Review ambiguity; source prioritizes explicit pair |

### Language and lifecycle tests

| Case | Expected |
| --- | --- |
| English is not first in list | English selected by default |
| English (CC), EN, eng, en-US | Normalize to en |
| Preferred Tamil available | Select Tamil |
| Preferred Tamil missing, English available | English fallback if automatic selection enabled |
| No English, other valid track available | First valid fallback if automatic selection enabled |
| Explicit Off | No track |
| Dubbed audio with automatic selection disabled | No automatic selection |
| Dubbed audio with valid manual preference | Select preferred track |
| Only blank caption references | No selection |
| Episode change | No reuse of previous track |
| Old response arrives late | Discard |
| Subtitle unavailable | Keep video usable |

### Timing tests

| Case | Expected |
| --- | --- |
| SRT +1500 ms | Shift both timestamps forward |
| Negative offset below zero | Clamp and retain minimum 200 ms duration |
| Hour-bearing VTT +250 ms | Preserve header and dot separator |
| Zero offset | Unchanged input |
| Minute-only WebVTT | Additional test needed; reference parser limitation |
| CRLF input | Preserve ordinary CRLF line endings |
| Cue settings and style blocks | Additional parser regression tests |
| Different release with progressive drift | Do not claim a constant offset fixes it |

### Portable example assertions

```js
const assert = require('node:assert/strict');

assert.deepEqual(parseEpisodeRef('Demo.S01E02.en.srt'), {
  season: 1, episode: 2
});

assert.equal(
  acceptsEpisode(
    parseEpisodeRef('Demo.S01E12.en.srt'),
    { season: 1, episode: 2 },
    true
  ),
  false
);

assert.equal(
  acceptsEpisode(null, { season: 1, episode: 2 }, false),
  false
);

assert.deepEqual(shiftCue(10000, 12500, 1500), {
  startMs: 11500, endMs: 14000
});

assert.deepEqual(shiftCue(1000, 2000, -5000), {
  startMs: 0, endMs: 200
});
```

Place these assertions alongside the original helper examples above. They are proposed portable regression tests, not recorded execution results.

## 15. Known limitations and source references

### Source limitations to preserve in documentation

- Exact episode matching does not prove the title or media release is correct.
- Episode-only identifiers lack season evidence.
- Explicit metadata wins over contradictory text in the existing matcher.
- Partial explicit metadata is not independently checked if a complete pair cannot be built.
- Caption ownership uses the exact URL string and season/episode pair; it is not a content fingerprint or cross-title identity system.
- The language normalizer is pragmatic, not a complete registered-tag validator.
- The timing utility is not a fully compliant SRT/WebVTT parser.
- The source utility tests do not prove end-to-end subtitle rendering or uninterrupted playback.
- Android utility behavior must not be assumed to exist in all TV or desktop clients.

### Reviewed source blob identifiers

| File | Git blob SHA |
| --- | --- |
| SubtitleEpisodeMatcher.kt | d395c54abef90ff9d798500e8f2c6d9818c1d596 |
| SubtitlePreference.kt | c051448b6c0e30a620b348c245ec628ed81a1914 |
| SubtitleTimeline.kt | 727e2653d5900a70ca9b3e6f51a5de5fec63aba2 |
| SubtitleEpisodeMatcherTest.kt | 25e9b9a86a2944882c68f17348452006b5ce9886 |
| SubtitlePreferenceTest.kt | d98ec98c9d1d61fd7c8a3cd56945334c5799bcd9 |
| SubtitleTimelineTest.kt | 1cf6dd0ece25bf48be98ba796fba2a050e38079d |

The source links in section 2 follow the main branch and can change. These blob identifiers identify the reviewed file contents rather than a complete verified release.

See also [TV fixture response model](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/fixture.js), [API reference](API-REFERENCE.md) and [Search V2](SEARCH-V2.md).

No live provider caption URLs, credentials or copyrighted subtitle files are distributed by this guide.

---

[Main README](../README.md) · [Backend guide](BACKEND.md) · [API reference](API-REFERENCE.md) · [Testing checklist](TESTING.md)
