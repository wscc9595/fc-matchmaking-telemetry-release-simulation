# Risk Register

Qualitative ratings below are illustrative.

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| R-01 | Event contract changes after implementation starts | Medium | High | Review contract before dependent work begins | Backend Lead |
| R-02 | QA environment unavailable / unstable | Medium | High | Confirm readiness early; prepare test data and fallback window | QA Lead |
| R-03 | Monitoring work scheduled after validation | Medium | Medium | Link monitoring to validation output; review dependency | Cloud Lead |
| R-04 | Sprint 2 scope exceeds capacity | High | High | Reprioritize; defer work or confirm capacity change | Delivery Coordinator / PO |
| R-05 | High-severity defect found late in regression | Medium | High | Run risk-based tests early; reserve retest time | QA Lead |
| R-06 | Acceptance criteria remain ambiguous | Medium | Medium | Refine Stories with examples and stakeholder clarification | Product Owner |

## Escalation triggers
- Critical dependency has no owner or resolution path.
- A blocker threatens the Sprint Goal.
- A release-critical defect has no mitigation.
- Scope exceeds confirmed capacity without an approved trade-off.
- An external decision is needed to avoid schedule impact.

Review the register during sprint planning, weekly dependency review and release readiness. Update status, owner, mitigation and residual risk.
