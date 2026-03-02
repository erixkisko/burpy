# Burpy — Claude Code Instructions

This file is read by Claude Code at the start of every session. Follow all instructions here consistently throughout the build.

---

## Project Overview

A personal couples fitness web app for exactly **two users** — **Shrea** (her) and **Eriks** (him). No auth system beyond a simple PIN per profile. No social features. No public-facing content. Just two people, their weekly workout plans, and a great session player.

---

## Tech Stack — Never Deviate From This

| Layer | Choice |
|---|---|
| Framework | TanStack Start (RC) — full-stack React + SSR |
| Router | TanStack Router (file-based, type-safe) |
| Backend | TanStack Start server functions (`createServerFn`) — **no Express, no separate API** |
| Language | TypeScript everywhere — no `any`, no untyped returns |
| Styling | Tailwind CSS v4 — mobile-first, responsive |
| Components | shadcn/ui |
| Database | MongoDB Atlas + Mongoose |
| Data fetching | TanStack Query |
| Animations | Framer Motion |
| Charts | Recharts |
| Deployment | Cloudflare Workers — `wrangler.toml` in project root |

---

## Users

There are exactly **two users**, hardcoded. Never build generic multi-user auth.

| Field | Name1 | Name2 |
|---|---|---|
| Role | Her | Him |
| Level | **Beginner** | **Advanced** |
| Weekly days | 3 (expandable) | 4 (expandable) |
| Goals | Strength, Endurance | Strength, Endurance |
| Color theme | Rose / Pink (`rose-500`) | Blue / Indigo (`blue-600`) |
| PIN | Stored hashed in DB, checked on profile select | Same |

---

## Weekly Plans

### Name1 — Beginner (3 core days + optionals)

| Day | Session | Type |
|---|---|---|
| Monday | Legs & Glutes | Strength — beginner lower body |
| Wednesday | Full Body Strength | Strength — beginner compounds |
| Friday | Cardio + Core Endurance | Cardio / HIIT + Abs |
| Optional | Endurance & Fat Burn | Zone 2 low-intensity cardio |
| Optional | Yoga / Pilates | Stretching & Mobility |

### Name2 — Advanced (4 core days + optionals)

| Day | Session | Type |
|---|---|---|
| Monday | Legs — Quads, Hamstrings, Glutes | Strength + Power |
| Tuesday | Push — Chest, Shoulders, Triceps | Strength — heavy |
| Thursday | Pull — Back, Biceps, Rear Delts | Strength — heavy |
| Saturday | Endurance — Cardio / HIIT | Endurance / Conditioning |
| Optional | Endurance & Fat Burn | Zone 2 low-intensity cardio |
| Optional | Yoga / Pilates | Stretching & Mobility |

---

## Session Structure — Every Session, No Exceptions

Every session **must** follow this exact flow. Never skip any phase:

```
1. Warm-up    → 3–5 dynamic stretches (auto-loads, cannot be skipped)
2. Main       → Exercises with YouTube embed + rest timer between sets
3. Cool-down  → 3–5 static stretches / breathing (auto-loads after last exercise)
4. Complete   → Summary screen with stats + confetti
```

---

## File Structure

```
app/
├── routes/
│   ├── __root.tsx              ← Root layout: nav, theme, PIN auth gate
│   ├── index.tsx               ← Home: two profile cards (Name1 + Name2)
│   ├── name1/
│   │   ├── index.tsx           ← Name1 weekly plan page
│   │   └── session.$id.tsx     ← Session player for Name1
│   ├── name2/
│   │   ├── index.tsx           ← Name2 weekly plan page
│   │   └── session.$id.tsx     ← Session player for Name2
│   └── progress.$userId.tsx    ← Progress charts per user
├── components/
│   ├── SessionPlayer.tsx       ← Core session player component
│   ├── ExerciseCard.tsx        ← Single exercise display + YouTube embed
│   ├── RestTimer.tsx           ← Circular animated countdown timer
│   ├── ProgressBar.tsx         ← Session progress bar (top of player)
│   ├── WarmupScreen.tsx        ← Pre-session stretch flow
│   ├── CooldownScreen.tsx      ← Post-session stretch flow
│   └── SessionComplete.tsx     ← Confetti + stats summary
├── server/
│   ├── sessions.ts             ← createServerFn for session CRUD
│   ├── exercises.ts            ← createServerFn for exercise library
│   └── users.ts                ← createServerFn for PIN auth + user data
└── db/
    └── models/
        ├── User.ts
        ├── WeeklyPlan.ts
        ├── SessionTemplate.ts
        ├── Exercise.ts
        └── CompletedSession.ts
```

---

## MongoDB Models — Schema Reference

### User
```ts
{
  name: 'Name1' | 'Name2',
  pinHash: string,
  weeklyGoalDays: number,        // 3 for Name1, 4 for Name2
  theme: 'rose' | 'blue',
  createdAt: Date
}
```

### Exercise
```ts
{
  name: string,
  muscleGroups: string[],
  category: 'strength' | 'hiit' | 'cardio' | 'endurance' | 'yoga' | 'pilates',
  difficulty: 1 | 2 | 3 | 4 | 5,   // 1–2 = beginner, 4–5 = advanced
  youtubeVideoId: string,            // just the ID, not full URL
  instructions: string[],            // step-by-step
  formTips: string[],
  defaultRestSecs: number
}
```

### SessionTemplate
```ts
{
  name: string,
  targetMuscleGroups: string[],
  type: 'strength' | 'hiit' | 'cardio' | 'endurance' | 'yoga' | 'pilates',
  difficulty: 'beginner' | 'advanced',
  warmupExercises: Array<{ exerciseId, reps?, durationSecs? }>,
  mainExercises: Array<{ exerciseId, sets, reps?, durationSecs?, restBetweenSetsSecs }>,
  cooldownExercises: Array<{ exerciseId, holdDurationSecs }>
}
```

### WeeklyPlan
```ts
{
  userId: ObjectId,
  weekStartDate: Date,
  days: Array<{
    dayOfWeek: 'monday' | 'tuesday' | 'wednesday' | 'thursday' | 'friday' | 'saturday' | 'sunday',
    isOptional: boolean,
    sessionTemplateId: ObjectId,
    isCompleted: boolean,
    completedAt?: Date
  }>
}
```

### CompletedSession
```ts
{
  userId: ObjectId,
  sessionTemplateId: ObjectId,
  date: Date,
  durationMins: number,
  exerciseLogs: Array<{
    exerciseId: ObjectId,
    setsCompleted: number,
    repsPerSet: number[],
    weightPerSet: number[],   // kg — important for Name2's progressive overload
    notes?: string
  }>,
  mood: 1 | 2 | 3 | 4 | 5   // optional post-session rating
}
```

---

## Session Player — Detailed Behaviour

Build `SessionPlayer.tsx` to behave exactly like this:

### Layout (mobile-first)
- **Top bar**: progress bar (% complete) + "Exercise X of Y" counter + close button
- **Main area**: `ExerciseCard` (YouTube embed + name + muscle tags + instructions)
- **Bottom area**: current set tracker (set X of Y, reps/weight input for Name2)
- **Rest overlay**: `RestTimer` — full-screen circular countdown, appears automatically

### RestTimer behaviour
- Appears **between sets** (default: 60s for Name2, 90s for Name1)
- Appears **between exercises** (default: 75s for Name2, 105s for Name1)
- Controls: **Skip** and **+15s** buttons always visible
- Audio: soft chime via Web Audio API when timer hits 0
- Auto-advances to next set / exercise when timer ends

### ExerciseCard
- YouTube embed at top (muted by default, tap to unmute)
- Falls back to exercise name + illustration if no internet
- For **Name1 (beginner)**: instructions shown expanded by default, form tips visible
- For **Name2 (advanced)**: instructions collapsed by default, weight input per set prominent

### Progress
- Warm-up exercises count toward progress bar
- Cool-down exercises count toward progress bar
- Percentage = (completed exercises / total exercises including warm-up + cool-down) × 100

---

## Design Rules

- **Never** use a single global color scheme — Name1 uses `rose-*`, Name2 uses `blue-*` everywhere
- **Dark mode** is required from day one — use `dark:` Tailwind variants throughout
- **Mobile-first** — design for 390px width, then expand with `md:` and `lg:` breakpoints
- **Tap targets** — minimum `h-11 w-11` (44px) on all interactive elements
- **Nav**: bottom fixed bar on mobile (`flex md:hidden`), left sidebar on desktop (`hidden md:flex`)
- **Framer Motion** for: rest timer countdown animation, exercise card slide transitions, session complete confetti entrance
- Session complete screen **must** feel rewarding — use confetti, show streak, show PRs hit

---

## Beginner vs Advanced Differences — Always Respect These

| Feature | Name1 (Beginner) | Name2 (Advanced) |
|---|---|---|
| Default sets × reps | 3 × 10–12 | 4–5 × 6–10 |
| Rest between sets | 90s | 60s |
| Rest between exercises | 105s | 75s |
| Weight input | Hidden (bodyweight focus) | Prominent, per set |
| Instructions | Always expanded | Collapsed by default |
| Form tips | Always shown | Collapsed |
| YouTube embed | Autoplay on exercise load | Manual play |
| PR tracking | Not shown | Highlighted prominently |
| Progressive overload | Not tracked | Tracked, shown in progress |

---

## Cloudflare Workers — Deployment Notes

- Config file: `wrangler.toml` in project root
- MongoDB **must** be Atlas (cloud) — not local. Use `MONGODB_URI` environment variable
- Store secrets: `npx wrangler secret put MONGODB_URI`
- Deploy: `npx wrangler deploy`
- Local dev with Workers emulation: `npx wrangler dev`
- Never commit `.env` — use `.env.local` locally, Wrangler secrets in production

---

## Code Quality Rules

- **TypeScript strict mode** — `"strict": true` in tsconfig
- **No `any`** — if you don't know the type, define it
- **Server functions return typed objects** — never return raw Mongoose documents, always `.lean()` or map to a plain type
- **Error handling** — all server functions must have try/catch with meaningful error messages
- **No inline styles** — Tailwind classes only
- **Component files** — one component per file, named exports for utilities, default export for the component itself

---

## Environment Variables

```
MONGODB_URI=          # MongoDB Atlas connection string
PIN_SECRET=           # Secret used to hash PINs (bcrypt)
SESSION_SECRET=       # Cookie signing secret
```

---

## What NOT to Build

- ❌ No user registration or sign-up flow — users are hardcoded (Name1 / Name2)
- ❌ No social features, sharing, or public profiles
- ❌ No payment or subscription logic
- ❌ No push notifications (web only, no service worker complexity)
- ❌ No separate REST API — use `createServerFn` exclusively
- ❌ No React Server Components (not supported in TanStack Start yet)
- ❌ No Docker or VPS deployment — Cloudflare Workers only