# B2C Technical Addendum — RepAI

| Field | Value |
|---|---|
| **Version** | 1.0 |
| **Status** | Draft |
| **Extends** | [TECHNICAL-SPECIFICATION.md](./TECHNICAL-SPECIFICATION.md) |
| **Companion** | [B2C-PRD.md](./B2C-PRD.md) |

---

## 1. Architecture Differences from B2B

| Aspect | B2B (GymOS) | B2C (RepAI) |
|---|---|---|
| Tenancy | `organization_id` on all tables | Single-tenant per `user_id` |
| Auth | Staff roles + member accounts | Consumer accounts only |
| Billing | Stripe B2B subscriptions | RevenueCat + App Store / Play |
| AI approval | Trainer gate | Auto-apply to user plan |
| Apps | Trainer web + member mobile | Mobile-only (+ marketing web) |
| Notifications | Trainer alerts + member push | User push + email only |

**Shared services:** Exercise catalog, AI validation pipeline, embedding search, media CDN.

---

## 2. B2C Database Schema (Additional Tables)

```sql
-- ─────────────────────────────────────────────
-- CONSUMER USERS
-- ─────────────────────────────────────────────

CREATE TABLE consumer_users (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  auth_provider_id TEXT NOT NULL UNIQUE,
  email           TEXT UNIQUE,
  first_name      TEXT,
  display_name    TEXT,
  avatar_url      TEXT,
  timezone        TEXT NOT NULL DEFAULT 'UTC',
  onboarding_completed BOOLEAN NOT NULL DEFAULT FALSE,
  subscription_status TEXT NOT NULL DEFAULT 'free',
  -- free | trialing | active | expired | cancelled
  revenuecat_id   TEXT UNIQUE,
  trial_started_at TIMESTAMPTZ,
  subscription_expires_at TIMESTAMPTZ,
  streak_current  INT NOT NULL DEFAULT 0,
  streak_longest  INT NOT NULL DEFAULT 0,
  last_workout_at TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE user_fitness_profiles (
  user_id         UUID PRIMARY KEY REFERENCES consumer_users(id) ON DELETE CASCADE,
  goal            TEXT NOT NULL,
  experience      difficulty_level NOT NULL DEFAULT 'beginner',
  days_per_week   INT NOT NULL,
  session_minutes INT NOT NULL,
  equipment       JSONB NOT NULL DEFAULT '[]',
  injuries        JSONB NOT NULL DEFAULT '[]',
  avoid_areas     JSONB NOT NULL DEFAULT '[]',
  age             INT,
  sex             TEXT,
  weight_unit     TEXT NOT NULL DEFAULT 'kg',
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ─────────────────────────────────────────────
-- USER PROGRAMS (AI-generated, auto-applied)
-- ─────────────────────────────────────────────

CREATE TABLE user_programs (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id         UUID NOT NULL REFERENCES consumer_users(id) ON DELETE CASCADE,
  name            TEXT NOT NULL,
  description     TEXT,
  source          TEXT NOT NULL DEFAULT 'ai_onboarding',
  -- ai_onboarding | ai_regenerated | ai_weekly_adjust
  duration_weeks  INT NOT NULL,
  days_per_week   INT NOT NULL,
  status          TEXT NOT NULL DEFAULT 'active',
  -- active | completed | archived
  ai_generation_id UUID,
  started_at      DATE NOT NULL,
  current_week    INT NOT NULL DEFAULT 1,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Reuses workouts + workout_exercises tables from B2B schema
-- with user_program_id instead of program_id (or shared programs table with user_id FK)

CREATE TABLE user_workout_schedule (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_program_id UUID NOT NULL REFERENCES user_programs(id) ON DELETE CASCADE,
  workout_id      UUID NOT NULL REFERENCES workouts(id),
  scheduled_date  DATE NOT NULL,
  status          TEXT NOT NULL DEFAULT 'scheduled',
  -- scheduled | completed | skipped | rescheduled
  UNIQUE (user_program_id, scheduled_date)
);

-- ─────────────────────────────────────────────
-- WORKOUT LOGS (consumer)
-- ─────────────────────────────────────────────

CREATE TABLE consumer_workout_logs (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id         UUID NOT NULL REFERENCES consumer_users(id) ON DELETE CASCADE,
  workout_id      UUID REFERENCES workouts(id),
  schedule_id     UUID REFERENCES user_workout_schedule(id),
  status          workout_log_status NOT NULL DEFAULT 'in_progress',
  started_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  completed_at    TIMESTAMPTZ,
  duration_seconds INT,
  perceived_exertion INT,
  difficulty_feedback TEXT,
  -- too_easy | just_right | too_hard
  member_notes    TEXT,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- set_logs: same structure as B2B, references consumer_workout_logs

-- ─────────────────────────────────────────────
-- AI CHAT
-- ─────────────────────────────────────────────

CREATE TABLE coach_messages (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id         UUID NOT NULL REFERENCES consumer_users(id) ON DELETE CASCADE,
  role            TEXT NOT NULL,              -- user | assistant | system
  content         TEXT NOT NULL,
  metadata        JSONB NOT NULL DEFAULT '{}',
  -- may include: action_taken, workout_modified, exercise_swapped
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX coach_messages_user_idx ON coach_messages (user_id, created_at DESC);

-- ─────────────────────────────────────────────
-- ENGAGEMENT
-- ─────────────────────────────────────────────

CREATE TABLE user_achievements (
  user_id         UUID NOT NULL REFERENCES consumer_users(id) ON DELETE CASCADE,
  achievement_id  TEXT NOT NULL,
  unlocked_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (user_id, achievement_id)
);

CREATE TABLE user_streaks (
  user_id         UUID PRIMARY KEY REFERENCES consumer_users(id) ON DELETE CASCADE,
  current_streak  INT NOT NULL DEFAULT 0,
  longest_streak  INT NOT NULL DEFAULT 0,
  last_workout_date DATE,
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ─────────────────────────────────────────────
-- SUBSCRIPTION EVENTS
-- ─────────────────────────────────────────────

CREATE TABLE subscription_events (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id         UUID NOT NULL REFERENCES consumer_users(id),
  event_type      TEXT NOT NULL,
  -- trial_started | subscribed | renewed | cancelled | expired
  product_id      TEXT,
  revenue_usd     DECIMAL(8,2),
  metadata        JSONB NOT NULL DEFAULT '{}',
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## 3. B2C API Endpoints

Base: `https://api.repai.app/v1`

### 3.1 Onboarding

#### `POST /onboarding/complete`

Completes intake and triggers AI program generation.

```json
// Request
{
  "goal": "muscle_gain",
  "experience": "beginner",
  "days_per_week": 3,
  "session_minutes": 30,
  "equipment": ["body weight", "dumbbell"],
  "injuries": [],
  "avoid_areas": ["lower back"],
  "age": 29,
  "display_name": "Maya"
}

// Response 200
{
  "data": {
    "user_program_id": "uuid",
    "program": {
      "name": "4-Week Dumbbell Builder",
      "duration_weeks": 4,
      "days_per_week": 3,
      "sessions": [
        { "name": "Day A — Full Body", "day_index": 0, "estimated_minutes": 30, "exercise_count": 5 }
      ]
    },
    "today_workout": { "workout_id": "uuid", "name": "Day A — Full Body" },
    "generation_id": "uuid"
  }
}
```

### 3.2 Home

#### `GET /me/home`

```json
{
  "data": {
    "greeting": "Good morning, Maya",
    "streak": { "current": 5, "longest": 12 },
    "today": {
      "workout": { "id": "uuid", "name": "Day B — Upper", "estimated_minutes": 30, "status": "scheduled" },
      "is_rest_day": false
    },
    "week": [
      { "date": "2026-06-23", "status": "completed" },
      { "date": "2026-06-24", "status": "rest" },
      { "date": "2026-06-25", "status": "completed" },
      { "date": "2026-06-26", "status": "scheduled" }
    ],
    "coach_tip": "Focus on controlled reps today — quality over weight.",
    "free_workouts_remaining": 1
  }
}
```

### 3.3 Workouts

Same shapes as B2B member endpoints:
- `GET /me/workouts/today`
- `POST /me/workout-logs`
- `PATCH /me/workout-logs/:id`
- `GET /me/workout-logs`

Additional:

#### `POST /me/workout-logs/:id/feedback`

```json
{ "difficulty_feedback": "too_hard", "notes": "Shoulder felt tight on presses" }
```

Triggers async AI adjustment for next scheduled workout.

### 3.4 AI Coach Chat

#### `POST /coach/chat`

```json
// Request
{ "message": "Can you make tomorrow's workout easier? My shoulders are sore." }

// Response 200
{
  "data": {
    "reply": "Got it, Maya. I've swapped overhead pressing for floor presses and reduced volume by one set. Your next upper day should feel much better.",
    "actions_taken": [
      { "type": "exercise_swap", "from": "0451", "to": "0314", "workout_id": "uuid" }
    ],
    "message_id": "uuid"
  }
}
```

#### `GET /coach/messages`

Paginated chat history.

#### `POST /coach/weekly-checkin`

Triggers proactive Sunday check-in (also cron-driven).

### 3.5 Program

#### `GET /me/program`

Full active program with calendar.

#### `POST /me/program/regenerate`

Requires confirmation. Archives current program, generates new one.

### 3.6 Progress

#### `GET /me/progress`

```json
{
  "data": {
    "total_workouts": 23,
    "total_volume_kg": 48200,
    "current_streak": 5,
    "weekly_workouts": [3, 2, 4, 3, 2, 3, 0],
    "personal_records": [
      { "exercise_id": "0314", "name": "dumbbell bench press", "weight": 20, "reps": 12, "date": "2026-06-25" }
    ],
    "achievements": ["first_workout", "seven_day_streak"]
  }
}
```

### 3.7 Subscription

#### `POST /subscriptions/webhook` (RevenueCat)

Handles trial, purchase, renewal, cancellation events.

#### `GET /me/subscription`

```json
{
  "data": {
    "status": "trialing",
    "trial_ends_at": "2026-07-05T00:00:00Z",
    "plan": null,
    "free_workouts_used": 2,
    "free_workouts_limit": 3
  }
}
```

---

## 4. B2C AI Auto-Apply Pipeline

Unlike B2B, B2C applies AI changes without approval:

```text
User message OR post-workout feedback OR weekly cron
    → Load user profile + active program + recent logs
    → Filter catalog
    → LLM generates modification
    → Validate (same rules as B2B)
    → Apply to user_program / user_workout_schedule
    → Notify user in chat + home screen coach_tip
    → Log to coach_messages + ai_generation_logs
```

### Modification types

| Type | Trigger | Scope |
|---|---|---|
| `swap_exercise` | Chat, injury feedback | Single exercise in upcoming workout |
| `adjust_volume` | "Too hard/easy" | Next occurrence of workout template |
| `reschedule` | "Skip today" | Calendar shift |
| `regenerate_week` | Weekly check-in | Week N+1 workouts |
| `comeback_workout` | 7d inactive | Replace next scheduled with simplified session |

---

## 5. Paywall & Entitlement Logic

```typescript
function canAccessFeature(user: ConsumerUser, feature: Feature): boolean {
  const premium = ['trialing', 'active'].includes(user.subscription_status);

  switch (feature) {
    case 'workout_execute':
      return premium || user.free_workouts_used < 3;
    case 'ai_chat':
      return premium;
    case 'weekly_adaptation':
      return premium;
    case 'exercise_browse':
      return true;
    case 'program_preview':
      return true; // onboarding always shows plan
    default:
      return premium;
  }
}
```

---

## 6. Push Notification Jobs

| Cron | Job |
|---|---|
| Daily 7am (user TZ) | Workout reminder if scheduled today |
| Daily 8pm | Streak-at-risk if workout scheduled but not done |
| Sunday 10am | Weekly summary + check-in prompt |
| Trial day 5 | Trial ending reminder |
| Inactive 7d | Comeback workout generated + push |

---

## 7. Analytics Events (B2C-specific)

```typescript
const B2C_EVENTS = [
  'app_installed',
  'onboarding_started',
  'onboarding_step_completed',
  'onboarding_completed',
  'plan_generated',
  'paywall_viewed',
  'trial_started',
  'subscription_converted',
  'workout_started',
  'workout_completed',
  'workout_abandoned',
  'set_logged',
  'pr_achieved',
  'streak_updated',
  'coach_message_sent',
  'coach_action_applied',
  'difficulty_feedback_submitted',
  'weekly_checkin_completed',
  'achievement_unlocked',
  'share_card_created',
  'subscription_cancelled',
];
```

---

## 8. Mobile App Architecture

```text
apps/mobile/
├── app/                    # Expo Router
│   ├── (auth)/
│   │   ├── login.tsx
│   │   └── onboarding/
│   ├── (tabs)/
│   │   ├── home.tsx
│   │   ├── program.tsx
│   │   ├── progress.tsx
│   │   ├── coach.tsx
│   │   └── profile.tsx
│   ├── workout/
│   │   ├── [id]/index.tsx      # preview
│   │   ├── [id]/active.tsx     # player
│   │   └── [id]/summary.tsx
│   └── paywall.tsx
├── components/
├── hooks/
├── services/api.ts
├── services/revenuecat.ts
└── stores/
    ├── userStore.ts
    ├── workoutStore.ts
    └── coachStore.ts
```

### Offline strategy (P2)

- Cache today's workout + exercise media on app open
- Queue set logs in AsyncStorage; sync on reconnect
- Show offline banner; disable chat

---

## 9. Marketing Web (Landing)

Single-page Next.js at `repai.app`:

- Hero + app screenshot
- 3 benefit blocks
- Social proof
- App Store badges
- SEO pages: `/dumbbell-workout-plan`, `/home-workout-app`, etc.

---

*End of B2C Technical Addendum*
