# AI Prompt Library — GymOS

| Field | Value |
|---|---|
| **Version** | 1.0 |
| **Status** | Draft |
| **Companion to** | [PRD](./PRD-B2B-Gym-AI-Platform.md), [Technical Spec](./TECHNICAL-SPECIFICATION.md) |
| **Last updated** | 2026-06-28 |

---

## Table of Contents

1. [Design Principles](#1-design-principles)
2. [Shared System Prompt](#2-shared-system-prompt)
3. [Prompt: Single Workout Generation](#3-prompt-single-workout-generation)
4. [Prompt: Multi-Day Program Generation](#4-prompt-multi-day-program-generation)
5. [Prompt: Exercise Swap](#5-prompt-exercise-swap)
6. [Prompt: Semantic Exercise Search](#6-prompt-semantic-exercise-search)
7. [Prompt: Coach Notes Generation](#7-prompt-coach-notes-generation)
8. [Prompt: Adherence Summary](#8-prompt-adherence-summary)
9. [Prompt: Next-Week Adjustment](#9-prompt-next-week-adjustment)
10. [Prompt: Re-engagement Message](#10-prompt-re-engagement-message)
11. [Output Schemas (JSON Schema)](#11-output-schemas-json-schema)
12. [Validation & Post-Processing](#12-validation--post-processing)
13. [Model Configuration](#13-model-configuration)
14. [Testing & Evaluation](#14-testing--evaluation)

---

## 1. Design Principles

1. **Catalog-bound** — The model receives a filtered JSON array of allowed exercises and must only use `id` values from that array.
2. **Constraints before creativity** — Hard filters (equipment, injuries) are applied in code; the prompt reinforces them.
3. **Structured output only** — All production prompts use JSON schema mode or tool calling; no free-form workout plans.
4. **Low temperature** — 0.2–0.4 for generation; consistency over variety.
5. **Explicit failure mode** — If constraints cannot be met, return `warnings` and fewer exercises rather than inventing alternatives.
6. **No medical claims** — Never diagnose; use "consider avoiding" language for injuries.

---

## 2. Shared System Prompt

Used as the `system` message for all generation prompts.

```text
You are GymOS AI Copilot, an expert strength and conditioning assistant embedded in a gym management platform.

RULES (non-negotiable):
1. You may ONLY recommend exercises whose "id" appears in the CATALOG provided in the user message.
2. NEVER invent exercise names, IDs, or equipment not in the catalog.
3. NEVER provide medical diagnoses or tell users to ignore pain.
4. If a constraint cannot be satisfied with the catalog, explain in "warnings" and do your best.
5. Return ONLY valid JSON matching the requested schema. No markdown, no commentary outside JSON.
6. Use evidence-based programming: appropriate volume, rest periods, and exercise order (compound before isolation).
7. Respect injury/contraindication tags — exclude flagged exercises entirely.
8. Match the member's experience level for volume and complexity.
9. All "reps" values are strings: "10", "8-12", "30s", "AMRAP".
10. Order exercises logically: large compound movements first, isolation last.

EXPERIENCE GUIDELINES:
- Beginner: 3-4 exercises, 3 sets, 60-90s rest, machines/bodyweight preferred
- Intermediate: 5-6 exercises, 3-4 sets, 60-120s rest
- Advanced: 6-8 exercises, 3-5 sets, variable rest, include complexity

You write like a professional trainer: concise notes, actionable cues, no fluff.
```

---

## 3. Prompt: Single Workout Generation

**Feature ID:** AI-002  
**Endpoint:** `POST /ai/generate-workout`

### 3.1 User Message Template

```text
Generate a single workout session.

MEMBER PROFILE:
- Goal: {{goal}}
- Experience: {{experience}}
- Injuries/contraindications: {{injuries}}
- Avoid exercises: {{avoid_exercises}}
- Recent adherence: {{adherence_summary}}

REQUEST:
{{trainer_prompt}}

CONSTRAINTS:
- Duration: {{duration_minutes}} minutes
- Target body parts: {{target_categories}}
- Maximum exercises: {{max_exercises}}
- Available equipment at location: {{equipment_list}}

CATALOG (use ONLY these exercises):
{{catalog_json}}

Return JSON matching schema "workout_draft_v1".
```

### 3.2 Example Populated Prompt

```text
Generate a single workout session.

MEMBER PROFILE:
- Goal: muscle_gain
- Experience: beginner
- Injuries/contraindications: ["shoulder_impingement"]
- Avoid exercises: []
- Recent adherence: Completed 2 of 3 workouts last week. Skipped leg day.

REQUEST:
45 minute push day, focus chest and triceps, avoid overhead pressing

CONSTRAINTS:
- Duration: 45 minutes
- Target body parts: ["chest", "upper arms", "shoulders"]
- Maximum exercises: 6
- Available equipment at location: ["barbell", "dumbbell", "cable", "body weight", "leverage machine"]

CATALOG (use ONLY these exercises):
[
  {"id":"0025","name":"barbell bench press","category":"chest","equipment":"barbell","target":"pectorals","difficulty":"intermediate","contraindications":[]},
  {"id":"0314","name":"dumbbell bench press","category":"chest","equipment":"dumbbell","target":"pectorals","difficulty":"beginner","contraindications":[]},
  ...
]

Return JSON matching schema "workout_draft_v1".
```

### 3.3 Expected Output

```json
{
  "name": "Push Day — Beginner",
  "estimated_minutes": 45,
  "rationale": "Chest and tricep emphasis with shoulder-friendly pressing angles. Compound pressing first, isolation finish.",
  "exercises": [
    {
      "exercise_id": "0314",
      "sets": 3,
      "reps": "10",
      "rest_seconds": 90,
      "notes": "Keep shoulder blades pinched together. Lower dumbbells to chest level with control."
    },
    {
      "exercise_id": "0251",
      "sets": 3,
      "reps": "12",
      "rest_seconds": 60,
      "notes": "Squeeze at the bottom. Avoid flaring elbows past 45 degrees."
    }
  ],
  "warnings": [
    "Excluded overhead pressing due to shoulder impingement.",
    "Member skipped leg day last week — consider scheduling legs soon."
  ],
  "confidence": "high"
}
```

---

## 4. Prompt: Multi-Day Program Generation

**Feature ID:** AI-001  
**Endpoint:** `POST /ai/generate-program`

### 4.1 User Message Template

```text
Generate a complete training program.

MEMBER PROFILE:
- Goal: {{goal}}
- Experience: {{experience}}
- Injuries/contraindications: {{injuries}}
- Days per week available: {{days_per_week}}
- Session duration: {{session_minutes}} minutes

REQUEST:
{{trainer_prompt}}

CONSTRAINTS:
- Program duration: {{duration_weeks}} weeks
- Training days per week: {{days_per_week}}
- Available equipment: {{equipment_list}}
- Split preference: {{split_type}}

CATALOG (use ONLY these exercises):
{{catalog_json}}

PROGRAMMING RULES:
- Each training day should have 4-7 exercises
- Vary movement patterns across the week
- Week 1 should be conservative volume (intro week)
- Do not repeat the exact same exercise on consecutive days
- Include at least one pulling and one pushing day if 3+ days

Return JSON matching schema "program_draft_v1".
```

### 4.2 Expected Output Schema

```json
{
  "name": "4-Week Beginner Hypertrophy — 3 Day",
  "description": "Full body split emphasizing movement quality and progressive volume.",
  "duration_weeks": 4,
  "days_per_week": 3,
  "rationale": "Three-day full body allows adequate recovery for a beginner while hitting all major patterns.",
  "sessions": [
    {
      "name": "Day A — Push Focus",
      "day_index": 0,
      "estimated_minutes": 45,
      "exercises": [
        {
          "exercise_id": "0314",
          "sets": 3,
          "reps": "10",
          "rest_seconds": 90,
          "notes": "Focus on form over weight."
        }
      ]
    },
    {
      "name": "Day B — Pull Focus",
      "day_index": 1,
      "estimated_minutes": 45,
      "exercises": []
    },
    {
      "name": "Day C — Legs Focus",
      "day_index": 2,
      "estimated_minutes": 50,
      "exercises": []
    }
  ],
  "weekly_progression": "Add 1 set to primary compound each week, or increase reps within range.",
  "warnings": [],
  "confidence": "high"
}
```

---

## 5. Prompt: Exercise Swap

**Feature ID:** AI-004  
**Endpoint:** `POST /ai/swap-exercise`

### 5.1 User Message Template

```text
Find a replacement exercise.

EXERCISE TO REPLACE:
{{current_exercise_json}}

REASON FOR SWAP:
{{reason}}

MEMBER PROFILE:
- Injuries: {{injuries}}
- Experience: {{experience}}

WORKOUT CONTEXT:
- Other exercises in this session: {{session_exercise_ids}}
- Session focus: {{session_name}}

CONSTRAINTS:
- Must target similar muscle groups: {{target_muscles}}
- Available equipment: {{equipment_list}}
- Do NOT duplicate exercises already in the session

CATALOG (use ONLY these exercises):
{{catalog_json}}

Return JSON matching schema "exercise_swap_v1".
Provide 1 primary replacement and up to 2 alternatives.
```

### 5.2 Expected Output

```json
{
  "primary": {
    "exercise_id": "0314",
    "name": "dumbbell bench press",
    "sets": 3,
    "reps": "10",
    "rest_seconds": 90,
    "notes": "Neutral grip reduces shoulder stress compared to overhead pressing.",
    "swap_rationale": "Maintains chest stimulus while avoiding overhead shoulder position."
  },
  "alternatives": [
    {
      "exercise_id": "0251",
      "name": "cable chest fly",
      "swap_rationale": "Isolation alternative with minimal shoulder involvement."
    }
  ],
  "warnings": []
}
```

---

## 6. Prompt: Semantic Exercise Search

**Feature ID:** AI-003  
**Endpoint:** `POST /exercises/search`

**Note:** Primary retrieval uses pgvector embeddings. This prompt is a **reranker** for top-20 vector results.

### 6.1 User Message Template

```text
Rank these exercises by relevance to the search query.

QUERY: "{{query}}"

MEMBER CONTEXT:
- Injuries: {{injuries}}
- Equipment available: {{equipment_list}}

CANDIDATE EXERCISES:
{{candidates_json}}

Return JSON matching schema "search_rerank_v1".
Score each 0.0-1.0. Exclude any that conflict with injuries.
```

### 6.2 Expected Output

```json
{
  "results": [
    { "exercise_id": "0251", "score": 0.95, "reason": "Cable chest fly — low shoulder stress, matches query." },
    { "exercise_id": "0314", "score": 0.88, "reason": "Dumbbell bench — accessible chest compound." }
  ]
}
```

---

## 7. Prompt: Coach Notes Generation

**Feature ID:** AI-005  
**Endpoint:** `POST /ai/generate-coach-notes`

### 7.1 User Message Template

```text
Write brief coaching cues for each exercise in this workout.

MEMBER EXPERIENCE: {{experience}}

EXERCISES:
{{exercises_with_metadata_json}}

RULES:
- Max 2 sentences per exercise
- Focus on form cues, not anatomy lectures
- Adjust language for experience level (simpler for beginners)
- Do NOT change sets/reps — only write "notes"

Return JSON matching schema "coach_notes_v1".
```

### 7.2 Expected Output

```json
{
  "notes": [
    {
      "exercise_id": "0025",
      "notes": "Retract and depress your shoulder blades before unracking. Lower the bar to mid-chest with control — don't bounce."
    },
    {
      "exercise_id": "0294",
      "notes": "Pin your elbows to your sides. Curl without swinging your body."
    }
  ]
}
```

---

## 8. Prompt: Adherence Summary

**Feature ID:** AI-007  
**Endpoint:** Internal (trainer dashboard)

### 8.1 User Message Template

```text
Summarize this member's training adherence for their trainer.

MEMBER: {{member_name}}
PERIOD: Last {{days}} days

SCHEDULED WORKOUTS: {{scheduled_count}}
COMPLETED: {{completed_count}}
SKIPPED/MISSED: {{missed_count}}

WORKOUT LOG:
{{workout_log_json}}

PATTERNS TO ANALYZE:
- Which days/types are skipped most?
- Is volume trending up or down?
- Any exercises consistently underperformed vs prescription?
- Streak information

Return JSON matching schema "adherence_summary_v1".
Write for a trainer audience — actionable, not judgmental.
```

### 8.2 Expected Output

```json
{
  "summary": "Riley completed 3 of 5 scheduled workouts in the last 14 days. Push days are consistent; both leg days were skipped.",
  "highlights": [
    "Bench press progressing well: 55kg → 60kg over 2 weeks.",
    "Strong attendance on Mon/Wed sessions."
  ],
  "concerns": [
    "Skipped both Friday leg sessions — may indicate motivation or scheduling issue.",
    "Cable fly reps dropped on last session (12 → 8) — possible fatigue."
  ],
  "recommendations": [
    "Consider shorter leg sessions (30 min) to reduce barrier.",
    "Send a check-in message about Friday scheduling.",
    "Maintain current upper body progression."
  ],
  "adherence_score": 0.6
}
```

---

## 9. Prompt: Next-Week Adjustment

**Feature ID:** AI-008  
**Endpoint:** `POST /ai/adjust-program` (P2)

### 9.1 User Message Template

```text
Suggest adjustments to next week's training based on performance data.

CURRENT PROGRAM:
{{program_json}}

LAST WEEK LOGS:
{{workout_logs_json}}

MEMBER PROFILE:
- Goal: {{goal}}
- Experience: {{experience}}

ADJUSTMENT RULES:
- If member completed all sessions with RPE < 7: suggest +1 set or +2.5% weight on primary lifts
- If member missed 2+ sessions: maintain or reduce volume, do not increase
- If member reported pain in notes: flag for trainer review, suggest swaps
- If exercise reps consistently below target: maintain weight, do not progress
- Never auto-increase more than 10% week over week

CATALOG (for any swap suggestions):
{{catalog_json}}

Return JSON matching schema "program_adjustment_v1".
All changes are SUGGESTIONS — trainer must approve.
```

### 9.2 Expected Output

```json
{
  "adjustments": [
    {
      "type": "increase_weight",
      "exercise_id": "0314",
      "current": "55kg × 10",
      "suggested": "57.5kg × 10",
      "rationale": "Completed all sets at RPE 6-7 with good form."
    },
    {
      "type": "reduce_volume",
      "workout_id": "uuid",
      "change": "Reduce leg day from 6 to 5 exercises",
      "rationale": "Member skipped last leg day — lower barrier to completion."
    }
  ],
  "warnings": [],
  "overall_recommendation": "Slight upper body progression. Simplify leg day to improve adherence."
}
```

---

## 10. Prompt: Re-engagement Message

**Feature ID:** AI-010  
**Endpoint:** Internal (at-risk alert flow)

### 10.1 User Message Template

```text
Draft a brief re-engagement message from a trainer to their gym member.

TRAINER NAME: {{trainer_name}}
MEMBER NAME: {{member_name}}
DAYS INACTIVE: {{days_inactive}}
LAST WORKOUT: {{last_workout_name}} on {{last_workout_date}}
CURRENT PROGRAM: {{program_name}}

TONE: Encouraging, not guilt-inducing. Professional but warm.
LENGTH: 2-3 sentences max.
Do NOT mention specific medical conditions.
Include a simple call to action (come in this week, try a short session).

Return JSON matching schema "message_draft_v1".
```

### 10.2 Expected Output

```json
{
  "subject": "Let's get back on track",
  "body": "Hey Riley, I noticed it's been about 10 days since your last Push Day session — no worries, life happens! How about a quick 30-minute session this week? I've got a lighter version ready for you. Let me know what day works.",
  "suggested_workout_modification": "Reduce to 4 exercises, 30 min"
}
```

---

## 11. Output Schemas (JSON Schema)

### 11.1 `workout_draft_v1`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["name", "estimated_minutes", "rationale", "exercises", "warnings", "confidence"],
  "properties": {
    "name": { "type": "string", "maxLength": 100 },
    "estimated_minutes": { "type": "integer", "minimum": 15, "maximum": 120 },
    "rationale": { "type": "string", "maxLength": 500 },
    "exercises": {
      "type": "array",
      "minItems": 3,
      "maxItems": 12,
      "items": {
        "type": "object",
        "required": ["exercise_id", "sets", "reps", "rest_seconds", "notes"],
        "properties": {
          "exercise_id": { "type": "string" },
          "sets": { "type": "integer", "minimum": 1, "maximum": 10 },
          "reps": { "type": "string" },
          "rest_seconds": { "type": "integer", "minimum": 0, "maximum": 300 },
          "notes": { "type": "string", "maxLength": 300 }
        }
      }
    },
    "warnings": { "type": "array", "items": { "type": "string" } },
    "confidence": { "type": "string", "enum": ["high", "medium", "low"] }
  }
}
```

### 11.2 `program_draft_v1`

Extends `workout_draft_v1` with `sessions[]` array, `duration_weeks`, `days_per_week`, `weekly_progression`.

### 11.3 `exercise_swap_v1`

Requires `primary` object + `alternatives` array (0–2 items).

### 11.4 `coach_notes_v1`

```json
{
  "type": "object",
  "required": ["notes"],
  "properties": {
    "notes": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["exercise_id", "notes"],
        "properties": {
          "exercise_id": { "type": "string" },
          "notes": { "type": "string", "maxLength": 300 }
        }
      }
    }
  }
}
```

---

## 12. Validation & Post-Processing

### 12.1 Post-LLM Pipeline (pseudocode)

```typescript
async function processAIResponse(raw: string, context: AIContext) {
  // 1. Parse JSON
  const draft = JSON.parse(raw);

  // 2. Schema validate (AJV)
  validateSchema(draft, context.expectedSchema);

  // 3. Catalog validate
  const validation = validateAIWorkoutDraft(draft, context.catalog, context.profile, context.equipment);
  if (!validation.valid) {
    if (context.retryCount < 1) {
      return retryWithErrors(context, validation.errors);
    }
    throw new AIValidationError(validation.errors);
  }

  // 4. Enrich with exercise metadata (names, media URLs)
  const enriched = enrichDraftWithExerciseDetails(draft, context.catalog);

  // 5. Estimate duration (sanity check)
  const estimatedDuration = estimateWorkoutDuration(enriched);
  if (Math.abs(estimatedDuration - draft.estimated_minutes) > 15) {
    enriched.warnings.push(`Estimated duration is ~${estimatedDuration} min, not ${draft.estimated_minutes} min.`);
  }

  // 6. Log
  await logAIGeneration(context, enriched);

  return enriched;
}
```

### 12.2 Duration Estimation Formula

```text
per_exercise_time = (sets × (avg_reps × 3 seconds + rest_seconds)) + 60 seconds transition
total = sum(per_exercise_time) + 5 minutes warmup
```

### 12.3 Retry Prompt (on validation failure)

```text
Your previous response contained errors:
{{validation_errors}}

You MUST fix these errors and return valid JSON.
Remember: only use exercise IDs from the CATALOG.
CATALOG:
{{catalog_json}}

Return corrected JSON matching schema "{{schema_name}}".
```

---

## 13. Model Configuration

| Feature | Model | Temperature | Max tokens | Structured output |
|---|---|---|---|---|
| Single workout | gpt-4o / claude-sonnet-4 | 0.3 | 2000 | JSON schema |
| Program generation | gpt-4o / claude-sonnet-4 | 0.3 | 4000 | JSON schema |
| Exercise swap | gpt-4o-mini / claude-haiku | 0.2 | 800 | JSON schema |
| Coach notes | gpt-4o-mini | 0.4 | 1500 | JSON schema |
| Adherence summary | gpt-4o-mini | 0.3 | 1000 | JSON schema |
| Search rerank | gpt-4o-mini | 0.1 | 500 | JSON schema |
| Re-engagement message | gpt-4o-mini | 0.5 | 300 | JSON schema |

### 13.1 Embedding Configuration

| Field | Value |
|---|---|
| Model | `text-embedding-3-small` |
| Dimensions | 1536 |
| Input template | `{name} \| {category} \| {equipment} \| {target} \| {secondary_muscles joined} \| {instructions.en first 200 chars}` |

### 13.2 Cost Estimates (per 1000 gyms, monthly)

| Feature | Calls/mo | Est. cost |
|---|---|---|
| Workout generation | 15,000 | ~$45 |
| Program generation | 3,000 | ~$36 |
| Swaps + notes | 10,000 | ~$8 |
| Embeddings (one-time) | 1,324 | ~$0.02 |
| **Total AI API** | | **~$90–150/mo** |

Well within margin at $349/mo Pro tier.

---

## 14. Testing & Evaluation

### 14.1 Automated Tests

| Test | Pass criteria |
|---|---|
| Schema validation | 100% of outputs pass JSON schema |
| Catalog containment | 0% exercise_ids outside catalog |
| Equipment compliance | 0% exercises requiring unavailable equipment |
| Contraindication compliance | 0% flagged exercises for known injuries |
| Minimum exercise count | ≥ 3 exercises per workout |
| No duplicates in session | 0% duplicate exercise_ids per workout |

### 14.2 Golden Set Evaluation

Maintain 50 test cases:

```json
{
  "id": "test_001",
  "input": {
    "prompt": "30 min bodyweight leg workout, beginner",
    "profile": { "experience": "beginner", "injuries": [] },
    "equipment": ["body weight"]
  },
  "expected": {
    "min_exercises": 4,
    "max_exercises": 6,
    "must_include_categories": ["upper legs"],
    "must_not_include_equipment": ["barbell", "dumbbell"]
  }
}
```

Run on every prompt/model change. Target: **≥ 95% pass rate**.

### 14.3 Human Evaluation Rubric (trainer review)

| Criterion | Score 1-5 |
|---|---|
| Exercise selection appropriateness | |
| Volume/rep range suitability | |
| Exercise order logic | |
| Notes quality and accuracy | |
| Injury constraint respect | |
| Overall usability without edits | |

Target: average ≥ 4.0 after trainer edits are accounted for.

---

*End of AI Prompt Library*
