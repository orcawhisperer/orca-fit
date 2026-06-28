# GymOS / RepAI Documentation

Product documentation for two related fitness platforms built on the shared exercise dataset:

- **GymOS** — B2B white-label gym platform (sell to gyms)
- **RepAI** — B2C AI personal trainer app (sell to consumers)

---

## B2B — GymOS (Gyms)

| Document | Description | Audience |
|---|---|---|
| [PRD-B2B-Gym-AI-Platform.md](./PRD-B2B-Gym-AI-Platform.md) | Master B2B product requirements | Product, Engineering, Leadership |
| [TECHNICAL-SPECIFICATION.md](./TECHNICAL-SPECIFICATION.md) | Database schema, REST API, services, deployment | Engineering |
| [UI-UX-SPECIFICATION.md](./UI-UX-SPECIFICATION.md) | Trainer web, owner dashboard, member app screens | Design, Engineering |
| [AI-PROMPT-LIBRARY.md](./AI-PROMPT-LIBRARY.md) | B2B AI prompts (trainer copilot, catalog-bound) | Engineering, AI/ML |
| [SALES-PLAYBOOK.md](./SALES-PLAYBOOK.md) | Sales deck, demo script, gym outreach | Sales, Founders |

**B2B reading order:** PRD → Sales Playbook → Technical Spec → UI/UX

---

## B2C — RepAI (Consumers)

| Document | Description | Audience |
|---|---|---|
| [B2C-PRD.md](./B2C-PRD.md) | Master B2C product requirements — positioning, features, monetization | Product, Engineering, Leadership |
| [B2C-TECHNICAL-ADDENDUM.md](./B2C-TECHNICAL-ADDENDUM.md) | Consumer schema, API, subscriptions, mobile architecture | Engineering |
| [B2C-UI-UX-SPECIFICATION.md](./B2C-UI-UX-SPECIFICATION.md) | Onboarding, workout player, coach chat, paywall screens | Design, Engineering |
| [B2C-AI-PROMPT-LIBRARY.md](./B2C-AI-PROMPT-LIBRARY.md) | Coach Rep persona, chat, adaptation, comeback prompts | Engineering, AI/ML |
| [B2C-GTM-PLAYBOOK.md](./B2C-GTM-PLAYBOOK.md) | ASO, TikTok, influencers, launch timeline, paid acquisition | Marketing, Founders |

**B2C reading order:** B2C PRD → GTM Playbook → UI/UX → Technical Addendum → AI Prompts

---

## B2B vs B2C at a Glance

| | GymOS (B2B) | RepAI (B2C) |
|---|---|---|
| **Buyer** | Gym owner | Individual consumer |
| **Price** | $149–349/mo per gym | $12.99/mo per user |
| **AI role** | Trainer copilot (human approves) | Primary coach (auto-applies) |
| **Distribution** | Sales calls, pilots | App Store, TikTok, SEO |
| **Key metric** | Weekly Active Training Members | D7/D30 retention, LTV/CAC |
| **Launch wedge** | PT-heavy boutique gyms | Home dumbbell + bodyweight |

**Shared infrastructure:** Exercise catalog (`data/exercises.json`), AI validation pipeline, workout engine, media assets.

---

## Related Repository Assets

| Asset | Path | Use |
|---|---|---|
| Exercise dataset | `data/exercises.json` | 1,324 exercises — prototype seed |
| Exercise browser | `index.html` | UX reference for exercise library |
| Developer setup | `setup.html` | DB import and API integration guide |

---

## Document Status

| Document | Version | Status |
|---|---|---|
| B2B PRD | 1.0 | Draft |
| B2B Technical Specification | 1.0 | Draft |
| B2B UI/UX Specification | 1.0 | Draft |
| B2B AI Prompt Library | 1.0 | Draft |
| B2B Sales Playbook | 1.0 | Draft |
| B2C PRD | 1.0 | Draft |
| B2C Technical Addendum | 1.0 | Draft |
| B2C UI/UX Specification | 1.0 | Draft |
| B2C AI Prompt Library | 1.0 | Draft |
| B2C GTM Playbook | 1.0 | Draft |

---

## Licensing Note

Exercise media in this repository is **educational/non-commercial only**. Both B2B and B2C commercial launches require licensed or owned exercise content. See PRD sections on content strategy.
