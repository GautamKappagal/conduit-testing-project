# End-to-End Tests (CSE731 Final Project)

Application under test: RealWorld "Conduit" — React (Vite) + Express + Sequelize + **PostgreSQL**.
Tools: **Playwright** (UI + API testing, Chromium/Firefox/WebKit). Postman is optional (not required).

## Prerequisites
- Node.js >= 18.11, npm, Git
- PostgreSQL running locally, with a superuser matching `backend/.env`

## Setup
```bash
git clone https://github.com/GautamKappagal/conduit-realworld-example-app.git
cd conduit-realworld-example-app
npm install
cp backend/.env.example .env        # then edit DB credentials / JWT secret
npm run sqlz -- db:create
npm run sqlz -- db:migrate          # if the repo requires it
npm install -D @playwright/test
npx playwright install              # downloads Chromium, Firefox, WebKit
```
Root `vitest.config.js` must not pick up Playwright specs. Add:
```js
test: { exclude: ['e2e/**', 'node_modules/**'] }
```

## Run
Playwright starts the app itself (`npm run dev`) unless it is already running on :3000/:3001.
```bash
npx playwright test                         # all browsers
npx playwright test --project=chromium      # one browser
npx playwright test e2e/negative.spec.js    # one file
SHOW_BUGS=1 npx playwright test             # show confirmed bugs as real FAILs
npx playwright show-report                  # HTML report
node scripts/summarize.js                   # pass/fail table per browser
```
Env overrides: `BASE_URL` (default http://localhost:3000), `API_URL` (default http://localhost:3001/api).

## Layout
```
e2e/helpers.js        API/UI helpers, session injection
e2e/auth.spec.js      TC01-03, TC10-13
e2e/articles.spec.js  TC04-06, TC14-16
e2e/negative.spec.js  TC07-09, TC17-29
playwright.config.js  3 browsers, HTML+JSON+JUnit reports, trace/screenshot/video on failure
scripts/summarize.js  pass/fail summary for the report
```
Each test uses freshly generated users, so tests are independent and parallel-safe.
