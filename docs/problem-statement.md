# UC-04: Motor Insurance Claims Processing Platform

> Original problem statement, copied as given. Do not edit. Our interpretation and decisions live in [PRD.md](PRD.md).

| Attribute | Detail |
| --- | --- |
| Domain | Insurance – General / Property & Casualty |
| Work Type | Full Stack Development |
| Complexity | High |
| Primary Users | Policyholders, Claims Handlers, Surveyors, Partner Garages, Claims Managers |

## 1. Business Context

A general insurer handles motor claims through call centres and paper claim forms. Claim registration takes days, surveyor assignment is manual, and policyholders frequently call to ask about status. The insurer wants a digital claims platform covering First Notice of Loss (FNOL), surveyor assessment, garage estimates, approval, and settlement tracking.

## 2. Objectives

- Allow policyholders to register a claim (FNOL) online within 10 minutes.
- Automatically validate policy coverage at claim registration.
- Assign surveyors based on location and workload.
- Provide end-to-end claim status visibility to policyholders and garages.
- Reduce average claim settlement time from 15 days to 7 days.

## 3. Scope

### In Scope

- Policyholder login and policy lookup
- FNOL: incident details, date/time, location, description, photos, police report (if applicable)
- Policy coverage and validity check
- Claim number generation and acknowledgment
- Surveyor assignment (auto + manual override) and survey report submission
- Partner garage estimate submission and revised estimate handling
- Claims handler assessment: approve, partially approve, reject with reasons
- Approval authority limits by claim amount
- Settlement instruction (cashless to garage / reimbursement to policyholder)
- Notifications and claim timeline
- Dashboards: claims by status, aging, average settlement time, fraud flags

### Out of Scope

- Policy issuance and renewal
- Third-party liability litigation management
- Actual payment execution (handed to finance system)
- Advanced AI-based damage assessment

## 4. Stakeholders & User Roles

| Role | Responsibilities |
| --- | --- |
| Policyholder | Registers claim, uploads evidence, tracks status, chooses garage |
| Partner Garage | Submits repair estimates, invoices, and repair completion |
| Surveyor | Inspects vehicle, submits survey report and assessed loss |
| Claims Handler | Reviews claim, decides approval within authority |
| Claims Manager | Approves high-value claims, reassigns, monitors KPIs |
| Administrator | Manages users, garages, surveyor regions, authority limits |

## 5. Functional Requirements

| ID | Requirement |
| --- | --- |
| FR-01 | Policyholders shall select an active policy and vehicle when reporting a claim. |
| FR-02 | The system shall reject claims where the incident date is outside the policy period. |
| FR-03 | Policyholders shall upload up to 10 photos and supporting documents. |
| FR-04 | A unique claim number shall be generated and shared immediately. |
| FR-05 | The system shall auto-assign a surveyor in the incident's region with the lowest open workload. |
| FR-06 | Surveyors shall submit a survey report with damaged parts, assessed cost, and photos. |
| FR-07 | Garages shall submit itemized estimates (parts, labour, taxes). |
| FR-08 | Claims Handlers shall compare garage estimate vs. survey assessment side by side. |
| FR-09 | Approval above the handler's authority limit shall route to a Claims Manager. |
| FR-10 | Deductible and depreciation shall be applied per policy terms to compute payable amount. |
| FR-11 | The system shall flag potential fraud indicators (claim within 30 days of policy start, multiple claims in 12 months). |
| FR-12 | Policyholders and garages shall see a claim timeline with each stage. |
| FR-13 | Settlement instructions shall be generated and sent to the finance system. |

## 6. Claim Lifecycle

Registered → Coverage Validated → Surveyor Assigned → Survey Completed → Estimate Received → Under Assessment → Approved / Partially Approved / Rejected → Repair In Progress → Settlement Initiated → Closed

## 7. Conceptual Data Entities

Policyholder, Policy, Vehicle, Coverage, Claim, Incident, ClaimDocument, Surveyor, SurveyReport, Garage, Estimate, EstimateLine, Assessment, AuthorityLimit, Settlement, FraudFlag, Notification, AuditLog.

## 8. Business Rules

- **BR-01:** Claims must be reported within 30 days of the incident.
- **BR-02:** Payable amount = Approved amount − Deductible − Depreciation (per part category).
- **BR-03:** Claims flagged for fraud cannot be auto-approved; they require manager review.
- **BR-04:** Surveyor must submit report within 48 hours of assignment, else reassignment alert.
- **BR-05:** Rejected claims must include a reason from a predefined list plus free-text comments.

## 9. Integration Points

| System | Purpose |
| --- | --- |
| Policy Administration System | Validate policy and coverage details |
| Finance / Payments System | Execute settlement |
| Notification Gateway | SMS/email updates |
| Geolocation Service | Map incident location to surveyor region |

## 10. Acceptance Criteria

| ID | Criteria |
| --- | --- |
| AC-01 | Given an incident date outside the policy period, when FNOL is submitted, then the system rejects it with "Policy not active on incident date". |
| AC-02 | Given a valid FNOL, when submitted, then a claim number is displayed and sent via SMS/email within 1 minute. |
| AC-03 | Given two surveyors in the region with 3 and 5 open claims, when auto-assignment runs, then the surveyor with 3 claims is assigned. |
| AC-04 | Given approved amount 50,000, deductible 2,000, and depreciation 5,000, when payable is calculated, then the result is 43,000. |
| AC-05 | Given a claim amount above the handler's authority, when the handler approves, then status becomes "Pending Manager Approval". |
| AC-06 | Given a claim registered 15 days after policy inception, when created, then a fraud indicator is shown and auto-approval is disabled. |
| AC-07 | Given a surveyor has not submitted within 48 hours, when the check runs, then the Claims Manager receives an alert. |
| AC-08 | Given a garage user, when they log in, then they see only claims assigned to their garage. |
| AC-09 | Given any stage change, when it occurs, then it appears on the policyholder timeline. |

## 11. Core Non-Functional Requirements

| Category | Requirement |
| --- | --- |
| Performance | FNOL submission (with images) completes < 5 s on standard broadband; dashboards < 3 s. |
| Scalability | Handle 3× normal claim volumes during natural catastrophe events. |
| Availability | 99.9% for FNOL; graceful degradation if surveyor assignment service is unavailable (queue for retry). |
| Security | Role- and party-based data access (garage sees only its claims); encrypted document storage; secure file upload with malware scanning. |
| Privacy | Personal data handled per applicable data-protection regulations; consent captured. |
| Auditability | All assessment and approval decisions logged with justification. |
| Usability | Mobile-friendly FNOL flow usable at accident site; WCAG 2.1 AA. |
| Maintainability | Business rules (deductibles, depreciation, limits) configurable without redeployment. |
| Observability | Claim stage metrics and job health monitored with alerting. |

## 12. Assumptions & Constraints

- Policy data will be provided via a mock policy service.
- Depreciation tables will be supplied by the business.

## 13. Deliverables

- Policyholder, garage, surveyor, and internal claims portals
- Back-end services, rules configuration, scheduled jobs
- Test suites and test data
- Design and user documentation

## 14. Success Metrics

- 80% of claims registered digitally
- Average settlement time ≤ 7 days
- 50% reduction in status enquiry calls
