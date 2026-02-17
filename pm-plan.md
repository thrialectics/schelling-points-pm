# Schelling Points Game - Project Management

## Overview
A multiplayer game where players see a category and submit the answer they think everyone else will pick (the "Schelling Point"). Scoring uses exact match as the primary mechanism, with semantic clustering for partial credit.

**Team size:** 4
**Stack:** React + Express + TypeScript
**Timeline:** Tuesday Feb 17 - Saturday Feb 21 (demo day)

---

## Roles

| Name | Role | Responsibilities |
|------|------|-----------------|
| **Hart** | Systems Integrator | PRD, architecture decisions, Github management, PR reviews |
| **Julianna** | UX, Designer | Wireframes, UI design, user flow, visual polish, demo presentation |
| **Ulysse** | Lead Developer | Technical direction, code review, core backend + frontend architecture, unblocking devs |
| **Marianne** | Fullstack Dev, PM | Task tracking, blockers, integration coordination, demo prep, frontend + backend feature work |

> Roles may overlap on a small team. The key is clear ownership per task.

---

## Product

### MVP vs Nice-to-Have

**MVP (must ship for demo)**
- Category display
- Answer input
- Multiplayer (2+ players in same game)
- Exact match scoring
- Semantic cluster scoring
- Results screen with scores

**Nice-to-Have**
- Multiple rounds in one session
- Leaderboard across rounds
- Animated results reveal
- Player avatars/names
- Category voting
- Spectator mode
- Sound effects

---

## Timeline Overview

| Day | Name | Task Buckets |
|-----|------|-------------|
| **Tuesday** | Foundation & Alignment | PRD finalized, API contract agreed, architecture decisions locked, repos scaffolded |
| **Wednesday** | Core Game Loop | Category display, answer input, scoring logic, results screen, frontend ↔ backend wired, UI |
| **Thursday** | Multiplayer & Clustering | UI continued, Room/lobby system, game state machine |
| **Friday** | Integration & Polish | End-to-end playtesting, bug fixes, edge cases, category bank curated |
| **Saturday** | Deploy & Demo | Deploy to hosting, smoke test, demo script prep, ship it |

---

### Tuesday (Day 1) - Foundation
Everyone aligned on architecture, dev environments running, core scaffolding in place.

**Overall**
- [ ] Finalize PRD (Hart)
- [ ] Agree on data models and API contract (whole team)
- [ ] Set up shared repo with branch strategy (Hart)

**Scaffolding**
- [ ] Determine shared types
- [ ] Scaffold React app with routing (Frontend)
- [ ] Scaffold Express server with project structure (Backend)

```
schelling-points/
  ├─ client/   ← React app (Marianne)
  ├─ server/   ← Express app (Ulysse)
  └─ shared/   ← TypeScript types both sides import (Hart)
```

**Research/Requirements**
- [ ] Design documentation and direction (Julianna)
- [ ] Categories that make for good schelling points (Marianne)

**End-of-day checkpoint:** Both apps run locally, API contract documented, architecture decisions locked.

**Documentation/Definitions**

1. **API Contract / WebSocket Events**
   Shared types. Event names, payload shape, which direction it flows (client → server or server → client).

2. **Data Models**
   Game/Player/Round/Answer. TypeScript types that both sides build against. Naturally connected to shared types documentation.

3. **Scoring Spec**
   Need to answer:
   - How many points for an exact match?
   - How is cluster proximity scored? (threshold-based tiers? linear scale from cosine similarity?)
   - What's the timer duration and what happens on timeout?
   - Is there a minimum number of players?

---

### Wednesday (Day 2) - Core Game Loop
A single player can play through the full game flow (even if multiplayer isn't wired up yet).

- [ ]

**End-of-day checkpoint:**

---

### Thursday (Day 3) - Multiplayer + Semantic Scoring
Multiple players in a game session, semantic clustering working.

- [ ]

**End-of-day checkpoint:**

---

### Friday (Day 4) - Integration + Polish
Feature-complete, playable, stable.

- [ ]

**End-of-day checkpoint:** Demo-ready. Team has played 5+ full games without issues.

---

### Saturday (Day 5) - Demo Day
Confident, smooth, entertaining demo (please the demo gods).

- [ ] Deployed to hosting (Vercel/Railway/Render or similar)
- [ ] Smoke test on deployed version
- [ ] Prepped demo script: intro the game, how to onboard audience
- [ ] Final bug fixes (critical only)
- [ ] Demo

---

## Risk Register

| Risk | Impact | Mitigation |
|------|--------|------------|
| Semantic API adds latency to scoring | Slow results screen | Cache embeddings; compute async; show loading state |
| Clustering quality is poor | Unfair scores, bad UX | Tune similarity threshold; playtest early; fallback to exact-match only |
| Real-time sync bugs | Players see stale states | Keep game state in server; implement polling fallback |
| Team member blocked/unavailable | Tasks stall | Cross-train on critical paths; keep tasks small and mergeable |

---

## Dependencies Map

```
PRD finalized
  └─> API contract agreed
        ├─> Frontend can build against contract (mock data)
        └─> Backend can build endpoints
              └─> Semantic clustering integrated
                    └─> Scoring algorithm complete
                          └─> End-to-end integration
                                └─> Playtesting
                                      └─> Polish + deploy
```
