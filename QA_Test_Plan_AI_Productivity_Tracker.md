# Test Plan – AI Productivity Tracker System

## 1) Purpose

- Define QA strategy, scope, and deliverables for the AI Productivity Tracker backend system.
- Ensure functional, integration, API, data, security, and reporting quality before release.
- Provide execution and defect management standards for QA, Dev, PM, and business stakeholders.

## 2) Project Overview

AI Productivity Tracker is a backend system to capture AI tool usage per task, calculate productivity gain (`Estimated Hours - Actual Hours`), route submissions for approval/rejection, maintain approval logs, and generate monthly productivity reports by employee/team/department/project.

## 3) Technologies Used

> Update these once the engineering stack is confirmed.

- Development: TBD (backend framework, DB, scheduler, mail service)
- API Testing: Postman / REST Assured
- Test Management: Azure DevOps or JIRA + Test Management plugin
- Defect Tracking: Azure DevOps or JIRA
- Automation: Playwright/Cypress (if UI), REST Assured/Pytest (API)
- Performance: JMeter / k6
- Security: OWASP ZAP + dependency scanning
- Reporting Validation: Excel/PDF parser tools + SQL checks

## 4) Scope

### In Scope Modules

1. **Employee Task Management**
   - Task add/edit/revoke/draft/submit/cancel
   - Fields: title, category, estimated hours, actual hours, tool used
   - Productivity auto-calculation
   - Task history (daily/weekly/monthly), filters
   - Daily reminder for task logging
   - Rejection email notification

2. **User Authentication & Role Management**
   - Role-based access: Employee, Manager, HR

3. **Manager Review & Monitoring**
   - View submitted tasks (project-based)
   - Approve/reject with reason
   - Manager task submission for own tasks
   - Team task records, history, filters

4. **HR Control & Configuration**
   - Employee creation and mapping (dept/project/manager)
   - Project assignment
   - Manage AI tools list
   - Set productivity thresholds
   - Configure reminder timings
   - Productivity views, logs, monthly performance reporting
   - Export reports (Excel/PDF)

5. **Reporting & Analytics**
   - Monthly auto-generated reports
   - Manual report generation
   - Project/department/employee analytics
   - AI tool and category usage insights

### Out of Scope (for this plan)

- Mobile application
- Registration/Forgot Password/Login feature implementation
- Integration with external task management tools
- Audit/log analytics

## 5) Assumptions & Constraints

### Assumptions

- Stable QA/UAT environments and required credentials are available.
- Role-based accounts (Employee/Manager/HR) are provisioned before execution.
- Email service and scheduler are available for reminder/rejection notification testing.
- Monthly report jobs can be triggered on demand in non-prod for validation.

### Constraints

- Unknown final technology stack may affect automation tool selection.
- Limited non-prod production-like data may reduce analytics test realism.
- Time-based workflows (daily reminders/month-end reports) require controlled clocks or manual trigger endpoints.

## 6) Test Strategy and Testing Approach

### Test Types in This Project

- **Requirements Testing**: Verify each scope item maps to test scenarios and acceptance criteria.
- **Functional Testing**: Validate end-to-end business flows for all modules.
- **API Testing**: Validate endpoints, request/response schema, auth, idempotency, and error handling.
- **Integration Testing**: Validate module interactions (task lifecycle ↔ approvals ↔ reporting ↔ notifications).
- **Database Testing**: Validate persistence, history accuracy, role mapping, and report aggregation correctness.
- **Security Testing**: Validate RBAC enforcement, unauthorized access prevention, and secure data exposure.
- **Performance Testing**: Validate response time and throughput for task CRUD, filters, approval, and report generation.
- **Regression Testing**: Re-run critical suites after each release.
- **Smoke/Sanity Testing**: Build verification and focused checks after fixes.
- **UAT Support**: Business scenario validation and sign-off support.

### Execution Approach

- Risk-based prioritization: approval workflow, productivity calculation, report correctness, RBAC.
- Shift-left API and DB validation before full workflow execution.
- Maintain traceability matrix: requirement → scenario → test case → defect.
- Daily QA status with blockers, defect trend, and retest outcomes.

## 7) Validation Phase Deliverables

- Approved Test Plan
- Requirement Traceability Matrix (RTM)
- Test Scenarios and Test Cases
- Test Execution Report (cycle-wise)
- Defect Report and Metrics Dashboard
- Test Summary & QA Sign-off Recommendation

## 8) Testing Environment Configuration

- Environment: QA, Staging/UAT
- OS: macOS/Windows for test execution clients
- API Tools: Postman/Newman, REST client
- DB Access: Read-only QA SQL access for validation
- Scheduler Access: Ability to trigger reminder/report jobs in QA
- Email Validation: Test inboxes for rejection/reminder messages
- Export Validation: Excel/PDF generated files downloadable from QA/UAT

## 9) Raising a Defect / Logging a Ticket

Use Azure DevOps/JIRA with minimum fields:

- Summary/Title
- Module + Submodule
- Environment + Build version
- Steps to reproduce
- Expected vs Actual
- Severity + Priority
- Evidence (logs/screenshots/payload/response)
- Assignee
- RCA/Resolution notes (when available)

**Naming Convention**
`USID_Module_Submodule_DefectSummary`

## 10) Testing Phase Entry / Exit Criteria

### Entry Criteria

- Build deployed and smoke passed.
- Test data ready (employees, managers, HR mappings, projects, tools).
- API documentation and access tokens available.
- Scheduler/email/export services enabled in QA.
- Test cases reviewed and baselined.

### Exit Criteria

- 100% execution for planned critical and high-priority tests.
- No open Critical defects; acceptable Major defect count agreed by stakeholders.
- Productivity formula and reporting totals validated against DB/source records.
- Regression suite passed for impacted modules.
- QA summary shared and sign-off decision recorded.

## 11) QA Team Responsibilities

- Test planning, estimation, and test design
- Test data preparation and environment readiness checks
- Functional/API/DB/security/performance coordination
- Defect lifecycle management and retesting
- Daily/weekly status reporting and test closure documentation

## 12) Risks & Contingencies

| Risk                                        | Impact                          | Contingency                                                                  |
| ------------------------------------------- | ------------------------------- | ---------------------------------------------------------------------------- |
| Reminder/report scheduler unavailable in QA | Time-based features untestable  | Add manual trigger endpoint and mock schedule runs                           |
| Incorrect role mapping data                 | Approval flow blocked           | Maintain role-seeded baseline dataset and refresh scripts                    |
| Email service instability                   | Notification validation blocked | Use fallback mail sandbox + API event logs                                   |
| Large report generation delay               | Missed SLA/performance risk     | Baseline report generation SLA and run load test with production-like volume |
| Frequent requirement changes                | Rework and delayed cycle        | Enforce change control + update RTM and impact-based regression              |

## 13) Approvals

| Date | Name            | Role        | Status  |
| ---- | --------------- | ----------- | ------- |
| TBD  | Project Manager | PM          | Pending |
| TBD  | Tech Lead       | Engineering | Pending |
| TBD  | QA Lead         | QA          | Pending |

---

# Module-Level Test Scenarios (Starter Set)

## A. Employee Task Management

1. Create task as draft with all mandatory fields.
2. Submit task; verify status transitions (`Draft -> Submitted`).
3. Edit task allowed in Draft; blocked post-approval.
4. Revoke submitted task before manager action (if allowed by business rules).
5. Verify productivity formula for positive, zero, and negative outcomes.
6. Verify history and filters (daily/weekly/monthly, project/domain/tool).
7. Verify cancel action does not persist unintended data.

## B. Role & Access

8. Employee cannot access manager/HR endpoints.
9. Manager can review only project/team tasks in scope.
10. HR can manage users/projects/tools/configurations.
11. Token/session without proper role returns authorization error.

## C. Manager Review

12. Approve submitted task; reason optional/mandatory per rule.
13. Reject submitted task with mandatory reason.
14. Rejection triggers employee email notification.
15. Manager can create and submit own task without role conflict.

## D. HR Control

16. Add employee with dept/project/manager mapping.
17. Change project assignment and verify downstream visibility.
18. Configure reminder timing; validate scheduler behavior.
19. Set productivity threshold rules and verify flagging/indicators.
20. Validate approve/reject logs are immutable/auditable.

## E. Reporting & Analytics

21. Monthly auto-generated report correctness (employee/team/department).
22. Manual report generation by date/project/department filters.
23. AI tool usage insight totals match source task records.
24. Excel/PDF export file format and data consistency.
25. Department/project/employee drilldowns are consistent.

## F. Data & Integration

26. Task update should maintain history integrity (no accidental overwrite).
27. Approval/rejection updates reflected in reporting aggregates.
28. Deleted/revoked/cancelled tasks excluded/included per business rules.
29. Duplicate submissions prevented or handled idempotently.

## G. Non-Functional

30. API response-time baseline for key endpoints under expected load.
31. Concurrent submissions/approvals do not create inconsistent states.
32. Security checks for unauthorized direct object access and privilege escalation.

---

# Suggested Execution Sequence (First 2 Weeks)

- **Week 1**: Smoke + API contract + role access + core task lifecycle.
- **Week 2**: Approval workflow + notifications + HR configuration + reporting validation.
- Run daily mini-regression on critical paths and full regression before release cut.
