# AGENTS.md: job-application-tracker

Agent instructions (`CLAUDE.md` is a symlink to this file). Budget: 80 lines, checked in CI by `scripts/check-agent-docs.sh`. Only what the code does not tell you. Scope, data model, milestones and definition of done: [PLAN.md](PLAN.md). Read it before starting a feature; a changed decision updates `PLAN.md` in the same change.

**Optimize for: saving a posting is one click, and the extension never reads more than the page the user clicked on.**

## What is here

Job-application tracker: a web app (board, list, stats, follow-up digest) plus a browser extension that saves postings in one click. pnpm monorepo, TypeScript strict. Web: Next.js (App Router), Supabase (Postgres, Auth, RLS), Drizzle, Resend, Vercel Cron. Extension: WXT, Manifest V3, Chrome + Firefox.

**Status:** planning; not scaffolded yet (Weekend 0 in `PLAN.md`). When it is, replace the planned commands with the real scripts and remove this line.

## Commands (planned)

```bash
pnpm install                          # pnpm workspaces, not npm or yarn
pnpm verify                           # typecheck + lint + format + Vitest + knip + jscpd + agent-docs budget. Before every commit.
pnpm --filter web dev                 # Next.js dev server
pnpm --filter extension dev           # WXT; opens Chrome with the extension loaded
pnpm --filter extension dev:firefox
pnpm --filter shared test             # parser tests against fixture pages
pnpm test:e2e                         # Playwright: web app + extension
sh scripts/deep-clean-due.sh          # merged PRs since the last deep clean
```

Layout: `apps/web/`, `apps/extension/`, `packages/shared/` (types, `parseJobPosting()`, URL normalising), `e2e/`.

## Domain rules

1. **Three permissions only:** `activeTab`, `scripting`, `storage`. No host permissions, no content scripts that run on page load, no background reading. Adding a permission is a stop-and-ask.
2. **Read on click, once.** The page script runs only after the user clicks the toolbar button, reads the page, returns, and is gone.
3. **`parseJobPosting()` is pure** (HTML in, fields out) and lives in `packages/shared`. Every supported site has a fixture page and a test.
4. **Sessions come only from the app's own domain** (`externally_connectable` matches only that origin). The extension never asks for a password.
5. **Duplicates:** `UNIQUE (userId, urlHash)` on the normalised URL (tracking parameters stripped). Saving again opens the existing entry.
6. **One digest per user per day:** claim the `digestSends` row first; `UNIQUE (userId, date)` is the guarantee.
7. **Data isolation.** Every table has a `userId` and RLS with `WITH CHECK`. Drizzle skips RLS, so user requests run in a transaction that sets `ROLE authenticated` and the JWT claims first; the privileged connection is only for the cron route.
8. **Dates and money:** date-only strings; follow-up due dates computed, never stored; salary in integer minor units.

## Gotchas

- Many sites put `JobPosting` JSON-LD in a `<script type="application/ld+json">`, sometimes inside an `@graph` array or as a list; handle both. Some single-page sites only add it after the page loads.
- Treat everything read from a page as untrusted: render it as text, never as HTML.
- Chrome and Firefox differ on some extension APIs; use WXT's `browser` wrapper, not `chrome.*` directly.
- Store reviews check that permissions match the listing; keep the privacy statement in sync with the code.
- The cron route needs the `CRON_SECRET` bearer token and `dynamic = 'force-dynamic'`. Vercel's Hobby plan is non-commercial.

## Model routing

- **Sonnet at least:** extension messaging and session handling, the manifest and permissions, `parseJobPosting()`, RLS, the digest job.
- **Opus:** data model, a domain rule above, the privacy and permissions review before each store submission.
- **Haiku:** board and list UI that follows an existing pattern, adding fixture pages and their tests, store listing text, docs.

## How to work

- Least code that does the task: no unrequested features, no abstractions for one-time code, no handling for cases that can't happen. Search for an existing helper first; match the surrounding style.
- Comments explain why; no history narration ("now", "fixed", "Step 1"). Delete dead code and docs that no longer match.
- Never weaken or delete a test, lint rule or check to make it pass; never `--no-verify`.
- Context: `.claude/settings.json` makes Claude Code compact at 40%. Finish or hand off the current step before then.
- `pnpm verify` includes dead-code and duplication checkers (knip + jscpd), so slop is caught by a machine, not by reading.
- One change per PR, with the template: verification receipts, what was NOT checked, AI assistance.

## Deep clean (every 3 merged PRs)

`.github/workflows/deep-clean.yml` opens a `deep-clean` issue after every 3rd merged PR; follow [docs/deep-clean.md](docs/deep-clean.md).

## Stop and ask first

- Any new extension permission, host access or content script; anything that reads pages without a click.
- Data model, follow-up defaults, new dependencies or services, any analytics.
- Store submissions, developer fees or any other paid step.
- Features marked "Later" in `PLAN.md`.
