# Product Requirements Document (PRD)

## GymOS — AI-Powered B2B Gym Training Platform

| Field | Value |
|---|---|
| **Document version** | 1.0 |
| **Status** | Draft |
| **Last updated** | 2026-06-28 |
| **Product type** | B2B SaaS (white-label gym platform) |
| **Related docs** | [Technical Spec](./TECHNICAL-SPECIFICATION.md) · [UI/UX Spec](./UI-UX-SPECIFICATION.md) · [AI Prompts](./AI-PROMPT-LIBRARY.md) · [Sales Playbook](./SALES-PLAYBOOK.md) · [Doc Index](./README.md) |
| **Primary market** | Gyms, fitness studios, personal training businesses |
| **Secondary market** | Members (end users via gym-branded app) |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Vision, Mission & Goals](#2-vision-mission--goals)
3. [Problem Statement](#3-problem-statement)
4. [Target Market & Personas](#4-target-market--personas)
5. [Product Overview](#5-product-overview)
6. [User Roles & Permissions](#6-user-roles--permissions)
7. [Functional Requirements](#7-functional-requirements)
8. [AI System Requirements](#8-ai-system-requirements)
9. [Exercise Content & Data Requirements](#9-exercise-content--data-requirements)
10. [Non-Functional Requirements](#10-non-functional-requirements)
11. [Technical Architecture](#11-technical-architecture)
12. [Security, Privacy & Compliance](#12-security-privacy--compliance)
13. [Integrations](#13-integrations)
14. [Analytics & Success Metrics](#14-analytics--success-metrics)
15. [Monetization & Packaging](#15-monetization--packaging)
16. [Release Roadmap](#16-release-roadmap)
17. [Risks & Mitigations](#17-risks--mitigations)
18. [Open Questions](#18-open-questions)
19. [Out of Scope](#19-out-of-scope)
20. [Appendices](#20-appendices)

---

## 1. Executive Summary

**GymOS** is a white-label, AI-assisted B2B SaaS platform that enables gyms and fitness studios to deliver a branded member experience, empower trainers to program clients efficiently, and give owners visibility into member engagement and retention.

The platform combines:

- A structured exercise catalog (1,300+ exercises with metadata, instructions, and media)
- A trainer-first web command center for program design and client management
- A branded mobile experience for members to execute assigned workouts and log progress
- An AI copilot that drafts programs, suggests exercise swaps, and surfaces adherence insights — always constrained to a verified exercise catalog and subject to trainer approval

**Primary value proposition for gym buyers:**

> *"Your trainers program clients in minutes. Your members always know what to do. You see who is engaged before they cancel."*

**Initial go-to-market focus:** boutique gyms, PT-heavy studios, and independent trainers with 50–500 active members.

---

## 2. Vision, Mission & Goals

### 2.1 Vision

Become the operating system for coached fitness inside gyms — where every member has a personalized path, every trainer scales their impact, and every gym owner retains members through measurable engagement.

### 2.2 Mission

Reduce friction between expert coaching and member execution by combining structured exercise data, intuitive tooling, and responsible AI assistance.

### 2.3 Business Goals (Year 1)

| Goal | Target |
|---|---|
| Paying gym accounts | 25–50 pilot gyms |
| Average revenue per gym (ARR) | $3,600–$6,000 |
| Member workouts logged per gym/month | 500+ (Pro tier) |
| Trainer adoption (weekly active) | ≥ 80% of licensed trainers |
| Net revenue retention | ≥ 90% |
| Pilot → paid conversion | ≥ 60% |

### 2.4 Product Goals

| Goal | Measure |
|---|---|
| Reduce trainer program creation time | From ~45 min to ≤ 10 min per client |
| Increase member workout clarity | ≥ 90% of members report "I know what to do today" |
| Improve adherence visibility | Owners can identify inactive members within 7 days |
| Safe AI assistance | 0% hallucinated exercises in production (catalog-constrained) |
| Time to first assigned workout (new gym) | ≤ 24 hours from signup |

### 2.5 Non-Goals (Year 1)

- Competing as a general gym management / billing system (Mindbody replacement)
- Direct-to-consumer standalone app (B2C is a future channel, not v1 focus)
- Medical diagnosis or physical therapy prescription
- Real-time biomechanical form analysis via camera (Phase 3+ research)

---

## 3. Problem Statement

### 3.1 Gym Owner Problems

- Members join but churn within 90 days because they lack guidance after onboarding
- Personal training upsell is hard to scale without better tooling
- Existing gym software focuses on scheduling and billing, not coaching workflows
- No unified view of which members are actually training vs paying dues

### 3.2 Trainer Problems

- Building individualized programs is time-consuming and repetitive
- Client communication is fragmented (WhatsApp, notes, PDFs)
- Difficult to track what clients actually did vs what was prescribed
- Hard to quickly substitute exercises for injuries or equipment availability

### 3.3 Member Problems

- Overwhelmed by equipment and unsure what to do without a trainer present
- Generic PDF programs are static and not adaptive
- Consumer fitness apps are not branded to their gym and not connected to their coach
- Logging workouts is tedious without a guided flow

### 3.4 Market Gap

| Existing solution | Gap |
|---|---|
| Gym management software | Weak program delivery and coaching workflows |
| Consumer workout apps (Strong, Hevy) | No gym/trainer layer, no white-label |
| PDF / spreadsheet programs | Not trackable, not adaptive, unprofessional |
| Generic AI chatbots | Unsafe recommendations, no structured catalog |

---

## 4. Target Market & Personas

### 4.1 Ideal Customer Profile (ICP)

**Primary ICP — Boutique / PT-Heavy Gym**

- 1–3 locations
- 50–500 active members
- 3–15 trainers
- Offers personal training or small group coaching
- Owner is involved in operations
- Willing to pay $200–500/month for retention and differentiation

**Secondary ICP — Independent Trainer Collective**

- Solo or small team operating inside a gym or studio
- 20–100 clients
- Needs professional client-facing app

**Future ICP — Multi-Location Chains**

- 4+ locations, centralized management
- Requires SSO, advanced analytics, API access

### 4.2 Personas

#### Persona 1: Alex — Gym Owner

| Attribute | Detail |
|---|---|
| Age | 38–55 |
| Goals | Retention, PT revenue, brand differentiation |
| Pain | Members ghost; trainers are bottlenecks; apps feel generic |
| Success | Higher retention, more PT packages sold, professional brand |
| Tech comfort | Medium — uses dashboards, delegates setup |

#### Persona 2: Jordan — Head Trainer

| Attribute | Detail |
|---|---|
| Age | 26–40 |
| Goals | Coach more clients without quality drop |
| Pain | Program design takes too long; tracking is manual |
| Success | Faster programming, clients follow plans, visible progress |
| Tech comfort | Medium-high |

#### Persona 3: Sam — Personal Trainer

| Attribute | Detail |
|---|---|
| Age | 22–35 |
| Goals | Retain PT clients, look professional |
| Pain | Clients skip workouts; hard to adjust plans on the fly |
| Success | Clients complete workouts; easy swaps for injuries |
| Tech comfort | High on mobile, moderate on web |

#### Persona 4: Riley — Gym Member (PT Client)

| Attribute | Detail |
|---|---|
| Age | 25–50 |
| Goals | Get results, stay accountable |
| Pain | Doesn't know what to do alone; forgets program details |
| Success | Clear daily plan, visible progress, trainer feedback |
| Tech comfort | High — expects polished mobile UX |

#### Persona 5: Morgan — Gym Member (General)

| Attribute | Detail |
|---|---|
| Age | 20–60 |
| Goals | Use gym effectively without PT |
| Pain | Intimidated by equipment; no structure |
| Success | Simple workouts, exercise demos, consistency |
| Tech comfort | Variable |

#### Persona 6: Casey — Front Desk / Manager

| Attribute | Detail |
|---|---|
| Goals | Smooth onboarding, member support |
| Pain | Members ask basic "how do I..." questions repeatedly |
| Success | Self-serve member app reduces front desk load |
| Tech comfort | Medium |

---

## 5. Product Overview

### 5.1 Product Components

```text
┌─────────────────────────────────────────────────────────────────┐
│                        GymOS Platform                            │
├─────────────────┬─────────────────────┬─────────────────────────┤
│  Owner Dashboard │  Trainer Web App    │  Branded Member App     │
│  (Web)           │  (Web)              │  (iOS / Android / PWA)  │
├─────────────────┴─────────────────────┴─────────────────────────┤
│                     AI Copilot Service                           │
│  (Program generation, search, swap, insights — catalog-bound)   │
├─────────────────────────────────────────────────────────────────┤
│  Core API  │  Exercise Catalog  │  Auth  │  Notifications        │
├─────────────────────────────────────────────────────────────────┤
│  PostgreSQL  │  Object Storage (media)  │  Vector DB (search)    │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Core User Journeys

#### Journey A: Gym Onboarding (Owner)

1. Sign up for GymOS → create organization
2. Configure branding (logo, colors, gym name)
3. Add location(s) and equipment profile
4. Invite trainers and import members
5. Assign pilot cohort (e.g., 20 PT clients)
6. Review analytics after 30 days → convert to paid

#### Journey B: Trainer Programs a Client

1. Open client profile → review goals, injuries, history
2. Click "Generate program" or start from template
3. AI drafts multi-day program using catalog + constraints
4. Trainer edits exercises, sets, reps, notes
5. Approve and assign → member receives notification
6. Monitor adherence and adjust next week

#### Journey C: Member Executes Workout

1. Open branded app → see "Today's Workout"
2. Tap exercise → view GIF/video + instructions
3. Log sets, reps, weight, RPE
4. Complete workout → summary saved
5. Trainer sees completion in dashboard

#### Journey D: Owner Reviews Retention Signals

1. Open owner dashboard
2. View active members, workout frequency, at-risk list
3. Drill into location and trainer performance
4. Export monthly report

### 5.3 Product Principles

1. **Trainer in the loop** — AI suggests; trainers approve (especially in v1)
2. **Catalog-constrained AI** — never invent exercises outside verified database
3. **Branded to the gym** — members perceive it as the gym's product
4. **Mobile-first for members, desktop-first for trainers**
5. **Progress over perfection** — logging adherence matters more than feature breadth early
6. **Location-aware** — equipment availability varies by gym site

---

## 6. User Roles & Permissions

### 6.1 Role Matrix

| Capability | Owner | Manager | Trainer | Member | System Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| Billing & subscription | ✓ | — | — | — | ✓ |
| Branding settings | ✓ | ✓ | — | — | ✓ |
| Manage locations | ✓ | ✓ | — | — | ✓ |
| Manage staff accounts | ✓ | ✓ | — | — | ✓ |
| Import members | ✓ | ✓ | — | — | ✓ |
| View all gym analytics | ✓ | ✓ | — | — | ✓ |
| Manage assigned clients | — | ✓ | ✓ | — | — |
| Create/edit programs | — | ✓ | ✓ | — | — |
| Use AI copilot | — | ✓ | ✓ | — | — |
| Approve AI-generated plans | — | ✓ | ✓ | — | — |
| View own workouts | — | — | — | ✓ | — |
| Log workout data | — | — | — | ✓ | — |
| Message trainer | — | — | ✓ | ✓ | — |
| Add custom exercises | ✓ | ✓ | ✓ | — | — |

### 6.2 Data Isolation

- All tenant data scoped by `organization_id`
- Trainers see only their assigned clients (unless Manager/Owner role)
- Members see only their own data and gym-published content
- Cross-tenant access is prohibited at API and database layers

---

## 7. Functional Requirements

Requirements use IDs for traceability. Priority: **P0** (MVP), **P1** (v1), **P2** (v2+).

### 7.1 Organization & Onboarding

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| ORG-001 | Gym owner can create an organization account | P0 | Signup with email/password or SSO; org name required |
| ORG-002 | Owner can configure gym branding | P0 | Upload logo, set primary/secondary colors, preview member app |
| ORG-003 | Owner can add one or more locations | P0 | Location name, address (optional), timezone |
| ORG-004 | Owner can define equipment profile per location | P0 | Multi-select equipment types available on site |
| ORG-005 | Owner can invite staff via email | P0 | Invite expires in 7 days; role assigned on invite |
| ORG-006 | Guided onboarding checklist | P1 | Steps: branding → location → invite trainer → import members → assign first workout |
| ORG-007 | Multi-location management dashboard | P2 | Switch between locations; aggregate and per-location metrics |

### 7.2 User & Member Management

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| USR-001 | Create and manage member accounts | P0 | Name, email, phone (optional), membership type |
| USR-002 | Bulk import members via CSV | P0 | Template provided; validation errors reported per row |
| USR-003 | Assign member to trainer(s) | P0 | One primary trainer; optional secondary |
| USR-004 | Member profile includes goals, experience, injuries | P0 | Structured fields + free-text notes |
| USR-005 | Member can reset password / magic link login | P0 | Self-service on mobile |
| USR-006 | Deactivate member account | P0 | Retains historical data; revokes access |
| USR-007 | Member intake questionnaire | P1 | Configurable questions; responses feed AI context |
| USR-008 | Membership tier tagging (PT / general / trial) | P1 | Filters features and analytics |

### 7.3 Exercise Catalog

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| EX-001 | Browse exercise library with filters | P0 | Filter by body part, equipment, target muscle |
| EX-002 | View exercise detail with media and instructions | P0 | GIF/video, step-by-step instructions, muscle tags |
| EX-003 | Search exercises by name | P0 | Sub-second results for 1,300+ exercises |
| EX-004 | Semantic exercise search | P1 | Natural language queries return relevant exercises |
| EX-005 | Gym can add custom exercises | P1 | Name, media upload, metadata, visibility scope |
| EX-006 | Exercise metadata: difficulty level | P1 | beginner / intermediate / advanced |
| EX-007 | Exercise metadata: contraindications | P1 | Tags e.g. shoulder_impingement, knee_pain |
| EX-008 | Exercise substitution links | P1 | Alternative exercise IDs pre-mapped |
| EX-009 | Location-based exercise filtering | P0 | Only show exercises matching location equipment (+ bodyweight) |
| EX-010 | Multi-language instructions | P1 | EN default; TR, IT supported per exercise |

### 7.4 Program & Workout Builder (Trainer)

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| PRG-001 | Create program with name and description | P0 | Saved to gym library |
| PRG-002 | Add workouts (days/sessions) to program | P0 | e.g., Day 1 — Push, Day 2 — Pull |
| PRG-003 | Add exercises to workout with prescription | P0 | Sets, reps (or time), rest, tempo, notes |
| PRG-004 | Drag-and-drop exercise reordering | P0 | Order persists |
| PRG-005 | Superset / circuit grouping | P1 | Visual grouping; rest timer respects structure |
| PRG-006 | Duplicate program / workout / exercise block | P0 | One-click clone |
| PRG-007 | Save program as gym template | P0 | Reusable across trainers |
| PRG-008 | Assign program to member with start date | P0 | Member sees scheduled workouts on calendar |
| PRG-009 | Assign program to member group | P1 | e.g., "6am Strength Group" |
| PRG-010 | Edit assigned program without losing history | P0 | Changes apply forward; past logs immutable |
| PRG-011 | Exercise swap on active program | P0 | Manual swap + AI-assisted swap |
| PRG-012 | Print / PDF export of program | P2 | Branded PDF for offline use |

### 7.5 Member Workout Experience (Mobile)

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| MEM-001 | Home screen shows today's assigned workout | P0 | Clear CTA to start |
| MEM-002 | Workout player with exercise-by-exercise flow | P0 | Progress indicator; next/previous navigation |
| MEM-003 | In-workout media display | P0 | GIF/video auto-plays or loops |
| MEM-004 | Log sets: reps, weight, RPE, notes | P0 | Per-set logging; supports kg/lb |
| MEM-005 | Rest timer between sets | P0 | Configurable; audio/vibration alert |
| MEM-006 | Mark workout complete | P0 | Summary screen with duration and volume |
| MEM-007 | View workout history | P0 | Calendar or list view |
| MEM-008 | Personal records (PR) detection | P1 | Highlight when member exceeds previous best |
| MEM-009 | Offline workout logging | P2 | Sync when connection restored |
| MEM-010 | In-app messaging with trainer | P1 | Thread per member-trainer pair |
| MEM-011 | Push notifications | P1 | Workout assigned, reminder, trainer message |
| MEM-012 | Free browse mode for general members | P1 | Library access without assigned program |

### 7.6 Trainer Dashboard & Client Management

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| TRN-001 | Client roster with status indicators | P0 | Active, inactive, needs attention |
| TRN-002 | Client detail: profile, programs, logs | P0 | Single view for all client data |
| TRN-003 | Compare prescribed vs completed workouts | P0 | Visual diff (completed, partial, skipped) |
| TRN-004 | Client notes (private trainer notes) | P0 | Timestamped; not visible to member |
| TRN-005 | Alerts: member inactive X days | P1 | Configurable threshold (default 7 days) |
| TRN-006 | Alerts: missed key exercises | P2 | e.g., skipped leg day 3x |
| TRN-007 | Bulk message to client segment | P2 | Filter by adherence, program, tag |

### 7.7 Owner Dashboard & Analytics

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| AN-001 | Active members count (7d / 30d) | P0 | Definition: logged in or completed workout |
| AN-002 | Workouts completed per period | P0 | Gym-wide and per-trainer breakdown |
| AN-003 | At-risk member list | P1 | No activity in configurable window |
| AN-004 | Trainer workload view | P1 | Clients per trainer, programs assigned |
| AN-005 | Export CSV report | P1 | Date range selectable |
| AN-006 | Cohort retention view | P2 | Members joined vs still active over time |

### 7.8 Kiosk / QR Mode

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| QR-001 | Generate QR codes per exercise or machine | P2 | Scan opens exercise demo in browser |
| QR-002 | Kiosk-friendly display mode | P2 | Large text, loop video, no login required |
| QR-003 | Gym branding on kiosk view | P2 | Logo and colors applied |

### 7.9 Notifications

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| NTF-001 | Email: staff invite, password reset | P0 | Delivered within 1 minute |
| NTF-002 | Push: workout assigned | P1 | Deep link to workout |
| NTF-003 | Push: inactivity reminder | P1 | Member-configurable quiet hours |
| NTF-004 | In-app notification center | P1 | Read/unread state |

### 7.10 Billing (GymOS → Gym)

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| BIL-001 | Subscription plans (Starter / Pro / Enterprise) | P1 | Stripe integration |
| BIL-002 | Trial period (30 days) | P1 | Auto-prompt conversion |
| BIL-003 | Usage limits by tier (trainers, members) | P1 | Graceful upgrade prompts |
| BIL-004 | Invoice history | P1 | Downloadable PDF |

---

## 8. AI System Requirements

### 8.1 AI Design Principles

1. **Catalog-bound** — AI may only output exercise IDs present in the filtered catalog snapshot
2. **Constraint-first** — hard filters (equipment, injuries, location) applied before LLM reasoning
3. **Human approval** — AI outputs are drafts until trainer approves (P0/P1)
4. **Explainable** — AI provides short rationale for selections
5. **Auditable** — all AI requests and outputs logged with version metadata
6. **Cost-aware** — pre-filter catalog to ≤ 50 exercises before LLM calls where possible

### 8.2 AI Features

| ID | Feature | Priority | Description |
|---|---|---|---|
| AI-001 | Program generation | P1 | Generate multi-day program from client profile + constraints |
| AI-002 | Single workout generation | P0 | Generate one session from natural language or form |
| AI-003 | Exercise semantic search | P1 | "Cable chest exercise, easy on shoulders" |
| AI-004 | Smart exercise swap | P1 | Replace exercise given injury or preference |
| AI-005 | Coach notes generation | P1 | Per-exercise cue text for assigned program |
| AI-006 | Intake → starter program | P1 | Onboarding questionnaire → 2-week draft plan |
| AI-007 | Adherence insights | P1 | Summarize patterns: skips, stalls, consistency |
| AI-008 | Next-week adjustment suggestions | P2 | Volume/intensity changes based on logs |
| AI-009 | Trainer chat assistant | P2 | Freeform Q&A scoped to client + catalog context |
| AI-010 | Automated member re-engagement copy | P2 | Draft message; trainer approves before send |

### 8.3 AI Input Context

Each AI request MUST include:

| Context field | Source |
|---|---|
| Organization ID | Auth token |
| Location equipment profile | Location settings |
| Client goals, experience, injuries | Member profile |
| Recent workout logs (last 4–8 weeks) | Workout history |
| Trainer preferences | Trainer settings |
| Filtered exercise catalog subset | Catalog service |
| Program template (if applicable) | Program library |

### 8.4 AI Output Schema

```json
{
  "type": "workout_plan",
  "version": "1.0",
  "metadata": {
    "goal": "hypertrophy",
    "duration_minutes": 45,
    "rationale": "Balanced push session with shoulder-friendly pressing."
  },
  "sessions": [
    {
      "name": "Push Day A",
      "exercises": [
        {
          "exercise_id": "0025",
          "sets": 4,
          "reps": "8-10",
          "rest_seconds": 90,
          "notes": "Retract scapula before each rep."
        }
      ]
    }
  ],
  "warnings": ["Avoid if acute shoulder pain"],
  "confidence": "high"
}
```

### 8.5 AI Validation Pipeline

1. Parse LLM JSON output
2. Validate schema
3. Verify all `exercise_id` values exist in catalog
4. Verify equipment compatibility with location profile
5. Check contraindication flags against member injury tags
6. Reject and retry (max 2) or fall back to rule-based template on failure
7. Present validated draft to trainer

### 8.6 AI Safety Requirements

| ID | Requirement | Priority |
|---|---|---|
| AI-S-001 | Display "Not medical advice" disclaimer in AI flows | P0 |
| AI-S-002 | Block generation when critical injury fields indicate high risk | P1 |
| AI-S-003 | Never recommend contraindicated exercises when flags match | P1 |
| AI-S-004 | Log all AI outputs for review | P0 |
| AI-S-005 | Rate limit AI requests per org to prevent abuse | P1 |
| AI-S-006 | No storage of prompts containing unrelated PII beyond profile | P0 |

### 8.7 LLM Provider Requirements

- Support at least one production provider (OpenAI, Anthropic, or Google)
- Abstraction layer for provider swap
- Temperature ≤ 0.4 for structured generation
- Structured output mode (JSON schema or tool calling)
- P95 latency target: ≤ 8 seconds for single workout generation

---

## 9. Exercise Content & Data Requirements

### 9.1 Source Data (Prototype)

The repository `data/exercises.json` provides:

- 1,324 exercises with consistent schema
- Fields: `id`, `name`, `category`, `body_part`, `equipment`, `target`, `secondary_muscles`, `muscle_group`, `instructions`, `instruction_steps`, `image`, `gif_url`, `created_at`
- Languages: English, Turkish, Italian
- Media: 1,324 JPG thumbnails + 1,324 GIF animations

### 9.2 Production Content Strategy

| Phase | Content source | Notes |
|---|---|---|
| Prototype / pilot demo | Repository dataset | Educational license only — not for commercial distribution |
| Commercial launch | Licensed API or gym-filmed content | Replace media before charging gyms |
| Ongoing | Gym custom exercises + platform catalog | Hybrid per organization |

### 9.3 Extended Exercise Schema (Platform)

```sql
exercises (
  id              TEXT PRIMARY KEY,
  organization_id TEXT NULL,          -- NULL = global catalog
  name            TEXT NOT NULL,
  category        TEXT NOT NULL,
  equipment       TEXT NOT NULL,
  target          TEXT NOT NULL,
  secondary_muscles JSONB,
  difficulty      TEXT,               -- beginner | intermediate | advanced
  contraindications JSONB,
  substitute_ids  JSONB,
  instructions    JSONB,              -- { en, tr, it, ... }
  instruction_steps JSONB,
  image_url       TEXT,
  gif_url         TEXT,
  is_active       BOOLEAN DEFAULT true,
  created_at      TIMESTAMPTZ,
  updated_at      TIMESTAMPTZ
)
```

### 9.4 Data Quality Rules

- Exercise IDs unique within scope (global or per-org)
- `image` and `gif_url` must resolve for active exercises
- `target` is primary muscle; `secondary_muscles` is authoritative for synergists
- `muscle_group` field from source data treated as deprecated — map to `secondary_muscles[0]` during import
- Duplicate exercise names allowed but UI must disambiguate with equipment/ID

### 9.5 Media Requirements

| Asset | Spec |
|---|---|
| Thumbnail | JPG/WebP, min 400×400, ≤ 100 KB optimized |
| Animation | GIF or MP4 loop, ≤ 5 MB, 720p max |
| Custom upload | Trainer/owner upload; moderation queue (P2) |
| CDN | All media served via CDN with cache headers |

---

## 10. Non-Functional Requirements

### 10.1 Performance

| Metric | Target |
|---|---|
| API P95 response (non-AI) | ≤ 300 ms |
| API P95 response (AI generation) | ≤ 8 s |
| Member app cold start | ≤ 3 s |
| Exercise search | ≤ 500 ms |
| Concurrent users per gym | 200 without degradation |
| Uptime | 99.5% (excl. planned maintenance) |

### 10.2 Scalability

- Multi-tenant architecture with horizontal API scaling
- Database connection pooling
- Async job queue for AI requests, notifications, imports
- Object storage for media (S3-compatible)

### 10.3 Reliability

- Daily automated backups; 30-day retention
- RPO ≤ 24 hours; RTO ≤ 4 hours
- Idempotent API for workout log submission
- Graceful degradation if AI service unavailable (manual builder still works)

### 10.4 Usability

- WCAG 2.1 AA for web dashboards (target P1)
- Mobile responsive member PWA at minimum; native apps P1
- Trainer can assign first workout within 15 minutes of onboarding (guided flow)
- Support English at launch; Turkish UI P2

### 10.5 Maintainability

- API versioned (`/v1/`)
- Feature flags for AI and experimental features
- Structured logging with correlation IDs
- 80% unit test coverage on core business logic

### 10.6 Compatibility

| Platform | Support |
|---|---|
| Web (Chrome, Safari, Firefox, Edge) | Latest 2 versions |
| iOS | 15+ |
| Android | 10+ |
| PWA | Chrome/Safari mobile |

---

## 11. Technical Architecture

### 11.1 High-Level Stack (Recommended)

| Layer | Technology |
|---|---|
| Member app | React Native (or Flutter) + PWA fallback |
| Trainer / Owner web | Next.js (React, TypeScript) |
| API | Node.js (Express) or Python (FastAPI) |
| Database | PostgreSQL 15+ |
| Vector search | pgvector (PostgreSQL extension) |
| Cache | Redis |
| Object storage | S3 / Cloudflare R2 |
| AI | OpenAI / Anthropic API via abstraction service |
| Auth | Clerk, Auth0, or Supabase Auth |
| Payments | Stripe |
| Hosting | Vercel (web) + Railway/Render/Fly (API) |
| CI/CD | GitHub Actions |

### 11.2 Core Services

```text
api-gateway
├── auth-service
├── organization-service
├── user-service
├── exercise-catalog-service
├── program-service
├── workout-log-service
├── ai-orchestration-service
├── notification-service
├── analytics-service
└── media-service
```

### 11.3 Key API Endpoints (v1)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/v1/auth/login` | Authenticate |
| GET | `/v1/organizations/:id` | Org details |
| PATCH | `/v1/organizations/:id/branding` | Update branding |
| GET | `/v1/exercises` | List/filter exercises |
| GET | `/v1/exercises/:id` | Exercise detail |
| POST | `/v1/exercises/search` | Semantic search |
| POST | `/v1/programs` | Create program |
| POST | `/v1/programs/:id/assign` | Assign to member |
| GET | `/v1/members/:id/workouts/today` | Today's workout |
| POST | `/v1/workout-logs` | Submit completed workout |
| POST | `/v1/ai/generate-workout` | AI single workout |
| POST | `/v1/ai/generate-program` | AI multi-day program |
| POST | `/v1/ai/swap-exercise` | AI exercise swap |
| GET | `/v1/analytics/overview` | Owner dashboard metrics |

### 11.4 AI Orchestration Flow

```text
Client Request
    → Auth + tenant scope
    → Load member context
    → Hard filter catalog (equipment, injuries, location)
    → Optional vector retrieval (top-K exercises)
    → Build prompt with catalog subset
    → LLM structured generation
    → Validate exercise IDs + constraints
    → Return draft to trainer UI
    → On approve: persist to program-service
```

### 11.5 Embedding Strategy

Embed per exercise:

```text
{name} | {category} | {equipment} | {target} | {secondary_muscles} | {instructions.en}
```

Store in `exercise_embeddings` table with pgvector index for cosine similarity search.

---

## 12. Security, Privacy & Compliance

### 12.1 Authentication & Authorization

- JWT or session tokens with short TTL (15 min access, 7 day refresh)
- Role-based access control (RBAC) per Section 6
- MFA for Owner accounts (P1)
- API keys for Enterprise integrations (P2)

### 12.2 Data Protection

- TLS 1.2+ everywhere
- Encryption at rest for database and object storage
- PII fields: name, email, phone, injury notes, workout logs
- Tenant isolation enforced in all queries

### 12.3 Privacy

- Privacy policy and terms of service required before launch
- GDPR-ready: data export and deletion requests within 30 days
- Minimum data collection principle
- AI prompts must not be used to train public models (provider ZDR/DPA required)

### 12.4 Compliance Disclaimers

- Platform is not a medical device
- Members acknowledge fitness risk waiver
- AI recommendations require trainer review disclaimer
- Injury fields are self-reported, not clinical diagnoses

### 12.5 Audit Logging

Log events: login, program assign, AI generate, data export, admin actions. Retain 12 months.

---

## 13. Integrations

### 13.1 Phase 1 (MVP)

| Integration | Purpose |
|---|---|
| Stripe | Subscription billing |
| SendGrid / Resend | Transactional email |
| Firebase Cloud Messaging / APNs | Push notifications |

### 13.2 Phase 2 (v1)

| Integration | Purpose |
|---|---|
| Zapier / Webhooks | Notify external systems on events |
| Google Analytics / Mixpanel | Product analytics |

### 13.3 Phase 3 (v2+)

| Integration | Purpose |
|---|---|
| Mindbody / ABC Fitness | Member sync |
| Gympass / ClassPass | Access verification |
| Apple Health / Google Fit | Activity sync |
| SSO (SAML/OIDC) | Enterprise gyms |

---

## 14. Analytics & Success Metrics

### 14.1 North Star Metric

**Weekly Active Training Members (WATM)** — members who complete ≥ 1 logged workout per week, per gym.

### 14.2 Product KPIs

| KPI | Definition | Target (6 mo post-launch) |
|---|---|---|
| Trainer WAU | % trainers active weekly | ≥ 80% |
| Time to program | Median time to assign new client program | ≤ 10 min |
| Workout completion rate | Completed / assigned workouts | ≥ 65% |
| Member 30-day retention | Members active in day 30 / cohort | ≥ 70% |
| AI draft acceptance rate | Approved without major edit | ≥ 50% (v1) |
| AI validation failure rate | Failed catalog validation | ≤ 2% |
| NPS (gym owners) | Survey | ≥ 40 |

### 14.3 Business KPIs

| KPI | Target |
|---|---|
| Monthly churn (gym accounts) | ≤ 5% |
| CAC payback | ≤ 6 months |
| Expansion revenue | ≥ 20% of ARR |
| Support tickets per gym/month | ≤ 3 |

### 14.4 Event Tracking (Minimum)

- `gym_created`
- `member_imported`
- `program_created`
- `program_assigned`
- `ai_generate_requested`
- `ai_generate_approved`
- `workout_started`
- `workout_completed`
- `exercise_logged`
- `member_inactive_flagged`

---

## 15. Monetization & Packaging

### 15.1 Pricing Tiers

#### Starter — $149/month

- 1 location
- Up to 3 trainers
- Up to 100 active members
- Branded member PWA
- Exercise catalog
- Program builder (manual)
- Workout logging
- Basic analytics

#### Pro — $349/month

- Everything in Starter
- Up to 10 trainers
- Up to 300 active members
- Native iOS + Android apps
- AI workout generation + smart swap
- Adherence alerts
- Custom exercises
- Intake → starter program
- Priority support

#### Enterprise — Custom

- Unlimited locations
- SSO, API access
- Dedicated onboarding
- Custom integrations
- SLA 99.9%

### 15.2 Add-Ons

| Add-on | Price |
|---|---|
| Additional 100 members | $49/month |
| Additional location | $99/month |
| AI usage overage | $0.05 per generation (after included quota) |
| Custom app store publishing | One-time $500 |

### 15.3 Pilot Program

- 30-day free trial on Pro tier
- White-glove onboarding
- Success criteria defined with gym before trial
- Convert to annual plan: 15% discount

---

## 16. Release Roadmap

### Phase 0 — Foundation (Weeks 1–4)

- Import exercise catalog to PostgreSQL
- Core API: auth, exercises, organizations
- Basic trainer web UI: browse catalog, build workout manually
- Member PWA: view and log workout
- Internal dogfood with 1 test gym

**Exit criteria:** End-to-end workout assign → complete → trainer view log

### Phase 1 — MVP Pilot (Weeks 5–10)

- Branding, member import, trainer invites
- Program templates and assignment
- Owner basic analytics
- Stripe billing + trial
- 3–5 pilot gyms onboarded

**Exit criteria:** 3 paying or committed pilot gyms; ≥ 60% workout completion in pilot cohort

### Phase 2 — AI Copilot v1 (Weeks 11–16)

- AI single workout + program generation
- Semantic exercise search
- Smart swap
- Trainer approve flow
- AI adherence summaries

**Exit criteria:** AI acceptance rate ≥ 40%; validation failure ≤ 5%

### Phase 3 — Retention & Scale (Weeks 17–24)

- Native mobile apps
- Push notifications + inactivity alerts
- Custom exercises
- Multi-location support
- Kiosk QR mode
- 25+ paying gyms

**Exit criteria:** WATM ≥ 50% of imported members across customer base

### Phase 4 — Enterprise (Month 7+)

- SSO, webhooks, API
- Third-party integrations
- Advanced analytics
- Internationalization

---

## 17. Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Exercise media licensing blocks commercial launch | High | High | Budget for licensed content; gym custom media; separate prototype vs production assets |
| AI recommends unsafe exercises | High | Medium | Catalog validation, contraindication tags, trainer approval, disclaimers |
| Trainers resist new tooling | High | Medium | Trainer-first UX; AI as assistant; onboarding training; templates |
| Low member adoption | High | Medium | Branded app; push reminders; gym staff champions; simple first workout |
| LLM cost at scale | Medium | Medium | Pre-filter catalog; cache common generations; tier quotas |
| Incumbent gym software adds similar features | Medium | Medium | Focus on coaching depth; faster iteration; AI + UX moat |
| Data breach | High | Low | Security audit, pen test, encryption, RBAC |
| App store rejection | Medium | Medium | Follow Apple/Google health app guidelines; clear disclaimers |

---

## 18. Open Questions

| # | Question | Owner | Decision deadline |
|---|---|---|---|
| OQ-1 | React Native vs Flutter for member app? | Engineering | Phase 1 start |
| OQ-2 | Which commercial exercise API vendor for launch? | Product / Legal | Before Phase 1 billing |
| OQ-3 | Require trainer approval for all AI plans in v1? | Product | Phase 2 start |
| OQ-4 | Support offline mode in MVP or defer? | Product | Phase 1 scope lock |
| OQ-5 | Pricing: per-location vs per-member overage emphasis? | GTM | Pilot launch |
| OQ-6 | Build messaging in-app or integrate WhatsApp Business? | Product | Phase 2 |
| OQ-7 | Single global catalog vs gym-specific catalog overlays? | Engineering | Phase 0 |
| OQ-8 | Minimum injury intake fields for AI safety? | Product / Legal | Phase 2 |

---

## 19. Out of Scope

The following are explicitly **not** in scope for the initial 12-month roadmap:

- Nutrition planning and meal tracking
- Class scheduling and room booking
- Payroll and staff scheduling
- Payment processing for gym members (gym billing their members)
- Live video coaching / telehealth
- Wearable real-time heart rate integration
- Social community feed / leaderboards (may revisit P3)
- Medical injury diagnosis
- Marketplace for third-party program sales
- Consumer B2C standalone subscription (without gym tenant)

---

## 20. Appendices

### Appendix A: Glossary

| Term | Definition |
|---|---|
| **Organization** | A gym or fitness business tenant |
| **Location** | A physical gym site under an organization |
| **Program** | Multi-day or multi-week collection of workouts |
| **Workout** | Single training session within a program |
| **Assignment** | Link between a program and a member with schedule |
| **Workout log** | Record of what member actually performed |
| **Catalog-bound AI** | AI restricted to verified exercise IDs only |
| **WATM** | Weekly Active Training Members |

### Appendix B: Sample Member Intake Questions

1. What is your primary goal? (fat loss / muscle gain / strength / general fitness / endurance)
2. How many days per week can you train?
3. How much time per session?
4. Experience level? (beginner / intermediate / advanced)
5. Any injuries or areas to avoid?
6. What equipment do you have access to at this gym?
7. Any exercises you dislike or want to avoid?

### Appendix C: Equipment Types (from source catalog)

`body weight`, `dumbbell`, `cable`, `barbell`, `leverage machine`, `band`, `smith machine`, `kettlebell`, `weighted`, `stability ball`, `ez barbell`, `assisted`, `sled machine`, `medicine ball`, `rope`, and 13 additional specialty types.

### Appendix D: Body Part Categories (from source catalog)

`upper arms`, `upper legs`, `back`, `waist`, `chest`, `shoulders`, `lower legs`, `lower arms`, `cardio`, `neck`

### Appendix E: Competitive Landscape

| Competitor | Strength | Weakness vs GymOS |
|---|---|---|
| Mindbody | Scheduling, market share | Weak training/program UX |
| Trainerize | Coaching features | Less gym white-label focus |
| TrueCoach | Trainer workflows | Limited gym owner analytics |
| Hevy / Strong | Excellent logging UX | No B2B gym layer |
| Fitbod | AI workouts | B2C only; no trainer approval layer |

### Appendix F: Sample User Stories

**US-001:** As a trainer, I want to generate a 3-day beginner program for a client with only dumbbells and machines, so that I can assign it in under 10 minutes.

**US-002:** As a member, I want to see today's workout with video demos, so that I know exactly what to do when I arrive at the gym.

**US-003:** As a gym owner, I want to see which members haven't trained in 7 days, so that my team can intervene before they cancel.

**US-004:** As a trainer, I want to swap an exercise when a client reports shoulder pain, so that they can continue training safely.

**US-005:** As a manager, I want to import 200 members from a spreadsheet, so that we can launch the app without manual entry.

**US-006:** As a gym owner, I want the app to show our logo and colors, so that members perceive it as our gym's official app.

### Appendix G: Document Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2026-06-28 | Product | Initial comprehensive PRD |

### Appendix H: Extended Documentation Suite

The following companion documents provide implementation-level depth:

| Document | Contents |
|---|---|
| [TECHNICAL-SPECIFICATION.md](./TECHNICAL-SPECIFICATION.md) | Full PostgreSQL schema (20+ tables), REST API (40+ endpoints), service layer, state machines, AI pipeline, deployment |
| [UI-UX-SPECIFICATION.md](./UI-UX-SPECIFICATION.md) | Design system, IA, 20+ screen wireframes with ASCII layouts, component library, accessibility |
| [AI-PROMPT-LIBRARY.md](./AI-PROMPT-LIBRARY.md) | 7 production prompts, JSON schemas, validation pipeline, model config, golden test set |
| [SALES-PLAYBOOK.md](./SALES-PLAYBOOK.md) | 12-slide deck outline, 10-min demo script, objection handling, outreach templates, pilot structure |

---

*End of document*
