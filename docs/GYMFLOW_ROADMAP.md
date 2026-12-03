# GymFlow development roadmap

[Decisions and findings](GYMFLOW_DECISIONS.md) govern scope. [Technical context](GYMFLOW_CONTEXT.md) describes the actual system. Within each phase, dependencies follow the listed order where a step consumes the previous output. Priorities are explicit for Phase 6. REST-1, PROGRAM-3, I18N-1, PWA-001A–B and RELEASE-1 are planning identifiers assigned in GF-BASE-001.

## Phase 0 — Existing development baseline

Historical evidence comes from the [development log](GYMFLOW_DEVELOPMENT_LOG.md) and Git. Historical passes retain their original scope.

| Milestone | Status and evidence |
| --- | --- |
| React/Vite foundation | IMPLEMENTED at `8014855`. |
| Workout logging | IMPLEMENTED, core at `643ea7f`. |
| Exercise images | IMPLEMENTED, asset set `18062ae`, mapping `1a095d8`, audit `cbad97c`. |
| DUR-1B | IMPLEMENTED at `8002e27`; approval preserves the current behavior. |
| OP-000 | Documented at `fbf4dfa`. |
| OP-001 | Historical logical-role workflow merged at `a044f79`. |
| MOBILE-1A | Observations merged at `fee6c77`; full mobile workflow remains unverified. |
| SAFE-1 | IMPLEMENTED at `9f0adf0`; historical regression 8/8. |
| SAFE-2 | IMPLEMENTED at `bbf1c2d`; historical regression 5/5. |
| QA-BASE-1 | Historically verified by owner report at `bbf1c2d`; 13/13 SAFE-1/2 cases. [Report](GYMFLOW_DEVELOPMENT_LOG.md#qa-base-1--verified-baseline). |
| SAFE-3 | IMPLEMENTED at `4168250`; historical regression 10/10. |
| SAFE-4A | IMPLEMENTED at `0a31554`; historical regression 15/15. |
| SAFE-4B | IMPLEMENTED at `414c360`; historical regression 8/8 per reported tested browser. |
| QA-OPERA-1 | BLOCKED at `c20a79c`; Opera environment unavailable. |

## Phase 1 — Development and Research Foundation

**Prerequisites.** Verified Phase 0 baseline and owner approval.

Documentation only. GF-BASE-001 grouped all five steps under the single-actor exception and merged in [PR #9](https://github.com/Vode72/gymflow-dashboard/pull/9) at `8428b28dd3f127d92e2a405cb859144f3e33e1aa`.

| Task | Status | Priority | Prerequisite | Objective | Acceptance |
| --- | --- | --- | --- | --- | --- |
| GF-BASE-001A | MERGED | — | GF-AUDIT-002 | Approved decision register | 46 unique approved decisions and findings traced |
| GF-BASE-001B | MERGED | — | GF-BASE-001A | Documentation alignment | README and instructions match source and DUR-1B |
| GF-BASE-001C | MERGED | — | GF-BASE-001A | Roadmap consolidation | Complete sequence and gates mapped |
| GF-BASE-001D | MERGED | — | GF-BASE-001A | Thesis evidence foundation | Six research files and evidence limits recorded |
| GF-BASE-001E | MERGED | — | GF-BASE-001A–D | Consistency review | Allowlist, links, IDs, CSV and staged diff validated |

## Phase 2 — Agent and Project Management Foundation

**Prerequisites.** GF-BASE-001.

These tables are the development backlog. GF-AGENT-001 implements the five-specialist workflow. Static, native runtime and Cloud delegation evidence are independent. Remaining Phase 2 checks precede the existing Phase 3 gates.

| Task | Status | Priority | Prerequisite | Objective | Acceptance |
| --- | --- | --- | --- | --- | --- |
| GF-AGENT-001 | MERGED | PR #10 | GF-BASE-001 | Introduce the Project Manager / Controller and five specialist roles | Merged at `fd3d30a76599e91ebcf231cadf7436ece21ba2b8` |
| GF-AGENT-002A | PARTIAL | — | GF-AGENT-001 | Verify supported settings against official OpenAI documentation for each native client | Official sources checked and static configuration PASS. Client and version support claims remain limited to the cited evidence. |
| GF-AGENT-002B | CONFIGURED | — | GF-AGENT-001 | Register five specialist definitions | Five role paths mapped; native loading tracked under GF-AGENT-003A–C |
| GF-AGENT-002C | DOCUMENTED | — | GF-AGENT-001 | Define instructions and permission policy | Logical permissions recorded; technical enforcement tracked separately |
| GF-AGENT-002D | STATIC CHECKED | — | GF-AGENT-002B–C | Validate the registry and role definitions | TOML, paths and role instructions checked |
| GF-AGENT-003A | PARTIAL | — | GF-AGENT-002A, GF-AGENT-002D | Local Codex CLI runtime verification | LOCAL_NATIVE functional PASS 5/5. Exact runtime attribution PARTIAL. Original separate CLI probe blocked by project trust. R4 review and owner Git verification gate document acceptance. |
| GF-AGENT-003B | PLANNED | — | GF-AGENT-002A, GF-AGENT-002D | VS Code runtime verification | Extension RT evidence recorded |
| GF-AGENT-003C | FOLLOW-UP | — | GF-AGENT-002D | Codex Cloud runtime verification | Cloud delegation evidence and remaining native/runtime limits recorded separately |
| GF-AGENT-003D | PLANNED | — | Static and applicable runtime evidence | First bounded native-agent workflow | Real handoffs, correction limits and PR demonstrated |
| GF-AGENT-003E | PLANNED | — | GF-AGENT-003C–D | Complete mobile-controlled workflow | Phone actions and desktop dependencies evidenced |

Complete the GF-AGENT-003A-R4 review and owner Git verification before considering GF-AGENT-003B for separate authorization. Carry exact runtime attribution into later environment verification. GF-AGENT-003C–003E retain their Cloud, bounded native workflow and mobile-controlled workflow objectives. See the [R1–R4 evidence](GYMFLOW_AGENT_VERIFICATION.md#gf-agent-003a-r1r4-local-main-session-evidence).

## Phase 3 — Quality and Safety Foundation

**Prerequisites.** Phase 2, existing SAFE regressions.

Preserve current tests. QA-OPERA-1 remains BLOCKED until the existing cases run in Opera. While it is BLOCKED, QA-1 cannot be completed.

| Task | Status | Priority | Prerequisite | Objective | Acceptance |
| --- | --- | --- | --- | --- | --- |
| CI-001A | PLANNED | — | Phase 2, existing SAFE suites | Node environment and test commands | Check preferred Node 24 LTS and unify commands |
| CI-001B | PLANNED | — | CI-001A | GitHub Actions foundation | Reproducible checks on a PR |
| CI-001C | PLANNED | — | CI-001A–B | Automated Chromium regressions | Existing protection scenarios run in CI |
| CI-001D | PLANNED | — | CI-001B–C | Main protection and approval gates | Repository capabilities evidenced, human merge retained |
| CI-001E | PLANNED | — | CI-001A–D | CI research evidence | Link actual runs and report coverage limits |
| QA-OPERA-1 | BLOCKED | — | Official Opera environment; existing SAFE-4B tests | Complete Opera verification | Official Opera environment and cases 1.1–1.8 evidenced |
| MOBILE-1C | PLANNED | — | Agreed device matrix; resolve Opera follow-up where applicable | Mobile QA | Agreed physical Android/iOS cases and actual devices recorded |
| QA-1 | PLANNED | — | CI-001C, QA-OPERA-1 and MOBILE-1C | Overall regression verification | Browser and mobile matrix results recorded |
| HIST-SAFE-1 | PLANNED | — | Existing saved-session evidence and compatibility fixtures | Historical-session integrity | Saved history survives edits and legacy data remains readable |
| PROG-1 | PLANNED | — | Saved-session evidence and calculation definitions | Statistics and record consistency | Definitions, ordering and edge cases regression-tested |

## Phase 4 — TypeScript

**Prerequisites.** Complete Phase 3 before starting TS-0, including QA-1. While QA-OPERA-1 blocks QA-1, TS-0 waits. Any change to this gate requires explicit owner approval and an update to this roadmap.

Preserve behavior, storage and validation. No unrelated features. Subdivide TS-3 if needed.

| Task | Status | Priority | Prerequisite | Objective | Acceptance |
| --- | --- | --- | --- | --- | --- |
| TS-0 | PLANNED | — | Phase 3 | Foundation | Compiler and typecheck entry points verified |
| TS-1 | PLANNED | — | TS-0 | Domain Models | Explicit compatible domain shapes |
| TS-2 | PLANNED | — | TS-1 | Utilities and Data | Utilities and migrations retain behavior |
| TS-3 | PLANNED | — | TS-2 | Hooks and Components | Converted features pass regressions |
| TS-4 | PLANNED | — | TS-3 | Strict TypeScript and Final QA | Strict typecheck and agreed regressions pass |

## Phase 5 — Design System

**Prerequisites.** TS-4.

Coordinate view changes with Phase 6. Avoid duplicate implementation.

| Task | Status | Priority | Prerequisite | Objective | Acceptance |
| --- | --- | --- | --- | --- | --- |
| UI-001A | PLANNED | — | TS-4 | MUI foundation | MUI integrated and centralized theme entry works |
| UI-001B | PLANNED | — | UI-001A | Design tokens and typography | Shared tokens and typography verified |
| UI-001C | PLANNED | — | UI-001B | Themes and appearance modes | Warm Beige, Slate Blue and Forest Green each support light/dark/system |
| UI-001D | PLANNED | — | UI-001A–C | AppShell, header and navigation | Mobile safe area and navigation verified |
| UI-001E | PLANNED | — | UI-001A–D | Shared components | Common controls use centralized tokens |
| UI-002 | PLANNED | — | UI-001D–E and matching feature scope | Today dashboard | Home flows work in shared shell |
| UI-003 | PLANNED | — | UI-001D–E and matching feature scope | Workout and exercise detail | Logging and exercise interactions preserved |
| UI-004 | PLANNED | — | UI-001D–E and matching feature scope | History | Session details and navigation verified |
| UI-005 | PLANNED | — | UI-001D–E and matching feature scope | Progress | Statistics remain usable on mobile |
| UI-006 | PLANNED | — | UI-001D–E and matching feature scope | Program and exercise bank | Editing flows tested with Phase 6 |
| UI-007 | PLANNED | — | UI-001D–E and matching feature scope | Settings | Appearance and data controls verified |
| UI-008 | PLANNED | — | Applicable UI-002–007 and Phase 6 work | Accessibility, legacy CSS and QA | Applicable accessibility and regression matrix recorded |

## Phase 6 — Functional MVP

**Prerequisites.** Phase 3 protections and Phase 5 shared foundation.

Coordinate views with Phase 5. Preserve approved requirements when subdividing. P3 is optional.

| Task | Status | Priority | Prerequisite | Objective | Acceptance |
| --- | --- | --- | --- | --- | --- |
| EXB-1 | PLANNED | P1 | Existing master, image assets and mapping | Expand exercise bank from Excel master and existing images | Stable IDs and mappings checked |
| EXB-2 | PLANNED | P1 | EXB-1, HIST-SAFE-1 | Exercise editing and safe archiving | Historical references survive archiving |
| PROGRAM-1 | PLANNED | P1 | HIST-SAFE-1, UI-006 coordination | Workout-day management | Create, rename, copy, delete and reorder arbitrary days |
| PROGRAM-2 | PLANNED | P1 | PROGRAM-1, EXB-1 | Workout-day exercise management | Add, remove and reorder exercises |
| HIST-1 | PLANNED | P1 | HIST-SAFE-1 | Exercise comments and duration | Show saved values and support missing legacy fields |
| HIST-2 | PLANNED | P1 | HIST-SAFE-1 | Completed-session editing | Explicitly save edits and verify history/statistics update |
| WORKOUT-1 | PLANNED | P1 | HIST-SAFE-1, exercise bank | Session-specific changes | Add, replace, skip and reorder without implicit program edits |
| PROG-2 | PLANNED | P1 | PROG-1 | Exercise-specific historical information | Saved exercise history selectable and correct |
| CAL-1 | PLANNED | P1 | Saved-session dates | Monthly workout calendar | Completed sessions appear on correct dates |
| CAL-2 | PLANNED | P1 | CAL-1 | All sessions on selected day | All same-day sessions independently selectable |
| DATA-1 | PLANNED | P1 | Compatible persistence and validation | Validated export and import | Round trip and invalid/collision handling tested |
| DATA-2 | PLANNED | P1 | DATA-1 | Backup and restore | Recovery verified with representative synthetic data |
| HIST-3 | PLANNED | P2 | HIST-SAFE-1, HIST-2 | Search, filtering and controlled deletion | Matching entries and explicit deletion verified |
| WORKOUT-2 | PLANNED | P2 | WORKOUT-1 | Free-form workouts | Save a workout without a predefined day |
| PROG-3 | PLANNED | P2 | PROG-1–2 | Statistics and charts | Filters and weekly/monthly summaries match saved data |
| CAL-3 | PLANNED | P2 | CAL-1–2 | Future workout planning | Planned entries remain separate from sessions |
| CAL-4 | PLANNED | P2 | CAL-3 | Move and cancel planned workouts | Only planning entries change |
| HOME-1 | PLANNED | P2 | CAL-1–2 | Weekly calendar preview | Concise preview shows relevant days |
| SETTINGS-1 | PLANNED | P2 | UI-001C, DATA-1–2 | Settings completion | Profile, appearance and data controls integrated |
| ACH-1 | PLANNED | P3 | PROG-1 | Achievements | Defined criteria use saved sessions |
| CAL-5 | PLANNED | P3 | CAL-3–4 | Reminders | User-controlled reminders tested |
| REST-1 | PLANNED | P3 | Workout logging | Rest timer | Timer fits the logging workflow |
| PROGRAM-3 | PLANNED | P3 | PROGRAM-1–2 | Additional program enhancements | Approved enhancement verified separately |
| I18N-1 | PLANNED | P3 | Approved locale scope | Additional localization | Approved locale coverage validated |

## Phase 7 — GymFlow 1.0

**Prerequisites.** Phases 3–6 and applicable P1 scope.

PWA technology remains a future decision. Release criteria are pending.

| Task | Status | Priority | Prerequisite | Objective | Acceptance |
| --- | --- | --- | --- | --- | --- |
| PWA-001A | PLANNED | — | Standalone app shell and resources | PWA implementation and installation | Verify manifest integration, resource availability and install behavior |
| PWA-001B | PLANNED | — | PWA-001A, DATA-1–2 | Offline implementation and verification | Verify offline startup, data, and resource lifecycle |
| RELEASE-1 | PLANNED | — | All release criteria below | GymFlow 1.0 Release Gate | All criteria below evidenced and owner approves |

### GymFlow 1.0 release criteria

- [ ] TypeScript complete
- [ ] MUI and approved themes implemented
- [ ] Program editor and exercise bank functional
- [ ] Historical-session integrity verified
- [ ] Completed-session editing functional
- [ ] Calendar and historical statistics functional
- [ ] Export/import and backup/restore tested
- [ ] PWA installation verified
- [ ] Offline startup and data handling tested
- [ ] Agreed browser and physical mobile matrix complete
- [ ] Applicable accessibility checks complete
- [ ] Required CI checks pass
- [ ] Documentation reflects implementation
- [ ] Project owner approves release

## Phase 8 — Integration and Production Architecture

**Prerequisites.** MVP foundation for production tasks. OP-002A–E may follow TS-4 before 1.0.

Garmin eligibility depends on verified access, terms and feasibility. Use synthetic data for POC.

| Task | Status | Priority | Prerequisite | Objective | Acceptance |
| --- | --- | --- | --- | --- | --- |
| OP-002A | PLANNED | — | TS-4 | Verify official Garmin API availability and terms | Evidence documents personal and commercial access separately |
| OP-002B | PLANNED | — | OP-002A | Separate Python POC | Bounded data flow evidenced without secrets |
| OP-002C | PLANNED | — | OP-002B | Data fields and formats | Compatibility and missing data documented |
| OP-002D | PLANNED | — | OP-002C | Garmin/GymFlow domain comparison | Mapping and provenance risks documented |
| OP-002E | PLANNED | — | OP-002A–D | Feasibility report and decision | Decision justified against evidence |
| ARCH-1 | PLANNED | — | Standalone MVP foundation | Production architecture refinement | Boundaries, approved dependencies and risks recorded |
| ARCH-2 | PLANNED | — | ARCH-1 | PostgreSQL data model | Ownership, constraints, migrations and snapshots reviewed |
| ARCH-3 | PLANNED | — | ARCH-1–2 | Supabase environment setup | Environments and credentials separated |
| AUTH-1 | PLANNED | — | ARCH-3 | Authentication | Lifecycle cases verified |
| AUTH-2 | PLANNED | — | ARCH-2–3, AUTH-1 | User-specific RLS | Two accounts and unauthorized cases verified |
| AUTH-3 | PLANNED | — | AUTH-1–2 | Account management | Export and controlled deletion verified |
| STORAGE-1 | PLANNED | — | ARCH-1; local data compatibility | IndexedDB | Structured data and legacy compatibility tested |
| SYNC-1 | PLANNED | — | STORAGE-1, AUTH-2 | Synchronization queue | Offline writes retry idempotently |
| SYNC-2 | PLANNED | — | SYNC-1 | Conflict handling | Meaningful conflicts surface and both versions persist |
| SYNC-3 | PLANNED | — | SYNC-1–2, AUTH-3 | Local-data migration to accounts | Explicit authorized migration preserves records |
| GARMIN-1 | PLANNED | — | OP-002E and applicable access terms | Production integration feasibility decision | Verified access, terms and feasibility support decision |
| GARMIN-2 | PLANNED | — | GARMIN-1, AUTH-2 | User-specific integration | Consent and ownership boundaries verified |
| GARMIN-3 | PLANNED | — | GARMIN-2 | Activity import | Provenance and duplicate handling verified without silent replacement |

## Phase 9 — GymFlow 2.0

**Prerequisites.** Approved production architecture and implemented release scope.

Production deployment requires separate owner approval.

| Task | Status | Priority | Prerequisite | Objective | Acceptance |
| --- | --- | --- | --- | --- | --- |
| SEC-1 | PLANNED | — | Implemented production scope | Security and privacy review | Controls tested and findings resolved or explicitly accepted |
| PROD-1 | PLANNED | — | ARCH and approved hosting/environment design | Production environment | Approval, isolation, recovery and operational readiness evidenced |
| PROD-2 | PLANNED | — | PROD-1 and SEC-1 | Release verification | Production QA and applicable controls verified |
| RELEASE-2 | PLANNED | — | PROD-2 and owner approval | GymFlow 2.0 | Owner approves release and separately authorizes deployment |

## Continuous research activity

Collect [thesis evidence](thesis/EVIDENCE_LOG.md) alongside all phases. Documentation evaluates each material task’s research relevance. GymFlow 2.0 is outside the thesis completion requirements.
