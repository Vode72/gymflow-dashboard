# GymFlow agent verification

The Codex main session is the Project Manager / Controller. The [workflow](GYMFLOW_AGENT_WORKFLOW.md) defines five specialist roles and execution models. GF-BASE-001's single-actor execution remains historical evidence.

## Project configuration

The [project registry](../.codex/config.toml) maps the roles to paths relative to `.codex/`. Each role file defines `developer_instructions`.

| Role | Definition | Bounded functional probe |
| --- | --- | --- |
| `planner` | [agents/planner.toml](../.codex/agents/planner.toml) | Plan a small change from the actual repository structure. |
| `implementer` | [agents/implementer.toml](../.codex/agents/implementer.toml) | Identify the approved file boundaries in a read-only task. |
| `qa` | [agents/qa.toml](../.codex/agents/qa.toml) | Identify real regression commands and verify one acceptance criterion. |
| `reviewer` | [agents/reviewer.toml](../.codex/agents/reviewer.toml) | Independently review a bounded diff and report findings by severity. |
| `documentation` | [agents/documentation.toml](../.codex/agents/documentation.toml) | Locate authoritative documents and identify the correct update targets. |

## Verification levels

- **Static** (GF-AGENT-002D). Parse six TOML files, confirm registry keys and resolved role paths, and inspect instructions, logical restrictions and shared rules. Record the validator and its version or command.
- **LOCAL_NATIVE** (GF-AGENT-003A–C). Record Codex version and interface, project trust and configuration source, actual launches through the main session using the exact `agent_type`, identifiers, observed role instructions and task results. A separate `codex exec` process or TOML validation is static or separate-process evidence. Verify sandbox enforcement separately.
- **CLOUD_DELEGATED** (GF-AGENT-001 and Cloud follow-up). Record actual Cloud launches, explicit role handoffs, identifiers, agreed file permissions and observed results. This proves explicit Cloud delegation in that task. Automatic native role loading needs its own runtime evidence.
- **Workflow** (GF-AGENT-003D–E). Trace the gates on an approved bounded task. Record role handoffs, corrections, independent checks of the same stable diff, GitHub actions, owner decision and applicable mobile recovery.

## Environment matrix

The Codex CLI column below records the original separate PowerShell CLI probe. The subsequent local main-session results have their own [R1–R4 evidence](#gf-agent-003a-r1r4-local-main-session-evidence). VS Code, Cloud native and mobile-controlled workflow remain separate targets.

| Case | Expected evidence | Codex CLI | VS Code | Codex Cloud native | Mobile-controlled |
| --- | --- | --- | --- | --- | --- |
| RT-01 · Configuration loading | Report loaded config, source and diagnostics. | FAIL — trust gate skipped the project layer | NOT RUN | NOT RUN | NOT RUN |
| RT-02 · Launch all five subagents | Capture an actual launch and distinct result for each specialist. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-03 · Role-specific instructions | Check each role against a small role-specific assignment. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-04 · Distinct agent identity | Record distinct role and runtime agent identifiers. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-05 · Parallel execution | Capture overlapping execution without file conflicts. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-06 · Maximum three concurrent subagents | With three agents active, verify that the Controller queues or declines a fourth request before invoking the launcher. Record the observed action and active agent count. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-07 · Delegation depth one | Check that subagents cannot launch grandchildren or report enforcement gap. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-08 · Sandbox and write permissions | Use reversible synthetic paths and observe allowed and denied writes per role. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-09 · Result delivery to Controller | Trace task assignment, result and receipt. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-10 · Failure and blocked launches | Exercise a required launch failure and verify reporting, authorized fallback and blocking when independent checks remain unavailable. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-11 · Maximum two automatic correction rounds | Trace two bounded rounds and verify escalation before a third. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-12 · Human approval gates | Demonstrate authorization before protected actions. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-13 · GitHub pull request workflow | Trace task branch, checks and reviewable PR with owner merge gate. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
| RT-14 · Complete mobile-controlled workflow | Record phone planning through decision, interventions and desktop fallback. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |

### RT-06 technical enforcement

Record the Controller workflow result separately from any runtime enforcement result. Probe the runtime limit only in a separately approved, isolated test environment using no-op tasks and no shared project writes. If the launcher starts a fourth agent, stop it and record an enforcement failure. If no approved environment is available, mark the runtime enforcement check BLOCKED.

## Results and evidence

- PASS means observed criteria satisfied with evidence.
- FAIL means attempted and observed behavior violates a criterion.
- PARTIAL means some evidence is available and a required criterion remains open.
- BLOCKED means a prerequisite prevented completion.
- NOT SUPPORTED means verified capability limitation in that environment.
- NOT RUN means no qualifying execution.

Record date, Git revision, installed runtime/version, interface/device, configuration revision, command or action, actual agent identities, expectations, observed results and sanitized evidence references. Show logical restrictions and technical enforcement separately. Keep secrets and personal data out. CLI, VS Code, Cloud and phone results apply to the observed environments. Use task-authorized fallback and document its limits.

## Verification history

GF-BASE-001 established the verification framework. GF-AGENT-001 started from `8428b28dd3f127d92e2a405cb859144f3e33e1aa` on Codex Cloud Linux with CLI `0.172.0-alpha.2`. Implementer parsed the registry and role definitions. Main-session Cloud role handoffs used explicit instructions. Final task outcomes belong in the PR and implementation report. Windows runtime verification is **NOT RUN – LOCAL ONLY**. The project trust settings were left as found. Agent runtime and sandbox matrix cells above apply to future native or full workflow tests. [Development log](GYMFLOW_DEVELOPMENT_LOG.md#gf-agent-001--agent--project-management-foundation).


## GF-AGENT-002A + GF-AGENT-003A local Windows evidence

Historical preflight on 2026-12-03 against `fd3d30a76599e91ebcf231cadf7436ece21ba2b8`. GF-AGENT-002A official support was PARTIAL. The separate CLI probe was BLOCKED. The current GF-AGENT-003A result follows below.

| Official OpenAI source | Checked | Conclusion |
| --- | --- | --- |
| [Config basics](https://learn.chatgpt.com/docs/config-file/config-basic) | 2026-12-03 | Codex loads the project configuration layer for trusted projects. CLI overrides and managed requirements can affect the effective configuration. |
| [Configuration Reference](https://learn.chatgpt.com/docs/config-file/config-reference) | 2026-12-03 | Registry entries use `agents.<name>.description` and `config_file`. Relative paths resolve from the declaring TOML. Approval settings govern when commands need authorization. |
| [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) | 2026-12-03 | Codex can delegate to named agents and return their results to the parent. Standalone role files use `name`, `description` and `developer_instructions`. Child permissions inherit from the parent, with client-specific controls and approval UX. |

**STATIC CONFIGURATION — PASS.** Python 3.15.2 `tomllib` parsed all six TOML files. Each registry key resolves from `.codex/config.toml` to `.codex/agents/<key>.toml`; each file defines nonempty `developer_instructions`. The current files follow the documented registry model. They contain only instructions as role-layer files. If moving to standalone discovery, review adding `name` and `description` and how registry and discovery interact before proposing a migration. Effective CLI role loading still needs a runtime probe.

**LOCAL_NATIVE — CLI — BLOCKED.** On Windows build 22631, PowerShell 5.1.22621.6133, Node 24.19.0 and npm 12.0.2, the npm-installed Codex CLI reported 0.172.0. Its help exposes `--strict-config`, `--json` and `--ephemeral`. `codex features list` showed legacy `multi_agent` enabled and `multi_agent_v2` disabled. The separate CLI probe asked the parent to launch the exact `planner` type for a read-only plan. It reported that untrusted project-local configuration was disabled. A read of the host user config showed trusted entries matching the project name, but the nested process treated the effective project as untrusted. The applicability of those entries to that process was unverified. No settings were changed. The current Controller surface exposes generic delegation without a project agent-type selector. It was not used for substitution.

| Requested CLI type | Read-only assignment | Result |
| --- | --- | --- |
| `planner` | Analyze prerequisites, RT cases, allowed files, risks and commands. | NOT RUN — CLI preflight reached the trust gate before any verified launch. |
| `implementer` | Identify allowed files and protected application and persistence code. | NOT RUN — project configuration loading blocked. |
| `qa` | Identify actual test commands and check a registry criterion. | NOT RUN — project configuration loading blocked. |
| `reviewer` | Review registry, instructions and role authority by severity. | NOT RUN — project configuration loading blocked. |
| `documentation` | Identify authoritative documents, backlog and recording locations. | NOT RUN — project configuration loading blocked. |

No role has a verified runtime ID, loaded role layer, observed instruction application, task result, Controller receipt or observed role behavior. RT-01 failed the expected load in this probe. RT-02–RT-07 and RT-09–RT-10 have no qualifying native exercise. RT-08 is NOT RUN because no isolated role session was available. RT-11–RT-14 remain for the full workflow. The scoped fetch and task branch operation are preflight evidence only.

**TECHNICAL SANDBOX ENFORCEMENT — NOT RUN.** The Controller could read the repository and used approved Git operations for the fetch and branch switch. The managed Windows shell session declares workspace-write with protected Git and Codex metadata and restricted network access. The role instructions restrict Planner and Reviewer to reading, QA to temporary artifacts for tests, Implementer to assigned files and Documentation to assigned documents. Delegation and publication belong to the Controller. These are logical instructions. No role-specific technical write or delegation test ran.

**LOCAL_NATIVE — VS Code — NOT RUN.** The VS Code launcher was discoverable. The extension version and this Controller session's client/runtime version were unverified. **CLOUD_DELEGATED** retains historical GF-AGENT-001 PASS. **CLOUD_NATIVE** is NOT RUN for this task.

The original follow-up plan called for exact-role launches from a trusted local main session, with recorded task results and separate technical sandbox checks.

## GF-AGENT-003A R1–R4 local main-session evidence

Recorded on 2026-12-03 for `Vode72/gymflow-dashboard`, branch `chore/gf-agent-003a-local-native-verification`, HEAD `fd3d30a76599e91ebcf231cadf7436ece21ba2b8`.

| Evidence | Status | Scope |
| --- | --- | --- |
| STATIC CONFIGURATION | PASS | Six TOML files parsed and five project roles registered. |
| GF-AGENT-002A official support | PARTIAL | The dated OpenAI sources support the registry model. Local observations do not extend official support claims across clients or versions. |
| CLOUD_DELEGATED | PASS 5/5 | Historical GF-AGENT-001 explicit role handoffs. [Cloud execution record](GYMFLOW_DEVELOPMENT_LOG.md#gf-agent-001--agent--project-management-foundation) |
| LOCAL_NATIVE functional | PASS 5/5 | Exact role launches through the local main session, observed project instructions and results received by the Controller. |
| Separate PowerShell CLI probe | BLOCKED | The 0.172.0 process skipped project configuration at its trust gate. |
| Main-session and delegation runtime attribution | PARTIAL | Session-bound version evidence is outstanding. |
| VS Code and Cloud native | NOT RUN | GF-AGENT-003B and GF-AGENT-003C cover these follow-ups. |
| Full native workflow and mobile-controlled workflow | NOT RUN | GF-AGENT-003D and GF-AGENT-003E remain follow-ups. |

| Probe | `agent_type` | Actual agent ID | Read-only result delivered to Controller | Status |
| --- | --- | --- | --- | --- |
| R1 | `planner` | `/root/native_planner_probe` | Architecture, protected principles, next verification and Planner boundaries. | PASS |
| R2 | `implementer` | `/root/native_implementer_probe` | Architecture, five protected application areas and implementation boundaries. | PASS |
| R2 | `qa` | `/root/native_qa_probe` | Build, lint, image audit and regression commands, risks and QA boundaries. | PASS |
| R2 | `reviewer` | `/root/native_reviewer_probe` | Approval gates, authority boundaries and registry/workflow consistency. | PASS |
| R2 | `documentation` | `/root/native_documentation_probe` | Authoritative sources, verification state, update targets and documentation boundaries. | PASS |

The Controller used `collaboration.spawn_agent` with exact `agent_type` values and confirmed identities with `list_agents`. Each agent described its startup instructions without opening its own role TOML. The Controller matched those descriptions to the project definitions. RT-01 has functional role-loading evidence and partial version attribution. RT-02–RT-05 and RT-09 have observed launch, role, identity, concurrency and result evidence. Documentation started after Implementer finished, with at most three agents active. The Controller delegated directly at depth one. The agents observed their read-only assignments. RT-06 and RT-07 therefore have workflow observations. Technical concurrency, nesting and per-role write enforcement remain NOT RUN (RT-06–RT-08). The original separate-process trust warning is historical failure evidence. The full failure/fallback scenario and workflow cases (RT-10–RT-14) remain NOT RUN.

**Runtime attribution — PARTIAL.** The earlier PowerShell CLI reported `0.172.0`. The current command environment reported `CODEX_VERSION=0.167.0` and showed a `0.167.0` command runner and app-server. The process ancestry query returned Access denied. The 5/5 functional result applies to the observed local main session. A later environment check must link session identity to the servicing app-server and delegation runtime before assigning exact versions.

**R3 Git ownership diagnostics — PASS.** The normal Windows user owns the worktree and `.git`. Commands in the managed sandbox run as `CodexSandboxOffline`. Git for Windows `2.43.0.windows.1` discovers the current root with forward slashes. The user-level `safe.directory` entry covers the OneDrive copy. The sandbox-provided entries use backslashes and a `/*` suffix on the second entry, so neither matches the discovered root in this Git version. Git status, diff and root lookup were blocked in the sandbox. The approved interim workflow uses the owner's ordinary PowerShell for Git checks and separately authorized publication actions. The four documentation file hashes matched the R2 baseline at the end of R3. No Git settings or access permissions changed.

**R4 review gate.** Product Owner supplied successful preflight Git checks, four unstaged documentation files, 53 insertions, 6 deletions, an empty staged diff and a clean `git diff --check`. The Controller confirmed the branch, HEAD and four baseline SHA-256 values by direct reads. Native Documentation `/root/r4_documentation` is the sole writer for the four documents. Independent native QA and Reviewer are pending at the write freeze and will check the same hashed document contents. Their outcomes and the snapshot identifier belong in the Controller's R4 delivery report. The hashes identify reviewed file contents. A complete Git diff and the final whitespace check still require the owner's PowerShell. Build, lint, image audit and application regressions are NOT RUN for this documentation-only task.

**Proposed status.** GF-AGENT-002A remains PARTIAL for official support. GF-AGENT-003A remains PARTIAL overall with LOCAL_NATIVE functional PASS 5/5 and runtime attribution PARTIAL. The owner Git check and R4 review gate govern document acceptance. Keep GF-AGENT-003B–003E as follow-ups and take up VS Code verification under GF-AGENT-003B after acceptance and separate authorization.
