# Cross-Team Dependency Map

```mermaid
flowchart TD
    PO[Product Owner confirms requirements]
    CONTRACT[Backend: approve telemetry contract]
    MATCH[Backend: define matchmaking states]
    QA_PLAN[QA: prepare integrated test plan]
    EVENT[Backend: emit match-completed event]
    VALIDATE[Backend: validate telemetry payload]
    CLOUD[Cloud: define ingestion monitoring]
    QA[QA: integration and regression tests]
    RELEASE[Delivery: release readiness review]

    PO --> CONTRACT
    PO --> MATCH
    CONTRACT --> QA_PLAN
    MATCH --> QA_PLAN
    CONTRACT --> EVENT
    CONTRACT --> VALIDATE
    VALIDATE --> CLOUD
    EVENT --> QA
    MATCH --> QA
    CLOUD --> QA
    QA --> RELEASE
```

## Dependency register

| ID | Upstream | Downstream | Dependency | Coordinating owner |
|---|---|---|---|---|
| DEP-01 | Product decisions | FMT-102 | Queue / timeout behavior needs clarification | Product Owner |
| DEP-02 | FMT-201 | FMT-202 | Event implementation needs approved contract | Backend Lead |
| DEP-03 | FMT-201 | FMT-203 | Validation rules need agreed fields and types | Backend Lead |
| DEP-04 | FMT-203 | FMT-204 | Monitoring indicators depend on validation outputs | Cloud Lead |
| DEP-05 | FMT-101 / 102 | FMT-301 | QA plan needs defined states and behavior | QA Lead |
| DEP-06 | FMT-202 / 203 / 204 | FMT-302 | Release review needs implementation and QA evidence | Delivery Coordinator |

Record dependencies as Jira “blocks / is blocked by” links, assign an owner and target date, and review them during planning and weekly risk reviews. Update this diagram to match the actual Jira issue links.
