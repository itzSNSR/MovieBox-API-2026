# Local API reference

Source-reviewed against [TV router](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js). These are CineVault TV's local routes, not an official MovieBox public API. All examples use local or synthetic identifiers.

| Route | Parameters |
| --- | --- |
| GET /api/health | none |
| GET /api/meta | none |
| GET /api/home | page, pageSize, type, ott, lang |
| GET /api/search | q (required), page, pageSize |
| GET /api/details | id (required) |
| GET /api/episodes | id (required), season (optional) |
| GET /api/playback | id (required), season, episode, quality, resourceId, audioSubjectId |

Pagination defaults to page 1 and 20 items; page size is clamped to 1–40. Search is limited to 80 characters and 200 pages. Home permits 500 pages. Content IDs are 1–64 characters from letters, digits, underscore, dot, colon and hyphen. Home type is all, movies or series. Playback defaults to season 1, episode 1; season is clamped to 1–200 and episode to 1–5000.

Example against a configured local fixture server:

    curl "http://127.0.0.1:8787/api/search?q=demo&page=1&pageSize=20"

Search response shape (synthetic example):

    {"items":[],"page":1,"hasMore":false,"total":0,"provider":"fixture","fixture":true}

Errors use an envelope such as:

    {"error":{"code":"bad_query","message":"Search text is required"}}

Use 400 for invalid inputs, 404 for missing resources, and suitable upstream failure statuses when an authorized provider fails. Never return a guessed media URL.

Source: [router](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/routes/api.js), [fixture adapter](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/fixture.js), [configuration](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/config/config.js).
