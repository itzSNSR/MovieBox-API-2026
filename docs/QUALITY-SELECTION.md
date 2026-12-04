# Stream quality and selection

**Status:** TV stream normalization is source-reviewed. Adaptive quality policy and network recommendations are proposed unless stated otherwise.
**Scope:** Resolution labels, deduplication, ordering and client/player choices.

The TV adapter flattens direct and nested stream descriptors into a stable list of `{quality,url,size,language}` records, removes duplicate URLs and sorts the list by descending numeric quality. This is normalization, not proof that the player supports every rendition or that a user-selected label exists upstream.

```mermaid
flowchart LR
    A[Provider stream descriptor] --> B[Flatten nested variants]
    B --> C[Normalize resolution label]
    C --> D[Discard missing URL / duplicate URL]
    D --> E[Sort high to low]
    E --> F[Client chooses supported option]
    F --> G[Player prepare / switch / recover]
```

## Labels and ordering

The source configuration maps 360, 480, 720, 1080 and 2160 to `360p`, `480p`, `720p`, `1080p` and `4K`. Unknown numeric resolutions are rendered as `<n>p`; `Auto` is preserved as automatic quality. The normalizer reads resolution from nested `resolution`, `quality` or `definition` fields and direct stream fields. Duplicate removal is by URL. Sorting ranks numeric values and recognizes 4K/2160 as 2160.

Synthetic response:

```json
{
  "streams": [
    { "quality": "1080p", "url": "https://example.invalid/demo-1080.mp4", "size": "", "language": null },
    { "quality": "720p", "url": "https://example.invalid/demo-720.mp4", "size": "", "language": null },
    { "quality": "360p", "url": "https://example.invalid/demo-360.mp4", "size": "", "language": null }
  ]
}
```

All URLs are non-working examples. The local playback endpoint may return a same-origin media proxy reference instead of a provider URL.

## Automatic quality, adaptive delivery and recommendations

**Verified behavior:** quality labels are normalized and a list is sorted highest-first. A playback request may include an optional `quality` label. The source does not establish a universal automatic-selection algorithm based on bandwidth, screen size or device capability.

**Proposed client behavior:** select the highest supported quality within measured network/decoder constraints; offer an explicit Auto option; use HLS/DASH adaptation only when the stream is actually an adaptive manifest and the player supports its codecs; avoid assuming a URL extension determines format. When switching, preserve playback position if the player can map it safely, verify the new stream belongs to the same content/audio identity, and retain the prior selection only as a user preference—not as a reusable media reference.

The TV proxy supports byte ranges for seeking and exposes upstream range-related response headers. That does not make a progressive MP4 stream adaptive, nor does it provide transcoding. HLS/MP4 compatibility requires validation on each Android, Windows, web and TV player target.

## Failure handling and regression coverage

Invalid quality syntax returns HTTP 400 `bad_quality`. A valid label that is unavailable upstream may still produce no stream or an upstream failure. Empty stream lists produce `no_stream` or playback-unavailable errors; clients should show a recoverable error and avoid silently declaring playback successful. Retry a fresh metadata request only when appropriate; do not repeat stale or expired references.

**Verified:** `flattenStreams`, `qualityLabel`, `rank`, configuration labels and URL de-duplication.
**Proposed:** measured-bandwidth recommendations, adaptive switching policy, codec capability negotiation and player-specific quality ranking.

Regression tests: resolutions 360/480/720/1080/2160; `Auto`; unknown labels; nested and direct descriptors; duplicate URLs; missing URL; unsupported format; selected unavailable quality; switch failure; stale references; Range support; and player capability filtering.

## Source references

- [TV provider `moviebox.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) — `qualityLabel`, `bestDisplayQuality`, `flattenStreams`, `rank`.
- [TV config](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js) — quality labels.
- [TV media proxy](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/mediaProxy.js) — Range forwarding.
- [TV contract tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/contract.test.js) — flattening, duplicate removal and quality ordering.
- [Android `MovieModels.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/model/MovieModels.kt) — `StreamItem`.
