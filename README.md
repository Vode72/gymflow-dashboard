# GymFlow Dashboard

GymFlow is a mobile-first workout diary and training dashboard. It is an account-free local portfolio project designed for quick set logging, a clear workout suggestion and access to previous sessions. Offline-first is a product direction.

## Current implementation · GymFlow 0.x

**Implemented.** Today suggests a workout, offers day selection and supports starting and resuming workouts. Logging includes reps-first set entry, set-by-set editing, warmups, exercise images, duration controls, autosave and completed-session save. History lists saved sessions. The SAFE series adds local draft, save, reset and multi-window protections with environment-specific historical evidence.

**Partial.** Program displays the demo program. Progress displays summary statistics and estimated records with [open calculation findings](docs/GYMFLOW_DECISIONS.md#gf-f02). History has saved-session detail with [open integrity findings](docs/GYMFLOW_DECISIONS.md#gf-f01). Settings supports a local profile and protected demo reset. Language and appearance controls are limited.

**Planned.** Program editing, managed exercise bank, calendar, completed-session editing, expanded exercise statistics, validated export/import and backup/restore. TypeScript, Material UI, three themes and verified PWA behavior are future standalone release work. Accounts, Supabase/cloud sync and conditional Garmin integration are later work.

## Technical stack and installation requirements

React 19, JavaScript/JSX, CSS, Vite 8, ESLint and browser `localStorage`. The [lockfile](package-lock.json) resolves Vite 8.0.13 with Node `^20.19.0 || >=22.12.0` and ESLint 10 with `^20.19.0 || ^22.13.0 || >=24`. Use npm and a Node release that satisfies the full dependency tree. Node.js 24 LTS is the preferred planned project target, pending CI-001A compatibility verification.

```sh
git clone https://github.com/Vode72/gymflow-dashboard.git
cd gymflow-dashboard
npm ci
npm run dev
```

`npm run build` creates the build and `npm run preview` serves it locally. `npm run lint` and `npm run audit:images` run static and image checks.

## Regression tests

```sh
node --test tests/activeDraftProtection.test.mjs tests/sessionSave.test.mjs tests/activeDraftSave.test.mjs tests/resetDataProtection.test.mjs tests/workoutWindow.test.mjs
```

Browser-backed tests need an appropriate browser environment. See the [development log](docs/GYMFLOW_DEVELOPMENT_LOG.md#safe-4b--single-active-workout-window--conflict-protection) for browser binaries and overrides. The package has no unified `npm test` script. Opera verification remains blocked in the historical test environment.

## Storage and PWA maturity

Local persistence uses browser storage scoped to the browser profile and site origin. Clearing browser data or switching profile/device can remove access to saved workouts. Cloud sync and portable backups remain planned.

The repository has a web manifest and icon assets. The HTML does not link the manifest, and the app entry has no service worker registration. Installation readiness is unverified. Local persistence is available after loading the app. Offline startup, resource caching and offline data handling need dedicated verification.

## Screenshots

| Home dashboard | Workout | Exercise detail |
| --- | --- | --- |
| ![Home dashboard](screenshots/home-dashboard.png) | ![Workout](screenshots/workout-session.png) | ![Exercise detail](screenshots/exercise-detail.png) |

| History | Progress | Settings |
| --- | --- | --- |
| ![History](screenshots/history.png) | ![Progress](screenshots/progress.png) | ![Settings](screenshots/settings.png) |

![Mobile view](screenshots/mobile-view.png)

## Documentation

The Codex main session coordinates development as Project Manager / Controller. See the [agent workflow](docs/GYMFLOW_AGENT_WORKFLOW.md) for role responsibilities and acceptance gates and the [roadmap and backlog](docs/GYMFLOW_ROADMAP.md) for development priorities.

[Approved decisions](docs/GYMFLOW_DECISIONS.md) · [Technical context](docs/GYMFLOW_CONTEXT.md) · [Repository instructions](AGENTS.md) · [Verification plan](docs/GYMFLOW_AGENT_VERIFICATION.md) · [Development log](docs/GYMFLOW_DEVELOPMENT_LOG.md) · [Thesis notes](docs/GYMFLOW_THESIS_NOTES.md) · [Research plan](docs/thesis/RESEARCH_PLAN.md)
