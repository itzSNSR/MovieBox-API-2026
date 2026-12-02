# Version compatibility — MovieBox API 2026

**Source review:** December 2, 2026  
**Reference platforms:** CineVault Android and CineVault TV  
**Status:** Configuration and update-placeholder handling reviewed in source. Current upstream version requirements and the reported Boolean update flag have not been independently verified.

## Contents

1. Why version compatibility matters
2. Separate version namespaces
3. Source-reviewed configuration
4. The Update App video problem
5. What is known about version update = true
6. Compatibility state model
7. Update-response detection
8. Backend error contract
9. Client-side behavior
10. Configuration and cache lifecycle
11. Supported update workflow
12. Troubleshooting
13. Regression tests
14. Source references

## 1. Why version compatibility matters

An integration can successfully search a catalog and retrieve title details but fail at playback. The provider can change supported client versions, request formats, authentication requirements or response schemas independently of the consuming application.

A reported MovieBox-specific symptom is an update-placeholder video appearing instead of the selected movie or episode. Both inspected CineVault implementations contain explicit code for recognizing and handling placeholder or dummy media. The presence of this code confirms that developers addressed this failure mode; it does not establish that the condition occurs today, nor that a particular version value resolves it.

The correct compatibility objective is to recognize unsupported responses, keep them out of successful playback state, and restore functionality through an authorized, supported client or provider update.

## 2. Separate version namespaces

| Version | What it describes | Example purpose |
| --- | --- | --- |
| Application release | Your own Android, desktop or TV application | Installation and app upgrades |
| Local API revision | Contract between client and backend | JSON schema and route compatibility |
| Upstream supported version | Provider-approved integration version | Provider compatibility |
| Upstream version code | Numeric or provider-defined client revision | Version comparison by the provider |
| Authentication protocol version | Provider-authorized authentication scheme | Request compatibility |
| OS compatibility | Supported execution environment | Runtime and platform support |
| Documentation revision | Date or revision of this handbook | Reproducibility |

These values are not interchangeable.

For example, upgrading the consuming app from one release to another does not necessarily update its authorized provider integration. Likewise, changing a local API schema revision does not change the supported upstream version.

The TV health endpoint currently returns a local version value of 1. That value must not be used as evidence of the provider's current app version.

## 3. Source-reviewed configuration

The TV configuration module contains these version-related environment variables:

| Name | Meaning |
| --- | --- |
| MOVIEBOX_VERSION | Provider adapter version setting |
| MOVIEBOX_OFFICIAL_VERSION | Upstream client version configuration |
| MOVIEBOX_OFFICIAL_VERSION_CODE | Upstream client version-code configuration |
| MOVIEBOX_OS_VERSION | OS version setting used by the adapter |
| MOVIEBOX_SIGNATURE_VERSION | Authentication protocol version setting |

All five names were observed in backend/config/config.js. Four of them, excluding MOVIEBOX_VERSION, were also found in the reference backend/.env.example.

The existence of these variables is source-reviewed. Their currently supported values, provider acceptance criteria and official availability are not confirmed by this documentation. Source defaults may be stale and should not be treated as instructions to impersonate a different client.

### Public environment template

The documentation repository's example.env leaves these values blank:

```dotenv
MOVIEBOX_VERSION=
MOVIEBOX_OFFICIAL_VERSION=
MOVIEBOX_OFFICIAL_VERSION_CODE=
MOVIEBOX_OS_VERSION=
MOVIEBOX_SIGNATURE_VERSION=
```

Fill a private environment only with settings issued or documented for your authorized integration. Do not publish private keys, tokens, session data or device identifiers.

### Validate configuration at startup

Version configuration should be parsed and checked independently from credentials. Missing required values should cause a clear configuration failure instead of triggering repeated external requests.

Do not infer that version strings are always semantic versions. Some providers use dates, build numbers or opaque identifiers. Numeric comparison and minimum-version rules should follow the provider's documented scheme.

## 4. The Update App video problem

The inspected TV provider defines functions named isDummyStream and isDummyStreams and contains logic to discard a dummy stream before it reaches the television.

The Android embedded server also contains logic for identifying dummy media. Some of the inspected implementation attempts to bypass the placeholder. This handbook does not reproduce those bypass paths.

The important verified finding is that an HTTP success response and a media descriptor can still represent a provider notice rather than the selected title.

### Failure model

```mermaid
flowchart TD
    A[User selects title] --> B[Authorized playback request]
    B --> C{Response classification}
    C -->|Valid authorized media| D[Validate title and episode identity]
    C -->|Explicit update requirement| E[UPSTREAM_UPDATE_REQUIRED]
    C -->|Known placeholder| F[PLAYBACK_PLACEHOLDER]
    C -->|Unavailable or unknown| G[PLAYBACK_UNAVAILABLE]
    D --> H[Present media to player]
    E --> I[Explain supported update]
    F --> I
    G --> J[Show unavailable state]
```

The presence of a short video, a low-resolution file or an unfamiliar URL alone does not establish an update requirement. A legitimate trailer, short film or test asset can have these characteristics. Use supported provider metadata and verified response classifications rather than guessing from duration alone.

## 5. What is known about version update = true

The project maintainer reported that a Boolean version-update setting is important for preventing an Update App video response.

The source review has not independently established:

- The exact field name and location of that setting.
- Whether the setting is a local configuration option, provider request field or response field.
- Whether true means update available, update required, update completed, or something else.
- Whether the current supported API contract documents or accepts it.
- Whether changing it would resolve the reported playback issue.

It should therefore remain marked **unverified** rather than published as a working fix.

Do not invent a variable named MOVIEBOX_VERSION_UPDATE or assume that setting an arbitrary flag to true provides legitimate access. Record the exact supported contract once it is confirmed through authorized documentation or a controlled test.

### Evidence record

| Finding | Evidence level |
| --- | --- |
| Version-related configuration exists | Source-reviewed |
| TV recognizes and discards dummy streams | Source-reviewed |
| Android contains dummy-media handling | Source-reviewed |
| Update App video is a reported playback symptom | Maintainer report and source comments |
| Exact Boolean version-update field | Unverified |
| Latest supported upstream version | Unverified |
| Successful playback after a supported update | Not tested in this review |

## 6. Compatibility state model

A replacement backend should distinguish different failures instead of reducing every issue to an empty stream list.

The following states are proposed for a local implementation; they are not official MovieBox status names.

| State | Meaning | Action |
| --- | --- | --- |
| UNCONFIGURED | Required integration configuration is missing | Configure authorized access |
| READY | Adapter reports readiness | Continue with permitted operations |
| UPDATE_REQUIRED | Supported provider signal requests an update | Stop playback and explain update |
| PLACEHOLDER | Verified non-content placeholder returned | Reject as playable media |
| AUTHORIZATION_FAILED | Access is not authorized | Use supported authorization workflow |
| SERVICE_UNAVAILABLE | Provider or network failure | Controlled retry if appropriate |
| UNKNOWN | Response cannot be classified safely | Report failure, retain diagnostics |

READY means the adapter is configured and compatible according to the available evidence. It does not grant viewing entitlement or guarantee that a specific title is playable.

A new playback request should begin with its own identity and state rather than reusing a previously successful result.

## 7. Update-response detection

A robust application can use an explicit response classifier before attaching media to the player.

This original example operates on synthetic, already-normalized metadata. It does not reproduce upstream signing, request fields, placeholder fingerprints or alternate media retrieval.

```js
function classifyPlayback(result, expected) {
  if (!result || typeof result !== 'object') {
    return { state: 'UNKNOWN', playable: false };
  }

  // These are proposed local adapter fields, not confirmed
  // MovieBox response keys.
  if (result.updateRequired === true) {
    return { state: 'UPDATE_REQUIRED', playable: false };
  }

  if (result.placeholder === true) {
    return { state: 'PLACEHOLDER', playable: false };
  }

  if (result.authorized !== true) {
    return { state: 'AUTHORIZATION_FAILED', playable: false };
  }

  if (result.id !== expected.id) {
    return { state: 'UNKNOWN', playable: false };
  }

  if (expected.isTvShow &&
      (result.season !== expected.season ||
       result.episode !== expected.episode)) {
    return { state: 'UNKNOWN', playable: false };
  }

  if (!Array.isArray(result.streams) ||
      result.streams.length === 0) {
    return { state: 'SERVICE_UNAVAILABLE', playable: false };
  }

  return { state: 'READY', playable: true };
}
```

The local adapter must derive updateRequired, placeholder and authorized from trustworthy supported information. A caller-supplied Boolean is not evidence of authorization. This example assumes that the adapter already validated each stream descriptor and its permissions.

### Synthetic test inputs

```js
const expected = {
  id: 'demo-series',
  isTvShow: true,
  season: 1,
  episode: 2
};

classifyPlayback({ updateRequired: true }, expected);
// { state: 'UPDATE_REQUIRED', playable: false }

classifyPlayback({ placeholder: true }, expected);
// { state: 'PLACEHOLDER', playable: false }

classifyPlayback({
  authorized: true,
  id: 'demo-series',
  season: 1,
  episode: 12,
  streams: [{ quality: '720p' }]
}, expected);
// { state: 'UNKNOWN', playable: false }
```

These cases are illustrative and have not been executed as part of the documentation update.

## 8. Backend error contract

The TV local API already uses an error envelope containing code and message. A compatibility-aware replacement can extend that envelope with documented local error codes.

### Proposed update-required response

HTTP status: 409 Conflict (a local design choice, not an existing confirmed upstream status).

```json
{
  "error": {
    "code": "UPSTREAM_UPDATE_REQUIRED",
    "message": "The provider requires a supported integration update."
  }
}
```

### Proposed placeholder response

HTTP status: 502 Bad Gateway.

```json
{
  "error": {
    "code": "PLAYBACK_PLACEHOLDER",
    "message": "The provider returned a notice instead of playable content."
  }
}
```

| Proposed error | Suggested HTTP status |
| --- | --- |
| UPSTREAM_UPDATE_REQUIRED | 409 |
| PLAYBACK_PLACEHOLDER | 502 |
| PLAYBACK_UNAVAILABLE | 404 or appropriate upstream failure status |
| PROVIDER_NOT_CONFIGURED | 503 |
| PROVIDER_UNAUTHORIZED | 401 or 403, according to the actual failure |

These are proposed local conventions. An existing client may depend on differently cased error names or different status codes, so introducing them requires coordinated contract tests.

Keep public diagnostics minimal. Do not expose raw authorization headers, private credentials, device IDs, upstream resource URLs or stack traces.

## 9. Client-side behavior

### When an update is required

1. Keep the selected title and episode visible.
2. Stop or avoid starting placeholder playback.
3. Clear invalid media and subtitle state.
4. Display a clear message that the integration requires a supported update.
5. Offer an appropriate official or authorized update workflow.
6. Retry only after the supported update has been applied and the adapter reports readiness.

Do not advance continue-watching progress based on a placeholder video. Do not mark an episode as completed because a notice reached its end.

The Android, desktop and TV clients should present the same compatibility state even if their local request/response envelopes differ.

### Avoid stale asynchronous results

```js
let playbackGeneration = 0;

async function loadSelection(selection, getMetadata, player) {
  const generation = ++playbackGeneration;
  player.clearSubtitles();

  try {
    const metadata = await getMetadata(selection);
    if (generation !== playbackGeneration) return;

    const status = classifyPlayback(metadata, selection);

    if (!status.playable) {
      player.clearMedia();
      player.showError(status.state);
      return;
    }

    player.setMetadata(metadata);
  } catch (error) {
    if (generation !== playbackGeneration) return;
    player.clearMedia();
    player.showError('SERVICE_UNAVAILABLE');
  }
}
```

This is illustrative client pseudocode. The player methods represent application-defined operations, not browser or Media3 built-ins.

## 10. Configuration and cache lifecycle

The inspected TV router caches successful responses in a bounded Map. Its default cache TTL is 120,000 ms; the playback cache key includes a 15-second time bucket. The bucket is not a distinct 15-second entry expiry.

When a supported upstream integration update changes configuration, cached media metadata may no longer be valid.

Recommended policy:

| Cache category | Update handling |
| --- | --- |
| Search results | Invalidate if the provider contract or normalization changes |
| Title details | Refresh when schema or provider identity changes |
| Episode metadata | Refresh affected titles and seasons |
| Playback metadata | Invalidate when compatibility or permission changes |
| Subtitles | Revalidate against current episode and media identity |
| Update notices | Never store as successful playable media |

Use a local configuration revision to namespace caches. The revision should be a non-secret deployment identifier, not a hash of private credentials.

```js
function cacheKey({ revision, provider, operation, params }) {
  return JSON.stringify([revision, provider, operation, params]);
}
```

This is a proposed cache-key format. For permission-sensitive data, also isolate entries by the applicable authorization scope; do not use raw tokens as cache keys or log fields.

Clear affected state before retrying after an authorized update. A restart alone does not prove compatibility has been restored.

## 11. Supported update workflow

### Step 1 — establish the supported contract

Consult the provider's official update or partner documentation for the integration you are authorized to use. Record the supported version, version code if applicable, protocol requirements and date.

Do not copy a version or credential from an unrelated app merely to make a request appear to originate from that app.

### Step 2 — review configuration

Compare documented requirements with the deployed adapter configuration. Validate the values and separate application release numbers from provider compatibility fields.

### Step 3 — prepare a controlled deployment

Test against synthetic fixtures first. Then test permitted catalog and playback operations in an authorized staging environment using licensed or public-domain media.

### Step 4 — run regression tests

Check health, search, home, details, episode metadata, authorized playback, subtitles and audio selection. Verify that update notices are not treated as media.

### Step 5 — publish and monitor

Document the verified compatibility date and the tested scope. Deploy the supported revision through normal release controls. Monitor error rates without recording private data or media URLs.

Rollback the local application code if required, but do not restore an unsupported provider version or evade a mandatory update requirement.

### Compatibility record template

```yaml
reviewDate: "YYYY-MM-DD"
applicationRevision: "documented-local-release"
localApiRevision: "1"
providerContractRevision: "authorized-documented-revision"
sourceCommit: "commit-sha"
validation:
  fixtureTests: not_run
  authorizedSearch: not_run
  authorizedPlayback: not_run
  subtitleMatching: not_run
  updateNoticeHandling: not_run
result: unverified
```

This is a recordkeeping template, not a live provider configuration file.

## 12. Troubleshooting

| Symptom | Investigate |
| --- | --- |
| Search works but playback returns an update notice | Provider-supported version and playback response classification |
| Health returns 200 but playback fails | Adapter readiness, authorization, compatibility and title availability |
| App upgrade does not fix playback | Application and upstream revisions may be independent |
| A notice appears in continue watching | Placeholder classification and progress tracking |
| Subtitle belongs to a previous episode | Stale playback generation and caption matching |
| Old result returns after configuration changes | Cache invalidation and revision namespace |
| Android works but TV does not | Different adapter revisions, configuration and local contracts |
| Multiple retries return the same update requirement | Stop retries and use the supported update process |
| Version flag exists but meaning is unclear | Obtain the documented field semantics; do not guess |

### Diagnostic sequence

- Reproduce the local API behavior with a synthetic fixture.
- Check local health and configuration readiness.
- Confirm the provider-supported integration revision.
- Separate authorization errors from transport and compatibility errors.
- Validate the selected title and episode against returned metadata.
- Record sanitized error codes and test date.

A successful search is not sufficient evidence that authorized playback works.

## 13. Regression tests

The existing TV reference contains mock provider integration tests covering catalog, search, details, episodes, playback metadata and the local API contract. They do not, by themselves, establish present-day upstream compatibility.

Recommended additional test matrix:

| Test | Expected result |
| --- | --- |
| Missing version configuration | Explicit configuration error |
| Supported mock version | Adapter proceeds with permitted fixture operation |
| Explicit mock update-required signal | UPSTREAM_UPDATE_REQUIRED |
| Verified mock placeholder | PLAYBACK_PLACEHOLDER |
| Legitimate short licensed clip | Not rejected solely because of duration |
| Wrong title identifier | Reject playback metadata |
| Episode 12 returned for episode 2 | Reject mismatched metadata |
| Old async response after episode switch | Discard response |
| Update notice cached as media | Must not occur |
| Supported configuration revision changes | Invalidate affected cache entries |
| Authorization failure | No automatic attempt to evade access controls |
| Network timeout | Clear failure state and bounded retry |
| Valid episode subtitles after supported update | Correct episode and language |
| Mock provider unavailable | Error rather than invented stream URL |

### Example unit tests

```js
const assert = require('node:assert/strict');

const selection = {
  id: 'demo-series',
  isTvShow: true,
  season: 1,
  episode: 2
};

assert.equal(
  classifyPlayback({ updateRequired: true }, selection).state,
  'UPDATE_REQUIRED'
);

assert.equal(
  classifyPlayback({ placeholder: true }, selection).playable,
  false
);

assert.equal(
  classifyPlayback({
    authorized: true,
    id: 'demo-series',
    season: 1,
    episode: 12,
    streams: [{ quality: '720p' }]
  }, selection).playable,
  false
);

assert.equal(
  classifyPlayback({
    authorized: false,
    id: 'demo-series',
    streams: [{ quality: '720p' }]
  }, selection).state,
  'AUTHORIZATION_FAILED'
);
```

Place these assertions in the same module as the illustrative classifier in section 7. These are proposed tests, not newly executed results.

## 14. Source references

| Reference | Reviewed evidence |
| --- | --- |
| [TV configuration module](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js) | Version-related environment variables |
| [TV environment template](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/.env.example) | Published configuration names |
| [TV provider implementation](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) | Presence of dummy-stream detection and rejection |
| [TV API router](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js) | Health and local cache contract |
| [Android embedded server](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/data/network/LocalMovieBoxServer.kt) | Presence of dummy-media handling |
| [TV integration tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/provider.integration.test.js) | Existing mock contract coverage |

Reviewed source blob identifiers:

- TV config.js: 232fdbd8cf377b179dc14416feb20382fbdde7c7
- TV moviebox.js: 705eb40a0229ee1af64685b178635317d0e73fdc
- Android LocalMovieBoxServer.kt: 17b606c94975cbe89f974444917bb35532d0b439

Main-branch links may change over time. These blob identifiers identify the reviewed file contents, not a complete tested release.

No private credentials, instructions for defeating update requirements or unauthorized media links are included. The reported version-update Boolean and latest supported upstream version remain unverified.

---

[Main README](../README.md) · [Environment guide](ENVIRONMENT.md) · [Backend guide](BACKEND.md) · [Search V2](SEARCH-V2.md) · [Subtitle matching](SUBTITLE-MATCHING.md)
