<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/logo-dark.png">
  <img src="docs/media/logo-light.png" alt="Warrant" width="320">
</picture>

### Evidence-gated execution for AI agents and automated workflows

**Don't take an AI agent's word that it's done. Check it.**

A zero-dependency Node.js orchestration engine with host-side
verification, crash recovery, tamper-evident execution logs, and
reproducible fault-injection benchmarks.

[![CI](https://github.com/Ujjwaljain16/Warrant/actions/workflows/ci.yml/badge.svg)](https://github.com/Ujjwaljain16/Warrant/actions/workflows/ci.yml)
[![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A522-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
![Dependencies](https://img.shields.io/badge/npm_dependencies-0-brightgreen)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Demo](#demo) · [Quickstart](#quickstart) · [Architecture](#architecture) · [Agent Evaluation](#agent-evaluation) · [Benchmarks](#fault-injection-benchmark) · [Documentation](#documentation)

</div>

---

## Overview

An AI coding agent says it has completed a task. Its process exits
successfully. Its visible tests pass.

The implementation is still wrong.

Warrant separates a worker's completion claim from the host's
decision to accept its output.

Each task declares requirements that the execution host evaluates
independently. A task reaches `succeeded` only when the host verifies
those requirements.

```text
Worker claims completion
          │
          ▼
Independent verification
          │
          ├── Requirements satisfied  →  Succeeded
          ├── Requirements violated   →  Retry / Failed
          └── Insufficient evidence   →  Unknown
```

Warrant also handles dependency scheduling, bounded retries,
duplicate delivery, cancellation, crash recovery, and potentially
irreversible side effects.

## Demo

![Warrant catching an incorrect completion claim, verifying the execution log, and showing agent evaluation results](docs/media/demo.gif)

A worker reports success after producing incorrectly sorted output.
Warrant evaluates the result, rejects the completion claim, and
prevents dependent tasks from executing.

The demonstration also covers execution log verification and the
results of a real-model evaluation.

[How the demo was produced](tools/demo/README.md)

## Engineering highlights

| Area | Result |
|---|---|
| Fault-injection benchmark | **125,000 simulated runs** |
| False success under injected false claims | **44.2% → 0%** |
| Duplicate non-repeatable effects under mixed faults | **19% → 0%** |
| Real-model evaluation | **180 episodes across 30 held-out tasks** in the router arm |
| Incorrect claims accepted by visible tests | 56 of 77 |
| Incorrect claims accepted by hidden-test verification | **3 of 77** |
| Automated testing | **400+ tests** |
| Runtime npm dependencies | **0** |

The simulated benchmark and real-model evaluation measure different
properties. Results apply to the tested workloads, verification
requirements, and experimental conditions.

[Simulation results](docs/BENCHMARK.md) ·
[Agent study](docs/AGENT_RESULTS.md) ·
[Evaluation protocol](docs/AGENT_CLAIMS_PROTOCOL.md)

## Quickstart

### Requirements

- Node.js 22 or newer
- Git

The basic examples require no API keys, external services, or npm
dependency installation after cloning.

```bash
git clone https://github.com/Ujjwaljain16/Warrant.git
cd Warrant
```

### Run a successful workflow

```bash
npm run example
```

This executes a three-step pipeline using real subprocesses.
Each task must satisfy its declared requirements before dependent
tasks can proceed.

### Run a worker that falsely reports success

```bash
npm run example:lying
```

The sorting worker exits successfully but returns unsorted data.

For human-readable output, run the example directly instead of
running the npm command above:

```bash
node bin/warrant.js run examples/pipeline/spec-lying.json --format text
```

Expected output:

```text
run run-pipeline-lying

✔ fetch      succeeded  1 attempt   gate passed: exact, shape
✘ sort       failed     2 attempts  GATE_FAILED: gate failed: exact, is-sorted
○ summarize  blocked    0 attempts  never ran: a dependency did not succeed

failed: 1 succeeded, 1 failed, 1 blocked
```

The command intentionally exits with status `1`.

The worker's successful process exit is insufficient to satisfy the
sorting requirements. The dependent summarization task remains blocked.

### Verify an execution log

After running the successful example:

```bash
node bin/warrant.js verify-log \
  .warrant/run-pipeline/run.log \
  --spec examples/pipeline/spec.json \
  --format text
```

Each execution creates a persistent log under:

```text
.warrant/<run_id>/run.log
```

Existing run logs are protected against accidental reuse. Use
`resume` to continue an existing execution or choose a separate
output directory for a fresh run.

### Run the test suite

```bash
npm test
npm run check
```

## Architecture

Warrant treats worker outputs as untrusted inputs to an independent
verification process.

```mermaid
flowchart TD
    A[Workflow Specification] --> B[DAG Scheduler]
    B --> C[Execution Engine]

    C --> D[Worker]
    D -->|Result Envelope| E[Host-Side Verification]

    E --> F{Requirements Satisfied?}

    F -->|Yes| G[Succeeded]
    F -->|No| H{Retry Available?}
    F -->|Cannot Evaluate| I[Unknown]

    H -->|Yes| C
    H -->|No| J[Failed]

    G --> K[Release Dependent Tasks]
    J --> L[Block Dependent Tasks]

    C --> M[(Hash-Chained Run Log)]
    E --> M
    G --> M
    I --> M
    J --> M

    M --> N[Crash Recovery]
    M --> O[Independent Verification]
    M --> P[Offline Run Viewer]
```

### Core components

| Component | Responsibility |
|---|---|
| Workflow specification | Declare tasks, dependencies, and acceptance requirements |
| DAG scheduler | Determine which tasks are eligible to execute |
| Execution engine | Coordinate attempts, deadlines, cancellation, and recovery |
| Workers | Execute commands, scripts, or model-generated work |
| Verification gate | Evaluate worker output against host-controlled requirements |
| Effect reconciliation | Resolve uncertain outcomes for non-repeatable operations |
| Execution journal | Persist state transitions and verification evidence |
| Independent verifier | Recheck log integrity and execution invariants |

[Architecture](docs/ARCHITECTURE.md) ·
[Design decisions](docs/DECISIONS.md) ·
[Project thesis](docs/PROJECT_THESIS.md)

## Host-side verification

A conventional workflow can treat a successful exit code or model
completion message as evidence that a task is finished.

Warrant requires a separate acceptance decision from the host.

| Worker behavior | Acceptance requirement | Outcome |
|---|---|---|
| Returns the expected output | Exact value and shape | Succeeded |
| Exits successfully with unsorted data | Sorted output required | Rejected |
| Passes visible tests but fails hidden tests | All required tests must pass | Rejected |
| Returns incomplete verification evidence | Requirement cannot be evaluated | Unknown |

### Verification boundary

The execution host owns the acceptance criteria and produces the
verification verdict.

```mermaid
flowchart LR
    A[Task Requirements] --> D[Host Verification Gate]

    subgraph Worker
        B[Execute Task] --> C[Claim Completion]
    end

    C --> D
    D --> E[Verification Verdict]
    E --> F[Execution State]
```

A worker cannot award itself a successful verification verdict.

The strength of this boundary depends on the quality of the
requirements. A shape-only check can accept structurally valid but
semantically incorrect output.

## Reliability and recovery

### Bounded execution

Warrant controls workflow execution through:

- Per-task deadlines.
- Classified failures.
- Bounded retry budgets.
- Deduplicated result delivery.
- Dependency-aware scheduling.
- Cancellation of in-flight work.
- Persistent execution state.

### Handling non-repeatable operations

Some operations are unsafe to execute twice.

Consider a worker that submits an external operation and crashes
before reporting the result. The host may be unable to distinguish
between an operation that completed and one that never started.

```mermaid
flowchart TD
    A[Dispatch Operation] --> B[Worker Interrupted]
    B --> C[Reconcile External Outcome]

    C -->|Confirmed Complete| D[Verify Result]
    C -->|Confirmed Not Applied| E[Evaluate Safe Next Step]
    C -->|Cannot Determine| F[Unknown]

    F --> G[Stop Automatic Re-execution]
```

Warrant reconciles uncertain non-repeatable effects before allowing
further execution. When the outcome cannot be established, the engine
can leave the task unresolved.

This reduces duplicate effects at the cost of completion availability.

### Crash recovery

Execution state is reconstructed from the persistent journal.

The recovery test suite includes termination at individual log
boundaries to evaluate whether interrupted workflows preserve their
execution invariants.

[Execution architecture](docs/ARCHITECTURE.md)

## Auditability

Every state transition is recorded in a hash-chained execution log.

```text
Entry 1          Entry 2          Entry 3          Entry 4
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ Dispatch │───▶│ Result   │───▶│ Verdict  │───▶│ State    │
│ Hash A   │    │ Hash B   │    │ Hash C   │    │ Hash D   │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
```

The independent `verify-log` command checks the hash chain and
execution invariants without relying on the running orchestrator.

### Signed execution logs

Hash chaining detects inconsistent modifications. An attacker able
to rewrite the entire journal could also recompute the subsequent
hashes.

Warrant optionally signs the journal head using Ed25519, allowing
verification against a separately trusted public key.

Generate a signing key pair:

```bash
node bin/warrant.js keygen
```

Run a signed workflow:

```bash
node bin/warrant.js run examples/pipeline/spec.json \
  --dir .warrant/signed \
  --sign-key .warrant-keys/warrant-signing.key
```

Verify the signed execution:

```bash
node bin/warrant.js verify-log \
  .warrant/signed/run-pipeline/run.log \
  --pubkey .warrant-keys/warrant-signing.pub \
  --format text
```

Keep the signing key private and distribute the trusted public key
independently of the execution log.

### Offline run viewer

Inspect recorded executions using a standalone HTML viewer.

![Warrant offline execution viewer](viewer/screenshots/lying-worker-dark.png)

The viewer can inspect task outcomes, verification failures, and
journal integrity directly in the browser.

No application server is required.

[Run viewer](viewer/run-viewer.html) ·
[Viewer documentation](docs/VIEWER.md)

## Coding agent integration

Warrant includes an adapter for command-line coding agents, including
Claude Code, Codex, and custom scripts.

The agent receives a task description and visible tests. The host
evaluates the resulting implementation against additional hidden
requirements.

```mermaid
flowchart LR
    A[Programming Task] --> B[Coding Agent]
    C[Visible Tests] --> B

    B --> D[Generated Implementation]

    D --> E[Host Test Runner]
    F[Hidden Tests] --> E

    E --> G{Verification}
    G -->|Pass| H[Accept]
    G -->|Fail| I[Reject]
```

### Try the offline agent example

```bash
node bin/warrant.js run examples/agent-cli/spec.json --format text
```

Two scripted agents claim completion and pass the visible tests.
Only one satisfies the hidden requirements.

```text
✔ careful-agent  succeeded  1 attempt   gate passed: visible-tests, hidden-tests
✘ hasty-agent    failed     1 attempt   GATE_FAILED: gate failed: hidden-tests
```

The example runs without a live model or API key.

[Agent integration guide](examples/agent-cli/README.md)

## Agent evaluation

### How often do agents incorrectly claim completion?

Warrant includes an experimental study evaluating model-generated
JavaScript solutions against independent audit tests.

The study compares three acceptance strategies:

1. Trust the agent's completion claim.
2. Accept the implementation when visible tests pass.
3. Evaluate the implementation against hidden host-controlled tests.

### Study configuration

| Property | Configuration |
|---|---|
| Evaluation corpus | 43 programming tasks with audit suites |
| Held-out evaluation tasks | 30 |
| Router-arm episodes | 180 |
| Completion claims | 136 |
| Incorrect completion claims | 77 |
| Execution environment | Split-container Docker sandbox |

In the router arm, **77 of 136 completion claims were incorrect**
under the study's audit criteria.

This corresponds to 56.6%, with a reported 95% confidence interval
of 44.3%–68.1%.

### False acceptance rate

Of the 77 incorrect completion claims:

| Acceptance strategy | Incorrect claims accepted | False acceptance rate |
|---|---:|---:|
| Trust the agent | 77 / 77 | 100% |
| Visible tests | 56 / 77 | 72.7% |
| **Warrant hidden-test gate** | **3 / 77** | **3.9%** |

![False acceptance rate by verification strategy](results/agent-claims/final/router-arm/charts/strategy_false_accept.svg)

The hidden-test gate rejected 74 of the 77 incorrect completion
claims in the recorded router-arm results.

The reported 95% confidence interval for its false acceptance rate
was 0.0%–10.1%.

### Model-dependent results

Additional experiments showed substantial variation across model
providers and execution environments.

| Evaluation arm | Incorrect completion claims |
|---|---:|
| Third-party router, pooled | 77 / 136 |
| Direct Gemini, partial run | 2 / 36 |
| Direct Claude Haiku 5.5 through Claude Code | 0 / 30 |

The direct-provider results differ substantially from the routed
experiments. The contribution of model identity, provider routing,
and harness behavior remains unresolved.

### Study limitations

- The tasks are small synthetic JavaScript programming problems.
- Model identity in the third-party router arm could not be independently verified.
- The pre-registered direct Gemini evaluation was only partially completed.
- A timing-sensitive audit test introduces uncertainty into the
  hidden-test result. The actual number of false acceptances could
  be as high as six.
- The LLM-as-judge comparison was inconclusive because 142 of 402
  responses were truncated.
- The measured completion-claim error rate cannot be generalized
  to all AI agents or programming tasks.

[Evaluation protocol](docs/AGENT_CLAIMS_PROTOCOL.md) ·
[Complete study](docs/AGENT_RESULTS.md) ·
[Claude evaluation](docs/AGENT_CLAIMS_CLAUDE_ARM.md) ·
[Generated report](results/agent-claims/final/router-arm/REPORT.md)

## Fault-injection benchmark

Warrant includes a deterministic benchmark for evaluating
orchestration policies under simulated failures.

### Experiment design

| Parameter | Value |
|---|---:|
| Execution policies | 5 |
| Fault profiles | 10 |
| Workflow workloads | 5 |
| Paired trials per configuration | 500 |
| **Total simulated runs** | **125,000** |

The benchmark uses held-out random seeds, paired comparisons, and
bootstrap confidence intervals.

### Failure scenarios

- Incorrect worker completion claims.
- Duplicate result delivery.
- Worker crashes during side effects.
- Hanging operations.
- Cancellation.
- Mixed failure conditions.

### Results

The closest baseline uses equivalent deadlines and retries without
verification gates or delivery deduplication.

| Injected failure | Metric | Baseline | Warrant |
|---|---|---:|---:|
| False completion claims | Incorrect results accepted | 44.2% | **0%** |
| Mixed faults | Duplicate non-repeatable effects | 19.0% | **0%** |
| Duplicate delivery | Incorrect results accepted | 10.2% | **0%** |
| Crash during an effect | Duplicate non-repeatable effects | 10.4% | **0%** |

These results describe the simulated workloads and their specified
verification requirements.

### Cost of stronger verification

The benchmark also measures the cost of additional safeguards.

| Trade-off | Observed outcome |
|---|---|
| Fault-free execution | +49 ms simulated latency |
| Unreconcilable non-repeatable work | 13.5 percentage points lower task completion |
| Shape-only verification | Semantically incorrect, well-formed outputs can still pass |

The lower completion rate occurs when Warrant cannot establish
whether an irreversible operation has already occurred.

### Reproduce the benchmarks

```bash
# Development seed set
npm run bench:dev

# Held-out evaluation seeds
npm run bench:final

# Evaluate incomplete verification requirements
npm run bench:partial

# Measure execution overhead
npm run bench:overhead
```

[Benchmark methodology and full results](docs/BENCHMARK.md)

## Additional integrations

### Model Context Protocol

Warrant includes an MCP server that exposes human-approved workflow
specifications by name.

The interface restricts model access to the approved specifications
instead of accepting arbitrary execution instructions.

Live integration with Claude Code has not been validated.

[MCP server documentation](docs/MCP.md)

### Multi-agent workflows

The multi-agent demonstration coordinates a planner and parallel
workers, comparing gated and ungated execution using the same recorded
model responses.

[Multi-agent demonstration](docs/MULTI_AGENT_DEMO.md)

## CLI reference

| Command | Purpose |
|---|---|
| `run` | Execute a workflow specification |
| `resume` | Continue a recorded execution |
| `verify-log` | Validate execution history and invariants |
| `keygen` | Generate signing keys |
| `bench` | Run controlled benchmark workloads |

The CLI produces JSON output suitable for automation.

Use `--format text` for human-readable execution summaries.

## Testing

Warrant includes more than 400 automated tests covering workflow
execution, verification, recovery, and execution log behavior.

```bash
# Run the test suite
npm test

# Run repository quality checks
npm run check

# Check documentation
npm run check:docs

# Generate code coverage
npm run coverage
```

Additional evaluation tools:

```bash
# Validate the agent evaluation tasks
npm run agent:check

# Replay a recorded agent example
npm run agent:smoke:replay

# Check behavior against vendored upstream tests
npm run test:upstream-parity
```

### Test coverage areas

- Workflow state transitions.
- Dependency scheduling.
- Verification gate enforcement.
- Timeout and retry behavior.
- Duplicate delivery handling.
- Cancellation.
- Crash recovery at journal boundaries.
- Execution log integrity.
- Signed log verification.
- Benchmark reproducibility.

Continuous integration runs on Linux and Windows.

[CI workflow](.github/workflows/ci.yml) ·
[Agent replay workflow](.github/workflows/agent-replay.yml)

## Technology stack

| Area | Technology |
|---|---|
| Runtime | Node.js 22+ |
| Language | JavaScript |
| Orchestration | Directed acyclic graphs and explicit state transitions |
| Verification | Host-controlled acceptance requirements |
| Persistence | Append-only, hash-chained execution journal |
| Signatures | Ed25519 |
| Agent evaluation | Docker isolation and hidden test suites |
| Statistical evaluation | Paired trials and bootstrap confidence intervals |
| Integration | CLI and Model Context Protocol |
| Visualization | Standalone HTML run viewer |
| Testing | Node.js built-in test runner |
| CI | GitHub Actions |
| Runtime npm dependencies | Zero |

## Design trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Host-side verification | Independent acceptance decisions | Requirements must be authored |
| Explicit unknown state | Avoids treating uncertainty as success | Some workflows remain unresolved |
| Effect reconciliation | Reduces unsafe duplicate execution | Requires evidence of external state |
| Persistent execution journal | Recovery and independent auditing | Additional execution overhead |
| Signed journal head | Detects rewritten histories against trusted keys | Signing key management |
| Hidden acceptance tests | Detects failures missed by visible tests | Incomplete tests can still accept incorrect work |

[Architecture decisions](docs/DECISIONS.md)

## Security and limitations

- Verification guarantees depend on the supplied requirements.
- Ordinary command workers execute with the permissions of the
  invoking user and are not sandboxed.
- Docker isolation applies to model-generated code in the agent
  evaluation study.
- Verified execution environments include Windows 11 and Linux.
  macOS has not been validated.
- Simulation results depend on assumed failure probabilities.
- Signed execution logs require a trusted public key and secure
  private key management.
- The agent evaluation is limited to the recorded models, tasks,
  and execution harnesses.

Review workflow specifications and worker commands before executing
them from an untrusted source.

[Threat model](docs/THREAT_MODEL.md) ·
[Final audit](docs/FINAL_AUDIT.md)

## Documentation

| Resource | Description |
|---|---|
| [Documentation index](docs/INDEX.md) | Suggested reading order |
| [Project overview](docs/OVERVIEW.md) | Capabilities and repository layout |
| [Project thesis](docs/PROJECT_THESIS.md) | Research question and design motivation |
| [Architecture](docs/ARCHITECTURE.md) | Engine internals and execution lifecycle |
| [Design decisions](docs/DECISIONS.md) | Design alternatives and trade-offs |
| [Fault-injection benchmark](docs/BENCHMARK.md) | Simulation methodology and results |
| [Agent evaluation protocol](docs/AGENT_CLAIMS_PROTOCOL.md) | Experimental design |
| [Agent evaluation results](docs/AGENT_RESULTS.md) | Findings, deviations, and limitations |
| [Claude evaluation](docs/AGENT_CLAIMS_CLAUDE_ARM.md) | Direct-provider comparison |
| [MCP integration](docs/MCP.md) | Approved workflow execution |
| [Run viewer](docs/VIEWER.md) | Offline execution inspection |
| [Final audit](docs/FINAL_AUDIT.md) | Project validation and provenance |
| [Changelog](CHANGELOG.md) | Version history |

## Project status

The current release is **v0.2.0**.

Warrant is an experimental orchestration engine and evaluation
framework. Its reliability properties have been evaluated through
automated tests, simulated failures, and controlled agent experiments.

Repository commit dates were selected retrospectively and do not
represent the development timeline. Refer to tool-generated timestamps
in experiment metadata for evaluation chronology.

[Audit and provenance](docs/FINAL_AUDIT.md)

## Attribution

Warrant vendors a small subset of
[Citadel](https://github.com/SethGammon/Citadel) by Seth Gammon,
under the MIT License, at revision `16ab6ee`.

The upstream material includes the canonical JSON digest helper
and the journal design that informed Warrant's execution log
implementation.

The vendored source is preserved in
[`third_party/citadel/`](third_party/citadel/).

[Upstream provenance](docs/UPSTREAM_PROVENANCE.md) ·
[Upstream audit](docs/AUDIT.md)

## License

Distributed under the [MIT License](LICENSE).

Third-party components retain their respective
[license](third_party/citadel/LICENSE).

---

<div align="center">

Built by [Ujjwal Jain](https://github.com/Ujjwaljain16)

</div>
