# Search V2

## Source-reviewed behavior

The TV client-facing interface remains GET /api/search?q=...&page=1&pageSize=20. The newer provider adapter uses POST upstream with a JSON search body containing keyword, page and pageSize, instead of the older GET query approach. Authorized authentication is required upstream. See [provider implementation](https://github.com/itzSNSR/Cine_Vault_WebforTV/blob/main/backend/providers/moviebox.js) for the source location; the current upstream contract has not been independently tested.

Normalize upstream results into items, page, hasMore, total and provider. In the inspected adapter, total is the number of cards on the current page (not a verified global count), and hasMore is inferred from the page being full.

## Suggested client handling

Debounce typing, cancel stale requests, use encoded query parameters, keep page state per query, and deduplicate by stable content ID. Distinguish empty results from an authentication or connectivity error. Do not silently switch to unrelated content.

## Episode search (separate feature)

The Android [EpisodeSearch.kt](https://github.com/itzSNSR/CineVault/blob/main/app/src/main/java/com/example/util/EpisodeSearch.kt) filters loaded metadata locally. Numeric queries match exact episode numbers; S02E05 and 2x05 match season and episode; text matches the normalized episode title. Episode 10 does not match 100 or 1000. No network request is needed for local filtering.

Test empty input, Unicode, pagination, stale responses, exact episode number and title searches.
