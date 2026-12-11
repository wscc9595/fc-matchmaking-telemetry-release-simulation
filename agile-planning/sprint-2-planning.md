# Sprint 2 Plan

## Sprint goal
Complete the simulated telemetry flow, improve matchmaking failure observability, and validate release readiness.

**Duration:** Two weeks (simulation).  
**Illustrative capacity:** 18 story points.

| Issue | Summary | Points | Function |
|---|---|---:|---|
| FMT-103 | Add matchmaking failure observability | 5 | Backend / Cloud |
| FMT-202 | Emit match-completed telemetry event | 5 | Backend |
| FMT-203 | Validate incoming telemetry payloads | 5 | Backend |
| FMT-204 | Define telemetry ingestion monitoring | 3 | Cloud |
| FMT-302 | Complete release-readiness review | 2 | QA / Delivery |
| **Initial proposed total** | | **20** | |

## Capacity conflict — deliberate planning exercise
The initial proposal is 20 points against 18 points of illustrative capacity. Before starting the sprint, the team and Product Owner must defer or split work, confirm a genuine capacity change, or explicitly mark an item as stretch work. Do not silently overcommit.

**Recommended adjustment:** Defer FMT-204 to a follow-up backlog item, or revise scope after technical refinement.

## Dependencies
- FMT-202 and FMT-203 depend on FMT-201 contract approval.
- FMT-204 depends on validation outputs and agreed monitoring indicators.
- FMT-302 depends on QA evidence and release-critical defect status.
