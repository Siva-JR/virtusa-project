# PRD: Motor Insurance Claims Processing Platform (UC-04)

**Version:** 0.1 (draft) · **Date:** 2026-12-07

Related docs: [Problem statement](problem-statement.md) · [Project plan](PLAN.md) · [User stories](USER_STORIES.md)

This PRD restates the problem statement in plain terms and **fills the gaps it leaves open**. Requirements copied from the spec keep their IDs (FR-01 to FR-13, BR-01 to BR-05, AC-01 to AC-09). Anything we added is marked **(added)** and starts after the spec's numbers.

---

## 1. Overview

A general insurer handles car (motor) insurance claims through call centres and paper forms. Registering a claim takes days, surveyors are assigned by hand, and customers often call to ask about status.

We are building a web platform that runs the whole claim online:

1. The customer reports the accident (FNOL, "First Notice of Loss").
2. The system checks the policy.
3. A surveyor inspects the car.
4. A garage sends a repair quote.
5. The insurer decides what to pay.
6. A payment instruction goes to the finance system.

Everyone involved can see where the claim is at any time.

**Key terms**

| Term | Meaning |
| --- | --- |
| FNOL | First Notice of Loss: the first report of an accident |
| Surveyor | The insurer's damage inspector, who says what the damage is really worth |
| Estimate | The garage's itemised repair quote (parts, labour, taxes) |
| Deductible | A fixed amount the customer always pays on every claim |
| Depreciation | A cut to the payout for wear and tear on replaced parts, set by part type and vehicle age |
| Authority limit | The largest amount a given staff member may approve |
| Cashless | The insurer pays the garage directly |
| Reimbursement | The customer pays the garage, and the insurer pays the customer back |

---

## 2. Goals and success metrics

| Goal | Measure | Target |
| --- | --- | --- |
| Fast online reporting | Time from starting FNOL to submitting it | ≤ 10 minutes |
| Digital adoption | Share of claims registered online | ≥ 80% |
| Faster settlement | Average days from registration to settlement | ≤ 7 days (from 15 today) |
| Fewer status calls | Status enquiry calls to the call centre | 50% fewer |
| Automatic coverage check | Claims validated against the policy at registration | Every claim |
| Fair surveyor workload | Claims auto-assigned by location and workload | Tracked on the dashboard |

---

## 3. Users and roles

| Role | What they do in the system |
| --- | --- |
| Policyholder | Reports a claim, uploads evidence, chooses a garage, tracks status, chooses cashless or reimbursement |
| Partner garage | Submits estimates and revisions, records repair progress, uploads the final invoice |
| Surveyor | Inspects the vehicle, submits the survey report with assessed costs and photos |
| Claims handler | Compares estimate and survey, then approves, partially approves or rejects within their limit |
| Claims manager | Approves high-value and fraud-flagged claims, reassigns work, watches dashboards and alerts |
| Administrator | Manages users, garages, surveyor regions, authority limits and rule settings |

---

## 4. Scope

**In scope:** policyholder login and policy lookup; FNOL with photos and police report; coverage check; claim number; surveyor assignment (auto and manual) and survey report; garage estimates and revisions; handler assessment; authority limits; settlement instruction (cashless or reimbursement); notifications and timeline; dashboards.

**Out of scope:** policy issuance and renewal; third-party liability litigation; actually moving money (the finance system does that); AI-based damage assessment.

**Out of scope for version 1 (added):** non-partner garages; claim reopening after closure; multi-currency.

---

## 5. One claim, end to end (reference example)

This example is used throughout the docs and in the test data.

| Step | What happens | Status after |
| --- | --- | --- |
| 1 | On 10 Nov, Ravi's car is hit from behind. Ravi reports it from a phone with 4 photos. | Registered |
| 2 | The policy runs 1 Jan to 31 Dec 2026 and the accident was reported the same day. Claim MC-2026-000123 is created and sent by SMS and email. | Coverage Validated |
| 3 | The location maps to region "Chennai South". Anil (3 open claims) is picked over Meena (5). | Surveyor Assigned |
| 4 | Anil inspects on 11 Nov and assesses 25,000, marking a front headlight as old damage. | Survey Completed |
| 5 | SpeedFix garage quotes 30,000, including the headlight. | Estimate Received → Under Assessment |
| 6 | Handler Kavya (limit 50,000) compares line by line and approves 25,000, rejecting the headlight line. | Partially Approved |
| 7 | Payable = 25,000 − 2,000 deductible − 5,000 depreciation = 18,000. | |
| 8 | SpeedFix repairs the car and uploads the invoice. | Repair In Progress |
| 9 | Instruction "pay SpeedFix 18,000 (cashless)" goes to finance. Ravi pays the garage his share. | Settlement Initiated |
| 10 | Finance confirms payment on 17 Nov, 7 days after the accident. | Closed |

---

## 6. Claim lifecycle

```mermaid
stateDiagram-v2
    state "Registered" as REG
    state "Coverage Validated" as CV
    state "Surveyor Assigned" as SA
    state "Survey Completed" as SC
    state "Estimate Received" as ER
    state "Under Assessment" as UA
    state "Pending Manager Approval" as PMA
    state "Approved" as APP
    state "Partially Approved" as PAPP
    state "Rejected" as REJ
    state "Repair In Progress" as RIP
    state "Settlement Initiated" as SI
    state "Closed" as CL

    [*] --> REG : FNOL passes checks
    REG --> CV : policy and coverage confirmed
    CV --> SA : surveyor assigned
    SA --> SC : survey report submitted
    SC --> ER : garage estimate on file
    ER --> UA : handler starts review
    UA --> APP : approve (within limit)
    UA --> PAPP : partially approve (within limit)
    UA --> REJ : reject with reason
    UA --> PMA : above limit or fraud flag
    UA --> SA : re-inspection requested
    UA --> SC : estimate sent back to garage
    PMA --> APP
    PMA --> PAPP
    PMA --> REJ
    APP --> RIP : repair starts
    PAPP --> RIP : repair starts
    RIP --> UA : supplementary estimate
    RIP --> SI : repair done, invoice accepted
    SI --> CL : finance confirms payment
    REJ --> CL
    CL --> [*]
```

| Status | Meaning | Moved on by |
| --- | --- | --- |
| Registered | FNOL submitted and passed the date checks | System |
| Coverage Validated | Policy, vehicle and cover confirmed with the policy system | System |
| Surveyor Assigned | A surveyor owns the inspection; the 48-hour clock starts | System, or manager by hand |
| Survey Completed | Survey report submitted; waiting for the garage estimate | Surveyor |
| Estimate Received | Both survey and estimate are on file | Garage / system |
| Under Assessment | A handler is reviewing | Handler |
| Pending Manager Approval | Handler's decision exceeds their limit, or the claim has a fraud flag | System |
| Approved / Partially Approved | Amount decided; payable calculated | Handler or manager |
| Rejected | Claim refused, with reason and comment | Handler or manager |
| Repair In Progress | Garage is repairing | Garage |
| Settlement Initiated | Payment instruction sent to finance | System |
| Closed | Payment confirmed, or claim rejected or withdrawn | System |

**Changes from the spec's lifecycle (added):**

- `Pending Manager Approval` is added, because AC-05 requires it.
- The survey and the estimate can arrive in either order. An estimate that arrives first is stored, and the claim moves to `Estimate Received` as soon as the survey is completed.
- A claim can loop back for a revised estimate, a re-inspection or a supplementary estimate (hidden damage found during repair).
- A policyholder can withdraw a claim before a decision; it moves to `Closed` with reason "Withdrawn".
- An FNOL that fails the policy-date or 30-day check is refused with an error. No claim is created.

---

## 7. Functional requirements

| ID | Requirement | Priority | Phase |
| --- | --- | --- | --- |
| FR-01 | Policyholders select an active policy and a vehicle on it when reporting a claim. | Must | 1 |
| FR-02 | The system rejects claims whose incident date is outside the policy period. | Must | 1 |
| FR-03 | Policyholders upload up to 10 photos and supporting documents. | Must | 1 |
| FR-04 | A unique claim number is generated and shared immediately. | Must | 1 |
| FR-05 | The system auto-assigns the surveyor in the incident's region with the lowest open workload. | Must | 2 |
| FR-06 | Surveyors submit a survey report with damaged parts, assessed cost and photos. | Must | 2 |
| FR-07 | Garages submit itemised estimates (parts, labour, taxes). | Must | 3 |
| FR-08 | Claims handlers compare the garage estimate and the survey side by side. | Must | 4 |
| FR-09 | Approval above the handler's authority limit routes to a claims manager. | Must | 4 |
| FR-10 | Deductible and depreciation are applied per policy terms to compute the payable amount. | Must | 4 |
| FR-11 | The system flags fraud indicators (claim within 30 days of policy start; multiple claims in 12 months). | Must | 1 (detect), 4 (enforce) |
| FR-12 | Policyholders and garages see a claim timeline with each stage. | Must | 1 |
| FR-13 | Settlement instructions are generated and sent to the finance system. | Must | 5 |
| FR-14 (added) | Policyholders choose a partner garage, and may change it until the claim is approved. | Must | 3 |
| FR-15 (added) | Garages submit revised and supplementary estimates; every version is kept. | Must | 3 |
| FR-16 (added) | Handlers can send an estimate back to the garage, or ask the surveyor to re-inspect. | Should | 4 |
| FR-17 (added) | Managers can reassign a claim's surveyor (manual override) or handler. | Must | 2 |
| FR-18 (added) | Policyholders choose cashless or reimbursement settlement. | Must | 5 |
| FR-19 (added) | Garages record repair started and repair completed, and upload the final invoice. | Must | 5 |
| FR-20 (added) | SMS and email notifications go out at each key stage (see section 13). | Must | 1 |
| FR-21 (added) | Dashboards show claims by status, ageing, average settlement time and fraud flags. | Must | 6 |
| FR-22 (added) | Administrators manage users, garages, regions, limits, depreciation, rejection reasons and rule settings without redeployment. | Must | 6 |
| FR-23 (added) | Policyholder consent is captured during FNOL and stored with a timestamp. | Must | 1 |
| FR-24 (added) | Every assessment and approval decision is logged with who, when, what and why. | Must | 4 |
| FR-25 (added) | Uploaded files are scanned for malware before they are accepted. | Should | 6 |
| FR-26 (added) | Policyholders see the decision breakdown: approved, deductible, depreciation, payable; or the rejection reason. | Must | 4 |
| FR-27 (added) | Small, clean claims can be auto-approved (see BR-13). | Could | 4 |

---

## 8. Business rules

| ID | Rule |
| --- | --- |
| BR-01 | Claims must be reported within 30 days of the incident. |
| BR-02 | Payable amount = approved amount − deductible − depreciation (per part category). |
| BR-03 | Fraud-flagged claims cannot be auto-approved; they need manager review. |
| BR-04 | The surveyor must submit the report within 48 hours of assignment, or the manager gets a reassignment alert. |
| BR-05 | Rejections need a reason from a predefined list plus a free-text comment. |
| BR-06 (added) | Estimate and survey are compared line by line. The suggested approved amount for each line is the lower of the two figures. |
| BR-07 (added) | Approving a line above the surveyor's figure requires a written reason. |
| BR-08 (added) | A line whose figures differ by no more than the tolerance (default 10%, configurable) shows green; otherwise red. |
| BR-09 (added) | A line only on the garage's estimate is approved at 0 unless the surveyor confirms it. A line only on the survey is not paid until the garage adds it. |
| BR-10 (added) | Payment never exceeds the final invoice. If the invoice is lower than the approved amount, the payable amount is recalculated on the invoice. |
| BR-11 (added) | Any change to the approved amount re-runs the payable calculation and the authority check. |
| BR-12 (added) | The payable amount is never below 0. |
| BR-13 (added) | Auto-approval happens only if: total ≤ the auto-approval threshold (configurable), every line within tolerance, and no fraud flag. Otherwise a handler decides. |
| BR-14 (added) | If surveyors tie on open claims, the one whose last assignment is oldest is picked. |
| BR-15 (added) | The authority check compares the approved amount (before deductible and depreciation) with the decider's limit. |
| BR-16 (added) | Assessment starts only when both the survey report and an estimate are on file, in either order. |
| BR-17 (added) | The incident date cannot be in the future. |
| BR-18 (added) | Duplicate claims (same policy, vehicle and incident date) are blocked, and the existing claim number is shown. |

All numbers in these rules (30 days, 48 hours, 10%, thresholds, limits) live in configuration that admins can change without redeploying.

---

## 9. Payable calculation

```
depreciation = sum over approved part lines of (line amount × rate for its part category and the vehicle's age)
payable      = max(0, approved amount − deductible − depreciation)
```

Labour and tax lines have no depreciation.

**Spec example (AC-04):** 50,000 − 2,000 − 5,000 = **43,000**.

**Ravi's claim:**

| Line | Category | Approved | Depreciation rate | Depreciation |
| --- | --- | --- | --- | --- |
| Rear bumper | Plastic part | 10,000 | 50% | 5,000 |
| Tail light | Glass part | 5,000 | 0% | 0 |
| Boot dent repair | Labour | 6,000 | 0% | 0 |
| Painting | Labour | 4,000 | 0% | 0 |
| Front headlight | Part, not related | 0 | – | 0 |
| **Total** | | **25,000** | | **5,000** |

Payable = 25,000 − 2,000 − 5,000 = **18,000**. Ravi pays the garage 7,000 (deductible plus depreciation), plus 5,000 if he wants the headlight fixed too.

**Sample depreciation table:** test values only, until the business supplies the real table (spec section 12).

| Part category | Rate |
| --- | --- |
| Rubber, plastic, nylon, tyres, batteries, airbags | 50% |
| Fibreglass | 30% |
| Glass | 0% |
| Metal, by vehicle age | 0% under 6 months · 5% under 1 year · 10% under 2 · 15% under 3 · 25% under 4 · 35% under 5 · 40% under 10 · 50% at 10 or more |

---

## 10. Garage estimate vs survey: decision rules

The spec only says the handler compares the two (FR-08). These rules are ours. The principle: **the insurer pays for the real damage, at a fair price, and never more than the repair actually costs.**

| Case | Example | Rule |
| --- | --- | --- |
| Figures match | Bumper: garage 10,000, survey 10,000 | Approve the line |
| Garage higher | Bumper: garage 14,000, survey 10,000 | Suggest 10,000. The handler may send it back to the garage, ask the surveyor to re-check, or approve more with a written reason (BR-07). |
| Garage lower | Tail light: garage 4,000, survey 5,000 | Pay 4,000, the real cost (BR-06) |
| Only on the garage's estimate | Headlight 5,000; survey says old damage | Approve 0 unless the surveyor confirms it (BR-09) |
| Only on the survey | Bracket 2,000 the garage missed | Not paid until the garage adds it in a revision (BR-09) |
| Hidden damage found during repair | Sensor bracket, +3,000 | Supplementary estimate, optional re-inspection, then re-approval. The limit check runs again (BR-11). |
| Final invoice differs | Approved 25,000; invoice 27,000 or 23,000 | Pay on 25,000 or on 23,000, whichever is lower (BR-10) |

**Matching lines:** surveyors and garages pick parts from a shared parts list, so their lines can be matched automatically. Free-text "other" lines are allowed, and the handler matches them by hand.

**Comparison screen:** one row per part, with the garage figure, the surveyor figure, the difference, a colour (BR-08) and the suggested amount. For each line the handler can accept the surveyor's figure, accept the garage's figure, or enter their own.

---

## 11. Fraud indicators

| ID | Indicator | Default (configurable) |
| --- | --- | --- |
| FI-01 | Incident date within N days of the policy start date | 30 days |
| FI-02 | Several claims on the same policy within 12 months | 2 or more, counting this one |

**What a flag does:**

- It is shown in red on the claim, the handler queue and the dashboard.
- It switches off auto-approval.
- It sends the claim to a manager, whatever the amount.
- The manager records an outcome: "cleared" (with comment) or "confirmed" (claim rejected with reason "Suspected fraud").

FI-01 uses the incident date. In AC-06 the claim is registered 15 days after policy start, so the incident (on or before registration) also falls within 30 days, and the flag fires.

---

## 12. Approval and authority limits

- Every handler has an authority limit set by an admin. Managers have a higher limit (default: no limit).
- When a handler approves or partially approves above their limit, or the claim has a fraud flag, the status becomes **Pending Manager Approval** (AC-05). The manager can approve, change the amount or reject.
- Handlers can reject at any amount, since a rejection pays nothing. The reason and comment are still required.
- Limits are checked again whenever the approved amount changes (BR-11).

| Example | Handler limit | Approved amount | Result |
| --- | --- | --- | --- |
| Ravi's claim | 50,000 | 25,000 | Kavya approves directly |
| Large claim | 50,000 | 80,000 | Pending Manager Approval |
| New-policy claim with fraud flag | 50,000 | 8,000 | Pending Manager Approval |

---

## 13. Notifications

| Event | Policyholder | Garage | Surveyor | Handler | Manager |
| --- | --- | --- | --- | --- | --- |
| Claim registered | SMS + email with claim number (within 1 minute) | | | | |
| Surveyor assigned | SMS with surveyor's name | | Email: new assignment | | |
| Survey due soon | | | Reminder | | |
| Survey overdue (48 hours) | | | Reminder | | Alert |
| No surveyor in region / assignment failed | | | | | Alert |
| Garage chosen | | Email: new claim | | | |
| Survey or estimate received | Timeline | | | Queue item | |
| Estimate sent back | | Email with handler's note | | | |
| Re-inspection requested | | | Email | | |
| Pending manager approval | Timeline | | | | Queue item |
| Decision made | SMS + email with amount or reason | Email | | | |
| Repair started / completed | SMS | | | | |
| Settlement initiated | SMS + email | Email (cashless) | | | |
| Claim closed | SMS + email | | | | |

Every status change also appears on the policyholder's timeline (AC-09) and the garage's timeline. Notifications are queued and retried if the gateway is down, so a failed SMS never blocks a claim.

---

## 14. Data access

| Role | Can see | Can do |
| --- | --- | --- |
| Policyholder | Own policies and claims, timeline, decision breakdown | Report claims, upload files, choose garage and settlement type, withdraw before a decision |
| Garage | Only claims assigned to their garage (AC-08): photos, timeline, approved amounts per line after the decision | Submit estimates and revisions, record repair progress, upload invoices |
| Surveyor | Only claims assigned to them | Submit survey reports and re-inspections |
| Claims handler | Claims in their queue | Assess, decide within limit, send back, request re-inspection |
| Claims manager | All claims, dashboards, alerts, audit trail | Approve escalated claims, reassign, clear or confirm fraud flags |
| Administrator | Users and configuration; no claim decisions | Manage users, garages, regions, limits and rules |

Garages do not see the surveyor's figures before the decision, so the survey cannot anchor their quote. Access is enforced on the server for every request, not just hidden in the UI.

---

## 15. Data model

| Entity | Key fields |
| --- | --- |
| User | name, email, phone, role, linked garage or surveyor, active |
| Policyholder | name, contact details, consent records |
| Policy | number, holder, start date, end date, deductible, status |
| Vehicle | registration, make, model, year, linked policy |
| Coverage | policy, cover type (e.g. own damage), limits |
| Region | name, pincodes covered |
| Surveyor | user, region, active, last assigned at |
| Garage | name, address, region, partner status |
| Claim | number, policy, vehicle, status, surveyor, garage, handler, settlement type, flags, timestamps |
| Incident | claim, date and time, location, pincode, description, police report reference |
| ClaimDocument | claim, type (photo, police report, invoice), storage key, scan status, uploaded by |
| SurveyReport | claim, surveyor, submitted at, remarks, lines (part, repair or replace, category, cost, related to accident) |
| Estimate | claim, garage, version, type (initial, revised, supplementary), status |
| EstimateLine | estimate, part, line type (part, labour, tax), part category, quantity, unit price, amount |
| Assessment | claim, decider, decision, approved amount, deductible, depreciation, payable, reason code, comment |
| AuthorityLimit | user or role, maximum amount |
| DepreciationRule | part category, vehicle age band, rate |
| RejectionReason | code, description, active |
| RuleSetting | key (e.g. `reporting.window.days`), value |
| FraudFlag | claim, indicator, detected at, outcome, outcome comment |
| Settlement | claim, type, payee, amount, finance reference, status |
| ClaimEvent | claim, from status, to status, actor, time, note (feeds the timeline) |
| Notification | recipient, channel, template, status, attempts |
| AuditLog | actor, action, entity, before, after, justification, time (insert only) |

---

## 16. Integrations

All four external systems are mocked behind interfaces, so real ones can be plugged in later without changing the core.

| System | Purpose | How we handle it |
| --- | --- | --- |
| Policy Administration System | Check the policy, vehicle and cover | Mock REST service with sample policies (the spec says a mock is assumed) |
| Finance / Payments System | Execute settlement | Mock API that accepts a settlement instruction, returns a reference, and later reports "paid" |
| Notification Gateway | SMS and email | Email captured by Mailhog; SMS written to a log by a mock; retried on failure |
| Geolocation Service | Map the incident location to a surveyor region | Mock lookup: pincode → region; if not found, manager is alerted |

---

## 17. Non-functional requirements

| Category | Requirement | How we meet it |
| --- | --- | --- |
| Performance | FNOL with images < 5 s; dashboards < 3 s | Photos compressed on the phone and uploaded straight to storage; dashboard queries indexed |
| Scalability | 3× normal volume during catastrophes | Stateless Next.js copies behind a load balancer; database locks and version checks keep concurrent edits safe; slow work (notifications, assignment) runs in the background; load test script |
| Availability | 99.9% for FNOL; graceful degradation if assignment fails | FNOL never waits on assignment; failed assignments go to a retry queue |
| Security | Role- and party-based access; encrypted documents; malware scanning | Server-side access filters; encrypted storage; file type and size checks; virus scan |
| Privacy | Data-protection compliance; consent captured | Consent stored with a timestamp; personal data masked in logs |
| Auditability | Every decision logged with justification | Insert-only audit log |
| Usability | Mobile-friendly FNOL; WCAG 2.1 AA | Mobile-first form; accessible components; keyboard and screen-reader checks |
| Maintainability | Rules configurable without redeployment | Rules in database tables, edited through admin screens |
| Observability | Claim stage metrics and job health, with alerts | Metrics per status and per job run; health checks; alert on failed jobs |

---

## 18. Acceptance criteria

| ID | Given | When | Then | Phase |
| --- | --- | --- | --- | --- |
| AC-01 | An incident date outside the policy period | FNOL is submitted | Rejected with "Policy not active on incident date" | 1 |
| AC-02 | A valid FNOL | It is submitted | A claim number is shown, and sent by SMS and email within 1 minute | 1 |
| AC-03 | Two surveyors in the region with 3 and 5 open claims | Auto-assignment runs | The surveyor with 3 claims is assigned | 2 |
| AC-04 | Approved 50,000, deductible 2,000, depreciation 5,000 | Payable is calculated | The result is 43,000 | 4 |
| AC-05 | A claim amount above the handler's authority | The handler approves | Status becomes "Pending Manager Approval" | 4 |
| AC-06 | A claim registered 15 days after policy inception | It is created | A fraud indicator is shown and auto-approval is disabled | 1, 4 |
| AC-07 | A surveyor has not submitted within 48 hours | The check runs | The claims manager receives an alert | 2 |
| AC-08 | A garage user | They log in | They see only claims assigned to their garage | 3 |
| AC-09 | Any stage change | It occurs | It appears on the policyholder timeline | 1 |
| AC-10 (added) | An incident 31 days ago | FNOL is submitted | Rejected with "Claims must be reported within 30 days of the incident" | 1 |
| AC-11 (added) | A garage line of 14,000 and a survey line of 10,000 | The handler opens the comparison | The line is red and the suggested amount is 10,000 | 4 |
| AC-12 (added) | A garage line of 4,000 and a survey line of 5,000 | The handler opens the comparison | The suggested amount is 4,000 | 4 |
| AC-13 (added) | A handler approves a line above the survey figure | They submit without a reason | Blocked with "Reason required" | 4 |
| AC-14 (added) | A rejection with no reason code or no comment | The handler submits | Blocked until both are given | 4 |
| AC-15 (added) | A supplementary estimate takes the approved total from 45,000 to 55,000, with a 50,000 handler limit | The handler approves it | Status becomes "Pending Manager Approval" | 4 |
| AC-16 (added) | Approved 1,500 and deductible 2,000 | Payable is calculated | The result is 0 | 4 |
| AC-17 (added) | Approved 25,000 and a final invoice of 23,000 | Settlement is prepared | Payable is calculated on 23,000 | 5 |
| AC-18 (added) | A claim already exists for the same policy, vehicle and incident date | A second FNOL is submitted | Blocked, and the existing claim number is shown | 1 |
| AC-19 (added) | Garage A's user | They request garage B's claim directly through the API | Access denied | 3 |

---

## 19. Assumptions and edge-case decisions

| # | Situation | Decision |
| --- | --- | --- |
| A-01 | The spec names no tech stack | Next.js + TypeScript, PostgreSQL, pg-boss worker (decided 2026-12-18; see [PLAN.md](PLAN.md#3-tech-stack)) |
| A-02 | FR-01 says "active policy", but BR-01 allows reporting up to 30 days after the incident | A policy that ended within the last 30 days can still be selected; the incident date decides validity |
| A-03 | An FNOL fails the date checks | No claim is created; the error is shown on the form |
| A-04 | Survey and estimate arrive in either order | Both are needed before assessment (BR-16) |
| A-05 | Garage and surveyor figures differ | Rules in section 10 |
| A-06 | "Auto-approval" is mentioned but not defined | Defined in BR-13 (Could priority) |
| A-07 | What the authority limit is checked against | The approved amount before deductions (BR-15) |
| A-08 | Which date the 30-day fraud rule uses | The incident date (section 11) |
| A-09 | What "multiple claims in 12 months" means | 2 or more claims on the policy, counting the new one |
| A-10 | Depreciation tables are not supplied yet | Sample table in section 9 until the business provides one |
| A-11 | No surveyor covers the incident region | The claim waits in Coverage Validated, and the manager is alerted to assign by hand |
| A-12 | A surveyor leaves or is on leave mid-claim | The manager reassigns; the 48-hour clock restarts |
| A-13 | The policyholder wants to switch garages | Allowed until approval; earlier estimates are archived |
| A-14 | Policy has several vehicles | Only vehicles on the selected policy are shown |
| A-15 | Police report "if applicable" | Optional. If the policyholder says a report was filed, the report number or a copy is required. |
| A-16 | Payable comes out negative | It is set to 0 (BR-12) |
| A-17 | Who can reject | Handlers can reject at any amount (no money paid); fraud-flagged claims still go to a manager |
| A-18 | The garage seeing the survey | Hidden until the decision, to avoid anchoring the quote |
| A-19 | Non-partner garages | Out of scope for version 1. Reimbursement means the policyholder pays a partner garage and is paid back. |
| A-20 | Currency | Amounts are whole units of the policy currency |
| A-21 | External systems | All mocked, as the spec allows for the policy service |

---

## 20. Open questions

- What is the deadline, and how big is the team?
- Is a local Docker demo enough, or is a cloud deployment expected?
- Are mocked SMS and email acceptable, or is a real gateway expected?
- Will the business supply real depreciation tables and default authority limits?
- Should non-partner garages be supported for reimbursement claims?
