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

| Case | Expected evidence | Codex CLI | VS Code | Codex Cloud native | Mobile-controlled |
| --- | --- | --- | --- | --- | --- |
| RT-01 · Configuration loading | Report loaded config, source and diagnostics. | NOT RUN | NOT RUN | NOT RUN | NOT RUN |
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
- BLOCKED means a prerequisite prevented completion.
- NOT SUPPORTED means verified capability limitation in that environment.
- NOT RUN means no qualifying execution.

Record date, Git revision, installed runtime/version, interface/device, configuration revision, command or action, actual agent identities, expectations, observed results and sanitized evidence references. Show logical restrictions and technical enforcement separately. Keep secrets and personal data out. CLI, VS Code, Cloud and phone results apply to the observed environments. Use task-authorized fallback and document its limits.

## Verification history

GF-BASE-001 established the verification framework. GF-AGENT-001 started from `8428b28dd3f127d92e2a405cb859144f3e33e1aa` on Codex Cloud Linux with CLI `0.172.0-alpha.2`. Implementer parsed the registry and role definitions. Main-session Cloud role handoffs used explicit instructions. Final task outcomes belong in the PR and implementation report. Windows runtime verification is **NOT RUN – LOCAL ONLY**. The project trust settings were left as found. Agent runtime and sandbox matrix cells above apply to future native or full workflow tests. [Development log](GYMFLOW_DEVELOPMENT_LOG.md#gf-agent-001--agent--project-management-foundation).
