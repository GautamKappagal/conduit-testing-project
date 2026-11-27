# Bug Reports

> Fill in "Actual" and attach evidence after your first run with `SHOW_BUGS=1`.
> Evidence: `playwright-report/` screenshot, trace (`npx playwright show-trace`), video.

## BUG-001 - Failed article publish silently navigates to `/article/undefined`
| Field | Value |
|---|---|
| Severity | Medium |
| Priority | High |
| Found by | TC09 |
| Environment | Chromium/Firefox/WebKit, Playwright, localhost:3000 |
| Preconditions | Logged-in user on the editor page |
| Steps | 1. Fill title, description, body. 2. Abort `POST /api/articles` (network failure). 3. Click "Publish Article". |
| Expected | Error message shown; user remains on editor with data intact; nothing is created. |
| Actual | App navigates to `#/article/undefined`; no error message displayed. |
| Evidence | screenshot / trace from `SHOW_BUGS=1` run |
| Status | Open |

## Template
| Field | Value |
|---|---|
| ID / Title | |
| Severity / Priority | |
| Found by (TC) | |
| Environment | |
| Preconditions | |
| Steps to reproduce | |
| Expected | |
| Actual | |
| Evidence | |
| Status | |

## Candidate defects to confirm on first run (each is a spec deviation if it fails)
- TC29: whitespace-only title accepted (expected 422).
- TC24: no error message after a 500 on login (soft assertion).
- TC22: wrong status for cross-user edit/delete (spec says 403).
- TC28: script injection executes (would be High severity).
