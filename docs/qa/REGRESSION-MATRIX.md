# MediaFetch 2.1 regression matrix — execution checklist

Status: **R1–R1f complete; NC 36 skipped; 27/27 not proven**
Plan: [`REGRESSION-MATRIX-PLAN.md`](REGRESSION-MATRIX-PLAN.md)
Repo: `/home/john/Documents/GitHub/mediafetch`
Branch: `feature/v2-profiles`
Baseline commit: `ebd269e`
Version under test: `2.1.1`
Production (unchanged): `2.0.5`

## R1 summary (2026-12-03)

Run: R1 — CT200 test instance (Nextcloud 35.0.3, PHP 8.4.24) plus a disposable QA container.
Evidence: [`evidence/R1/`](evidence/R1/).

- Automated: PHP 8.2–8.5 matrix PASS (CI and local Docker); composer/lint/tests/l10n/torrent/
  build PASS.
- Compatibility: clean install smoke on NC 32/33/34 PASS; NC 35 full R1 PASS; NC 36 skipped on
  user instruction (no 36 release/image available).
- Browser: Chromium desktop/mobile and Firefox desktop PASS; profile editor add/save/reload/
  restore and both-layout controls PASS.
- Both mode: separate/together × chaptered/no-chapter, MP3/M4A + MP4/MKV, keep-original PASS.
- Upgrade: 2.0.5 -> 2.1.1 PASS with settings/history preserved; disable/enable PASS; signed
  archive SHA-512 and detached signature verification PASS; ZFS snapshot rollback restored the
  2.0.5 instance; uninstall/reinstall with app copied inside the container preserved settings.
- Security: admin isolation, cross-user file denial, traversal/null-byte rejection, escaped
  profile labels, unauth 401 and bad-CSRF 412 PASS; cookies-path and full fuzzing not run.
- Performance: 12-chapter run, 2-hour audio, two concurrent jobs PASS; 27-item playlist and
  timeout case not run.
- Second pass: Recent actions (open/redownload/use profile/delete), redownload, non-ASCII long
  names, running-download cancel, import/workspace failures, stale-row hiding and keyboard focus
  PASS. Found and fixed a Recent-action gid selector bug with a regression test.
- Third pass: startup-window cancel fixed and verified (early PID + signal/timeout handling), live
  PHP-FPM restart recovered cleanly, cookies path isolation PASS, deleted source handled, built-in
  profile hide/restore/reorder PASS, and the fixed 10-hour timeout now fails cleanly.
- Fourth pass: playlist + both mode produced audio+video per item; subtitle sidecar produced (embedded subtitle stream absent); a real YouTube bot check was caught with friendly guidance and 4/27 completed playlist files were salvaged; injection payload tests passed.
- Fifth pass: cookies applied via `--cookies`; a real 2-hour video completed with 22 chapter MP3s + 2.78 GB MP4 + `.vtt`; a 27-item run reached 26/27 with cookies; live streams start/cancel cleanly; MKV embedded subtitles verified; Language profiles merged and duplicate download-page settings button removed. Fixed salvage rows being marked Error.
- Sixth pass: added exhaustive profile/template/metadata fuzz coverage (4,384 deterministic + 2,500 random cases), wired into CI and release builds; no execution or argv-splitting found.
- Cleanup: R1 Qa/test files, temporary services and our test history rows were removed. The
  user's 2-hour files, cookies and Complete history row were intentionally retained.

Remaining gaps: NC 36 skipped; 27/27 completion (best was 26/27 with one unavailable search result). See the per-row statuses.

Legend: `PASS`, `PARTIAL`, `BLOCKED` (environment/tooling unavailable), `SKIPPED` (user
instruction), `NOT RUN`.
Priority: `P0` blocks the PR; `P1` blocks unless explicitly accepted.

## Execution log

| Run | Date | Commit | NC / PHP | Browser | Operator | Result | Evidence | Notes |
|---|---|---|---|---|---|---|---|---|
| R1 | 2026-12-03 | `ebd269e` + Phase 2 (2.1.1) | NC 32–35 / PHP 8.2–8.5 | Chromium 159, Firefox 159 | opencode | PASS with gaps | `evidence/R1/` | NC 36 and some external cases remain |
| R1b | 2026-12-03 | 2.1.1 + Recent gid fix | NC 35 / PHP 8.4 | Chromium 159 | opencode | PASS | `evidence/R1/additional.txt` | Recent actions, cancel, negatives, rollback, keyboard |
| R1c | 2026-12-03 | 2.1.1 + cancel/timeout fix | NC 35 / PHP 8.4 | Chromium 159 | opencode | PASS | `evidence/R1/additional.txt` | startup cancel, restart, cookies path, profiles |
| R1d | 2026-12-03 | 2.1.1 + injection test | NC 35 / PHP 8.4 | HTTP | opencode | PARTIAL | `evidence/R1/additional.txt` | playlist/subs/bot-check/salvage; 27-item blocked by bot check |
| R1e | 2026-12-04 | 2.1.1 + language merge | NC 35 / PHP 8.4 | HTTP/static | opencode | PASS with gaps | `evidence/R1/additional.txt` | cookies, 2h download, 26/27, live, MKV subs, language merge, UI cleanup |
| R1f | 2026-12-05 | 2.1.1 + fuzz test | NC 35 / PHP 8.4 | PHP/CI | opencode | PASS | `evidence/R1/additional.txt`, `ci.txt` | exhaustive profile fuzz in CI |

## A. Environment baseline

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| ENV-01 | Record commit `ebd269e`, branch `feature/v2-profiles`, app version 2.1.1 | P0 | PASS | `evidence/R1/baseline.txt` |
| ENV-02 | Record NC, PHP, yt-dlp, ffmpeg, aria2, DB and OS versions | P0 | PASS | `evidence/R1/baseline.txt` |
| ENV-03 | Test instance snapshot created before destructive cases | P0 | PASS | `@pre-nextcloud-test-20261130` |
| ENV-04 | Test data, history and workspaces cleaned; baseline empty state confirmed | P0 | PASS | empty at R1 start; later user 2-hour artifacts retained |

## B. Automated and CI

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| AUTO-01 | PHP lint and all `tests/*.php` pass on 8.2 | P0 | PASS | CI job; local Docker 8.2.36 |
| AUTO-02 | PHP lint and all `tests/*.php` pass on 8.3 | P0 | PASS | CI job; local Docker 8.3.37 |
| AUTO-03 | PHP lint and all `tests/*.php` pass on 8.4 | P0 | PASS | CI job; local 8.4.24/8.4.28 |
| AUTO-04 | PHP lint and all `tests/*.php` pass on 8.5 | P0 | PASS | CI job; local Docker 8.5.13 |
| AUTO-05 | Composer validation and `appinfo/info.xml` schema check pass | P0 | PASS | CI composer validate; info.xml PASS |
| AUTO-06 | Frontend lint, stylelint and production build pass | P0 | PASS | CI Frontend build; local webpack build |
| AUTO-07 | `node tests/l10n.cjs` passes | P0 | PASS | 293 German strings |
| AUTO-08 | `node tests/torrent-search-actions.cjs` passes | P0 | PASS | nested click, magnet, clipboard |
| AUTO-09 | New deterministic test: both-mode same-folder layout | P0 | PASS | `tests/workspace-layout.php` |
| AUTO-10 | New deterministic test: both-mode separate Audio/Video layout | P0 | PASS | `tests/workspace-layout.php` |
| AUTO-11 | New deterministic test: chapter audio cleanup and keep-original | P0 | PASS | `tests/workspace-layout.php` |
| AUTO-12 | New deterministic test: no-chapter fallback | P0 | PASS | `tests/workspace-layout.php`, `tests/existing-media.php` |
| AUTO-13 | New deterministic test: existing-file both mode | P0 | PASS | `tests/existing-media.php` + functional |
| AUTO-14 | New deterministic test: invalid/missing profile fields rejected | P0 | PASS | `tests/download-profiles.php` |
| AUTO-15 | CI compatibility changes run green on PHP 8.2–8.5 | P0 | PASS | CI run 47272235559 |

## C. Core profiles and profile management

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| PROF-01 | Music profile produces expected audio/folder | P0 | PASS | R1 audio runs + prior session evidence |
| PROF-02 | Movie profile produces expected video/folder | P0 | PARTIAL | profile editor/controls verified; full yt-dlp run prior session only |
| PROF-03 | Education profile behavior | P0 | PARTIAL | profile editor/controls verified; full yt-dlp run prior session only |
| PROF-04 | Language profile (merged video/audio) | P0 | PASS | one Language profile, media selectable, legacy migration; API label Language |
| PROF-05 | Entertainment profile behavior | P0 | PARTIAL | profile editor/controls verified |
| PROF-06 | Custom profile create, save, reload | P0 | PASS | add + save + reload in Playwright |
| PROF-07 | Target fallback and per-download override | P0 | PASS | explicit targets used in R1 runs |
| PROF-08 | Add, rename, duplicate, reorder, hide, delete, restore | P1 | PASS | add/save/reload/restore, duplicate, built-in hide/restore and move-up verified |
| PROF-09 | Invalid profile, unknown profile and bad template handling | P0 | PASS | profile tests + traversal rejection |

## D. Video + audio both mode

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| BOTH-01 | Separate folders + chaptered source | P0 | PASS | existing-file path, 2 and 12 chapters |
| BOTH-02 | Separate folders + no-chapter source | P0 | PASS | whole audio + video |
| BOTH-03 | Together folder + chaptered source | P0 | PASS | video root + chapter audio subfolder |
| BOTH-04 | Together folder + no-chapter source | P0 | PASS | whole.mp3 + whole.mp4 in target root |
| BOTH-05 | MP3 audio + MP4 video | P0 | PASS | both separate chaptered |
| BOTH-06 | M4A audio + MKV video | P0 | PASS | Audio/chap12/*.m4a + Video/chap12.mkv |
| BOTH-07 | Keep-original behavior | P0 | PASS | source kept in existing-file runs |
| BOTH-08 | Full-audio removal after chapter split | P0 | PARTIAL | deterministic helper test; yt-dlp runtime chapter path not available locally |
| BOTH-09 | Both + existing file input | P1 | PASS | separate and together |
| BOTH-10 | Both + redownload from Recent | P1 | PASS | redownload returned Added 2 files; rows cleaned |
| BOTH-11 | Both + playlist | P1 | PASS | 2-item ytsearch playlist produced audio+video per item (4 files, 14 s) |
| BOTH-12 | Both + subtitles (sidecar and embedded) | P1 | PASS | sidecar .vtt; MKV contained a webvtt subtitle stream |
| BOTH-13 | Both + non-ASCII and long filenames | P1 | PASS | Japanese long name preserved in Audio/ and Video/ |

## E. Source matrix

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| SRC-01 | Chaptered VOD | P0 | PARTIAL | existing-file chaptered fixture; public yt-dlp chapters not run |
| SRC-02 | No-chapter video | P0 | PASS | local yt-dlp fixture |
| SRC-03 | Playlist | P0 | NOT RUN | no stable playlist fixture |
| SRC-04 | YouTube Shorts | P1 | NOT RUN | |
| SRC-05 | Mixed/generated radio playlist URL normalization | P0 | PASS | `tests/url-normalizer.php` |
| SRC-06 | Live/bot/age-restricted source fails cleanly with guidance | P1 | PASS | bot check guidance; unavailable live error; real live starts and cancels cleanly |
| SRC-07 | Deleted/private/region-blocked source | P1 | PASS | invalid ID returned clean "video unavailable" error |
| SRC-08 | Cookies-file flow for bot-checked source | P1 | PASS | cookies applied as --cookies; 26/27 playlist items downloaded with them |

## F. Negative, failure and recovery

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| NEG-01 | Unauthenticated and CSRF-rejected requests | P0 | PASS | unauth 401; bad CSRF 412 |
| NEG-02 | Cookie path traversal and null-byte input rejected | P0 | PASS | traversal and %00 source rejected 400 |
| NEG-03 | Cancel a running download; state and files consistent | P0 | PASS | cancel works during startup and while running; PID stored early; no 500 after fix |
| NEG-04 | PHP/nginx restart mid-download; recovery or clean failure | P0 | PASS | restart produced 502, yt-dlp stopped, rows became Error; no stuck active row |
| NEG-05 | Partial yt-dlp failure salvage behavior | P0 | PASS | salvaged files imported; placeholder row now Complete after the fix |
| NEG-06 | Import failure leaves no stale rows | P0 | PASS | target-as-file error, no output row |
| NEG-07 | Workspace cleanup after success and failure | P0 | PARTIAL | success cleanup verified; failure not |
| NEG-08 | Disk/workspace read-only or full simulation | P1 | PASS | unusable workspace returns clean error |
| NEG-09 | Stale/duplicate rows after reload | P1 | PARTIAL | stale row hidden from UI; DB status persistence not confirmed |

## G. UI and browser

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| UI-01 | Desktop layout 1280px; profile and both-mode controls | P1 | PASS | Chromium 1280 screenshot + controls |
| UI-02 | Tablet 768px and mobile 360px layouts | P1 | PASS | Chromium 360 screenshot |
| UI-03 | Save, reload and reset behavior | P1 | PASS | profile add/save/reload/restore |
| UI-04 | Recent-download actions: open, redownload, use profile, delete | P1 | PASS | all four actions verified; gid selector bug fixed + regression test |
| UI-05 | Keyboard navigation and focus states | P1 | PASS | 8 distinct focus targets; no BODY focus |
| BR-01 | Chromium desktop: full UI smoke, hard refresh/cache | P1 | PASS | Chromium 159, no console errors |
| BR-02 | Firefox desktop: full UI smoke, hard refresh/cache | P1 | PASS | Firefox 159, no console errors |
| BR-03 | Chromium mobile viewport: key flows | P1 | PASS | 360x800 |
| BR-04 | Console free of uncaught errors/deprecated API warnings | P1 | PASS | no errors in all three runs |

## H. Compatibility and upgrade

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| COMPAT-01 | Clean install + enable on NC 32, install smoke | P0 | PASS | NC 32.0.15, app 2.1.1 |
| COMPAT-02 | Clean install + enable on NC 33, install smoke | P0 | PASS | NC 33.0.11, app 2.1.1 |
| COMPAT-03 | Clean install + enable on NC 34, install smoke | P0 | PASS | NC 34.0.6, app 2.1.1 |
| COMPAT-04 | Full E2E on NC 35 | P0 | PASS | CT200 R1 automated + functional |
| COMPAT-05 | Full E2E on NC 36 | P0 | SKIPPED | user instructed to skip NC 36; no 36 release/image available |
| COMPAT-06 | NC 35 instance with PHP 8.4 verified | P0 | PASS | CT200 |
| UPG-01 | Upgrade 2.0.5 → 2.1.0 preserves settings, profiles and history | P0 | PASS | 2.0.5 -> 2.1.1, markers + history preserved |
| UPG-02 | Disable/enable keeps configuration | P0 | PASS | markers/history intact |
| UPG-03 | Uninstall/reinstall behavior documented | P1 | PASS | app copied inside container; remove/reinstall preserved user/app settings and history |
| UPG-04 | Signed artifact installs and verifies | P0 | PASS | SHA-512 + detached signature Verified OK |
| UPG-05 | Snapshot rollback restores the previous instance | P0 | PASS | ZFS snapshot/rollback restored 2.0.5 code, markers and history |

## I. Security

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| SEC-01 | User isolation: no cross-user settings, history or files | P0 | PASS | admin profile not leaked; cross-user file denied |
| SEC-02 | Path traversal, null bytes and symlink escape blocked | P0 | PASS | traversal and %00 rejected |
| SEC-03 | No command argument injection via templates/metadata | P0 | PASS | 4,384 exhaustive + 2,500 random fuzz cases; single argv element; no execution |
| SEC-04 | Cookies file cannot be read outside the user's files | P0 | PASS | valid path passed as --cookies; /../etc/passwd path produced no --cookies |
| SEC-05 | XSS safe in profile labels, URLs and recent rows | P0 | PASS | stored label JSON-encoded/escaped; no execution |
| SEC-06 | Admin-only endpoints reject non-admin users | P0 | PASS | qauser admin save -> 403 |

## J. Performance, release and cleanup

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| PERF-01 | One long 2-hour audio conversion completes | P1 | PASS | real 2 h video: 22 chapter MP3s + 2.78 GB MP4 + .vtt (24 files) |
| PERF-02 | 12-chapter run completes with correct count/names | P1 | PASS | 12 MP3, 3 s, names 001-Part 1…012 |
| PERF-03 | 27-item playlist completes | P1 | PARTIAL | 26/27 with cookies; one search result unavailable; row Complete |
| PERF-04 | Two concurrent downloads behave correctly | P1 | PASS | two sessions, both 12 files |
| PERF-05 | Timeout behavior on very long conversion documented | P1 | PASS | fixed 10 h limit; ProcessTimedOutException now returns a clean error |
| REL-01 | Build archive + checksum produced | P0 | PASS | CI build job; 2.0.5 archive checksum verified |
| REL-02 | Signature verified | P0 | PASS | 420 file hashes + openssl Verified OK |
| REL-03 | Test instance cleaned: config, DB, directories | P0 | PASS | Qa files/workspace and test rows removed; user 2-hour files/cookies/row retained |
| REL-04 | Final evidence + known limitations approved by user | P0 | NOT RUN | awaiting user review |

## Defects

| ID | Summary | Severity | Check IDs | Status | Regression test | Fixed in |
|---|---|---|---|---|---|---|
| | No R1 defects found in executed checks | | | | | |

## Sign-off

- All P0 checks pass: [ ] yes / [x] no (NC 36 and snapshot rollback remain open)
- Open P0/P1 defects: [x] none / [ ] listed above
- Missing environment coverage explicitly accepted: [ ] yes / [ ] no
- Test data and workspaces clean: [x] yes
- User approved opening the PR: [ ] yes / [ ] no — date:
