# Product Requirements Document (PRD) — B2C

## RepAI — AI Personal Trainer for Consumers

| Field | Value |
|---|---|
| **Document version** | 1.0 |
| **Status** | Draft |
| **Last updated** | 2026-06-28 |
| **Product type** | B2C mobile subscription app |
| **Platform** | iOS, Android, PWA (web onboarding) |
| **Companion docs** | [B2C UI/UX](./B2C-UI-UX-SPECIFICATION.md) · [B2C AI Prompts](./B2C-AI-PROMPT-LIBRARY.md) · [B2C GTM](./B2C-GTM-PLAYBOOK.md) · [B2C Technical Addendum](./B2C-TECHNICAL-ADDENDUM.md) · [B2B PRD](./PRD-B2B-Gym-AI-Platform.md) |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [B2B vs B2C — Strategic Shift](#2-b2b-vs-b2c--strategic-shift)
3. [Vision, Mission & Goals](#3-vision-mission--goals)
4. [Target Market & Personas](#4-target-market--personas)
5. [Product Positioning & Wedge](#5-product-positioning--wedge)
6. [User Journeys](#6-user-journeys)
7. [Functional Requirements](#7-functional-requirements)
8. [AI Coach Requirements](#8-ai-coach-requirements)
9. [Monetization & Paywall](#9-monetization--paywall)
10. [Retention & Engagement](#10-retention--engagement)
11. [Non-Functional Requirements](#11-non-functional-requirements)
12. [Technical Overview](#12-technical-overview)
13. [Content & Licensing](#13-content--licensing)
14. [Analytics & KPIs](#14-analytics--kpis)
15. [Release Roadmap](#15-release-roadmap)
16. [Risks & Mitigations](#16-risks--mitigations)
17. [Out of Scope](#17-out-of-scope)
18. [Appendices](#18-appendices)

---

## 1. Executive Summary

**RepAI** is a consumer mobile app that acts as an AI personal trainer. Users complete a 2-minute onboarding, receive a personalized multi-week training plan built from a verified exercise catalog, and follow daily workouts with GIF demos, set logging, and adaptive adjustments based on performance.

Unlike the B2B GymOS platform (trainer-in-the-loop, white-label), RepAI is **AI-first and autonomous** — the user talks to their coach, the coach builds and adapts the plan, and the user executes on their phone.

**Primary value proposition:**

> *"Tell us your goal and what equipment you have. Get a real workout plan — not a generic PDF — that adapts as you progress."*

**Launch wedge:** Home / gym workouts with **dumbbells + bodyweight** for busy adults (25–45) who want structure without hiring a PT.

---

## 2. B2B vs B2C — Strategic Shift

| Dimension | GymOS (B2B) | RepAI (B2C) |
|---|---|---|
| Buyer | Gym owner | Individual consumer |
| User | Trainer + member | Solo user |
| AI role | Copilot for trainers | Primary coach |
| AI approval | Trainer approves | User can override; no gatekeeper |
| Branding | White-label per gym | Single consumer brand |
| Monetization | B2B SaaS ($149–349/mo per gym) | Consumer subscription ($9.99–14.99/mo) |
| Distribution | Sales calls, pilots | App Store, TikTok, SEO, influencers |
| Onboarding | Gym imports members | Self-serve funnel + paywall |
| Retention driver | Trainer relationship | Streaks, progress, AI adaptation |
| Multi-tenancy | Required | Not required |
| Key metric | Gym retention / WATM | D7/D30 retention, LTV/CAC |

**Shared asset:** Both products use the same exercise catalog, AI validation pipeline, and workout engine. B2C is a thinner, mobile-first layer on shared infrastructure.

---

## 3. Vision, Mission & Goals

### 3.1 Vision

Make expert-level training accessible to anyone with a phone — personalized, adaptive, and affordable.

### 3.2 Mission

Replace guesswork at the gym with an AI coach that knows your goals, equipment, schedule, and progress.

### 3.3 Year 1 Goals

| Goal | Target |
|---|---|
| Downloads | 50,000 |
| Paid subscribers | 2,500 (5% conversion) |
| MRR | $30,000 ($12 ARPU) |
| D1 retention | ≥ 45% |
| D7 retention | ≥ 25% |
| D30 retention | ≥ 12% |
| App Store rating | ≥ 4.5 |
| CAC (blended) | ≤ $15 |
| LTV:CAC | ≥ 3:1 |

---

## 4. Target Market & Personas

### 4.1 Primary ICP

- Age 25–45
- Exercises 1–4x per week
- Has gym membership OR home dumbbells
- Wants structure, not another "30-day challenge" PDF
- Willing to pay $10–15/mo for convenience
- English-speaking markets first (US, UK, AU, CA)

### 4.2 Personas

#### Persona 1: Maya — Gym Member, Lost

| | |
|---|---|
| Age | 29 |
| Situation | Pays for gym, goes 2x/week, does cardio + random machines |
| Goal | Tone up, build confidence with weights |
| Pain | Overwhelmed by equipment; embarrassed to ask |
| Quote | "I just want someone to tell me what to do." |

#### Persona 2: James — Home Workout, Time-Poor

| | |
|---|---|
| Age | 38 |
| Situation | Works from home, owns dumbbells, 30 min/day max |
| Goal | Stay fit, avoid dad bod |
| Pain | YouTube workouts are random; no progression |
| Quote | "I need something that fits my schedule." |

#### Persona 3: Priya — Returning After Break

| | |
|---|---|
| Age | 34 |
| Situation | Used to lift in college; 5-year gap |
| Goal | Get back to strength safely |
| Pain | Doesn't know where to restart; fears injury |
| Quote | "I know how to work out, I just need a plan." |

#### Persona 4: Alex — Plateaued Lifter

| | |
|---|---|
| Age | 27 |
| Situation | Lifts 4x/week, same routine 6 months |
| Goal | Break plateau, optimize split |
| Pain | Generic apps too basic; programming books too complex |
| Quote | "Adjust my volume and exercises intelligently." |

---

## 5. Product Positioning & Wedge

### 5.1 Category

AI Fitness Coach / Smart Workout Planner (not a generic exercise library, not a social network).

### 5.2 Positioning Statement

For **busy adults** who want to train effectively at **home or the gym**, RepAI is an **AI personal trainer** that builds and adapts your workout plan from a library of 1,300+ verified exercises — unlike static PDFs or generic apps that don't learn from your progress.

### 5.3 Launch Wedge (v1)

**"AI dumbbell + bodyweight coach for busy people"**

Why this wedge:
- 325 bodyweight + 294 dumbbell exercises in catalog (covers 47% of dataset)
- No barbell/squat rack required → larger addressable market
- Clear marketing angle: "30-minute home workouts"
- Lower injury complexity than advanced barbell programming

### 5.4 Expansion Wedges (post-PMF)

| Phase | Wedge |
|---|---|
| v1.1 | Full gym mode (barbell, cables, machines) |
| v1.2 | Women strength / glute focus |
| v2 | Running + strength hybrid |
| v2 | Beginner 0-to-1 ("never lifted") |

### 5.5 Competitive Differentiation

| Competitor | Weakness | RepAI angle |
|---|---|---|
| Fitbod | Black-box AI; expensive ($15.99/mo) | Transparent AI chat + explain why |
| Freeletics | HIIT-only; bodyweight | Strength/hypertrophy + equipment flex |
| Strong / Hevy | Logging only; no coaching | AI builds the plan, not just tracks |
| ChatGPT | Hallucinates exercises; unsafe | Catalog-bound, validated output |
| YouTube | No progression, no tracking | Structured multi-week plans |

---

## 6. User Journeys

### 6.1 First-Time User (FTUE)

```text
Download → Splash → Onboarding (6 screens) → AI generates plan (8s)
→ "Your plan is ready" → Paywall (7-day trial) → Home (Day 1 workout)
→ Complete workout → Celebration → Streak starts
```

### 6.2 Daily Active User

```text
Push notification ("Leg day is ready") → Home → Start workout
→ Log sets → Complete → AI weekly check-in (Sunday) → Plan adjusts
```

### 6.3 Churned User Return

```text
Day 10 inactive → Push ("We miss you — 20-min comeback workout ready")
→ Open app → Simplified workout → Re-engagement streak
```

### 6.4 Upgrade Journey (Free → Paid)

```text
Free: 3 workouts → Hit limit → Paywall → Start trial → Convert at day 7
```

---

## 7. Functional Requirements

Priority: **P0** MVP, **P1** v1, **P2** v2+

### 7.1 Onboarding

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| ONB-001 | 6-screen onboarding flow | P0 | Completable in < 2 min |
| ONB-002 | Goal selection | P0 | fat_loss, muscle_gain, strength, general, endurance |
| ONB-003 | Experience level | P0 | beginner, intermediate, advanced |
| ONB-004 | Days per week (2–6) | P0 | Drives program split |
| ONB-005 | Session duration (20/30/45/60 min) | P0 | Drives exercise count |
| ONB-006 | Equipment multi-select | P0 | bodyweight, dumbbell, barbell, gym_full, etc. |
| ONB-007 | Injury / avoid areas | P0 | Multi-select + free text |
| ONB-008 | Age + sex (optional, for norms) | P1 | Improves AI recommendations |
| ONB-009 | Apple Health / Google Fit connect | P1 | Steps, active calories (optional) |
| ONB-010 | Generate plan on completion | P0 | AI plan ready ≤ 10s |

### 7.2 Home & Navigation

| ID | Requirement | Priority |
|---|---|---|
| HOME-001 | Today's workout card (primary CTA) | P0 |
| HOME-002 | Week view (completed / upcoming / rest) | P0 |
| HOME-003 | Current program name + week progress | P0 |
| HOME-004 | Streak counter | P0 |
| HOME-005 | Quick AI chat entry point | P1 |
| NAV-001 | Bottom tabs: Home, Program, Progress, Coach, Profile | P0 |

### 7.3 Workout Execution

| ID | Requirement | Priority |
|---|---|---|
| WRK-001 | Workout preview before start | P0 |
| WRK-002 | Exercise player with GIF loop | P0 |
| WRK-003 | Step-by-step instructions | P0 |
| WRK-004 | Set logging (reps, weight, RPE) | P0 |
| WRK-005 | Rest timer with skip/extend | P0 |
| WRK-006 | Superset support | P1 |
| WRK-007 | Swap exercise mid-workout | P1 |
| WRK-008 | PR detection + celebration | P1 |
| WRK-009 | Workout summary (volume, duration, PRs) | P0 |
| WRK-010 | "Too hard" / "Too easy" feedback | P1 |
| WRK-011 | Offline mode (cached workout) | P2 |
| WRK-012 | Apple Watch companion (timer + HR) | P2 |

### 7.4 Program View

| ID | Requirement | Priority |
|---|---|---|
| PRG-001 | Multi-week calendar view | P0 |
| PRG-002 | Tap day → workout detail | P0 |
| PRG-003 | See full exercise list per day | P0 |
| PRG-004 | Program phase indicator (Week 1 of 4) | P0 |
| PRG-005 | Regenerate program (with confirmation) | P1 |

### 7.5 AI Coach (Chat)

| ID | Requirement | Priority |
|---|---|---|
| AI-001 | Chat interface with coach persona | P0 |
| AI-002 | "Build my workout for today" | P0 |
| AI-003 | "Make it easier/harder" | P0 |
| AI-004 | "Swap this exercise" | P0 |
| AI-005 | "Why am I doing this?" explain mode | P1 |
| AI-006 | Weekly check-in conversation | P1 |
| AI-007 | Voice input | P2 |
| AI-008 | Proactive suggestions on home screen | P1 |

### 7.6 Progress & Motivation

| ID | Requirement | Priority |
|---|---|---|
| PRG-001 | Workout history calendar | P0 |
| PRG-002 | Total workouts, streak, volume trends | P0 |
| PRG-003 | Per-exercise PR history | P1 |
| PRG-004 | Body measurements log | P1 |
| PRG-005 | Progress photos (private) | P2 |
| PRG-006 | Weekly summary push + in-app card | P1 |
| PRG-007 | Achievements / badges | P1 |
| PRG-008 | Share workout summary (image card) | P1 |

### 7.7 Exercise Library

| ID | Requirement | Priority |
|---|---|---|
| EX-001 | Browse 1,300+ exercises | P0 |
| EX-002 | Filter by muscle, equipment | P0 |
| EX-003 | Exercise detail with GIF + steps | P0 |
| EX-004 | Favorites | P1 |
| EX-005 | "Add to custom workout" | P2 |

### 7.8 Profile & Settings

| ID | Requirement | Priority |
|---|---|---|
| SET-001 | Edit goals, equipment, injuries | P0 |
| SET-002 | Weight unit (kg/lb) | P0 |
| SET-003 | Notification preferences | P0 |
| SET-004 | Subscription management | P0 |
| SET-005 | Delete account (GDPR) | P0 |
| SET-006 | Export my data | P1 |

### 7.9 Paywall & Subscription

| ID | Requirement | Priority |
|---|---|---|
| PAY-001 | 7-day free trial | P0 |
| PAY-002 | Monthly + annual plans | P0 |
| PAY-003 | RevenueCat / StoreKit integration | P0 |
| PAY-004 | Free tier: 3 workouts + browse library | P0 |
| PAY-005 | Restore purchases | P0 |
| PAY-006 | Trial reminder notification (day 5) | P1 |

---

## 8. AI Coach Requirements

### 8.1 B2C AI Differences from B2B

| Aspect | B2B (GymOS) | B2C (RepAI) |
|---|---|---|
| Approval | Trainer must approve | Auto-applied to user's plan |
| Persona | Professional assistant | Friendly coach ("Coach Rep") |
| Tone | Clinical, efficient | Motivating, concise |
| Autonomy | Suggests only | Decides and adapts |
| Context | Per-gym equipment | Per-user equipment profile |
| Frequency | On-demand by trainer | Proactive weekly + on-demand |

### 8.2 AI Coach Persona — "Coach Rep"

- Knowledgeable but not preachy
- Uses "you" and first name
- Celebrates wins; reframes misses without guilt
- Never shames; never medical advice
- Short messages (2–4 sentences in chat)
- Emoji sparingly (💪, 🔥 max 1 per message)

### 8.3 Core AI Flows

1. **Onboarding plan generation** — Full multi-week program from intake
2. **Daily workout resolution** — Which workout is "today" based on schedule + skips
3. **Post-workout adaptation** — Adjust next session based on RPE and completion
4. **Weekly check-in** — Sunday chat: "How did the week go?" → adjust next week
5. **Chat commands** — Swap, easier, harder, explain, skip day
6. **Re-engagement** — Simplified comeback workout after 7+ days inactive

### 8.4 Safety (same as B2B)

- Catalog-bound exercise IDs only
- Contraindication filtering from injury profile
- "Not medical advice" disclaimer in onboarding + settings
- Escalation: "If you're in pain, please see a healthcare provider"

---

## 9. Monetization & Paywall

### 9.1 Pricing

| Plan | Price | Notes |
|---|---|---|
| Free | $0 | 3 workouts, exercise browse, no AI chat |
| Monthly | $12.99/mo | 7-day trial |
| Annual | $79.99/yr ($6.67/mo) | "Save 48%" badge |
| Launch promo | $9.99/mo first 3 months | Influencer codes |

### 9.2 Paywall Placement

- After onboarding plan preview (user sees their plan, then paywall to start)
- After 3 free workouts (hard gate)
- AI chat requires premium (soft gate with 1 free message)

### 9.3 Free Tier (acquisition hook)

- Complete onboarding + see generated plan
- 3 full workout sessions with logging
- Exercise library browse (read-only)
- No weekly adaptation or chat

### 9.4 Conversion Tactics

- Show plan preview before paywall (sunk cost)
- Annual plan highlighted as default
- Social proof on paywall ("Join 10,000+ people training smarter")
- Trial reminder day 5; conversion nudge day 7

---

## 10. Retention & Engagement

### 10.1 Retention Mechanics

| Mechanic | Implementation | Priority |
|---|---|---|
| Streaks | Consecutive workout days | P0 |
| Push notifications | Workout reminder, streak risk | P0 |
| Weekly AI check-in | Sunday adaptive conversation | P1 |
| Progress visibility | Volume charts, PR highlights | P0 |
| Achievements | First workout, 7-day streak, 50 workouts | P1 |
| Comeback workouts | Auto-generated after 7d inactive | P1 |

### 10.2 Notification Strategy

| Notification | Timing | Copy example |
|---|---|---|
| Workout reminder | User-selected (default 7am) | "Leg day is ready — 45 min" |
| Streak at risk | 8pm if no workout | "Don't break your 5-day streak 🔥" |
| Weekly summary | Sunday 10am | "You crushed 3 workouts this week" |
| Trial ending | Day 5 of trial | "2 days left on your free trial" |
| Comeback | Day 7 inactive | "20-min comeback workout ready" |

### 10.3 Habit Loop

```text
Cue (push notification)
→ Routine (open app → start workout → log sets)
→ Reward (PR celebration, streak +1, weekly summary)
→ Investment (progress history, personalized plan)
```

---

## 11. Non-Functional Requirements

| Metric | Target |
|---|---|
| App cold start | ≤ 2.5s |
| Onboarding → plan ready | ≤ 10s |
| AI chat response | ≤ 5s P95 |
| Offline workout | P2 — cache today's workout |
| Crash-free rate | ≥ 99.5% |
| App Store rating | ≥ 4.5 |
| Accessibility | VoiceOver support on workout player |

---

## 12. Technical Overview

B2C shares the exercise catalog and AI validation engine with B2B. See [B2C Technical Addendum](./B2C-TECHNICAL-ADDENDUM.md) for consumer-specific schema and APIs.

**Simplified stack:**
- React Native (Expo) mobile app
- Fastify API (shared with B2B or standalone v1)
- PostgreSQL (user-centric, no org multi-tenancy)
- RevenueCat for subscriptions
- Firebase for push notifications
- Same pgvector + LLM pipeline for AI

---

## 13. Content & Licensing

| Phase | Content | License |
|---|---|---|
| Prototype | `data/exercises.json` + GIFs | Educational only — demos, TestFlight |
| Launch | Licensed API or owned media | Commercial |
| Ongoing | User-generated (progress photos) | User-owned |

**Action before App Store launch:** Replace all exercise media with commercially licensed content.

---

## 14. Analytics & KPIs

### 14.1 North Star

**Weekly Active Trainers (WAT)** — users who complete ≥ 1 workout per week.

### 14.2 Funnel Metrics

| Stage | Event | Target |
|---|---|---|
| Install → Onboarding start | `onboarding_started` | 80% |
| Onboarding → Plan generated | `plan_generated` | 70% |
| Plan → Paywall view | `paywall_viewed` | 90% |
| Paywall → Trial start | `trial_started` | 25% |
| Trial → Paid | `subscription_converted` | 45% |
| D1 retention | `app_opened_d1` | 45% |
| D7 retention | `workout_completed_d7` | 25% |
| D30 retention | `workout_completed_d30` | 12% |

### 14.3 Engagement Metrics

- Workouts per user per week
- Streak length distribution
- AI chat messages per user
- "Too hard / too easy" feedback rate
- Program completion rate (finish 4-week block)

---

## 15. Release Roadmap

### Phase 0 — Prototype (Weeks 1–4)

- Onboarding → AI plan → workout player
- 3 free workouts, no paywall
- TestFlight with 50 beta users

### Phase 1 — MVP Launch (Weeks 5–10)

- Paywall + RevenueCat
- Streaks + push notifications
- App Store + Play Store submission
- Home dumbbell + bodyweight wedge only

### Phase 2 — Retention (Weeks 11–16)

- AI weekly check-in
- Progress charts + PRs
- Achievements
- "Too hard/easy" adaptation
- Full gym equipment mode

### Phase 3 — Growth (Weeks 17–24)

- Share cards (social)
- Referral program
- Influencer landing pages
- ASO optimization
- Android + iOS feature parity

### Phase 4 — Expand (Month 7+)

- Apple Watch
- Apple Health sync
- Niche program packs (glutes, beginner, etc.)
- Localization (TR, ES)

---

## 16. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| High CAC kills unit economics | Organic-first (TikTok, SEO); wedge niche |
| Low D30 retention (fitness app norm ~8%) | Streaks, weekly AI check-in, comeback flows |
| AI trust / safety | Catalog-bound; disclaimers; explain mode |
| Exercise media licensing | Budget for licensed content before launch |
| App Store rejection (health claims) | No medical claims; clear disclaimers |
| Crowded market | Sharp wedge + transparent AI differentiation |

---

## 17. Out of Scope (v1)

- Social feed / friends
- Live classes
- Nutrition / meal planning
- Wearable real-time coaching
- Physical therapist mode
- Marketplace for human coaches
- B2B gym features

---

## 18. Appendices

### Appendix A: Onboarding Screen Copy

| Screen | Headline | Subtext |
|---|---|---|
| 1 | What's your main goal? | We'll build your plan around it |
| 2 | How experienced are you? | No judgment — be honest |
| 3 | How many days can you train? | We'll match your schedule |
| 4 | How long per session? | 20 to 60 minutes |
| 5 | What equipment do you have? | Select all that apply |
| 6 | Any injuries or areas to avoid? | We'll keep you safe |
| 7 | Building your plan... | AI coach is personalizing your program |

### Appendix B: User Stories

**US-B2C-001:** As a beginner, I want a plan built for my dumbbells at home so I stop wasting time wondering what to do.

**US-B2C-002:** As a busy parent, I want 30-minute workouts that fit my schedule so I can stay consistent.

**US-B2C-003:** As a returning lifter, I want the app to progress my weights so I don't plateau.

**US-B2C-004:** As a user, I want to tell the AI "that was too hard" so tomorrow's workout adjusts.

### Appendix C: Related Documents

| Document | Purpose |
|---|---|
| [B2C-UI-UX-SPECIFICATION.md](./B2C-UI-UX-SPECIFICATION.md) | All consumer screens |
| [B2C-AI-PROMPT-LIBRARY.md](./B2C-AI-PROMPT-LIBRARY.md) | Consumer AI prompts |
| [B2C-GTM-PLAYBOOK.md](./B2C-GTM-PLAYBOOK.md) | Launch, ASO, TikTok, influencers |
| [B2C-TECHNICAL-ADDENDUM.md](./B2C-TECHNICAL-ADDENDUM.md) | Consumer API + schema |
| [PRD-B2B-Gym-AI-Platform.md](./PRD-B2B-Gym-AI-Platform.md) | B2B sibling product |

---

*End of B2C PRD*
