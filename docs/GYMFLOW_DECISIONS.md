# GymFlow approved decisions

GF-AUDIT-002 · approval date **2026-12-02** for the original GF-AUDIT-002 entries. The decision status records owner approval. Implementation status is assessed separately against the [technical baseline](GYMFLOW_CONTEXT.md) and [roadmap](GYMFLOW_ROADMAP.md). OP-000 and OP-001 remain historical records in the [development log](GYMFLOW_DEVELOPMENT_LOG.md).

## Agent-assisted development

### GF-AGENT-001 — Current applicability

The Product Owner authorized the five-role operating model on 2026-12-03. It updates the six-specialist inventory recorded in GF-AGENT-001.1 and GF-ROADMAP-001.2. Product and UX preparation and architecture advice belong to the Product & Architecture Advisor, with repository-specific work planning assigned to `planner`. The Codex main session remains responsible for coordination and the Product Owner retains acceptance and merge authority.

For GF-AGENT-001.2, the current [workflow](GYMFLOW_AGENT_WORKFLOW.md) defines S/M/L, one shared-tree writer, approval gates, and the authorized `LOCAL_NATIVE` and `CLOUD_DELEGATED` execution models. The existing caps of three concurrent subagents, delegation depth one and two automatic correction rounds apply. GF-AGENT-001.3 continues to require separate static, native runtime and workflow evidence. The [verification guide](GYMFLOW_AGENT_VERIFICATION.md) records where each form of evidence applies. The original decision entries remain below with their approval context.

### GF-AGENT-001.1 — Agent organization

Decision status **APPROVED** · option **B** · implementation **PLANNED**.

Use the Controller as main orchestrator plus six specialists: Product / UX, Architecture, Implementation, QA / Test, Reviewer and Documentation. Use the role responsibilities in the [workflow](GYMFLOW_AGENT_WORKFLOW.md). Evaluate actual role separation and review quality independently.

**Rationale.** Separating design, implementation, testing, review and documentation supports traceability and evaluation.

**Roadmap.** GF-AGENT-002B–C, GF-AGENT-003A–E. [Related documentation](GYMFLOW_AGENT_WORKFLOW.md).

### GF-AGENT-001.2 — Controlled automation

Decision status **APPROVED** · option **B** · implementation **PLANNED**.

Controller selects and launches roles inside approved scope with at most three concurrent subagents, delegation depth one, one production writer, no conflicting edits and two automatic correction rounds. Apply the logical write matrix, parallel handoffs, human gates and five outcome statuses in the [workflow](GYMFLOW_AGENT_WORKFLOW.md). Technical enforcement needs separate evidence. A failed required launch blocks the task unless the owner explicitly approves fallback.

**Rationale.** Supports controlled automation, mobile supervision and owner authority.

**Roadmap.** GF-AGENT-002C, GF-AGENT-003D–E. [Related documentation](GYMFLOW_AGENT_WORKFLOW.md).

### GF-AGENT-001.3 — Native agent verification

Decision status **APPROVED** · option **B** · implementation **Framework documented; execution NOT TESTED**.

Verify static configuration, runtime behavior and the complete workflow separately in CLI, VS Code, Cloud and phone-controlled Cloud. Use [RT-01–RT-14 and result definitions](GYMFLOW_AGENT_VERIFICATION.md). Cloud limitations can leave local development viable; required launch failures still block the individual task absent approved fallback.

**Rationale.** Configuration alone cannot demonstrate delegation, isolation or orchestration.

**Roadmap.** GF-AGENT-002A–D, GF-AGENT-003A–E. [Related documentation](GYMFLOW_AGENT_WORKFLOW.md).

## Documentation

### GF-DOC-001.1 — Extended documentation model

Decision status **APPROVED** · option **B** · implementation **Documents established in GF-BASE-001**.

Maintain public README, mandatory AGENTS instructions, technical context, decision register, roadmap, workflow, verification, development log and thesis notes/research register. Review affected documents on each material task and cross-reference their authoritative owners.

**Rationale.** Clear ownership supports consistency, maintainability and research traceability.

**Roadmap.** GF-BASE-001A–E. [Related documentation](../AGENTS.md).

### GF-DOC-001.2 — Exercise duration

Decision status **APPROVED** · option **A** · implementation **IMPLEMENTED in DUR-1B; documentation aligned**.

Exercise default 10 min, range 5–30 min, 1-minute increments and presets 5/10/15/20/25/30. Store in `activeDraft.exercises[].durationMinutes`; support older records missing the field. Workout root duration is separate, defaults to 45 min and offers 30/45/60/75/90/105/120. The earlier 5-minute step / 60-minute maximum proposal is SUPERSEDED. No code change.

**Rationale.** Preserves fine-grained entry and avoids regression.

**Roadmap.** GF-BASE-001B. [Related documentation](../AGENTS.md).

## CI/CD

### GF-CI-001.1 — Controlled continuous integration

Decision status **APPROVED** · option **B** · implementation **PLANNED**.

Plan npm ci, lint, npm test, image audit, build, typecheck after TS foundation and applicable automated Chromium regressions. Preserve SAFE tests. Prefer Node.js 24 LTS subject to compatibility verification before aligning engines, .nvmrc, README, local, CI and supported Cloud runtimes. Verify repository protection capabilities: PR and required checks, no unauthorized direct push, force push, deletion or auto-merge, owner-controlled merge, outdated PR recheck and relevant discussion resolution. Avoid a technical approver requirement that blocks the sole owner. Broader matrix includes Chrome, Firefox, Edge, Opera, Safari, physical Android and iOS; emulation is separate.

**Rationale.** Reproducible CI evidence supports controlled mobile development.

**Roadmap.** CI-001A–E. [Related documentation](../package.json).

## Functional MVP

### GF-MVP-001.1 — Home dashboard

Decision status **APPROVED** · implementation **PARTIAL**.

Keep Today / Tänään as the concise mobile entry point with workout suggestion, day selection, start, resume, prior workout summary, weekly overview and compact weekly calendar. Limit dashboard metrics.

**Rationale.** Answers immediate workout questions with minimal navigation.

**Roadmap.** UI-002, HOME-1. [Related documentation](../README.md).

### GF-MVP-001.2 — Workout logging

Decision status **APPROVED** · implementation **PARTIAL**.

Preserve reps-first logging, set model, autosave, duration separation, warmups and reliable saves. Add, replace, skip and reorder exercises per session; support free-form workouts later. Permanent program updates need a separate explicit confirmed action. Rest timer is optional.

**Rationale.** Flexible logging preserves the persistent program.

**Roadmap.** WORKOUT-1, WORKOUT-2. [Related documentation](../README.md).

### GF-MVP-001.3 — History and calendar

Decision status **APPROVED** · implementation **PARTIAL**.

Support chronological and monthly views, multiple sessions per day with individual selection, comments, duration, completed-session editing, search/filter and confirmed deletion. CAL-1 and CAL-2 cover completed sessions; CAL-3 through CAL-5 cover planned entries, move/cancel and optional reminders. Planned entries and completed sessions remain separate. Preserve original historical content after program changes.

**Rationale.** Reliable history survives changes to programs and the bank.

**Roadmap.** HIST-SAFE-1, HIST-1–3, CAL-1–5. [Related documentation](../README.md).

### GF-MVP-001.4 — Progress

Decision status **APPROVED** · implementation **PARTIAL**.

Use saved sessions as the single source for consistently defined records and statistics. Add exercise selection, exercise history, charts, date filters and weekly/monthly summaries. Achievements are optional.

**Rationale.** Calculation reliability precedes visualization.

**Roadmap.** PROG-1–3, ACH-1. [Related documentation](../README.md).

### GF-MVP-001.5 — Program editor and exercise bank

Decision status **APPROVED** · implementation **PARTIAL**.

Create, rename, copy, delete and reorder days; add, remove and reorder exercises. Bank supports stable IDs, Finnish names and English readiness, muscle/equipment, tracking type, imageKey, alternatives, notes, active/archive, search/filter and user entries. Reuse Excel master and mapped assets. Prefer archive when history references the exercise. Multiple programs and sharing are later.

**Rationale.** Moves beyond demo content while protecting historical data.

**Roadmap.** HIST-SAFE-1, EXB-1–2, PROGRAM-1–2. [Related documentation](../README.md).

### GF-MVP-001.6 — Settings and data management

Decision status **APPROVED** · implementation **PARTIAL**.

Support profile, Finnish, light/dark/system, approved themes, export, validated import without silent overwrite, backup/restore and safe demo reset. English and other units may follow. Accounts and Garmin belong to later architecture.

**Rationale.** Local data needs recovery and portability.

**Roadmap.** UI-007, SETTINGS-1, DATA-1–2. [Related documentation](../README.md).

### GF-MVP-001.7 — Product version strategy

Decision status **APPROVED** · implementation **0.x IMPLEMENTED; 1.0 and 2.0 PLANNED**.

0.x is the local baseline. 1.0 is a standalone TypeScript/MUI MVP with themes, editable programs, exercise bank, editable history, calendar, statistics, backup and verified PWA/offline. 2.0 adds backend, accounts, database, isolation, synchronization and conditional external integrations.

**Rationale.** Separates standalone delivery from production complexity.

**Roadmap.** Phases 7–9. [Related documentation](../README.md).

## Technology

### GF-TECH-001.1 — Gradual TypeScript migration

Decision status **APPROVED** · option **A** · implementation **PLANNED**.

Incrementally migrate foundation, domain models, utilities/data, hooks/components and strict checking/final QA. Keep PRs small and separately reviewed. Preserve runtime validation, behavior, storage keys and compatibility; avoid unjustified any and unrelated features.

**Rationale.** Incremental migration limits regression risk.

**Roadmap.** TS-0–TS-4. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-TECH-001.2 — MUI and MD3-inspired design system

Decision status **APPROVED** · option **A** · implementation **PLANNED**.

Use Material UI with a centralized custom MD3-inspired theme, shared components/tokens and existing GymFlow identity and workout interactions. Evaluate actual accessibility and design conformity.

**Rationale.** Shared components support maintainability and coherence.

**Roadmap.** UI-001A–E, UI-002–008. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-TECH-001.3 — Color themes

Decision status **APPROVED** · option **A** · implementation **PLANNED**.

Warm Beige by default plus Slate Blue and Forest Green. All support light, dark and system modes. Green means saved/completed/accepted, amber means selection/suggestion/attention, neutral means standard action/cancel, muted red/brown means error/destruction. Approve final tokens after contrast and accessibility checks; examples are proposals.

**Rationale.** Personalization preserves shared semantics.

**Roadmap.** UI-001B–C. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-TECH-001.4 — Migration sequence

Decision status **APPROVED** · option **A** · implementation **PLANNED**.

Finish TypeScript before broader MUI adoption. Build MUI foundation then shared components and views; coordinate view work with functional tasks to avoid duplicate builds. Keep migrations separate.

**Rationale.** Separates regression diagnosis, review and research evidence.

**Roadmap.** TS-4, UI-001A–E, UI-002–008. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-TECH-001.5 — Accessibility and mobile-first

Decision status **APPROVED** · option **A** · implementation **PLANNED evaluation**.

Target applicable WCAG 2.2 AA and project goal of 44 × 44 CSS-pixel important touch targets. Check contrast, non-color status cues, keyboard, visible focus, dialog focus, screen-reader labels, responsiveness and overflow. Essential offline resources should be local. Claim conformance only with suitable evaluation.

**Rationale.** Design for accessibility and mobile use across development.

**Roadmap.** UI-008, MOBILE-1C. [Related documentation](GYMFLOW_ROADMAP.md).

## Architecture

### GF-ARCH-001.1 — Hybrid backend architecture

Decision status **APPROVED** · option **C** · implementation **PLANNED**.

Target Supabase/PostgreSQL and Supabase Auth for production. Keep React/TypeScript frontend logic. Use separate Python/FastAPI integration service only when requirements and POC evidence justify it.

**Rationale.** Managed data and auth reduce backend duplication.

**Roadmap.** ARCH-1–3. [Related documentation](GYMFLOW_CONTEXT.md).

### GF-ARCH-001.2 — Relational data and session snapshots

Decision status **APPROVED** · option **A** · implementation **PLANNED**.

Separate profiles, settings, exercises, programs, days, program exercises, completed sessions, exercise logs, sets, planned entries, connections and imported activities. Use stable IDs, explicit ownership, session snapshots, derived statistics, external provenance and version-controlled migrations. Exact schema, constraints, indexes and migration strategy require dedicated approval.

**Rationale.** Preserves data integrity through program evolution.

**Roadmap.** HIST-SAFE-1, ARCH-2. [Related documentation](GYMFLOW_CONTEXT.md).

### GF-ARCH-001.3 — Authentication and RLS

Decision status **APPROVED** · option **A** · implementation **PLANNED**.

Use Supabase Auth and per-user RLS. Keep standalone MVP account-free. Plan registration, email verification, password recovery, sessions/logout, deletion, export and explicit migration of local data. Social login optional. Test isolation with at least two accounts and unauthorized cases.

**Rationale.** Verifies ownership at database level.

**Roadmap.** AUTH-1–3, SYNC-3. [Related documentation](GYMFLOW_CONTEXT.md).

### GF-ARCH-001.4 — Offline-first and synchronization

Decision status **APPROVED** · option **A** · implementation **PARTIAL local persistence; production PLANNED**.

Use localStorage for applicable small settings and legacy compatibility, IndexedDB for structured data, service worker for resources, a persistent sync queue and Supabase/PostgreSQL for cloud. Write locally first, display sync state, use idempotent writes and retain conflict versions until explicit resolution where needed. Avoid sole reliance on Last Write Wins.

**Rationale.** Protects data under network and device changes.

**Roadmap.** PWA-001A–B, STORAGE-1, SYNC-1–3. [Related documentation](GYMFLOW_CONTEXT.md).

### GF-ARCH-001.5 — Garmin POC

Decision status **APPROVED** · option **A** · implementation **PLANNED**.

Verify official API access/terms, build a separate Python POC, analyze fields/formats, compare Garmin and GymFlow domains and report feasibility. Can follow TS-4 before 1.0. Personal access does not establish commercial multi-user eligibility. Never silently replace user sessions. Use synthetic or suitably anonymized data and exclude secrets and identifiable data.

**Rationale.** Validate access and compatibility before investing in integration.

**Roadmap.** OP-002A–E, GARMIN-1. [Related documentation](GYMFLOW_CONTEXT.md).

### GF-ARCH-001.6 — Python

Decision status **APPROVED** · option **A** · implementation **PLANNED**.

Use Python for the separate integration POC, justified external services and research analysis. FastAPI is conditional. Existing frontend and TypeScript domain logic stay in their stack unless a requirement justifies rebuilding.

**Rationale.** Supports integration and analysis without duplication.

**Roadmap.** OP-002B, ARCH-1. [Related documentation](GYMFLOW_CONTEXT.md).

### GF-ARCH-001.7 — Environment separation

Decision status **APPROVED** · option **A** · implementation **PLANNED separation**.

Separate LOCAL/DEV, CI/TEST, STAGING, PORTFOLIO DEMO and PRODUCTION. Use synthetic or dedicated test data in development, tests and demos. Keep demo separate from personal/production data. GitHub Pages is a possible portfolio host; production hosting is deferred. GymFlow and MealFlow have separate apps, repositories and data environments.

**Rationale.** Separation improves privacy and reproducibility.

**Roadmap.** CI-001A–E, ARCH-3, PROD-1. [Related documentation](GYMFLOW_CONTEXT.md).

### GF-ARCH-001.8 — Security and privacy

Decision status **APPROVED** · option **A** · implementation **PLANNED production controls**.

Plan HTTPS, authentication, user isolation, authorization tests, secret handling, validation, minimization, portability, controlled deletion, backup/recovery, privacy-aware logging, dependency checks and research consent/data handling. Require dedicated review before public multi-user release.

**Rationale.** Protects data and system integrity throughout delivery.

**Roadmap.** SEC-1, PROD-2. [Related documentation](GYMFLOW_CONTEXT.md).

## Thesis

### GF-THESIS-001.1 — Thesis focus

Decision status **APPROVED** · option **C** · implementation **Preliminary plan**.

Use application development and agent-assisted development, with agent assistance the research focus and GymFlow the evaluation artifact. Preliminary title: “Agenttiavusteinen mobile-first-sovelluskehitys – suunnittelu, toteutus ja arviointi, Case GymFlow Dashboard.” Final title/scope require supervisor discussion.

**Rationale.** The case provides practical development and evaluation evidence.

**Roadmap.** GF-BASE-001D. [Related documentation](thesis/RESEARCH_PLAN.md).

### GF-THESIS-001.2 — Research questions

Decision status **APPROVED** · option **A** · implementation **Preliminary plan**.

Main: “Miten agenttiavusteista ohjelmistokehitystä voidaan hyödyntää hallitusti mobile-first-sovelluksen kehittämisessä?” TK1: “Miten erikoistuneiden tekoälyagenttien vastuut, delegointi ja ihmisen hyväksyntäportit voidaan järjestää ohjelmistokehitysprojektissa?” TK2: “Miten automaattinen testaus, agenttikatselmointi ja CI/CD tukevat ohjelmiston laadun ja kehitystyön hallintaa?” TK3: “Mitkä ohjelmistokehitysprosessin tehtävät voidaan suorittaa ja hyväksyä puhelimella, ja millaisia rajoitteita toimintamalliin liittyy?”

**Rationale.** Connects workflow, quality assurance and phone supervision.

**Roadmap.** GF-BASE-001D. [Related documentation](thesis/RESEARCH_PLAN.md).

### GF-THESIS-001.3 — Research and development method

Decision status **APPROVED** · option **A** · implementation **Preliminary plan**.

Use a functional case-study-oriented cycle: problem/requirements, design, implementation, evaluation, observations/conclusions. Methodological classification, including possible constructive research or Design Science Research, remains subject to institution and supervisor guidance.

**Rationale.** Produces an artifact and systematic evaluation evidence.

**Roadmap.** GF-BASE-001D. [Related documentation](thesis/RESEARCH_PLAN.md).

### GF-THESIS-001.4 — Agent-assisted development evaluation

Decision status **APPROVED** · option **A** · implementation **PLANNED**.

Evaluate specialization, orchestration, delegation, scope, autonomy, human gates, review findings, QA/CI, documentation, environmental limits, failures and interventions. Distinguish logical roles, configured agents, launched agents and observed behavior.

**Rationale.** Evaluates outcomes from evidence instead of configuration.

**Roadmap.** GF-AGENT-003A–E. [Related documentation](thesis/RESEARCH_PLAN.md).

### GF-THESIS-001.5 — Task-level metrics

Decision status **APPROVED** · option **A** · implementation **Schema established**.

Collect task/date, baseline/result revisions, environment/runtime/mode, launched roles/count, start/end and measured elapsed time, separately measured human active time, changed files, correction rounds, findings by severity, scope deviations, test outcomes, interventions, final status, PR, evidence and limits. Leave unavailable fields empty. Agent counts, lines and estimates cannot establish productivity.

**Rationale.** Supports comparison and exposes measurement limits.

**Roadmap.** GF-BASE-001D, CI-001E. [Related documentation](thesis/RESEARCH_PLAN.md).

### GF-THESIS-001.6 — Mobile-controlled development

Decision status **APPROVED** · option **A** · implementation **Partial historical observations; full evaluation PLANNED**.

Observe phone planning, initiation, Cloud execution, monitoring, PR review, CI inspection, corrections, approval/merge decisions, failure recovery and desktop/local fallback. Record actual devices, environments, actions, results and limits including Cloud failures.

**Rationale.** Tests feasibility of a distinct workflow.

**Roadmap.** GF-AGENT-003C–E. [Related documentation](thesis/RESEARCH_PLAN.md).

### GF-THESIS-001.7 — Usability evaluation

Decision status **APPROVED** · option **A** · implementation **PLANNED**.

Plan limited synthetic-data study using [UX-01–UX-10](thesis/USER_TEST_PLAN.md), observing task success, time, errors, assistance, feedback and environment. Recruitment, sample size, consent, permissions and data handling require separate institution-aligned planning. No study in GF-BASE-001.

**Rationale.** Evaluates the artifact alongside its development process.

**Roadmap.** Phase 7; separate study approval. [Related documentation](thesis/RESEARCH_PLAN.md).

### GF-THESIS-001.8 — Preliminary thesis structure

Decision status **APPROVED** · option **A** · implementation **Preliminary plan**.

1. Johdanto; 2. Moderni sovelluskehitys; 3. Tekoälyavusteinen ohjelmistokehitys; 4. Tutkimus- ja kehittämismenetelmät; 5. GymFlow Dashboard – suunnittelu; 6. Agenttiavusteisen kehitysmallin toteutus; 7. Sovelluksen tekninen toteutus; 8. Testaus ja laadunvarmistus; 9. Tulokset; 10. Pohdinta ja johtopäätökset. Supervisor/institution guidance applies. GymFlow 2.0 is outside thesis completion requirements.

**Rationale.** Connects theory, method, implementation, evidence and evaluation.

**Roadmap.** GF-BASE-001D. [Related documentation](thesis/RESEARCH_PLAN.md).

### GF-THESIS-001.9 — Research documentation structure

Decision status **APPROVED** · option **A** · implementation **Documentation established**.

Maintain original notes and RESEARCH_PLAN.md, EVIDENCE_LOG.md, METRICS.csv, SOURCES.md, AGENT_OBSERVATIONS.md and USER_TEST_PLAN.md within docs/thesis. figures/ may follow. Keep manuscript separate as appropriate; exclude identifiable records, confidential transcripts and secrets.

**Rationale.** Contemporaneous evidence supports later writing.

**Roadmap.** GF-BASE-001D. [Related documentation](thesis/RESEARCH_PLAN.md).

### GF-THESIS-001.10 — Source management

Decision status **APPROVED** · option **A** · implementation **Register established**.

Register author/organization, title, URL, verified publication/update date, actual access date, intended use, verification status and applicable revision. Prefer official technical sources and supplement with peer-reviewed work. Record unknown dates as unknown.

**Rationale.** Makes fast-changing technical claims traceable.

**Roadmap.** GF-BASE-001D. [Related documentation](thesis/RESEARCH_PLAN.md).

## Roadmap

### GF-ROADMAP-001.1 — Development and Research Foundation

Decision status **APPROVED** · implementation **Documentation baseline**.

Record decisions, align docs, consolidate roadmap, establish thesis evidence and review consistency in one approved documentation-only PR.

**Rationale.** Establishes a reliable baseline before native agents.

**Roadmap.** GF-BASE-001A–E. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-ROADMAP-001.2 — Native Agent Foundation

Decision status **APPROVED** · implementation **PLANNED**.

Configure Controller and six subagents after GF-BASE-001. Verify in CLI, VS Code and Cloud independently where supported.

**Rationale.** Agent behavior needs evidence.

**Roadmap.** GF-AGENT-002A–D, GF-AGENT-003A–E. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-ROADMAP-001.3 — Quality and Safety Foundation

Decision status **APPROVED** · implementation **PLANNED**.

Add CI/browser QA and correct historical integrity and statistics before migration or expansion.

**Rationale.** Reduces regression and data risks.

**Roadmap.** Phase 3. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-ROADMAP-001.4 — TypeScript migration

Decision status **APPROVED** · implementation **PLANNED**.

Migrate incrementally after Quality and Safety.

**Rationale.** A stable baseline supports regression analysis.

**Roadmap.** TS-0–TS-4. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-ROADMAP-001.5 — MUI and Material Design 3

Decision status **APPROVED** · implementation **PLANNED**.

After TypeScript, implement MUI, tokens, three themes, appearance modes, shared components and views.

**Rationale.** Keeps the design system and migration concerns distinct.

**Roadmap.** UI-001A–E, UI-002–008. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-ROADMAP-001.6 — Functional MVP

Decision status **APPROVED** · implementation **PLANNED**.

Implement exercise bank, program editor, session editing, calendar, history and backup/restore. Coordinate with individual MUI views.

**Rationale.** Delivers a usable standalone app.

**Roadmap.** Phase 6. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-ROADMAP-001.7 — GymFlow 1.0 Release Gate

Decision status **APPROVED** · implementation **PLANNED**.

Require all approved release criteria and owner approval before first standalone MVP release.

**Rationale.** Release follows verified quality and functionality.

**Roadmap.** Phase 7. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-ROADMAP-001.8 — Production architecture and GymFlow 2.0

Decision status **APPROVED** · implementation **PLANNED**.

Use dedicated approved tasks after MVP foundation. Garmin POC may follow TS-4 separately.

**Rationale.** Separates production complexity and experiments from MVP.

**Roadmap.** Phases 8–9. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-ROADMAP-001.9 — Parallel thesis evidence collection

Decision status **APPROVED** · implementation **ONGOING**.

Collect evidence throughout development. Documentation role assesses each material task’s research relevance.

**Rationale.** Contemporaneous records improve traceability.

**Roadmap.** All phases. [Related documentation](GYMFLOW_ROADMAP.md).

### GF-ROADMAP-001.10 — First implementation task

Decision status **APPROVED** · implementation **Documentation baseline**.

GF-BASE-001 is the first post-audit task, documentation-only and explicitly single-actor.

**Rationale.** Records decisions before native execution.

**Roadmap.** GF-BASE-001A–E. [Related documentation](GYMFLOW_ROADMAP.md).

## GF-AUDIT-002 findings

### GF-F01

**P1 · OPEN.** History derives exercise display and completeness from current program, risking historical changes.

**Evidence.** [History.jsx](../src/pages/History.jsx) `getSessionExerciseItems`.

**Resolution and closure verification (HIST-SAFE-1).** Use session data/snapshots before full program editing. Verify legacy data and changes to program and exercise definitions leave saved sessions intact.

### GF-F02

**P1 · OPEN.** Statistics and personal records select sets inconsistently and Progress treats records[0] as latest.

**Evidence.** [progressLogic.js](../src/utils/progressLogic.js), [Progress.jsx](../src/pages/Progress.jsx).

**Resolution and closure verification (PROG-1).** Define consistent calculation/sort rules. Regress heavier versus higher estimated 1RM sets and adverse chronological ordering.

### GF-F03

**P1 · Documentation corrected; runtime OPEN.** README overstated PWA installation and offline functionality.

**Evidence.** [index](../index.html), [manifest](../public/manifest.json), [entry](../src/main.jsx), [package](../package.json).

**Resolution and closure verification (GF-BASE-001B, PWA-001A–B).** Correct README now. Verify manifest integration, resource availability, installation and offline startup/data separately.

### GF-F04

**P2 · Documentation corrected; capabilities partial.** README overstated editable programs and other partial features.

**Evidence.** [Program](../src/pages/Program.jsx), [History](../src/pages/History.jsx), [Progress](../src/pages/Progress.jsx).

**Resolution and closure verification (GF-BASE-001B, PROGRAM-1–2 and relevant Phase 6 tasks).** Compare public claims against source and track missing features at their own acceptance gates.

### GF-F05

**P2 · Documentation corrected; target validation PLANNED.** README claimed Node.js 16+ despite newer engines.

**Evidence.** [lockfile](../package-lock.json) Vite 8.0.13 requires ^20.19.0 or >=22.12.0; ESLint has its own bounds.

**Resolution and closure verification (GF-BASE-001B, CI-001A).** Remove Node 16 claim. Verify full dependency and CI compatibility before locking the preferred Node 24 LTS target.

### GF-F06

**P2 · Documented; superseded proposal retained.** Earlier duration proposal conflicted with DUR-1B.

**Evidence.** [DUR-1B context](GYMFLOW_CONTEXT.md#step-dur-1b--exercise-duration-fine-tune-step), [Workout](../src/pages/Workout.jsx).

**Resolution and closure verification (GF-BASE-001B).** Check docs reflect 1-minute step, 5–30 min and 10-minute default, separate from workout total.

### GF-F07

**P1 · Documentation aligned; native NOT TESTED.** Workflow described old logical roles and older safety concerns.

**Evidence.** [AGENTS](../AGENTS.md), [workflow](GYMFLOW_AGENT_WORKFLOW.md), [log](GYMFLOW_DEVELOPMENT_LOG.md).

**Resolution and closure verification (GF-BASE-001B, GF-AGENT-002A–003E).** Preserve OP-001 and distinguish SAFE protections from still-open risks. Verify native configuration, permissions and runtime independently.

### GF-F08

**P1 · OPEN; no Actions workflow or npm test in baseline.** No automatic CI or unified npm test command was verified.

**Evidence.** [package](../package.json), [regression tests](../tests/) and baseline Git tree.

**Resolution and closure verification (CI-001A–E).** Verify automated CI, Chromium, status checks, approval gates and evidence using actual runs.

### GF-F09

**P1 · Addressed at documentation level.** Thesis notes lacked later SAFE and browser evidence.

**Evidence.** [development log](GYMFLOW_DEVELOPMENT_LOG.md), [thesis notes](GYMFLOW_THESIS_NOTES.md), [evidence index](thesis/EVIDENCE_LOG.md).

**Resolution and closure verification (GF-BASE-001D, continuous research).** Cross-reference historical reports and Git history while keeping missing measurements and unsupported environments explicit.
