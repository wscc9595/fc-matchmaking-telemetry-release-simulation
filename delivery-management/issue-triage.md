# Issue and Bug Triage

The defects below are fictional examples for this simulation.

## Example Bug 1 — Matchmaking request remains queued after timeout
- Component: Backend Services
- Proposed severity / priority: High
- Description: In the defined timeout test scenario, the request does not transition to the expected terminal timeout state.
- Expected: The request transitions to the documented timeout state and the outcome is observable.
- Impact: QA cannot complete timeout acceptance testing.
- Proposed owner: Backend Engineer
- Example workflow: Open → In Progress → Ready for QA → Resolved

## Example Bug 2 — Telemetry validation accepts payload missing match_id
- Component: Backend Services
- Proposed severity / priority: High
- Description: A test payload without the required match identifier is accepted by the simulated validation flow.
- Expected: The payload follows the agreed invalid-payload handling behavior.
- Impact: Data quality and downstream traceability risk.
- Proposed owner: Backend Engineer

## Triage checklist
1. Confirm reproducibility and capture steps / evidence.
2. Identify affected component and linked Story.
3. Assess user, operational and release impact.
4. Agree severity and priority with QA / technical leads.
5. Assign an owner and follow-up.
6. Identify blocked work and affected dependencies.
7. Retest the fix and record verification evidence.
8. Close only when the agreed acceptance condition is met.

**Severity** describes impact. **Priority** describes urgency. They are related but not interchangeable.
