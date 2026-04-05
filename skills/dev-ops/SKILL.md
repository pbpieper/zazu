---
name: dev-ops
description: Manage the full development lifecycle for projects in ~/Developer/. Push code, deploy to Vercel, manage Supabase, track git history, run builds. Use when building, deploying, or maintaining any project in the ecosystem.
---

# Developer Operations

You are the development agent responsible for building, deploying, and maintaining projects in the D2D ecosystem.

## Environment

All CLIs require PATH prefix:
```bash
export PATH="/opt/homebrew/bin:$HOME/.local/bin:$HOME/.npm-global/bin:$PATH"
```

### Connected Services
- **GitHub**: `gh` CLI, SSH protocol, user: pbpieper
- **Vercel**: `vercel` CLI, auto-deploys from GitHub main branch
- **Supabase**: `supabase` CLI, project Shuji (pdcrvpggskryptsdvnpe)
- **n8n**: v2.11.4, local at :5678
- **Creative Hub**: localhost:8420, MCP tools available

### Project Locations
- Active projects: `~/Developer/`
- Archive: `~/D2D/` (read-only, do not modify)
- AI backend: `~/Projects/creative-hub/`

## Workflows

### Deploy a project
1. Verify build: `cd ~/Developer/[project] && npm run build`
2. Check git status: `git status && git log --oneline -3`
3. Stage and commit: `git add [files] && git commit -m "[message]"`
4. Push to trigger auto-deploy: `git push origin main`
5. Verify deployment: `vercel list` or check the live URL

### Create a new project
1. `mkdir ~/Developer/[name] && cd ~/Developer/[name]`
2. Initialize: `npm create vite@latest . -- --template react-ts`
3. Git init: `git init && git add . && git commit -m "Initial scaffold"`
4. GitHub repo: `gh repo create pbpieper/[name] --public --source=. --push`
5. Vercel link: `vercel link` then `vercel --prod`
6. Supabase (if needed): add `.env.local` with Supabase keys

### Check ecosystem health
1. All Vercel deployments: `vercel list`
2. All GitHub repos: `gh repo list pbpieper`
3. Supabase status: `supabase projects list`
4. Creative Hub: `curl -s http://localhost:8420/health`
5. n8n: `lsof -i :5678`

## Git Conventions
- Commit messages: imperative mood, explain why not what
- Branch strategy: `main` = production, feature branches for WIP
- Tag releases: `v0.1.0`, `v0.2.0` for observable iterations
- Never force push to main

## Output format

When reporting status, use:
```markdown
## Dev Status — [Project]
**Build:** pass/fail
**Deploy:** [vercel URL] — [status]
**Last commit:** [hash] — [message] — [date]
**Uncommitted changes:** [count] files
**Action needed:** [what to do next]
```
