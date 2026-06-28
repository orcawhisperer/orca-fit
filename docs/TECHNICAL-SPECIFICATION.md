# Technical Specification — GymOS

| Field | Value |
|---|---|
| **Version** | 1.0 |
| **Status** | Draft |
| **Companion to** | [PRD-B2B-Gym-AI-Platform.md](./PRD-B2B-Gym-AI-Platform.md) |
| **Last updated** | 2026-06-28 |

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Database Schema](#2-database-schema)
3. [REST API Specification](#3-rest-api-specification)
4. [Service Layer Design](#4-service-layer-design)
5. [State Machines](#5-state-machines)
6. [AI Orchestration Service](#6-ai-orchestration-service)
7. [Authentication & Authorization](#7-authentication--authorization)
8. [Event System & Webhooks](#8-event-system--webhooks)
9. [Caching Strategy](#9-caching-strategy)
10. [Deployment & Infrastructure](#10-deployment--infrastructure)
11. [Testing Strategy](#11-testing-strategy)
12. [Migration & Data Import](#12-migration--data-import)

---

## 1. System Overview

### 1.1 Architecture Diagram

```text
                                    ┌─────────────────┐
                                    │   CDN (media)   │
                                    └────────┬────────┘
                                             │
┌──────────────┐  ┌──────────────┐  ┌───────▼────────┐  ┌──────────────┐
│ Trainer Web  │  │ Owner Web    │  │   API Gateway  │  │ Member App   │
│ (Next.js)    │  │ (Next.js)    │──│   (REST v1)    │──│ (RN / PWA)   │
└──────────────┘  └──────────────┘  └───────┬────────┘  └──────────────┘
                                             │
                    ┌────────────────────────┼────────────────────────┐
                    │                        │                        │
              ┌─────▼─────┐           ┌──────▼──────┐         ┌───────▼───────┐
              │ PostgreSQL │           │    Redis    │         │  S3 / R2      │
              │ + pgvector │           │   (cache)   │         │  (media)      │
              └───────────┘           └─────────────┘         └───────────────┘
                    │
              ┌─────▼─────┐           ┌─────────────┐
              │  Worker   │───────────│  LLM API    │
              │  (jobs)   │           │ OpenAI/etc  │
              └───────────┘           └─────────────┘
```

### 1.2 Technology Choices

| Component | Choice | Rationale |
|---|---|---|
| API runtime | Node.js 20 + TypeScript (Fastify) | Fast I/O, shared types with Next.js |
| ORM | Drizzle ORM | Type-safe, lightweight, good Postgres support |
| Database | PostgreSQL 16 + pgvector | Relational + vector search in one DB |
| Queue | BullMQ + Redis | AI jobs, email, imports |
| Auth | Clerk or Supabase Auth | Multi-tenant, RBAC, MFA |
| Storage | Cloudflare R2 / AWS S3 | Media CDN origin |
| Search | pgvector + full-text (tsvector) | Hybrid semantic + keyword |
| Mobile | React Native (Expo) | Shared logic, OTA updates |
| Monorepo | Turborepo | `apps/web`, `apps/mobile`, `packages/api`, `packages/shared` |

### 1.3 Repository Structure

```text
gymos/
├── apps/
│   ├── web/                 # Next.js — trainer + owner dashboards
│   ├── mobile/              # Expo React Native — member app
│   └── api/                 # Fastify API server
├── packages/
│   ├── db/                  # Drizzle schema + migrations
│   ├── shared/              # Types, validators (Zod), constants
│   ├── ai/                  # Prompt templates, validation, LLM client
│   └── email/               # Transactional email templates
├── scripts/
│   ├── import-exercises.ts  # Seed from exercises.json
│   └── generate-embeddings.ts
└── docs/
```

---

## 2. Database Schema

### 2.1 Entity Relationship Overview

```text
organizations ──┬── locations ── location_equipment
                ├── users (staff)
                ├── members
                ├── exercises (org custom + global)
                ├── programs ── workouts ── workout_exercises
                ├── program_assignments
                └── ai_generation_logs

members ── member_profiles
        ── workout_logs ── set_logs
        ── trainer_assignments

exercises ── exercise_embeddings
```

### 2.2 Full SQL Schema

```sql
-- Extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "vector";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";

-- ─────────────────────────────────────────────
-- ENUMS
-- ─────────────────────────────────────────────

CREATE TYPE user_role AS ENUM ('owner', 'manager', 'trainer');
CREATE TYPE member_tier AS ENUM ('trial', 'general', 'pt_client');
CREATE TYPE difficulty_level AS ENUM ('beginner', 'intermediate', 'advanced');
CREATE TYPE assignment_status AS ENUM ('scheduled', 'active', 'completed', 'paused', 'cancelled');
CREATE TYPE workout_log_status AS ENUM ('in_progress', 'completed', 'abandoned');
CREATE TYPE ai_generation_type AS ENUM (
  'single_workout', 'program', 'exercise_swap', 'coach_notes', 'adherence_summary'
);
CREATE TYPE ai_generation_status AS ENUM ('pending', 'completed', 'failed', 'approved', 'rejected');
CREATE TYPE subscription_tier AS ENUM ('starter', 'pro', 'enterprise');
CREATE TYPE subscription_status AS ENUM ('trialing', 'active', 'past_due', 'cancelled');

-- ─────────────────────────────────────────────
-- ORGANIZATIONS
-- ─────────────────────────────────────────────

CREATE TABLE organizations (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name            TEXT NOT NULL,
  slug            TEXT NOT NULL UNIQUE,
  logo_url        TEXT,
  primary_color   TEXT NOT NULL DEFAULT '#FF4F00',
  secondary_color TEXT NOT NULL DEFAULT '#111111',
  timezone        TEXT NOT NULL DEFAULT 'UTC',
  subscription_tier   subscription_tier NOT NULL DEFAULT 'starter',
  subscription_status subscription_status NOT NULL DEFAULT 'trialing',
  trial_ends_at   TIMESTAMPTZ,
  stripe_customer_id  TEXT UNIQUE,
  stripe_subscription_id TEXT UNIQUE,
  max_trainers    INT NOT NULL DEFAULT 3,
  max_members     INT NOT NULL DEFAULT 100,
  ai_quota_monthly INT NOT NULL DEFAULT 500,
  ai_quota_used   INT NOT NULL DEFAULT 0,
  settings        JSONB NOT NULL DEFAULT '{}',
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE locations (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  name            TEXT NOT NULL,
  address_line1   TEXT,
  city            TEXT,
  country         TEXT,
  timezone        TEXT NOT NULL DEFAULT 'UTC',
  is_active       BOOLEAN NOT NULL DEFAULT TRUE,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (organization_id, name)
);

CREATE TABLE location_equipment (
  location_id     UUID NOT NULL REFERENCES locations(id) ON DELETE CASCADE,
  equipment       TEXT NOT NULL,
  PRIMARY KEY (location_id, equipment)
);

-- ─────────────────────────────────────────────
-- USERS (STAFF)
-- ─────────────────────────────────────────────

CREATE TABLE users (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  auth_provider_id TEXT NOT NULL,
  email           TEXT NOT NULL,
  first_name      TEXT NOT NULL,
  last_name       TEXT NOT NULL,
  role            user_role NOT NULL DEFAULT 'trainer',
  avatar_url      TEXT,
  is_active       BOOLEAN NOT NULL DEFAULT TRUE,
  last_login_at   TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (organization_id, email)
);

CREATE TABLE user_locations (
  user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  location_id     UUID NOT NULL REFERENCES locations(id) ON DELETE CASCADE,
  PRIMARY KEY (user_id, location_id)
);

-- ─────────────────────────────────────────────
-- MEMBERS
-- ─────────────────────────────────────────────

CREATE TABLE members (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  location_id     UUID REFERENCES locations(id),
  auth_provider_id TEXT,
  email           TEXT NOT NULL,
  first_name      TEXT NOT NULL,
  last_name       TEXT NOT NULL,
  phone           TEXT,
  tier            member_tier NOT NULL DEFAULT 'general',
  is_active       BOOLEAN NOT NULL DEFAULT TRUE,
  onboarded_at    TIMESTAMPTZ,
  last_active_at  TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (organization_id, email)
);

CREATE TABLE member_profiles (
  member_id       UUID PRIMARY KEY REFERENCES members(id) ON DELETE CASCADE,
  goal            TEXT,           -- fat_loss | muscle_gain | strength | endurance | general
  experience      difficulty_level DEFAULT 'beginner',
  days_per_week   INT,
  session_minutes INT,
  injuries        JSONB NOT NULL DEFAULT '[]',    -- ["shoulder_impingement", "knee_pain"]
  avoid_exercises JSONB NOT NULL DEFAULT '[]',    -- free-text or exercise ids
  preferences     JSONB NOT NULL DEFAULT '{}',
  intake_responses JSONB NOT NULL DEFAULT '{}',
  weight_unit     TEXT NOT NULL DEFAULT 'kg',     -- kg | lb
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE trainer_assignments (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  member_id       UUID NOT NULL REFERENCES members(id) ON DELETE CASCADE,
  trainer_id      UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  is_primary      BOOLEAN NOT NULL DEFAULT TRUE,
  assigned_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (member_id, trainer_id)
);

CREATE TABLE trainer_notes (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  member_id       UUID NOT NULL REFERENCES members(id) ON DELETE CASCADE,
  trainer_id      UUID NOT NULL REFERENCES users(id),
  body            TEXT NOT NULL,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ─────────────────────────────────────────────
-- EXERCISES
-- ─────────────────────────────────────────────

CREATE TABLE exercises (
  id              TEXT NOT NULL,              -- e.g. "0001" or UUID for custom
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  name            TEXT NOT NULL,
  category        TEXT NOT NULL,
  body_part       TEXT NOT NULL,
  equipment       TEXT NOT NULL,
  target          TEXT NOT NULL,
  secondary_muscles JSONB NOT NULL DEFAULT '[]',
  difficulty      difficulty_level,
  contraindications JSONB NOT NULL DEFAULT '[]',
  substitute_ids  JSONB NOT NULL DEFAULT '[]',
  instructions    JSONB NOT NULL DEFAULT '{}',       -- { en, tr, it }
  instruction_steps JSONB NOT NULL DEFAULT '{}',
  image_url       TEXT,
  gif_url         TEXT,
  is_active       BOOLEAN NOT NULL DEFAULT TRUE,
  search_vector   TSVECTOR,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (id, organization_id)
);

-- Global exercises: organization_id IS NULL
CREATE UNIQUE INDEX exercises_global_id_idx ON exercises (id) WHERE organization_id IS NULL;

CREATE TABLE exercise_embeddings (
  exercise_id     TEXT NOT NULL,
  organization_id UUID,
  embedding       vector(1536) NOT NULL,
  model           TEXT NOT NULL DEFAULT 'text-embedding-3-small',
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (exercise_id, organization_id)
);

CREATE INDEX exercise_embeddings_hnsw_idx
  ON exercise_embeddings USING hnsw (embedding vector_cosine_ops);

CREATE INDEX exercises_search_idx ON exercises USING GIN (search_vector);
CREATE INDEX exercises_category_idx ON exercises (category);
CREATE INDEX exercises_equipment_idx ON exercises (equipment);
CREATE INDEX exercises_name_trgm_idx ON exercises USING GIN (name gin_trgm_ops);

-- ─────────────────────────────────────────────
-- PROGRAMS
-- ─────────────────────────────────────────────

CREATE TABLE programs (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  created_by      UUID REFERENCES users(id),
  name            TEXT NOT NULL,
  description     TEXT,
  is_template     BOOLEAN NOT NULL DEFAULT FALSE,
  duration_weeks  INT,
  days_per_week   INT,
  source          TEXT NOT NULL DEFAULT 'manual',  -- manual | ai | imported
  ai_generation_id UUID,
  version         INT NOT NULL DEFAULT 1,
  is_active       BOOLEAN NOT NULL DEFAULT TRUE,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE workouts (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  program_id      UUID NOT NULL REFERENCES programs(id) ON DELETE CASCADE,
  name            TEXT NOT NULL,              -- "Day 1 — Push"
  day_index       INT NOT NULL,               -- 0-based order in program
  estimated_minutes INT,
  notes           TEXT,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (program_id, day_index)
);

CREATE TABLE workout_exercises (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workout_id      UUID NOT NULL REFERENCES workouts(id) ON DELETE CASCADE,
  exercise_id     TEXT NOT NULL,
  exercise_org_id UUID,                     -- NULL for global exercises
  sort_order      INT NOT NULL,
  superset_group  INT,                        -- NULL = standalone; same int = superset
  sets            INT NOT NULL DEFAULT 3,
  reps            TEXT NOT NULL DEFAULT '10', -- "8-10" or "30s" for time
  rest_seconds    INT NOT NULL DEFAULT 60,
  tempo           TEXT,                       -- e.g. "3-1-2-0"
  notes           TEXT,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (workout_id, sort_order)
);

-- ─────────────────────────────────────────────
-- ASSIGNMENTS
-- ─────────────────────────────────────────────

CREATE TABLE program_assignments (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  program_id      UUID NOT NULL REFERENCES programs(id),
  member_id       UUID NOT NULL REFERENCES members(id) ON DELETE CASCADE,
  assigned_by     UUID NOT NULL REFERENCES users(id),
  status          assignment_status NOT NULL DEFAULT 'active',
  start_date      DATE NOT NULL,
  end_date        DATE,
  schedule        JSONB NOT NULL DEFAULT '[]',
  -- schedule: [{ day_of_week: 1, workout_id: "uuid" }, ...]
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX program_assignments_member_idx ON program_assignments (member_id, status);

-- ─────────────────────────────────────────────
-- WORKOUT LOGS
-- ─────────────────────────────────────────────

CREATE TABLE workout_logs (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  member_id       UUID NOT NULL REFERENCES members(id) ON DELETE CASCADE,
  assignment_id   UUID REFERENCES program_assignments(id),
  workout_id      UUID REFERENCES workouts(id),
  status          workout_log_status NOT NULL DEFAULT 'in_progress',
  started_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  completed_at    TIMESTAMPTZ,
  duration_seconds INT,
  member_notes    TEXT,
  perceived_exertion INT,                     -- 1-10 session RPE
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE set_logs (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workout_log_id  UUID NOT NULL REFERENCES workout_logs(id) ON DELETE CASCADE,
  workout_exercise_id UUID REFERENCES workout_exercises(id),
  exercise_id     TEXT NOT NULL,
  set_number      INT NOT NULL,
  reps            INT,
  weight          DECIMAL(6,2),
  weight_unit     TEXT NOT NULL DEFAULT 'kg',
  rpe             INT,                        -- 1-10 per set
  is_warmup       BOOLEAN NOT NULL DEFAULT FALSE,
  is_pr           BOOLEAN NOT NULL DEFAULT FALSE,
  notes           TEXT,
  logged_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (workout_log_id, workout_exercise_id, set_number)
);

CREATE INDEX workout_logs_member_idx ON workout_logs (member_id, started_at DESC);
CREATE INDEX set_logs_exercise_idx ON set_logs (member_id, exercise_id);

-- ─────────────────────────────────────────────
-- AI
-- ─────────────────────────────────────────────

CREATE TABLE ai_generation_logs (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES organizations(id),
  requested_by    UUID NOT NULL REFERENCES users(id),
  member_id       UUID REFERENCES members(id),
  type            ai_generation_type NOT NULL,
  status          ai_generation_status NOT NULL DEFAULT 'pending',
  input_context   JSONB NOT NULL,
  output_draft    JSONB,
  validation_errors JSONB,
  model           TEXT,
  prompt_tokens   INT,
  completion_tokens INT,
  latency_ms      INT,
  approved_at     TIMESTAMPTZ,
  approved_by     UUID REFERENCES users(id),
  program_id      UUID REFERENCES programs(id),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ─────────────────────────────────────────────
-- MESSAGING
-- ─────────────────────────────────────────────

CREATE TABLE messages (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES organizations(id),
  sender_id       UUID NOT NULL,
  sender_type     TEXT NOT NULL,              -- 'trainer' | 'member'
  member_id       UUID NOT NULL REFERENCES members(id) ON DELETE CASCADE,
  body            TEXT NOT NULL,
  read_at         TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX messages_member_idx ON messages (member_id, created_at DESC);

-- ─────────────────────────────────────────────
-- ANALYTICS SNAPSHOTS (materialized daily)
-- ─────────────────────────────────────────────

CREATE TABLE daily_org_metrics (
  organization_id UUID NOT NULL REFERENCES organizations(id),
  date            DATE NOT NULL,
  active_members  INT NOT NULL DEFAULT 0,
  workouts_started INT NOT NULL DEFAULT 0,
  workouts_completed INT NOT NULL DEFAULT 0,
  ai_generations  INT NOT NULL DEFAULT 0,
  PRIMARY KEY (organization_id, date)
);

-- ─────────────────────────────────────────────
-- AUDIT
-- ─────────────────────────────────────────────

CREATE TABLE audit_logs (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID NOT NULL,
  actor_id        UUID,
  actor_type      TEXT NOT NULL,
  action          TEXT NOT NULL,
  resource_type   TEXT NOT NULL,
  resource_id     TEXT,
  metadata        JSONB NOT NULL DEFAULT '{}',
  ip_address      INET,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX audit_logs_org_idx ON audit_logs (organization_id, created_at DESC);
```

### 2.3 Key Indexes & Constraints

| Rule | Implementation |
|---|---|
| Tenant isolation | All queries include `organization_id` filter |
| Global vs custom exercises | `organization_id IS NULL` = platform catalog |
| Exercise reference integrity | Application-level check (exercise_id + org_id pair) |
| Soft delete members | `is_active = false`, retain logs |
| PR detection | Trigger or app logic on `set_logs` insert |

### 2.4 Search Vector Update Trigger

```sql
CREATE OR REPLACE FUNCTION exercises_search_vector_update() RETURNS trigger AS $$
BEGIN
  NEW.search_vector :=
    setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'A') ||
    setweight(to_tsvector('english', COALESCE(NEW.target, '')), 'B') ||
    setweight(to_tsvector('english', COALESCE(NEW.equipment, '')), 'B') ||
    setweight(to_tsvector('english', COALESCE(NEW.category, '')), 'C') ||
    setweight(to_tsvector('english', COALESCE(NEW.instructions->>'en', '')), 'D');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER exercises_search_vector_trigger
  BEFORE INSERT OR UPDATE ON exercises
  FOR EACH ROW EXECUTE FUNCTION exercises_search_vector_update();
```

---

## 3. REST API Specification

**Base URL:** `https://api.gymos.app/v1`  
**Format:** JSON  
**Auth:** `Authorization: Bearer <jwt>`  
**Tenant scope:** Derived from JWT `org_id` claim

### 3.1 Standard Response Envelope

```json
{
  "data": {},
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 1324
  },
  "error": null
}
```

Error response:

```json
{
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "equipment is required",
    "details": [{ "field": "equipment", "message": "required" }]
  }
}
```

### 3.2 Error Codes

| HTTP | Code | Description |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Invalid request body |
| 401 | `UNAUTHORIZED` | Missing or invalid token |
| 403 | `FORBIDDEN` | Insufficient role |
| 404 | `NOT_FOUND` | Resource not found |
| 409 | `CONFLICT` | Duplicate or state conflict |
| 422 | `AI_VALIDATION_FAILED` | AI output failed catalog validation |
| 429 | `RATE_LIMITED` | Too many requests |
| 402 | `QUOTA_EXCEEDED` | AI or member quota exceeded |

---

### 3.3 Auth Endpoints

#### `POST /auth/member/magic-link`

Request member login link.

```json
// Request
{ "email": "riley@example.com", "organization_slug": "ironworks-gym" }

// Response 200
{ "data": { "message": "Magic link sent" } }
```

#### `GET /auth/me`

```json
// Response 200 (trainer)
{
  "data": {
    "id": "uuid",
    "type": "user",
    "email": "sam@ironworks.com",
    "role": "trainer",
    "organization": { "id": "uuid", "name": "Ironworks Gym", "slug": "ironworks-gym" }
  }
}
```

---

### 3.4 Organization Endpoints

#### `GET /organizations/current`

#### `PATCH /organizations/current`

```json
// Request
{
  "name": "Ironworks Gym",
  "primary_color": "#FF4F00",
  "logo_url": "https://cdn.gymos.app/orgs/abc/logo.png"
}
```

#### `GET /organizations/current/locations`

#### `POST /organizations/current/locations`

```json
{
  "name": "Downtown",
  "timezone": "America/New_York",
  "equipment": ["barbell", "dumbbell", "cable", "body weight", "leverage machine"]
}
```

---

### 3.5 Exercise Endpoints

#### `GET /exercises`

Query parameters:

| Param | Type | Description |
|---|---|---|
| `category` | string | Body part filter |
| `equipment` | string | Equipment filter |
| `target` | string | Target muscle |
| `difficulty` | enum | beginner / intermediate / advanced |
| `location_id` | uuid | Auto-filter by location equipment |
| `q` | string | Keyword search |
| `page` | int | Default 1 |
| `per_page` | int | Default 20, max 100 |

```json
// Response 200
{
  "data": [
    {
      "id": "0025",
      "name": "barbell bench press",
      "category": "chest",
      "equipment": "barbell",
      "target": "pectorals",
      "secondary_muscles": ["triceps", "shoulders"],
      "difficulty": "intermediate",
      "image_url": "https://cdn.gymos.app/exercises/0025.jpg",
      "gif_url": "https://cdn.gymos.app/exercises/0025.gif"
    }
  ],
  "meta": { "page": 1, "per_page": 20, "total": 163 }
}
```

#### `GET /exercises/:id`

Full detail including `instructions`, `instruction_steps`, `contraindications`, `substitute_ids`.

#### `POST /exercises/search`

Semantic + keyword hybrid search.

```json
// Request
{
  "query": "chest exercise easy on shoulders",
  "location_id": "uuid",
  "limit": 10
}

// Response 200
{
  "data": [
    { "id": "0334", "name": "dumbbell lateral raise", "score": 0.89, "match_type": "semantic" }
  ]
}
```

#### `POST /exercises` (custom exercise)

Role: `trainer`, `manager`, `owner`

```json
{
  "name": "ironworks cable fly",
  "category": "chest",
  "equipment": "cable",
  "target": "pectorals",
  "difficulty": "beginner",
  "instructions": { "en": "..." },
  "image_url": "https://...",
  "gif_url": "https://..."
}
```

---

### 3.6 Member Endpoints

#### `GET /members`

Role: `trainer` (own clients), `manager`, `owner`

Query: `status=active|inactive`, `trainer_id`, `tier`, `q`, `page`

#### `POST /members`

```json
{
  "email": "riley@example.com",
  "first_name": "Riley",
  "last_name": "Chen",
  "tier": "pt_client",
  "location_id": "uuid",
  "trainer_id": "uuid",
  "profile": {
    "goal": "muscle_gain",
    "experience": "beginner",
    "days_per_week": 3,
    "session_minutes": 45,
    "injuries": ["shoulder_impingement"]
  }
}
```

#### `POST /members/import`

`Content-Type: multipart/form-data` — CSV file.

```csv
email,first_name,last_name,tier,trainer_email
riley@example.com,Riley,Chen,pt_client,sam@ironworks.com
```

Response: `{ "imported": 198, "failed": 2, "errors": [...] }`

#### `GET /members/:id`

Includes profile, active assignment, recent logs, trainer notes (staff only).

---

### 3.7 Program Endpoints

#### `POST /programs`

```json
{
  "name": "Riley — 3-Day Beginner Hypertrophy",
  "description": "Full body foundation program",
  "is_template": false,
  "days_per_week": 3,
  "workouts": [
    {
      "name": "Day A — Push",
      "day_index": 0,
      "estimated_minutes": 45,
      "exercises": [
        {
          "exercise_id": "0025",
          "sort_order": 0,
          "sets": 3,
          "reps": "8-10",
          "rest_seconds": 90,
          "notes": "Control the descent"
        }
      ]
    }
  ]
}
```

#### `GET /programs/:id`

Full nested structure: program → workouts → exercises (with exercise detail embedded).

#### `POST /programs/:id/assign`

```json
{
  "member_id": "uuid",
  "start_date": "2026-07-01",
  "schedule": [
    { "day_of_week": 1, "workout_id": "uuid" },
    { "day_of_week": 3, "workout_id": "uuid" },
    { "day_of_week": 5, "workout_id": "uuid" }
  ]
}
```

#### `POST /programs/:id/duplicate`

---

### 3.8 Member Workout Endpoints (Mobile)

#### `GET /me/workouts/today`

```json
{
  "data": {
    "assignment_id": "uuid",
    "workout": {
      "id": "uuid",
      "name": "Day A — Push",
      "estimated_minutes": 45,
      "exercises": [
        {
          "id": "uuid",
          "exercise": { "id": "0025", "name": "barbell bench press", "gif_url": "..." },
          "sets": 3,
          "reps": "8-10",
          "rest_seconds": 90,
          "notes": "Control the descent"
        }
      ]
    },
    "previous_best": {
      "0025": { "max_weight": 60, "max_reps": 10 }
    }
  }
}
```

#### `POST /me/workout-logs`

Start a workout session.

```json
{ "workout_id": "uuid", "assignment_id": "uuid" }
```

#### `PATCH /me/workout-logs/:id`

Log sets or complete.

```json
{
  "status": "completed",
  "perceived_exertion": 7,
  "member_notes": "Felt strong today",
  "sets": [
    {
      "workout_exercise_id": "uuid",
      "exercise_id": "0025",
      "set_number": 1,
      "reps": 10,
      "weight": 60,
      "weight_unit": "kg",
      "rpe": 7
    }
  ]
}
```

#### `GET /me/workout-logs`

History with pagination. Filter by date range.

#### `GET /me/workout-logs/:id`

Full session detail with all set logs.

---

### 3.9 AI Endpoints

#### `POST /ai/generate-workout`

Role: `trainer`, `manager`

```json
// Request
{
  "member_id": "uuid",
  "location_id": "uuid",
  "prompt": "45 minute push day, beginner, avoid overhead pressing",
  "constraints": {
    "duration_minutes": 45,
    "target_categories": ["chest", "shoulders", "upper arms"],
    "max_exercises": 6
  }
}

// Response 202 (async) or 200 (sync for MVP)
{
  "data": {
    "generation_id": "uuid",
    "status": "completed",
    "draft": {
      "name": "Push Day — Beginner",
      "estimated_minutes": 45,
      "rationale": "Selected chest and tricep focus with shoulder-friendly angles.",
      "exercises": [
        {
          "exercise_id": "0025",
          "exercise_name": "barbell bench press",
          "sets": 3,
          "reps": "10",
          "rest_seconds": 90,
          "notes": "Retract scapula before unracking."
        }
      ],
      "warnings": ["Avoid if acute shoulder pain"]
    }
  }
}
```

#### `POST /ai/generate-program`

```json
{
  "member_id": "uuid",
  "location_id": "uuid",
  "days_per_week": 3,
  "duration_weeks": 4,
  "goal": "muscle_gain",
  "prompt": "Full body emphasis, dumbbells and machines only"
}
```

#### `POST /ai/swap-exercise`

```json
{
  "member_id": "uuid",
  "exercise_id": "0451",
  "reason": "Shoulder pain on overhead movements",
  "workout_context": { "workout_id": "uuid" }
}
```

#### `POST /ai/generate-coach-notes`

Generate per-exercise cue text for an existing workout.

#### `POST /ai/:generation_id/approve`

```json
{
  "action": "approve",
  "edits": { "exercises": [...] }
}
```

Creates program from draft; links `ai_generation_logs.program_id`.

#### `POST /ai/:generation_id/reject`

---

### 3.10 Analytics Endpoints

#### `GET /analytics/overview`

Role: `owner`, `manager`

Query: `location_id`, `from`, `to`

```json
{
  "data": {
    "active_members_7d": 142,
    "active_members_30d": 198,
    "workouts_completed_7d": 387,
    "workout_completion_rate": 0.68,
    "at_risk_members": [
      { "id": "uuid", "name": "Riley Chen", "days_inactive": 10, "trainer": "Sam Torres" }
    ],
    "trainer_workload": [
      { "trainer_id": "uuid", "name": "Sam Torres", "client_count": 24, "active_clients_7d": 18 }
    ]
  }
}
```

---

### 3.11 Messaging Endpoints

#### `GET /members/:id/messages`

#### `POST /members/:id/messages`

```json
{ "body": "Great session yesterday — let's push weight on squats next time." }
```

---

### 3.12 Webhooks (Enterprise P2)

#### `POST /webhooks` (register)

Events: `workout.completed`, `member.inactive`, `program.assigned`, `ai.generation.approved`

---

## 4. Service Layer Design

### 4.1 Service Responsibilities

| Service | Responsibility |
|---|---|
| `OrganizationService` | CRUD org, branding, locations, equipment |
| `UserService` | Staff invites, roles, location access |
| `MemberService` | Member CRUD, import, profile, trainer assignment |
| `ExerciseCatalogService` | List, filter, search, custom exercises, embeddings |
| `ProgramService` | Program/workout CRUD, templates, assignment |
| `WorkoutLogService` | Session lifecycle, set logging, PR detection |
| `AIOrchestrationService` | Prompt build, LLM call, validate, approve |
| `AnalyticsService` | Aggregations, at-risk detection, snapshots |
| `NotificationService` | Email, push, in-app |
| `MediaService` | Upload, resize, CDN URL generation |
| `BillingService` | Stripe subscriptions, quota enforcement |

### 4.2 ExerciseCatalogService — Filter Logic

```typescript
async getFilteredCatalog(params: {
  organizationId: string;
  locationId: string;
  categories?: string[];
  excludeContraindications?: string[];
  equipmentOverride?: string[];
}): Promise<Exercise[]> {
  const locationEquipment = await getLocationEquipment(params.locationId);
  const allowedEquipment = params.equipmentOverride ?? locationEquipment;

  return db.query.exercises.findMany({
    where: and(
      or(
        isNull(exercises.organizationId),
        eq(exercises.organizationId, params.organizationId)
      ),
      eq(exercises.isActive, true),
      inArray(exercises.equipment, [...allowedEquipment, 'body weight']),
      params.categories?.length
        ? inArray(exercises.category, params.categories)
        : undefined,
      // Exclude exercises with matching contraindications
      params.excludeContraindications?.length
        ? not(arrayOverlap(exercises.contraindications, params.excludeContraindications))
        : undefined
    ),
  });
}
```

### 4.3 WorkoutLogService — PR Detection

```typescript
async detectPersonalRecord(
  memberId: string,
  exerciseId: string,
  weight: number,
  reps: number
): Promise<boolean> {
  const historical = await getMaxEstimated1RM(memberId, exerciseId);
  const current1RM = estimate1RM(weight, reps); // Epley formula
  return current1RM > historical;
}
```

---

## 5. State Machines

### 5.1 Program Assignment

```text
scheduled ──(start_date reached)──► active
active ──(end_date reached)──► completed
active ──(trainer pause)──► paused
paused ──(trainer resume)──► active
any ──(trainer cancel)──► cancelled
```

### 5.2 Workout Log

```text
in_progress ──(member completes)──► completed
in_progress ──(24h timeout / explicit abandon)──► abandoned
```

### 5.3 AI Generation

```text
pending ──(LLM success + validation pass)──► completed
pending ──(LLM fail or validation fail)──► failed
completed ──(trainer approve)──► approved
completed ──(trainer reject)──► rejected
approved ──(program created)──► [terminal]
```

---

## 6. AI Orchestration Service

### 6.1 Request Pipeline

```text
1. Receive request + auth
2. Check AI quota (org.ai_quota_used < org.ai_quota_monthly)
3. Load member profile + recent logs (last 8 weeks)
4. Load location equipment
5. Hard-filter catalog → typically 200-800 exercises
6. Optional: vector search top-30 by prompt embedding
7. Merge + dedupe → send ≤50 exercises to LLM
8. Call LLM with structured output schema
9. Validate all exercise_ids ∈ filtered catalog
10. Validate equipment + contraindications
11. Store in ai_generation_logs
12. Return draft to client
```

### 6.2 Validation Rules (Code)

```typescript
const validateAIWorkoutDraft = (
  draft: AIWorkoutDraft,
  catalog: Exercise[],
  memberProfile: MemberProfile,
  locationEquipment: string[]
): ValidationResult => {
  const catalogIds = new Set(catalog.map(e => e.id));
  const errors: string[] = [];

  for (const ex of draft.exercises) {
    if (!catalogIds.has(ex.exercise_id)) {
      errors.push(`Unknown exercise_id: ${ex.exercise_id}`);
    }
    const exercise = catalog.find(e => e.id === ex.exercise_id);
    if (exercise) {
      if (!locationEquipment.includes(exercise.equipment) && exercise.equipment !== 'body weight') {
        errors.push(`${ex.exercise_id} requires ${exercise.equipment}, not available at location`);
      }
      const injuryOverlap = memberProfile.injuries.filter(i =>
        exercise.contraindications.includes(i)
      );
      if (injuryOverlap.length > 0) {
        errors.push(`${ex.exercise_id} contraindicated for: ${injuryOverlap.join(', ')}`);
      }
    }
  }

  if (draft.exercises.length < 3) errors.push('Minimum 3 exercises required');
  if (draft.exercises.length > 12) errors.push('Maximum 12 exercises exceeded');

  return { valid: errors.length === 0, errors };
};
```

### 6.3 Retry Strategy

| Failure | Action |
|---|---|
| Invalid JSON from LLM | Retry once with "return valid JSON only" |
| Unknown exercise_id | Retry once with explicit ID list |
| Second failure | Return 422 + fallback to rule-based template |
| LLM timeout (>15s) | Queue async job, return 202 |

---

## 7. Authentication & Authorization

### 7.1 JWT Claims

```json
{
  "sub": "user-uuid",
  "type": "user",
  "org_id": "org-uuid",
  "role": "trainer",
  "location_ids": ["uuid1", "uuid2"],
  "exp": 1234567890
}
```

Member JWT:

```json
{
  "sub": "member-uuid",
  "type": "member",
  "org_id": "org-uuid",
  "exp": 1234567890
}
```

### 7.2 Middleware Chain

```text
Request → RateLimit → Auth → TenantScope → RBAC → Handler
```

### 7.3 RBAC Policy Examples

```typescript
const policies = {
  'programs:assign': ['owner', 'manager', 'trainer'],
  'analytics:overview': ['owner', 'manager'],
  'billing:manage': ['owner'],
  'ai:generate': ['owner', 'manager', 'trainer'],
  'members:import': ['owner', 'manager'],
};
```

Trainer client scope: trainers can only access members where `trainer_assignments.trainer_id = current_user.id` unless role is `manager` or `owner`.

---

## 8. Event System & Webhooks

### 8.1 Internal Events (BullMQ)

| Event | Consumers |
|---|---|
| `workout.completed` | Analytics snapshot, trainer notification, PR celebration push |
| `member.created` | Welcome email, onboarding checklist |
| `program.assigned` | Push notification to member |
| `member.inactive` | Trainer alert (after 7 days) |
| `ai.generation.completed` | Audit log |
| `org.quota.warning` | Email to owner at 80% AI quota |

### 8.2 Webhook Payload Example

```json
{
  "id": "evt_uuid",
  "type": "workout.completed",
  "organization_id": "org_uuid",
  "created_at": "2026-06-28T10:00:00Z",
  "data": {
    "member_id": "uuid",
    "workout_log_id": "uuid",
    "duration_seconds": 2340
  }
}
```

---

## 9. Caching Strategy

| Key | TTL | Invalidation |
|---|---|---|
| `org:{id}:branding` | 1 hour | On PATCH org |
| `exercises:global:list` | 24 hours | On import/update |
| `exercises:{id}` | 1 hour | On update |
| `member:{id}:today_workout` | 5 min | On assignment change |
| `analytics:{org_id}:{date}` | 1 hour | Daily cron rebuild |

Redis also used for:
- Rate limiting (100 req/min per user)
- BullMQ job queues
- Session refresh token blacklist

---

## 10. Deployment & Infrastructure

### 10.1 Environments

| Env | Purpose |
|---|---|
| `development` | Local Docker Compose |
| `staging` | Pre-production, seeded data |
| `production` | Live customer traffic |

### 10.2 Docker Compose (Local)

```yaml
services:
  postgres:
    image: pgvector/pgvector:pg16
    ports: ["5432:5432"]
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
  api:
    build: ./apps/api
    ports: ["3001:3001"]
    depends_on: [postgres, redis]
  web:
    build: ./apps/web
    ports: ["3000:3000"]
```

### 10.3 Production Topology

| Service | Host |
|---|---|
| API | Railway / Fly.io (2+ instances) |
| Worker | Railway (1+ instances) |
| Web | Vercel |
| DB | Supabase / Neon / RDS |
| Redis | Upstash |
| Media CDN | Cloudflare |
| Monitoring | Sentry + Grafana Cloud |

### 10.4 CI/CD Pipeline

```text
PR opened → lint + typecheck + unit tests
         → integration tests (Testcontainers Postgres)
         → preview deploy (Vercel + Railway preview)
Merge to main → staging deploy → smoke tests
Release tag → production deploy → health check
```

---

## 11. Testing Strategy

| Layer | Tool | Coverage target |
|---|---|---|
| Unit | Vitest | 80% business logic |
| Integration | Vitest + Testcontainers | All API routes |
| E2E Web | Playwright | Critical trainer flows |
| E2E Mobile | Detox | Workout complete flow |
| AI | Snapshot tests on validation | 100% validation rules |
| Load | k6 | 200 concurrent users per gym |

### 11.1 Critical E2E Scenarios

1. Trainer creates program → assigns → member completes → trainer sees log
2. AI generates workout → trainer approves → member sees workout
3. Member import 200 rows → assign template → 5 members complete workouts
4. At-risk member alert fires after 7 days inactive

---

## 12. Migration & Data Import

### 12.1 Import from `exercises.json`

```typescript
// scripts/import-exercises.ts
for (const ex of exercisesJson) {
  await db.insert(exercises).values({
    id: ex.id,
    organizationId: null,
    name: ex.name,
    category: ex.category,
    bodyPart: ex.body_part,
    equipment: ex.equipment,
    target: ex.target,
    secondaryMuscles: ex.secondary_muscles,
    instructions: ex.instructions,
    instructionSteps: ex.instruction_steps,
    imageUrl: cdnUrl(ex.image),
    gifUrl: cdnUrl(ex.gif_url),
    difficulty: inferDifficulty(ex),       // rule-based initial tag
    contraindications: [],                 // manual curation later
    substituteIds: [],
  }).onConflictDoNothing();
}
```

### 12.2 Media Migration

1. Upload `images/` and `videos/` to R2/S3
2. Rewrite URLs in DB to CDN paths
3. Generate WebP thumbnails (optional optimization)

### 12.3 Embedding Generation

Batch job: embed all exercises → `exercise_embeddings` table. Re-run on content update.

---

*End of Technical Specification*
