> 📄 Generated from [`docs/en/README.md`](https://github.com/NASAHACKATON2026FTHEALTH42U/RUOK/blob/main/docs/en/README.md). Do not edit this page: change the repo file and rebuild the wiki (`scripts/github/build_wiki.py`). 🇪🇸 [Versión en español](Home)

# RUOK — Documentation

> **R U OK? (Are You OK?)** is a health self-assessment tool for astronauts that adapts to its environment: ISS, Moon, Mars… and also hospitals and nursing homes on Earth. It runs **100% locally** (it is the onboard computer), simulates the link with Earth with its real delay and **never treats a status as fine without recent data**.

Challenge: NASA Space Apps Challenge 2026, *Create Health Monitoring Software for Astronauts on Space Missions*.
Presentation: **Sunday 16:00**.

## Index

| Document | Audience | Contents |
|---|---|---|
| [status.md](Status) | Everyone | **Current status**: what is done, real endpoints and stubs, pending P0s and detected inconsistencies |
| [vision-and-scope.md](Vision-and-Scope) | Everyone | Challenge, core idea, differentiators, MVP scope and roadmap |
| [architecture.md](Architecture) | Dev | Stack, folder structure, local-first principle and deployment |
| [backend.md](Backend-Guide) | Back | **Backend guide**: how to start it, current structure, SQLite in WAL mode, injectable clock and how to add endpoints |
| [api-contract.md](Contrato-de-la-API) *(Spanish)* | Front + Back | **Source of truth** for API v0: conventions, endpoints and schemas |
| [data-model.md](Data-Model) | Back, Front B | **SQLite and IndexedDB UML**: tables, indexes, stores and sync flow |
| [auth-and-roles.md](Auth-and-Roles) | All devs | **Local login and roles**: per-view access matrix, JWT, SOS without a session |
| [design/hud-style.md](Estilo-HUD) *(Spanish)* | Front | **HUD style** (ISS, Moon, Mars): tokens, `hud-*` classes, no-scroll mobile rule and per-screen changes. Mockups in `design/mockups/` |
| [control-center-and-devices.md](Control-Center-and-Devices) | All devs | **Control center**, real time (SSE), multi-device (phones) and local network setup |
| [environments.md](Environments) | Back A, Front A | Environment profiles (ISS, Moon, Mars, Earth, Hospital, Geriatrics) |
| [alerts-and-escalation.md](Alerts-and-Escalation) | Back B, Front B | Automatic and manual alerts, escalation ladder and simulated link |
| [offline-and-liveness.md](Offline-and-Liveness) | All devs | No data loss, heartbeat, "R U OK?" check-in and as-of console |
| [behavioral-health.md](Behavioral-Health) | Front B, Back B, Supervisor | Isolation and confinement module |
| [team-and-schedule.md](Team-and-Schedule) | Everyone | Roles, schedule, milestones and working rules |
| [backlog.md](Backlog) *(Spanish)* | Everyone | Backlog prioritized by dependencies, linked to the GitHub Issues |
| [demo-script.md](Demo-Script) | Supervisor + everyone | Demo script and plan B |
| [sources.md](Fuentes) *(Spanish)* | Supervisor | NASA HRP / ESA references and other sources |

## GitHub wiki

The wiki is a **copy** of this folder for reading on GitHub; the source of truth is still `docs/`. It is regenerated with:

```bash
python3 scripts/github/build_wiki.py --publish     # clones the wiki, regenerates the pages and pushes
python3 scripts/github/build_wiki.py --out ./wiki  # only generates the files, for review
```

The wiki is at https://github.com/NASAHACKATON2026FTHEALTH42U/RUOK/wiki (the repo has been public since 15/11; on the Free plan, GitHub does not offer wikis on private repos). Anything edited by hand on the web is lost when it is regenerated.

## Golden rules
0. **Never push directly to `main`.** Everything goes in through a PR with green CI. Read [`LEEME.txt`](https://github.com/NASAHACKATON2026FTHEALTH42U/RUOK/blob/main/LEEME.txt).

1. **The contract rules.** Any API change is made first in [api-contract.md](Contrato-de-la-API) and announced in the team channel.
2. **No data = unknown.** Nothing is shown in green without recent data.
3. **Local-first.** Nothing depends on the internet or the cloud. Devices (phones, tablets) connect to the onboard server over a **local network without internet**.
4. **Feature freeze on Sunday at 11:00.** After that, only bug fixes and polish.

> ⚠️ RUOK is a hackathon prototype and **not a medical device**.
