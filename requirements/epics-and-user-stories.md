# Epics and User Stories

The IDs below are suggested portfolio IDs. After Jira creates actual issue keys, update this file to match them.

## Epic 1 — Matchmaking Flow Visibility
**Outcome:** Make the matchmaking request lifecycle and key failure states explicit and testable.

### Story FMT-101 — Track matchmaking request state
As a service operator, I want matchmaking requests to expose defined lifecycle states so that request progression can be understood and investigated.

Acceptance criteria:
- A valid request receives a traceable request identifier.
- Documented lifecycle includes submitted, queued, matched, timed out and failed.
- State transitions and terminal states are documented.
- QA can verify successful and unsuccessful paths.

### Story FMT-102 — Define queue status and timeout behavior
As a player, I want clear queue status and timeout behavior so that I understand whether matchmaking is active or has failed.

Acceptance criteria:
- Queue states and user-visible outcomes are documented.
- Timeout threshold is configurable in this simulation; no production value is assumed.
- Timeout behavior and retry / exit options are specified.
- QA has positive and negative test scenarios.

### Story FMT-103 — Add matchmaking failure observability
As a service operator, I want key matchmaking failures categorized so that recurring failure patterns can be investigated.

Acceptance criteria:
- Failure categories and investigation fields are documented.
- A sample monitoring / reporting requirement is defined.
- QA verifies representative failure cases are observable in the test setup.

## Epic 2 — Post-Match Telemetry Reliability
**Outcome:** Define and validate a consistent event emitted when a match is completed.

### Story FMT-201 — Define post-match event contract
As a downstream analytics consumer, I want a documented event contract so that completed-match data can be interpreted consistently.

Acceptance criteria:
- Required fields and data types are documented.
- Event identifier and match identifier requirements are defined.
- Timestamp format and event versioning expectations are documented.
- Valid and invalid example payloads are included.

### Story FMT-202 — Emit match-completed telemetry event
As an analytics consumer, I want a match-completed event emitted after a match finishes so that downstream reporting can process the result.

Acceptance criteria:
- Event trigger is defined.
- Event includes fields from the approved contract.
- Duplicate / retry behavior is documented for engineering review.
- QA can verify event generation in the simulated test environment.

### Story FMT-203 — Validate incoming telemetry payloads
As a platform operator, I want malformed payloads identified so that invalid data does not silently enter downstream processing.

Acceptance criteria:
- Required-field validation rules are documented.
- Invalid-payload handling is defined.
- Validation outcomes are observable.
- QA covers valid, missing-field and invalid-type scenarios.

### Story FMT-204 — Define telemetry ingestion monitoring
As an operations stakeholder, I want visibility into ingestion health so that missing or rejected events can be investigated.

Acceptance criteria:
- Indicators include accepted events, rejected events and ingestion delay.
- Proposed alert thresholds are documented for technical approval.
- Dashboard ownership and response expectations are recorded.
- QA verifies expected indicators in the test setup.

## Cross-cutting tasks
- FMT-301 — Prepare integrated QA test plan covering all Stories.
- FMT-302 — Complete release-readiness review using test evidence, defects, dependencies and risks.
