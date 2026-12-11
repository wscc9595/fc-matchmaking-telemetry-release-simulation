# Acceptance Criteria and Test Coverage

Each Story should have a clear outcome, testable criteria, priority, owner, estimate, dependencies and links to QA scenarios.

## Example event contract (illustrative only)

| Field | Requirement |
|---|---|
| event_name | `match_completed` |
| event_id | Unique event identifier |
| match_id | Identifier for the completed match |
| event_version | Contract version |
| occurred_at | UTC timestamp |
| completion_status | Agreed terminal status |

These are example fields for this simulation, not EA's actual event schema.

## Example test scenarios

| Test ID | Scenario | Expected result |
|---|---|---|
| QA-01 | Valid match-completed payload | Accepted by validation |
| QA-02 | Missing match_id | Rejected / quarantined per agreed design |
| QA-03 | Invalid timestamp | Validation failure is observable |
| QA-04 | Duplicate event_id | Duplicate handling follows approved design |
| QA-05 | Matchmaking request reaches timeout | Expected timeout state is recorded |
| QA-06 | Matchmaking request succeeds | Matched terminal state is recorded |

Link QA Tasks and Bugs to the Story they validate. Use Jira “blocks / is blocked by” links for sequencing constraints.
