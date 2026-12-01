# Environment configuration

The names in [example.env](../example.env) were observed in the TV [example file](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/.env.example) or [configuration module](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js). PORT=8787 matches the source. HOST=127.0.0.1 is a deliberate safer local-development default instead of the reference's 0.0.0.0. Fixture mode is intended for local demonstration.

| Variables | Purpose |
| --- | --- |
| CVTV_PROVIDER | Select the configured adapter |
| PORT, HOST | HTTP listen port and interface |
| CVTV_PUBLIC_ORIGIN, CVTV_ALLOWED_ORIGINS | Public origin and allowed origins |
| MOVIEBOX_BASE_URL, MOVIEBOX_HOST, MOVIEBOX_REFERER | Authorized service configuration |
| MOVIEBOX_APP_KEY, MOVIEBOX_APP_KEY_ENCODING, MOVIEBOX_SIGNING_SCHEME, MOVIEBOX_SIGNATURE_VERSION, MOVIEBOX_SIGNING_ENABLED | Provider-authorized request authentication configuration |
| MOVIEBOX_USER_TOKEN, MOVIEBOX_SESSION, MOVIEBOX_GUEST_LOGIN, MOVIEBOX_AUTH_BASE_URL, MOVIEBOX_AUTH_HOST | Authorized session configuration |
| MOVIEBOX_APP_ID, MOVIEBOX_OFFICIAL_VERSION, MOVIEBOX_OFFICIAL_VERSION_CODE, MOVIEBOX_VERSION, MOVIEBOX_OS_VERSION | Supported client/version configuration |
| MOVIEBOX_DEVICE_ID, MOVIEBOX_GAID, MOVIEBOX_API_SP_CODE, MOVIEBOX_SP_CODE, MOVIEBOX_REGION | Provider-specific configuration; avoid publishing device identifiers |
| MOVIEBOX_CAT_MOVIES, MOVIEBOX_CAT_SERIES | Category configuration |
| TMDB_API_KEY, TMDB_REGION | Optional metadata service |

Copy example.env to a private .env in a compatible backend. Blank values are intentional: use authorized settings from the provider rather than guessed defaults. Do not publish private keys, session tokens, device identifiers or real .env files. This repository does not include a live provider setup or claim the blank values are sufficient for live access.
