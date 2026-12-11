<div align="center">

<img src="assets/levelrep-hero.svg" alt="LevelRep — Every rep levels you up" width="100%" />

<br />

# LevelRep

### Every rep levels you up.

A mobile-first Progressive Web App being built around **adaptive training, measurable progression, motivation and social competition**.

![Repository](https://img.shields.io/badge/Source-Private-6e7681?style=flat-square&logo=github)
![Status](https://img.shields.io/badge/Phase_4-Gamification_Beta-2f81f7?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-Mobile_First-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Web](https://img.shields.io/badge/Android_%26_iOS-Installable-2f81f7?style=flat-square)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

</div>

---

## What is LevelRep?

LevelRep is a mobile-first, installable fitness PWA for modern Android and iOS browsers, designed around one long-term training loop:

> **Plan → Train → Measure → Adapt → Progress → Repeat**

The goal is not just to generate workouts. LevelRep is being designed so that future training decisions can build on structured history: previous exercises, sets, reps, load, progression, available equipment, recovery context and consistency.

The full production repository is private while the app is actively developed. This repository is the public showcase for the product direction, architecture, visual language and roadmap.

---

## Current Build — Phase 4.1C and 4.1D

- Train and My Templates offer direct workout starts. Smart Planner supports separate daily durations, editable generated workouts, and opens the approved workout or calendar automatically.
- The interactive month calendar shows daily plans and completed workouts. Eligible planned sessions can be moved while retaining the original slot.
- Home shows recent workouts. Profile links to statistics, history, calendar and settings. Progression is read-only and Achievements groups unlocked and locked badges.
- Google Calendar availability has a separate OAuth proposal.

### Phase 4.1B.1 Active Workout Polish

- Installed app updates are checked at launch, on resume, on reconnect and every 15 minutes while visible. An active workout delays activation. Profile shows the running build and manual update controls.

- Resume shows the workout name, elapsed time, set count and paused status. Workout Menu can pause, resume, minimize or cancel after confirmation.
- A shared time wheel sets rest and review duration. The rest bar follows the visible viewport when the keyboard opens on supported browsers.
- Warm-ups preserve planned working sets. Save Workout supports editing the name, notes and duration before the rewards receipt.

- Workout completion stays accessible while sync is pending. Interrupted uploads can be retried from Train or the workout receipt.
- The server still validates workout sets and awards each eligible reward once.

### Phase 4 Gamification

- Server-confirmed workout and PR rewards, with an itemized XP history and a curved level system.
- 28 achievements with rarity, unlock dates, progress and filters. Choose any unlocked cosmetic title in Profile.
- Weekly streaks follow approved training plans, including deload weeks. Late offline sync credits the actual training week.
- Workout Complete shows confirmed XP, new records, unlocked achievements and level progression. Offline workouts show pending confirmation.

### Phase 3 Smart Planner

- **Train Today** uses the current date. **Plan My Week** lets you choose days and set a separate time limit for each session.
- The planner uses saved goals, equipment and recent training, and can reuse the schedule from the last approved weekly plan.
- Review the proposal before saving it to Calendar. Generation can run offline with cached data.
- Preview and approve a new date for a missed workout while retaining the original plan and completed history.
- An optional readiness check can lighten today's workout. A manual deload reduces volume and suggested load for a session or week.
- Optional supersets pair compatible bodyweight exercises. The logger starts the rest timer after both working sets.
- Optional ChatGPT and Gemini prompt export and JSON import can suggest exercise variations for review.

![LevelRep Phase 2A.1 mobile UI showcase](https://raw.githubusercontent.com/Baitermin/LevelRep-Showcase/Master/assets/phase-2a-exercise-media.svg)

> This illustration shows the Phase 2A.1 Exercise Library, Exercise Detail, and Train screens.

**Phase 2D is implemented.** Workout history, exercise records, and progression suggestions are available under Train. Automated and live database checks passed. Acceptance testing on the installed Pixel PWA is pending.

### Workout History

- Browse completed workouts by date and open each session to review recorded sets and original targets.
- Review locally completed workouts before sync and reopen downloaded workout details offline.
- See working-set counts and external-load volume from actual results.
- Open exercise progress to compare rep records at the same load and review estimated strength over time.
- Get next-session suggestions based on logged reps and effort, with the original workout targets preserved.

### Active Workout Logger

- Start empty or from a saved template. See all exercises and planned sets in one list with previous actuals and tracking-specific inputs.
- Suggestions and edits are saved locally. Check a set to complete it. Exercise actions, set types and details stay in the workout.
- Adjust, pause, resume or skip the compact rest timer. Supersets share the interval.
- Resume the workout offline. Finish opens a review, and Save queues one completion with optional notes before opening the rewards receipt.

### Workout Template Builder

- Create, edit, duplicate, and delete reusable workout templates.
- Pick exercises from the Exercise Library using search and muscle or equipment filters.
- Set sets, rep ranges, rest, and the targets supported by each movement.
- Reorder exercises by dragging or using Move Up and Move Down. Group adjacent exercises into supersets.
- Resume offline drafts and sync template changes when the connection returns.

### Exercise & workout foundation

- 250 normalized system exercises with stable IDs and source provenance
- Exercise Detail supports looping movement previews with the full static Start/Finish reference as fallback
- Search plus muscle and equipment filters
- Mobile Exercise Library and detailed instruction screens
- Lazy poster thumbnails and 250 clearly labelled static start/finish references
- Supabase Storage delivery with bounded, on-demand Workbox caching
- Dexie-backed offline exercise metadata
- Owner-scoped workout template, session, exercise and set database foundation
- Strict RLS separating system reference data from private user training data

### Authentication & identity

- Account-based private beta membership with invitation-code onboarding
- Returning-member access across devices without re-entering the current invitation code
- Server-authorized administrator controls for member revocation/restoration and invitation rotation
- Protected administrator accounts that cannot be revoked through beta management
- Email/password sign-up and sign-in
- Google OAuth through Supabase Auth directly from sign-in and sign-up
- Persistent authenticated sessions
- Deleted/stale-session verification on startup
- First-time OAuth username setup
- Case-insensitive unique usernames
- Browser/PWA Google OAuth callback through Supabase PKCE

### Onboarding & profile

- Premium dark, one-question-per-screen onboarding
- Resumable user-scoped onboarding drafts
- Goal, experience and training-frequency setup
- Height and weight measurement pickers
- Workout duration and training-environment preferences
- Live equipment selection with Select all / Deselect all
- Muscle-focus preferences with a maximum of four focused areas
- Exercise likes/dislikes and limitations
- Complete review before account setup is finalized
- Cleaner mobile Profile with a compact identity header, at-a-glance training summary and grouped edit sections
- Separate case-preserving profile name and lowercase unique `@username`
- Quiet autosave for profile preferences with validation, save status and offline retry support
- Google profile image fallback + private custom avatar uploads

### Backend & data safety

- Supabase PostgreSQL
- Row Level Security
- Version-controlled SQL migrations
- Transactional onboarding completion
- Private user-owned avatar Storage policies
- Zod client validation mirrored by database constraints
- Canonical metric storage with metric/imperial presentation

### Engineering quality

- Strict TypeScript
- ESLint
- Vitest + Testing Library
- Production PWA build validation
- Installable app shell, service worker and explicit update prompt
- IndexedDB profile cache, onboarding persistence and mutation-outbox foundation
- Automated CI checks
- **349 automated tests passing across 75 test files**
- Four Supabase regression suites passed for plans, workout completion, settings and gamification.
- Chromium upgrade checks preserved the offline workout queue and device settings and deferred automatic reload during a paused workout.
- Workout settings ownership, previous-set lookup, review notes and idempotent rewards verified on Supabase
- Early completion with a bodyweight set and duplicate replay verified on Supabase
- Phase 4 migration, concurrent workout replay, delayed weekly credit and owner isolation verified on Supabase

---

## Product Direction

### Workout Core

Phase 2A established the exercise catalog, Phase 2B added reusable workout templates, and Phase 2C added active logging. Phase 2D adds workout history, personal records, and basic progression.

Planned core capabilities include:

- Manual workout creation
- Exercise substitutions and skipped sets

A major design principle is that planned and performed data remain distinct. For example:

```text
Planned
Bench Press · 80 kg · 3 × 8–10 · 2 RIR

Performed
Set 1 · 80 kg × 10 · 2 RIR
Set 2 · 80 kg × 9  · 1 RIR
Set 3 · 80 kg × 8  · 0 RIR
```

That structured history becomes the foundation for later adaptive programming.

### Adaptive Training

The future training engine is intended to combine deterministic training logic with AI-assisted planning instead of treating an LLM as the database or rules engine.

Planned context includes:

- Training goal and experience
- Selected training days
- Workout duration
- Available equipment
- Recent exercise performance
- Muscle-group exposure
- Progression trends
- Missed workouts
- Readiness and recovery inputs

### Gamification

LevelRep is also designed around motivation as a first-class product feature:

- XP and levels
- Badges and achievements
- PR milestones
- Training streaks
- Challenges
- Friends
- Leaderboards

The intent is to reward meaningful training and consistency rather than simple app engagement.

---

## Roadmap

<img src="assets/roadmap.svg" alt="LevelRep project roadmap" width="100%" />

| Phase | Scope | Status |
| --- | --- | --- |
| **1** | PWA foundation, authentication, onboarding, profile, offline architecture & backend | ✅ Complete |
| **2A** | Exercise catalog & workout data foundation | ✅ Complete |
| **2A.1** | Exercise media & movement-reference previews | ✅ Complete |
| **2A.2** | Private-beta movement previews with static fallback | ✅ Complete |
| **2B** | Workout template builder | ✅ Complete |
| **2C** | Active workout logger | Implemented · device QA pending |
| **2D** | History, PRs & progression | Implemented · device QA pending |
| **3** | Smart Planner, missed-workout moves, readiness, deload, supersets & optional AI-assisted variations | Implemented · device QA pending |
| **4** | XP history, levels, titles, achievements, weekly streaks & workout rewards | Implemented · device QA pending |
| **4.1A** | Workout completion and interrupted-sync recovery | Implemented · device QA pending |
| **4.1B** | Active workout, previous sets, rest timer, workout settings and save review | Implemented · device QA pending |
| **4.1B.1** | Workout pause and resume, time wheels, keyboard-aware rest bar and warm-up rows | Implemented · device QA pending |
| **4.1C** | Train, templates, exercise library and Smart Planner UX | Implemented · device QA pending |
| **4.1D** | Month calendar, Profile, settings, statistics and achievements | Implemented · device QA pending |
| **4.1D.1–E** | Google Calendar connection and final QA | Planned |
| **5** | Friends, challenges & leaderboards | ⬜ Planned |
| **6** | Notifications, resilience polish & public release preparation | ⬜ Planned |

---

## Architecture

```text
Mobile-first Progressive Web App
React + Vite + TypeScript
        │
        ├── React Router
        ├── Design System
        ├── Zustand
        ├── TanStack React Query
        ├── Service Worker
        └── Dexie / IndexedDB
        │
        ▼
Supabase
        │
        ├── Auth
        ├── PostgreSQL
        ├── Row Level Security
        └── Private Storage
        │
        ▼
Future Training Layer
        │
        ├── Deterministic progression logic
        ├── Training-history aggregation
        ├── Validation / constraints
        └── Provider-independent AI planning
```

### PWA client

- **React 19**
- **Vite**
- **TypeScript**
- **React Router**
- **Workbox service worker**
- **Web App Manifest**
- Mobile-first responsive and safe-area-aware UI

### Backend

- **Supabase Auth**
- **PostgreSQL**
- **Row Level Security**
- **Supabase Storage**
- Version-controlled SQL migrations

### State & validation

- **TanStack React Query** for backend state
- **Zustand** for local/ephemeral state
- **Dexie / IndexedDB** for cached entities, onboarding drafts and the offline mutation outbox
- **Zod** for typed client validation

---

## Design Language

LevelRep uses a dark, high-contrast visual system with electric-blue interaction states.

The interface is being designed around:

- Clear single-purpose screens
- Large mobile touch targets
- Minimal friction while training
- Strong selected states
- Compact data presentation
- Dark-mode-first visuals
- Subtle haptics and motion
- Accessibility-aware controls

---

## Privacy & Source Code

The production LevelRep repository is intentionally private while the product is under active development.

This showcase repository contains **no production credentials, OAuth secrets, private Supabase configuration, user data or proprietary application source code**.

The visuals in this repository are public showcase assets created to communicate the product direction and current implemented experience.

---

## Development Status

```text
Phase 1    ████████████████████  COMPLETE
Phase 2A   ████████████████████  COMPLETE
Phase 2A.1 ████████████████████  COMPLETE
Phase 2A.2 ████████████████████  COMPLETE
Phase 2B   ████████████████████  COMPLETE
Phase 2C   IMPLEMENTED · DEVICE QA PENDING
Phase 2D   IMPLEMENTED · DEVICE QA PENDING
Phase 3    IMPLEMENTED · DEVICE QA PENDING
Phase 4    IMPLEMENTED · DEVICE QA PENDING
Phase 4.1B IMPLEMENTED · DEVICE QA PENDING
Phase 4.1B.1 IMPLEMENTED · DEVICE QA PENDING
Phase 4.1C IMPLEMENTED · DEVICE QA PENDING
Phase 4.1D IMPLEMENTED · DEVICE QA PENDING
Phase 5  ░░░░░░░░░░░░░░░░░░░░  PLANNED
Phase 6  ░░░░░░░░░░░░░░░░░░░░  PLANNED
```

<div align="center">

### Built by [Baitermin](https://github.com/Baitermin)

**LevelRep is actively being developed.**

</div>
