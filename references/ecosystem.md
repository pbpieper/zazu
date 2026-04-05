# D2D Ecosystem Reference

## Project Inventory

### Active (in ~/Developer/)
| Project | Stack | Stage | URL |
|---------|-------|-------|-----|
| lingua | Vite + React 19 + TS | ALPHA | lingua-opal.vercel.app |
| skit-trainer-app | Expo + React Native | PROTOTYPE | — |
| nabu-app | Expo + React Native | PROTOTYPE | — |
| zazu | Cowork plugin | IDEA | — |

### Deployed (in ~/D2D/, migrate when active)
| Project | Stack | Stage | URL |
|---------|-------|-------|-----|
| skit-trainer | Vite + React 19 | ALPHA | skit-trainer.vercel.app |
| nabu-cards | Next.js | ALPHA | nabu-cards.vercel.app |

### Archive (in ~/D2D/, do not modify)
| Project | Notes |
|---------|-------|
| nabu | Earlier version, superseded by nabu-cards |
| nabu-flashcards | Earlier version, superseded by nabu-cards |
| app | Next.js app, unclear purpose |
| reading-prep | Standalone tool, could be integrated into Lingua |
| sentence-creator | Standalone tool, could be integrated into Lingua |
| vocab-lifecycle | Standalone tool, could be integrated into Lingua |
| word-lens | Local only, no GitHub |
| lingua-copilot | Chrome extension for Lingua |
| languageapp_v4 | Private, legacy predecessor |

## Shared Services

| Service | URL | Purpose |
|---------|-----|---------|
| Supabase (Shuji) | pdcrvpggskryptsdvnpe.supabase.co | Auth + database for all apps |
| Supabase (Adler) | ipmwjtpxvfqxdvqpysxp.supabase.co | Legacy, purpose TBD |
| Creative Hub | localhost:8420 | Local AI (image, TTS, music, video, LLM) |
| n8n | localhost:5678 | AI gateway bridge (not yet active) |
| Vercel | vercel.com | Frontend deployment |
| GitHub | github.com/pbpieper | Source control |

## Key Files

- Infrastructure map: ~/Developer/infrastructure_map.md
- n8n architecture: ~/Developer/n8n_ai_bridge_architecture.md
- This reference: ~/Developer/zazu/references/ecosystem.md
