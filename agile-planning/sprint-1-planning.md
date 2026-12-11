# Sprint 1 Plan

## Sprint goal
Establish the matchmaking lifecycle and telemetry event contract, while preparing integrated QA coverage.

**Duration:** Two weeks (simulation).  
**Illustrative capacity:** 18 story points.

| Issue | Summary | Points | Function |
|---|---|---:|---|
| FMT-101 | Track matchmaking request state | 5 | Backend |
| FMT-102 | Define queue status and timeout behavior | 5 | Backend |
| FMT-201 | Define post-match event contract | 3 | Backend |
| FMT-301 | Prepare integrated QA test plan | 3 | QA |
| **Total** | | **16** | |

The selected scope is below the illustrative capacity assumption, leaving a small buffer. This is not historical team velocity.

## Dependencies
- QA test design depends on defined matchmaking states and the telemetry contract.
- FMT-202 should not begin until FMT-201 is reviewed.
- Product Owner input is needed to confirm expected queue and timeout behavior.

## Risks
- Late event-contract changes may cause rework.
- Ambiguous timeout behavior may delay acceptance criteria.
- QA environment availability may affect validation timing.

## Review and retrospective
Review whether the Sprint Goal was achieved, whether the contract and states are clear, what work carries over, and what process improvement should be trialed in Sprint 2.
