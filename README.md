# Zazu

Deployment orchestration for the D2D learning tools ecosystem.

## What is Zazu?

Zazu is a Claude Code cowork plugin that provides three agents for managing the full lifecycle of your projects:

| Agent | Role | Trigger |
|-------|------|---------|
| **User Agent** | Simulates real users on deployed apps | "test lingua as a new user" |
| **Dev Agent** | Builds, deploys, and maintains code | "deploy lingua" |
| **CEO Agent** | Holistic status and prioritization | "morning briefing" |

## How It Works

```
CEO Agent (strategy)
  ├── spawns User Agent → friction reports
  ├── spawns Dev Agent → code changes + deploys
  └── tracks iterations: IDEA → PROTOTYPE → ALPHA → BETA → LAUNCH
```

## Skills

- `user-sim` — Run user simulations on any deployed app
- `dev-ops` — Manage deployments, git, builds across all projects
- `ceo-dashboard` — Ecosystem health, priorities, and briefings

## The Ecosystem

Zazu orchestrates these projects:
- **Skit Trainer** (web + mobile) — memorization for performers
- **Lingua** (web) — language learning
- **Nabu** (web + mobile) — flashcard system

Powered by:
- **Supabase** — auth and database
- **Vercel** — deployment
- **n8n** — AI gateway (Creative Hub ↔ cloud APIs)
- **Creative Hub** — local AI generation (M4 Max)

## Getting Started

```
# CEO briefing
"morning briefing"

# Test an app
"simulate a beginner on lingua-opal.vercel.app"

# Deploy changes
"push and deploy lingua"

# Full cycle
"run a full ecosystem check, test all deployed apps, and tell me what to fix first"
```
