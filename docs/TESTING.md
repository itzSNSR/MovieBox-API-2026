# Regression test checklist

Status: planned; not executed as part of this documentation commit.

- Fixture health and empty/nonempty search; invalid input and page limits.
- Authorized upstream search request compatibility and response normalization.
- Metadata and season/episode identity consistency.
- Supported-version update; update notice must become an explicit compatibility error, not successful playback.
- Caption explicit identity, filename identity, wrong-season and wrong-episode rejection, shared URL rejection, stale asynchronous response and language preference.
- Positive/negative timing offsets, invalid cue formats, WebVTT minute-only timestamps.
- Playback using licensed or public-domain fixtures; unavailable provider, timeout and expired URL handling.
- Confirm no credentials, device identifiers, media links or copyrighted subtitle text appear in commits or logs.

Reference tests: [TV contract tests](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/test/contract.test.js) and [Android utility tests](https://github.com/itzSNSR/CineVault/tree/main/app/src/test/java/com/example/util).
