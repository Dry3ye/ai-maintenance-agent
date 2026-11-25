# AI Software Maintenance Agent

Evidence-backed repository maintenance that turns bounded engineering tasks into reviewable pull requests.

> Status: design foundation, version 0.1, 25 November 2026. This repository contains planning documents only. No application, contracts, integrations or deployment are implemented yet. Proposed choices and targets require validation.

## Product purpose

Recurring maintenance consumes engineering time, while broad coding agents can produce changes that are difficult to verify. The product must make a narrow class of changes reliably and show its evidence.

## Intended customer

Engineering teams maintaining application portfolios; initial buyer: an engineering manager responsible for dependency maintenance.

## First commercial scope

Dependency upgrades for TypeScript repositories using one supported package manager. Add framework migrations only after upgrade evaluations pass.

## Planned capabilities

- Repository onboarding with explicit repository permissions and configurable check commands.
- Task intake with a target dependency, version constraint, base commit and cost/time budget.
- Repository analysis, dependency graph inspection and bounded model-assisted edits.
- Disposable sandbox execution with captured commands, exit codes and redacted logs.
- Draft pull request containing change rationale, validation results, limitations and usage cost.
- Cancellation, retry limits and durable run history.

## Proposed implementation

Proposed: TypeScript for the API and repository adapters, React for the dashboard, PostgreSQL, object storage, and isolated Linux workers. Select a maintained sandbox technology after a threat-model spike; an ordinary container alone is not an adequate boundary for hostile repositories.

These are initial design proposals, not installed dependencies or compatibility claims. Select and pin versions during implementation and record significant changes as architecture decisions.

## Documentation

- [Design brief](docs/DESIGN_BRIEF.md): product scope, architecture, domain model, invariants, evaluation, delivery phases and open decisions.

## Repository contents

- `README.md`: project overview and entry point.
- `docs/DESIGN_BRIEF.md`: expandable engineering and product brief.
- `.gitignore`: excludes credentials, build output and local runtime files.

Future application directories are proposed in the design brief; they do not exist yet. There is no runnable setup command at this stage.

## First implementation task

Implement the Task and Run schemas, a deterministic worker against a sample repository, and an evaluator that verifies the intended dependency change without an LLM.

## Commercial hypothesis

Subscription per organisation with included task usage and explicit overages. Validate willingness to pay against engineering time saved; do not assume benchmark success implies customer acceptance.

Pricing, customer demand and production readiness are unvalidated. The initial deliverable is a narrow, measurable vertical slice.

## Development approach

1. Resolve the first-scope decisions in the design brief.
2. Define deterministic contracts and independent acceptance fixtures.
3. Implement the smallest complete workflow with simulated integrations.
4. Add real integrations, recovery behaviour and measured evaluations.
5. Review pilot evidence before expanding scope.

## License

No open-source license has been selected. Adding one is a separate owner decision; repository visibility does not itself grant a license.
