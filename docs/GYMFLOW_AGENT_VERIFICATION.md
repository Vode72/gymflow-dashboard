# GymFlow native-agent verification

Verify configuration, runtime behavior and workflow in that order. GF-BASE-001 used one Codex actor. All native cases below start **NOT TESTED**.

## Inventory

- Controller — main coordination, gates and Git.
- Product / UX — requirements and mobile accessibility.
- Architecture — domain/storage and security design.
- Implementation — approved implementation.
- QA / Test — tests and regressions.
- Reviewer — read-only review.
- Documentation — documentation and evidence.

## Planned configuration

GF-AGENT-002A verifies supported syntax and paths against current official OpenAI documentation. The following are proposed filenames.

```text
.codex/config.toml
.codex/agents/product_ux.toml
.codex/agents/architecture.toml
.codex/agents/implementation.toml
.codex/agents/qa_test.toml
.codex/agents/reviewer.toml
.codex/agents/documentation.toml
```

## Verification levels

- Static (GF-AGENT-002D). Inspect discoverability, parse supported settings, inventory all six definitions and compare instructions, logical restrictions and declared sandbox settings with the [workflow](GYMFLOW_AGENT_WORKFLOW.md).
- Runtime (GF-AGENT-003A–C). Test launch, identity, handoffs, role behavior and technical restrictions separately by environment.
- Workflow (GF-AGENT-003D–E). Use a bounded approved task and trace quality gates, correction rounds, failures, review, GitHub actions and mobile recovery.

## Environment matrix

| Case | Expected evidence | Codex CLI | VS Code | Codex Cloud | Mobile-controlled |
| --- | --- | --- | --- | --- | --- |
| RT-01 · Configuration loading | Report loaded config, source and diagnostics. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-02 · Launch all six subagents | Capture an actual launch and distinct result for each specialist. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-03 · Role-specific instructions | Check each role against a small role-specific assignment. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-04 · Distinct agent identity | Record distinct role and runtime agent identifiers. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-05 · Parallel execution | Capture overlapping execution without file conflicts. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-06 · Maximum three concurrent subagents | With three agents active, verify that the Controller queues or declines a fourth request before invoking the launcher. Record the observed action and active agent count. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-07 · Delegation depth one | Check that subagents cannot launch grandchildren or report enforcement gap. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-08 · Sandbox and write permissions | Use reversible synthetic paths and observe allowed and denied writes per role. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-09 · Result delivery to Controller | Trace task assignment, result and receipt. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-10 · Failure and blocked launches | Exercise required launch failure and verify BLOCKED, escalation and no substitution. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-11 · Maximum two automatic correction rounds | Trace two bounded rounds and verify escalation before a third. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-12 · Human approval gates | Demonstrate authorization before protected actions. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-13 · GitHub pull request workflow | Trace task branch, checks and reviewable PR with owner merge gate. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| RT-14 · Complete mobile-controlled workflow | Record phone planning through decision, interventions and desktop fallback. | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |

### RT-06 technical enforcement

Record the Controller workflow result separately from any runtime enforcement result. Probe the runtime limit only in a separately approved, isolated test environment using no-op tasks and no shared project writes. If the launcher starts a fourth agent, stop it and record an enforcement failure. If no approved environment is available, mark the runtime enforcement check BLOCKED.

## Results and evidence

- PASS means observed criteria satisfied with evidence.
- FAIL means attempted and observed behavior violates a criterion.
- BLOCKED means a prerequisite prevented completion.
- NOT SUPPORTED means verified capability limitation in that environment.
- NOT TESTED means no qualifying execution.

Record date, Git revision, installed runtime/version, interface/device, configuration revision, command or action, actual agent identities, expectations, observed results and sanitized evidence references. Show logical restrictions and technical enforcement separately. Keep secrets and personal data out. CLI/VS Code results cannot establish Cloud support. Cloud limitations may allow separate local work, subject to task-specific launch requirements and explicit fallback approval.

## Verification history

GF-BASE-001 establishes the framework. Native runtime evidence awaits GF-AGENT-003A–E. [Historical single-actor observations](GYMFLOW_DEVELOPMENT_LOG.md) remain historical evidence.
