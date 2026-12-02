# Security policy

**Policy revision:** December 2, 2026  
**Project:** MovieBox API 2026  
**Scope:** Independent technical documentation, local API examples, synthetic fixtures and future authorized interoperability work.

This repository is a documentation project, not an official MovieBox service or a production-ready backend. Its security guidance is intended to prevent accidental credential disclosure, unauthorized access, unsafe network requests and misleading compatibility claims.

## 1. Supported versions

| Component | Support status |
| --- | --- |
| Documentation on main | Current documentation baseline |
| Illustrative local fixture examples | Educational examples; no production security certification |
| Standalone backend in this repository | Not currently shipped |
| CineVault Android, desktop and TV applications | Separate projects with their own release and security responsibilities |
| External provider infrastructure | Outside this repository's control |

The project does not currently publish a supported executable release. No guarantee of upstream availability or compatibility is made.

## 2. Reporting a vulnerability

Please report potentially sensitive findings privately rather than opening a public issue containing an exploit, credential or private user information.

- Use GitHub's [security reporting page](https://github.com/itzSNSR/MovieBox-API-2026/security) if private vulnerability reporting is enabled.
- Otherwise, contact the [repository maintainer](https://github.com/itzSNSR) through a mutually agreed private channel. Do not post sensitive evidence publicly while arranging contact.
- For security issues in an external provider, use that provider's official reporting channel. This repository cannot authorize testing of third-party infrastructure.

Private vulnerability reporting availability and a dedicated security contact address have not been verified. No response-time SLA is promised.

### Information to include

```text
Affected repository and file:
Affected commit or release:
Summary:
Security impact:
Prerequisites:
Minimal reproduction using local synthetic data:
Expected behavior:
Observed behavior:
Suggested mitigation:
Redacted evidence:
```

Do not include working credentials, account identifiers, private media URLs, real customer data or copyrighted subtitle files. If additional sensitive evidence is essential, arrange a suitable secure channel with the maintainer.

## 3. Responsible research and disclosure

Testing should be confined to systems you own or have explicit permission to test. Use local fixtures and original or appropriately licensed media.

Do not access other users' accounts or data, evade service authorization, disrupt infrastructure, exceed agreed testing limits or publish secrets. Stop testing if unexpected private information is encountered.

Allow maintainers a reasonable opportunity to investigate and remediate before publishing sensitive technical details. This policy does not grant authorization or legal safe harbor for testing external services.

Ordinary documentation errors and non-sensitive feature suggestions can be reported through the repository's public issues page.

## 4. Threat model

The proposed backend architecture contains several trust boundaries:

```mermaid
flowchart TD
    A[Untrusted client input] --> B[HTTP validation and authorization]
    B --> C[Local catalog and provider interface]
    D[Protected runtime configuration] --> C
    C --> E[Approved external service or local fixture]
    E --> F[Response validation and normalization]
    F --> G[Permission-aware cache]
    G --> H[Client rendering]
```

| Risk | Potential impact | Recommended control |
| --- | --- | --- |
| Exposed application credentials | Unauthorized service use | Secret manager, rotation, restricted access |
| Invalid or malicious request parameters | Errors, injection or resource abuse | Schema validation and length limits |
| Arbitrary outbound URLs | Access to unintended network resources | Fixed allowlists and outbound restrictions |
| Cross-account cache reuse | Disclosure of private metadata | Permission-scoped cache identity |
| Stale playback or caption response | Incorrect title or episode state | Identity verification and generation checks |
| Untrusted subtitle markup | Unsafe rendering | Validated parser and safe text rendering |
| Unbounded requests | Resource exhaustion | Timeouts, rate limits and response limits |
| Provider update notice treated as media | Incorrect playback and watch history | Compatibility classification and fail-closed behavior |
| Sensitive diagnostic logs | Credential or personal-data disclosure | Redaction and minimal retention |

These are design recommendations, not findings of a completed penetration test or certification.

## 5. Credentials and sensitive configuration

The public [example.env](example.env) documents configuration names without distributing private provider credentials.

Treat the following as sensitive:

| Variable or data | Handling |
| --- | --- |
| MOVIEBOX_APP_KEY | Private credential |
| MOVIEBOX_USER_TOKEN | Private access token |
| MOVIEBOX_SESSION | Private session data |
| TMDB_API_KEY | Private metadata-service credential |
| MOVIEBOX_DEVICE_ID and MOVIEBOX_GAID | Privacy-sensitive identifiers |
| Authorization and cookie headers | Never publish or log raw values |
| Temporary media and caption URLs | Treat as sensitive access-bearing references |
| Real private .env files | Never commit or attach publicly |

Provider-dependent version, authentication and registration settings should be supplied through an authorized integration contract, not copied from another client or guessed.

Store real credentials in a protected runtime environment or suitable secret manager. Limit access to the service account that needs them. Do not embed them in frontend JavaScript, distributed application resources, public build artifacts or example files.

Environment variables are not encrypted simply because they are environment variables. Protect the host, process, CI runner and secret-management configuration.

## 6. Git and repository hygiene

The current repository includes these ignore rules:

```gitignore
.env
.env.*
!example.env
node_modules/
*.log
coverage/
```

A custom private configuration filename, such as private.env, may not match these rules. Check any additional private paths before committing.

Useful local checks:

```bash
git status --short
git check-ignore -v backend/.env
git ls-files -- .env backend/.env
git diff --cached --stat
```

Review staged changes in a private environment. Do not paste a diff containing credentials into a public issue, terminal recording or chat transcript.

Ignore rules do not remove already tracked files, and deleting a file in a new commit does not remove earlier copies from Git history.

Enable suitable secret scanning and push protection where available. Their availability and current enablement are not established by this policy. Automated scanning supplements, rather than replaces, manual review.

## 7. Responding to credential exposure

If a real secret has been exposed:

1. Revoke or rotate it using the issuing service's supported procedure.
2. Invalidate affected sessions or access tokens where appropriate.
3. Review access logs for unexpected use.
4. Remove the secret from tracked configuration and update the protected runtime environment.
5. Assess historical commits, pull requests, logs, build artifacts, caches and forks for further exposure.
6. Coordinate any necessary history remediation with repository maintainers.
7. Re-test the authorized integration and record the incident privately.

Assume a publicly exposed credential may already have been copied. History cleanup alone is not sufficient.

Do not include the original secret in an incident report, even if it has been revoked.

## 8. Local API security

The local routes documented in [API-REFERENCE.md](docs/API-REFERENCE.md) are not a complete authentication or authorization system.

For a production implementation:

- Validate identifiers, numeric parameters, enum values and query lengths.
- Verify permissions for each requested resource, not just the syntax of its ID.
- Apply reasonable request limits, timeouts and concurrency limits.
- Restrict methods to the supported API contract.
- Return consistent sanitized errors rather than raw upstream responses or stack traces.
- Keep sensitive configuration on the server.
- Separate public catalog metadata from permission-sensitive playback data.

The reference validates content IDs and clamps several numeric inputs. Those controls do not establish that the caller is entitled to access a title, episode or media resource.

### Illustrative local input validation

```js
function validateContentId(value) {
  return typeof value === 'string' &&
    /^[A-Za-z0-9_.:-]{1,64}$/.test(value);
}
```

This example verifies syntax only. It must not be used as an authorization decision.

## 9. Outbound network and media safety

A backend should communicate only with approved services through supported access.

Recommended controls include administrator-configured origin allowlists, TLS certificate validation, safe redirect handling, response-size limits, connection and overall request timeouts, and restrictions on access to internal network services.

Do not expose a generic unrestricted remote URL proxy or permit clients to retrieve arbitrary local files. Media and subtitle retrieval must be associated with an authorized selection.

Treat provider data as untrusted input. Validate the actual response format before parsing or rendering it. Do not execute code, commands or markup received from remote metadata or caption files.

## 10. Version compatibility and authorization

The consuming application's release version is separate from the external provider's supported integration version.

The reference code contains update-placeholder handling, but the current upstream version requirements and the reported Boolean version-update setting remain unverified.

If an authorized provider reports that an update is required:

- Do not present the notice as the requested movie or episode.
- Clear invalid playback and caption state.
- Return a clear compatibility error.
- Use the supported provider update process.
- Revalidate the authorized contract before claiming playback works.

Do not weaken authentication, evade mandatory updates or bypass regional or content restrictions as a compatibility fix.

See [VERSION-COMPATIBILITY.md](docs/VERSION-COMPATIBILITY.md).

## 11. Subtitle and playback integrity

Subtitle identity and playback state are important for correctness and privacy.

Validate title, season, episode and release identity before attaching a caption. Clear previous tracks on episode changes and reject stale asynchronous results. Persist language preferences rather than old media URLs.

Parse SRT and WebVTT as caption data rather than executable HTML. Bound file sizes and processing time. Restrict file access to application-owned or explicitly selected resources.

Keep sensitive media metadata out of shared caches and logs. If a subtitle cannot be retrieved or parsed safely, report the issue without unnecessarily interrupting valid video playback.

See [SUBTITLE-MATCHING.md](docs/SUBTITLE-MATCHING.md).

## 12. Logging and error handling

Safe diagnostics may include:

- Local route name, sanitized status code and elapsed time.
- Non-secret deployment revision and provider mode.
- Generic error category and retry eligibility.
- Aggregate counts needed for debugging.

Avoid collecting raw query strings, account identifiers, signed URLs, private headers, credentials, subtitle text or entire upstream response bodies unless strictly necessary and safely handled.

Example of a proposed sanitized error:

```json
{
  "error": {
    "code": "provider_unavailable",
    "message": "The configured service is unavailable."
  }
}
```

The example code is a proposed convention; it is not a verified upstream error.

Do not assume that logs are harmless because the API itself never returns credentials. Review logs, crash reports, traces and monitoring integrations separately.

## 13. Deployment and dependency security

Local fixture examples should bind to loopback by default. Before exposing a backend publicly:

- Require appropriate authentication and resource-level authorization.
- Configure TLS, network restrictions and exact allowed origins.
- Run the service with least privilege.
- Protect environment files and runtime secrets.
- Limit request size, request rate, concurrent operations and cache capacity.
- Keep the runtime and dependencies on supported versions.
- Review lockfile changes, dependency advisories and build artifacts.
- Isolate CI permissions and never expose production secrets to untrusted pull-request code.

CORS is not authentication. A public origin setting does not itself secure or publish a service.

These recommendations do not establish that the existing reference repositories implement every listed control.

## 14. Security testing and release checklist

| Test | Expected result |
| --- | --- |
| Missing authorized configuration | Explicit failure, no invented results |
| Invalid content identifier | Safe validation error |
| Unauthorized resource request | Denied |
| Unknown provider mode | Reject in a hardened implementation |
| Arbitrary remote URL | Denied |
| Oversized input or response | Bounded rejection |
| Private credential in diagnostic output | Must not occur |
| Cross-account cache request | No sensitive data leakage |
| Wrong-episode caption | Rejected or safely withheld |
| Update placeholder | Not accepted as playable content |
| Failed caption parse | Safe failure |
| Unexpected upstream error | Sanitized response |

Before releasing executable code in the future:

- [ ] Review staged files for credentials and private data.
- [ ] Confirm private configuration files are not tracked.
- [ ] Validate input and authorization boundaries.
- [ ] Confirm outbound network restrictions.
- [ ] Verify cache isolation and expiration.
- [ ] Review diagnostic redaction and retention.
- [ ] Execute local fixture and regression tests.
- [ ] Review dependencies and deployment permissions.
- [ ] Verify external compatibility only through authorized tests.
- [ ] Document unresolved risks and actual test results.

No penetration test, live provider authorization audit or independent security review has been completed as part of this documentation update.

## 15. Project boundaries

This policy applies to MovieBox-API-2026 documentation and any future code explicitly maintained in this repository. It does not establish a security policy for external content providers or the separate CineVault applications.

The repository does not host movies, episodes, provider credentials or copyrighted subtitle files. Contributors are responsible for obtaining the necessary authorization and content rights.

## Related documentation

- [README](README.md)
- [Environment template](example.env)
- [Environment guide](docs/ENVIRONMENT.md)
- [Backend guide](docs/BACKEND.md)
- [API reference](docs/API-REFERENCE.md)
- [Version compatibility](docs/VERSION-COMPATIBILITY.md)
- [Testing handbook](docs/TESTING.md)

Maintained by [itzSNSR](https://github.com/itzSNSR). This policy can be revised as the project develops executable releases and a confirmed private reporting process.
