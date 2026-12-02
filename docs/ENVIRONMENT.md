# Environment configuration — complete variable reference

**Source review:** December 2, 2026  
**Reference implementation:** CineVault TV, Node.js  
**Configuration template:** [example.env](../example.env)  
**Status:** All 33 variable names are source-reviewed. Current live-provider configuration, supported upstream versions and the reported version-update Boolean are unverified.

This guide explains every variable in the public environment template, how the reference backend loads configuration, how to develop safely with fixtures, and how to diagnose configuration failures. It does not provide a working external-provider credential set.

## Contents

1. Configuration architecture
2. Quick start and safe defaults
3. File loading and precedence
4. Runtime and provider selection
5. Deployment and origins
6. Authorized service connection
7. Version compatibility
8. Authentication configuration
9. Session and device configuration
10. Catalog and optional metadata
11. Complete variable inventory
12. Values that are not environment variables
13. Configuration validation
14. Deployment and secret management
15. Troubleshooting and acceptance tests
16. Source references

## 1. Configuration architecture

```mermaid
flowchart TD
    A[Public example.env] --> B[Private backend/.env]
    C[Process environment / secret manager] --> D[Environment loader]
    B --> D
    D --> E[Configuration module]
    E --> F[Provider selector]
    E --> G[HTTP server]
    F --> H[Fixture adapter]
    F --> I[Authorized external adapter]
    E --> J[Optional metadata integration]
```

The environment file is an input to the backend, not an API response or frontend settings file. Its purpose is to separate runtime configuration from application code.

Three reference files establish the configuration behavior:

| File | Responsibility |
| --- | --- |
| [config/loadEnv.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/loadEnv.js) | Read a private file and populate missing process environment values |
| [config/config.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js) | Read variables, parse selected values and apply defaults |
| [providers/index.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/index.js) | Choose the active adapter |

The documentation repository itself does not contain an executable backend. Use the example server in [BACKEND.md](BACKEND.md) for a minimal local exercise or an actual compatible backend for integration testing.

## 2. Quick start and safe defaults

The published template deliberately selects local fixture mode:

```dotenv
CVTV_PROVIDER=fixture
PORT=8787
HOST=127.0.0.1
TMDB_REGION=IN
```

| Setting | Reason |
| --- | --- |
| fixture | Synthetic data without live-provider credentials |
| 8787 | Matches the reference TV default port |
| 127.0.0.1 | Restricts the development listener to the local machine |
| IN | Matches the reference metadata region default |

The reference provider template selects moviebox and the reference bind address is 0.0.0.0. The public template intentionally changes those defaults for safer local development.

### Create a private file

From a compatible backend's project directory, assuming example.env is present and backend/ exists:

Linux/macOS:

```bash
cp example.env backend/.env
```

Windows PowerShell:

```powershell
Copy-Item example.env backend/.env
```

Adjust the paths to match the actual project. Do not overwrite an existing private file without checking its contents and creating a protected backup if needed.

For the standalone tutorial in BACKEND.md, place the environment file beside server.js and launch the tutorial with Node's --env-file option. That tutorial does not consume all 33 variables.

### Minimum local configuration

The original local tutorial only needs CVTV_PROVIDER, PORT and HOST. No external account or provider key is required for that tutorial.

The full example.env is an inventory of the existing reference backend's configuration names, not an assertion that every variable is required for every adapter.

## 3. File loading and precedence

The inspected custom environment loader:

1. Determines the file path using process.env.CVTV_ENV_FILE or the normal backend/.env location.
2. Attempts to read that file as UTF-8.
3. Splits the text into LF or CRLF lines.
4. Ignores blank lines and lines whose first non-whitespace character is #.
5. Splits assignments at the first equals character.
6. Removes a matching pair of surrounding single or double quotes.
7. Adds the value only when the corresponding process environment variable is undefined.

The loader returns a status object indicating whether the file was loaded, its path and the number of newly assigned keys. It does not print environment values.

### Precedence rules

| Condition | Result |
| --- | --- |
| Variable already exists in process environment | Existing process value wins |
| Variable absent from process environment | First matching file assignment can populate it |
| Variable explicitly set to an empty process string | File loader does not replace it |
| Duplicate assignments in the file | First assignment normally wins |
| File unavailable | Loader reports loaded=false |
| Variable absent or empty when configuration uses logical OR | Configuration module may apply its own fallback |

The last distinction is important. An empty value can be preserved by the loader and still activate a default when the configuration module reads it.

### Supported syntax

```dotenv
# Separate comment
CVTV_PROVIDER=fixture
PORT=8787
HOST="127.0.0.1"
CVTV_PUBLIC_ORIGIN=
```

This loader is intentionally minimal. It does not implement a shell interpreter, variable expansion, multiline values, escape decoding or general dotenv syntax. Inline comments are not explicitly stripped. Avoid duplicate assignments and keep comments on separate lines.

Do not execute a private environment file as a shell script merely to load it.

### Overriding the file path

CVTV_ENV_FILE must be set before the loader runs. Placing an override inside the default .env does not cause that invocation to reopen another file.

Example using a private file that contains local fixture configuration:

Linux/macOS:

```bash
CVTV_ENV_FILE=/path/to/private/fixture.env node backend/server.js
```

Windows PowerShell:

```powershell
$env:CVTV_ENV_FILE = "C:\private\fixture.env"
node backend/server.js
```

These commands assume the actual TV-style backend is installed and available at backend/server.js. The documentation repository does not contain that file.

## 4. Runtime and provider selection

### CVTV_PROVIDER

- Type: string.
- Public template: fixture.
- Source property: config.provider.
- Purpose: select the active adapter.

The source provider selector explicitly returns the fixture adapter only when the configured value equals fixture. Otherwise it returns the MovieBox adapter. There is no automatic fallback from a failed external adapter to fixtures.

This means a missing, misspelled or unexpected mode must not be assumed to select synthetic data. Explicitly select fixture when testing, and verify health before issuing requests.

A new backend should reject unsupported provider mode names instead of silently choosing an external adapter.

### PORT

- Type: integer.
- Public template and source default: 8787.
- Source property: config.port.
- Purpose: HTTP listen port.

The reference uses parseInt with radix 10. It does not make every malformed input safe. A production wrapper should reject invalid ports, including partially numeric values, before listening.

A different process may already be using the selected port. Choose another free local port and update the client base URL if needed.

### HOST

- Type: listen address or hostname.
- Public template: 127.0.0.1.
- Reference default: 0.0.0.0.
- Source property: config.host.

Loopback allows local development without exposing the service to other network devices. Binding to 0.0.0.0 listens on all IPv4 interfaces and can expose the service if the network permits it.

For remote deployment, use an appropriately protected listener, TLS, firewall rules and application authorization. Changing HOST is not an authentication mechanism.

### CVTV_ENV_FILE

- Type: path.
- Public template: blank.
- Source: loadEnv.js rather than config.js.
- Purpose: override the private configuration file location before loading.

Relative paths are resolved by the runtime's filesystem behavior. Use an explicit private path when launching through a service manager whose working directory may differ.

## 5. Deployment and origins

### CVTV_PUBLIC_ORIGIN

- Type: URL/origin string.
- Public and reference default: blank.
- Source property: config.publicOrigin.

Identifies the application's own public origin when configured for deployment. Use the actual origin of a service you control.

Illustrative reserved domain:

```dotenv
CVTV_PUBLIC_ORIGIN=https://api.example.invalid
```

The example domain is intentionally nonfunctional. A configured origin does not itself create DNS records, obtain a certificate or start a public service.

### CVTV_ALLOWED_ORIGINS

- Type: comma-separated origins.
- Public and reference default: blank.
- Source property: config.allowedOrigins.

The configuration module splits the value at commas and removes empty entries. It does not trim each resulting entry in the reviewed expression. Avoid stray spaces.

```dotenv
CVTV_ALLOWED_ORIGINS=https://app.example.invalid,https://tv.example.invalid
```

An origin normally contains scheme, hostname and optional port, not a page path. Exact server enforcement and behavior with an empty list should be tested independently. Empty does not necessarily mean deny-all.

CORS controls browser access to responses. It is not proof of user identity, authorization or network isolation.

## 6. Authorized service connection

These fields belong to the provider adapter. The public example intentionally leaves them blank.

| Variable | Source property | Purpose |
| --- | --- | --- |
| MOVIEBOX_BASE_URL | moviebox.baseUrl | Authorized service base address |
| MOVIEBOX_HOST | moviebox.host | Provider host configuration |
| MOVIEBOX_REFERER | moviebox.referer | Referer configuration for a supported contract |
| MOVIEBOX_REGION | moviebox.region | Provider-specific region setting |

Obtain service locations and required configuration from the provider's supported integration documentation. Do not copy another application's identity or use region configuration to circumvent service restrictions.

A production adapter should verify that its configured service origins are approved, use TLS, and prevent clients from supplying arbitrary remote URLs.

The variable names are confirmed in source. Their current upstream values and acceptance conditions are not established by this review.

## 7. Version compatibility

| Variable | Source property | Value kind |
| --- | --- | --- |
| MOVIEBOX_VERSION | moviebox.version | Version string |
| MOVIEBOX_OFFICIAL_VERSION | moviebox.officialVersion | Version string |
| MOVIEBOX_OFFICIAL_VERSION_CODE | moviebox.officialVersionCode | Parsed integer |
| MOVIEBOX_OS_VERSION | moviebox.osVersion | OS version string |
| MOVIEBOX_SIGNATURE_VERSION | signing.version | Authentication protocol revision |

The public template leaves these five provider-dependent settings empty. The consuming application's release version is independent of upstream compatibility.

A reported failure mode is an Update App notice or placeholder video being returned instead of the requested content. Both inspected Android and TV source contain dummy-media handling, but the reported version-update Boolean has not been independently established.

Do not create a new environment setting named MOVIEBOX_VERSION_UPDATE and assume the reference reads it. No such variable was observed in the reviewed configuration module.

For an authorized integration, use the provider's supported version configuration, validate update responses and refresh affected state after a supported update.

See [VERSION-COMPATIBILITY.md](VERSION-COMPATIBILITY.md) for the detailed evidence and proposed compatibility error contract.

## 8. Authentication configuration

These names are included to document the configuration surface. They are not an authentication recipe or a credential bundle.

| Variable | Purpose | Handling |
| --- | --- | --- |
| MOVIEBOX_APP_KEY | Provider-issued application credential | Secret |
| MOVIEBOX_APP_KEY_ENCODING | Credential encoding setting | Provider-defined |
| MOVIEBOX_SIGNING_SCHEME | Authentication scheme | Provider-defined |
| MOVIEBOX_SIGNING_ENABLED | Authentication configuration switch | Provider-defined |
| MOVIEBOX_APP_ID | Application registration identifier | Authorized registration only |
| MOVIEBOX_API_SP_CODE | Provider-specific service configuration | Provider-defined |
| MOVIEBOX_SP_CODE | Provider-specific service configuration | Provider-defined |

The configuration module treats MOVIEBOX_SIGNING_ENABLED as a Boolean-like setting. A blank value must not be interpreted as a reliable instruction to disable authentication; actual behavior depends on the reference defaults.

A supported adapter should validate required credentials at startup, fail clearly when unconfigured, and keep authentication implementation and private values on the server.

Never distribute a real application credential in a GitHub example, frontend JavaScript bundle, Android resource or publicly downloadable configuration file.

## 9. Session and device configuration

### Session settings

| Variable | Source property | Purpose |
| --- | --- | --- |
| MOVIEBOX_GUEST_LOGIN | moviebox.guestLogin | Guest-mode configuration, if supported |
| MOVIEBOX_AUTH_BASE_URL | moviebox.authBaseUrl | Authorized authentication-service address |
| MOVIEBOX_AUTH_HOST | moviebox.authHost | Authentication-service host configuration |
| MOVIEBOX_USER_TOKEN | moviebox.userToken | Private user access token |
| MOVIEBOX_SESSION | moviebox.session | Private session credential |

Guest mode does not establish entitlement to restricted content. The existence of a configuration option does not imply that the service currently supports it or that it can be used without permission.

Session credentials should remain in protected runtime configuration and must never be returned by health, metadata or client-facing API routes.

### Device-related settings

| Variable | Source property | Purpose |
| --- | --- | --- |
| MOVIEBOX_DEVICE_ID | moviebox.deviceId | Device-associated identifier |
| MOVIEBOX_GAID | moviebox.gaid | Device or advertising-associated identifier |

These can be privacy-sensitive. Keep both empty in public examples. Use only identifiers legitimately assigned to the authorized integration; do not obtain or fabricate another user's device identity.

## 10. Catalog and optional metadata

### Movie and series categories

| Variable | Source property | Type |
| --- | --- | --- |
| MOVIEBOX_CAT_MOVIES | moviebox.categoryMovies | Parsed integer |
| MOVIEBOX_CAT_SERIES | moviebox.categorySeries | Parsed integer |

These configure provider-defined category identifiers. They are not universal movie and series codes. Use identifiers from the supported catalog contract rather than guessing values from another service.

### TMDB_API_KEY

- Type: string.
- Public template: blank.
- Source property: tmdb.apiKey.
- Purpose: optional metadata service credential.

Use your own authorized credential and follow the metadata provider's terms. Keep it private. The reference's catalog normalization and OTT classification are distinct from playback authorization.

### TMDB_REGION

- Type: string.
- Public and reference default: IN.
- Source property: tmdb.region.
- Purpose: region for optional metadata classification.

The reference normalizes the region to uppercase. Changing this setting does not establish access to media in another country or override provider availability.

## 11. Complete variable inventory

All 33 assignments in the public template are listed below. The blank column means the template does not provide a concrete value; it does not guarantee that the reference backend has no internal fallback.

| # | Variable | Public value | Classification |
| ---: | --- | --- | --- |
| 1 | CVTV_PROVIDER | fixture | Local setting |
| 2 | PORT | 8787 | Local setting |
| 3 | HOST | 127.0.0.1 | Local setting |
| 4 | CVTV_ENV_FILE | Blank | Local path override |
| 5 | CVTV_PUBLIC_ORIGIN | Blank | Deployment |
| 6 | CVTV_ALLOWED_ORIGINS | Blank | Deployment |
| 7 | MOVIEBOX_BASE_URL | Blank | Provider-dependent |
| 8 | MOVIEBOX_HOST | Blank | Provider-dependent |
| 9 | MOVIEBOX_REFERER | Blank | Provider-dependent |
| 10 | MOVIEBOX_REGION | Blank | Provider-dependent |
| 11 | MOVIEBOX_VERSION | Blank | Compatibility |
| 12 | MOVIEBOX_OFFICIAL_VERSION | Blank | Compatibility |
| 13 | MOVIEBOX_OFFICIAL_VERSION_CODE | Blank | Compatibility |
| 14 | MOVIEBOX_OS_VERSION | Blank | Compatibility |
| 15 | MOVIEBOX_SIGNATURE_VERSION | Blank | Authentication revision |
| 16 | MOVIEBOX_APP_KEY | Blank | Secret |
| 17 | MOVIEBOX_APP_KEY_ENCODING | Blank | Provider-dependent |
| 18 | MOVIEBOX_SIGNING_SCHEME | Blank | Provider-dependent |
| 19 | MOVIEBOX_SIGNING_ENABLED | Blank | Provider-dependent |
| 20 | MOVIEBOX_APP_ID | Blank | Authorized registration |
| 21 | MOVIEBOX_API_SP_CODE | Blank | Provider-dependent |
| 22 | MOVIEBOX_SP_CODE | Blank | Provider-dependent |
| 23 | MOVIEBOX_GUEST_LOGIN | Blank | Provider-dependent |
| 24 | MOVIEBOX_AUTH_BASE_URL | Blank | Provider-dependent |
| 25 | MOVIEBOX_AUTH_HOST | Blank | Provider-dependent |
| 26 | MOVIEBOX_USER_TOKEN | Blank | Secret |
| 27 | MOVIEBOX_SESSION | Blank | Secret |
| 28 | MOVIEBOX_DEVICE_ID | Blank | Privacy-sensitive |
| 29 | MOVIEBOX_GAID | Blank | Privacy-sensitive |
| 30 | MOVIEBOX_CAT_MOVIES | Blank | Provider-dependent |
| 31 | MOVIEBOX_CAT_SERIES | Blank | Provider-dependent |
| 32 | TMDB_API_KEY | Blank | Secret |
| 33 | TMDB_REGION | IN | Metadata setting |

The four populated values are local fixture settings and the optional metadata-region default. No live provider credentials are included.

## 12. Values that are not environment variables

The inspected TV configuration module hard-codes these values:

| Internal setting | Source value |
| --- | --- |
| cacheTtlMs | 120000 ms (2 minutes) |
| maxCacheEntries | 160 |
| pageSize | 20 |
| maxPageSize | 40 |
| TMDB cacheTtlMs | 24 hours |

The local search route also defines its own page-number and query-length limits. The playback cache key uses a 15-second time bucket, which is not a separate 15-second cache expiration.

Setting CACHE_TTL_MS, PAGE_SIZE or similarly named variables will not change these constants unless the backend is explicitly modified to read them. They are not included as assignments in example.env.

The Android embedded server has its own configuration and defaults to port 3000; do not assume it consumes the TV environment file.

## 13. Configuration validation

### Safe local validator

The following original example validates only the fixture settings. It does not reproduce the entire reference configuration parser or authorize external access.

```js
function readFixtureConfig(env = process.env) {
  const provider = env.CVTV_PROVIDER || 'fixture';

  if (provider !== 'fixture') {
    throw new Error('Only fixture mode is supported in this example');
  }

  const rawPort = env.PORT || '8787';
  if (!/^\d+$/.test(rawPort)) {
    throw new Error('PORT must contain decimal digits');
  }

  const port = Number(rawPort);
  if (!Number.isInteger(port) || port < 1 || port > 65535) {
    throw new Error('PORT must be between 1 and 65535');
  }

  const host = env.HOST || '127.0.0.1';
  if (!['127.0.0.1', 'localhost', '::1'].includes(host)) {
    throw new Error('Fixture example requires a loopback host');
  }

  return { provider, port, host };
}
```

A new deployment validator should separately check allowed provider modes, required settings, supported versions and credential presence for any authorized external adapter. Do not log actual secret values when validation fails.

### Health verification

Once a compatible local fixture backend is running:

```bash
curl "http://127.0.0.1:8787/api/health"
curl "http://127.0.0.1:8787/api/meta"
```

Check that provider is fixture and demo is true. The TV fixture reports configured=true. The health endpoint's local version value is not the upstream provider version.

A healthy local HTTP process does not prove live upstream access or playback compatibility.

### Test without revealing credentials

A safe diagnostic can report whether a private setting is present without printing it:

```js
function hasValue(name) {
  return typeof process.env[name] === 'string' &&
    process.env[name].trim().length > 0;
}

console.log({
  provider: process.env.CVTV_PROVIDER || '(unset)',
  hasMetadataCredential: hasValue('TMDB_API_KEY')
});
```

Avoid printing the entire process.env object. It can include unrelated secrets inherited from a shell, CI runner or hosting service.

## 14. Deployment and secret management

### Local development

Use loopback, fixture mode and synthetic data. Keep the environment file outside tracked source files.

### Hosted deployment

Set authorized runtime secrets in the hosting platform's protected environment or secret manager. Configure the correct listener and public origin according to deployment documentation, use TLS and require application authorization. Restart or redeploy when the runtime's environment changes.

A process manager can override the private file; changing the file alone may have no effect if the same variable already exists in the process environment.

### Git protection

The documentation repository includes a gitignore intended to exclude private environment files while retaining example.env.

```gitignore
.env
.env.*
!example.env
node_modules/
*.log
coverage/
```

Confirm that a private file is actually ignored before committing. Gitignore does not untrack files already committed.

If a real secret has been committed, rotate or revoke it promptly, remove it from tracked files and address any exposed history using the appropriate repository procedure. Deleting only the latest file does not remove earlier copies.

For logs, issue reports and CI output, redact tokens, credentials, device identifiers and sensitive media references. See [SECURITY.md](../SECURITY.md).

## 15. Troubleshooting and acceptance tests

### Troubleshooting matrix

| Symptom | Check |
| --- | --- |
| Changes to .env have no effect | Existing process variable overrides the file; restart after updating runtime configuration |
| Wrong environment file is read | CVTV_ENV_FILE must be set before loading |
| Fixture unexpectedly not selected | Explicit provider mode and actual health response |
| Port already in use | Choose an available port and adjust client base URL |
| Local API works but TV cannot reach it | Loopback binding prevents remote access; configure protected deployment |
| Browser reports cross-origin error | Exact allowed origins and server enforcement |
| Provider reports missing configuration | Obtain required authorized settings; do not guess credentials |
| Search works but update notice appears during playback | Supported upstream revision and compatibility handling |
| Optional platform metadata is missing | TMDB credential availability and region configuration |
| Changing cache or page-size variable has no effect | The reference uses internal constants, not those environment names |
| Subtitle remains incorrect after changing config | Episode identity and player lifecycle, not environment configuration alone |

### Recommended configuration tests

| Test | Expected outcome |
| --- | --- |
| Explicit fixture mode | Fixture provider selected |
| Local port 8787 | Compatible server listens on selected port |
| Existing runtime value and conflicting file value | Runtime value wins in reference loader |
| Duplicate assignment in file | First assignment normally wins |
| Blank value in file | Loader preserves empty value; config may apply fallback |
| Missing file | Loader reports not loaded |
| Quoted value | Matching surrounding quotes removed |
| Unknown provider mode | Recommended validator rejects it; source selector behavior differs |
| Invalid port | Recommended validator rejects it |
| Public template inspection | 33 unique assignments; no private credentials |
| Live compatibility | Requires separate authorized testing |

These outcomes derive from the source or proposed validation behavior as labeled. They are not newly executed integration tests.

### Release checklist

- [ ] Private environment file is excluded from Git.
- [ ] All required runtime values are present and valid.
- [ ] Actual adapter mode is confirmed through health.
- [ ] Provider settings are obtained through authorized documentation.
- [ ] Supported version requirements have been checked.
- [ ] Public origins and network access are tested.
- [ ] Logs and health responses do not expose secrets.
- [ ] Cache and pagination behavior are verified against the actual backend.
- [ ] Fixture and authorized integration regression tests pass before deployment.

## 16. Source references

| Reviewed file | Git blob SHA |
| --- | --- |
| [TV config/config.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js) | 232fdbd8cf377b179dc14416feb20382fbdde7c7 |
| [TV config/loadEnv.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/loadEnv.js) | 9312bf1b84f89c61ac23f2c67d75a27fcbef1de3 |
| [TV providers/index.js](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/index.js) | 6418864e343388dae636e4bdec2e01ada548a264 |
| [TV environment template](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/.env.example) | 4d3a36843babfc47dc77840f5de5615eefc616b9 |
| [Public example.env](../example.env) | 1d253333c18798fc06983d4d4b47b9dcac34c6eb |

The main-branch links can change. Blob identifiers identify reviewed file contents, not a complete tested release.

This guide documents variable names, safe defaults and source-observed loading behavior. It does not verify the current external service contract, provide private credentials, or establish a working live MovieBox setup.

---

[Main README](../README.md) · [example.env](../example.env) · [Backend guide](BACKEND.md) · [Version compatibility](VERSION-COMPATIBILITY.md) · [Testing checklist](TESTING.md)
