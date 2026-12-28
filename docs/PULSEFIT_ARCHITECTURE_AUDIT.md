# PulseFit Architecture Audit

**Audit scope:** source-level review of the current `ecama89/openGym_PulseFit` worktree. This is an audit and implementation plan, not a claim that the proposed PulseFit changes have been made.
**Finding labels:** **Confirmed** means supported by inspected source or repository metadata. **Recommendation** is a proposed design. **Not verified** marks functionality or a claim that could not be established from the inspected source. Paths are repository-relative; line numbers are included where checked.

## Executive Summary

**Confirmed:** PulseFit currently remains an openGym codebase with openGym branding. It is a React/Vite application with a Node.js API, and its everyday local-first mobile mode can run without a continuously available server or account. Workout planning, logging, progression, history, and a broad offline-bundled exercise catalogue already exist. The app is not built around a database server: profile state is a JSON document, persisted locally in the browser or a native file on phones and optionally synchronized to a self-hosted API.

The architecture is worth preserving. The safest extension is to add nutrition as a distinct profile module with its own typed domain helpers and tests, rather than changing workout records. The application already has JSON import/export and an opt-in, read-only bridge to the separate openNutrition application; neither is a local food, meal, or recipe tracker. A nutrition module that is to sync must deliberately add compatible client and API merge/stamp behavior.

The main architectural cautions are whole-profile JSON persistence, limited browser storage guarantees, synchronization semantics for any new mutable collection, and the separately licensed exercise media. Existing media terms expressly allow an unmodified 180 px set in a non-commercial fork with the notice retained; that is not a blanket reuse licence for larger files, independent products, AI use, or app-store distribution. Branding should avoid implying otherwise.

**No application source was modified.** This report is the only requested deliverable. No tests, builds, or dependency installation were run; they are not necessary for this documentation-only change.

## Repository Inventory

### Top-level structure

| Path | Responsibility |
|---|---|
| `frontend/` | React client, static PWA, Capacitor iOS/Android shells, watch apps, tests, and generated catalogue modules. |
| `api/` | Plain Node HTTP server, authentication, JSON persistence, synchronization, integrations, and optional coach. |
| `catalogue/` | Source exercise records, translations, and separately licensed exercise media. |
| `web/` | Multi-stage frontend/container build and nginx configuration for serving the app and proxying `/api`. |
| `mcp/` | Optional MCP server; stdio and Streamable HTTP transports. |
| `docs/` | User, deployment, mobile, architecture, and feature-development documentation. |
| `scripts/` | Catalogue generation/checks, build helpers, CI/release scripts, and project utilities. |
| `helm/`, `kubernetes/`, `contrib/nix/` | Alternate deployment and packaging configurations. |
| `website/` | Separately deployed project website. |
| `.github/workflows/` | GitHub Actions for testing, iOS, audits, and repository automation. |
| `LICENSE`, `NOTICE.md` | Project license and third-party/media terms. |

### Important files and entry points

| Path | Purpose |
|---|---|
| `frontend/src/main.jsx` | Browser/mobile boot; renders the app and registers the service worker for secure-context non-mobile builds (`:56-57`). |
| `frontend/src/App.jsx` | Main app shell, navigation, route/screen composition, and module-gated surfaces. |
| `frontend/src/store/useStore.js` | Zustand profile state, defaults, browser persistence, native file mirror, and optional server sync. `freshState()` creates a local profile; `loadState()` overlays a saved document on defaults. |
| `frontend/src/types/model.ts` | Gradually migrated TypeScript model for `State`, workouts, sets, routines, and dates. It explicitly says most fields are optional for compatibility with older profiles (`:1-8`). |
| `frontend/src/views/` and `frontend/src/components/` | Screen-level views and reusable UI. |
| `frontend/src/sheets.jsx` | Shared sheets and several plan/workout actions, including `beginWorkout()` (`:4382`) and `doFinishWorkout()` (`:5225`). |
| `frontend/src/lib/` | Domain logic and persistence/network helpers; many pure helpers have adjacent `*.test.js` files. |
| `frontend/vite.config.js` | Vite build configuration and build-time capabilities. |
| `frontend/public/sw.js` | PWA Cache API strategy for the shell, static assets, and exercise media; deliberately does not cache API requests. |
| `frontend/capacitor.config.json` | Capacitor app identity (`appId`, `appName`) and shell configuration. |
| `frontend/android/`, `frontend/ios/` | Android and iOS native projects. The iOS project also contains Watch, widgets, and Live Activity code. |
| `api/server.js` | HTTP API, route dispatch, authentication, state reads/writes, and revision conflict handling. |
| `api/durable.js` | Atomic file-write helper used by API persistence. |
| `api/sync-stamps.js` | Server-side synchronization field-stamp behavior paired with the frontend merge implementation. |
| `api/openapi.yaml` | API contract; route tests compare documented and implemented routes. |
| `web/Dockerfile`, `web/nginx.conf.template`, `docker-compose.yml` | Container build and local deployment. |
| `mcp/src/index.js`, `mcp/src/http.js` | Optional stdio and HTTP MCP entry points. |
| `docs/ARCHITECTURE.md` | Maintainer architecture map. |

## Technology Stack

| Area | Confirmed stack |
|---|---|
| Frontend | React/React DOM `^19.3.1`, React Router `^7.18.4`, Zustand `^5.0.15`; JavaScript/JSX and TypeScript/TSX. TypeScript adoption is incremental rather than a complete conversion. |
| Backend | Node.js using built-in `node:http`; no Express or other web framework was found. |
| Languages | JavaScript, TypeScript, JSX/TSX, Swift, Kotlin/Java, Monkey C, HTML/CSS, shell, and YAML. |
| Package manager | npm; package manifests and lockfiles are present for the JS packages. |
| Build | Vite `^8.3.4`; TypeScript `7.0.2`; Capacitor `^8.5.3` (core/Android/iOS); Docker multi-stage builds for deployment. Catalogue assets are generated by `scripts/catalogue/build.mjs`. |
| Persistence | JSON profile documents in browser `localStorage`, a native phone file, and optional server-side JSON files. IndexedDB is used for browser custom media. Service-worker assets use the Cache API. No SQLite application database was found. |
| Authentication | Server login uses WebAuthn passkeys and signed sessions; optional password/OIDC/guest modes and API tokens are deployment-configurable. Paired phones can use a bearer session token. Passkeys require the configured relying-party hostname and HTTPS (localhost excepted). Local phone-only use does not require an account. See `docs/SELF_HOSTING.md` and `api/server.js`. |
| Test tools | Vitest `^4.1.12` for frontend and MCP; Node's `node:test` for API; native Android/iOS test projects and workflows. |
| Backend dependencies | `@simplewebauthn/server ^13.3.3`, `undici ^7.30.1`, `web-push ^3.6.7`; optional `@anthropic-ai/claude-agent-sdk ^0.3.302`. |
| MCP dependencies | `@modelcontextprotocol/sdk ^1.0.4` and `zod ^4.6.7`. |
| Frontend dependencies | React/Router/Zustand; Capacitor filesystem, secure-storage, notifications, share, splash, and barcode plugins; `leaflet`, `lean-qr`, and `jsqr`. See `frontend/package.json` for exact ranges. |

### Existing GitHub Actions

Workflows found under `.github/workflows/`: `test.yml`, `ios.yml`, `audit.yml`, `mirror.yml`, `docker-publish.yml`, `pages.yml`, `release-assets.yml`, `release-check.yml`, `cla.yml`, and `cla-issue.yml`. The repository guidance identifies `test.yml` as the PR test gate, `ios.yml` as the iOS build workflow, and `mirror.yml` as the one-way publisher to the project's GitLab mirror. Review each workflow before changing release, publishing, or mirror behavior.

**Version source:** the manifests and lockfiles are authoritative for installed versions. CI configuration currently pins Node 26; the repository's maintainer guidance also documents Node 22 for local test instructions. Treat Node version alignment as an operations detail to settle for reproducible local builds, not as an application runtime requirement.

### Main commands

```sh
# Local server + web containers
cp .env.example .env
docker compose up -d --build

# Frontend development
cd frontend && npm install && npm run dev

# Frontend tests, typecheck and builds
cd frontend && npm test
cd frontend && npx vitest run src/lib/progression.test.js
cd frontend && npm run typecheck
cd frontend && npm run build
cd frontend && npm run build:mobile

# API and MCP tests
cd api && npm test
cd mcp && npm test

# Repository checks documented by maintainers
cd frontend && node scripts/check-locales.mjs && node scripts/check-source-strings.mjs --strict
node scripts/catalogue/build.mjs --check
node scripts/build-coach-assets.mjs --check
node scripts/build-api-docs.mjs --check
```

Commands are listed from repository documentation and manifests; none were executed during this audit.

## Application Architecture

The frontend is the main application and is also packaged into mobile shells. `frontend/src/main.jsx` starts `App.jsx`; the domain rules are primarily framework-free helpers under `frontend/src/lib/`. `useStore.js` holds persisted profile state (`S`), while `useUI.js` stores transient UI state such as active sheets and the rest timer.

There are two related but distinct deployment modes:

1. **Local-first app/PWA:** state is on the current device; a local phone installation can log workouts and use its bundled catalogue without signing in or contacting a server.
2. **Self-hosted synchronized service:** an optional API stores account data and a state document per user. Devices synchronize that document and merge conflicts. Docker/nginx puts the app and API behind one origin, which also suits WebAuthn.

The AI coach, integrations, notifications, Health connectors, MCP, and watches are optional capabilities rather than a requirement for the core workout tracker. `frontend/src/lib/modules.js` controls profile-visible modules; `isOn()` treats a missing module setting as on (`:81-87`). `frontend/src/lib/build-caps.js` can remove capabilities entirely in a restricted build.

## Workout Planning

| Feature | Status and implementation | Main data/functions | Risk when extending |
|---|---|---|---|
| Weekly schedule | **Confirmed.** Weekdays map to one or more routine IDs. | `State.week` in `frontend/src/types/model.ts`; plan screens and sheets in `frontend/src/sheets.jsx`. | Keep weekday indexing, timezone/date behavior, and multiple-routine picks intact. |
| Date-specific plan | **Confirmed.** Date overrides can select a routine, rest, or a pinned queue session; `dayPlanIds` supports multiple routines. | `State.dayPlan`, `State.dayPlanIds`; `frontend/src/lib/history/day-plan.ts`; date-pick logic in `day-pick.js`. | These overrides interact with weekly schedules and must not be flattened into a single routine field. |
| Rotating routines | **Confirmed.** Saved routine loop is distinct from the flexible queue. | `State.rotation`; `frontend/src/lib/rotation.js`. | Rotation progression and planned dates are separate concepts; avoid deriving rotation from workout history alone. |
| Flexible workouts | **Confirmed.** Queue can hold an ordered set of sessions, a start date, label, strictness, and rotation reference. Freestyle sessions are also supported. | `State.queue` in `model.ts`; `frontend/src/lib/queue.ts`; `frontend/src/lib/session-start.js`. | Queue ordering and routine attribution affect progression/history. |
| Routine creation/editing | **Confirmed.** Routine editor updates fields immediately through the store, rather than using a separate save transaction. | `frontend/src/views/RoutineEdit.jsx`; `lib/routines.ts`, `routine-write.ts`; routine IDs are generated IDs. | Every field edit can trigger persistence/sync; preserve edit stamps, undo behavior, and backups. |
| Exercise assignment/order | **Confirmed.** Exercise picker assigns catalogue/custom IDs; editor supports reordering and replacement. | `RoutineEdit.jsx`; `moveRoutineEntry()` in `lib/history.ts`; `replaceSlotExercise()` in `lib/routines.ts`. | Substitution may retain or transform slot load/settings. Do not rewrite exercise IDs in historical entries. |
| Supersets and circuits | **Confirmed.** Adjacent routine entries share a group ID; routine type can describe regular, circuit, AMRAP, EMOM, intervals, or run/walk behavior. | `sg` in `RoutineSlot`/`Entry`; `lib/history.ts`, `lib/circuit.js`; `RoutineEdit.jsx` (`:487-520`). | Group movement and cleanup are sequence-sensitive; treat a superset as a unit when reordering. |
| Warm-ups | **Confirmed.** Manual warm-up rows and configurable automatic load ramps exist. | `phase: 'warmup'` / legacy `warmup`; `lib/warmup-ramp.js`, `warmup-snap.js`, `workout-model.ts`. | Warm-ups can affect effort/volume according to profile settings; do not treat them as normal working sets. |
| Drop sets/rest-pause | **Confirmed.** Drops are child load/repetition rows; clusters break down a parent rest-pause set. | `Drop`, `Cluster`, and `SetRow` in `model.ts`; `lib/workout-model.ts`; `Workout.jsx`. | Logged reps and volume semantics differ: drop work is additional, rest-pause bursts make up the parent row's reps. |
| Exercise substitutions | **Confirmed.** Routine replacement helper supports replacing a slot while carrying selected plan details; in-workout swapping is also exposed. | `replaceSlotExercise()` in `lib/routines.ts`; `Workout.jsx`; exercise alias/canonical-ID logic in `lib/exercises.ts`. | Historical records must retain their original IDs; substitutions may need explicit equivalence rules for progression. |
| Progression | **Confirmed.** Policy engine includes off, linear, Greyskull LP, double/triple/steady, undulating, density, ladder, time-based, Wendler, and accumulation rules. | `frontend/src/lib/progression.ts`, `nextPrescription()`; per-routine/per-entry policy and targets. | Workout reads and next-set prescription depend on stored planned snapshots and edited-plan stamps. |
| Rest periods | **Confirmed.** Profile, exercise, and set-level rests are supported, including flow-specific rest and side/circuit timing. | `State.restSec`; `lib/supersetFlow.js`, `lib/duration.js`; transient timer in `useUI.js`. | Timer is UI/runtime state; do not confuse it with persisted workout duration or logged set data. |
| Targets | **Confirmed.** Routines and started workout entries retain planned sets/reps/time/distance and progression context. | `RoutineSlot`; `Entry.target`, `Entry.planned`; `lib/progression.ts`, `lib/session-start.js`. | Keep the distinction between target, planned snapshot, and actual set values. |

## Workout Tracking

### Lifecycle and data flow

1. The user starts from a plan, routine, or freestyle flow. `beginWorkout()` in `frontend/src/sheets.jsx:4382` creates a running `Workout` and writes it to `S.active`.
2. `frontend/src/views/Workout.jsx` renders entries and set rows. A set records values such as `w`, `r`, `sec`, `m`, `done`, `phase`, `type`, `drops`, `clusters`, `rpe`, and/or `rir`. The workout UI includes prior-session references and rest/auto-advance behavior.
3. `frontend/src/store/useStore.js` persists profile mutations to browser `localStorage`; in native mobile mode it also mirrors important profile/active-session state to a phone file. The active workout is intentionally device-local rather than part of the synchronized completed history.
4. On completion, `finishWorkout()` and `doFinishWorkout()` in `sheets.jsx:5190-5243` call `buildCompletedWorkout()` from `frontend/src/lib/finish-workout.ts`. The completed workout is added to `S.workouts`; the helper filters/normalizes rows, derives session fields and PRs, and maintains the finished record.
5. With a paired/signed-in server profile, the client sends the state document to `/api/data`. The API validates/normalizes relevant records, assigns server-owned revision/write IDs, and atomically writes `state-<uid>.json`. A conflicting revision returns 409; the client performs a field-aware merge and retries.

**Source of truth:** in local-only mode, the device profile document is the source of truth. In synchronized mode, server `state-<uid>.json` is the durable shared profile; a device's local copy is its working/offline replica. The `db.json` server file is for user/account and credential-related records, not workout history. Active workout progress is locally persisted and is not the canonical synchronized workout record.

### Tracking coverage

| Capability | Finding |
|---|---|
| Session creation and active state | Implemented; `S.active` is a running workout snapshot. |
| Weight, reps, timed holds, distance/cardio | Implemented; fields and units are in `SetRow` (`model.ts`). Weight is in the profile unit; times are seconds, carries are metres, and cardio may record minutes/speed or kilometres. |
| RPE/RIR/failure | Implemented. Effort scale is profile-configurable (`effort`/`showRir`); per-row `rpe`, `rir`, `failure` are typed. |
| Rest timer | Implemented with `useUI` transient state and the workout/superset flow. Native notifications are available for supported reminder features; do not infer that every timer depends on background execution. |
| Previous performance | Implemented by history helpers and shown during workout; `lastFrom` selects same-routine vs. any-routine history. |
| Personal records | Implemented; completed session PR exercise IDs are saved in `prs`; `lib/finish-workout.ts`, `lib/workout-date.ts`, and `lib/onerm.ts` support record history. |
| Workout completion/history | Implemented as `S.workouts` with stable IDs and ISO workout date; history, details, volume, and session duration derive from these records. |
| Historical editing | Implemented. `frontend/src/lib/session-edit.js` and history sheets update completed sessions; stamps/merge logic are important for multi-device edits. |
| Offline logging/reconnect | Implemented locally; pending state is pushed when sync is available. The API is not cached by the service worker. |

## Exercise Catalogue

**Confirmed inventory:** 6,554 JSON exercise entries with 6,554 unique exercise IDs, 6,554 still images, 6,554 video clips, and 25 translation JSON files in the audited tree. These counts are for the checked-out repository, not a future catalogue build.

### Data and loading

| Concern | Finding |
|---|---|
| Source of exercise records | One JSON file per exercise under `catalogue/exercises/`. |
| Generated data | `scripts/catalogue/build.mjs` generates `frontend/src/lib/exercises-data.js`, plus generated instructions, names, descriptions, and language data. Do not edit generated outputs by hand. |
| Runtime loader | `frontend/src/lib/exercises.ts` imports `EXDB` from the generated data module, applies muscle-map overlays, and builds `CATALOGUE`/`EXIDX`. The database is bundled with the app, not fetched from a live catalogue API. |
| IDs | Catalogue IDs are strings and are stored in routine/workout exercise slots. Custom exercise IDs are stored in `S.customEx`; alias/canonical-ID handling exists for catalogue imports and visual variants. |
| Fields | Raw records include fields such as `id`, `n`, `bp`, `eq`, `tg`, `mg`, `sm`, `cat`, `text`, and optional `img`, `gif`, `muscleMap`, `variant`, or `textSource`. Example source: `catalogue/exercises/0025.json`. |
| Muscles/equipment | `bp`, target/muscle fields and equipment are part of catalogue records. `frontend/src/lib/exercises.ts` applies curated muscle-map corrections and secondary-muscle additions. |
| Instructions/translations | Original catalogue text is generated from `catalogue/`; translations are under `catalogue/i18n/` and generated assets under `frontend/src/instr/`, `frontend/src/exercise-names/`, and `frontend/src/exercise-desc/`. |
| Search/filter | Shared catalogue helpers in `exercises.ts` build a searchable index and filter by body part, equipment, category, language, and aliases. Exercise picker/library UI is in `frontend/src/sheets.jsx` and the relevant views. |
| Custom exercises/media | Custom exercise metadata is profile data; custom photos/videos use `frontend/src/lib/media-store-idb.js` in browsers or native file storage in mobile builds. |

**Offline availability:** exercise metadata, names, and instructions ship in the app bundle, so catalogue browsing and search do not need a network after app installation. Media availability depends on what is packaged or already cached; the PWA has bounded media caching, not an unlimited offline media guarantee. A fresh web install still needs to download the app before it can work offline.

## Training Analytics

Analytics are calculations over workout and body records, not a separate analytics database. UI presentation is mainly in `frontend/src/views/Stats.jsx` and related body/history views. Estimates depend on the profile's exercise metadata, units, effort settings, and history completeness.

| Metric | Source/function and inputs | Calculation/output | Limitations |
|---|---|---|---|
| Training volume | `frontend/src/lib/history/volume.ts`: `workoutVolume`, `sessionVolume`, `lifetimeVolume`. Completed workout entries and set rows; profile controls include warm-ups, bodyweight, and bands. | Sums load × reps under row semantics; outputs session/lifetime load-volume in profile units. | Not a universal physiological workload measure. Bodyweight, bands, unilateral work, warm-ups, drops, and rest-pause require special counting rules. |
| Strength progression / estimated 1RM | `frontend/src/lib/onerm.ts`: `estimate1RM`, `e1rmSeries`, `best1RM`; workout loads/reps, optional RIR, selected formula. | Formula-derived max estimate by exercise over time; default formula is Epley. | Estimates are not measured maxes; formula validity declines with high reps, poor effort estimates, and inconsistent equipment/technique. |
| PRs | `frontend/src/lib/finish-workout.ts`, `frontend/src/lib/workout-date.ts`, `onerm.ts`. Session records and best set/history. | Stores exercises that reached a weight record; estimated strength records are calculated separately. | PR meaning depends on record type and history/edits; it should not be treated as a single universal record. |
| Muscle-group distribution | `frontend/src/lib/muscles.js`: `loadOfWorkouts`; exercise-to-muscle metadata and logged workouts. | Allocates effective work across primary/secondary muscles for charts/maps. | Allocation is modelled from catalogue metadata and corrections, not measured muscle activation. |
| Weekly muscle sets/targets | `frontend/src/lib/muscle-targets.js`: `weeklyMuscleSets`; state, date window, completed sets and muscle mapping. | Produces per-muscle weekly set totals/target status. | Depends on hard-set and muscle-allocation assumptions; not individualized medical guidance. |
| Recovery/fatigue | `frontend/src/lib/recovery.ts`: `fatigueOf` (`:498`), `strengthOf` (`:519`); workout history, time, exercise/muscle loading, and options. | Estimates recent fatigue and retained strength with effective-set weighting, decay/half-life and bounded values. | A heuristic model, not readiness measurement. Includes assumptions and defaults (including a 75 kg bodyweight reference in relevant calculations); missing data changes estimates. |
| Workout frequency/streak | `frontend/src/lib/streak.ts`: `streakInfo`; workout dates and optional streak rule. | Consecutive training periods and streak status. | Date/timezone and freeze-rule semantics affect interpretation; not equivalent to training quality. |
| Body-weight trend | `frontend/src/lib/bodyweight.js`: `weeklyWeights`, `bodyweightAt`, `weightRate`; dated weigh-ins and selected date/window. | Weekly rollups, interpolated/nearest usable value with a gap limit, and trend rate. | Sparse or irregular weigh-ins make trend estimates less reliable; the source is user-entered. |
| Challenges | `frontend/src/lib/challenges.js`: `factsFor`, `levelOf`, `progressOf`; workout/profile facts and challenge month. | Rule-based challenge facts, levels, and monthly progress. | Gamification rules; not a training prescription or health claim. |
| Progression recommendations | `frontend/src/lib/progression.ts`: `nextPrescription`; routine/entry settings and prior completed sessions. | Returns a policy-driven next target/decision such as hold, increase, or deload. | Only as accurate as history, plan snapshots, and load units; rule-based, not an AI/clinical recommendation. |

**Not found as an independent subsystem:** no separate source for training streaks or workout analytics persistence; they are derived from the profile data. Training load/recovery methods should be presented as estimates, not diagnoses.

**Body composition:** weigh-ins, circumference measurements, progress photos, and custom numeric/percent measurements exist. A validated body-fat or lean-mass estimation engine was not established from the reviewed code; do not treat a custom percentage field as a built-in body-composition calculation.

## Data Model

### Representative shapes

The following are minimal illustrations of fields declared and used in `frontend/src/types/model.ts`; values are placeholders, optional fields are intentionally omitted, and they are not a complete schema.

```json
{
  "unit": "kg",
  "workouts": [
    {
      "id": "workout-id",
      "d": "2026-01-10",
      "start": 1768000000000,
      "end": 1768003600000,
      "routineIds": ["routine-id"],
      "entries": [
        {
          "id": "0025",
          "rid": "routine-id",
          "sets": [
            { "w": 60, "r": 8, "done": true, "phase": "work", "rpe": 8 }
          ]
        }
      ],
      "prs": ["0025"]
    }
  ],
  "routines": [
    {
      "id": "routine-id",
      "name": "Routine name",
      "ex": [{ "id": "0025", "sets": 3, "reps": 8 }],
      "prog": "linear"
    }
  ],
  "week": { "1": ["routine-id"] },
  "dayPlan": { "2026-01-10": "routine-id" }
}
```

```json
{
  "id": "0025",
  "n": "Catalogue exercise name",
  "bp": "body part",
  "eq": "equipment",
  "tg": "target",
  "mg": "primary muscle",
  "sm": ["secondary muscle"],
  "cat": "strength",
  "text": ["instruction text"]
}
```

### Record boundaries and rules

| Data | Actual storage/model |
|---|---|
| Users/authentication | Server `api/server.js` stores account, passkey/credential, invite, and related records in `DATA_DIR/db.json`; workout/profile documents are separate `state-<uid>.json` files. A local-only profile has no server user record. |
| Profile | `frontend/src/types/model.ts` `State`; defaulted by `DEF` in `frontend/src/store/useStore.js`. Includes routines, workouts, body records, app preferences, and other modules. |
| Exercise | Catalogue source JSON plus generated runtime index; custom exercises live under the profile's `customEx`. Catalogue exercise metadata and custom user metadata are distinct from custom photos/videos. |
| Routine and plan | `Routine` has an ID, name, ordered `ex` slots, and optional folder/progression/note. Weekly and date mappings use routine IDs; flexible queue and rotation have their own structures. |
| Workout/session | `Workout.id` is the stable session identifier; `d` is the calendar day (`YYYY-MM-DD`), `start`/`end` are epoch milliseconds. `entries` reference exercise IDs and hold completed/planned sets. |
| Set | `SetRow` carries load, reps, time/distance/cardio values, completion, warm-up/work phase, intensifier rows, effort, and optional side details. Weight uses the profile unit; time is seconds, distance is metres or kilometres according to field. |
| Body measurements | `frontend/src/lib/measurements.js` and `frontend/src/views/Measurements.jsx`. One check-in per day. Circumferences are canonical cm; custom fields support cm/in, percent, kg/lb, or unitless values and preserve meaning across display-unit changes. |
| Media | Media references and exercise/profile records are distinct. Browser custom media is stored in IndexedDB; mobile media is stored through native files. Backup ZIP support is implemented separately from JSON-only backup. |
| Settings | Mainly fields in the profile state, with app UI-only state in `useUI.js`. No single central settings table or relational database. |
| Offline mutations / sync records | No independent durable mutation-log table was identified. Sync metadata is carried in profile fields such as `_ts`, `_rev`, `_wid`, `_wids`, edit stamps, and deletion records; active workout state is local-only. |

### Validation, dates, units, schema evolution

- Dates representing training/check-ins use ISO calendar strings (`YYYY-MM-DD`); timestamps and sync stamps use epoch milliseconds.
- Weights are stored in the profile's `kg` or `lb` unit. Some body/custom-measurement values instead use canonical units as documented in `lib/measurements.js`.
- IDs connect records: routine IDs from plan maps and workout entries; exercise IDs from catalogue/custom exercise records; workout IDs for session identity. Superset IDs associate adjacent entries.
- `State` is intentionally permissive for compatibility: most fields are optional and index signatures permit not-yet-migrated fields (`model.ts:1-8`, `:48-55`, `:105-122`).
- The local storage key is version-labelled `gym_state_v1`; I found no single explicit profile `schemaVersion` field or one central migration chain. Evolution is handled by default overlay, field-specific normalization, and legacy compatibility readers (for example `liftLegacy` and measurement normalization).
- API checks and normalizes selected document/record shapes, and file writes are atomic. There is not a strict database schema validating every future top-level field.
- **Recommendation:** add nutrition with a dedicated data shape and field-level validation/normalization. Avoid inventing a global schema-version migration until an actual incompatibility requires it; document any additive fields and preserve existing backup imports.

## Offline Architecture

### Can it work on an iPhone without a continuously running server?

**Yes, confirmed for the core installed local-first app.** The native app can keep state and active workout progress on-device, and a server/account is optional. Everyday logging, routines, local history, analytics, and bundled catalogue metadata do not intrinsically need a network. A PWA also supports offline use after it has been installed/loaded and cached, but it lacks native file persistence and native integrations.

| Mechanism | Confirmed behavior | Boundary |
|---|---|---|
| Browser profile | `useStore.js` persists the profile in `localStorage` under `gym_state_v1`. | Browser quota/eviction and whole-document serialization remain risks. |
| Native profile | `frontend/src/lib/mobile.js` and `useStore.js` mirror app state to a native file (`opengym-state.json`); active workout changes receive fast local persistence. | File-backed JSON, not SQLite. Keep filenames and migration behavior stable to avoid losing existing installations' data. |
| Custom media | Browser IndexedDB (`media-store-idb.js`); native file bridge for mobile. | Media is separate from JSON state; use ZIP backup where media must be included. |
| PWA assets | `public/sw.js` caches shell/static resources and bounded exercise media. Current documented implementation caps media around 150 MB/3,000 items and handles video range requests. | Cache eviction is expected; don't promise every exercise animation is always offline. |
| API | Service worker explicitly does not cache `/api/`. | Sign-in, remote sync, remote integrations, and server-only features require network/server availability. |
| Backup/restore | `frontend/src/views/Settings.jsx` exports/imports JSON and ZIP; JSON excludes photos/videos, ZIP can include media (`:382-426`, `:1277-1296`). Android supports optional auto-backup. | User must create/store backups outside app data. Restores must preserve IDs, dates, and unsupported fields. |
| Conflict resolution | `frontend/src/lib/sync-merge.ts` merges records and field stamps; server revisions/write IDs and 409 handling are in `api/server.js`. | Conflict resolution matters only when synchronizing. A new nutrition list requires explicit merge strategy on both sides. |

**Network-required operations:** first download/install of a web/PWA version; optional account/passkey auth and server sync; webhooks and integrations; openNutrition bridge; online AI coach/provider calls; catalogue refresh/build-time sources; any media not cached or packaged; app-store distribution/build services.

**No SQLite:** no SQLite local database was found in the app's persistence path. Do not describe the current application as SQLite-based or assume a relational transaction model.

## Mobile Architecture

### Capacitor and native projects

`frontend/capacitor.config.json` currently declares app name `openGym` and Android application ID `ch.duartesantos.opengym`; `frontend/android/app/build.gradle` repeats the Android ID. iOS identity is managed in `frontend/ios/App/App/Info.plist` and Xcode project build settings. Android includes standard and offline variants. iOS minimum deployment target is 15.5 in the checked-in project configuration.

Capacitor presents the same web application in native shells. Native bridges are selectively used for file persistence, secure storage, camera/QR, notifications, Health, backup folder access, and sharing/printing. It is not a separate native rewrite of workout planning.

### Native-only or enhanced functions

| Capability | Implementation and platform boundary |
|---|---|
| Apple Health | `frontend/src/lib/health-sync.js` and `frontend/ios/App/App/AppleHealthPlugin.swift`; requires iOS native HealthKit permissions/plugin. Not available in an ordinary web PWA. |
| Health Connect | `frontend/src/lib/health-connect.js` and `frontend/android/app/src/main/java/ch/duartesantos/opengym/HealthConnectPlugin.java`; native Android integration. |
| Apple Watch | `frontend/ios/App/` includes `Watch`, `WatchCore`, `WatchWidgets`, `OpenGymWidgets`, and Live Activity code; sync/protocol includes `frontend/src/lib/watch-sync.js`. Requires native iOS/watch distribution. |
| Wear OS | `frontend/android/wear/` Kotlin/Compose app uses the watch sync protocol. Requires Android native packaging. |
| Garmin | `frontend/garmin/` Connect IQ/Monkey C app with cut-down snapshot via `frontend/src/lib/garmin-snapshot.js`; independent watch app build/deployment. |
| Notifications/files | Capacitor plugins and `frontend/src/lib/mobile.js`; PWA browser capabilities differ and are permission/browser dependent. |
| Core plans/logging/catalogue | React app; available on PWA and native shell, offline subject to local app data and cached/package contents. |

**Branding risk:** changing display name is separate from changing native bundle/application IDs. Changing IDs can make an install appear as a different app and strand existing on-device data unless migrated. Keep IDs and local filenames stable for an in-place personal update, or design explicit backup/restore migration before shipping a separately identified app.

## Licensing and Media

This is a technical summary of repository notices, not legal advice.

| Asset/code | Confirmed terms and implication |
|---|---|
| Project code | Root `LICENSE` is GNU AGPL v3.0. Personal/non-commercial intent does not replace the license conditions that apply if software is conveyed/distributed or made available to other users over a network. |
| App-store exception | `NOTICE.md` says the section 7 Apple App Store/Google Play permission covers only builds published by upstream copyright holder Duarte Santos. It does **not** extend to forks or modified versions. Do not assume the upstream exception grants PulseFit store distribution rights. |
| Exercise images/animations | Gym visual media are not AGPL. `NOTICE.md` permits an unmodified non-commercial fork to retain repository media at 180×180 px with notice. It prohibits reuse/extraction as independent media and AI training/prompting/generation input. Larger media require their own license; do not add them to this fork or packages without explicit authorization. |
| Exercise text | `NOTICE.md` identifies 1,324 `textSource: "exercisedb"` entries as MIT-derived from ExerciseDB/hasaneyldrm dataset and reproduces the MIT notice. Remaining catalogue content/translations are described as openGym AGPL content. Keep `NOTICE.md` and source attribution. |
| Muscle-map geometry | `frontend/src/lib/body-paths.js` derives from MuscleMap under MIT; the notice requires retaining copyright/license text. |
| Other packages/assets | `NOTICE.md` documents several direct third-party integrations, including QR rendering/decoding and native barcode scanning. Frontend/API manifests list direct dependencies. **Not verified:** a full transitive dependency license inventory was not run. |
| Branding | No separate grant to use upstream project marks for a fork was established by the reviewed notices. Use original PulseFit naming/artwork and do not imply endorsement. |

**Practical recommendation:** keep `LICENSE`, `NOTICE.md`, and relevant embedded dependency notices in any distribution. For personal non-commercial use, the documented 180 px media allowance is the explicit permission found; it does not make every asset or distribution channel unrestricted. Obtain legal review before distributing the fork, especially through an app store.

## PulseFit Customization

| Requirement | Existing support / recommended approach |
|---|---|
| Preserve interface and architecture | Keep the current React views, planning flow, state store, helper layer, and Capacitor shell. Limit branding to visible names/icons/colors rather than a redesign. |
| Rename and brand PulseFit | **Not yet implemented.** Replace visible brand labels, PWA metadata, native display name, and artwork. Preserve bundle IDs, state keys, and native filenames for an in-place update unless a deliberate app identity/data migration is planned. Files include `frontend/index.html`, `frontend/public/manifest.json`, `frontend/capacitor.config.json`, `frontend/android/app/build.gradle`, Android localized strings, iOS `Info.plist`, app icon catalogs, and `frontend/resources/`. |
| Disable integrated AI coaching | Coach is an optional module in `frontend/src/lib/modules.js`, but `isOn()` treats a missing setting as enabled. The offline build capability list in `lib/build-caps.js` disables Coach entirely. **Recommendation:** explicitly default the PulseFit profile/module off and remove/disable coach entry points and network/provider capability consistently; hide-only behavior is not the same as a hard disable. Preserve workout history and coach artifacts unless the user explicitly requests deletion. |
| Keep workout functionality/analytics | Already implemented; avoid modifying workout storage or progression semantics for branding or nutrition. |
| Keep permitted catalogue/media | Bundle catalogue as currently generated; retain media notice and limits. Avoid adding or repackaging larger media without a direct license. |
| Preserve offline-first operation | Existing phone-local profile and backup support provide a base. Test fresh install, force-quit/reopen, offline start, active-session recovery, backup restore, and optional reconnection; don't make the API a startup dependency. |
| Preserve Health | Keep native HealthKit/Health Connect modules opt-in and permission-gated. PWA cannot provide equivalent native store access. |
| Personal JSON backups | Existing JSON export/import covers profile state; media ZIP is separate. Extend/verify import/export when a nutrition field is added. Keep backward compatibility and avoid renaming current backup keys/files without migration. |
| Optional homelab sync | Existing API flow is optional. New mutable collections need explicit client merge and server stamp support before claiming they sync safely. |
| Avoid local auth | Already supported in local-only mode. Do not remove the optional server authentication architecture unless server sync is intentionally discarded; it does not block local personal use. |

## Nutrition Integration

### Current state

**Confirmed:** `frontend/src/lib/sister-nutrition.js` integrates with the separate openNutrition service. It reads an opt-in `opennutrition.summary.v1` endpoint, normalizes daily energy/protein/carbohydrate/fat, optional targets, protein-meal count, and fasting data, and caches the summary locally. The link/token is device-local; the token is kept in secure storage where available. This is read-only, network-backed, excluded from the offline build, and not a local food/meal tracker. See `frontend/src/lib/sister-nutrition.js:1-30`, `:44-91`.

### Recommended local module

Add local nutrition as an independent domain area, not as extra fields on completed workouts:

1. **Types and state:** add `frontend/src/types/nutrition.ts` (or a focused type section in `model.ts`) for foods, servings, meals, recipes, daily targets, and logged food entries. Add a top-level optional nutrition property in `State` and a default/normalizer in `useStore.js`. Keep existing `Workout`, `Entry`, and `SetRow` shapes unchanged.
2. **IDs and dates:** use stable generated IDs for user-created food/recipe/meal records and log entries; use ISO local calendar date for day association. Document serving units and whether nutrient values refer to a base quantity or a serving. Avoid embedding locale-formatted strings as canonical values.
3. **Food source:** choose between user-created foods only, a locally bundled/licensed dataset, or a separately integrated remote catalogue. Do not scrape or bundle an unlicensed catalogue. A remote search should be optional and clearly distinct from local food lookup.
4. **Pure domain helpers:** create `frontend/src/lib/nutrition.ts` for nutrient scaling/aggregation, target comparison, and date summaries, with nearby focused tests. Keep calculations independent of React and network access.
5. **UI:** build a separate nutrition screen and components for search, custom foods, meal composition, recipes, targets, and history; expose it through existing navigation/module patterns. Keep the existing workout screens and workflow intact.
6. **Offline:** bundle any permitted starter data or rely on user-created foods. Log/edit meals and inspect recent history without network. Keep remote search and openNutrition linking optional.
7. **Sync:** if nutrition sync is desired, extend `frontend/src/lib/sync-merge.ts` with explicit ID-based union/edit/delete semantics and extend `api/sync-stamps.js` in lockstep. Add server normalization/limits and merge tests. Do not merely add an array and assume the existing merge covers it: unknown top-level fields can follow a winner profile rather than merge records.
8. **Backups:** include the new top-level property automatically in full-state JSON, validate and preserve it on restore, and test an old backup without nutrition. Media ZIP should remain separate unless food photos are introduced.
9. **Dashboard:** expose derived daily calorie/macro summaries from pure helpers; combine with training/body indicators in a new dashboard composition layer without changing the record sources.

**Not specified by the request and not assumed:** a particular food database, barcode provider, nutrient source/license, target calculation formula, meal-time granularity, recipe serving model, or body-fat estimation formula. These choices affect licensing, offline size, data quality, and user expectations and should be decided before implementation of catalogue/search.

## Risks and Mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| JSON document growth / write cost | Profile persistence and server sync rewrite a growing document; browser storage quota and mobile file handling are finite. | Keep nutrition records compact; avoid duplicating catalogue data into every meal; add size/performance tests; do not migrate to SQLite without measured need. |
| Local data loss | Browser storage may be cleared; native local-first state is user-owned and lacks remote recovery unless paired. | Surface periodic backup reminders, test JSON/ZIP restore, preserve native filenames and state key, and test interrupted writes/startup recovery. |
| Sync silently loses new data | Existing merge logic is domain-aware, and unknown fields may not get item-level union/deletion semantics. Server stamp handling is mirrored separately. | Design nutrition conflict semantics first; implement and test client/API parity, concurrent additions, same-entry edits, deletes, and old clients. |
| Offline capability overpromised | API routes and external integrations are not service-worker cached; PWA media is bounded. | Separate “works offline after install” from first install, remote services, and media availability. Test airplane mode on PWA and real iPhone. |
| Unclear schema evolution | No global `schemaVersion`; defaults and targeted legacy readers are distributed. | Use additive fields and explicit normalizers; backup compatibility fixtures; document any migration and retain unknown fields where appropriate. |
| Dependency/native plugin drift | Capacitor plugins must stay compatible across Android/iOS SDKs and current Vite/React stack. | Avoid dependencies for basic nutrition; pin through npm lockfiles; validate native builds and plugin permissions on target devices. |
| Mobile identity/data migration | App ID, local filenames, or key changes can appear as a new app and strand local history. | Decide in-place vs. separate install before changing identifiers; preserve current identity for in-place use; prove backup/restore migration first. |
| Media licensing / store rules | Media is separately licensed, and upstream store exception excludes forks. | Keep only allowed unmodified 180 px assets with notices; do not use media in AI; review store/distribution rights independently. |
| Analytics interpretation | Volume, recovery, muscle distribution, and 1RM are estimates driven by user data and heuristics. | Label estimates and assumptions; avoid medical claims; test formulas and unit handling with known cases. |
| Catalogue bundle size/search startup | Entire generated catalogue is imported at runtime; media cache is large but capped. | Measure build output/startup before optimizing; preserve offline catalogue behavior; avoid needless duplicate food datasets. |
| Personal nutrition data sensitivity | Meals, weight, and health connections are sensitive personal data. | Keep local by default; minimize network permissions; make sync/remote lookup opt-in; protect server backups and tokens. |
| Upstream maintenance drift | This is a fork of an actively maintained project with generated files and mirrored logic. | Keep changes small and isolated; follow upstream source-of-truth generation; document cherry-pick conflicts and test API/frontend parity. |

## Implementation Roadmap

Roadmap is a recommendation, not completed work. No extra dependency is necessary for the first six phases.

### Phase 1: PulseFit branding and personal configuration

- **Modify:** `frontend/index.html`, `frontend/public/manifest.json`, `frontend/capacitor.config.json`, `frontend/android/app/build.gradle`, `frontend/android/app/src/main/res/values/strings.xml`, `frontend/android/app/src/main/res/values-it/strings.xml`, `frontend/android/app/src/main/res/values-ja/strings.xml`, `frontend/ios/App/App/Info.plist`, `frontend/ios/App/App/Assets.xcassets/`, `frontend/resources/`, and visible brand references in app UI/locales.
- **New files:** original PulseFit icon/splash artwork if not adapted from existing permitted project artwork; no new code module required.
- **Complexity:** Medium; brand strings/assets exist across web, Android, and iOS.
- **Risks:** native app IDs, storage keys, and filenames can affect upgrades/data. Do not rename them as cosmetic cleanup. Ensure upstream marks/assets are not implied to be PulseFit-owned.
- **Tests:** locale/string checks, frontend build, PWA manifest check, Android/iOS build or simulator smoke test as available.
- **Acceptance:** app visibly says PulseFit on selected surfaces; app launches on target platforms; existing local data survives an in-place update; no workout UI redesign.

### Phase 2: Disable unnecessary modules and AI coaching

- **Modify:** `frontend/src/lib/modules.js`, `frontend/src/lib/build-caps.js`, `frontend/src/App.jsx`, coach entry points/sheets under `frontend/src/`, settings/module surfaces, and coach API/configuration paths under `api/` only if the PulseFit distribution is intended to remove server coach capability too.
- **New files:** focused tests for explicit module defaults/build gating if existing module tests do not cover the PulseFit configuration.
- **Complexity:** Low for hiding a module; Medium for an actual build/server hard-disable.
- **Risks:** module hiding alone does not delete coach code, stored data, secrets, or server capability. `isOn()` treats an unset module as on, so set a deliberate PulseFit default.
- **Tests:** module availability/default tests; verify workout planning, logging, and history remain reachable and unchanged.
- **Acceptance:** Coach is unavailable in the intended PulseFit build/configuration; no coach provider call is possible through that build; training data is retained.

### Phase 3: Validate offline-first operation

- **Modify only if gaps are found:** `frontend/src/store/useStore.js`, `frontend/src/lib/mobile.js`, `frontend/src/lib/build-caps.js`, `frontend/src/main.jsx`, `frontend/public/sw.js`, and relevant sync/backup helpers.
- **New files:** focused regression tests for offline startup, active workout recovery, and backup compatibility; device test notes may be maintained outside application code.
- **Complexity:** Medium; behavior differs between browser/PWA, iOS, and Android.
- **Risks:** testing only a browser tab does not prove native file persistence, Health, watch, or notification behavior.
- **Tests:** airplane-mode fresh/relaunch flow on iPhone; PWA offline after first load; log/edit/finish a workout offline; JSON/ZIP export/import; reconnect with and without a conflicting device.
- **Acceptance:** local profile boot, routine edits, exercise metadata lookup, logging, history, and restore work without contacting an API; failures to sync are visible and recoverable.

### Phase 4: Integrate nutrition tracking

- **Modify:** `frontend/src/types/model.ts`, `frontend/src/store/useStore.js`, navigation/module registration in `frontend/src/lib/modules.js` and `frontend/src/App.jsx`, and optionally `frontend/src/lib/sync-merge.ts` plus `api/sync-stamps.js` when server sync is in scope.
- **New files:** `frontend/src/types/nutrition.ts`, `frontend/src/lib/nutrition.ts`, `frontend/src/lib/nutrition.test.js`, nutrition view/components, and focused import/merge tests. Exact UI filenames depend on the settled design.
- **Complexity:** Medium for custom foods/manual meals; High if food database, barcode scanning, recipe import, or multi-device sync is included.
- **Risks:** data source licensing, serving units, calorie/macronutrient accuracy, merge semantics, and profile JSON growth.
- **Tests:** nutrient scaling/summing, date boundaries, targets, custom foods/recipes, old backup import, duplicate/concurrent sync and deletion behavior.
- **Acceptance:** users can create/search permitted local foods, record meals, see daily totals/history offline, and export/restore data without changing workout record structure.

### Phase 5: Unified training, nutrition, and health dashboard

- **Modify:** `frontend/src/views/Home.jsx`, `frontend/src/views/Stats.jsx`, and existing summary/card components as appropriate; expose selectors/helpers from `frontend/src/lib/`.
- **New files:** focused dashboard summary helper and tests if the view logic would otherwise duplicate calculations.
- **Complexity:** Medium.
- **Risks:** confusing estimates with measured health values, expensive full-history recomputation, and cluttering the existing interface.
- **Tests:** summary date ranges, missing nutrition/Health data, unit changes, offline rendering, and performance on a large profile.
- **Acceptance:** one compact view composes existing training/body summaries and local nutrition totals, preserves existing views, and renders gracefully when optional data is absent.

### Phase 6: Improve personal import/export

- **Modify:** `frontend/src/views/Settings.jsx`, `frontend/src/components/backup-restore.js`, and `frontend/src/lib/backup-media.js` only if current format does not preserve new fields or user needs.
- **New files:** versioned backup fixtures/tests and brief user documentation if the format changes.
- **Complexity:** Low for verifying current whole-state JSON behavior; Medium for backward compatibility/media migration.
- **Risks:** exporting secrets, dropping unknown fields, partial import, or accidentally changing the existing backup contract.
- **Tests:** import older openGym JSON with no nutrition fields; round-trip current JSON; ZIP media restore; malformed/oversized input handling.
- **Acceptance:** personal JSON backup contains nutrition state and existing training/body records; restore does not require a server; current backups still import.

### Phase 7: Optional native iOS and homelab enhancements

- **Modify if requested:** `frontend/ios/App/App/AppleHealthPlugin.swift`, `frontend/src/lib/health-sync.js`, relevant iOS/watch files; homelab API work in `api/server.js`, `api/sync-stamps.js`, `api/openapi.yaml`, and deployment docs.
- **New files:** native tests/permissions/docs for any added Health fields; sync tests and deployment documentation for nutrition sync.
- **Complexity:** High, because native privacy permissions, store review, API compatibility, and conflict behavior need end-to-end validation.
- **Risks:** HealthKit entitlement/permission restrictions, bundle identity, network exposure, data synchronization conflicts, and upstream store exception limits.
- **Tests:** iOS device Health permission/revocation; serverless local use remains unaffected; self-hosted sync tests with concurrent clients and backups.
- **Acceptance:** local use remains fully functional without the homelab; users opt in to each native/remote feature; synchronization handles nutrition records without altering workout history.

## File Modification Matrix

Only the requested report is changed by this audit. The following table maps likely future PulseFit work; these are proposals, not modifications made here.

| File path | Current responsibility | Proposed change | Risk | Priority |
|---|---|---|---|---|
| `frontend/index.html` | Web title/meta and manifest link | PulseFit web/PWA visible branding | Low | P1 |
| `frontend/public/manifest.json` | PWA app name, short name, icons/display | PulseFit display metadata and original icons | Low | P1 |
| `frontend/resources/icon.svg` | Source app icon | Create/adapt original PulseFit icon | Low | P1 |
| `frontend/resources/icons/*.svg` | Theme/seasonal icon sources | Rebrand icons that ship in intended build | Low | P1 |
| `frontend/capacitor.config.json` | Capacitor app name and app ID | Change display name; preserve app ID for in-place update | High if ID changes | P1 |
| `frontend/android/app/build.gradle` | Android IDs and build variants | Update user-facing labels/branding only; review IDs separately | High if ID changes | P1 |
| `frontend/android/app/src/main/res/values/strings.xml` | Default Android strings | Change app label/branding | Low | P1 |
| `frontend/android/app/src/main/res/values-it/strings.xml` | Italian Android strings | Update localized app label if applicable | Low | P1 |
| `frontend/android/app/src/main/res/values-ja/strings.xml` | Japanese Android strings | Update localized app label if applicable | Low | P1 |
| `frontend/ios/App/App/Info.plist` | iOS app display name/configuration | PulseFit display name; preserve bundle identity unless migration planned | High if ID changes | P1 |
| `frontend/ios/App/App/Assets.xcassets/` | iOS app icons/splash assets | Replace with original PulseFit assets | Medium | P1 |
| `frontend/src/components/BrandLogo.jsx` | Shared in-app logo/brand UI | Replace visible openGym mark with PulseFit mark | Low | P1 |
| `frontend/src/locales/` | Localized user-facing strings | Update project-name references consistently | Medium | P1 |
| `frontend/src/lib/modules.js` | Optional module registry/default resolution | Explicitly disable Coach in PulseFit defaults | Medium | P2 |
| `frontend/src/lib/build-caps.js` | Build-specific feature capability gates | Ensure Coach is absent from PulseFit build if hard-disabled | Medium | P2 |
| `frontend/src/App.jsx` | App shell, screens, navigation | Remove/hide Coach surfaces and later expose Nutrition | Medium | P2/P4 |
| `frontend/src/views/Settings.jsx` | Settings, export/import, module controls | PulseFit settings/backup integration; avoid altering backup contract | Medium | P1/P6 |
| `frontend/src/store/useStore.js` | Profile defaults, local persistence, sync | Add normalized nutrition state; preserve existing keys/file names | High | P4 |
| `frontend/src/types/model.ts` | Shared profile and workout data types | Add optional top-level nutrition state only; do not mutate workout types | Medium | P4 |
| `frontend/src/types/nutrition.ts` *(new)* | No current responsibility | Define local nutrition domain shapes and units | Medium | P4 |
| `frontend/src/lib/nutrition.ts` *(new)* | No current responsibility | Pure nutrient aggregation, scaling, target, and date helpers | Medium | P4 |
| `frontend/src/lib/nutrition.test.js` *(new)* | No current responsibility | Test nutrient math, dates, and edge cases | Low | P4 |
| `frontend/src/views/Nutrition.jsx` *(new)* | No current responsibility | Dedicated nutrition screen | Medium | P4 |
| `frontend/src/components/nutrition/` *(new)* | No current responsibility | Food, meal, recipe, and target UI | Medium | P4 |
| `frontend/src/lib/sister-nutrition.js` | Optional read-only openNutrition bridge | Keep separate; optionally reuse display-only summary contract | Medium | P4 |
| `frontend/src/lib/sync-merge.ts` | Client record/field merge and deletion semantics | Add explicit nutrition record merge if nutrition sync is enabled | High | P4/P7 |
| `api/sync-stamps.js` | Server-side sync stamp parity | Mirror client nutrition stamp/merge support | High | P7 |
| `api/server.js` | JSON API, normalization, persistence, sync conflicts | Add bounded nutrition validation only if needed for synced data | High | P7 |
| `api/openapi.yaml` | API contract | Update only if new API routes or payload contract require it | Medium | P7 |
| `frontend/src/views/Home.jsx` | Home dashboard | Add compact unified summary after nutrition model stabilizes | Medium | P5 |
| `frontend/src/views/Stats.jsx` | Training analytics | Add nutrition history/chart links without duplicating calculations | Medium | P5 |
| `frontend/src/components/backup-restore.js` | Backup import confirmation/handling | Ensure nutrition survives restore and old backups remain valid | Medium | P6 |
| `frontend/src/lib/backup-media.js` | ZIP backup media handling | Extend only if nutrition adds media such as food photos | Medium | P6 |
| `frontend/public/sw.js` | PWA offline asset/media caching | Change only if new offline data/assets require cache policy | Medium | P3/P4 |
| `frontend/src/lib/mobile.js` | Capacitor persistence, plugins, notifications/files | Preserve local persistence; add native capability only if required | High | P3/P7 |
| `frontend/ios/App/App/AppleHealthPlugin.swift` | Native iOS Health bridge | Modify only for a clearly scoped HealthKit addition | High | P7 |
| `frontend/src/lib/health-sync.js` | Cross-platform Health sync rules | Keep opt-in; avoid mixing nutrition food logs into workout sync | High | P7 |
| `NOTICE.md` | License and asset attribution | Preserve; update only for new third-party assets/dependencies | High | All |

## Open Questions

1. **Food data source:** Should the first release support manual/custom foods only, or include a bundled/licensed catalogue or remote barcode/search provider?
2. **Nutrition scope:** Are meals and recipes required for the first version, or are daily calorie/macronutrient entries sufficient?
3. **Targets:** Are daily energy/protein/carbohydrate/fat goals manually set, varied by day, or calculated from body data? No formula is assumed in this audit.
4. **Units and servings:** Which quantity/serving units should be supported, and should recipes store total nutrients, ingredient quantities, or both?
5. **Sync:** Should nutrition remain device-local initially, or be synchronized through the optional homelab API from its first release?
6. **Brand identity:** Is PulseFit intended to replace an installed openGym app in place, or install side-by-side? This determines whether native bundle/application IDs may change.
7. **Distribution:** Is the target personal sideloading/private deployment, or public App Store/Play distribution? Upstream's store exception explicitly excludes forks.
8. **Dashboard:** Which training, body, health, and nutrition summaries are most important on the primary Home screen, and which should stay in Stats?

## Recommended First Development Task

Start with **Phase 1: a narrowly scoped PulseFit branding pass**, preserving the React screens and existing openGym data architecture. Update web/PWA/native display names and original icon assets; keep native app IDs, `gym_state_v1`, and native persistence filenames unchanged for an in-place personal update. Run localization and web/native build checks before changing behavior. This establishes the PulseFit identity while minimizing data-loss, licensing, and architecture risk; then verify local-only use before adding nutrition.
