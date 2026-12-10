# Strata performance hardening · 2026-12-09

`robertdevore/strata` on `main`, started at `957fef2650394fc4f0df4c12e0dbce2b07a2b545`. The implementation was performed in a clean checkout. Strata uses Electron, a local SQLite library and an authenticated loopback CLI/API.

| Priority | Finding | Change |
| --- | --- | --- |
| P1 | Every keyed operation scanned the entire receipt table to find expired rows. | Migration 14 indexes the existing expiration predicate. Transactional expiry, replay and conflict behavior are preserved. A v13 fixture tests migration and key reuse after expiry. |
| P1 | Chat search scanned full history and sorted candidates even when recent matches filled the page. | A date index selects the latest 512 message IDs. A complete page returns immediately. For sparse hits, the same read transaction scans full history sequentially. The tests cover fallback to older messages, timestamp ties, literal punctuation and preview limits. |

A synthetic 50,000-message and 50,000-receipt library compared production calls with eleven measured repetitions per workload. A live (unexpired) receipt replay went from 14.41 ms median (8.64–274.46 ms) to 0.73 ms (0.32–3.06 ms). SQLite's receipt plan changed from `SCAN operation_receipts` to a range lookup. A chat query with one frequent hit every ten rows returned the same 20 messages and went from 965 ms (325–1,309 ms) to 2.06 ms (1.66–265 ms). A no-match query returned zero on both versions. Its noisy medians of 760 and 810 ms were within overlapping ranges on the loaded host. The dated index adds storage and write maintenance. RSS and index disk footprint were unmeasured. No search or token saving is attributed to model calls.

Phases 0–4 reviewed note indexes and revisions, operation receipts, AI message reads, CLI/API entry points and migration boundaries. Phases 5–6 verified bounded search previews and recent provider context, explicit full reads, and compact CLI output. Phases 7–10 verified old-database support, read consistency, receipt conflicts, query parameter binding and existing API boundaries. Backup manifests now report schema 14. Older releases that refuse future schemas will require the same backup procedure as other migrations. No CLI flags, API response shape, config, or environment change is required. Phases 11–16 checked SQLite, Electron and CLI dependency boundaries, versioned migrations, offline tests, CI, docs and retained exports. Phases 17–18 changed only the two measured paths and their coverage. No cross-repository change is needed.

## Verification

Verified implementation `b930befc00508c72149d08faf0abb8e7a7d4ff32`.

- `npm run verify` passed format and lint. The full test run passed 354 of 357 tests. Three existing tests timed out on the loaded host, and all three passed in focused reruns. An earlier baseline run also hit disk exhaustion and timeouts.
- `npm test -- app/renderer/src/tests/recentAiMessages.test.ts app/renderer/src/tests/revisionsSearch.test.ts app/renderer/src/tests/backupManager.test.ts --testTimeout=30000` passed all 26 tests.
- `npm test -- app/renderer/src/tests/apiMutationResponse.test.ts app/renderer/src/tests/cli/protocolIntegration.test.ts --maxWorkers=1 --testTimeout=30000` and `npm test -- app/renderer/src/tests/sidebarProjects.test.tsx --testTimeout=30000` both passed.
- `npm run build`, `npm run package:verify`, and `git diff --check` passed. Electron installer and desktop package checks were outside the completed checks. The general library benchmark was interrupted due to disk space. The paired receipt and chat benchmarks above completed independently.
