# Troubleshooting handbook

**Status:** Diagnostic guidance grounded in the reviewed Android and TV source.
**Scope:** Search, catalog, episode, playback, audio and subtitle symptoms. Use only authorized access and synthetic/mock data for reproducible tests.

Start by identifying the platform, local API base URL, selected provider mode, exact route and sanitized status/code. Keep one selected title/season/episode identity through diagnosis. Do not share credentials, tokens, private media URLs or full request headers in logs.

## Search is not working

**Symptoms:** No results, an error message, or results never update.
**Possible causes:** Blank query; local route error; provider request failure; invalid provider configuration/authorization; stale client request; wrong TV/Android route assumptions.
**Diagnose:** Call TV `GET /api/health`, then query fixture `GET /api/search?q=Sample&page=1&pageSize=20`; inspect HTTP status and error code. Confirm the local q value is URL-encoded and not blank.
**Supported solution:** Distinguish HTTP 200 with `items: []` from a non-200 error. In TV provider code, local GET search is translated to upstream POST; keep credentials and provider requests server-side.
**Verify:** Repeat with explicit fixture mode; confirm fixture search returns the synthetic match and no live service is contacted.

## Android search fails while TV search works

**Symptoms:** The TV client returns cards but Android's embedded search returns an error or empty result.
**Possible causes:** The Android server uses its own path and `{code,data}` envelope; the Android host/network interceptor or app configuration differs; Android search checks provider result codes and should not turn them into successful empties.
**Diagnose:** Compare Android local `/search` query/response and TV `/api/search` status/body separately. Check Android's `LocalMovieBoxServer` logs for sanitized provider failure and verify the configured base host/test mock.
**Supported solution:** Maintain separate adapters or add an explicit compatibility translation; do not point an Android parser at a TV response without mapping. Verify Android search sends `keyword`, `page`, `pageSize` upstream via POST.
**Verify:** Run the Android `EpisodeSearchTest` only for local episode filtering; it is not an HTTP catalog-search test. Use an authorized staging or local mock response for provider search.

## No episodes found

**Symptoms:** Series detail exists, but episode picker is empty or `/api/episodes` errors.
**Possible causes:** Missing season-info data; title identified as a movie; a provider error was converted by an old client into empty data; wrong series/dub subject ID; requested season absent.
**Diagnose:** Inspect details `isTvShow` and `seasons`, then call episodes without `season` and with the exact season. Preserve status and code.
**Supported solution:** Refresh metadata and select a season returned by the API. Treat `episodes_unavailable` or upstream failures as errors, not an empty catalog.
**Verify:** Fixture series should return its synthetic season list; confirm exact season selection.

## Incorrect episode count or missing long-running episodes

**Symptoms:** Count is too small, episodes above 400 are missing, or a displayed count includes unavailable entries.
**Possible causes:** The TV normalizer's count-only fallback is capped at 400; provider reported counts differ by resolution; explicit episode list is sparse or partial; `episodeCount` is metadata, not confirmed playability.
**Diagnose:** Compare explicit `episodes` values, season summary, and resolution count metadata in fixture/mock data. Never infer the episode number from list index.
**Supported solution:** Prefer explicit episode lists from the authorized provider. Do not fabricate entries beyond known data or assume count-only entries play.
**Verify:** Test explicit sparse list `[1,2,12]` and count 1000; expected fallback limitation is documented, while explicit 1000 remains searchable on Android when loaded.

## “Update App” video appears

**Symptoms:** Playback shows an update notice/placeholder instead of the selected media.
**Possible causes:** Provider compatibility response, an unsupported client version, or metadata not corresponding to the selected title. The reported version-update Boolean is not verified.
**Diagnose:** Confirm returned metadata is for the expected title/episode; inspect sanitized provider code/message and whether the adapter classified non-content metadata. Do not publish media references or guess a Boolean field.
**Supported solution:** Stop playback, clear stale media/subtitles, display a supported update/compatibility error and follow the authorized app/provider update process. The TV adapter rejects recognized placeholders as playable media. No bypass procedure is documented here.
**Verify:** Use a synthetic placeholder response in a local test; assert it is rejected and no progress is recorded. Re-test only with authorized compatible staging.

## Playback does not start

**Symptoms:** Metadata arrives but player fails, or route returns 404/502.
**Possible causes:** Missing stream; invalid title/season/episode/audio ID; expired media reference; unsupported codec/container; provider authorization or network issue.
**Diagnose:** Check local response status/error; verify ID and selected episode match the request; confirm `streams` is nonempty without printing URL; test player support with an authorized known test asset.
**Supported solution:** Request fresh metadata, correct the ID, and surface player errors. Do not reuse stale stream references or treat a catalog listing as playback entitlement.
**Verify:** Test fixture metadata and player lifecycle separately; verify media reference expiry and error UI.

## Continuous buffering

**Symptoms:** Video starts then stalls, or TV/Web player never buffers enough.
**Possible causes:** Network throughput, upstream/CDN health, large source bitrate, range/proxy issue, codec incompatibility or server egress saturation.
**Diagnose:** Check latency and status for metadata vs media separately; inspect Range/Content-Range behavior without capturing the media URL; compare a lower available quality on a test asset.
**Supported solution:** Select a listed lower quality when available; verify proxy and client range support; improve network capacity. Adaptive quality is not guaranteed by the source implementation.
**Verify:** Seek repeatedly in a permitted fixture/test asset and record buffer events and bytes transferred.

## Incorrect audio language

**Symptoms:** Selected audio does not match the UI language or switching does nothing.
**Possible causes:** Language label normalization mismatch; chosen dub is a separate subject; invalid `audioSubjectId`; embedded track UI mistaken for alternate-version choices.
**Diagnose:** Inspect `audioLanguages` labels and IDs; verify the selected ID belongs to the title. Keep ID values synthetic in bug reports.
**Supported solution:** Use only declared audio choices. Normalize display labels, request fresh playback metadata for a separate subject and clear old media state.
**Verify:** Test an available and unavailable synthetic subject; unavailable ID must produce `bad_audio`.

## English subtitles are not selected

**Symptoms:** Captions are off or a non-English track is selected.
**Possible causes:** No usable English descriptor; provider label not normalized; explicit Off or saved preference outranks English; dubbed audio disables automatic English fallback.
**Diagnose:** Check the fetched episode-specific list and language labels. Review saved preference and dubbed-audio mode.
**Supported solution:** Respect explicit Off and saved language; normalize common English aliases. Do not force a caption URL from a previous episode.
**Verify:** Run `SubtitlePreferenceTest` cases for English, user preference, Off and dubbed audio.

## Previous episode subtitles appear

**Symptoms:** Dialogue belongs to the previous episode after advancing.
**Possible causes:** Old player track retained; late async response; provider reused the same URL; wrong season/episode caption metadata.
**Diagnose:** Compare the current playback identity and caption identity; ensure logs omit raw URLs. Check whether the candidate URL was already claimed for a different episode.
**Supported solution:** Clear old caption selection on episode change, re-fetch captions, match explicit season/episode first and use `CaptionEpisodeTracker` ownership guard. Drop stale requests using a playback-generation check (recommended client pattern).
**Verify:** Run episode 2 then 12 and season 2 episode 2 cases; previous URL must not be attached.

## CC button does not work

**Symptoms:** Captions exist but CC toggle has no effect, or no caption menu appears.
**Possible causes:** Empty descriptor list; format/player mismatch; caption URL unavailable; subtitle track not attached to current player item; UI toggle state not synchronized.
**Diagnose:** Confirm descriptors have nonblank language/URL and supported SRT/VTT format; verify the player emits an error and that its current item matches selected episode.
**Supported solution:** Attach only the selected episode's usable track; clear/rebuild track selection on item change; show a useful empty state when no subtitles are available.
**Verify:** Test a local synthetic SRT/VTT file, toggle on/off, then change episodes and confirm stale track removal.

## Subtitle synchronization is wrong

**Symptoms:** Captions are consistently early or late.
**Possible causes:** Incorrect source edit, timing offset, unsupported timestamp variation or caption from a different release.
**Diagnose:** Verify episode identity first; then use a known cue and compare its displayed time with audio. Record requested offset and format.
**Supported solution:** Android `SubtitleTimeline` shifts supported SRT/WebVTT cue timestamps in milliseconds, clamps negative times to zero and preserves a minimum cue duration. It does not shift video. Unsupported formats should remain unchanged.
**Verify:** Run positive/negative offset, zero offset, VTT/SRT and boundary tests. A timing shift cannot fix wrong-episode captions.

## Environment variables are not loading

**Symptoms:** Health reports missing configuration or server uses unexpected defaults.
**Possible causes:** Wrong working directory/file path; `CVTV_ENV_FILE` set after startup; process environment overrides file; custom loader syntax differs from general dotenv.
**Diagnose:** Confirm the backend expects `backend/.env`; inspect only variable names/presence, never values in shared logs. Check service process environment and `CVTV_ENV_FILE`.
**Supported solution:** Set environment before process launch, use simple `KEY=value` syntax, and account for process variables taking precedence.
**Verify:** Restart and check secret-free health/meta for provider/missing-key state.

## Provider configuration failures

**Symptoms:** External routes return `provider_not_configured` or auth/session errors.
**Possible causes:** Missing service origin/key; unsupported signing settings; guest login disabled; expired/rejected account token; provider changes.
**Diagnose:** Inspect `missing` names and sanitized error code; validate secret presence in the deployment secret manager without printing it. Confirm fixture mode is explicit for local work.
**Supported solution:** Configure only credentials obtained through authorized channels; enable supported session flow or correct deployment settings; never turn off authentication against the live service.
**Verify:** Run mock tests first, then an authorized staging health and catalog check; health alone does not establish title entitlement.

## Regression checks and source references

Record platform, app build, backend commit, route, HTTP status/code, title/season/episode identity and fixture/live mode. Test the smallest reproduction with synthetic data before authorized staging. Useful suites are the TV Node test files and Android `EpisodeSearchTest`, `SubtitleEpisodeMatcherTest`, `SubtitlePreferenceTest` and `SubtitleTimelineTest`.

- [Android `LocalMovieBoxServer.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/LocalMovieBoxServer.kt), [MovieBoxApi.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/MovieBoxApi.kt).
- [Android episode and subtitle utilities](https://github.com/itzSNSR/CineVault/tree/main/app/src/main/java/com/example/util), [utility tests](https://github.com/itzSNSR/CineVault/tree/main/app/src/test/java/com/example/util).
- [TV router](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js), [provider](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js), [config](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js) and [tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/tree/main/backend/test).

**Limitations:** No live provider session, playback URL, current supported version or device-specific reproduction was tested in this documentation repository.
