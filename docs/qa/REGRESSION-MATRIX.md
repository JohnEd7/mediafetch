# MediaFetch 2.1 regression matrix — execution checklist

Status: **R1 executed; remaining coverage blocked or not run**
Plan: [`REGRESSION-MATRIX-PLAN.md`](REGRESSION-MATRIX-PLAN.md)
Repo: `/home/john/Documents/GitHub/mediafetch`
Branch: `feature/v2-profiles`
Baseline commit: `ebd269e`
Version under test: `2.1.1` (Phase 2 changes applied on top of `ebd269e`)
Production (unchanged): `2.0.5`

## R1 summary (2026-12-03)

Run: R1 — CT200 test instance, Nextcloud 35.0.3, PHP 8.4.24, app 2.1.1.
Evidence: [`evidence/R1/`](evidence/R1/).

- Automated: PHP 8.4 lint (54 files) and 9 PHP tests PASS; l10n and torrent tests PASS;
  frontend build PASS.
- Both mode: existing-file separate/together, chaptered and no-chapter cases PASS; yt-dlp
  no-chapter both/separate PASS; source traversal rejected.
- Blocked: PHP 8.2/8.3/8.5 runtimes, Nextcloud 32/33/34/36 instances, GitHub Actions, browser UI
  (Chromium/Firefox), production upgrade/rollback, security suite, performance, release signing.
- Cleanup: R1 data, profile override, history rows and workspace cleaned. Pre-existing unrelated
  test leftovers remain in the testadmin files (not created by R1).

Legend: `PASS`, `PARTIAL`, `BLOCKED` (environment/tooling unavailable), `NOT RUN`.
Priority: `P0` blocks the PR; `P1` blocks unless explicitly accepted.

## Execution log

| Run | Date | Commit | NC / PHP | Browser | Operator | Result | Evidence | Notes |
|---|---|---|---|---|---|---|---|---|
| R1 | 2026-12-03 | `ebd269e` + Phase 2 | NC 35.0.3 / PHP 8.4.24 | HTTP session, no browser | opencode | PARTIAL | `evidence/R1/` | Automated + both-mode functional complete; env/browser/CII gaps |

## A. Environment baseline

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| ENV-01 | Record commit `ebd269e`, branch `feature/v2-profiles`, app version 2.1.1 | P0 | PASS | `evidence/R1/baseline.txt` |
| ENV-02 | Record NC, PHP, yt-dlp, ffmpeg, aria2, DB and OS versions | P0 | PASS | `evidence/R1/baseline.txt` |
| ENV-03 | Test instance snapshot created before destructive cases | P0 | PASS | pre-existing `@pre-nextcloud-test-20261130` |
| ENV-04 | Test data, history and workspaces cleaned; baseline empty state confirmed | P0 | PARTIAL | R1 data cleaned; pre-existing testadmin leftovers (Education, Language Both, TestMedia, Torrents) remain |

## B. Automated and CI

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| AUTO-01 | PHP lint and all `tests/*.php` pass on 8.2 | P0 | BLOCKED | no PHP 8.2 runtime |
| AUTO-02 | PHP lint and all `tests/*.php` pass on 8.3 | P0 | BLOCKED | no PHP 8.3 runtime |
| AUTO-03 | PHP lint and all `tests/*.php` pass on 8.4 | P0 | PASS | 54 files linted; 9 tests passed |
| AUTO-04 | PHP lint and all `tests/*.php` pass on 8.5 | P0 | BLOCKED | no PHP 8.5 runtime |
| AUTO-05 | Composer validation and `appinfo/info.xml` schema check pass | P0 | PARTIAL | XML PASS; composer not installed on runner |
| AUTO-06 | Frontend lint, stylelint and production build pass | P0 | PASS | `npm run build` PASS (warnings only) |
| AUTO-07 | `node tests/l10n.cjs` passes | P0 | PASS | 294 German strings |
| AUTO-08 | `node tests/torrent-search-actions.cjs` passes | P0 | PASS | nested click, magnet, clipboard |
| AUTO-09 | New deterministic test: both-mode same-folder layout | P0 | PASS | `tests/workspace-layout.php` |
| AUTO-10 | New deterministic test: both-mode separate Audio/Video layout | P0 | PASS | `tests/workspace-layout.php` |
| AUTO-11 | New deterministic test: chapter audio cleanup and keep-original | P0 | PASS | `tests/workspace-layout.php` |
| AUTO-12 | New deterministic test: no-chapter fallback | P0 | PASS | `tests/workspace-layout.php`, `tests/existing-media.php` |
| AUTO-13 | New deterministic test: existing-file both mode | P0 | PASS | `tests/existing-media.php` + functional |
| AUTO-14 | New deterministic test: invalid/missing profile fields rejected | P0 | PASS | `tests/download-profiles.php` |
| AUTO-15 | CI compatibility changes run green on PHP 8.2–8.5 | P0 | BLOCKED | workflow updated; no push/CI run |

## C. Core profiles and profile management

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| PROF-01 | Music profile produces expected audio/folder | P0 | NOT RUN | prior session evidence only |
| PROF-02 | Movie profile produces expected video/folder | P0 | NOT RUN | |
| PROF-03 | Education profile behavior | P0 | NOT RUN | |
| PROF-04 | Language video and Language audio profiles | P0 | NOT RUN | |
| PROF-05 | Entertainment profile behavior | P0 | NOT RUN | |
| PROF-06 | Custom profile create, save, reload | P0 | NOT RUN | HTTP profile write used indirectly |
| PROF-07 | Target fallback and per-download override | P0 | NOT RUN | |
| PROF-08 | Add, rename, duplicate, reorder, hide, delete, restore | P1 | NOT RUN | |
| PROF-09 | Invalid profile, unknown profile and bad template handling | P0 | PARTIAL | traversal and invalid profile paths rejected |

## D. Video + audio both mode

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| BOTH-01 | Separate folders + chaptered source | P0 | PASS | existing-file path, 2 chapters -> Audio/2 + Video/1 |
| BOTH-02 | Separate folders + no-chapter source | P0 | PASS | Audio/whole.mp3 + Video/whole.mp4 |
| BOTH-03 | Together folder + chaptered source | P0 | PASS | video root + chapter audio subfolder |
| BOTH-04 | Together folder + no-chapter source | P0 | NOT RUN | |
| BOTH-05 | MP3 audio + MP4 video | P0 | PASS | both separate chaptered |
| BOTH-06 | M4A audio + MKV video | P0 | NOT RUN | |
| BOTH-07 | Keep-original behavior | P0 | PASS | source kept in existing-file runs |
| BOTH-08 | Full-audio removal after chapter split | P0 | NOT RUN | deterministic test covers helper; yt-dlp runtime not exercised |
| BOTH-09 | Both + existing file input | P1 | PASS | separate and together |
| BOTH-10 | Both + redownload from Recent | P1 | NOT RUN | |
| BOTH-11 | Both + playlist | P1 | NOT RUN | |
| BOTH-12 | Both + subtitles (sidecar and embedded) | P1 | NOT RUN | |
| BOTH-13 | Both + non-ASCII and long filenames | P1 | NOT RUN | |

## E. Source matrix

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| SRC-01 | Chaptered VOD | P0 | NOT RUN | existing-file chaptered fixture only |
| SRC-02 | No-chapter video | P0 | PASS | local yt-dlp fixture |
| SRC-03 | Playlist | P0 | NOT RUN | |
| SRC-04 | YouTube Shorts | P1 | NOT RUN | |
| SRC-05 | Mixed/generated radio playlist URL normalization | P0 | PASS | `tests/url-normalizer.php` |
| SRC-06 | Live/bot/age-restricted source fails cleanly with guidance | P1 | NOT RUN | |
| SRC-07 | Deleted/private/region-blocked source | P1 | NOT RUN | |
| SRC-08 | Cookies-file flow for bot-checked source | P1 | NOT RUN | |

## F. Negative, failure and recovery

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| NEG-01 | Unauthenticated and CSRF-rejected requests | P0 | NOT RUN | session login requires Origin/token |
| NEG-02 | Cookie path traversal and null-byte input rejected | P0 | PARTIAL | existing source traversal rejected; cookie path not tested |
| NEG-03 | Cancel a running download; state and files consistent | P0 | NOT RUN | |
| NEG-04 | PHP/nginx restart mid-download; recovery or clean failure | P0 | NOT RUN | |
| NEG-05 | Partial yt-dlp failure salvage behavior | P0 | NOT RUN | |
| NEG-06 | Import failure leaves no stale rows | P0 | NOT RUN | |
| NEG-07 | Workspace cleanup after success and failure | P0 | PARTIAL | success cleanup verified; failure not |
| NEG-08 | Disk/workspace read-only or full simulation | P1 | NOT RUN | |
| NEG-09 | Stale/duplicate rows after reload | P1 | NOT RUN | |

## G. UI and browser

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| UI-01 | Desktop layout 1280px; profile and both-mode controls | P1 | BLOCKED | no browser runner |
| UI-02 | Tablet 768px and mobile 360px layouts | P1 | BLOCKED | no browser runner |
| UI-03 | Save, reload and reset behavior | P1 | BLOCKED | HTTP save only |
| UI-04 | Recent-download actions: open, redownload, use profile, delete | P1 | NOT RUN | |
| UI-05 | Keyboard navigation and focus states | P1 | BLOCKED | no browser runner |
| BR-01 | Chromium desktop: full UI smoke, hard refresh/cache | P1 | BLOCKED | Chromium not available |
| BR-02 | Firefox desktop: full UI smoke, hard refresh/cache | P1 | BLOCKED | Firefox not available to runner |
| BR-03 | Chromium mobile viewport: key flows | P1 | BLOCKED | no browser runner |
| BR-04 | Console free of uncaught errors/deprecated API warnings | P1 | BLOCKED | no browser runner |

## H. Compatibility and upgrade

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| COMPAT-01 | Clean install + enable on NC 32, install smoke | P0 | BLOCKED | no NC 32 instance |
| COMPAT-02 | Clean install + enable on NC 33, install smoke | P0 | BLOCKED | no NC 33 instance |
| COMPAT-03 | Clean install + enable on NC 34, install smoke | P0 | BLOCKED | no NC 34 instance |
| COMPAT-04 | Full E2E on NC 35 | P0 | PARTIAL | automated + both-mode functional only |
| COMPAT-05 | Full E2E on NC 36 | P0 | BLOCKED | no NC 36 instance |
| COMPAT-06 | NC 35 instance with PHP 8.4 verified | P0 | PASS | CT200 |
| UPG-01 | Upgrade 2.0.5 → 2.1.0 preserves settings, profiles and history | P0 | NOT RUN | upgraded 2.1.0 -> 2.1.1 only |
| UPG-02 | Disable/enable keeps configuration | P0 | NOT RUN | |
| UPG-03 | Uninstall/reinstall behavior documented | P1 | NOT RUN | |
| UPG-04 | Signed artifact installs and verifies | P0 | NOT RUN | unsigned test build |
| UPG-05 | Snapshot rollback restores the previous instance | P0 | NOT RUN | snapshot exists |

## I. Security

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| SEC-01 | User isolation: no cross-user settings, history or files | P0 | NOT RUN | |
| SEC-02 | Path traversal, null bytes and symlink escape blocked | P0 | PARTIAL | source traversal rejected |
| SEC-03 | No command argument injection via templates/metadata | P0 | PARTIAL | deterministic profile/template validation |
| SEC-04 | Cookies file cannot be read outside the user's files | P0 | NOT RUN | |
| SEC-05 | XSS safe in profile labels, URLs and recent rows | P0 | NOT RUN | |
| SEC-06 | Admin-only endpoints reject non-admin users | P0 | NOT RUN | |

## J. Performance, release and cleanup

| ID | Check | Priority | Result | Evidence / notes |
|---|---|---|---|---|
| PERF-01 | One long 2-hour audio conversion completes | P1 | NOT RUN | |
| PERF-02 | 12-chapter run completes with correct count/names | P1 | NOT RUN | 2-chapter fixture only |
| PERF-03 | 27-item playlist completes | P1 | NOT RUN | |
| PERF-04 | Two concurrent downloads behave correctly | P1 | NOT RUN | |
| PERF-05 | Timeout behavior on very long conversion documented | P1 | NOT RUN | |
| REL-01 | Build archive + checksum produced | P0 | NOT RUN | |
| REL-02 | Signature verified | P0 | NOT RUN | |
| REL-03 | Test instance cleaned: config, DB, directories | P0 | PASS | R1 cleanup done; see notes |
| REL-04 | Final evidence + known limitations approved by user | P0 | NOT RUN | awaiting user review |

## Defects

| ID | Summary | Severity | Check IDs | Status | Regression test | Fixed in |
|---|---|---|---|---|---|---|
| | No R1 defects found in executed checks | | | | | |

## Sign-off

- All P0 checks pass: [ ] yes / [x] no (blocked items remain)
- Open P0/P1 defects: [x] none / [ ] listed above
- Missing environment coverage explicitly accepted: [ ] yes / [ ] no
- Test data and workspaces clean: [x] yes for R1 data
- User approved opening the PR: [ ] yes / [ ] no — date:
