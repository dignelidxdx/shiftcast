# ShiftCast Capability Map

Index of stable capabilities, ownership, dependencies, and build order. Read this map before changing a capability.

| Module | Responsibility | Depends on |
|---|---|---|
| `workforce` | Employees and availability | — |
| `scheduling` | Shift lifecycle and assignment rules | `workforce` |
| `coverage` | Compare schedules with manually entered demand targets | `scheduling` |
| `forecasting` | Estimate demand from historical data | `coverage` |
| `recommendations` | Optional AI staffing suggestions | `forecasting`, `coverage` |
| `platform` | Local environment, CI, infrastructure and deployment | — |

MVP order: `workforce` → `scheduling` → `coverage` → platform CI. Later: `forecasting` → `recommendations` → AWS deployment.

Feature specs live in `docs/spec/<task-name>/functional.md` and `technical.md`. The initial feature is [shift scheduling](spec/shift-scheduling/functional.md).

Dependencies point one way. Keep cross-capability contracts at boundaries; keep forecasting, AI, and cloud infrastructure out of domain modules.
