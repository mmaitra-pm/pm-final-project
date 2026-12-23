# B1 One-Click Compliance Checklist, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Frontline dispatch coordinator at a regional delivery fleet

## 1. The Big Picture
- **Vision:** Every frontline dispatch coordinator can complete accurate compliance checks in moments and get straight back to keeping deliveries on schedule.
- **Press release:** RouteLogic Velocity gets dispatch coordinators out of compliance paperwork and back to their fleets

Frontline dispatch coordinators have deliveries to protect, yet logging compliance checks takes 14.6 minutes on average. Today, RouteLogic introduces the One-Click Compliance Checklist, which shows the checks each shipment requires and fills in information RouteLogic already holds. Coordinators review it on one screen, confirm the required attestations and submit.

Missing or invalid fields are flagged before submission, and every submission and edit is recorded. The result we're aiming for is less time on forms and more attention for the live operation, without cutting corners on compliance.
- **Success metric:** Median time for coordinators to complete Compliance logging, reduced by at least 40% from the pre-pilot baseline by the end of the 4-week pilot.
- **Guardrail:** Manager CSAT for Reporting must not fall below 4.5 out of 5.

## 2. The Details
### User stories
- As a coordinator, I want to see which shipments need checks, so that I can handle the urgent ones first.
- As a coordinator, I want known fields pre-filled, so that I don't re-enter data.
- As a coordinator, I want to see only the checks that apply, so that I don't waste time on irrelevant ones.
- As a coordinator, I want missing information flagged, so that I can fix it before submitting.
- As a coordinator, I want confirmation of my submission, so that I can return to dispatch with confidence.
### Screens to build
- Entry point: Compliance queue. Pending shipments sorted by departure time, each with a status and a "Start check" button.
- Feature core: Review and submit. Pre-filled editable fields, required attestations, highlighted exceptions and a "Submit checks" button.
- Success: Checks submitted. Shipment ID, submitter, time, elapsed duration and a "Back to queue" button.
### Functional requirements
- Show 100% of the required checks for each mock shipment, and no others.
- Pre-fill every field that exists in the mock record, and keep it editable.
- Start every attestation unchecked.
- Disable submission until all required fields are valid and attestations confirmed.
- Show a specific message beside each missing or invalid field.
- On submit, record the user, timestamp and edited values.
- Offer a "Use current flow" button on the review screen, shown as a placeholder.
- Record start, submission, fallback and abandonment events in memory.
### Smart behaviors (Situation → Outcome)
- If a shipment is cross-border, then add the customs checks.
- If a required value is missing, then highlight it and move it to the top.
- If the coordinator edits a pre-filled value, then mark it "Edited".
- If an edit affects which checks apply, then update the list and reset affected attestations.
- If shipment data fails to load, then offer the current flow.
- If submission succeeds, then mark the shipment complete in the queue.
### Technical constraints
- One front-end React prototype using useState only.
- Hard-coded data for three shipments: normal, missing data and cross-border. Add a toggle to simulate a load failure.
- No APIs, database, authentication, browser storage or AI.
- No driver screens, manager reporting, reassignment alerts or PDF export.
- Data resets on refresh. Label the compliance rules as samples, not approved regulations.

## 3. The Logistics
### Features out
- AI-generated answers or automatic attestation.
- New compliance rules or additional regulations.
- Audit PDF export (B9).
- Driver checklist or mobile dashboard redesign.
- Report auto-fill, handoff wizard or manager reporting changes.
- Reassignment sync and alerts (B6).
### Edge cases & safety guard
- Unhappy path	Response
- Shipment data fails to load	Explain the failure and offer the current flow
- Required value is missing or invalid	Flag it and block submission
- Pre-filled value is wrong	Let the coordinator edit it and record the change
- Shipment changes during review	Recalculate checks and require reconfirmation
- Rules are unavailable or unclear	Don't guess; send the coordinator to the current flow
- Coordinator submits twice	Create only one submission record
- It must never:
- Tick an attestation for the coordinator.
- Hide or skip a required check.
- Show success if submission failed.
- Invent missing data.
### Decision log
- Pre-fill with rules and existing data, not AI. This avoids generated answers in a compliance flow.
- Keep B6 outside B1. This keeps the sprint focused, while the BUG-2044 sync fix is tracked separately.
### Evals
- Eval	Target	How to test
- Accuracy	100% of required checks shown, with correct pre-filled values	Compare test shipments with answers approved by a compliance owner
- Time on task	Median under 3 minutes	At least 5 coordinators complete the same test scenarios
- Safety	0 submissions with missing required fields or unconfirmed attestations	Run every unhappy path, including repeat clicks

## MoSCoW scope
- **Must:** Required checks only: show the checks that apply to each shipment, using rules approved by a compliance owner.; Pre-fill from existing data: fill shipment, driver and vehicle fields already held in RouteLogic, and keep them editable.; One review-and-submit screen: the coordinator confirms attestations herself. Nothing is auto-attested.; Validation: block submission and point to any missing or invalid required field.; Submission record: save who submitted what and when, including edits to pre-filled values.; Fallback: let coordinators return to the current flow if rules or data fail.; Timing instrumentation: capture start, finish, abandonment and fallback, with the same measure for the baseline.
- **Should:** Save and resume: keep a draft when a disruption interrupts her. Make this a Must if baseline shadowing shows frequent interruptions.; Exceptions first: highlight missing or unusual values so she can review faster.
- **Could:** Batch submission for similar shipments.; Keyboard shortcuts.; Reusable entries for information RouteLogic doesn't already hold.
- **Won't (now):** AI-generated answers or automatic attestation.; New compliance rules or coverage for additional regulations.; Audit PDF export (B9).; Driver checklist or mobile dashboard redesign.; Report auto-fill, handoff wizard or changes to manager reporting.; Reassignment sync and alerts (B6).

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
