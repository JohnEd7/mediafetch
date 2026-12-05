# Plan: finish the MediaFetch 2.1 regression matrix

Status: **R1–R1f complete; NC 36 skipped and 27/27 playlist not proven**
Approved: 2026-12-03 (Pacific)
Repo: `/home/john/Documents/GitHub/mediafetch`
Branch: `feature/v2-profiles`
Baseline commit: `ebd269e`
Current working version: `2.1.1`

## Execution status (2026-12-03)

Phase 1 baseline and Phase 2 completed and R1 executed:

- `WorkspaceLayout` extracted from the controller; deterministic tests added for both-mode layout,
  cleanup and no-chapter behavior.
- Existing Nextcloud media now supports Video + audio, including separate Audio/Video layout.
- New tests wired into CI and the release workflow; CI gained `workflow_dispatch`.
- Version bumped to 2.1.1 with `docs/releases/2.1.1.md` and a CHANGELOG entry.
- PHP 8.2–8.5 matrix passed locally and in CI; frontend build, l10n and torrent tests passed.
- Clean-install smoke passed on Nextcloud 32.0.15, 33.0.11 and 34.0.6; NC 35 full R1 passed.
- Chromium 159 (desktop/mobile) and Firefox 159 passed with no console errors; profile editor
  add/save/reload/restore and both-layout controls verified.
- 2.0.5 -> 2.1.1 upgrade preserved settings and history; signed release archive verified
  (SHA-512 + detached signature).
- Both-mode matrix covered chaptered/no-chapter, separate/together, MP3/M4A + MP4/MKV,
  keep-original; 12-chapter, 2-hour and concurrent runs passed.

R1b completed the remaining reachable items:

- Recent-download actions (open/redownload/use profile/delete), redownload, non-ASCII long names,
  running-download cancel, unauth/CSRF, import/workspace failure handling, stale-row hiding and
  keyboard focus passed.
- ZFS snapshot rollback restored the 2.0.5 instance, markers and history.
- Uninstall/reinstall with the app copied inside the container preserved user and app settings.
- A real Recent-action defect was found and fixed: rows with both `data-link` and `data-gid` sent
  the link instead of the gid to Redownload/Delete. The selector now excludes gid rows and
  `tests/torrent-search-actions.cjs` covers it.

R1c closed the remaining reachable items:

- Startup-window cancel now works: the yt-dlp PID is written immediately after start, and signal/
  timeout exceptions return clean errors instead of 500s.
- Mid-download PHP-FPM restart recovered cleanly (502, process stopped, rows Error, no stuck
  active row).
- Cookies path isolation passed: a valid path is passed as `--cookies`, `/../etc/passwd` is not.
- Deleted source handled; built-in profile hide/restore/move passed; the 10-hour timeout path was
  made explicit and clean.

Remaining, explicitly not claimed as passing:

- Nextcloud 36 is skipped as instructed (no release/image).
- 27/27 playlist completion: with cookies the best run reached 26/27 (one search result
  unavailable); a second query ended with one chaptered item.
- Exhaustive profile fuzzing is covered by `tests/fuzz-profiles.php` (4,384 deterministic +
  2,500 random cases).
- The fixed 10-hour timeout limit was documented but not reached in a live run.

R1d additionally verified playlist + both mode, subtitle sidecar output, real bot-check guidance,
partial salvage and shell-metacharacter injection handling. R1e verified cookies as `--cookies`,
a real 2-hour download, 26/27 with cookies, live start/cancel, MKV embedded subtitles, the merged
Language profile and the download-page deduplication; it also fixed salvage rows being marked
Error. R1f added exhaustive profile/template/metadata fuzzing (4,384 deterministic + 2,500
random cases) to CI and release builds.

Evidence: [`evidence/R1/`](evidence/R1/).

## Approvals recorded

The user approved the following on 2026-12-03:

1. **Coverage approved as proposed** — full matrix, including Nextcloud 32–36 and PHP 8.2–8.5.
2. **Chromium + Firefox are sufficient** — Chromium and Firefox desktop plus a Chromium mobile
   viewport. Safari is explicitly not required.
3. **Deterministic tests and CI compatibility changes approved before execution** — these are added
   in Phase 2, before the functional matrix is run.

No coding or feature work is authorized yet. This document and
`REGRESSION-MATRIX.md` are the execution artifacts. Work proceeds only after a
separate go-ahead to start Phase 1.

## Goal

Validate the current `feature/v2-profiles` branch (2.1.0) end-to-end across the
approved environments, close the remaining verification gaps, and produce
evidence sufficient for the PR gate. No PR, production deployment, or feature
work until the matrix passes.

## Guardrails

- Test only on the isolated CT200 test instance; production stays on 2.0.5.
- Use snapshots and clean test data after each destructive/recovery case.
- Keep HP online until the matrix and evidence are complete.
- Any defect gets a regression test and a rerun of the affected area plus smoke tests.
- Do not treat YouTube outages, bot checks, or removed videos as app failures; record them as
  external limitations.
- Deterministic tests and CI changes are limited to test/CI scope; no product behavior changes
  except fixes for defects found by the matrix.

## Current coverage vs remaining gaps

Already covered: core PHP/build/l10n tests, five built-in profiles, chapter splitting,
no-chapter fallback, radio URLs, cookies, existing-file input, recent downloads,
partial-download salvage, and basic Video + audio storage.

Remaining:
- Full Video + audio combinations, especially together + chapters, redownload, playlists,
  existing files and alternate formats.
- PHP 8.2–8.5 CI on this exact branch.
- Nextcloud 32–36 compatibility; current instance is NC 35.0.3.
- Browser/mobile UI and accessibility checks (Chromium + Firefox only).
- Negative, security, cancellation, failure and recovery cases.
- Upgrade from 2.0.5, disable/enable, artifact signing and rollback.
- One controlled long-download and concurrency test.

## Regression matrix

The executable checklist with IDs and result fields is in
[`REGRESSION-MATRIX.md`](REGRESSION-MATRIX.md).

| Area | Checks | Priority |
|---|---|---|
| Automated/CI | PHP lint 8.2–8.5; all `tests/*.php`; composer/appinfo; frontend lint/build; l10n; torrent/URL tests; new deterministic tests for both-mode layout, cleanup and no-chapter behavior | P0 |
| Core profiles | Music, Movie, Education, Language video/audio, Entertainment, custom profile; target fallback and per-download override | P0 |
| Video + audio | Together/separate × chapters/no chapters; MP3/M4A audio; MP4/MKV video; keep-original behavior; full-audio removal | P0 |
| Both-mode follow-ups | Both + existing file; both + redownload; both + playlist; both + subtitles; both + non-ASCII/long names | P1 |
| Source matrix | Chaptered VOD, no chapters, playlist, Shorts, live/bot/age-restricted failure, mixed playlist, deleted/private source | P0/P1 |
| Negative/recovery | Bad profile/target/template; unknown profile; unauth/CSRF; cookie-path traversal; cancel; PHP/nginx restart; partial yt-dlp; import failure; workspace cleanup; stale rows | P0 |
| UI | Profile add/rename/duplicate/reorder/hide/delete/restore; both controls; save/reload/reset; recent-download actions; 360/768/1280 layouts; keyboard use | P1 |
| Browsers | Chromium and Firefox desktop; Chromium mobile viewport; hard-refresh/cache behavior | P1 |
| Compatibility | Clean install on NC 32–36; full E2E on NC 35/36; install smoke on 32–34; NC 35 instance with PHP 8.4 | P0 |
| Upgrade | 2.0.5 → 2.1.0 with existing settings/history; disable/enable; uninstall/reinstall; signed artifact | P0 |
| Security | User isolation; path traversal/null bytes; command argument injection via templates/metadata; cookies outside home; XSS in labels/URLs | P0 |
| Performance | One long 2-hour audio conversion; 12-chapter run; 27-item playlist; two concurrent downloads; timeout behavior | P1 |
| Release/rollback | Build archive and checksum; signature verification; snapshot restore; test-instance cleanup | P0 |

## Execution phases

1. **Baseline — 0.5 day**
   Record commit, branch, environment versions and snapshot; clean the test instance; rerun the
   complete automated suite. Confirm the latest both-mode UI is deployed.

2. **Automated gaps and CI compatibility — 1 day** *(approved before execution)*
   Add deterministic tests for both-mode same/separate layout, chapter audio cleanup, no-chapter
   behavior, existing-file both mode and invalid profile fields. Add PHP 8.2–8.5 CI compatibility
   changes. Run PHP tests in 8.2–8.5 containers and fix only regressions.

3. **Functional matrix — 1.5 days**
   Run core profiles, both-mode combinations, source matrix and profile CRUD on NC 35/PHP 8.4.
   Capture file trees, row statuses, notifications and workspace cleanup.

4. **Failure, security and UI — 1.5 days**
   Exercise cancellation, restart, partial failure, import failure, CSRF/unauth, traversal,
   disk/workspace conditions, browser/mobile UI (Chromium + Firefox) and recent-download actions.

5. **Compatibility and upgrade — 1 day**
   Clean-install smoke on NC 32–36, full runs on 35/36, upgrade 2.0.5→2.1.0, disable/enable,
   signed artifact install, snapshot rollback. PHP matrix 8.2–8.5.

6. **Evidence and PR gate — 0.5 day**
   Consolidate results, list known limitations, clean the instance, and request approval.

Estimated total: **5–6 focused days**, excluding external YouTube/version availability delays.

## Evidence and exit criteria

Update [`REGRESSION-MATRIX.md`](REGRESSION-MATRIX.md) in place with test ID, environment, source,
expected/actual result, artifacts and status. Store run artifacts under
`docs/qa/evidence/<run-id>/` (logs, screenshots, file trees, checksums; exclude secrets) and add the
final summary to the KB session record.

The matrix is complete only when:
- All P0 checks pass; no open P0/P1 defects.
- PHP 8.2–8.5 and the approved Nextcloud 32–36 checks pass, or missing versions are explicitly
  accepted by the user.
- Upgrade and rollback both pass.
- Test data and workspaces are clean.
- Evidence is visible and the user explicitly approves opening the PR.

## Open questions / decisions

None outstanding. The three prior decisions are resolved above. Any later scope change (for
example adding Safari, changing the NC range, or changing the evidence location) requires a new
user decision and an update to this plan.
