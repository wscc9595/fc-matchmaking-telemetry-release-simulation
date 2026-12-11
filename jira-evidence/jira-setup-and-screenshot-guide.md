# Jira Setup and Screenshot Guide

Jira's interface and available reports vary by plan and product version.

## 1. Create the project
- Name: FC Matchmaking & Telemetry
- Key: FMT if available; otherwise use Jira's generated key and update this repository.
- Template: Scrum
- Components: Backend Services, Cloud Infrastructure, QA
- Labels: matchmaking, telemetry, release-simulation

## 2. Create Epics and issues
Create the two Epics from `requirements/epics-and-user-stories.md`. Add Stories, Tasks and acceptance criteria. Add priority, component, estimates and role-based assignees where supported. Do not invent real employees or imply they are EA staff.

## 3. Configure workflow
Suggested columns: To Do → In Progress → Code Review → QA / Validation → Done. If using a default workflow, document the actual columns instead.

## 4. Create sprints
Use the Sprint 1 and Sprint 2 plans. Before starting Sprint 2, resolve the proposed 20-point scope versus 18-point illustrative capacity conflict. Record the trade-off.

## 5. Add example Bugs
Use the fictional examples in `delivery-management/issue-triage.md`. Link each Bug to the Story it affects.

## 6. Capture genuine screenshots

| Filename | Jira view | What it demonstrates |
|---|---|---|
| 01-project-backlog.png | Backlog with Epics and Stories | Backlog structure and prioritization |
| 02-sprint-planning.png | Sprint planning / sprint scope | Sprint Goal and selected work |
| 03-active-sprint-board.png | Board with different statuses | Workflow and task tracking |
| 04-issue-detail.png | Story with acceptance criteria, estimate and links | Requirements hygiene |
| 05-dependency-links.png | Issue links / dependency view | Cross-team dependencies |
| 06-burndown-chart.png | Sprint burndown | Progress visibility |
| 07-sprint-report.png | Sprint report | Planned versus completed work |
| 08-bug-triage.png | Bug issue | Issue triage |
| 09-executive-dashboard.png | Dashboard / report summary | Stakeholder reporting |

Not every Jira plan offers every report or dependency visualization. If unavailable, create a clearly labelled manual diagram or report rather than implying it came from Jira.

## Screenshot standards
- Capture screenshots directly from your own Jira project.
- Use fictional scenario data.
- Ensure issue keys match the repository.
- Crop / redact email addresses, private workspace details and notifications.
- Do not fabricate Jira UI or alter metrics to imply real execution.
- Label all evidence as a simulation.
