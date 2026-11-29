# Shift Scheduling — Functional Specification

## Purpose and users

ShiftCast is a demo workforce-planning app. A manager maintains employees and availability, assigns shifts, detects conflicts, and compares scheduled staffing with a demand target. An operations viewer reviews coverage by location and time range. The MVP uses one organization and demo location; it excludes payroll and external workforce integrations.

## MVP requirements

1. Create and retrieve employees with active/inactive status.
2. Create and retrieve recurring weekly availability.
3. Create, retrieve, update, and cancel shifts.
4. Record a manually entered staffing target for a location and interval.
5. Query coverage with target staffing, scheduled staffing, and their difference.
6. Provide a versioned REST API documented with OpenAPI.

## Business rules

- A shift has employee, location, start, end, and status; end must follow start.
- Store instants in UTC. Availability and calendar presentation use the location time zone.
- Shift intervals are half-open `[start, end)`: adjacent shifts are allowed; overlapping active shifts for an employee are rejected.
- Inactive employees cannot receive new shifts. A shift must fit declared availability.
- Availability changes do not silently rewrite existing shifts; incompatible shifts are surfaced.
- Cancellation retains the record and changes its status; no hard deletion.
- Coverage counts employees with active shifts per interval. Demand is user-entered, not a model prediction.
- Concurrent writes must not create overlapping active shifts for one employee.

## Acceptance criteria

- Valid employee, availability, shift, and target requests persist and return documented responses.
- Invalid duration, inactive employee, unavailable time, and overlapping shifts return consistent documented errors.
- Adjacent shifts succeed; partial or contained overlap fails.
- Coverage returns target, scheduled count, and signed difference for each interval.
- Missing-resource and validation responses define HTTP status and schema.
- Migrations create the schema from an empty database.

## Out of scope

Authentication, roles, multi-tenancy, UI, payroll, time clock, notifications, forecasting, Prophet/Pandas/NumPy, Bedrock/LLM recommendations, production AWS deployment, and Kubernetes.

## Open questions

Coverage interval size; date-specific availability exceptions; daylight-saving policy; required employee fields; multiple locations in MVP.
