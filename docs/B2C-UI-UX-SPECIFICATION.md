# B2C UI/UX Specification — RepAI

| Field | Value |
|---|---|
| **Version** | 1.0 |
| **Status** | Draft |
| **Companion** | [B2C-PRD.md](./B2C-PRD.md) |
| **Last updated** | 2026-06-28 |

---

## 1. Design Direction

### 1.1 Brand Personality

- **Energetic but calm** — not aggressive "beast mode" gym bro
- **Trustworthy** — clean layouts, no clutter, professional coach feel
- **Motivating** — celebration moments, streaks, progress
- **Accessible** — beginners should never feel intimidated

### 1.2 Visual Identity

| Token | Value |
|---|---|
| Primary | `#FF4F00` (energetic orange) |
| Background | `#0A0A0B` (dark mode default) |
| Surface | `#1A1A1D` |
| Text primary | `#FFFFFF` |
| Text secondary | `#A1A1AA` |
| Success | `#22C55E` |
| Accent gradient | `#FF4F00` → `#FF8C00` |

**Default theme:** Dark mode (gym environment, OLED-friendly). Light mode P1.

### 1.3 Typography

- **Display / headlines:** SF Pro Display / Inter — bold, tight tracking
- **Body:** SF Pro Text / Inter — 16px minimum on mobile
- **Numbers (stats, timers):** Tabular figures, 24–48px

---

## 2. Information Architecture

```text
/onboarding (6 screens + generating)
/paywall
/(tabs)
  /home
  /program
  /progress
  /coach
  /profile
/workout/[id]           preview
/workout/[id]/active     player
/workout/[id]/summary    completion
/exercises/[id]          detail
/settings
```

---

## 3. Onboarding Flow

### 3.1 Design Pattern

Full-screen cards, one question per screen, progress dots at top, swipe or "Continue" CTA. No back button on screen 1; back arrow on screens 2–6.

---

### Screen 1: Goal

```
┌─────────────────────────────────────┐
│  ●○○○○○                              │
│                                     │
│  What's your                        │
│  main goal?                         │
│                                     │
│  We'll build your plan around it    │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 💪 Build muscle              │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │ 🔥 Lose fat                  │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │ ⚡ Get stronger               │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │ ❤️ General fitness           │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │ 🏃 Improve endurance         │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

**Interaction:** Single select; selected card gets orange border + checkmark. Auto-advance on tap (300ms delay).

---

### Screen 2: Experience

```
│  How experienced are you?           │
│  No judgment — be honest            │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 🌱 Beginner                  │   │
│  │ New to structured training   │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │ 📈 Intermediate              │   │
│  │ 6+ months consistent         │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │ 🏆 Advanced                  │   │
│  │ 2+ years, know the basics    │   │
│  └─────────────────────────────┘   │
```

---

### Screen 3: Schedule

**Days per week:** Horizontal pill selector `2` `3` `4` `5` `6`

**Session length:** Cards — `20 min` `30 min` `45 min` `60 min`

---

### Screen 4: Equipment

Multi-select grid with icons:

| Icon | Label |
|---|---|
| 🧘 | Bodyweight only |
| 🏋️ | Dumbbells |
| 📊 | Barbell |
| 🏢 | Full gym |
| ➕ | Resistance bands |
| 🔧 | Pull-up bar |

**Default pre-selected:** Bodyweight + Dumbbells (launch wedge).

---

### Screen 5: Injuries

```
│  Any injuries or areas            │
│  to avoid?                        │
│                                     │
│  [Shoulder] [Knee] [Lower back]    │
│  [Wrist] [Neck] [Hip]              │
│                                     │
│  ┌─────────────────────────────┐ │
│  │ Anything else? (optional)    │ │
│  └─────────────────────────────┘ │
│                                     │
│  [ None — I'm good to go ]         │
```

---

### Screen 6: Name (optional)

```
│  What should Coach Rep call you?   │
│                                     │
│  ┌─────────────────────────────┐ │
│  │ Maya                          │ │
│  └─────────────────────────────┘ │
│                                     │
│  [ Build my plan → ]               │
```

---

### Screen 7: Generating (loading)

```
│                                     │
│         ✨                          │
│                                     │
│  Building your plan...              │
│                                     │
│  ████████████░░░░  75%              │
│                                     │
│  Selecting exercises for your       │
│  dumbbells...                       │
│                                     │
│  (animated exercise thumbnails      │
│   cycling in background)            │
```

Duration: 5–10 seconds. Never fake longer than actual API call.

---

### Screen 8: Plan Preview → Paywall

```
│  Your plan is ready, Maya! 🎉      │
│                                     │
│  4-Week Dumbbell Builder            │
│  3 days/week · 30 min sessions      │
│                                     │
│  Mon — Full Body A                  │
│  Wed — Full Body B                  │
│  Fri — Full Body C                  │
│                                     │
│  [Preview Day A exercises ▼]        │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  Start 7-day free trial      │   │
│  │  Then $12.99/mo · Cancel anytime│  │
│  └─────────────────────────────┘   │
│                                     │
│  [ See all plans ]                  │
│  Continue with 3 free workouts      │
```

**Key UX:** User sees their personalized plan BEFORE paywall (sunk cost). "Continue with 3 free workouts" is subtle text link below CTA.

---

## 4. Paywall

```
┌─────────────────────────────────────┐
│  ✕                                  │
│                                     │
│  Train smarter with Coach Rep       │
│                                     │
│  ✓ Unlimited AI workouts            │
│  ✓ Plan adapts to your progress     │
│  ✓ 1,300+ exercise demos            │
│  ✓ Streaks & progress tracking      │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  ANNUAL — BEST VALUE         │   │
│  │  $6.67/mo · $79.99/year      │   │
│  │  Save 48%                    │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │  Monthly — $12.99/mo         │   │
│  └─────────────────────────────┘   │
│                                     │
│  [ Start 7-Day Free Trial ]         │
│                                     │
│  Restore purchases · Terms · Privacy│
└─────────────────────────────────────┘
```

Annual plan pre-selected. Orange border on selected plan.

---

## 5. Home Tab

```
┌─────────────────────────────────────┐
│  Good morning, Maya     🔥 5 streak │
├─────────────────────────────────────┤
│  ┌─────────────────────────────────┐│
│  │  TODAY                          ││
│  │  Full Body B                    ││
│  │  5 exercises · ~30 min           ││
│  │  ┌────┐┌────┐┌────┐             ││
│  │  │gif ││gif ││gif │             ││
│  │  └────┘└────┘└────┘             ││
│  │  [ START WORKOUT ]              ││
│  └─────────────────────────────────┘│
├─────────────────────────────────────┤
│  THIS WEEK                          │
│  M   T   W   T   F   S   S          │
│  ✓   ·   ✓   ·   ●   ·   ·         │
├─────────────────────────────────────┤
│  💬 Coach Rep                       │
│  "Great consistency this week.      │
│   Today's focus: controlled reps."  │
│  [ Ask Coach → ]                    │
├─────────────────────────────────────┤
│  🏠 Home  📅 Program  📊 Progress   │
│  💬 Coach  👤 Profile               │
└─────────────────────────────────────┘
```

**States:**
- Workout completed today → green card "Done! View summary"
- Rest day → "Recovery day — light walk or stretch optional"
- No subscription + 0 free left → card shows lock icon → paywall

---

## 6. Workout Player (Critical Screen)

```
┌─────────────────────────────────────┐
│  ✕          3 of 5           ⏱ 24:10│
│  ━━━━━━━━━━●━━━━━━━━━━━━━━━         │
├─────────────────────────────────────┤
│         ┌─────────────────┐         │
│         │                 │         │
│         │   [GIF LOOP]    │         │
│         │                 │         │
│         └─────────────────┘         │
│                                     │
│  Dumbbell Goblet Squat              │
│  Quads · Dumbbell                   │
├─────────────────────────────────────┤
│  SET 2 OF 3                         │
│  Target: 12 reps                    │
├─────────────────────────────────────┤
│  Weight (kg)   [ − ]  16  [ + ]    │
│  Reps          [ − ]  12  [ + ]    │
├─────────────────────────────────────┤
│  [ ✓ LOG SET ]                      │
├─────────────────────────────────────┤
│  💡 Keep chest up, elbows inside knees│
│  [Instructions] [Swap ↔]             │
└─────────────────────────────────────┘
```

**After log set → Rest timer overlay:**

```
│           REST                      │
│                                     │
│              1:28                   │
│         ╭─────────────╮             │
│         │  animated   │             │
│         │  ring timer │             │
│         ╰─────────────╯             │
│                                     │
│  Next: Dumbbell Romanian Deadlift   │
│                                     │
│  [ +30s ]        [ Skip rest → ]    │
```

**Haptics:** Light on log set, success pattern on workout complete.

---

## 7. Workout Summary

```
│           🎉 Crushed it!             │
│           32 minutes                 │
├─────────────────────────────────────┤
│  SETS    REPS    VOLUME              │
│   15     142     2,840 kg            │
├─────────────────────────────────────┤
│  🏆 NEW PR                           │
│  Goblet Squat — 16kg × 12           │
├─────────────────────────────────────┤
│  How was it?                        │
│  [ Too easy ] [ Just right ] [ Too hard ]│
├─────────────────────────────────────┤
│  [ Share ]              [ Done ]     │
└─────────────────────────────────────┘
```

"Too hard/easy" feeds AI adaptation — show brief toast: "Coach Rep will adjust your next session."

---

## 8. Coach Tab (AI Chat)

```
┌─────────────────────────────────────┐
│  Coach Rep                    [···]  │
├─────────────────────────────────────┤
│  ┌──────────────────────────────┐   │
│  │ Hey Maya! Ready for Full     │   │
│  │ Body B today? Focus on form  │   │
│  │ on squats. 💪                 │   │
│  └──────────────────────────────┘   │
│                                     │
│       ┌──────────────────────────┐  │
│       │ My shoulders are sore.   │  │
│       │ Can you adjust tomorrow?│  │
│       └──────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐   │
│  │ Done! I swapped overhead press│   │
│  │ for floor press and cut one  │   │
│  │ set. Tomorrow should feel    │   │
│  │ better.                      │   │
│  │ ✓ Plan updated               │   │
│  └──────────────────────────────┘   │
├─────────────────────────────────────┤
│  Quick replies:                     │
│  [Make easier] [Swap exercise]       │
│  [Why this exercise?] [Skip tomorrow]│
├─────────────────────────────────────┤
│  [ Type a message...        ] [↑]   │
└─────────────────────────────────────┘
```

**Premium gate:** Free users see 1 message then paywall overlay on input.

---

## 9. Program Tab

```
│  4-Week Dumbbell Builder            │
│  Week 2 of 4  ━━━━━━░░░░░░ 50%      │
├─────────────────────────────────────┤
│  WEEK 2                             │
│  ┌─────┐ ┌─────┐ ┌─────┐           │
│  │ Mon │ │ Wed │ │ Fri │           │
│  │  ✓  │ │  ✓  │ │  ●  │           │
│  │Full │ │Full │ │Full │           │
│  │Body │ │Body │ │Body │           │
│  │  A  │ │  B  │ │  C  │           │
│  └─────┘ └─────┘ └─────┘           │
├─────────────────────────────────────┤
│  Tap a day to see exercises         │
│                                     │
│  FRI — Full Body C                  │
│  1. Goblet Squat         3×12       │
│  2. DB Bench Press       3×10       │
│  3. DB Row               3×10       │
│  4. DB Shoulder Press    3×10       │
│  5. Plank                3×30s      │
└─────────────────────────────────────┘
```

---

## 10. Progress Tab

```
│  YOUR PROGRESS                      │
├─────────────────────────────────────┤
│  ┌────────┐ ┌────────┐ ┌────────┐  │
│  │   23   │ │   5    │ │  2.8k  │  │
│  │Workouts│ │ Streak │ │  kg    │  │
│  │        │ │  days  │ │ volume │  │
│  └────────┘ └────────┘ └────────┘  │
├─────────────────────────────────────┤
│  WORKOUTS PER WEEK                  │
│  ▂▄▆█▅▃▇  (bar chart, 8 weeks)     │
├─────────────────────────────────────┤
│  PERSONAL RECORDS                   │
│  DB Bench Press     22kg × 10  ↑   │
│  Goblet Squat       16kg × 12  ↑   │
├─────────────────────────────────────┤
│  ACHIEVEMENTS                       │
│  🏅 🏅 🏅 ○ ○ ○                    │
│  First workout · 7-day streak · ... │
└─────────────────────────────────────┘
```

---

## 11. Profile & Settings

- Edit goal, equipment, injuries (triggers "Regenerate plan?" confirmation)
- Notification time picker
- Weight unit toggle
- Subscription status + manage
- Privacy policy, terms, delete account
- App version

---

## 12. Share Card (viral loop)

Generated image (1080×1080):

```
┌─────────────────────────┐
│  REP AI                 │
│                         │
│  Maya completed         │
│  Full Body B            │
│                         │
│  32 min · 15 sets       │
│  🔥 5-day streak        │
│                         │
│  repai.app              │
└─────────────────────────┘
```

Dark background, orange accents. Share to Instagram Stories / iMessage.

---

## 13. Empty & Edge States

| State | Screen | Message |
|---|---|---|
| First open | Home | Onboarding redirect |
| Rest day | Home | "Rest up — you've earned it" |
| Free workouts exhausted | Home | Paywall modal |
| No internet | Workout player | "Offline — today's workout cached" or block |
| AI loading | Coach | Typing indicator dots |
| Program complete | Program | "Week 4 done! Start next block?" |

---

## 14. Accessibility

- Minimum 44pt touch targets
- VoiceOver labels on all workout controls
- Rest timer announces countdown at 10s, 5s, 0
- Reduce motion: static exercise thumbnail instead of GIF
- High contrast mode support (P1)

---

## 15. Micro-interactions

| Action | Feedback |
|---|---|
| Log set | Haptic light + checkmark animation |
| PR achieved | Confetti burst (subtle) + haptic success |
| Streak +1 | Flame animation on home |
| Workout complete | Full-screen celebration 1.5s |
| Streak broken | No punishment UI — "Start fresh today" |

---

*End of B2C UI/UX Specification*
