# Authorized video playback

**Status:** Playback metadata and adapter behavior source-reviewed; live media availability is not certified.
**Scope:** The TV local playback contract and client lifecycle. This guide does not publish provider media URLs or instructions for bypassing access controls.

The local playback route returns normalized stream metadata for an authorized selection. It is not a general URL-fetch endpoint: the client supplies a title and optional provider-issued resource/audio IDs, while the adapter validates those choices against title metadata. Media references may expire and must not be treated as permanent catalog identifiers.

```mermaid
sequenceDiagram
    participant UI as Client / player
    participant API as Local API
    participant A as Authorized adapter
    participant P as Provider
    UI->>API: GET /api/playback?id=...&season=...&episode=...
    API->>API: Validate IDs, season, episode, quality
    API->>A: Playback request scoped to selected identity
    A->>P: Authorized playback metadata request
    P-->>A: Stream/audio/caption metadata
    A->>A: Normalize, reject unusable placeholder metadata
    A-->>API: Playback response
    API-->>UI: JSON metadata (short-lived)
    UI->>UI: Prepare, buffer, play, restore state
```

## Local request and response

```bash
curl "http://127.0.0.1:8787/api/playback?id=demo-film&quality=720p"
curl "http://127.0.0.1:8787/api/playback?id=demo-series&season=2&episode=5&quality=1080p"
```

The second request is illustrative and will return data only if the selected fixture/provider has that identity. Parameters are `id` (required), `season` (1–200, default 1), `episode` (1–5000, default 1), optional `quality`, and optional provider-issued `resourceId` / `audioSubjectId`.

Synthetic response; `example.invalid` is deliberately non-playable:

```json
{
  "id": "demo-series",
  "name": "Sample Series",
  "isTvShow": true,
  "season": 2,
  "episode": 5,
  "live": false,
  "provider": "fixture",
  "streams": [
    {
      "quality": "720p",
      "url": "https://example.invalid/synthetic-media.mp4",
      "size": "",
      "language": null
    }
  ],
  "subtitles": [
    {
      "language": "English",
      "lang": "en",
      "url": "/fixture/subtitles/demo.vtt",
      "format": "vtt"
    }
  ],
  "audioLanguages": [
    { "language": "English", "subjectId": "demo-series", "original": true }
  ],
  "audioSubjectId": "demo-series"
}
```

## Identity, audio and stream handling

For movies, the normalized response sets `season` and `episode` to zero in the TV provider. For series, the selected season and episode are echoed. `isTvShow` is derived from normalized title metadata. When `audioSubjectId` is supplied, the provider adapter checks it against the title's available audio-language entries before using it. Resource identifiers are likewise syntax-checked locally and must be validated by the provider against the title.

The `streams` array contains a quality label and a media reference; optional `size` and `language` may appear. TV normalization flattens nested resolution variants, removes duplicate URLs and sorts quality labels descending. It does not guarantee every returned format is supported by every client.

The reference backend can register provider-returned media references behind `/api/media/{token}`. That proxy only accepts a random token previously registered by the provider adapter; the client cannot submit an arbitrary URL. It forwards byte-range requests for seeking and supports GET/HEAD. A synthetic OpenAPI schema intentionally avoids publishable media URLs.

## Player lifecycle and compatibility

Client integration should associate metadata, player state, captions and resume position with the same title/season/episode/audio identity. On a new selection, clear or detach old media and subtitles, request fresh metadata, reject stale asynchronous results, prepare the player, surface buffering/errors, and persist resume state only for the current identity. Playback metadata caching is bounded and not a guarantee that a reference remains valid.

The TV adapter discards recognized non-content update-placeholder responses instead of returning them as playable streams. This is source behavior, not a user-facing workaround or a supported update bypass. The reported upstream version-update Boolean has not been independently verified. An application should show a clear compatibility/update error when a supported provider response requires an update, and the user should follow an authorized update path.

MP4 and HLS are common player formats, but the inspected playback adapter does not publish a stable format-capability matrix. The TV media proxy forwards upstream response headers and ranges; it does not transcode media. Android Media3 and TV/browser playback have different codec, container and subtitle support. Do not claim MP4/HLS compatibility without device-level tests.

## Errors and limitations

Observed TV errors include `bad_id` (400), `bad_quality`/`bad_audio` (400), `not_found` or `no_stream` (404), provider authorization/session errors (502), provider configuration (503), and rate limiting. Expired media proxy tokens return 404 plain text; upstream media failures can return 502. See [`ERROR-CODES.md`](ERROR-CODES.md).

Resume playback is client state and is not persisted by these local API routes. Audio switching and restoration are client responsibilities. Subtitle descriptors are optional; subtitle lookup failure is allowed to leave video playback available. A successful response is not a promise of long-lived URLs, a particular codec or entitlement to view content.

**Verified:** TV `playback`, request validation, stream normalization, audio-ID checking and tokenized range proxy; Android exposes play-info and stream/subtitle model types.
**Proposed:** Explicit expiry timestamps, normalized playback state codes and a shared audio/subtitle playback-session model.

Regression cases: movie identity zero values; exact series season/episode; invalid audio subject; unknown resource; duplicate streams; missing streams; empty subtitle list; stale metadata; expired media token; byte-range seeking; player error; update placeholder rejected as media; and never replaying previous episode state.

## Source references

- [TV `routes/api.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js) — playback query validation and short-bucket cache key.
- [TV `providers/moviebox.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) — `playback`, `flattenStreams`, subtitle normalization and placeholder filtering.
- [TV `mediaProxy.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/mediaProxy.js) and [TV `server.js`](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/server.js) — registered media references and Range support.
- [Android `MovieBoxApi.kt`](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/MovieBoxApi.kt) — `PlayInfo`, `StreamItem`, `SubtitleItem` API declarations and models.
- [TV provider integration tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/provider.integration.test.js).
