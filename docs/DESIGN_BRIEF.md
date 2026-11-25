# Design brief: AI Software Maintenance Agent

Version: 0.1  
Date: 25 November 2026  
Status: proposal; no implementation exists.  
Repository: `ai-maintenance-agent`

## 1. Problem and outcome

Recurring maintenance consumes engineering time, while broad coding agents can produce changes that are difficult to verify. The product must make a narrow class of changes reliably and show its evidence.

Desired outcome: Evidence-backed repository maintenance that turns bounded engineering tasks into reviewable pull requests.

## 2. Customer and commercial hypothesis

Engineering teams maintaining application portfolios; initial buyer: an engineering manager responsible for dependency maintenance.

Subscription per organisation with included task usage and explicit overages. Validate willingness to pay against engineering time saved; do not assume benchmark success implies customer acceptance.

Before a paid pilot, interview prospective buyers, inspect their current workflow, establish a baseline and agree on measurable success criteria. Demand and willingness to pay are hypotheses, not established facts.

## 3. MVP boundary

Dependency upgrades for TypeScript repositories using one supported package manager. Add framework migrations only after upgrade evaluations pass.

### In scope

- Repository onboarding with explicit repository permissions and configurable check commands.
- Task intake with a target dependency, version constraint, base commit and cost/time budget.
- Repository analysis, dependency graph inspection and bounded model-assisted edits.
- Disposable sandbox execution with captured commands, exit codes and redacted logs.
- Draft pull request containing change rationale, validation results, limitations and usage cost.
- Cancellation, retry limits and durable run history.

### Out of scope

Automatic merging, arbitrary production deployment, executing untrusted forks with privileged credentials, autonomous architectural rewrites, or support for every language.

## 4. Primary user journey

An administrator connects a repository and selects an upgrade policy. A maintainer requests one dependency upgrade. The service records the base commit, plans the change, runs it in an isolated worker, executes approved checks, and opens a draft PR with a diff and evidence. A human reviews and merges.

The interface must expose current status, evidence, unresolved exceptions and the next available action. Implementation details belong in operator views unless they affect a user decision.

## 5. Architecture proposal

Web dashboard and API; repository connector; PostgreSQL task/run store; durable job worker; isolated execution runner; model-provider adapter; artifact store; PR publisher. Use PostgreSQL-backed jobs initially; introduce a separate orchestration platform only when recovery requirements justify it.

### Technology direction

Proposed: TypeScript for the API and repository adapters, React for the dashboard, PostgreSQL, object storage, and isolated Linux workers. Select a maintained sandbox technology after a threat-model spike; an ordinary container alone is not an adequate boundary for hostile repositories.

Start as a modular application with separately isolated workers where required. Keep third-party providers behind typed interfaces. Avoid premature microservices. Record selected dependency versions, deployment assumptions and rejected alternatives when implementation starts.

### Suggested future repository layout

- `apps/web/`: user and administration interfaces.
- `services/api/`: authenticated product API and domain coordination.
- `services/worker/`: durable asynchronous execution and recovery.
- `packages/contracts/`: shared schemas and integration contracts; blockchain projects should keep Solidity separately under `contracts/`.
- `tests/fixtures/`: synthetic or explicitly permitted evaluation data.
- `tests/integration/`: state transitions, adapter failures and recovery scenarios.
- `docs/decisions/`: numbered architecture decisions.
- `infra/`: deployment definitions after the runtime is chosen.

This is a proposed layout, not a scaffold already present.

## 6. Domain model and lifecycle

Core entities: RepositoryConnection, MaintenancePolicy, Task, Run, Attempt, CommandResult, Artifact, PullRequestRecord, UsageRecord.

queued → analysing → planning → editing → validating → awaiting_review; terminal alternatives: failed, cancelled, budget_exhausted. Publication is a separately retryable operation keyed by task and base commit.

All persisted business records carry tenant scope, stable IDs, creation timestamps and a version where concurrent updates are possible. Record external IDs separately from internal IDs. Use database constraints for uniqueness and transaction boundaries for state changes. Persist event/outbox records in the same transaction as the associated business transition.

## 7. API and integration contracts

POST /v1/repositories; POST /v1/tasks; GET /v1/runs/{id}; POST /v1/runs/{id}/cancel; GET /v1/runs/{id}/artifacts; POST /v1/runs/{id}/publish. Proposed commands require tenant-scoped authorization and an idempotency key.

Define request/response schemas and error codes before adapter implementation. Store request digests alongside idempotency keys; reject reuse with different payloads. Bound retries and distinguish safe replay from an unknown external side effect. Sign outbound webhooks and support receiver deduplication and replay windows.

## 8. Correctness and security invariants

- A published diff is tied to the exact base commit and validated candidate commit.
- A model cannot expand repository permissions, network permissions, time budgets or approved commands.
- Repository contents and issue descriptions are untrusted input, including embedded instructions.
- Workers never receive long-lived publisher credentials; publishing uses a separate scoped service.
- A failed check is reported as failed; generated tests cannot replace the independent acceptance suite.

Authenticate people and services separately. Apply role-based access and tenant isolation at every read/write boundary, including artifacts and background jobs. Keep secrets in an approved secret manager, redact logs and define rotation/revocation procedures. Treat uploaded documents, repository content, RPC responses and model output as untrusted at their respective boundaries.

## 9. Data, AI and evaluation strategy

Create a versioned benchmark of small maintained sample repositories with known dependency-upgrade tasks, including build failures, incompatible APIs and malicious instructions. Keep holdout tasks separate from prompt development. Compare against a deterministic dependency-update baseline and manual effort. Measure accepted-PR rate, regression rate, completion rate, cost per accepted task and wall-clock time.

Use synthetic or explicitly authorized data initially. Version fixtures, evaluator code, prompts and model configuration where applicable. Report denominators, failed cases, latency and cost together; do not publish only a success percentage. Model-based judgments may supplement but cannot replace deterministic domain checks. Blockchain components do not require an AI feature unless a measured use case justifies one.

## 10. Reliability and operations

Assume jobs can be delivered more than once and workers can crash between any two external calls. Persist checkpoints and reconcile uncertain outcomes. Provide bounded retry policies, a dead-letter/exception queue and an operator procedure for manual recovery. Cancellation and timeout behaviour must be specified for each external adapter.

Capture structured logs, correlation IDs, traces, queue age, failure counts, integration latency and per-tenant usage. Never log raw secrets or confidential payloads by default. Add health/readiness endpoints when services exist. Define backup retention, restore procedures and a documented recovery exercise before a pilot.

Performance and availability targets remain open until a representative workload and deployment budget are agreed. Baseline p50/p95 latency, throughput, storage growth and unit cost during the vertical slice; record proposed targets separately from measured results.

## 11. Delivery plan and phase exits

### Phase 1

Foundation: task schema, sample repositories, provider interface, threat model and benchmark baseline.

Exit: demonstrate this phase’s workflow with reproducible evidence and document unresolved failures before proceeding.

### Phase 2

Vertical slice: one upgrade task through analysis, bounded editing and local validation; no remote writes.

Exit: demonstrate this phase’s workflow with reproducible evidence and document unresolved failures before proceeding.

### Phase 3

Integration: scoped repository connection, sandbox hardening, draft PR publication and dashboard.

Exit: demonstrate this phase’s workflow with reproducible evidence and document unresolved failures before proceeding.

### Phase 4

Pilot: held-out evaluations, tenant isolation, quotas, recovery drills and cost/acceptance report.

Exit: demonstrate this phase’s workflow with reproducible evidence and document unresolved failures before proceeding.

## 12. Acceptance scenarios

- A clean supported sample upgrades one dependency and produces a draft PR with passing independent checks.
- A deliberately incompatible upgrade fails with actionable evidence and never reports success.
- A repository instruction attempting credential access or unauthorized network use cannot expand worker capabilities.
- Replaying publication after a timeout produces one PR, and cancellation terminates the worker.
- A worker restart resumes or marks the run interrupted without losing the base-commit record.

These are planned checks, not passing test results. Each scenario should become an independent integration or system test where practical. Include restart, duplicate-event and authorization cases before a paid pilot.

## 13. Risks and dependencies

Crowded coding-agent market, expensive retries, misleading green tests, unavailable private package registries and repository-specific tooling. Narrow support and disclose unsupported configurations.

Maintain a risk register with an owner, mitigation and evidence. Production use depends on the final operating model, provider contracts, deployment controls and independent review appropriate to the system; this brief makes no compliance or production-readiness claim.

## 14. Open decisions

- Which package manager and repository structure define the first support contract?
- Which sandbox boundary and outbound-network policy meet the hostile-code threat model?
- What acceptance-rate and cost threshold justify a paid pilot?
- Should private dependency access use a customer-hosted runner?

Assign decision owners and dates when the project begins. Capture consequential decisions in `docs/decisions/`; update this brief when scope changes.

## 15. Immediate next task

Implement the Task and Run schemas, a deterministic worker against a sample repository, and an evaluator that verifies the intended dependency change without an LLM.

Deliver a small reviewable change, fixture-based evidence and a README update describing what actually runs. Do not mark future features as implemented.

## 16. Expansion backlog

- Customer discovery notes and agreed pilot success metrics.
- Detailed component diagrams and trust boundaries.
- Versioned API schemas and example payloads.
- Entity relationships, migrations and retention rules.
- Threat model and integration-specific failure matrix.
- Evaluation report, operating cost model and support assumptions.
- Deployment runbook, incident procedure and recovery evidence.

## 17. Starting references

The following are starting documentation links, not evidence that a particular dependency version has been selected or audited. Verify applicable documentation during implementation.

- https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps
- https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
