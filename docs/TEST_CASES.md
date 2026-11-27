# Test Case List

Technique: **UI** = browser flow, **API** = direct HTTP, **Session** = localStorage injection/removal, **Bypass** = client validation bypassed, **Route** = network mocking/abort/offline.

| ID | Title | Type | Technique | Expected result |
|----|-------|------|-----------|-----------------|
| TC01 | Register a new user | Positive | UI + API | Account created, session stored, login via API works |
| TC02 | Login with wrong credentials | Negative | UI | 4xx response, error message shown, not logged in |
| TC03 | Protected API without auth | Negative | API | GET /api/user -> 401 |
| TC04 | Create article | Positive | UI + API | Article visible and persisted with correct fields |
| TC05 | Edit article | Positive | Session + UI + API | Title/description/body updated and persist after reload |
| TC06 | Delete article | Positive | Session + UI + API | Article removed; GET returns 404 |
| TC07 | Create article with invalid token | Negative | Session | POST -> 401, error shown, nothing saved |
| TC08 | Submit with missing required fields | Negative | UI (native validation) | Browser blocks submit, title focused/invalid |
| TC09 | Network failure on publish | Negative | Route (abort) | Error shown, no navigation, nothing saved (**BUG-001**) |
| TC10 | Login with valid credentials | Positive | UI | Logged in, token stored |
| TC11 | Logout | Positive | UI | Protected link gone, session cleared |
| TC12 | Duplicate email registration | Negative | UI | Error shown, not logged in |
| TC13 | Invalid email registration | Negative | API / Bypass | 422 |
| TC14 | Add & delete comment | Positive | Session + UI + API | Comment persisted, then removed |
| TC15 | Update profile settings | Positive | Session + UI + API | PUT 200, bio persisted |
| TC16 | Favorite & follow | Positive | API | Counts/flags update and revert |
| TC17 | Empty article with validation bypassed | Negative | Bypass | Server 422, error shown, stays on editor |
| TC18 | Protected pages with no session | Negative | Session | Editor/settings forms not rendered |
| TC19 | Session cleared mid-use | Negative | Session | User logged out after reload |
| TC20 | Tampered token | Negative | Session/API | PUT/DELETE/GET user -> 401; data unchanged |
| TC21 | Unauthenticated writes | Negative | API | All return 401 |
| TC22 | Edit/delete another user's article | Negative | API | 403; data unchanged |
| TC23 | Edit/Delete hidden from non-author | Negative | Session + UI | Controls absent |
| TC24 | Login with server 500 | Negative | Route (fulfill) | Stays on login, not authenticated |
| TC25 | API missing fields | Negative | Bypass/API | 422 for every incomplete payload |
| TC26 | Offline during login | Negative | Route (offline) | Stays on login, not authenticated |
| TC27 | Long / special-character title | Edge | API + UI | No 5xx; special chars render literally |
| TC28 | Script injection in body | Edge/Security | API + UI | No script/dialog executed |
| TC29 | Whitespace-only title | Edge | API | 422 |

Totals: 29 cases (13 positive-flow checks incl. API, 16 negative/edge) x 3 browsers = 87 executions.
