# Testing and regression handbook

**Review date:** December 2, 2026  
**Reference platforms:** CineVault Android (Kotlin/JUnit), CineVault TV (Node.js)  
**Status:** TV reference contract/auth/provider tests passed (33/33). The targeted Android Gradle test task was attempted but blocked while resolving the Android Gradle plugin; live provider tests were not run.

This guide defines a reproducible testing strategy for the local API, authorized provider compatibility, title search, episode identity, subtitle selection and playback. It distinguishes source-reviewed expectations from actual test results.

The documentation repository does not currently contain an executable backend or an automated test suite. Code examples below can be placed into a separate local test project. Do not report a live integration as working until it has been validated.

## Contents

1. Testing strategy
2. Existing reference test suites
3. Test environments
4. Running the reference tests
5. Fixture design
6. HTTP API contract testing
7. Search and pagination
8. Version compatibility
9. Episode metadata
10. Subtitle matching and language
11. Timing and playback lifecycle
12. Network, caching and failure tests
13. Security and configuration
14. Automated test examples
15. Cross-platform manual testing
16. Release acceptance and evidence
17. Source references

## 1. Testing strategy

```mermaid
flowchart TD
    A[Pure unit tests] --> B[Fixture adapter tests]
    B --> C[Local HTTP contract tests]
    C --> D[Client integration tests]
    D --> E[Authorized staging tests]
    E --> F[Cross-platform playback checks]
    F --> G[Release acceptance]
```

| Level | Scope | Requires external access? |
| --- | --- | --- |
| Unit | Parsers, normalization, episode matching, language selection, timing arithmetic | No |
| Fixture | Deterministic catalog and error cases | No |
| Contract | Local HTTP status, parameters and response schema | No |
| Integration | Client and local backend interaction | No, when using fixtures |
| Authorized staging | Supported provider contract and permitted content | Yes |
| Device acceptance | Actual rendering, controls, lifecycle and playback | Depends on test asset |

Run the inexpensive deterministic tests first. A passing fixture test demonstrates behavior against its mock contract, not current upstream availability.

## 2. Existing reference test suites

### CineVault TV

| Existing source | Coverage |
| --- | --- |
| backend/test/contract.test.js | Request/response conventions, normalization, episode pools, quality metadata and unconfigured-provider handling |
| backend/test/auth.test.js | Authentication-related test source; review its assertions before claiming specific coverage |
| backend/test/provider.integration.test.js | Mock provider integration, search, details, episodes, playback metadata and local contract |
| backend/test/support/mock-moviebox.js | Local mock service |
| backend/test/fixtures/moviebox-api.json | Fixture response data |
| backend/test/fixtures/test-credentials.js | Test-only configuration support |

Do not reuse test credentials as real provider credentials or publish private values in a report. Existing mock tests are not proof of a current provider contract.

### CineVault Android

| Existing file under app/src/test/java/com/example | Primary test area |
| --- | --- |
| util/EpisodeSearchTest.kt | Exact episode-number and title filtering |
| util/SubtitleEpisodeMatcherTest.kt | Caption identity and URL ownership |
| util/SubtitlePreferenceTest.kt | English default, language preferences and Off behavior |
| util/SubtitleTimelineTest.kt | Caption timestamp transformation |
| util/EpisodeResourcePickerTest.kt | Episode resource selection |
| util/ReleaseRegressionTest.kt | Release regression test source |
| data/local/HistoryKeyTest.kt | History identity |
| data/download/DirectFileTransferTest.kt | Direct-file transfer |
| data/download/HlsCheckpointTest.kt | HLS checkpoint handling |

The utility tests for episode search, subtitle matching, preference and timing have been reviewed in detail in the corresponding guides. Other entries are confirmed file names; their complete assertions and execution status have not been audited here.

## 3. Test environments

Maintain explicit isolation between environments.

### Local fixture

- Select fixture mode explicitly.
- Bind to 127.0.0.1.
- Use original synthetic titles, metadata and subtitle text.
- Do not require external credentials.
- Disable accidental live-provider access.

### Authorized staging

Use only supported integration settings and media you have permission to test. Keep staging credentials in protected runtime configuration. Record the provider contract revision and validation date.

### Device tests

Record application build, backend revision, OS version, player implementation, media format and network conditions. Reproduce Android, desktop and television failures independently.

### Test result labels

Use PASS, FAIL, BLOCKED, NOT_RUN and NOT_APPLICABLE. A blocked upstream test is not a passing test. A source-reviewed assertion is not an executed assertion.

## 4. Running the reference tests

Run these commands from the actual reference repositories, not from this documentation-only repository.

### TV — Node.js test runner

The reference TV repository contains backend/test/*.test.js. A root package.json was not found in the reviewed repository, so do not assume npm test is configured.

After checking the test setup and verifying a compatible Node.js runtime, a direct runner command is:

```bash
node --test backend/test/contract.test.js backend/test/auth.test.js backend/test/provider.integration.test.js
```

Executed from the read-only TV reference checkout during this documentation update: **PASS, 33 tests, 0 failures**. The tests use mocks/fixtures and do not establish live provider compatibility.

### Android — Gradle unit tests

The Android reference contains gradlew and gradlew.bat. With the correct JDK, Android SDK and project dependencies installed, the usual debug unit-test task is:

Linux/macOS:

```bash
./gradlew :app:testDebugUnitTest
```

Windows PowerShell:

```powershell
.\gradlew.bat :app:testDebugUnitTest
```

To target the reviewed subtitle and episode utilities:

```powershell
.\gradlew.bat :app:testDebugUnitTest --tests "com.example.util.SubtitleEpisodeMatcherTest" --tests "com.example.util.SubtitlePreferenceTest" --tests "com.example.util.SubtitleTimelineTest" --tests "com.example.util.EpisodeSearchTest"
```

The targeted utility command was attempted from the Android reference checkout. Gradle 9.3.1 could not resolve plugin `com.android.application:9.1.1` from its configured plugin repositories, so the task did not reach test execution. This is recorded as **BLOCKED**, not a test failure or pass. Re-run after the plugin/dependency resolution issue is addressed.

### Phase 2 execution record

| Test/check | Result |
| --- | --- |
| TV contract, auth and provider integration (`node --test backend/test/contract.test.js backend/test/auth.test.js backend/test/provider.integration.test.js`) | PASS — 33 tests, 0 failures |
| Android EpisodeSearch, subtitle matcher, preference and timing Gradle tests | BLOCKED — Android Gradle plugin 9.1.1 could not be resolved |
| Authorized live provider compatibility/playback | NOT_RUN |
| OpenAPI 3.1 validation | PASS — Redocly CLI; one non-blocking warning because this repository declares no license |
| Relative Markdown links | PASS — all local links resolve |
| `example.env` assignment names against TV source | PASS — 33 of 33 names found |

## 5. Fixture design

Use synthetic data that intentionally exposes identity and pagination bugs.

```json
{
  "titles": [
    { "id": "demo-film", "name": "Demo Film", "isTvShow": false },
    { "id": "demo-series", "name": "Demo Series", "isTvShow": true }
  ],
  "episodes": [
    { "season": 1, "episode": 1, "title": "Pilot" },
    { "season": 1, "episode": 2, "title": "Second Chapter" },
    { "season": 1, "episode": 12, "title": "Twelfth Chapter" },
    { "season": 2, "episode": 2, "title": "Return" },
    { "season": 1, "episode": 1000, "title": "Milestone" }
  ]
}
```

Add mock responses containing duplicate IDs, missing optional fields, empty lists, malformed objects, unrelated captions, delayed responses, explicit update notices and simulated errors.

No external stream URLs are needed for metadata, matching or error-handling tests. For actual playback tests, create or obtain a licensed/public-domain clip and original captions.

## 6. HTTP API contract testing

The TV local contract defaults to port 8787. Use a running compatible fixture backend.

```bash
curl -i "http://127.0.0.1:8787/api/health"
curl -i "http://127.0.0.1:8787/api/meta"
curl -i "http://127.0.0.1:8787/api/home?page=1&pageSize=20"
curl -i "http://127.0.0.1:8787/api/search?q=demo"
curl -i "http://127.0.0.1:8787/api/search?q="
curl -i "http://127.0.0.1:8787/api/details"
curl -i "http://127.0.0.1:8787/api/unknown"
```

### Contract test matrix

| ID | Input | Expected reference behavior |
| --- | --- | --- |
| API-01 | GET /api/health | 200 and readiness fields |
| API-02 | GET /api/meta | 200 and provider metadata |
| API-03 | Valid home parameters | 200 and provider-defined catalog sections |
| API-04 | Blank TV search | 400, bad_query |
| API-05 | Missing detail ID | 400, bad_id |
| API-06 | Unknown valid ID | 404 if adapter returns null |
| API-07 | Unknown route | 404, not_found |
| API-08 | POST /api/search | 405, method_not_allowed |
| API-09 | Invalid home type | 400, bad_type |
| API-10 | Search pageSize above 40 | Router passes 40 to adapter |
| API-11 | TV page=abc | Router uses page 1 |
| API-12 | Unavailable playback | 404 when provider returns null |

Validate response structure in addition to status. Health 200 does not guarantee that an external service is operational.

The original tutorial server in BACKEND.md intentionally has stricter input parsing and simplified fixture models. Test it against its own stated contract, not every reference TV behavior.

## 7. Search and pagination

| ID | Scenario | Expected result |
| --- | --- | --- |
| SR-01 | Nonempty valid query | Normalized result collection |
| SR-02 | Query containing spaces or Malayalam text | Correct encoding and safe handling |
| SR-03 | Duplicate content IDs | One normalized card per ID |
| SR-04 | Same title, different IDs | Preserve distinct records |
| SR-05 | Nested items/subject shape | Normalize supported shape |
| SR-06 | Malformed first nonempty pool | Record reference limitation; improved normalizer tries later valid pools |
| SR-07 | Android pager present | Use parsed provider pagination fields |
| SR-08 | Pager absent | Documented page-length heuristic |
| SR-09 | Older request completes after newer request | Discard old result |
| SR-10 | Load-more returns repeated IDs | No duplicates; bounded termination |
| SR-11 | Provider failure | Error, not invented or empty successful result |
| SR-12 | New query | Reset pagination and result identity |

The TV adapter estimates hasMore from normalized page length and reports a page-local total. Android can use data.pager.hasMore and totalCount when parseable. The reference TV fixture does not implement real search page slicing.

Test these differences explicitly. Do not require a fixture to simulate undocumented upstream behavior.

See [SEARCH-V2.md](SEARCH-V2.md).

## 8. Version compatibility

The exact upstream version-update Boolean and latest supported version remain unverified. Test the local response-handling behavior with mock signals, and verify supported upstream configuration separately.

| ID | Scenario | Expected |
| --- | --- | --- |
| VER-01 | Mock explicit update requirement | Compatibility error, no playback |
| VER-02 | Verified mock placeholder | Reject as selected content |
| VER-03 | Legitimate short test clip | Do not reject solely based on duration |
| VER-04 | Wrong title returned | Reject mismatched metadata |
| VER-05 | Wrong episode returned | Reject mismatched metadata |
| VER-06 | Authorized configuration revision changes | Invalidate affected caches |
| VER-07 | Authorization denied | Clear error; no bypass attempts |
| VER-08 | Unsupported version persists | Stop repeated retries and use supported update workflow |
| VER-09 | Supported update applied in staging | Re-run authorized contract tests |
| VER-10 | Placeholder reaches end | Must not mark the selected title completed |

UPSTREAM_UPDATE_REQUIRED and PLAYBACK_PLACEHOLDER are proposed local normalized error names, not confirmed upstream fields. The reference contains dummy-media handling; these tests target the safer documented compatibility behavior.

See [VERSION-COMPATIBILITY.md](VERSION-COMPATIBILITY.md).

## 9. Episode metadata

| ID | Input | Expected |
| --- | --- | --- |
| EP-01 | Query 2 with episodes 2 and 12 | Only exact episode 2 records |
| EP-02 | Query 10 with 10, 100, 1000 | Only episode 10 |
| EP-03 | S02E02 with two seasons | Season 2, episode 2 only |
| EP-04 | 1x02 | Season 1, episode 2 |
| EP-05 | EP 1000 | Exact episode 1000 |
| EP-06 | Mixed-case title fragment | Case-insensitive title match |
| EP-07 | Blank query | All loaded metadata |
| EP-08 | Sparse episode numbers | Use episode identity, not array index |
| EP-09 | Missing title | Documented display fallback |
| EP-10 | Missing duration | Mark unknown in new contracts; reference Android utility uses a display fallback |

The reference TV count-based episode-list fallback is capped at 400 generated records. Do not assume this represents the entire catalog or actual playback availability for long-running series.

## 10. Subtitle matching and language

### Identity and resource ownership

| ID | Scenario | Expected reference matcher result |
| --- | --- | --- |
| SUB-01 | S01E01 caption for S01E02 | Reject |
| SUB-02 | S01E02 caption for S01E02 | Accept |
| SUB-03 | S01E12 caption for S01E02 | Reject |
| SUB-04 | S02E02 caption for S01E02 | Reject |
| SUB-05 | E1000 caption for E100 | Reject |
| SUB-06 | Generic caption, verified current source | Accept under reference rules |
| SUB-07 | Generic caption, unrelated source | Reject |
| SUB-08 | Explicit pair differs from selection | Reject |
| SUB-09 | Explicit pair conflicts with filename | Reference prioritizes explicit pair; proposed stronger validator flags conflict |
| SUB-10 | Same exact caption URL claimed by different episode | Reject |
| SUB-11 | Resolution or codec numbers only | No recognized episode reference |
| SUB-12 | Movie without episode metadata | Reference skips episode matching; caller must validate title |

A successful episode matcher result is not proof of the correct title or release. Include cross-title and mismatched-release cases in new integration tests.

### Language and preference

| ID | Scenario | Expected |
| --- | --- | --- |
| LANG-01 | English not first in list | English selected by default |
| LANG-02 | EN, eng, English (CC), en-US | Normalize to en |
| LANG-03 | Malayalam and native label | Normalize to ml |
| LANG-04 | Preferred Tamil exists | Select Tamil |
| LANG-05 | Preferred language missing, English exists | English fallback when automatic selection enabled |
| LANG-06 | English absent, another valid track | First valid fallback when automatic selection enabled |
| LANG-07 | Explicit Off | No selected track |
| LANG-08 | Dubbed audio, automatic selection disabled | No automatic selection |
| LANG-09 | Dubbed audio, matching manual preference | Select requested language |
| LANG-10 | Empty/blank resource references | No usable track |
| LANG-11 | Next episode has its own English caption | Select new episode's resource |

See [SUBTITLE-MATCHING.md](SUBTITLE-MATCHING.md) for the complete source-reviewed algorithm.

## 11. Timing and playback lifecycle

### Timing fixtures

Original SRT text:

```srt
1
00:00:10,000 --> 00:00:12,500
An original test sentence.
```

| ID | Scenario | Expected |
| --- | --- | --- |
| TIME-01 | +1500 ms | 11.500–14.000 seconds |
| TIME-02 | -2000 ms | 8.000–10.500 seconds |
| TIME-03 | 1–2 s cue, -5000 ms | Reference retains 0–0.200 s |
| TIME-04 | Zero offset | Original text unchanged |
| TIME-05 | Hour-bearing WebVTT | Preserve dot separator and header |
| TIME-06 | Minute-only WebVTT | Known reference limitation; test improved parser |
| TIME-07 | Malformed timing line | Safe failure or documented handling |
| TIME-08 | Different edit with progressive drift | Do not report constant offset as a complete fix |

### Player lifecycle

| ID | Scenario | Acceptance |
| --- | --- | --- |
| PLAY-01 | Change episode while captions load | Old response discarded |
| PLAY-02 | Change language during playback | New valid track attached |
| PLAY-03 | Disable captions | Old track detached |
| PLAY-04 | Caption retrieval fails | Video remains usable |
| PLAY-05 | Change timing offset | Correct cue timing; preserve player state where supported |
| PLAY-06 | Seek while captions enabled | Correct cue resumes for new position |
| PLAY-07 | Switch audio version | Verify release and caption identity |
| PLAY-08 | Return to previous episode | Correct resume position and subtitle preference |
| PLAY-09 | Provider notice instead of media | No progress or completion update |

Record actual buffering, position and play/pause behavior. A unit test for timestamp arithmetic cannot establish that a real player switches captions without interruption.

## 12. Network, caching and failure tests

| ID | Scenario | Expected |
| --- | --- | --- |
| NET-01 | Local fixture server unavailable | Clear connection error |
| NET-02 | Simulated timeout | Bounded failure, no endless spinner |
| NET-03 | Malformed JSON | Schema/response error |
| NET-04 | HTTP 429 | Respect rate limits and Retry-After |
| NET-05 | HTTP 503 | Controlled retry if appropriate |
| NET-06 | HTTP 401/403 | Authorization error |
| NET-07 | Expired authorized playback metadata | Refresh through supported access or report unavailable |
| CACHE-01 | Identical catalog query | Reuse eligible cached result |
| CACHE-02 | Different page or query | Distinct cache identity |
| CACHE-03 | Cache expiration | Refresh eligible metadata |
| CACHE-04 | Capacity exceeded | Bounded eviction |
| CACHE-05 | Different authorization scopes | No cross-account data leakage |
| CACHE-06 | Update notice | Never cached as successful playback |

The reference TV cache TTL is 120000 ms, maximum 160 entries. The playback cache key contains a 15-second time bucket; this is not a separate entry TTL. Use a controllable fake clock when implementing deterministic cache tests.

## 13. Security and configuration

| ID | Scenario | Expected |
| --- | --- | --- |
| ENV-01 | Existing process value conflicts with .env | Process value wins in reference loader |
| ENV-02 | Duplicate file assignments | First assignment normally wins |
| ENV-03 | Missing file | Loader reports not loaded |
| ENV-04 | Explicit fixture mode | No external provider requests |
| ENV-05 | Unknown provider mode | Recommended validation rejects; reference selector differs |
| ENV-06 | Invalid port | Recommended validator rejects |
| SEC-01 | Public example inspection | No private credential values |
| SEC-02 | Health and metadata inspection | No tokens or signing keys |
| SEC-03 | Log inspection | Redacted credentials and sensitive URLs |
| SEC-04 | Client supplies arbitrary remote URL | Reject unsupported access |
| SEC-05 | Unauthorized content request | Fail closed |
| SEC-06 | Different account sessions | Isolated permission-sensitive state |

The public example.env contains 33 unique assignments with four populated non-secret defaults. Test that private environment files are ignored before committing; ignore rules do not protect already tracked files.

See [ENVIRONMENT.md](ENVIRONMENT.md) and [SECURITY.md](../SECURITY.md).

## 14. Automated test examples

These original examples test local synthetic metadata and do not require upstream access.

### Pure unit tests

Create a file called regression.test.cjs:

```js
const test = require('node:test');
const assert = require('node:assert/strict');

function matchesEpisode(item, season, episode) {
  return item.season === season &&
    item.episode === episode;
}

function shiftCue(start, end, offset) {
  if (offset === 0) return [start, end];
  const shifted = Math.max(0, start + offset);
  return [shifted, Math.max(shifted + 200, end + offset)];
}

function uniqueCards(cards) {
  const seen = new Set();
  return cards.filter((card) => {
    if (!card.id || seen.has(card.id)) return false;
    seen.add(card.id);
    return true;
  });
}

test('episode 2 does not match episode 12', () => {
  assert.equal(matchesEpisode({ season: 1, episode: 12 }, 1, 2), false);
});

test('same episode number in another season is rejected', () => {
  assert.equal(matchesEpisode({ season: 2, episode: 2 }, 1, 2), false);
});

test('duplicate catalog IDs are removed', () => {
  const cards = uniqueCards([
    { id: 'demo-1' },
    { id: 'demo-1' },
    { id: 'demo-2' }
  ]);
  assert.deepEqual(cards.map((card) => card.id), ['demo-1', 'demo-2']);
});

test('positive subtitle offset', () => {
  assert.deepEqual(shiftCue(10000, 12500, 1500), [11500, 14000]);
});

test('negative subtitle offset clamps to zero', () => {
  assert.deepEqual(shiftCue(1000, 2000, -5000), [0, 200]);
});

test('zero offset preserves timing', () => {
  assert.deepEqual(shiftCue(10000, 12500, 0), [10000, 12500]);
});
```

Run:

```bash
node --test regression.test.cjs
```

These tests demonstrate proposed helper behavior, not the actual Kotlin or TV source implementations.

### Local HTTP smoke tests

Create smoke.test.cjs and run it against a local fixture backend. It checks the readiness endpoint before the remaining contract tests and refuses to continue if fixture mode cannot be confirmed.

```js
const test = require('node:test');
const assert = require('node:assert/strict');

const BASE = 'http://127.0.0.1:8787';

async function request(path, options = {}) {
  const response = await fetch(new URL(path, BASE), {
    ...options,
    redirect: 'error',
    signal: AbortSignal.timeout(5000)
  });

  return {
    status: response.status,
    body: await response.json()
  };
}

test('local fixture API contract', async (t) => {
  const health = await request('/api/health');
  assert.equal(health.status, 200);
  assert.equal(health.body.provider, 'fixture');
  assert.equal(health.body.demo, true);

  await t.test('blank search returns bad_query', async () => {
    const result = await request('/api/search?q=');
    assert.equal(result.status, 400);
    assert.equal(result.body.error.code, 'bad_query');
  });

  await t.test('missing id returns bad_id', async () => {
    const result = await request('/api/details');
    assert.equal(result.status, 400);
    assert.equal(result.body.error.code, 'bad_id');
  });

  await t.test('unknown route returns not_found', async () => {
    const result = await request('/api/unknown');
    assert.equal(result.status, 404);
    assert.equal(result.body.error.code, 'not_found');
  });

  await t.test('valid search has a result array', async () => {
    const result = await request('/api/search?q=demo');
    assert.equal(result.status, 200);
    assert.ok(Array.isArray(result.body.items));
    assert.equal(typeof result.body.hasMore, 'boolean');
  });
});
```

```bash
node --test smoke.test.cjs
```

Requires a modern Node.js runtime with fetch and AbortSignal.timeout. Ensure the fixture backend is running on the specified loopback port. If a different app is listening there, stop before continuing. These examples have not been execution-tested in this documentation review.

## 15. Cross-platform manual testing

Use the same original licensed/public-domain test asset and caption fixtures on each platform when possible.

| Check | Android | Desktop | TV |
| --- | --- | --- | --- |
| Catalog loads | NOT_RUN | NOT_RUN | NOT_RUN |
| Search and pagination | NOT_RUN | NOT_RUN | NOT_RUN |
| Episode picker and exact search | NOT_RUN | NOT_RUN | NOT_RUN |
| Playback and seeking | NOT_RUN | NOT_RUN | NOT_RUN |
| Subtitle default and switching | NOT_RUN | NOT_RUN | NOT_RUN |
| Episode transition | NOT_RUN | NOT_RUN | NOT_RUN |
| Audio changes | NOT_RUN | NOT_RUN | NOT_RUN |
| Timing adjustment | NOT_RUN | NOT_RUN | NOT_RUN |
| Pause/resume | NOT_RUN | NOT_RUN | NOT_RUN |
| Network interruption | NOT_RUN | NOT_RUN | NOT_RUN |

Record whether a feature is implemented for each platform before testing it. Mark unsupported features NOT_APPLICABLE rather than PASS.

### Reproduction report

```text
Test ID:
Application build:
Backend commit:
Platform / OS:
Provider mode:
Authorized contract revision (if applicable):
Synthetic or licensed test asset:
Steps:
Expected:
Actual:
Result:
Sanitized evidence:
```

Do not attach private credentials, media links, account identifiers or copyrighted subtitle text to public issue reports.

## 16. Release acceptance and evidence

Before describing a release as tested:

- [ ] Record exact source and build revisions.
- [ ] Execute applicable unit tests.
- [ ] Execute local fixture API smoke tests.
- [ ] Verify search normalization, pagination and stale-response handling.
- [ ] Verify unsupported-version and authorization errors.
- [ ] Test episode and subtitle identity, language selection and timing.
- [ ] Test player state on supported devices.
- [ ] Verify credential and environment-file hygiene.
- [ ] Execute authorized staging tests if making live-provider compatibility claims.
- [ ] Publish actual PASS/FAIL/BLOCKED/NOT_RUN outcomes.

### Suggested release gates

A wrong-episode subtitle, unauthorized access, exposed credential, incorrect media identity or an update placeholder treated as the selected title should block a release that claims the affected feature works.

A live compatibility claim requires current authorized evidence. A passing mock test alone is insufficient.

### Current documentation evidence

| Scope | Status |
| --- | --- |
| TV reference contract/auth/provider tests | PASS — 33 tests, 0 failures |
| Android utility Gradle tests | BLOCKED — plugin resolution |
| Episode and subtitle utility test cases | Source-reviewed |
| Local API expected behavior | Source-reviewed |
| New illustrative tests in this guide | NOT_RUN |
| Live provider version and Boolean update flag | Unverified |
| Current authorized live playback | NOT_RUN |
| Android, desktop and TV acceptance matrix | NOT_RUN |

## 17. Source references

- [TV contract tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/contract.test.js)
- [TV authentication tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/auth.test.js)
- [TV provider integration tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/provider.integration.test.js)
- [TV mock service](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/support/mock-moviebox.js)
- [TV API router](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js)
- [Android utility test directory](https://github.com/itzSNSR/CineVault/tree/main/app/src/test/java/com/example/util)
- [Android EpisodeSearchTest.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/test/java/com/example/util/EpisodeSearchTest.kt)
- [Android SubtitleEpisodeMatcherTest.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/test/java/com/example/util/SubtitleEpisodeMatcherTest.kt)
- [Android SubtitlePreferenceTest.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/test/java/com/example/util/SubtitlePreferenceTest.kt)
- [Android SubtitleTimelineTest.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/test/java/com/example/util/SubtitleTimelineTest.kt)

Main-branch links may change. Record exact commits when running tests. No test pass is asserted merely because the source contains a test.

---

[Main README](../README.md) · [API reference](API-REFERENCE.md) · [Search V2](SEARCH-V2.md) · [Version compatibility](VERSION-COMPATIBILITY.md) · [Subtitle matching](SUBTITLE-MATCHING.md) · [Environment](ENVIRONMENT.md)
