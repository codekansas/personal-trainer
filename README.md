# AI-Powered Personal Trainer

This repository contains the web and mobile code for our AI-powered personal trainer, "Prime Fitness".

## Product Overview

- Target audience: adults in their 30s–50s who already value personal training; tone is supportive and sophisticated.
- Brand direction: brown/khaki palette with occasional cursive or italic accents; avoid macho or techy visuals.
- Platforms: web (Next.js) and mobile (React Native/Expo) sharing a common domain layer.

## Core Features

- Exercise library: muscle groups, required equipment, timed vs reps, weight tracking flag, photos, and coach notes.
- Daily planning: generate three AI-crafted plans from the past 30 days of history; user selects one, and selection feeds future recommendations.
- History tracking: log exercises per day with durations or rep counts.
- Admin tools: create/update exercises and media.
- Notifications: pre-workout reminder one hour before; post-workout prompt to write a motivational note for next session.
- Billing: 7-day free trial; subscriptions at $10/month or $100/year via Stripe.

## Architecture and Tooling

- Monorepo with Yarn workspaces and Turborepo; shared TypeScript models and clients.
- Web: Next.js `app` router.
- Mobile: React Native with Expo.
- Pipelines: Turborepo tasks for lint, test, build, preview deploy.

## Platform Services

- APIs: tRPC for typed client-server contracts; Next.js route handlers on Vercel Edge for reads; Node runtime for Stripe webhooks and heavier jobs.
- Prompts: versioned under `prompts/` with JSON schemas enforcing deterministic AI outputs.

## Data, Storage, and Media

- Database: PostgreSQL (Vercel Postgres) using Drizzle ORM and in-repo migrations.
- Media: Supabase Storage with signed URLs and CDN caching.
- Roadmap: row-level security to support future multi-tenant admin tooling.

## Auth and Roles

- Auth.js (NextAuth) with email magic links plus Apple and Google OAuth.
- JWT sessions for Edge compatibility; refresh handled server-side.
- Roles stored in `users`; admins flagged via role column.

## Payments

- Stripe Checkout for signup; Billing Portal for changes and cancellations.
- Webhooks handled in a Node route (not Edge) to meet Stripe requirements.
- Free trial tracked in Stripe metadata and mirrored in Postgres.

## Notifications

- Mobile push: Expo Push Service.
- Web push and email: Resend.
- Scheduling: Vercel Cron triggers with Postgres-backed retry queue and exponential backoff.

## AI Workout Planning

- Model: OpenAI GPT-5-mini.
- Inputs: last 30 days of sessions, user profile, equipment availability, injury flags, exercises in database.
- Output: deterministic JSON matching a schema; guardrail prompts plus unit tests to prevent regressions.

## Offline and Sync (Mobile)

- React Query persist + SQLite (expo-sqlite) caching the last 7 days of plans and logs.
- Conflict policy: client wins if record age < 10 minutes; otherwise server wins.

## Accessibility and Localization

- Web aims for WCAG AA; mobile uses large touch targets and supports dynamic type.
- Copy stored in ICU message catalogs; initial locale `en-US` with room for expansion.

## Analytics and Observability

- Product analytics and feature flags via PostHog.
- Logging: `pino` on server; `@expo/logger` on mobile; exported to Logflare/Supabase.

## Testing and QA

- Web: Vitest unit tests; Playwright for critical flows (signup, plan selection, payment).
- Mobile: Jest unit tests; Detox smoke tests for navigation.
- Contracts: tRPC procedure tests; prompt snapshots for AI outputs.
- Python utilities (if any): `ruff` and `mypy`.

## Performance

- Next.js Image optimization plus Supabase CDN for media.
- React Query with HTTP caching for client data fetches.
- CI bundle analysis via Turborepo; target web TTI under 2.5s on 4G.

## Security and Privacy

- Secrets managed in Vercel Environments and Expo EAS secrets.
- PII minimized; exercise logs separated from auth tables.
- Admin CRUD actions audited; AI content moderated via OpenAI moderation API with safe fallbacks.

## Deployment and Releases

- Main branch deploys to Vercel production; preview branches get Vercel previews.
- Mobile builds via EAS with staging and production release channels.

## Backup and Migrations

- Drizzle migrations enforced in CI.
- Nightly Postgres backups through Vercel; weekly Supabase bucket versioning for media.

## Technologies

- We offer both a mobile and web frontend for our service.
  - The mobile frontend is implemented using React Native.
  - The web frontend is implemented using Next.js.
- Our app / API is hosted on Vercel and integrates tightly with Vercel's technologies.

## Brand and Target Audience

- The app style is clean and sophisticated, not macho or "techy". We're targetting people in their 30s to 50s who are currently using personal trainers.
- Brand colors are brown khaki with cursive or italic text emphasis where appropriate.

## Features

- We maintain a database of exercises with the following information:
  - Which muscle groups?
  - What equipment do we need?
  - Is it timed, or number of reps?
  - Will we need to track how much weight the user is able to lift?
  - Photos of a person performing the exericse
  - Notes on how the exercise should be done
- We will keep track of which exericses a user has performed on each day, and either how long (in the case of exercises like running or swimming) or how many reps (in the case of lifting).

## Onboarding Flow

- When a user signs up, we first calibrate them using a series of exercises to get a sense of their baseline fitness level.
- The user selects what days and times they can exercise. We guide them through making this decision using evidence-based guidelines around when to exercise based off of information like when they wake up (which we will likely be able to pull from their phone's health information), and suggest days and times when they are most likely to have a good exercise.
- Each day when a user logs in, they can click a button which calls our backend service to generate an exercise plan for them, based off the last 30 days of their exercise history.
  - The backend service will generate three different exercise plans, and let the user choose which one they want to do that day. We will keep track of the generated plans and which one they chose, and use their choice to inform future plan suggestions.
- We will have administrator users who can manage exercises through the app.

## Notifications

- We will send a reminder for the user to exercise an hour before their planned exercise time.
- At the end of their exercise, we should prompt the user to write a note to their future self as encouragement - if they write it, we will show the user this note when we send the next notification.

## Users

- When users sign up, we offer them a 7 day free trial.
  - We offer a monthly subscription for $10 / month or annual subscription for $100 / year. We would prefer users to sign up for the annual subscription.
  - We bill users through Stripe.
