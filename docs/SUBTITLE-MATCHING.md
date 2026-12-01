# Episode-safe subtitle matching

Source-reviewed from [SubtitleEpisodeMatcher.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitleEpisodeMatcher.kt), [SubtitlePreference.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitlePreference.kt) and [SubtitleTimeline.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/SubtitleTimeline.kt).

## Identity matching

1. Prefer explicit numeric season and episode metadata. Recognized season fields include se, season, seasonNumber, season_number; episode fields include ep, episode, episodeNumber, episode_number.
2. If explicit identity is missing, inspect decoded filename/title/URL text for S01E02, 1x02, Episode 2 or EP002. Season-plus-episode matches both numbers exactly; episode-only references match the episode number.
3. For an unlabeled caption, accept it only if it came from the verified current playback subject/resource. Reject unknown or contradictory episode identity from unrelated results.
4. The Android CaptionEpisodeTracker associates a caption URL with the first episode that claimed it. It refuses reuse for a different episode. A legitimate shared season pack may therefore also be rejected; this is a conservative tradeoff.

| Request | Caption | Expected |
| --- | --- | --- |
| S01E02 | S01E02.srt | accept |
| S01E02 | S01E12.srt | reject |
| S01E02 | S02E02.srt | reject |
| S01E02 | English.srt, unrelated source | reject |
| S01E02 | English.srt, verified current source | accept |

For movies, the inspected matcher skips episode checks; content identity must still be checked by the calling layer.

## Language and episode changes

Persist only language preference or explicit Off, never a previous episode subtitle URL. Clear existing tracks when changing episodes and select from fresh episode-specific tracks. Normalize English, EN, eng and English (CC) to en; normalize language names and regional tags. In the Android implementation the selection order is Off, preferred language, English, then another valid track; automatic selection may be disabled for dubbed audio.

Recommended improvement: associate asynchronous subtitle results with a playback generation ID so stale results cannot attach after an episode change.

## Timing

The Android timeline utility creates a cached adjusted SRT or WebVTT file rather than changing the video stream. It shifts cue times in milliseconds, clamps negative timestamps to zero and preserves cue text. Cache by subtitle identity and offset. On failure, retain an appropriate unmodified track or no track without interrupting playback. The inspected parser handles hour-bearing timestamps; test WebVTT minute-only timestamps separately before claiming full format support.

No provider caption URLs or copyrighted subtitle text are included here.
