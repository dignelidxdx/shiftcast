# Shift Scheduling — Technical Specification

## Architecture

Use a modular monolith with Clean Architecture boundaries and Hexagonal Ports and Adapters.

```text
FastAPI routers → application commands/queries → domain rules and ports
                         ↑                              ↑
                  infrastructure adapters (PostgreSQL and future providers)
```

Routers translate HTTP contracts. Use cases coordinate operations and form the Service Layer; avoid a second layer that merely forwards calls. Domain code must not import FastAPI, SQLAlchemy, or AWS SDKs. Infrastructure implements ports owned by the core.

## Patterns and rationale

| Pattern | Application | Reason |
|---|---|---|
| Ports and Adapters | HTTP and persistence; future forecast/AI providers | Keep business rules independent of replaceable technologies. |
| Repository | Employee, availability, and shift persistence | Keep storage queries outside domain and use cases. |
| Service Layer / Use Case | Each user operation | Coordinate domain behavior and transaction boundaries. |
| CQRS, lightweight | Separate command and query paths on one PostgreSQL | Make intent and read models clear without distributed infrastructure. |
| Unit of Work / transaction | Shift writes | Commit related changes atomically and preserve invariants. |
| Strategy, deferred | Multiple real forecasting methods | Introduce only when methods need to be selected or compared. |

Do not add Factory, Saga, Event Sourcing, or distributed CQRS without a concrete requirement.

## Data and API

Initial tables: `employees`, `availability_rules`, `shifts`, `coverage_targets`. Define foreign keys, range checks, indexes, and concurrency-safe overlap protection in migrations. Evaluate PostgreSQL range/exclusion constraints and extension requirements before selecting them; application validation alone is insufficient for concurrent writes.

Expose `/api/v1` resources for employees, availability, shifts, and coverage. Generate OpenAPI from FastAPI/Pydantic. Specify request/response, errors, interval bounds, and time-zone semantics per operation before implementation.

## Stack

Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, Pydantic; pytest, Ruff, and optionally mypy after establishing a compatible baseline. Pin versions and commands with the executable skeleton.

## Docker, Terraform, Kubernetes

- **Docker is MVP scope:** package the API and use Compose for reproducible API + PostgreSQL development and CI. Containers do not require Kubernetes.
- **Terraform is a later AWS step:** version, review, reproduce, and validate infrastructure once an AWS target is selected. No cloud resources or cost are needed for local MVP. Before provisioning, specify account, region, state backend, resources, cost limits, and IAM/OIDC. Add fmt/validate CI with the Terraform configuration.
- **Kubernetes is out of MVP:** no current orchestration need offsets its cluster and operational cost. Revisit for an explicit learning goal or demonstrated requirement; the container image keeps that path open.

## GitHub Actions

PR gates: Ruff checks; mypy if adopted; domain/use-case tests; PostgreSQL integration tests including empty-database migration and concurrent overlap attempts; OpenAPI validation; Docker build; Terraform fmt/validate once Terraform exists. Use minimal token permissions; PR checks need no AWS credentials. Specify deployment workflow separately, preferably with short-lived OIDC credentials.

## Proposed source layout

```text
src/shiftcast/{api,application,domain,infrastructure}/
tests/{unit,integration}/
docs/capability-map.md
docs/spec/shift-scheduling/
docs/decisions/
infra/terraform/       # after AWS target is specified
.github/workflows/
```

Keep one service and database for MVP. Add cloud, AI, or forecasting dependencies only for an approved capability. Keep secrets out of Git and schema changes in reviewed migrations. Update specs and ADRs when decisions change.
