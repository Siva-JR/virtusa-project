# User Stories: Motor Claims Platform (UC-04)

**Version:** 0.1 (draft) · **Date:** 2026-12-07

Related docs: [Problem statement](problem-statement.md) · [Project plan](PLAN.md) · [PRD](PRD.md)

Each story says **who** needs something, **what** they need and **why**. Its acceptance criteria say how we know it works. Requirement IDs (FR, BR, AC, A) point to the [PRD](PRD.md).

**Priority**

- **Must:** required by the spec or the demo.
- **Should:** important, but the system still works without it.
- **Could:** nice to have if time allows.

**Phase** refers to the build phases in the [project plan](PLAN.md#4-build-phases).

| Role | Prefix | Stories |
| --- | --- | --- |
| Policyholder | PH | 14 |
| Partner garage | GR | 8 |
| Surveyor | SV | 5 |
| Claims handler | CH | 11 |
| Claims manager | CM | 9 |
| Administrator | AD | 7 |
| System (automatic behaviour) | SYS | 10 |

---

## Policyholder

### PH-01 · See my policies
**As a** policyholder, **I want** to log in and see my policies and the vehicles on them, **so that** I can report a claim against the right one.

- Given I have two policies, when I log in, then I see both with policy number, period and vehicles.
- Given a policy ended 10 days ago, when I start a claim, then I can still select it, because the incident date decides validity (A-02).
- Given I am logged in, when I try to open someone else's policy, then access is denied.

`Priority: Must · Phase: 1 · Links: FR-01, A-02`

### PH-02 · Choose the policy and vehicle
**As a** policyholder, **I want** to pick the policy and the car that was damaged, **so that** the claim is linked to the right cover.

- Given a policy covering two cars, when I select it, then only those two cars are offered (A-14).
- Given I have not chosen a car, when I press Next, then I am asked to choose one.

`Priority: Must · Phase: 1 · Links: FR-01`

### PH-03 · Describe the accident
**As a** policyholder, **I want** to enter when, where and how the accident happened, **so that** the insurer understands the claim.

- The form asks for: date and time, location (phone GPS, map pin or address with pincode), description, and whether a police report was filed.
- Given an incident date outside the policy period, when I submit, then I see "Policy not active on incident date" (AC-01).
- Given an incident more than 30 days ago, when I submit, then I see "Claims must be reported within 30 days of the incident" (AC-10).
- Given a date in the future, when I enter it, then it is refused (BR-17).
- Given I answer "yes, a police report was filed", when I continue, then the report number or a copy is required (A-15).

`Priority: Must · Phase: 1 · Links: FR-02, BR-01, BR-17, AC-01, AC-10`

### PH-04 · Upload photos and documents
**As a** policyholder, **I want** to upload photos of the damage and supporting documents, **so that** the insurer has evidence without a visit.

- Given I have uploaded 10 files, when I try to add an 11th, then I am told the limit is 10.
- Photos are compressed on the phone before upload, and upload progress is shown.
- Given a file of an unsupported type, or one that fails the virus scan, when I upload it, then it is rejected with a clear message.

`Priority: Must · Phase: 1 (virus scan in 6) · Links: FR-03, FR-25`

### PH-05 · Give consent
**As a** policyholder, **I want** to be told how my data is used and give consent, **so that** my personal data is handled lawfully.

- Given I have not ticked the consent box, when I try to submit, then I cannot.
- When I give consent, then the time and the version of the consent wording are stored.

`Priority: Must · Phase: 1 · Links: FR-23`

### PH-06 · Get a claim number straight away
**As a** policyholder, **I want** a claim number the moment I submit, **so that** I know my claim is registered.

- Given a valid FNOL, when I submit, then a claim number (e.g. MC-2026-000123) is shown, and sent by SMS and email within 1 minute (AC-02).
- Given a claim already exists for the same policy, car and incident date, when I submit, then I am blocked and shown the existing claim number (AC-18).
- Given the SMS service is down, when I submit, then my claim is still created and the SMS is retried.

`Priority: Must · Phase: 1 · Links: FR-04, FR-20, BR-18, AC-02, AC-18`

### PH-07 · Report from my phone at the roadside
**As a** policyholder, **I want** the claim form to work well on my phone, **so that** I can report while I am still at the scene.

- The form works on a 360 px wide phone screen, one group of questions per step.
- In testing, the full flow takes under 10 minutes.
- The form meets WCAG 2.1 AA: keyboard and screen-reader friendly, readable contrast, labelled fields.

`Priority: Must · Phase: 1 · Links: NFR usability, Goal "FNOL ≤ 10 minutes"`

### PH-08 · Save and finish later
**As a** policyholder, **I want** my half-filled claim saved, **so that** I can finish it later if I am interrupted.

- Given I leave the form midway, when I return, then I can resume from my home page.
- Drafts that are never submitted expire after a configurable period.

`Priority: Could · Phase: 1`

### PH-09 · Track my claim on a timeline
**As a** policyholder, **I want** to see every step of my claim, **so that** I don't need to call the insurer.

- Given any status change, when it happens, then it appears on my timeline with date, time and a plain-language description (AC-09).
- The timeline highlights the current step and what happens next.

`Priority: Must · Phase: 1 · Links: FR-12, AC-09`

### PH-10 · Get SMS and email updates
**As a** policyholder, **I want** to be messaged at key steps, **so that** I know about progress without logging in.

- I receive messages for the events listed in PRD section 13: registration, surveyor assigned, decision, repair, settlement and closure.

`Priority: Must · Phase: 1 onward · Links: FR-20`

### PH-11 · Choose a garage
**As a** policyholder, **I want** to choose a partner garage, **so that** my car is repaired where I prefer.

- I see partner garages, nearest first.
- Given my claim is not yet approved, when I change garage, then the old garage loses access and its estimate is archived (A-13).
- When I choose a garage, then the garage is notified.

`Priority: Must · Phase: 3 · Links: FR-14, A-13`

### PH-12 · See the decision and the money breakdown
**As a** policyholder, **I want** to see what was approved and why, **so that** I understand what the insurer pays and what I pay.

- Given an approval, I see the approved amount, deductible, depreciation, the payable amount, and what I owe the garage.
- Given a partial approval, I see which items were not covered and why.
- Given a rejection, I see the reason and the handler's comment.

`Priority: Must · Phase: 4 · Links: FR-26, BR-02`

### PH-13 · Choose cashless or reimbursement
**As a** policyholder, **I want** to choose how the claim is paid, **so that** I either pay only my share at the garage or get repaid.

- Cashless is the default: the insurer pays the garage, and I pay my share there.
- Given I choose reimbursement, when the repair is done, then I upload the paid invoice and proof of payment, and give my bank details (stored encrypted).

`Priority: Must · Phase: 5 · Links: FR-18`

### PH-14 · Withdraw my claim
**As a** policyholder, **I want** to withdraw a claim before a decision is made, **so that** I can cancel it if I change my mind.

- Given no decision yet, when I withdraw, then the claim moves to Closed with reason "Withdrawn", and the surveyor and garage are notified.
- Given a decision has been made, then the withdraw option is not shown.

`Priority: Could · Phase: 4`

---

## Partner garage

### GR-01 · See only my garage's claims
**As a** garage user, **I want** to see only the claims assigned to my garage, **so that** other customers' data stays private.

- Given I log in, when my claim list loads, then it shows only claims assigned to my garage (AC-08).
- Given I request another garage's claim directly through the API, then access is denied (AC-19).
- The list shows status, car, date and what is waiting on me.

`Priority: Must · Phase: 3 · Links: AC-08, AC-19`

### GR-02 · View claim details
**As a** garage user, **I want** to see the accident details and photos, **so that** I can prepare a quote.

- I see incident details, photos and vehicle details.
- I do not see the surveyor's figures before the decision (A-18). After the decision, I see the approved amount per line.
- I see the claim timeline (FR-12).

`Priority: Must · Phase: 3 · Links: FR-12, A-18`

### GR-03 · Submit an itemised estimate
**As a** garage user, **I want** to submit a line-by-line repair quote, **so that** the insurer can assess it.

- Each line has: a part from the shared parts list (or "other"), line type (part, labour or tax), part category, quantity and unit price. Totals are calculated for me.
- An estimate with no lines cannot be submitted.
- When I submit, the handler is notified. If the survey is already done, the claim moves to Estimate Received.

`Priority: Must · Phase: 3 · Links: FR-07, BR-16`

### GR-04 · Revise my estimate
**As a** garage user, **I want** to send a revised quote, **so that** I can correct it or answer the handler's feedback.

- A revision creates a new version; earlier versions stay visible.
- Given the handler sent my estimate back, I see their note before revising.

`Priority: Must · Phase: 3 · Links: FR-15, FR-16`

### GR-05 · Add a supplementary estimate during repair
**As a** garage user, **I want** to report extra damage found during the repair, **so that** I get approval for the additional work.

- Given the claim is in Repair In Progress, I can submit a supplementary estimate with a reason and photos.
- The extra amount goes to the handler for approval; the limit check runs again (BR-11, AC-15).

`Priority: Should · Phase: 5 · Links: FR-15, BR-11, AC-15`

### GR-06 · Record repair progress
**As a** garage user, **I want** to mark the repair started and finished, **so that** the customer and insurer know where it stands.

- When I mark it started, the status becomes Repair In Progress and the policyholder is notified.
- When I mark it finished, the policyholder is notified and I am asked for the final invoice.

`Priority: Must · Phase: 5 · Links: FR-19`

### GR-07 · Upload the final invoice
**As a** garage user, **I want** to upload the final invoice, **so that** payment can be arranged.

- Given the invoice is higher than the approved amount, I am warned that only the approved amount will be paid (BR-10).
- Given the invoice is lower, the payable amount is recalculated on the invoice (AC-17).

`Priority: Must · Phase: 5 · Links: FR-19, BR-10, AC-17`

### GR-08 · Track payment on cashless claims
**As a** garage user, **I want** to see when my payment is on its way, **so that** I can release the car and close my books.

- I see Settlement Initiated with the finance reference, then Closed once finance confirms payment.

`Priority: Must · Phase: 5 · Links: FR-13`

---

## Surveyor

### SV-01 · See my assignments and deadlines
**As a** surveyor, **I want** a list of my assigned claims with time left, **so that** I can plan inspections and meet the 48-hour deadline.

- I see only claims assigned to me, sorted by time left; overdue claims are in red.
- Each claim shows its location and the policyholder's contact number.

`Priority: Must · Phase: 2 · Links: BR-04`

### SV-02 · View claim details
**As a** surveyor, **I want** to see the accident details, photos and vehicle, **so that** I arrive prepared.

- I see incident details, uploaded photos, vehicle and policy summary.

`Priority: Must · Phase: 2`

### SV-03 · Submit a survey report
**As a** surveyor, **I want** to record each damaged part and its fair cost, **so that** the handler has an independent assessment.

- Each line has: a part from the shared parts list, repair or replace, part category and assessed cost. Totals are calculated.
- I can mark a part "not related to this accident", with a comment.
- I attach my own inspection photos.
- When I submit, the claim moves to Survey Completed and the handler is notified.

`Priority: Must · Phase: 2 · Links: FR-06`

### SV-04 · Get a reminder before the deadline
**As a** surveyor, **I want** a reminder before my 48 hours run out, **so that** I don't miss the deadline.

- A reminder is sent at a configurable time before the deadline.

`Priority: Should · Phase: 2 · Links: BR-04`

### SV-05 · Do a re-inspection
**As a** surveyor, **I want** to see why a re-inspection was requested, **so that** I check exactly what the handler needs.

- The claim reappears in my list with the handler's note and a new 48-hour deadline.
- My updated report is saved as a new version; the original stays visible.

`Priority: Should · Phase: 4 · Links: FR-16`

---

## Claims handler

### CH-01 · Work from a queue
**As a** claims handler, **I want** a list of claims waiting for me, **so that** I work on the oldest and most urgent first.

- I see claims in Under Assessment assigned to me, oldest first.
- Each row shows the claim amount, its age and any fraud flag.

`Priority: Must · Phase: 4`

### CH-02 · See the whole claim in one place
**As a** claims handler, **I want** every detail of a claim on one screen, **so that** I can decide without searching.

- I see incident details, documents, the survey report, all estimate versions, the timeline, fraud flags and the policy's deductible.

`Priority: Must · Phase: 4`

### CH-03 · Compare the estimate and the survey side by side
**As a** claims handler, **I want** the garage's and surveyor's figures side by side, line by line, **so that** I spot differences at once.

- Each row shows: part, garage figure, surveyor figure, difference, colour (green within tolerance, red beyond) and suggested amount (the lower figure).
- A garage line of 14,000 against a survey line of 10,000 shows red, with 10,000 suggested (AC-11).
- A garage line of 4,000 against a survey line of 5,000 suggests 4,000 (AC-12).
- Lines found on only one side are shown with the other side blank (BR-09). Unmatched "other" lines can be matched by hand.

`Priority: Must · Phase: 4 · Links: FR-08, BR-06, BR-08, BR-09, AC-11, AC-12`

### CH-04 · Approve or partially approve
**As a** claims handler, **I want** to set the approved amount per line, **so that** we pay a fair amount.

- For each line I can accept the surveyor's figure, accept the garage's figure, or enter my own.
- Given I approve a line above the surveyor's figure, when I submit without a reason, then I am blocked with "Reason required" (AC-13).
- Given my approved total is less than the estimate total, then the status becomes Partially Approved.
- Every decision is saved to the audit log with my justification.

`Priority: Must · Phase: 4 · Links: FR-10, FR-24, BR-07, AC-13`

### CH-05 · Reject a claim
**As a** claims handler, **I want** to reject a claim with a clear reason, **so that** the customer understands why.

- I must choose a reason from the predefined list and write a comment; I am blocked until both are given (AC-14).
- The policyholder is notified with the reason.

`Priority: Must · Phase: 4 · Links: BR-05, AC-14`

### CH-06 · See the payable calculation before I confirm
**As a** claims handler, **I want** to see how the payable amount is worked out, **so that** I can check it before confirming.

- I see the approved amount, deductible, depreciation per line and the payable amount.
- 50,000 approved with 2,000 deductible and 5,000 depreciation gives 43,000 (AC-04).
- The payable amount is never below 0 (AC-16).

`Priority: Must · Phase: 4 · Links: FR-10, BR-02, BR-12, AC-04, AC-16`

### CH-07 · Send over-limit approvals to a manager automatically
**As a** claims handler, **I want** approvals above my limit routed to a manager, **so that** I never exceed my authority by mistake.

- Given the approved amount is above my limit, when I approve, then my decision is saved as a recommendation and the status becomes Pending Manager Approval (AC-05).
- Given a supplementary estimate pushes the total above my limit, the same happens (AC-15).
- I am told why the claim was escalated.

`Priority: Must · Phase: 4 · Links: FR-09, BR-15, AC-05, AC-15`

### CH-08 · Handle fraud-flagged claims
**As a** claims handler, **I want** fraud warnings shown clearly, **so that** suspicious claims get extra review.

- The flag and its reason (e.g. "Incident 15 days after policy start") are shown at the top of the claim.
- Given a fraud flag, when I approve, then the claim goes to a manager regardless of amount, and auto-approval never applies (AC-06).

`Priority: Must · Phase: 4 · Links: FR-11, BR-03, AC-06`

### CH-09 · Send an estimate back to the garage
**As a** claims handler, **I want** to ask the garage to revise its quote, **so that** we agree a fair price before deciding.

- I write a note; the claim returns to Survey Completed (waiting for the estimate), and the garage is notified.

`Priority: Should · Phase: 4 · Links: FR-16`

### CH-10 · Ask for a re-inspection
**As a** claims handler, **I want** to ask the surveyor to look again, **so that** disputed items are checked.

- I write a note; the claim returns to Surveyor Assigned with a new 48-hour deadline, and the surveyor is notified.

`Priority: Should · Phase: 4 · Links: FR-16`

### CH-11 · Add internal notes
**As a** claims handler, **I want** to leave notes on a claim, **so that** colleagues understand my reasoning.

- Notes are visible to insurer staff only, never to the policyholder or the garage.

`Priority: Could · Phase: 4`

---

## Claims manager

### CM-01 · Work from an approval queue
**As a** claims manager, **I want** a list of claims waiting for my approval, **so that** escalations don't stall.

- I see claims in Pending Manager Approval, with the handler's recommendation and the reason for escalation (over limit or fraud flag).

`Priority: Must · Phase: 4 · Links: FR-09, BR-03`

### CM-02 · Decide on escalated claims
**As a** claims manager, **I want** to approve, change or reject an escalated claim, **so that** high-value and risky claims get senior review.

- I can approve as recommended, change the amount (reason required) or reject (reason and comment required).
- My decision is saved to the audit log.

`Priority: Must · Phase: 4 · Links: FR-09, FR-24`

### CM-03 · Clear or confirm a fraud flag
**As a** claims manager, **I want** to record what I found about a fraud flag, **so that** the claim can move on or be stopped.

- "Cleared" needs a comment, and the claim continues to a decision.
- "Confirmed" rejects the claim with reason "Suspected fraud".

`Priority: Must · Phase: 4 · Links: PRD section 11`

### CM-04 · Get alerts for late surveys
**As a** claims manager, **I want** an alert when a survey is more than 48 hours late, **so that** I can reassign it.

- Given a surveyor has not submitted within 48 hours, when the hourly check runs, then I receive an alert (AC-07).
- The alert shows the claim, the surveyor, the hours overdue and a link to reassign.

`Priority: Must · Phase: 2 · Links: BR-04, AC-07`

### CM-05 · Reassign a surveyor
**As a** claims manager, **I want** to move a claim to another surveyor, **so that** late or unavailable surveyors don't hold it up.

- I can choose any active surveyor; those in the claim's region are listed first.
- The 48-hour clock restarts, both surveyors are notified, and the change is logged (A-12).

`Priority: Must · Phase: 2 · Links: FR-17, A-12`

### CM-06 · Assign claims with no surveyor
**As a** claims manager, **I want** to be alerted when no surveyor covers a region, **so that** I can assign one by hand.

- Given auto-assignment finds no surveyor, the claim stays in Coverage Validated and I receive an alert (A-11).

`Priority: Should · Phase: 2 · Links: A-11`

### CM-07 · Reassign a handler
**As a** claims manager, **I want** to move a claim to another handler, **so that** workload stays balanced.

- I can pick any active handler. The new handler is notified, and the change is logged.

`Priority: Should · Phase: 4 · Links: FR-17`

### CM-08 · See dashboards
**As a** claims manager, **I want** dashboards of claim performance, **so that** I can track progress toward the 7-day goal.

- Dashboards show claims by status, claims by age bucket, average settlement time against the 7-day target, and fraud flags.
- Dashboards load in under 3 seconds.

`Priority: Must · Phase: 6 · Links: FR-21`

### CM-09 · View a claim's audit trail
**As a** claims manager, **I want** to see who did what on a claim and why, **so that** decisions can be reviewed.

- I see every decision and change with actor, time, before and after values, and justification.

`Priority: Should · Phase: 6 · Links: FR-24`

---

## Administrator

These stories share three criteria:

- Changes apply to the next action without redeploying.
- Every change is logged with old and new values.
- Changes do not alter claims already decided.

### AD-01 · Manage users and roles
**As an** administrator, **I want** to add, edit and deactivate users and set their role, **so that** the right people have the right access.

- A garage user must be linked to a garage; a surveyor user must be linked to a region.
- A deactivated user can no longer log in.

`Priority: Must · Phase: 6 (sample users loaded in Phase 0) · Links: FR-22`

### AD-02 · Manage partner garages
**As an** administrator, **I want** to add and edit partner garages, **so that** policyholders choose from the current network.

- A deactivated garage is no longer offered to policyholders, but its open claims are unaffected.

`Priority: Must · Phase: 6 · Links: FR-22`

### AD-03 · Manage surveyor regions
**As an** administrator, **I want** to define regions by pincode and assign surveyors to them, **so that** auto-assignment picks someone nearby.

- A pincode belongs to exactly one region.

`Priority: Must · Phase: 6 · Links: FR-05, FR-22`

### AD-04 · Set authority limits
**As an** administrator, **I want** to set the approval limit for each handler or role, **so that** large claims are reviewed by managers.

- Limits must be positive numbers.

`Priority: Must · Phase: 6 · Links: FR-09, FR-22`

### AD-05 · Maintain the depreciation table
**As an** administrator, **I want** to edit depreciation rates by part category and vehicle age, **so that** payouts follow current business rules.

- Every part category and age band must have a rate between 0% and 100%.

`Priority: Must · Phase: 6 · Links: BR-02, FR-22`

### AD-06 · Maintain rejection reasons
**As an** administrator, **I want** to manage the list of rejection reasons, **so that** handlers pick from approved wording.

- Reasons already used stay readable on old claims even after they are deactivated.

`Priority: Must · Phase: 6 · Links: BR-05, FR-22`

### AD-07 · Change rule settings
**As an** administrator, **I want** to adjust rule values (reporting window, survey deadline, tolerance %, fraud windows, auto-approval threshold), **so that** the business can tune rules without developers.

`Priority: Should · Phase: 6 · Links: FR-22, NFR maintainability`

---

## System (automatic behaviour)

### SYS-01 · Validate coverage at registration
**As the** insurer, **we want** every claim checked against the policy automatically, **so that** invalid claims are stopped at the door.

- The policy system (mocked) is asked whether the policy, the vehicle and own-damage cover were valid on the incident date.
- Invalid claims are refused with the messages in AC-01 and AC-10.
- Given the policy system is unreachable, the claim is accepted as Registered and the check is retried. If the retried check fails, the claim is refused and the policyholder notified.

`Priority: Must · Phase: 1 · Links: FR-02, BR-01, AC-01, AC-10`

### SYS-02 · Generate a unique claim number
**As the** insurer, **we want** every claim to get a unique, readable number, **so that** everyone refers to it the same way.

- The format is MC-YYYY-NNNNNN, taken from a database sequence, so numbers stay unique even when many claims arrive at once.

`Priority: Must · Phase: 1 · Links: FR-04`

### SYS-03 · Detect fraud indicators
**As the** insurer, **we want** suspicious patterns flagged automatically, **so that** risky claims get a manager's review.

- An incident within 30 days of policy start raises FI-01 (AC-06).
- 2 or more claims on the policy within 12 months, counting this one, raises FI-02.

`Priority: Must · Phase: 1 · Links: FR-11, AC-06`

### SYS-04 · Auto-assign a surveyor
**As the** insurer, **we want** the least busy surveyor in the right region assigned automatically, **so that** inspections start quickly and fairly.

- The region comes from the incident pincode (geolocation mock).
- The surveyor with the fewest open claims is picked: 3 beats 5 (AC-03). On a tie, the one whose last assignment is oldest wins (BR-14).
- Given the assignment fails, the claim goes to a retry queue, and the manager is alerted if it keeps failing.

`Priority: Must · Phase: 2 · Links: FR-05, BR-14, AC-03, NFR availability`

### SYS-05 · Check survey deadlines
**As the** insurer, **we want** late surveys caught automatically, **so that** claims don't stall.

- An hourly job finds assignments older than 48 hours with no report and alerts the manager (AC-07).

`Priority: Must · Phase: 2 · Links: BR-04, AC-07`

### SYS-06 · Record the timeline and audit log
**As the** insurer, **we want** every status change and decision recorded, **so that** customers see progress and decisions can be audited.

- Every status change writes a timeline event (AC-09) and an audit entry in the same transaction.
- Audit entries can never be edited or deleted.

`Priority: Must · Phase: 1 · Links: FR-12, FR-24, AC-09`

### SYS-07 · Send notifications reliably
**As the** insurer, **we want** notifications queued and retried, **so that** a gateway outage never loses a message or blocks a claim.

- Messages are queued with the status change and sent in the background; failed sends are retried.

`Priority: Must · Phase: 1 · Links: FR-20`

### SYS-08 · Send the settlement instruction to finance
**As the** insurer, **we want** payment instructions sent automatically once the repair is done, **so that** settlement is fast.

- Given the repair is complete and the invoice accepted, the payable amount is recalculated on the lower of approved and invoiced (BR-10).
- An instruction (claim, payee, amount, cashless or reimbursement) is sent to the finance mock, and the reference is stored. The status becomes Settlement Initiated.
- When finance confirms payment, the claim moves to Closed. If finance is unreachable, sending is retried.

`Priority: Must · Phase: 5 · Links: FR-13, BR-10`

### SYS-09 · Scan uploads for malware
**As the** insurer, **we want** every uploaded file scanned, **so that** infected files never reach staff.

- Files are held until scanned. Infected files are rejected and the uploader is told.

`Priority: Should · Phase: 6 · Links: FR-25, NFR security`

### SYS-10 · Auto-approve small, clean claims
**As the** insurer, **we want** small, straightforward claims approved without a handler, **so that** they settle fastest.

- Auto-approval applies only if the total is within the threshold, every line is within tolerance, and there is no fraud flag (BR-13).
- Fraud-flagged claims are never auto-approved (AC-06).

`Priority: Could · Phase: 4 · Links: FR-27, BR-03, BR-13`

---

## Stories by phase

| Phase | Stories |
| --- | --- |
| 0 · Foundation | No user-facing stories. Builds login for all roles and the sample users every other story needs. |
| 1 · Report a claim | PH-01 to PH-10, SYS-01, SYS-02, SYS-03, SYS-06, SYS-07 |
| 2 · Surveyor | SV-01 to SV-04, CM-04, CM-05, CM-06, SYS-04, SYS-05 |
| 3 · Garage | PH-11, GR-01 to GR-04 |
| 4 · Decision | PH-12, PH-14, SV-05, CH-01 to CH-11, CM-01, CM-02, CM-03, CM-07, SYS-10 |
| 5 · Repair and payment | PH-13, GR-05 to GR-08, SYS-08 |
| 6 · Finishing | CM-08, CM-09, AD-01 to AD-07, SYS-09 |
