# UC-04 Motor Claims Platform: Project Plan

**As of:** 2026-12-07 · **Status:** Draft · **Stack:** Next.js + TypeScript (decided)

Related docs: [Problem statement](problem-statement.md) · [PRD](PRD.md) · [User stories](USER_STORIES.md)

---

## 1. What we're building

We are building a web platform that takes a car insurance claim from "I had an accident" to "the garage got paid" in 7 days instead of 15, with every step visible to the customer. Today claims arrive by phone and paper, surveyors are picked by hand, and customers call to ask for status.

Six kinds of users work on each claim:

- **Policyholder:** reports the accident, uploads photos and tracks progress.
- **Surveyor:** the insurer's inspector. Checks the car and says what the damage is worth.
- **Partner garage:** sends a repair quote and does the repair.
- **Claims handler:** compares the garage's quote with the surveyor's figure and decides.
- **Claims manager:** approves big or suspicious claims and watches the numbers.
- **Administrator:** manages users, garages, regions and rule settings.

**One claim, end to end.** Ravi's car is hit from behind on 10 Nov. Ravi reports it from a phone and gets claim number MC-2026-000123 at once. The system assigns Anil, the least busy surveyor in the area, who values the damage at 25,000. SpeedFix garage quotes 30,000, including a headlight the surveyor says is old damage. Handler Kavya approves 25,000. After the 2,000 deductible and 5,000 depreciation, the insurer pays the garage 18,000. The claim closes on 17 Nov.

---

## 2. How we'll work

We write down what to build first, then build it one step of the claim journey at a time. After each phase we push Ravi's claim one step further and show it working.

1. **Write the docs:** this plan, the PRD (what the system must do) and the user stories (who needs what, and how we know it works).
2. **Confirm the tech stack and the deadline.** The deadline decides how much of Phase 6 fits.
3. **Build Phase 0,** the foundation: project setup, database, login and sample data.
4. **Build Phases 1 to 5 in order.** Each adds the next step of the claim journey.
5. **After every phase,** run Ravi's example through what exists so far, and run its tests.
6. **Finish with Phase 6:** dashboards, admin settings, security and a rehearsed demo.

Two habits run through every phase:

- **Every gap in the spec gets a written rule.** When the spec is silent (for example, the garage quotes more than the surveyor), we decide a rule and add it to the [PRD's assumptions table](PRD.md#19-assumptions-and-edge-case-decisions).
- **Every acceptance criterion gets an automated test.** The spec's AC-01 to AC-09, plus the ones we add in the PRD, are our checklist for "done".

---

## 3. Tech stack

**Decided (2026-12-18): Next.js + TypeScript.** The problem statement names no stack. We chose one language and one project for the whole app, so it is quicker to build and simpler to run. Java + Spring Boot was considered and dropped: it brings two languages and two projects, with no benefit at this scale.

| Layer | Choice | Why it fits |
| --- | --- | --- |
| Screens + server logic | Next.js (App Router) + TypeScript | Frontend and backend in one project, one language |
| Database | PostgreSQL + Prisma | Reliable and free; Prisma gives typed queries and schema migrations |
| Login and access | Auth.js (email + password) | Roles, plus an "is this yours?" check on every query |
| Input validation | Zod | The same validation rules on the form and on the server |
| Background jobs | pg-boss, in a separate worker process | 48-hour checks, retries and notifications, stored in Postgres (no extra system) |
| File storage | MinIO (S3-compatible) | Photos and documents stored encrypted, uploaded straight from the phone |
| UI components | shadcn/ui + Tailwind | Accessible components that help meet WCAG 2.1 AA |
| Fake external systems | Small mock routes/services in the project | Stand in for the policy system, finance, SMS and location lookup |
| Email in development | Mailhog | Catches every email so we can see it without sending it for real |
| Local setup | Docker Compose | One command starts Postgres, MinIO, Mailhog, the app and the worker |
| Tests | Vitest (rules, API) + Playwright (screens) | One test per acceptance criterion, named after it, e.g. `AC-04 payable is 43,000` |

**Code rule:** business rules (payable amount, surveyor choice, fraud checks, the claim state machine) live in plain TypeScript in `lib/domain/`. They don't depend on Next.js, so they are easy to test.

### Architecture

```mermaid
flowchart TB
    U["Phones / browsers<br/>6 roles"] --> LB["Load balancer"]
    LB --> A1["Next.js app copy 1"]
    LB --> A2["Next.js app copy 2+"]
    A1 & A2 --> DB[("PostgreSQL<br/>claims, rules, audit, job queue")]
    U -. "photos: direct upload (pre-signed link)" .-> S3[("MinIO / S3")]
    A1 & A2 --> S3
    W["Worker (pg-boss)<br/>48h check, retries, notifications, settlement"] --> DB
    W --> M["Mocks: policy system, finance,<br/>SMS, geolocation"]
    A1 & A2 --> M
    W --> MAIL["Mailhog (email)"]
```

### Concurrency, scaling and cost

- **Stateless app.** Sessions are in signed tokens or the database. Files are in MinIO, jobs are in pg-boss, and locks are in the database. So any number of app copies can run behind a load balancer: 2 for reliability, more during catastrophes (the 3× requirement).
- **Clashes are handled by the database**, so they stay correct across any number of copies:

| Situation | Fix |
| --- | --- |
| Two claims submitted at once | Claim numbers come from a database sequence |
| Two claims assigned at once | Surveyor rows are locked inside one transaction |
| Handler approves while the garage revises | A version column on each claim; the second save fails with "changed, please reload" |
| A job runs twice | pg-boss runs each job once |

- **Rough load:** 6,000 claims a day at 3× (an illustrative guess) is about 14 requests a second. One small server copes with that, so we run 2 copies for reliability, not speed.
- **Cost levers:** photos go straight to storage and are compressed on the phone; one database for everything; dashboard numbers are pre-calculated; old photos move to cold storage; SMS only for key events. We use containers, not Vercel, because the worker has to run all the time.
- **For the demo,** everything runs on one machine with Docker Compose. A k6 load test in Phase 6 proves the 3× claim.

---

## 4. Build phases

Each phase adds one step of the claim journey, and each ends with something you can demo.

```mermaid
flowchart TD
    P0["Phase 0 · Foundation<br/>project, database, login, sample data"]
    P1["Phase 1 · Report a claim<br/>FNOL form, checks, claim number, timeline"]
    P2["Phase 2 · Surveyor<br/>auto-assign, survey report, 48-hour alert"]
    P3["Phase 3 · Garage<br/>itemised quotes, revisions, own claims only"]
    P4["Phase 4 · Decision ★ most important<br/>compare, approve or reject, payable, limits, fraud"]
    P5["Phase 5 · Repair and payment<br/>repair status, invoice, settlement, close"]
    P6["Phase 6 · Finishing<br/>dashboards, admin settings, security, demo"]
    P0 --> P1 --> P2 --> P3 --> P4 --> P5 --> P6
```

### Phase 0: Foundation

**In plain words:** set up the empty project so everything else has somewhere to live.

- Next.js project with folders `app/` (screens and API), `lib/domain/` (business rules), `lib/db/`, `worker/`, `mocks/`, `docs/`, plus `docker-compose.yml`
- Database tables for policies, vehicles, claims and users
- Login for all 6 roles, with each role landing on its own home page
- The "who can see what" filter (a garage sees only its own claims, and so on)
- A **mock policy system**: a small fake service that answers "is this policy valid?", because the real one isn't provided
- **Sample data:** Ravi and his policy, a lapsed policy, a brand-new policy, surveyors Anil and Meena, garages, handler Kavya, a manager and an admin
- A build pipeline that runs the tests on every change

**Demo at the end:** log in as each of the 6 roles and land on your own (empty) home page.
**Covers:** groundwork for AC-08 and the security requirements.

**Definition of done:**
- [ ] A fresh `git clone` + `docker compose up` starts Postgres, MinIO, Mailhog, the app and the worker with no manual steps
- [ ] Prisma migrations run cleanly on an empty database; the seed script loads all sample data
- [ ] All 6 seed users can log in and each lands on its own role home page
- [ ] A user calling another role's page or API is refused (automated test)
- [ ] The mock policy service returns Ravi's policy and the lapsed policy
- [ ] The worker starts, connects to pg-boss and logs a heartbeat
- [ ] CI runs lint, typecheck and tests on every push, and is green
- [ ] README explains how to run it locally

### Phase 1: Report a claim (FNOL)

**In plain words:** Ravi can report the accident and gets a claim number.

- A mobile-friendly step-by-step form: policy and car → what happened (date, time, place, description) → photos and documents (up to 10) → police report (if any) → consent → review and submit
- Checks: policy active on the accident date, and accident reported within 30 days
- Claim number created and shown immediately, with SMS and email sent (mocked)
- Fraud warning signs checked and stored (the flag is acted on in Phase 4)
- The claim timeline, where every status change is recorded

**Demo at the end:** Ravi reports and gets MC-2026-000123. A lapsed policy and a 40-day-old accident are both rejected.
**Covers:** FR-01 to FR-04, FR-11 (detection), FR-12, BR-01, AC-01, AC-02, AC-09.

**Definition of done:**
- [ ] Ravi can complete FNOL on a 360 px phone screen in under 10 minutes
- [ ] Lapsed policy, 31-day-old accident, future date and duplicate claim are each refused with the right message
- [ ] Claim numbers stay unique when 100 claims are submitted at once (automated test)
- [ ] Email appears in Mailhog and SMS in the mock log within 1 minute; the claim is still created if the SMS mock is down
- [ ] Every status change appears on the timeline and in the audit log
- [ ] The fraud flag is stored for a policy that started 15 days earlier
- [ ] AC-01, AC-02, AC-09, AC-10 and AC-18 tests pass in CI
- [ ] Demo run on a fresh `docker compose up`

### Phase 2: Surveyor

**In plain words:** the right inspector gets the claim automatically and submits a report.

- Location → region lookup (mocked: pincode to region)
- Auto-pick the surveyor in that region with the fewest open claims
- If assignment fails, the claim waits in a retry queue instead of blocking the report
- The manager can reassign by hand
- Surveyor portal: my claims, time left, claim details and photos
- Survey report: damaged parts line by line, cost of each, photos, and items marked "not from this accident"
- A job checks every hour and alerts the manager when a report is over 48 hours late

**Demo at the end:** Anil gets Ravi's claim and submits a 25,000 report. A late assignment alerts the manager.
**Covers:** FR-05, FR-06, BR-04, AC-03, AC-07.

**Definition of done:**
- [ ] Ravi's claim is assigned to Anil (3 open) over Meena (5), and ties go to the oldest last assignment
- [ ] Two claims assigned at the same moment never both go to a surveyor wrongly (concurrency test)
- [ ] If assignment fails, the claim waits in the retry queue and FNOL is unaffected; with no surveyor in the region, the manager is alerted
- [ ] Anil can submit a survey report with lines, photos and "not related" items, and the status becomes Survey Completed
- [ ] A manager reassignment restarts the 48-hour clock and is logged
- [ ] AC-03 and AC-07 tests pass in CI
- [ ] Demo run on a fresh `docker compose up`

### Phase 3: Garage

**In plain words:** the garage sends its repair quote.

- Ravi chooses a partner garage
- Garage portal shows only that garage's claims
- Itemised quote: parts, labour and taxes, each line priced
- Revised quotes, with every version kept

**Demo at the end:** SpeedFix submits a 30,000 quote and revises it. A second garage cannot see Ravi's claim.
**Covers:** FR-07, AC-08.

**Definition of done:**
- [ ] Ravi can choose SpeedFix and change garage before approval (the old estimate is archived)
- [ ] SpeedFix can submit and revise an itemised estimate, and every version stays visible
- [ ] Survey and estimate work in either order, and the claim reaches Estimate Received once both exist
- [ ] The second garage can't see Ravi's claim in the UI or through the API
- [ ] Survey figures are hidden from the garage before the decision
- [ ] AC-08 and AC-19 tests pass in CI
- [ ] Demo run on a fresh `docker compose up`

### Phase 4: Decision (most important)

**In plain words:** the handler compares, decides, and the system works out what to pay.

- Handler work queue
- Side-by-side screen: garage vs surveyor, line by line, with differences coloured
- Approve, partially approve, or reject (reason from a list + comment)
- "Send back to garage" and "Ask surveyor to re-check" options
- Payable amount = approved − deductible − depreciation
- Above the handler's limit → "Pending Manager Approval"
- Fraud-flagged claims always go to a manager
- Manager approval queue
- Every decision saved in the audit log with its reason

**Demo at the end:** Kavya approves 25,000 and the system shows 18,000 payable. An 80,000 claim goes to the manager, and so does a fraud-flagged one.
**Covers:** FR-08 to FR-10, BR-02, BR-03, BR-05, AC-04, AC-05, AC-06.

**Definition of done:**
- [ ] The comparison screen shows Ravi's 5 lines with differences, colours and suggested amounts (lower figure)
- [ ] Kavya's partial approval gives payable 18,000; AC-04 gives 43,000; payable is never below 0
- [ ] Over-limit and fraud-flagged approvals go to Pending Manager Approval, and the manager can approve, change or reject
- [ ] Rejection without a reason and comment, or approval above the survey figure without a reason, is blocked
- [ ] A simultaneous edit by two users gives a "changed, please reload" message, not lost data
- [ ] Every decision is in the audit log with its justification
- [ ] Ravi sees the decision breakdown
- [ ] AC-04, AC-05, AC-06 and AC-11 to AC-16 tests pass in CI
- [ ] Demo run on a fresh `docker compose up`

### Phase 5: Repair and payment

**In plain words:** the car gets fixed, the insurer is told to pay, and the claim closes.

- Garage marks the repair started and finished, and uploads the final bill
- Cashless (pay the garage) or reimbursement (pay Ravi, who uploads his paid bill)
- Payment instruction sent to a mock finance system; it replies with a reference, then "paid"
- Claim closes

**Demo at the end:** Ravi's claim closes. The finance mock received "pay SpeedFix 18,000".
**Covers:** FR-13.

**Definition of done:**
- [ ] SpeedFix can mark the repair started and completed, and upload the invoice
- [ ] A supplementary estimate goes back to assessment and re-runs the limit check
- [ ] An invoice lower than the approved amount recalculates the payable amount
- [ ] The finance mock receives "pay SpeedFix 18,000 (cashless)", returns a reference, and the claim closes on confirmation
- [ ] Reimbursement works with an uploaded paid invoice; bank details are stored encrypted
- [ ] Sending to finance is retried if the mock is down
- [ ] AC-15 and AC-17 tests pass; the Playwright end-to-end test of Ravi's claim passes in CI
- [ ] Demo run on a fresh `docker compose up`

### Phase 6: Finishing

**In plain words:** make it presentable, safe and configurable.

- Manager dashboards: claims by status, ageing, average settlement time, fraud flags
- Admin screens: users, garages, surveyor regions, approval limits, depreciation table, rejection reasons and rule settings, all changeable without redeploying
- Security: virus scan on uploads, encrypted file storage, personal data hidden in logs
- Accessibility (WCAG 2.1 AA) and mobile checks
- Speed checks: FNOL under 5 s, dashboards under 3 s, and a 3× load test
- Monitoring of claim stages and scheduled jobs
- User guide, design doc and a rehearsed demo

**Demo at the end:** the full walkthrough, the manager dashboard, and an admin raising a limit with no redeploy.
**Covers:** the dashboards in scope, the non-functional requirements and the deliverables.

**Definition of done:**
- [ ] The dashboards (status, ageing, average settlement time, fraud flags) load in under 3 seconds with seed data
- [ ] An admin can change a limit, depreciation rate or rule setting, and it takes effect with no redeploy (test)
- [ ] An infected test file (EICAR) is rejected on upload
- [ ] No personal data in logs; documents encrypted at rest
- [ ] Automated accessibility scan shows no WCAG 2.1 AA violations on the FNOL flow
- [ ] FNOL under 5 s; k6 at 3× load against 2 app copies passes
- [ ] Design doc, user guide and demo script are written; the demo is rehearsed once end to end

---

## 5. Definition of done

### Every task
A task is done only when all of these hold:

- [ ] The code is merged to `main` through a reviewed pull request
- [ ] The task's "done when" items are met
- [ ] Tests are written and pass: unit tests for rules, plus an acceptance test named after its AC where one applies
- [ ] Lint, typecheck and CI are green
- [ ] Server-side access checks are in place (role and "is this yours?")
- [ ] Status changes and decisions write to the timeline and the audit log
- [ ] Seed data is updated if the task needs new sample cases
- [ ] Docs (PRD, user stories, README) are updated if behaviour or a rule changed
- [ ] No secrets or personal data are committed or logged

### Every phase
A phase is done when all its tasks are done, its own definition of done (in section 4) is ticked, and its demo runs on a fresh `docker compose up`.

---

## 6. Testing approach

Each acceptance criterion becomes one automated test, written in the same phase as the feature it checks. A green run of all of them is our proof that the spec is met.

- **Rule tests:** every rule (payable amount, surveyor choice, fraud flags, approval limits) tested at its edges, such as day 30 vs day 31 or an amount exactly at a limit.
- **Journey tests:** a claim can only move along allowed steps, and every step lands on the timeline and in the audit log.
- **Access tests:** garage A cannot open garage B's claim, even by calling the server directly.
- **End-to-end test:** Ravi's claim, run through every portal in a real browser.

The sample data gives every criterion a ready-made case:

| Sample data | Tests |
| --- | --- |
| A policy that ended before the accident date | AC-01: claim rejected with "Policy not active on incident date" |
| Ravi's valid policy and car | AC-02, AC-09: claim number sent, timeline updated |
| Anil (3 open claims) and Meena (5) in the same region | AC-03: Anil is assigned |
| Approved 50,000, deductible 2,000, depreciation 5,000 | AC-04: payable is 43,000 |
| Handler Kavya with a 50,000 limit, and an 80,000 claim | AC-05: status becomes "Pending Manager Approval" |
| A policy that started 15 days before the claim | AC-06: fraud flag shown, auto-approval off |
| A surveyor assignment 49 hours old with no report | AC-07: manager gets an alert |
| Two garages, SpeedFix and a second one | AC-08: each sees only its own claims |

---

## 7. Risks and what to cut

| Risk | What could happen | What we do |
| --- | --- | --- |
| Scope is large for the time | Phases 5 and 6 unfinished | Build in phase order; cut from Phase 6 first |
| Gaps in the spec (mismatched quotes, auto-approval) | Rework; reviewers question choices | Decide a rule and record it in the PRD assumptions |
| External systems not provided | Nothing to integrate with | Mock them behind clean interfaces, swappable later |
| Slow photo uploads on mobile | FNOL takes longer than 5 s | Compress on the phone; upload straight to file storage |
| Access leaks (a garage sees others' claims) | Security failure in review | Filter at the data layer; automated access tests |
| Unfamiliar tech stack | Slow start | Confirm the stack before Phase 0 |

**If time runs short, cut in this order:**

1. Load testing and monitoring dashboards
2. Virus scanning (keep the hook, use a stub)
3. Charts on dashboards (show simple tables instead)
4. Admin screens (keep rules in database tables; edit them through sample data)

**Never cut:** the Phase 4 rules, the access rules, or the acceptance-criteria tests.

---

## 8. Open decisions and next steps

- [x] Confirm the tech stack: Next.js + TypeScript
- [ ] Confirm the deadline and team size
- [ ] Confirm whether a local Docker demo is enough, or a cloud deployment is expected
- [ ] Confirm that mocked SMS and email are acceptable
- [ ] Review the PRD's assumptions table and change any rule we disagree with
- [ ] Review the user stories and their priorities
- [ ] Start Phase 0
