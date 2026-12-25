# GitHub Tracker — SaaS Roadmap

> **Status:** Planning phase. Current tracker is single-user, file-based.
> This document outlines the path to a multi-user SaaS platform where anyone can log in with GitHub and track stats across all their repositories.

---

## What exists today

- Single GitHub user hardcoded (`KanishJebaMathewM`)
- Tracks followers, following, forks, and stars for up to two repos (`Truxify` + `DSA_Studio`)
- Data stored as JSON files committed to the repo
- Runs every 15 minutes via GitHub Actions cron
- Dashboard served via GitHub Pages (static)

---

## Vision

A web platform where any GitHub user can:
1. Sign in with their GitHub account (OAuth)
2. See all their repositories auto-detected
3. Pick which repos to track (or track all)
4. Get a live dashboard showing stars, forks, followers, unfollow/unstar events — per repo and in aggregate
5. All data private to that user, stored in a database

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend                              │
│   Next.js / React — Auth UI, Dashboard, Repo selector       │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                      Auth Layer                              │
│   GitHub OAuth App → exchange code for user access token     │
│   Store encrypted OAuth token in Supabase (users table)      │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                   Backend / Job Runner                       │
│   Supabase Edge Functions (or lightweight Node/Python API)   │
│   Scheduled cron: iterate users → fetch GitHub API → store  │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                      Supabase DB                             │
│   users, tracked_repos, snapshots, stargazers,               │
│   forkers, followers, events (unfollows, unstars, unforks)   │
└─────────────────────────────────────────────────────────────┘
```

---

## Database Schema (Supabase / PostgreSQL)

```sql
-- GitHub users who have signed in
create table users (
  id            uuid primary key default gen_random_uuid(),
  github_id     bigint unique not null,
  username      text not null,
  avatar_url    text,
  oauth_token   text,          -- encrypted at rest
  token_scope   text,          -- scopes granted
  created_at    timestamptz default now(),
  last_seen_at  timestamptz default now()
);

-- Repos each user has chosen to track
create table tracked_repos (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid references users(id) on delete cascade,
  repo_full_name text not null,          -- e.g. "KanishJebaMathewM/DSA_Studio"
  enabled       boolean default true,
  added_at      timestamptz default now(),
  unique(user_id, repo_full_name)
);

-- Periodic snapshots per repo
create table snapshots (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid references users(id) on delete cascade,
  repo_id       uuid references tracked_repos(id) on delete cascade,
  recorded_at   timestamptz default now(),
  stars_count   int,
  forks_count   int,
  followers_count int           -- for user-level snapshots
);

-- Individual stargazers per repo (current state)
create table stargazers (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid references users(id) on delete cascade,
  repo_id       uuid references tracked_repos(id) on delete cascade,
  github_username text not null,
  avatar_url    text,
  first_seen_at timestamptz default now(),
  last_seen_at  timestamptz default now(),
  unique(repo_id, github_username)
);

-- Individual forkers per repo (current state)
create table forkers (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid references users(id) on delete cascade,
  repo_id       uuid references tracked_repos(id) on delete cascade,
  github_username text not null,
  avatar_url    text,
  forked_at     timestamptz,
  removed_at    timestamptz,          -- null = still forked
  unique(repo_id, github_username)
);

-- GitHub followers of the user (current state)
create table followers (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid references users(id) on delete cascade,
  github_username text not null,
  avatar_url    text,
  first_seen_at timestamptz default now(),
  unfollowed_at timestamptz,          -- null = still following
  unique(user_id, github_username)
);

-- Append-only event log (unfollows, unstars, unforks)
create table events (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid references users(id) on delete cascade,
  repo_id       uuid references tracked_repos(id),  -- null for follower events
  event_type    text not null,   -- 'unfollow' | 'unstar' | 'unfork' | 'new_star' | 'new_fork' | 'new_follower'
  github_username text,
  avatar_url    text,
  occurred_at   timestamptz default now()
);
```

---

## Implementation Phases

### Phase 1 — Auth + repo discovery
- Set up a GitHub OAuth App
- Build login flow: user hits "Login with GitHub" → redirect → callback → store token in Supabase `users`
- After login, call `GET /user/repos` to fetch all their repos
- Let user toggle which repos to track → stored in `tracked_repos`

### Phase 2 — Scheduled data collection
- Supabase Edge Function (or cron job) runs every 15 minutes
- For each active user, fetch followers and iterate their `tracked_repos`
- For each repo: fetch stargazers + forkers via GitHub API (using their OAuth token)
- Diff against last snapshot → detect new stars, unfollows, unforks, etc.
- Write to `snapshots`, `stargazers`, `forkers`, `followers`, `events`

### Phase 3 — Dashboard
- React/Next.js frontend with Supabase auth
- Per-repo view: star chart over time, fork list, unstar history
- User-level view: followers, unfollowers, who doesn't follow back
- Real-time updates via Supabase Realtime subscriptions

### Phase 4 — Notifications (optional)
- Email or webhook alert when someone unfollows / unstars / removes a fork
- Supabase triggers → Edge Function → send email (Resend) or Discord webhook

---

## Key decisions to make before building

| Decision | Options | Notes |
|---|---|---|
| Frontend framework | Next.js, Remix, SvelteKit | Next.js fits well with Supabase auth helpers |
| Job runner | Supabase Edge Functions, Railway cron, Fly.io | Edge Functions cheapest to start |
| OAuth token storage | Supabase Vault (encrypted), env-level encryption | Never store plaintext tokens |
| Rate limit strategy | Per-user token = 5000 req/hr each; batch jobs with delays | Monitor `X-RateLimit-Remaining` header |
| Multi-tenancy isolation | Row-level security (RLS) on all tables | Supabase RLS handles this cleanly |

---

## GitHub API rate limits (reference)

| Auth type | Limit |
|---|---|
| Unauthenticated | 60 requests / hour |
| OAuth user token | 5,000 requests / hour |
| GitHub App installation token | 15,000 requests / hour (scales with users) |

For large scale (1000+ users), a **GitHub App** (instead of OAuth App) is the right move — higher limits and no need to store per-user tokens long-term.

---

## Tech stack recommendation

| Layer | Choice | Why |
|---|---|---|
| Frontend | Next.js (App Router) | Supabase auth helpers, SSR, easy deploy |
| Auth | GitHub OAuth via Supabase Auth | Built-in, handles token refresh |
| Database | Supabase (PostgreSQL) | RLS, Realtime, Edge Functions all in one |
| Job scheduler | Supabase Edge Functions + pg_cron | No extra infra |
| Notifications | Resend (email) | Simple API, generous free tier |
| Hosting | Vercel (frontend) + Supabase (backend) | Both have free tiers |

---

## Migration path from current tracker

The current `data/*.json` files map directly to the new DB:
- `followers.json` → `followers` table
- `forks.json` / `forks_dsa.json` → `forkers` table
- `stars.json` / `stars_dsa.json` → `stargazers` table
- `unfollowers.json`, `unstars.json`, `unforks.json` → `events` table
- `snapshot.json` → `snapshots` table

A one-time migration script can seed the database from the existing JSON files so no historical data is lost.

---

*Created: December 2026 — ready to implement when decided.*
