# Job Application Tracker

Save any job posting in one click with a browser extension, track every application on a board, and get a nudge when it's time to follow up.

> **Status:** planning. See [PLAN.md](PLAN.md) for scope, design and milestones.

## Why

When you apply to dozens of roles, it's easy to lose track of where you applied, what stage you're at, and who you haven't heard back from.

## What it will do (MVP)

- **One-click save** from Chrome or Firefox: title, company, location and salary are filled in from the page
- A board with a column per stage: saved, applied, interviewing, offer, rejected, withdrawn
- A follow-up badge 7 days after your last activity, plus an optional daily digest email
- Stats: applications per week, response rate by source
- Privacy first: the extension reads only the page you click on, only when you click

## Tech

pnpm monorepo · Next.js + TypeScript · WXT (Manifest V3, Chrome + Firefox) · Supabase (Postgres, Auth, Row Level Security) · Drizzle · Resend · Vitest · Playwright
