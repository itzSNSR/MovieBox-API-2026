# Upstream version compatibility

## Important distinction

The CineVault application release and the upstream provider's supported version are independent. The TV configuration exposes MOVIEBOX_OFFICIAL_VERSION, MOVIEBOX_OFFICIAL_VERSION_CODE and MOVIEBOX_VERSION. Their presence is source-reviewed; the exact currently supported upstream values and the reported version-update Boolean behavior have not been independently verified.

## Reported symptom

An unsupported or outdated client may receive an Update App notice or an update video instead of the intended playback response. This report is not a live-verified finding. Do not treat that notice as a movie, cache it as successful playback, or try to defeat a mandatory update/access restriction.

## Recommended compatibility workflow

- Track provider-supported releases and documented version requirements.
- Keep upstream version configuration separate from your own app version.
- Validate media metadata against the requested title and episode.
- If an update notice or unsupported-version response is identified, report a compatibility error, invalidate stale playback state and require a supported update.
- Re-run the search, metadata, playback and subtitle regression tests after authorized updates.

Proposed local error code: UPSTREAM_UPDATE_REQUIRED (not a confirmed existing CineVault code).

Source: [TV configuration](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js).
