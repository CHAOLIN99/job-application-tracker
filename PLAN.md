# Job Application Tracker — Build Plan

*Project #5 in a portfolio series, after [subscription-tracker](https://github.com/CHAOLIN99/subscription-tracker), [invoice-followup](https://github.com/CHAOLIN99/invoice-followup), [no-show-reducer](https://github.com/CHAOLIN99/no-show-reducer) and [doc-to-sheet](https://github.com/CHAOLIN99/doc-to-sheet). Plan written 2026-12-21.*

## 1. Goal

A web app plus a **browser extension** for job seekers. Click once on any job posting to save it, track every application on a board, and get a nudge when it's time to follow up.

**Why this one:** job seekers apply to dozens of roles, lose track of where they applied, and forget to follow up. It's also a tool the author uses in their own job search, so it gets real daily testing.

**Success for the MVP:** saving a posting takes one click and under 3 seconds, the board shows every application's stage at a glance, and a follow-up reminder arrives 7 days after applying with no reply.

**Portfolio goal:** a browser extension (Manifest V3, Chrome + Firefox) talking securely to a web app, structured-data parsing of real web pages, and a product the author can show with their own usage numbers.

Job trackers are a common portfolio project. This one stands out through the one-click extension, careful permissions, and real usage data.

---

## 2. Key decisions

| Decision | Choice | Why |
|---|---|---|
| Repo shape | **pnpm monorepo**: `apps/web`, `apps/extension`, `packages/shared` | The extension and web app share types and the posting parser. |
| Web app | **Next.js (App Router) + TypeScript strict** | Same as #2–#4. |
| Extension | **WXT** (Manifest V3) | One codebase builds for Chrome and Firefox, with hot reload. |
| Database + login | **Supabase** (Postgres, Auth, RLS) + Drizzle | Same as #2–#4, including requests running as `ROLE authenticated`. |
| Reading a posting | **schema.org `JobPosting` data** that many job sites embed in the page, then page title and URL as a fallback | Accurate where it exists, no AI cost, no scraping. |
| Reminders | Daily digest email (Resend + Vercel Cron), using the shared reminder engine | One email a day, not one per application. |
| Tests | Vitest (parser, reminder rules), Playwright (web app and extension) | The parser gets fixture pages from real job-site layouts. |

**Not in the MVP:** AI cover letters, AI parsing for pages without structured data, Gmail integration to detect replies, salary insights, sharing a board, a mobile app.

---

## 3. How saving works

1. The user clicks the extension's toolbar button on a posting.
2. Using only the **`activeTab`** permission, the extension runs a small script **on that one page, once**. It reads the page's `JobPosting` data (title, company, location, salary range, date posted, description) or falls back to the page title and URL.
3. A small popup shows the pre-filled fields; the user can fix anything and press **Save**.
4. The extension sends it to the web app's API with the user's session. If the same URL is already saved, it opens that entry instead of creating a duplicate.

**What the extension never does:** read pages in the background, crawl sites, or log in to job sites on the user's behalf. It only reads the page the user is looking at, when they click. This respects job sites' terms and keeps the store review simple.

**Permissions:** `activeTab`, `scripting`, `storage`. No host permissions, so it doesn't trigger the "read and change all your data on all websites" warning.

**Sign-in for the extension:** the user signs in on the web app. The web app passes a session to the extension through the browser's extension messaging, allowed only from the app's own domain (`externally_connectable`). The extension keeps it in `chrome.storage.local` and can sign out anytime.

---

## 4. Data model (Postgres)

```ts
users        { id, email, timezone, followUpDays: 7, digestEnabled: boolean }
applications { id, userId, company, title, location?, url, urlHash, source?,
               salaryMinMinor?, salaryMaxMinor?, currency?, postedDate?,
               stage: 'saved' | 'applied' | 'interviewing' | 'offer' | 'rejected' | 'withdrawn',
               appliedDate?, lastActivityDate, notes?, createdAt }
               UNIQUE (userId, urlHash)
stageChanges { id, userId, applicationId, from, to, at }
contacts     { id, userId, applicationId, name, role?, email?, linkedinUrl? }
digestSends  { id, userId, date, status, claimedAt, sentAt? }  UNIQUE (userId, date)
```

**Rules:** follow-up due dates are computed (`lastActivityDate + followUpDays`), never stored. Dates are date-only strings. Salary is integer minor units. Every table has a `userId` and RLS.

---

## 5. Screens

1. **Board:** columns for each stage; drag a card to move it; cards show company, title, days since last activity, and a "follow up" badge when due.
2. **List view:** sortable and filterable (stage, source, date); CSV export.
3. **Application detail:** posting details, a timeline of stage changes, notes, contacts, a "Followed up today" button that resets the timer.
4. **Stats:** applications per week, response rate by source, average days to first reply. (These become the README's real numbers.)
5. **Extension popup:** pre-filled fields, Save, "Open in tracker".
6. **Settings:** follow-up days, digest on or off, export, delete account.

---

## 6. Privacy

- A job search is sensitive; the user's current employer may not know about it. No public profiles, no sharing, no analytics that include application data.
- The extension sends data only to the app's own API, and only when the user presses Save.
- Store listings state exactly what the extension reads and when.

---

## 7. Project structure and rules

```
job-application-tracker/
├── apps/web/          Next.js: board, list, detail, stats, API, cron route
├── apps/extension/    WXT: toolbar button, popup, one-shot page script
├── packages/shared/   types, parseJobPosting(), URL normalising
└── e2e/
```

**Rules for AGENTS.md:** the extension keeps its three permissions and reads a page only on click; `parseJobPosting()` is pure and lives in `packages/shared`; one digest email per user per day; the extension only accepts a session from the app's own domain.

---

## 8. Milestones

### Weekend 0: setup (≈3 h)
- [ ] pnpm monorepo, Next.js app, WXT extension, shared package; agent setup (AGENTS.md, `pnpm verify` with knip and jscpd)
- [ ] Extension loads in Chrome and Firefox in development

### Weekend 1: tracker + extension (≈12 h)
- [ ] Sign-in, schema, RLS + cross-user test
- [ ] Board, list, detail, CSV export
- [ ] `parseJobPosting()` with fixture pages from at least 5 job-site layouts
- [ ] Extension: click → popup → Save → card on the board; duplicate detection

### Weekend 2: reminders + launch (≈12 h)
- [ ] Follow-up rules with the shared reminder engine; daily digest email, idempotent per user per day
- [ ] Stats page
- [ ] Chrome Web Store ($5 one-time developer fee) and Firefox Add-ons listings; privacy policy
- [ ] Use it for your own job search; README case study with real stats and a 30-second demo video

### Later
AI parsing for pages without structured data (reusing doc-to-sheet's extraction approach), AI cover letters, Gmail reply detection, interview prep notes, mobile app.

---

## 9. MVP is done when

- [ ] One click saves a posting from at least 5 major job-site layouts with correct title and company
- [ ] The extension asks for no host permissions and reads nothing until clicked
- [ ] Follow-up badges and the daily digest appear on the right day, one digest per day at most
- [ ] One user can never see another's applications (tested)
- [ ] Published in the Chrome Web Store and Firefox Add-ons

---

## 10. Portfolio payoff

- **Résumé line:** "Built a job-application tracker with a Manifest V3 browser extension (Chrome + Firefox) that saves postings in one click by reading schema.org JobPosting data, with minimal permissions and a Next.js/Postgres backend; used it to track my own N applications." (Fill in real numbers only.)
- **Interview stories:** extension security and permissions, passing a session from a web app to an extension safely, parsing messy real-world pages, designing for privacy, dogfooding.

---

## 11. Open questions

1. Free forever, or a small paid tier later (AI features)?
2. Which 5 job sites to support and test first?
3. Store listing name (must be checked in both stores).
