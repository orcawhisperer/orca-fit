# UI/UX Specification — GymOS

| Field | Value |
|---|---|
| **Version** | 1.0 |
| **Status** | Draft |
| **Companion to** | [PRD-B2B-Gym-AI-Platform.md](./PRD-B2B-Gym-AI-Platform.md) |
| **Last updated** | 2026-06-28 |

---

## Table of Contents

1. [Design System](#1-design-system)
2. [Information Architecture](#2-information-architecture)
3. [Trainer Web App — Screen Specifications](#3-trainer-web-app--screen-specifications)
4. [Owner Dashboard — Screen Specifications](#4-owner-dashboard--screen-specifications)
5. [Member Mobile App — Screen Specifications](#5-member-mobile-app--screen-specifications)
6. [Kiosk / QR Mode](#6-kiosk--qr-mode)
7. [Shared Components](#7-shared-components)
8. [Interaction Patterns](#8-interaction-patterns)
9. [Accessibility](#9-accessibility)
10. [Responsive Breakpoints](#10-responsive-breakpoints)

---

## 1. Design System

### 1.1 Branding Model

GymOS uses a **white-label theming engine**. Each organization injects:

| Token | Source | Default |
|---|---|---|
| `--brand-primary` | `organizations.primary_color` | `#FF4F00` |
| `--brand-secondary` | `organizations.secondary_color` | `#111111` |
| `--brand-logo` | `organizations.logo_url` | GymOS placeholder |
| `--brand-name` | `organizations.name` | — |

Platform chrome (trainer/owner web) uses neutral grays; **brand color appears in CTAs, active states, and member app header**.

### 1.2 Typography

| Role | Font | Size | Weight |
|---|---|---|---|
| Display | Inter / system | 28–32px | 800 |
| H1 | Inter | 24px | 700 |
| H2 | Inter | 18px | 600 |
| Body | Inter | 14px | 400 |
| Caption | Inter | 12px | 400 |
| Mono (IDs, stats) | SF Mono / Fira Code | 12px | 400 |

### 1.3 Color Palette (Platform Neutral)

```text
--bg-base:        #F4F4F5
--bg-surface:     #FFFFFF
--bg-elevated:    #F0F0F1
--border:         #E4E4E7
--text-primary:   #111111
--text-secondary: #71717A
--text-tertiary:  #A1A1AA
--success:        #16A34A
--warning:        #D97706
--danger:         #DC2626
--info:           #2563EB
```

### 1.4 Spacing & Radius

- Base unit: 4px
- Card padding: 16px
- Section gap: 24px
- `--radius-sm: 6px`, `--radius-md: 10px`, `--radius-lg: 14px`, `--radius-xl: 18px`

### 1.5 Iconography

Lucide Icons (consistent stroke width 1.5px). Key icons:

| Concept | Icon |
|---|---|
| Workout | `Dumbbell` |
| Program | `Calendar` |
| Client | `User` |
| AI | `Sparkles` |
| Alert | `AlertTriangle` |
| Complete | `CheckCircle` |
| Exercise | `Activity` |

---

## 2. Information Architecture

### 2.1 Trainer Web App

```text
/login
/onboarding (first-time only)
/dashboard
/clients
  /clients/:id
    /overview
    /programs
    /history
    /notes
    /messages
/programs
  /programs/new
  /programs/:id/edit
  /programs/templates
/exercises
  /exercises/:id
/ai-assistant
/settings
  /profile
  /notifications
```

### 2.2 Owner Dashboard

```text
/login
/onboarding
/overview
/analytics
  /engagement
  /trainers
  /at-risk
/members
/staff
/locations
/branding
/billing
/settings
```

### 2.3 Member Mobile App

```text
/splash
/login
/onboarding (intake questionnaire)
/(tabs)
  /home
  /workout (active session)
  /history
  /exercises
  /profile
/workout/:id (detail before start)
/workout/:id/active (player)
/workout/:id/summary
/exercises/:id
/messages
```

---

## 3. Trainer Web App — Screen Specifications

### 3.1 Login (`/login`)

**Purpose:** Staff authentication.

**Layout:**
- Centered card (400px max-width)
- GymOS logo (or gym logo if slug in URL: `/login?gym=ironworks-gym`)
- Email + password fields
- "Forgot password" link
- SSO button (Enterprise, P2)

**States:** default, loading, error (invalid credentials), locked (too many attempts)

**Acceptance:** Login completes in ≤ 2s; redirects to `/dashboard` or `/onboarding` if incomplete.

---

### 3.2 Onboarding Wizard (`/onboarding`)

**Purpose:** First-time gym setup (Owner/Manager).

**Steps (progress bar at top):**

| Step | Title | Content |
|---|---|---|
| 1 | Welcome | Product overview video (30s), "Get started" CTA |
| 2 | Branding | Logo upload, color pickers, live preview of member app header |
| 3 | Location | Name, timezone, equipment multi-select checklist |
| 4 | Invite team | Email inputs for trainers (up to 5), role dropdown |
| 5 | Import members | CSV upload or "Skip for now" |
| 6 | First program | "Assign a template to a test member" guided flow |

**UI:** Full-page wizard, back/next buttons, skip option on steps 4–6.

---

### 3.3 Dashboard (`/dashboard`)

**Purpose:** Trainer's daily command center.

**Layout:** 3-column on desktop (≥1280px), stacked on tablet.

```
┌─────────────────────────────────────────────────────────────┐
│  Good morning, Sam · Ironworks Gym                    [⚙]  │
├──────────────────────┬──────────────────────────────────────┤
│  NEEDS ATTENTION (3) │  TODAY'S SNAPSHOT                    │
│  ┌────────────────┐  │  Active clients: 18/24               │
│  │ Riley Chen     │  │  Workouts completed today: 7         │
│  │ 10 days idle ⚠ │  │  Programs assigned this week: 3      │
│  │ [Message]      │  ├──────────────────────────────────────┤
│  ├────────────────┤  │  QUICK ACTIONS                       │
│  │ Alex Kim       │  │  [+ New Program]  [✨ AI Generate]   │
│  │ Missed 2 legs  │  │  [Browse Templates]  [Add Client]    │
│  └────────────────┘  ├──────────────────────────────────────┤
│                      │  RECENT ACTIVITY                     │
│                      │  • Riley completed Push Day A — 2h   │
│                      │  • Jordan started Leg Day — 4h       │
└──────────────────────┴──────────────────────────────────────┘
```

**Components:**
- `AttentionCard` — member name, reason, quick action buttons
- `StatTile` — number + label + trend arrow
- `ActivityFeed` — chronological client events

**Empty state:** "No clients yet — import members or add your first client."

---

### 3.4 Client List (`/clients`)

**Purpose:** Browse and manage assigned clients.

**Layout:**
- Top bar: search input, filters (status, tier, tag), "Add client" button
- Table (desktop) / card list (tablet)

**Table columns:**
| Column | Content |
|---|---|
| Name | Avatar + name + email |
| Status | Active / Inactive / At-risk badge |
| Program | Current program name or "None" |
| Last workout | Relative time ("2 days ago") |
| Adherence | Progress bar (7-day %) |
| Actions | View, Message, Assign program |

**Filters:**
- Status: All, Active, Inactive (7d+), At-risk (10d+)
- Tier: PT Client, General, Trial
- Sort: Name, Last active, Adherence

**Pagination:** 25 per page, infinite scroll optional on tablet.

---

### 3.5 Client Detail (`/clients/:id`)

**Purpose:** Single client hub.

**Layout:** Tabbed interface.

#### Tab: Overview

```
┌─────────────────────────────────────────────────────────────┐
│  [← Back]  Riley Chen · PT Client          [Message] [•••]  │
│  Goal: Muscle gain · Beginner · 3 days/week                 │
│  Injuries: ⚠ Shoulder impingement                           │
├─────────────────────────────────────────────────────────────┤
│  ACTIVE PROGRAM                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  3-Day Beginner Hypertrophy          Week 2 of 4    │   │
│  │  Mon ✓  Wed ✓  Fri (today)                          │   │
│  │  [Edit Program]  [✨ AI Adjust]  [Swap Exercise]     │   │
│  └─────────────────────────────────────────────────────┘   │
├──────────────────────────┬──────────────────────────────────┤
│  ADHERENCE (30d)         │  PERSONAL RECORDS                │
│  [═══════════──] 73%     │  Bench Press: 60kg × 10          │
│  11/15 workouts          │  Squat: 80kg × 8                 │
├──────────────────────────┴──────────────────────────────────┤
│  TRAINER NOTES (private)                        [+ Add note]│
│  • 2026-06-20: Shoulder bothering on OHP — swapped to...   │
└─────────────────────────────────────────────────────────────┘
```

#### Tab: Programs
- List of current + past assignments
- "Assign new program" CTA

#### Tab: History
- Calendar view with completed/skipped/missed workouts
- Click day → session detail with set logs

#### Tab: Messages
- Chat thread with member (trainer ↔ member)

#### Tab: Profile
- Editable goals, injuries, experience, intake responses

---

### 3.6 Program Editor (`/programs/:id/edit`)

**Purpose:** Create and edit multi-day programs.

**Layout:** Two-panel.

```
┌──────────────────┬──────────────────────────────────────────┐
│  PROGRAM META    │  WORKOUT EDITOR                          │
│  Name: [______]  │  [Day A — Push ▼] [+ Add Day]            │
│  Description     │  ┌────────────────────────────────────┐  │
│  [___________]   │  │ 1. Barbell Bench Press    3×8-10  │  │
│                  │  │    [≡ drag] [✨] [↔ swap] [✕]     │  │
│  DAYS            │  ├────────────────────────────────────┤  │
│  ● Day A — Push  │  │ 2. Incline DB Press       3×10    │  │
│  ○ Day B — Pull  │  ├────────────────────────────────────┤  │
│  ○ Day C — Legs  │  │ 3. Cable Fly              3×12    │  │
│  [+ Add Day]     │  └────────────────────────────────────┘  │
│                  │  [+ Add Exercise]  [✨ AI Fill Day]       │
├──────────────────┴──────────────────────────────────────────┤
│  [Save Draft]  [Save as Template]  [Assign to Client ▶]      │
└─────────────────────────────────────────────────────────────┘
```

**Add Exercise flow:**
1. Click "+ Add Exercise" → slide-over panel
2. Search bar + filters (category, equipment)
3. Exercise cards with thumbnail
4. Click exercise → prescription form (sets, reps, rest, notes)
5. "Add to workout" → appears in list

**Exercise row actions:**
- `≡` Drag to reorder
- `✨` AI coach notes for this exercise
- `↔` Swap exercise (manual or AI)
- `✕` Remove

**Superset:** Checkbox on two+ exercises → "Link as superset" → visual bracket

**Keyboard shortcuts:**
- `Cmd+S` Save
- `Cmd+K` Open exercise search
- `Delete` Remove selected exercise

---

### 3.7 AI Assistant Panel (`/ai-assistant` or slide-over)

**Purpose:** Natural language program/workout generation.

**Layout:** Chat-style panel (400px slide-over from right, or full page).

```
┌────────────────────────────────────────┐
│  ✨ AI Copilot                    [✕] │
├────────────────────────────────────────┤
│  Client: [Riley Chen ▼]                │
│  Location: [Downtown ▼]                │
├────────────────────────────────────────┤
│  ┌──────────────────────────────────┐  │
│  │ 🤖 I can build a workout or full │  │
│  │    program for Riley. What do    │  │
│  │    you need?                     │  │
│  └──────────────────────────────────┘  │
│                                        │
│  ┌──────────────────────────────────┐  │
│  │ 👤 45 min push day, beginner,    │  │
│  │    avoid overhead pressing       │  │
│  └──────────────────────────────────┘  │
│                                        │
│  ┌──────────────────────────────────┐  │
│  │ 🤖 Draft ready — Push Day        │  │
│  │    6 exercises · ~45 min         │  │
│  │    [Preview draft ▼]             │  │
│  │                                  │  │
│  │    ⚠ Avoided overhead press due  │  │
│  │      to shoulder impingement     │  │
│  │                                  │  │
│  │  [Edit in Builder] [Approve ✓]   │  │
│  └──────────────────────────────────┘  │
├────────────────────────────────────────┤
│  [Type a message...]            [Send] │
└────────────────────────────────────────┘
```

**Quick prompt chips:**
- "3-day beginner program"
- "Swap exercise for injury"
- "Generate coach notes"
- "Adjust based on last week"

**AI draft preview:** Expandable exercise list with sets/reps; each exercise links to catalog detail.

**Approve flow:** "Approve & Assign" → opens assign modal (start date, schedule) → confirms.

**Disclaimer (persistent footer):** "AI suggestions are not medical advice. Review before assigning."

---

### 3.8 Exercise Library (`/exercises`)

**Purpose:** Browse full catalog.

**Layout:** Similar to repo's `index.html` — sidebar filters + grid.

- Left sidebar: category, equipment, target muscle, difficulty
- Main: responsive card grid (thumbnail, name, tags)
- Click card → detail modal or `/exercises/:id` page

**Exercise Detail Page:**
- Large GIF loop (left 50%)
- Metadata tags (right 50%)
- Tabbed instructions: EN / TR / IT
- "Add to program" button (if program editor open)
- Substitutes section (P1)
- Contraindications badges (P1)

---

### 3.9 Assign Program Modal

**Trigger:** From program editor or client detail.

**Fields:**
- Client selector (searchable dropdown)
- Start date (date picker)
- Schedule builder: for each workout day, pick day-of-week
- Optional end date
- Notification toggle: "Notify member via push"

**Confirmation:** Summary card → "Assign program"

---

## 4. Owner Dashboard — Screen Specifications

### 4.1 Overview (`/overview`)

**Purpose:** Business health at a glance.

```
┌─────────────────────────────────────────────────────────────┐
│  Ironworks Gym · Owner Dashboard          [Last 30 days ▼]  │
├────────────┬────────────┬────────────┬────────────────────────┤
│  Active    │  Workouts  │  Completion│  At-Risk              │
│  Members   │  Completed │  Rate      │  Members               │
│  198       │  1,247     │  68%       │  14                    │
│  ↑ 12%     │  ↑ 8%      │  ↓ 2%      │  ↑ 3                   │
├────────────┴────────────┴────────────┴────────────────────────┤
│  ENGAGEMENT TREND (line chart — 30 days)                      │
│  ──────────────────────────────────────────────────────────── │
├──────────────────────────────┬──────────────────────────────┤
│  TRAINER PERFORMANCE         │  LOCATION BREAKDOWN           │
│  Sam Torres    18/24 active  │  Downtown    142 members     │
│  Jordan Lee    15/20 active  │  Westside     56 members     │
└──────────────────────────────┴──────────────────────────────┘
```

---

### 4.2 At-Risk Members (`/analytics/at-risk`)

**Purpose:** Retention intervention list.

**Table:**
| Member | Trainer | Last workout | Days inactive | Program | Actions |
|---|---|---|---|---|---|
| Riley Chen | Sam | Jun 18 | 10 | 3-Day Hypertrophy | Notify, View |

**Bulk action:** "Send re-engagement message" (AI drafts, owner approves, P2)

---

### 4.3 Branding (`/branding`)

**Purpose:** White-label configuration.

**Sections:**
- Logo upload (PNG/SVG, max 2MB, preview on light/dark)
- Primary color picker + hex input
- Secondary color picker
- Live preview: member app mockup updates in real-time
- App store listing name (P2)
- Custom domain (Enterprise, P2)

---

### 4.4 Billing (`/billing`)

**Purpose:** Subscription management.

**Sections:**
- Current plan card (Starter/Pro/Enterprise) + usage meters (members, trainers, AI quota)
- Upgrade/downgrade CTAs
- Invoice history table
- Payment method (Stripe portal link)

---

## 5. Member Mobile App — Screen Specifications

### 5.1 Splash & Login

**Splash:** Gym logo centered, brand primary color accent, 1.5s → login or home if session valid.

**Login:**
- Gym name + logo at top
- Email input → "Send magic link" (passwordless default)
- Optional password login
- "New member? Contact your gym."

---

### 5.2 Onboarding Intake (`/onboarding`)

**Purpose:** Collect profile data for AI + trainer context.

**Flow:** 6 swipeable screens (progress dots).

| Screen | Question | Input |
|---|---|---|
| 1 | What's your main goal? | Single select cards with icons |
| 2 | Experience level? | Beginner / Intermediate / Advanced |
| 3 | How many days per week? | 2–6 selector |
| 4 | Session length? | 30 / 45 / 60 / 90 min |
| 5 | Any injuries? | Multi-select chips + "Other" text |
| 6 | Ready! | Summary + "Your trainer will assign your program" |

---

### 5.3 Home (`/home`)

**Purpose:** Daily entry point.

```
┌─────────────────────────────────────┐
│  [Gym Logo]  Ironworks Gym          │
├─────────────────────────────────────┤
│  Hey Riley 👋                        │
│  Friday, June 28                     │
├─────────────────────────────────────┤
│  ┌─────────────────────────────────┐│
│  │  TODAY'S WORKOUT                ││
│  │  Day C — Legs                   ││
│  │  6 exercises · ~50 min            ││
│  │  ┌─────────────────────────┐   ││
│  │  │ [GIF thumb] [GIF][GIF]  │   ││
│  │  └─────────────────────────┘   ││
│  │  [████████████ START ]         ││
│  └─────────────────────────────────┘│
├─────────────────────────────────────┤
│  THIS WEEK                          │
│  Mon ✓   Wed ✓   Fri ●   —   —     │
├─────────────────────────────────────┤
│  💬 Message from Sam:               │
│  "Push weight on squats today!"     │
└─────────────────────────────────────┘
```

**States:**
- Workout assigned → START button (primary, brand color)
- Workout completed today → green check + summary link
- Rest day → "Recovery day — light walk or stretch"
- No program → "Your trainer is building your program"

**Bottom tab bar:** Home | History | Exercises | Profile

---

### 5.4 Workout Preview (`/workout/:id`)

**Purpose:** Review before starting.

**Content:**
- Workout name + estimated duration
- Exercise list (compact): name, sets × reps, thumbnail
- Trainer notes (if any)
- Equipment needed summary
- Large "Start Workout" CTA

---

### 5.5 Workout Player (`/workout/:id/active`)

**Purpose:** In-session guided experience. **Most critical mobile screen.**

```
┌─────────────────────────────────────┐
│  [✕ End]    Exercise 3 of 6    [⏱]  │
│  ────────────○───────────────       │
├─────────────────────────────────────┤
│                                     │
│         ┌─────────────────┐         │
│         │                 │         │
│         │   [GIF LOOP]    │         │
│         │                 │         │
│         └─────────────────┘         │
│                                     │
│  Barbell Bench Press                │
│  Chest · Barbell                    │
├─────────────────────────────────────┤
│  SET 2 OF 3          REST: 1:30   │
│  Target: 8-10 reps                  │
├─────────────────────────────────────┤
│  Weight (kg)    [  -  ] 60 [  +  ]  │
│  Reps           [  -  ] 10 [  +  ]  │
│  RPE (optional) [ 6 ][ 7 ][8][ 9 ]  │
├─────────────────────────────────────┤
│  [ ✓ Log Set ]                      │
├─────────────────────────────────────┤
│  💡 Retract scapula before each rep │
│  [View full instructions]           │
└─────────────────────────────────────┘
```

**After "Log Set":**
- Rest timer fullscreen countdown (brand color ring)
- Skip rest / +30s buttons
- Vibration + sound at 0

**After last set of exercise:**
- Auto-advance to next exercise (0.5s transition)
- PR celebration modal if new record: "🎉 New PR! 60kg × 10"

**Mid-workout actions (overflow menu):**
- Swap exercise (request trainer approval, P1)
- Add note
- End workout early

---

### 5.6 Workout Summary (`/workout/:id/summary`)

**Purpose:** Post-workout celebration and data capture.

```
┌─────────────────────────────────────┐
│           ✓ Workout Complete!       │
│           47 minutes                  │
├─────────────────────────────────────┤
│  VOLUME SUMMARY                       │
│  Total sets: 18                       │
│  Total reps: 156                      │
│  Tonnage: 4,280 kg                    │
├─────────────────────────────────────┤
│  🎉 NEW PRs                          │
│  Bench Press — 60kg × 10             │
├─────────────────────────────────────┤
│  Session RPE: [ 1 ... 7 ... 10 ]     │
│  Notes: [________________________]    │
├─────────────────────────────────────┤
│  [ Share ]        [ Done ]            │
└─────────────────────────────────────┘
```

---

### 5.7 Exercise Detail (`/exercises/:id`)

**Purpose:** Reference outside of active workout.

- Full-width GIF
- Muscle tags (primary highlighted)
- Step-by-step instructions (numbered list)
- Language toggle: EN / TR
- Equipment + difficulty badges

---

### 5.8 History (`/history`)

**Purpose:** Past workout calendar.

- Month calendar with dots on workout days (brand color)
- List below: date, workout name, duration, volume
- Tap → session detail with all set logs

---

### 5.9 Profile (`/profile`)

**Sections:**
- Name, email, gym
- Goals & injuries (editable, notifies trainer on change)
- Weight unit toggle (kg/lb)
- Notification preferences
- Logout

---

## 6. Kiosk / QR Mode

### 6.1 QR Scan Result (`/kiosk/exercise/:id`)

**Purpose:** Gym floor equipment instruction. No login.

**Layout:**
- Full-screen landscape
- Gym logo top-left
- Large GIF (70% viewport)
- Exercise name (32px)
- Simplified 3-step instructions
- Auto-loop, no navigation chrome
- Tap screen → reset loop

**URL format:** `https://ironworks.gymos.app/kiosk/exercise/0025`

---

## 7. Shared Components

### 7.1 Component Library

| Component | Used in | Props |
|---|---|---|
| `ExerciseCard` | Library, search, AI preview | `exercise`, `onClick`, `compact?` |
| `MuscleTag` | Detail views | `name`, `variant: primary\|secondary` |
| `AdherenceBar` | Client list, detail | `completed`, `total`, `period` |
| `StatusBadge` | Client list | `status: active\|inactive\|at-risk` |
| `WorkoutCard` | Home, history | `workout`, `status`, `onStart` |
| `SetInputRow` | Workout player | `setNumber`, `target`, `onLog` |
| `RestTimer` | Workout player | `seconds`, `onComplete` |
| `AIChatBubble` | AI panel | `role`, `content`, `draft?` |
| `BrandedHeader` | Member app | `logo`, `gymName` |
| `EmptyState` | All lists | `icon`, `title`, `description`, `action` |

### 7.2 Loading & Error States

| State | Pattern |
|---|---|
| Loading list | Skeleton cards (3–5) |
| Loading detail | Skeleton with GIF placeholder |
| AI generating | Animated sparkles + "Building your workout..." (3–8s) |
| Network error | Toast + retry button |
| Empty list | Illustrated empty state with CTA |
| 404 | "Exercise not found" + back link |

---

## 8. Interaction Patterns

### 8.1 Notifications

| Event | Channel | Recipient |
|---|---|---|
| Program assigned | Push + in-app | Member |
| Workout reminder | Push | Member (configurable time) |
| Member inactive 7d | In-app + email | Trainer |
| Member completed workout | In-app | Trainer |
| AI draft ready | In-app | Trainer |
| PR achieved | Push | Member |

### 8.2 Confirmation Dialogs

Required for: end workout early, delete program, deactivate member, reject AI draft.

### 8.3 Optimistic UI

- Set logging: show logged state immediately, sync in background
- Message send: appear in thread immediately
- Program save: toast "Saved" on click, sync async

---

## 9. Accessibility

| Requirement | Implementation |
|---|---|
| Color contrast | WCAG AA (4.5:1 body text) |
| Focus indicators | 2px brand outline on interactive elements |
| Screen reader | `aria-label` on icon buttons, live regions for timer |
| Touch targets | Minimum 44×44px on mobile |
| Motion | Respect `prefers-reduced-motion`; disable GIF autoplay option |
| Font scaling | Support up to 200% without layout break |

---

## 10. Responsive Breakpoints

| Breakpoint | Width | Layout |
|---|---|---|
| Mobile | < 768px | Single column, bottom tabs |
| Tablet | 768–1279px | Collapsible sidebar, 2-column grids |
| Desktop | ≥ 1280px | Full sidebar + multi-column dashboards |

Trainer web app minimum supported width: **1024px** (tablet landscape). Below that, show "Please use a larger screen" banner with link to member app.

---

*End of UI/UX Specification*
