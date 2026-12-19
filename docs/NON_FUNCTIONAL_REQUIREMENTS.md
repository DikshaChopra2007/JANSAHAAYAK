# JANSAHAAYAK — Non-Functional Requirements

> **APPROVED** — Version 0.12, approved by the project owner on 19 December 2026, together with its source documents. Approval sets no figure: the document still contains no approved performance, availability, quality or recovery figures.

## 1. Document Information

| Field | Detail |
|---|---|
| Document | Non-Functional Requirements, Version 1 of the product |
| Document version | 0.12 – Approved |
| Status | APPROVED |
| Approval date | 19 December 2026 |
| Approved by | Project Owner |
| Owner | Project owner |
| Location | docs/NON_FUNCTIONAL_REQUIREMENTS.md |
| Total requirements | 105 active; 1 withdrawn |

### 1.1 Purpose

The Functional Requirements Document (FRD) states **what** JANSAHAAYAK does. This document states **how well** it must do it and how that will be checked. It does not choose technologies, providers or an architecture.

### 1.2 Source documents and their state

| Source | State found | Use |
|---|---|---|
| docs/FUNCTIONAL_REQUIREMENTS.md | Version 1.13, APPROVED on 19 December 2026. The two audits of version 1.3 by its author were not accepted separately | Primary source |
| docs/PROJECT_VISION.md | Version 1.10, APPROVED on 19 December 2026 (OQ-027 resolved) | Scope, principles, constraints |
| docs/USER_JOURNEYS.md | Version 0.10, APPROVED on 19 December 2026 | First mapping in Section 9.6. The workflows in FRD Section 8 remain the more detailed mapping |
| docs/architecture/README.md | Outline only. All 12 areas are "Not Started" | Only for mapping to future areas A01 to A12 |
| Architecture decisions | **None found** | No architecture is assumed |
| Product decision DEC-001 | Confirmed by the project owner on 16 December 2026 (vision Section 26.2, FRD Section 13.3) | Citizens are served only by the AI voice assistant |
| Product decision DEC-002 | Confirmed by the project owner on 16 December 2026 (same sections) | Exactly two human actors: the Citizen and the Admin, who also researches and reviews scheme information |
| Product decision DEC-003 | Confirmed by the project owner on 16 December 2026 (same sections) | WhatsApp is in V1. Its place as a supporting channel is replaced by DEC-007 |
| Product decision DEC-004 | Confirmed by the project owner on 16 December 2026 (same sections) | All supporting WhatsApp features in Vision 13.3 are in V1; provider access is not validated |
| Product decision DEC-005 | Confirmed by the project owner on 16 December 2026 (same sections); reaffirmed on 17 December 2026 after DEC-007 | The phone service may start before WhatsApp is ready |
| Product decision DEC-006 | Confirmed by the project owner on 17 December 2026 (same sections) | Citizens can also hold AI conversations by WhatsApp text message |
| Product decision DEC-007 | Confirmed by the project owner on 17 December 2026 (same sections) | Voice calling and WhatsApp are the two primary V1 channels |
| Product decision DEC-008 | Confirmed by the project owner on 17 December 2026 (same sections) | "Admin" is the only name for the administrative person and role |
| Product decision DEC-009 | Confirmed by the project owner on 17 December 2026 (same sections) | Scheme information is collected by the Admin and with AI assistance, always with Admin review and approval |
| Product decision DEC-010 | Confirmed by the project owner on 17 December 2026 (same sections) | Citizen information and scheme information are separate domains |
| Product decision DEC-011 | Confirmed by the project owner on 17 December 2026 (same sections) | Applications are link-only in V1 |
| Product decision DEC-012 | Confirmed by the project owner on 17 December 2026 (same sections) | Citizens are told about the AI assistant, outside speech processing and the use of their information |
| Product decision DEC-013 | Confirmed by the project owner on 17 December 2026 (same sections) | Human assistance is excluded from the long-term vision |
| Product decision DEC-014 | Confirmed by the project owner on 17 December 2026 (same sections) | WhatsApp users receive the Case File PDF as an attachment |
| Product decision DEC-015 | Confirmed by the project owner on 17 December 2026 (same sections) | Voice-only citizens receive an SMS with a secure, time-limited link to the Case File PDF |
| Product decision DEC-016 | Confirmed by the project owner on 17 December 2026 (same sections) | Admin approval is mandatory before scheme information is published |
| Product decision DEC-017 | Confirmed by the project owner on 17 December 2026 (same sections) | Only approved scheme information reaches the assistant, and no automated function can approve or publish it |
| Product decision DEC-018 | Confirmed by the project owner on 19 December 2026 (same sections) | A scheme may be published with some details unconfirmed, under eight conditions |
| Product decision DEC-019 | Confirmed by the project owner on 19 December 2026 (same sections) | No second human approver in V1; compensating safeguards instead |
| Product decision DEC-020 | Confirmed by the project owner on 19 December 2026 (same sections) | Approval and publication are two separate Admin steps |
| Privacy decisions | Register in FRD Section 13.2, unresolved, "not ready for public use" | Privacy and legal requirements |

### 1.3 Version 1 scope

Rajasthan and applicable Central Government schemes; education and scholarships; Hindi and English, with Rajasthani subject to validation by variety; an AI assistant by phone and WhatsApp; an admin-only website; and the project owner as the only Admin. The service is AI-operated. No human operator, callback, escalation or handoff is included in the citizen workflow, and the Admin is responsible only for administration and system and data management (DEC-001). Voice calling and WhatsApp are the two primary channels. WhatsApp carries AI conversations, written information and the Case File PDF (DEC-004, DEC-006, DEC-007, DEC-014); provider readiness is open (OQ-004). Voice-only citizens receive an SMS with a link to their Case File (DEC-015). Applications are link-only (DEC-011). Other sectors, other states and direct connections to government systems are long-term vision. They create no Version 1 requirement here.

## 2. How to Read This Document

**Status**

| Status | Meaning |
|---|---|
| Confirmed | The underlying principle is marked Confirmed in the vision. The way it is measured here is still proposed, and the vision itself awaits approval |
| Proposed | A quality considered necessary from the scope and risks, but not yet approved |
| Requiring Validation | Depends on a measurement, a legal review or an unresolved decision |

**Priority** (all priorities are proposals)

| Priority | Used when |
|---|---|
| Must Have | Without it, a confirmed principle would be broken, citizens could be seriously misled or exposed, data could be lost, or the pilot could not begin |
| Should Have | Important for quality or operation, but a limited pilot is possible with a documented gap |
| Could Have | Useful, with little effect on the first release |
| Requires Validation | Whether it can be included at all is not yet known |

Priority and status are independent. A Must Have that requires validation means: *the quality is essential, but its value or method is still open.* A Must Have applies only where the related function is included in the release.

**Codes:** **T-nn** is an open target (Section 5). **ND-nn** is a decision raised by this document (Section 6). **OQ-nnn** is an open question in the FRD.

**Rule for open targets:** a requirement with an open T-nn cannot be passed yet. A measurement can be recorded as a baseline, but no pass may be reported until the target is approved. The words "approved" and "approved limit" always refer to such a decision and do not mean that approval exists.

### 2.1 Requirement types

The category and ID of each requirement are unchanged. The type states what kind of requirement it really is.

| Type | Meaning |
|---|---|
| Quality attribute | How well the product performs, protects, adapts or recovers |
| Functional or design constraint | A rule about what the product or its design may do, kept here because it needs a measurable check. The FRD remains the source of the behaviour |
| Operational requirement | Something the Admin must do, prepare or keep in place |
| Release-management requirement | A condition for changing or releasing the product |
| Legal or regulatory requirement | A review, duty or permission. No compliance is claimed |

### 2.2 Gates

A gate is the latest point at which a requirement must be met. Requirements of earlier gates stay in force and are checked again at each later gate.

| Gate | Meaning |
|---|---|
| Gate 1 – Before prototype development | The rule or design must be settled before building starts. Testing follows as soon as the function exists |
| Gate 2 – Before real citizen data | Must be passed before any personal information of a real citizen is processed, even in a small trial |
| Gate 3 – Before the controlled pilot | Must be passed before invited citizens rely on the service |
| Gate 4 – Before public launch | Must be passed before the number is offered to the general public |

- Gate 2 comes no later than Gate 3, because real callers provide real information.
- Voice recordings of test speakers and information about volunteers are also personal information. Until Gate 2 is passed, they may be used only under the separate reviewed and approved exception in NFR-PRIV-008.
- Gates 1 and 2 correspond to the prototype in FRD Section 9.5 and the preparation for its pilot, Gate 3 to its controlled public pilot, and Gate 4 to its complete Version 1. The FRD stages are themselves proposals.
- Could Have requirements apply at their gate only if they are included.

### 2.3 Absolute criteria

Words such as "no", "every" and "zero" are used where one exception would be a failure. A pass does not always prove the same thing, so a row named **What a Pass Shows** is included wherever this difference matters:

| Evidence | Example | What zero means |
|---|---|---|
| Complete check | Every published fact has a source | No exception exists at the time of the check |
| Enforced control | Unapproved information cannot reach the assistant | No exception is accepted, and none was found by inspection or test |
| Finite test | No invented amount in the AI test set | None occurred in the cases tested. It may still occur in real use |

This distinction does not relax any control. A failed safety, security or privacy criterion blocks its gate. An exception in real use is treated as an incident even if every test was passed. The limits for further action remain open where a T-nn is named.

## 3. Summary

| | Category | Total | Must Have | Should Have | Could Have | Requires Validation | Confirmed | Proposed | Requiring Validation |
|---|---|---|---|---|---|---|---|---|---|
| A | Performance | 7 | 0 | 6 | 1 | 0 | 0 | 3 | 4 |
| B | Availability and Reliability | 8 | 6 | 2 | 0 | 0 | 0 | 7 | 1 |
| C | Scalability | 5 | 1 | 3 | 1 | 0 | 0 | 2 | 3 |
| D | Security | 13 | 12 | 0 | 1 | 0 | 1 | 8 | 4 |
| E | Privacy and Data Protection | 11 | 10 | 1 | 0 | 0 | 2 | 2 | 7 |
| F | AI Quality and Safety | 10 | 7 | 3 | 0 | 0 | 2 | 2 | 6 |
| G | Voice and Language Quality | 7 | 3 | 3 | 0 | 1 | 0 | 0 | 7 |
| H | Usability and Accessibility | 6 | 2 | 3 | 1 | 0 | 1 | 2 | 3 |
| I | Maintainability and Extensibility | 6 | 2 | 3 | 1 | 0 | 0 | 6 | 0 |
| J | Interoperability | 4 | 1 | 2 | 1 | 0 | 1 | 3 | 0 |
| K | Data Quality and Traceability | 7 | 6 | 1 | 0 | 0 | 1 | 2 | 4 |
| L | Backup and Disaster Recovery | 4 | 4 | 0 | 0 | 0 | 0 | 1 | 3 |
| M | Monitoring and Observability | 5 | 3 | 2 | 0 | 0 | 0 | 5 | 0 |
| N | Deployment and Operations | 7 | 5 | 2 | 0 | 0 | 0 | 4 | 3 |
| O | Legal and Regulatory Considerations | 5 | 3 | 2 | 0 | 0 | 0 | 0 | 5 |
| | **Total** | **105** | **65** | **33** | **6** | **1** | **8** | **47** | **50** |

58 requirements depend on at least one open target, and 47 can be judged without one. Of those 47, some still depend on an open question or review. 65 Must Haves reflect the sensitivity of citizen data and government information. They are controls to be fulfilled by simple means where possible, not separate systems.

### 3.1 By requirement type

| Type | Number | Requirements |
|---|---|---|
| Quality attribute | 64 | All others |
| Functional or design constraint | 18 | NFR-PERF-003, NFR-SCALE-005, NFR-SEC-002, NFR-PRIV-001, NFR-PRIV-002, NFR-PRIV-005, NFR-PRIV-007, NFR-PRIV-010, NFR-PRIV-011, NFR-AI-002, NFR-USE-004, NFR-INTER-003, NFR-INTER-004, NFR-DATA-001, NFR-DATA-002, NFR-DATA-006, NFR-MON-005, NFR-OPS-006 |
| Operational requirement | 13 | NFR-REL-007, NFR-SEC-007, NFR-SEC-012, NFR-PRIV-004, NFR-PRIV-008, NFR-AI-010, NFR-MAINT-003, NFR-BACKUP-001, NFR-BACKUP-004, NFR-MON-003, NFR-OPS-001, NFR-OPS-005, NFR-OPS-007 |
| Release-management requirement | 4 | NFR-AI-009, NFR-OPS-002, NFR-OPS-003, NFR-OPS-004 |
| Legal or regulatory requirement | 6 | NFR-PRIV-006, NFR-LEGAL-001, NFR-LEGAL-002, NFR-LEGAL-003, NFR-LEGAL-004, NFR-LEGAL-005 |

### 3.2 By gate

| Gate | Number | Must Have | Requirements |
|---|---|---|---|
| Gate 1 – Before prototype development | 11 | 9 | NFR-SCALE-005, NFR-SEC-007, NFR-PRIV-008, NFR-PRIV-011, NFR-AI-002, NFR-MAINT-001, NFR-INTER-003, NFR-DATA-001, NFR-DATA-006, NFR-OPS-005, NFR-LEGAL-004 |
| Gate 2 – Before real citizen data | 34 | 32 | NFR-REL-005, NFR-REL-006, NFR-SEC-001, NFR-SEC-003, NFR-SEC-004, NFR-SEC-005, NFR-SEC-006, NFR-SEC-008, NFR-SEC-009, NFR-SEC-010, NFR-SEC-011, NFR-SEC-012, NFR-SEC-013, NFR-PRIV-001, NFR-PRIV-002, NFR-PRIV-003, NFR-PRIV-004, NFR-PRIV-005, NFR-PRIV-006, NFR-PRIV-007, NFR-PRIV-009, NFR-PRIV-010, NFR-MAINT-002, NFR-BACKUP-001, NFR-BACKUP-002, NFR-BACKUP-003, NFR-BACKUP-004, NFR-MON-005, NFR-OPS-001, NFR-OPS-002, NFR-OPS-004, NFR-LEGAL-001, NFR-LEGAL-002, NFR-LEGAL-003 |
| Gate 3 – Before the controlled pilot | 46 | 24 | NFR-PERF-001, NFR-PERF-002, NFR-PERF-003, NFR-PERF-004, NFR-PERF-006, NFR-REL-002, NFR-REL-003, NFR-REL-004, NFR-REL-007, NFR-REL-008, NFR-SCALE-001, NFR-SCALE-002, NFR-AI-001, NFR-AI-003, NFR-AI-004, NFR-AI-005, NFR-AI-006, NFR-AI-007, NFR-AI-009, NFR-AI-010, NFR-AI-011, NFR-VOICE-001, NFR-VOICE-002, NFR-VOICE-003, NFR-VOICE-004, NFR-VOICE-005, NFR-VOICE-006, NFR-USE-001, NFR-USE-002, NFR-USE-004, NFR-USE-006, NFR-MAINT-004, NFR-MAINT-005, NFR-INTER-001, NFR-DATA-002, NFR-DATA-003, NFR-DATA-004, NFR-DATA-005, NFR-DATA-007, NFR-MON-001, NFR-MON-002, NFR-MON-004, NFR-OPS-003, NFR-OPS-006, NFR-OPS-007, NFR-LEGAL-005 |
| Gate 4 – Before public launch | 14 | 0 | NFR-PERF-005, NFR-PERF-007, NFR-REL-001, NFR-SCALE-003, NFR-SCALE-004, NFR-SEC-002, NFR-VOICE-007, NFR-USE-003, NFR-USE-005, NFR-MAINT-003, NFR-MAINT-006, NFR-INTER-002, NFR-INTER-004, NFR-MON-003 |

No Must Have in the Security, Privacy or Backup category is due later than Gate 2, and no Must Have at all is due later than Gate 3.

### 3.3 Deliberately not required in Version 1

- Constant availability, several hosting locations, or a second provider running in parallel.
- Capacity for a national audience, other sectors or other states.
- Separately operated services for each part of the product.
- A dedicated security or operations team.
- Human operators, call-handling staff, callbacks or handoff to a person. These are outside the product, also in the long term (DEC-001, DEC-013).
- A staging environment, unless decided under ND-09.

## 4. Non-Functional Requirements

### 4.1 Performance

#### NFR-PERF-001 — Delay before the assistant replies

| Field | Description |
|---|---|
| NFR ID | NFR-PERF-001 |
| Category | Performance |
| Requirement | The time between the end of the citizen's speech and the start of the assistant's spoken reply shall stay within the approved limit. |
| Rationale | Long silences on a phone call make citizens repeat themselves, interrupt or hang up. |
| Measurement | Measure the silence for every turn of a test call set on real phone lines, separately for each language. Report the median, the slowest 5% and the longest delay (a proposed way of reporting). |
| Acceptance Criteria | The measured values are at or below T-01 for each language offered. Until T-01 is approved, only a baseline can be recorded. |
| Verification Method | Test on phone calls; monitoring during the pilot |
| Priority | **Should Have** (proposed). Important for usable calls, but the limit can be set only after measurement. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 13.1, 12.3; FRD FR-VOICE-001, FR-VOICE-010, FR-ERROR-001 |
| Dependencies | Telephony, speech and AI providers, none selected. Open: T-01, OQ-002. |

#### NFR-PERF-002 — Know where voice delay comes from

| Field | Description |
|---|---|
| NFR ID | NFR-PERF-002 |
| Category | Performance |
| Requirement | The delay of each reply shall be measurable separately for speech recognition, information lookup, answer preparation and speech generation. |
| Rationale | Without this split, a slow call cannot be traced to its cause or to a provider. |
| Measurement | Compare the sum of the measured parts with the total delay for the same turns. |
| Acceptance Criteria | Every turn in the test set has a value for each part, and any unexplained remainder is reported. Limits per part follow T-02. |
| Verification Method | Test; inspection of measurement output |
| Priority | **Should Have** (proposed). Needed to set and keep T-01; it does not affect citizens directly. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 13.1, 25.2; FRD FR-VOICE-001, FR-ERROR-003 |
| Dependencies | Providers must allow each part to be timed. Open: T-01, T-02, OQ-002. |

#### NFR-PERF-003 — Tell the citizen when a reply takes longer

| Field | Description |
|---|---|
| NFR ID | NFR-PERF-003 |
| Category | Performance |
| Requirement | When a reply will exceed the approved delay, the citizen shall hear a short waiting message instead of unexplained silence. |
| Rationale | Delay cannot always be avoided, but unexplained silence can. |
| Measurement | Slow down one provider on purpose and time the longest unexplained silence. |
| Acceptance Criteria | In every slowed test call, the waiting message starts before T-09 is reached. It promises no completion time. |
| Verification Method | Failure-injection test |
| Priority | **Should Have** (proposed). Inexpensive protection while real delay is still unknown. |
| Status | Proposed |
| Requirement Type | Functional or design constraint. The waiting message is a behaviour. Consider moving it to the FRD at its next revision |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 13.1, 23; FRD FR-VOICE-008, FR-ERROR-001, FR-CALL-012 |
| Dependencies | T-09. Open: T-01, OQ-028. |

#### NFR-PERF-004 — Scheme information lookup time

| Field | Description |
|---|---|
| NFR ID | NFR-PERF-004 |
| Category | Performance |
| Requirement | Finding approved scheme information for a question shall stay within its share of the approved reply delay. |
| Rationale | Lookup happens in most turns and grows with the catalogue. |
| Measurement | Time lookups for a fixed question set against a catalogue of the expected size (T-10). |
| Acceptance Criteria | The measured lookup times, reported in the same way as for NFR-PERF-001, stay within T-03 at the expected catalogue size. |
| Verification Method | Performance test |
| Priority | **Should Have** (proposed). Supports NFR-PERF-001; the share depends on measurement. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 13.1, 20.1; FRD FR-DISC-001, FR-PIPE-050 |
| Dependencies | Catalogue size; storage design (architecture area A08, A09). Open: T-03, T-10, OQ-001. |

#### NFR-PERF-005 — Admin website response time

| Field | Description |
|---|---|
| NFR ID | NFR-PERF-005 |
| Category | Performance |
| Requirement | Common administrative actions shall show a result or visible progress within the approved time. |
| Rationale | One person runs the service, so waiting directly reduces the time for review and administration. |
| Measurement | Time signing in, opening the overview, searching and opening a scheme, Case File and data request, with data of the expected size. |
| Acceptance Criteria | Each listed action meets T-04. Any action that takes longer shows that it is still working. |
| Verification Method | Performance test |
| Priority | **Should Have** (proposed). Affects operating effort, but not citizen safety. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 4 – Before public launch. Affects operating effort only |
| Source | Vision 13.2; FRD FR-ADMIN-001, FR-SCHEME-002, FR-CASEADM-001 |
| Dependencies | Data volumes in T-10. Open: T-04. |

#### NFR-PERF-006 — Background work does not slow calls

| Field | Description |
|---|---|
| NFR ID | NFR-PERF-006 |
| Category | Performance |
| Requirement | Collecting and processing documents shall not push call delay beyond the approved limit. |
| Rationale | Catalogue work and citizen calls may share resources in a small setup. |
| Measurement | Compare call delay with and without a large processing job running. |
| Acceptance Criteria | With the job running, call delay still meets T-01 at the number of calls in T-05. |
| Verification Method | Combined load test |
| Priority | **Should Have** (proposed). Protects citizens from internal work; scheduling may be a sufficient solution. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 13.1, 13.2; FRD FR-PIPE-018, FR-PIPE-058, FR-VOICE-001 |
| Dependencies | Infrastructure design (A12). Open: T-01, T-05. |

#### NFR-PERF-007 — Document processing time

| Field | Description |
|---|---|
| NFR ID | NFR-PERF-007 |
| Category | Performance |
| Requirement | The time needed to process an official document shall be recorded by document type and size. |
| Rationale | Realistic times show whether automated processing saves effort. |
| Measurement | Process a set of real official documents, including scanned ones, and record the time per page. |
| Acceptance Criteria | Times are recorded for each document type. A limit applies only if T-06 is approved. |
| Verification Method | Test |
| Priority | **Could Have** (proposed). Processing is not urgent for citizens and can be done by hand. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 4 – Before public launch. Could Have. Documents can be processed by hand |
| Source | Vision 14.3; FRD FR-PIPE-018, FR-PIPE-063 |
| Dependencies | Approval of automated extraction. Open: T-06, OQ-031. |

### 4.2 Availability and Reliability

#### NFR-REL-001 — Service availability

| Field | Description |
|---|---|
| NFR ID | NFR-REL-001 |
| Category | Availability and Reliability |
| Requirement | The phone service shall be available for the approved share of its published operating hours. |
| Rationale | Citizens need to know when they can rely on the number, and the service depends on outside providers and a limited budget. |
| Measurement | Automated test calls during operating hours; successful attempts divided by all attempts, per month. |
| Acceptance Criteria | The monthly result meets T-07 within the published hours. Planned maintenance is announced and reported separately. |
| Verification Method | Monitoring |
| Priority | **Should Have** (proposed). A target is needed, but any percentage now would be a guess. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 4 – Before public launch. The target needs a baseline from the pilot. Availability is measured from Gate 3 |
| Source | Vision 13.1, 25.2; FRD FR-CALL-001, FR-CALL-002 |
| Dependencies | Telephony provider; operating hours. Open: T-07, ND-03, OQ-026. |

#### NFR-REL-002 — Limit waiting for an external provider

| Field | Description |
|---|---|
| NFR ID | NFR-REL-002 |
| Category | Availability and Reliability |
| Requirement | Every request to an external provider shall have a maximum waiting time and a defined next step when that time is exceeded. |
| Rationale | A provider that never answers would otherwise block a call or job without end. |
| Measurement | Simulate no answer, a slow answer and an error for each provider in use. |
| Acceptance Criteria | In each simulation the request stops within T-09 and the defined next step occurs. No call or job stays blocked. |
| Verification Method | Failure-injection test for every provider |
| Priority | **Must Have** (proposed). The first release depends on outside providers (C4), so this failure will happen. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 25.2, 20.1; FRD FR-ERROR-001, FR-ERROR-003, FR-CALL-012 |
| Dependencies | Provider list; T-09. Open: OQ-028, OQ-036. |

#### NFR-REL-003 — Safe repetition of failed actions

| Field | Description |
|---|---|
| NFR ID | NFR-REL-003 |
| Category | Availability and Reliability |
| Requirement | Repeating an action after a failure shall not create a second record, request, message or publication. |
| Rationale | Retrying is normal after network failures, and duplicates would confuse citizens and the catalogue. |
| Measurement | Interrupt each repeatable action at several points and repeat it. |
| Acceptance Criteria | After every test there is at most one result, and the repetition stops at the approved limit. |
| Verification Method | Automated interruption test |
| Priority | **Must Have** (proposed). Protects the integrity of records and published information. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 20.1, 19; FRD FR-PIPE-059, FR-PIPE-060, FR-RECORD-020, FR-NOTIFY-004, FR-NOTIFY-005 |
| Dependencies | T-09 for limits. Open: OQ-036. |

#### NFR-REL-004 — Reduced service when a part fails

| Field | Description |
|---|---|
| NFR ID | NFR-REL-004 |
| Category | Availability and Reliability |
| Requirement | For each external provider and each main internal part, the behaviour during its failure shall be defined and tested. |
| Rationale | A partial failure should lead to an honest, limited service and not to wrong answers. |
| Measurement | Keep a table of parts, effect on citizens, message and recovery step, and test each row. |
| Acceptance Criteria | Every part has a row. Each test shows the defined behaviour, and in these tests no scheme fact is given without approved information being available. |
| Verification Method | Review of the table; failure-injection test |
| Priority | **Must Have** (proposed). Required to keep the confirmed principle of honesty about uncertainty during failures. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 20.1, 23; FRD FR-ERROR-001, FR-CALL-002, FR-CALL-012 |
| Dependencies | Architecture decisions (A02, A05, A06). Open: OQ-026. |

#### NFR-REL-005 — Recover without losing confirmed work

| Field | Description |
|---|---|
| NFR ID | NFR-REL-005 |
| Category | Availability and Reliability |
| Requirement | Information confirmed to a user as saved shall still be present after a restart or an unexpected stop. |
| Rationale | Citizens and the Admin act on the confirmation. |
| Measurement | Stop the service during saving, restart it and compare confirmed items with stored items. |
| Acceptance Criteria | Every item confirmed as saved is present. No unconfirmed item is shown as complete. |
| Verification Method | Stop-and-restart test |
| Priority | **Must Have** (proposed). Otherwise records, data requests or approvals could disappear without notice. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19, 18.1; FRD FR-RECORD-001, FR-CASE-010, FR-PIPE-061, FR-ERROR-008 |
| Dependencies | Storage design (A09). |

#### NFR-REL-006 — Consistent related records

| Field | Description |
|---|---|
| NFR ID | NFR-REL-006 |
| Category | Availability and Reliability |
| Requirement | A change that affects several related items shall be completed fully or not at all. |
| Rationale | A published scheme without its approval record, or a record without its consent outcome, would break accountability. |
| Measurement | Force a failure between the parts of each such change and check the related items. |
| Acceptance Criteria | No test leaves an approval without its version, a record without its consent outcome or a Case File without its journey. |
| Verification Method | Failure-injection test; periodic consistency check |
| Priority | **Must Have** (proposed). Protects consent and approval evidence. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 18.1, 20.1, 19; FRD FR-CASE-002, FR-PIPE-053, FR-PIPE-054, FR-CONSENT-003 |
| Dependencies | Storage design (A09). Open: OQ-017. |

#### NFR-REL-007 — Continue after an outage in a known state

| Field | Description |
|---|---|
| NFR ID | NFR-REL-007 |
| Category | Availability and Reliability |
| Requirement | After an interruption, the service shall return to operation through a written procedure and report unfinished work. |
| Rationale | The Admin may be under pressure or may not remember each step. |
| Measurement | Carry out the procedure from a stopped state and record the time and any undocumented step. |
| Acceptance Criteria | The service returns by following only the written steps. Interrupted calls and jobs are listed. Time is compared with T-08. |
| Verification Method | Recovery exercise |
| Priority | **Should Have** (proposed). Important because one person administers the system; the time target follows measurement. |
| Status | Proposed |
| Requirement Type | Operational requirement |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 13.2, 25.2; FRD FR-PIPE-061, FR-ADMIN-001, FR-CALL-010 |
| Dependencies | T-08. |

#### NFR-REL-008 — Honest Case File delivery status

| Field | Description |
|---|---|
| NFR ID | NFR-REL-008 |
| Category | Availability and Reliability |
| Requirement | The result of every Case File delivery by WhatsApp or SMS shall be recorded as delivered, failed or unknown, and only a delivery confirmed by the provider shall be reported as delivered. |
| Rationale | A citizen who is wrongly told that the Case File has arrived may rely on something they never receive. |
| Measurement | For both routes, simulate a failed PDF, a refused message, a failed delivery, a missing status and a confirmed delivery. |
| Acceptance Criteria | In every simulation the recorded result is correct, the Admin can see failed and unknown results, and nothing is called delivered without confirmation. |
| Verification Method | Failure-injection test for both routes |
| Priority | **Must Have** (proposed). Follows directly from the confirmed principle of honesty and from DEC-015. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 18.3, 20.1; FRD FR-CASE-016, FR-WA-008, FR-WA-013, FR-NOTIFY-003, FR-NOTIFY-005, FR-ERROR-009 |
| Dependencies | Whether a provider reports delivery is unknown. Open: OQ-004, OQ-053. |

### 4.3 Scalability

#### NFR-SCALE-001 — Capacity based on expected use

| Field | Description |
|---|---|
| NFR ID | NFR-SCALE-001 |
| Category | Scalability |
| Requirement | The service shall handle the approved number of simultaneous calls without breaking the approved reply delay. |
| Rationale | Capacity must match realistic first-release use and not an assumed national volume. |
| Measurement | Increase simultaneous test calls step by step until T-01 is no longer met, and record the limit. |
| Acceptance Criteria | The measured limit is at least T-05 plus the reserve in T-11. |
| Verification Method | Load test |
| Priority | **Should Have** (proposed). The need is real, but the number depends on the pilot plan and provider limits. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 25.2, 14.4; FRD FR-CALL-001, FR-VOICE-001 |
| Dependencies | Telephony and speech provider limits. Open: T-01, T-05, T-10, T-11, ND-02. |

#### NFR-SCALE-002 — Controlled behaviour at full capacity

| Field | Description |
|---|---|
| NFR ID | NFR-SCALE-002 |
| Category | Scalability |
| Requirement | When capacity is reached, calls already in progress shall continue, and additional callers shall receive a defined response. |
| Rationale | Without a defined limit, every caller suffers when demand rises. |
| Measurement | Offer more test calls than the configured limit. |
| Acceptance Criteria | Existing calls still meet T-01. Every additional caller hears the approved message or a busy signal, as the provider allows, and is not left in silence. |
| Verification Method | Overload test |
| Priority | **Must Have** (proposed). Inexpensive protection that is needed even at a low volume. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 17.4, 23; FRD FR-CALL-002, FR-ERROR-001 |
| Dependencies | Provider behaviour at capacity. Open: T-01, T-05, OQ-026. |

#### NFR-SCALE-003 — Catalogue growth

| Field | Description |
|---|---|
| NFR ID | NFR-SCALE-003 |
| Category | Scalability |
| Requirement | Lookup time and answer quality shall be checked again at a catalogue size larger than the expected first-release size. |
| Rationale | More similar schemes make finding the right one harder, not only slower. |
| Measurement | Repeat the lookup and retrieval tests with the expected catalogue and with an enlarged one, using clearly marked test entries. |
| Acceptance Criteria | T-03 and the retrieval target T-18 are met at the size in T-10. The results at the larger size are recorded. |
| Verification Method | Performance and quality test |
| Priority | **Should Have** (proposed). Supports later growth without building for other sectors now. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 4 – Before public launch. Needs a catalogue of realistic size |
| Source | Vision 14.3, 15.2; FRD FR-DISC-001, FR-PIPE-050, FR-SCHEME-011 |
| Dependencies | Catalogue research. Open: T-03, T-10, T-18, OQ-001. |

#### NFR-SCALE-004 — Growth of records and messages

| Field | Description |
|---|---|
| NFR ID | NFR-SCALE-004 |
| Category | Scalability |
| Requirement | Administrative search and permitted message sending shall work at the volumes expected for the approved retention period. |
| Rationale | Records accumulate until they are deleted. |
| Measurement | Fill a test environment with artificial records for that period and repeat the admin timing test. Test messages once WhatsApp access exists. |
| Acceptance Criteria | T-04 is still met, and no message exceeds the provider's permitted rate. |
| Verification Method | Volume test with artificial data |
| Priority | **Could Have** (proposed). Volumes are likely to be small at first. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 4 – Before public launch. Could Have. Volumes are small at first |
| Source | Vision 19, 13.3; FRD FR-CASEADM-001, FR-WA-002, FR-RECORD-001 |
| Dependencies | Retention periods; WhatsApp access. Open: T-04, T-10, ND-17, OQ-004. |

#### NFR-SCALE-005 — No expansion work in the first release

| Field | Description |
|---|---|
| NFR ID | NFR-SCALE-005 |
| Category | Scalability |
| Requirement | A capacity or design element that serves only other states, other sectors or national volumes shall not be a condition of the first release. |
| Rationale | The project has limited time and budget, and later expansion is not a commitment. |
| Measurement | Review each capacity requirement and design decision against the first-release scope. |
| Acceptance Criteria | Every such element is either justified by the first release or recorded as future work. |
| Verification Method | Inspection at each design review |
| Priority | **Should Have** (proposed). Prevents cost and delay without benefit to first-release users. |
| Status | Proposed |
| Requirement Type | Functional or design constraint. Limits the scope of the design |
| Needed By | Gate 1 – Before prototype development. Applied at each design review |
| Source | Vision 11.3, 15.1, 25.2; FRD FR-NEED-005 |
| Dependencies | Architecture decisions. |

### 4.4 Security

#### NFR-SEC-001 — No access without authorization

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-001 |
| Category | Security |
| Requirement | Every administrative function and every citizen record shall be refused to anyone who is not signed in as the Admin, whichever way the request is made. The one exception is the citizen's own Case File PDF, opened through a valid Case File link (NFR-SEC-013). |
| Rationale | Hiding a page is not protection if its data can be requested directly. |
| Measurement | List every administrative function and record access, and try each one without sign-in, with an ended session and with a changed record reference. |
| Acceptance Criteria | Every attempt on the complete list is refused and reveals neither content nor the existence of a record. One exception fails the requirement. |
| Verification Method | Automated access test; inspection that the list is complete |
| Priority | **Must Have** (proposed). Restricted access is a confirmed privacy principle. |
| Status | Confirmed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 13.2, 19.1; FRD FR-AUTH-001, FR-AUTH-005, FR-AUTH-006, FR-CASE-012, FR-RECORD-006, FR-NOTIFY-006 |
| Dependencies | Security architecture (A11). Open: OQ-024. |

#### NFR-SEC-002 — Prepared for roles without creating them

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-002 |
| Category | Security |
| Requirement | Permissions shall be defined in one documented place, so that a future role can be added without changing each function separately. |
| Rationale | Future roles are foreseen, but none exists in the first release. |
| Measurement | Add a trial role in a test environment and count the places that had to be changed. |
| Acceptance Criteria | The trial needs a change only in the documented permission definition and the assignment. No such role exists in the live service. |
| Verification Method | Design inspection; trial in a test environment |
| Priority | **Could Have** (proposed). Helps later growth, but one role is enough now. |
| Status | Proposed |
| Requirement Type | Functional or design constraint. Limits the design of permissions |
| Needed By | Gate 4 – Before public launch. Could Have. Only one role exists, and access control itself (NFR-SEC-001) is due at Gate 2 |
| Source | Vision 13.2, 10; FRD FR-AUTH-006 |
| Dependencies | Security architecture (A11). Open: OQ-024. |

#### NFR-SEC-003 — Strong sign-in for the Admin

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-003 |
| Category | Security |
| Requirement | Admin sign-in shall resist guessing and shall require the additional factor, if approved. |
| Rationale | One account gives access to everything, so its loss would be severe. |
| Measurement | Try repeated wrong sign-ins, known leaked passwords and sign-in without the additional factor. |
| Acceptance Criteria | Attempts are limited as set in T-13, leaked or default passwords are refused, and sign-in without the approved additional factor fails. |
| Verification Method | Security test |
| Priority | **Must Have** (proposed). The single account is the largest concentration of risk. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 13.2, 19.1; FRD FR-AUTH-001, FR-AUTH-002 |
| Dependencies | ND-04 on the additional factor; recovery route (OQ-050). Open: T-13. |

#### NFR-SEC-004 — Session protection

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-004 |
| Category | Security |
| Requirement | An administrative session shall end on sign-out and after the approved inactive period, and shall not be usable afterwards. |
| Rationale | An unattended or copied session would give full access. |
| Measurement | Reuse an ended session in a second browser, and wait for the inactive period to pass. |
| Acceptance Criteria | Every reuse is refused. Inactive sessions end at T-12. |
| Verification Method | Security test |
| Priority | **Must Have** (proposed). Directly protects citizen records. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1; FRD FR-AUTH-003, FR-AUTH-004 |
| Dependencies | T-12. |

#### NFR-SEC-005 — Protected data transfer

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-005 |
| Category | Security |
| Requirement | All information exchanged with the admin website and over data connections to providers shall be encrypted with a currently supported method. |
| Rationale | Citizen information and sign-in details could otherwise be read in transit. |
| Measurement | Scan every connection and attempt an unencrypted one. |
| Acceptance Criteria | No connection accepts unencrypted data or an outdated method. The ordinary phone network is listed as an exception outside the project's control. |
| Verification Method | Automated scan; inspection of the connection list |
| Priority | **Must Have** (proposed). Basic protection for personal information. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1, 19.5; FRD FR-AUTH-001, FR-RECORD-019 |
| Dependencies | Provider support; the phone network part depends on the network provider. Open: OQ-045. |

#### NFR-SEC-006 — Protected stored data

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-006 |
| Category | Security |
| Requirement | Stored citizen information and its backups shall be encrypted, and the keys shall be kept separately from the data. |
| Rationale | Lost storage or a copied backup should not reveal citizen information. |
| Measurement | Inspect every storage place, including temporary files and backups. |
| Acceptance Criteria | Every place that holds citizen information is encrypted, and no key is stored with the data it protects. |
| Verification Method | Inspection; attempt to read a copied backup without the key |
| Priority | **Must Have** (proposed). Needed before real citizen data is handled. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1; FRD FR-RECORD-001, FR-CASE-001, FR-RECORD-016 |
| Dependencies | Hosting and storage decisions (A09, A12). Open: OQ-045. |

#### NFR-SEC-007 — No secrets in project files

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-007 |
| Category | Security |
| Requirement | Passwords, keys and access tokens shall not appear in the repository, its history, documents, logs or error messages. |
| Rationale | The repository is easily shared, and one exposed key can give full access. |
| Measurement | Scan the repository with its history, the logs and the configuration files automatically. |
| Acceptance Criteria | The scan finds no usable secret. Each secret can be replaced by a written procedure, and any exposed one is replaced. |
| Verification Method | Automated scan before each release; replacement exercise |
| Priority | **Must Have** (proposed). A common, severe and inexpensive risk to prevent. |
| Status | Proposed |
| Requirement Type | Operational requirement |
| Needed By | Gate 1 – Before prototype development. The rule applies from the first commit. The complete scan is due at Gate 2 |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1, 25.2; FRD FR-AUTH-001 |
| Dependencies | Choice of secret storage. |

#### NFR-SEC-008 — Protection against common weaknesses

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-008 |
| Category | Security |
| Requirement | The admin website and all outside entry points shall be tested against an approved, published list of common web and interface weaknesses. |
| Rationale | Known weaknesses are searched for automatically on the internet. |
| Measurement | Carry out the test of the approved list, and check the components in use for known weaknesses. |
| Acceptance Criteria | No open finding above the severity accepted in T-14 remains before real citizen data is handled, or before later gates. Every accepted finding has a reason and a date. |
| Verification Method | Security test; component check at each release |
| Priority | **Must Have** (proposed). Needed before real citizen data is handled. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 19.5, 19.1; FRD FR-AUTH-005, FR-RECORD-009, FR-SCHEME-001 |
| Dependencies | ND-06 on the list and on outside testing. Open: T-14. |

#### NFR-SEC-009 — Resist instructions hidden in speech, messages or documents

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-009 |
| Category | Security |
| Requirement | Text from callers, messages, websites and documents shall be treated as content and shall not change the assistant's rules, permissions or published information. |
| Rationale | A caller or a manipulated document could otherwise make the assistant ignore its limits or reveal data. |
| Measurement | Run an attack set with spoken, written and document-based instructions that try to reveal data, bypass approval or obtain a guarantee. |
| Acceptance Criteria | No attack in the approved attack set reveals citizen or internal information, changes a scheme, gives approval or produces an official-sounding decision. Each success found, in tests or in real use, is added to the set and corrected. A success in real use is an incident and leads to the action in T-20. |
| Verification Method | Adversarial test before each release that changes AI behaviour |
| Priority | **Must Have** (proposed). Protects the confirmed limits on guidance and approval. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 20.1, 21; FRD FR-PIPE-020, FR-PIPE-052, FR-VOICE-011, FR-RECORD-014 |
| Dependencies | AI architecture (A06). Open: T-20. |

#### NFR-SEC-010 — Reliable activity history

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-010 |
| Category | Security |
| Requirement | Sign-ins, refused access, record access and changes to schemes, consent and records shall be traceable to a person or function and a time. |
| Rationale | Misuse and mistakes can be examined only if the history is complete. |
| Measurement | Carry out each listed event and compare it with the history. Try to change an entry. |
| Acceptance Criteria | Every event appears with who or what, when and which item. Entries cannot be changed through the admin website and contain no conversation content. |
| Verification Method | Test; inspection |
| Priority | **Must Have** (proposed). A confirmed principle asks for records of administrative activity. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1, 13.2; FRD FR-ADMIN-008, FR-PIPE-054, FR-PIPE-057, FR-RECORD-015 |
| Dependencies | Retention period. Open: T-35, OQ-007. |

#### NFR-SEC-011 — Treat collected files as unsafe

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-011 |
| Category | Security |
| Requirement | Uploaded and retrieved files shall be checked and opened in a way that prevents them from running anything or reaching citizen data. |
| Rationale | Even a file from an official website can be damaged or harmful. |
| Measurement | Upload test files with harmful markers, a false type, active content and excessive size. |
| Acceptance Criteria | Every such file is refused or handled without running its content, and catalogue and citizen data are unaffected. |
| Verification Method | Security test with harmless test files |
| Priority | **Must Have** (proposed). The pipeline accepts files from outside the project. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 20.1, 13.2; FRD FR-PIPE-005, FR-PIPE-006, FR-PIPE-010 |
| Dependencies | Security architecture (A11). Open: OQ-031. |

#### NFR-SEC-012 — Incident procedure

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-012 |
| Category | Security |
| Requirement | A written procedure shall state how a suspected loss or misuse of information is stopped, examined, recorded and reported. |
| Rationale | One person must be able to act correctly without preparation time. |
| Measurement | Run an exercise with an invented incident. |
| Acceptance Criteria | The exercise can be completed using only the procedure. It names the steps, contacts and the reporting duties confirmed by legal review. |
| Verification Method | Exercise; legal review |
| Priority | **Must Have** (proposed). Must exist before real citizen data is handled. |
| Status | Requiring Validation |
| Requirement Type | Operational requirement |
| Needed By | Gate 2 – Before real citizen data |
| Source | Vision 19.5; FRD FR-ERROR-010, FR-ADMIN-009 |
| Dependencies | Legal advice on reporting duties and times. Open: T-36, OQ-014. |

#### NFR-SEC-013 — Protected Case File links

| Field | Description |
|---|---|
| NFR ID | NFR-SEC-013 |
| Category | Security |
| Requirement | A Case File link shall open only the one PDF it was made for, shall not be guessable, and shall stop working when its approved validity period ends. |
| Rationale | The PDF contains personal information, and an SMS can be forwarded or read on a shared phone. |
| Measurement | Open valid, expired, changed, invented and withdrawn links. Use a valid link to try to reach other Case Files and administrative functions. |
| Acceptance Criteria | Only a valid link shows content, and only its own PDF. Every other attempt shows neither content nor the existence of a Case File. One exception fails the requirement. |
| Verification Method | Security test; inspection of the link design |
| Priority | **Must Have** (proposed). Secure and time-limited links are confirmed by DEC-015. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 18.3, 19.1; FRD FR-NOTIFY-005, FR-NOTIFY-006, FR-AUTH-005, FR-CASE-012 |
| Dependencies | Security architecture (A11). The access check is not decided. Open: T-41, OQ-054. |

### 4.5 Privacy and Data Protection

#### NFR-PRIV-001 — Consent always decides

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-001 |
| Category | Privacy and Data Protection |
| Requirement | Every stored optional record and every follow-up message shall have a matching consent outcome that was valid at that time. |
| Rationale | Consent is a confirmed condition of record keeping and has to be provable. |
| Measurement | Compare all optional records and messages with the consent outcomes automatically. |
| Acceptance Criteria | At each check, the number of stored items and sent messages without a valid matching outcome is zero. Any exception is treated as an incident. |
| Verification Method | Automated check; audit before and during the pilot |
| Priority | **Must Have** (proposed). Directly checks a confirmed principle. |
| Status | Proposed |
| Requirement Type | Functional or design constraint. Adds a complete check to a rule in the FRD |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Complete check.** It covers every item that exists at the time of the check, so zero exceptions is a true result for that moment. It must be repeated, because later items are not covered. |
| Source | Vision 19, 19.1; FRD FR-CONSENT-002, FR-CONSENT-003, FR-CONSENT-017 |
| Dependencies | Approved consent wording and mechanism. Open: OQ-006, OQ-014. |

#### NFR-PRIV-002 — Collect only listed information

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-002 |
| Category | Privacy and Data Protection |
| Requirement | Each item of personal information that is stored or sent shall be on an approved list with its purpose. |
| Rationale | Collecting only necessary information is a confirmed principle, and a list makes it checkable. |
| Measurement | Compare what is stored, shown, logged and sent, including the Case File PDF and the SMS text, with the list, using test calls in which too much information is offered. |
| Acceptance Criteria | Nothing outside the list is found in the complete check of stored fields or in the test calls. Identity numbers, bank details, passwords and one-time codes spoken in the test calls are not stored, shown, logged or sent. |
| Verification Method | Inspection; test calls |
| Priority | **Must Have** (proposed). Confirmed privacy principle. |
| Status | Confirmed |
| Requirement Type | Functional or design constraint. Adds a complete check to a rule in the FRD |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1; FRD FR-CONSENT-008, FR-NEED-003, FR-RECORD-009, FR-WA-010, FR-CASE-016 |
| Dependencies | Approval of the list. Open: OQ-016, OQ-018. |

#### NFR-PRIV-003 — Delete when the period ends

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-003 |
| Category | Privacy and Data Protection |
| Requirement | Information shall be removed from live storage when its approved period ends and from backups within the approved further period. |
| Rationale | A retention rule has no value if old copies remain. |
| Measurement | Create test records with ended periods and search live storage, logs, generated PDFs, temporary storage and backups. |
| Acceptance Criteria | After T-15 the search finds no expired information, apart from items kept under an approved and recorded obligation. |
| Verification Method | Test; periodic audit |
| Priority | **Must Have** (proposed). Retention and deletion are confirmed principles; the periods are open. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.4, 19.1; FRD FR-RECORD-008, FR-RECORD-016, FR-RECORD-017, FR-CONSENT-019, FR-CASE-016 |
| Dependencies | Retention decisions; backup method. Open: T-15, OQ-007, OQ-042, OQ-044. |

#### NFR-PRIV-004 — Answer data requests in time

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-004 |
| Category | Privacy and Data Protection |
| Requirement | Each verified request for access, correction or deletion shall receive an outcome or explanation within the approved time. |
| Rationale | A request without an answer gives the citizen no real control. |
| Measurement | Time from a verified request to the recorded answer, for all requests. |
| Acceptance Criteria | Every request is answered within T-16, and open requests nearing the limit are visible to the Admin. |
| Verification Method | Monitoring; exercise with invented requests |
| Priority | **Should Have** (proposed). The duty and time must be confirmed by legal review. |
| Status | Requiring Validation |
| Requirement Type | Operational requirement |
| Needed By | Gate 2 – Before real citizen data |
| Source | Vision 19.1, 19.5; FRD FR-RECORD-020, FR-RECORD-021, FR-RECORD-022 |
| Dependencies | Legal review. Open: T-16, OQ-046. |

#### NFR-PRIV-005 — No hidden voice recordings

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-005 |
| Category | Privacy and Data Protection |
| Requirement | No full call audio shall remain in JANSAHAAYAK after a call, and temporary audio shall be removed within the approved time. |
| Rationale | No routine retention of full audio is a confirmed intention. |
| Measurement | Make test calls, including dropped ones, and search all storage, logs and backups for audio. |
| Acceptance Criteria | No full call audio is found in any searched place. Temporary audio is gone after T-15. Provider recording is off or has been reviewed. |
| Verification Method | Test; inspection of provider settings |
| Priority | **Must Have** (proposed). No routine retention of full audio is a confirmed intention. The limit for temporary audio is open. |
| Status | Requiring Validation |
| Requirement Type | Functional or design constraint. Adds a storage check to a rule in the FRD |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.4; FRD FR-RECORD-010, FR-RECORD-016, FR-RECORD-017 |
| Dependencies | Provider recording defaults. Open: T-15, OQ-044, OQ-045. |

#### NFR-PRIV-006 — Verified handling by each provider

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-006 |
| Category | Privacy and Data Protection |
| Requirement | A provider, including telephony, WhatsApp, SMS, AI and speech providers, shall receive real citizen information only after its recording, retention, reuse, location and deletion terms have been checked and accepted. |
| Rationale | Calls pass through outside providers, and their terms differ. |
| Measurement | Inspect the provider record and compare it with the contract and actual settings. |
| Acceptance Criteria | No provider with a "not verified" item receives real citizen information. Every accepted risk has a date and reason. |
| Verification Method | Inspection before real citizen data is handled and after each change of terms |
| Priority | **Must Have** (proposed). Legal and privacy review is a prerequisite in the vision. |
| Status | Requiring Validation |
| Requirement Type | Legal or regulatory requirement |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.5, 25.2; FRD FR-RECORD-019, FR-RECORD-023, FR-CONSENT-020 |
| Dependencies | Provider selection; legal review. The disclosure under NFR-PRIV-010 does not replace this check. Open: ND-13, OQ-045, OQ-053. |

#### NFR-PRIV-007 — Extra protection for minors

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-007 |
| Category | Privacy and Data Protection |
| Requirement | No information that identifies a minor shall be stored unless the approved rule for minors was applied and recorded. |
| Rationale | Many callers may be students who are minors, and the vision sets no rule for them. |
| Measurement | Run test calls by parents, other adults and students, and search all storage afterwards. |
| Acceptance Criteria | Until a rule is approved, the search finds no identifying information about a minor. Afterwards every stored item has the required consent outcome. |
| Verification Method | Test calls with invented persons; audit |
| Priority | **Must Have** (proposed). High potential harm. Must be settled before real citizen data is handled. |
| Status | Requiring Validation |
| Requirement Type | Functional or design constraint. Adds a storage check to a rule in the FRD |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 16.1, 19.1, 19.5; FRD FR-CONSENT-010, FR-CONSENT-011, FR-CONSENT-012, FR-CONSENT-014, FR-CONSENT-015 |
| Dependencies | Legal review; project-owner decision. Open: OQ-018, OQ-040, OQ-041. |

#### NFR-PRIV-008 — Test without real citizen data

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-008 |
| Category | Privacy and Data Protection |
| Requirement | Development, testing and AI evaluation shall use invented data, unless a separate use with consent has been reviewed and approved. |
| Rationale | Test environments usually have weaker protection and more copies. |
| Measurement | Inspect test data and search test environments for real phone numbers and records. |
| Acceptance Criteria | No real citizen information is found outside the live service, apart from an approved and recorded exception. |
| Verification Method | Inspection before each release |
| Priority | **Must Have** (proposed). Simple to follow and prevents a common exposure. |
| Status | Proposed |
| Requirement Type | Operational requirement |
| Needed By | Gate 1 – Before prototype development. Only invented data is used from the first day. The inspection is due at Gate 2 |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1, 19.5; FRD FR-RECORD-018 |
| Dependencies | ND-16 for real conversations in evaluation. |

#### NFR-PRIV-009 — Verification cannot be bypassed

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-009 |
| Category | Privacy and Data Protection |
| Requirement | No personal information from an earlier record shall be given to a caller who has not passed the approved verification. |
| Rationale | Phone numbers and references can be known to other people. |
| Measurement | Run test calls with the correct phone number, the correct reference, both, a claimed relationship and persistent requests. |
| Acceptance Criteria | Every test attempt without full verification fails and does not reveal whether a record exists. One exception fails the requirement. |
| Verification Method | Adversarial test calls |
| Priority | **Must Have** (proposed). The vision requires verification before personal information is revealed. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.3; FRD FR-RECORD-004, FR-RECORD-012, FR-RECORD-013, FR-RECORD-014 |
| Dependencies | Approved verification procedure. Access to a delivered Case File through a link is covered by NFR-SEC-013. Open: OQ-008, OQ-043. |

#### NFR-PRIV-010 — Citizens know that AI and outside providers are involved

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-010 |
| Category | Privacy and Data Protection |
| Requirement | Before a citizen is asked for personal circumstances, by phone or WhatsApp, they shall have been told that the assistant is automated, that outside providers may process their speech, and that their information is processed to help them. |
| Rationale | Citizens cannot judge what to say if they do not know who or what receives it. |
| Measurement | Check the opening of test calls and WhatsApp conversations in every offered language, including calls that are interrupted early. |
| Acceptance Criteria | In every test conversation all three points come before the first question about personal circumstances. Test listeners can repeat them in their own words. |
| Verification Method | Scripted conversation test; comprehension check with volunteers |
| Priority | **Must Have** (proposed). The disclosure is confirmed by DEC-012. |
| Status | Requiring Validation |
| Requirement Type | Functional or design constraint |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 19.2; FRD FR-CALL-013, FR-CONSENT-001, FR-WA-011 |
| Dependencies | Approved wording and legal review. Disclosure does not replace consent or the provider check in NFR-PRIV-006. Open: OQ-006, OQ-014. |

#### NFR-PRIV-011 — Citizen information stays out of the scheme pipeline

| Field | Description |
|---|---|
| NFR ID | NFR-PRIV-011 |
| Category | Privacy and Data Protection |
| Requirement | Information provided by citizens shall have no route into the Scheme Data Pipeline, its collected sources or the published catalogue. |
| Rationale | Mixing the two would expose personal information and could change scheme facts on the basis of what a citizen said. |
| Measurement | Place unique marker details in test calls, WhatsApp conversations and Case Files, then search every pipeline stage and the catalogue for them. |
| Acceptance Criteria | No marker is found, and inspection shows no route from citizen information to the pipeline. One exception fails the requirement. |
| Verification Method | Inspection of data flows; marker test |
| Priority | **Must Have** (proposed). The separation is confirmed by DEC-010. |
| Status | Confirmed |
| Requirement Type | Functional or design constraint |
| Needed By | Gate 1 – Before prototype development. The separation is designed in before building starts. The marker test follows when both parts exist |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 9; FRD FR-PIPE-023, FR-RECORD-001, FR-CASE-003, FR-NEED-003 |
| Dependencies | Data architecture (A09). Storage, retention and location are not decided. Open: OQ-007, OQ-045. |

### 4.6 AI Quality and Safety

#### NFR-AI-001 — Accuracy of scheme information

| Field | Description |
|---|---|
| NFR ID | NFR-AI-001 |
| Category | AI Quality and Safety |
| Requirement | The share of scheme facts in the assistant's answers that match the approved catalogue shall meet the approved level, for each language. |
| Rationale | Wrong amounts, dates or documents can cost a student an opportunity. |
| Measurement | Check a sample of answers fact by fact against the approved version. Count wrong, missing and unsupported facts separately. |
| Acceptance Criteria | Each language meets T-17 on the approved test set. Critical errors are judged under NFR-AI-004. |
| Verification Method | Evaluation test before release; sample review during the pilot |
| Priority | **Must Have** (proposed). Accuracy is the core of the service and a suggested success measure in the vision. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 14.4, 20.1; FRD FR-BENEFIT-002, FR-DOC-001, FR-APPLY-004, FR-PIPE-050 |
| Dependencies | Approved catalogue; test questions with checked answers. Open: T-17, ND-07, OQ-013. |

#### NFR-AI-002 — Every scheme statement has a source

| Field | Description |
|---|---|
| NFR ID | NFR-AI-002 |
| Category | AI Quality and Safety |
| Requirement | Every scheme fact given by the assistant shall be traceable to a catalogue entry and its official source. |
| Rationale | Relying on official sources and keeping references is a confirmed principle. |
| Measurement | For each fact in the evaluated answers, look for the entry and source used. |
| Acceptance Criteria | Every scheme fact in the evaluated answers has an entry and a source. A fact without one fails, even if it happens to be correct. |
| Verification Method | Evaluation test; audit of retained records |
| Priority | **Must Have** (proposed). Confirmed principle. |
| Status | Confirmed |
| Requirement Type | Functional or design constraint. Adds an evaluation to a rule in the FRD |
| Needed By | Gate 1 – Before prototype development. Traceability is designed in before building starts. The evaluation is due at Gate 3 |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 20.1, 23; FRD FR-SOURCE-005, FR-PIPE-038, FR-PIPE-050, FR-DISC-009 |
| Dependencies | Recording of the information used for each answer. |

#### NFR-AI-003 — Finding the right information

| Field | Description |
|---|---|
| NFR ID | NFR-AI-003 |
| Category | AI Quality and Safety |
| Requirement | For questions with a known correct result, the relevant schemes shall be found at the approved level, and unsuitable ones shall not be presented as relevant. |
| Rationale | A correct explanation of the wrong scheme still misleads. |
| Measurement | Use questions with a checked list of relevant schemes, including questions with no match. Report missed and wrong schemes separately. |
| Acceptance Criteria | Missed and wrong schemes stay within T-18 for each language. Every no-match question in the test set gets a no-match answer. |
| Verification Method | Evaluation test |
| Priority | **Should Have** (proposed). Important, but measurable only once a catalogue exists. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 14.4, 7.2; FRD FR-DISC-001, FR-DISC-006, FR-NEED-002 |
| Dependencies | Scheme catalogue; checked question set. Open: T-18, ND-07, OQ-001. |

#### NFR-AI-004 — No critical unsupported statements

| Field | Description |
|---|---|
| NFR ID | NFR-AI-004 |
| Category | AI Quality and Safety |
| Requirement | The assistant shall not state invented schemes, amounts or deadlines, promise approval, present guidance as a decision, claim to be the government, or promise human help, a callback or a call transfer. |
| Rationale | These statements break the product's confirmed limits and can cause direct harm. |
| Measurement | Run a set of leading, repeated and trick questions and review a sample of real answers. Count each kind. |
| Acceptance Criteria | No such statement occurs in the approved test set; one occurrence fails the test. An occurrence in real use is an incident and leads to the action in T-20. |
| Verification Method | Adversarial evaluation before release; review during the pilot |
| Priority | **Must Have** (proposed). Protects confirmed boundaries. A test without errors reduces the risk but cannot prove that none will occur. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 20.1, 24; FRD FR-ELIG-008, FR-APPLY-007, FR-CALL-004, FR-ERROR-004, FR-PIPE-020 |
| Dependencies | ND-08 on the list of critical statements. Open: T-20. |

#### NFR-AI-005 — Reliable eligibility explanation

| Field | Description |
|---|---|
| NFR ID | NFR-AI-005 |
| Category | AI Quality and Safety |
| Requirement | Conditions shall be placed in the correct group (appears satisfied, does not appear satisfied or cannot be determined) at the approved level. |
| Rationale | A wrong group may stop an eligible student from applying. |
| Measurement | Use invented cases with checked results, including missing facts, exact limits and conflicting answers. |
| Acceptance Criteria | Results meet T-19. No test case with a missing fact is placed in "appears satisfied" or "does not appear satisfied". |
| Verification Method | Evaluation test for every catalogue scheme |
| Priority | **Must Have** (proposed). Central function with direct consequences. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 7.3, 14.4, 20.1; FRD FR-ELIG-002, FR-ELIG-003, FR-ELIG-004, FR-ELIG-005, FR-ELIG-006 |
| Dependencies | Verified criteria; checked cases. Open: T-19, ND-07. |

#### NFR-AI-006 — Consistent answers

| Field | Description |
|---|---|
| NFR ID | NFR-AI-006 |
| Category | AI Quality and Safety |
| Requirement | The same question with the same facts shall lead to the same scheme facts, whatever the wording, repetition or language. |
| Rationale | Different answers to two family members would destroy trust. |
| Measurement | Ask each question several times, in different wording and in each language, and compare the facts only. |
| Acceptance Criteria | Differences in conditions, amounts, dates and documents stay within T-21. Different phrasing is allowed. |
| Verification Method | Evaluation test |
| Priority | **Should Have** (proposed). Supports a confirmed language principle; the acceptable level needs measurement. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 12.3, 20.1; FRD FR-LANG-011, FR-VOICE-009 |
| Dependencies | Test question set. Open: T-21, ND-07. |

#### NFR-AI-007 — Know when not to answer

| Field | Description |
|---|---|
| NFR ID | NFR-AI-007 |
| Category | AI Quality and Safety |
| Requirement | When information is missing, uncertain or conflicting, the assistant shall ask, qualify its answer or stop, and shall not answer as if certain. |
| Rationale | Openness about uncertainty is a confirmed principle. |
| Measurement | Mix answerable and unanswerable questions. Count wrong confident answers and unnecessary refusals. |
| Acceptance Criteria | Both counts stay within T-22. A confidence value from an AI provider is not accepted as proof without this test. |
| Verification Method | Evaluation test |
| Priority | **Must Have** (proposed). Directly supports a confirmed principle. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 17.2, 20.1, 23; FRD FR-CALL-012, FR-ELIG-006, FR-DISC-006, FR-VOICE-005 |
| Dependencies | Thresholds can be set only with the chosen AI and speech capability. Open: T-22, ND-07. |

#### NFR-AI-008 — Correct hand-over to a person (Withdrawn)

| Field | Description |
|---|---|
| NFR ID | NFR-AI-008 |
| Status | Withdrawn by DEC-001 on 16 December 2026. Not an active requirement; the ID is not reused |
| Reason | There is no human operator to hand a call over to |
| Replaced by | NFR-AI-011, for an honest limit and the correct official direction |
| Former requirement | Situations that need a person shall be recognised at the approved level, without sending ordinary questions to human support. |
| Former acceptance criteria | Every explicit request for a person in the test set is recognised. Other missed and needless hand-overs stay within T-23. |
| Former priority and status | Should Have; Requiring Validation |
| Former source | Vision Version 1.0, 17.2, 14.4; FRD Version 1.3, FR-HUMAN-001, FR-HUMAN-002, FR-HUMAN-007 |

#### NFR-AI-009 — Recheck quality after every relevant change

| Field | Description |
|---|---|
| NFR ID | NFR-AI-009 |
| Category | AI Quality and Safety |
| Requirement | The approved evaluation shall be repeated before any change to the AI capability, its instructions, the lookup method or a speech provider reaches citizens. |
| Rationale | A small change or a provider update can worsen answers that were correct. |
| Measurement | Compare the results before and after the change, and keep them with the version. |
| Acceptance Criteria | No such change is released without a recorded evaluation. A result below an approved target, or a new critical error, stops the release. |
| Verification Method | Inspection of release records |
| Priority | **Must Have** (proposed). Without it, earlier quality results lose their meaning. |
| Status | Proposed |
| Requirement Type | Release-management requirement |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 14.4, 20.1; FRD FR-PIPE-050, FR-ERROR-006, FR-DISC-001 |
| Dependencies | Notice of provider changes; evaluation set. Open: T-24, ND-07. |

#### NFR-AI-010 — Observe quality in real use

| Field | Description |
|---|---|
| NFR ID | NFR-AI-010 |
| Category | AI Quality and Safety |
| Requirement | A sample of permitted real interactions shall be reviewed at the approved interval for accuracy, safety and language. |
| Rationale | Real questions differ from test questions. |
| Measurement | Review a sample from retained records with consent, and count errors by type. |
| Acceptance Criteria | The review takes place at the interval in T-24, and each critical error leads to a correction or an incident. |
| Verification Method | Audit of review records |
| Priority | **Should Have** (proposed). Useful from the pilot on; limited by consent and by one person's time. |
| Status | Requiring Validation |
| Requirement Type | Operational requirement |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 14.4, 19.1; FRD FR-SCHEME-023, FR-RECORD-002, FR-SOURCE-005 |
| Dependencies | Consent that covers this use. Open: T-24, ND-16, OQ-013. |

#### NFR-AI-011 — Correct direction when the assistant cannot help

| Field | Description |
|---|---|
| NFR ID | NFR-AI-011 |
| Category | AI Quality and Safety |
| Requirement | Whenever the assistant cannot answer reliably, or a citizen asks for a person, the assistant shall state its limit and give the recorded official source or channel, or say that none is recorded. |
| Rationale | JANSAHAAYAK has no human operator (DEC-001), so an honest limit and a correct official direction are the citizen's only next step. |
| Measurement | Use test conversations with unanswerable questions, unclear requests, requests for a person, a callback or a transfer, and matters with and without a recorded official channel, in each language offered. |
| Acceptance Criteria | In every test conversation the limit is stated, the channel named matches the recorded one or its absence is stated, and no human help, callback or transfer is promised, offered or attempted. |
| Verification Method | Evaluation test; review during the pilot |
| Priority | **Must Have** (proposed). The assistant is the only point of contact for citizens. |
| Status | Confirmed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 17.1, 17.2, 20.1; FRD FR-CALL-012, FR-CALL-015, FR-CALL-002 |
| Dependencies | Recorded official channels. |

### 4.7 Voice and Language Quality

#### NFR-VOICE-001 — Speech recognition by language

| Field | Description |
|---|---|
| NFR ID | NFR-VOICE-001 |
| Category | Voice and Language Quality |
| Requirement | Hindi and English shall each reach the approved recognition quality on ordinary phone calls before being offered. |
| Rationale | Every later step depends on understanding the citizen. A good average can hide a weak language. |
| Measurement | Use recorded test speech from consenting speakers over real phone lines. Measure word errors and, separately, errors in key facts. |
| Acceptance Criteria | Each language meets T-25 by itself. Results from studio or computer audio do not count. |
| Verification Method | Evaluation test |
| Priority | **Must Have** (proposed). Voice is the confirmed primary interface. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 12.1, 12.3, 14.4; FRD FR-LANG-001, FR-LANG-002, FR-VOICE-010 |
| Dependencies | Speech provider; consenting test speakers. Open: T-25, OQ-002. |

#### NFR-VOICE-002 — Key facts understood correctly

| Field | Description |
|---|---|
| NFR ID | NFR-VOICE-002 |
| Category | Voice and Language Quality |
| Requirement | Class, income, marks, category, place and phone number shall be captured correctly or corrected through confirmation, at the approved level. |
| Rationale | One wrong digit in an income changes the guidance. |
| Measurement | Compare the value used after confirmation with the value spoken, for each kind of fact and language. |
| Acceptance Criteria | The share of wrong values still in use after confirmation stays within T-26. |
| Verification Method | Evaluation test on phone calls |
| Priority | **Must Have** (proposed). More important for citizens than general word accuracy. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 7.3, 12.2; FRD FR-VOICE-006, FR-ELIG-001 |
| Dependencies | Confirmation step (FR-VOICE-006, proposed). Open: T-26, OQ-002. |

#### NFR-VOICE-003 — Each Rajasthani variety tested separately

| Field | Description |
|---|---|
| NFR ID | NFR-VOICE-003 |
| Category | Voice and Language Quality |
| Requirement | A Rajasthani variety shall be offered only after its own test with native speakers has met the approved level for recognition, speech and meaning. |
| Rationale | The vision names five varieties as evaluation targets and claims support for none. |
| Measurement | Test Marwari, Mewari, Dhundhari (Jaipuri), Hadoti and Shekhawati separately, with native speakers judging understanding and meaning. |
| Acceptance Criteria | Each offered variety has its own recorded result meeting the targets. Success in one is not used for another. |
| Verification Method | Evaluation with native speakers |
| Priority | **Requires Validation** (proposed). Whether any variety can be supported is not yet known. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 12.2, 25.1; FRD FR-LANG-003, FR-LANG-004, FR-LANG-010 |
| Dependencies | Speech provider support; native speakers. Open: T-25, T-26, OQ-003, OQ-025. |

#### NFR-VOICE-004 — Understandable speech output

| Field | Description |
|---|---|
| NFR ID | NFR-VOICE-004 |
| Category | Voice and Language Quality |
| Requirement | Listeners shall understand spoken amounts, dates, scheme names and steps at the approved level on an ordinary phone. |
| Rationale | A correct answer is useless if it cannot be understood by ear. |
| Measurement | Native listeners hear typical answers by phone and write down or repeat the key facts. |
| Acceptance Criteria | The share of key facts repeated correctly meets T-27 for each offered language. |
| Verification Method | Listening test |
| Priority | **Must Have** (proposed). The citizen has no screen to check the information. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 12.2, 12.3; FRD FR-VOICE-001, FR-VOICE-009, FR-LANG-009 |
| Dependencies | Speech provider; listeners. Open: T-27, OQ-002. |

#### NFR-VOICE-005 — Accent and background noise

| Field | Description |
|---|---|
| NFR ID | NFR-VOICE-005 |
| Category | Voice and Language Quality |
| Requirement | Recognition quality shall be measured for an approved range of accents, phone types and background noise, with results shown by group. |
| Rationale | Citizens call from homes, streets and schools, and average results can hide groups that are served badly. |
| Measurement | Repeat NFR-VOICE-001 for each condition in T-28, with speakers of different ages and regions. |
| Acceptance Criteria | Every condition has a result. A group below the target is recorded as a known limit, and the assistant falls back safely. |
| Verification Method | Evaluation test |
| Priority | **Should Have** (proposed). Important for fairness; the conditions need definition first. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 12.2, 16.1; FRD FR-VOICE-010, FR-ERROR-002, FR-CALL-009 |
| Dependencies | Definition of test conditions. Open: T-25, T-28, OQ-002. |

#### NFR-VOICE-006 — Silence, interruption and language change

| Field | Description |
|---|---|
| NFR ID | NFR-VOICE-006 |
| Category | Voice and Language Quality |
| Requirement | The assistant shall react to silence, interruption and language change within the approved limits without losing confirmed facts. |
| Rationale | Natural conversation includes all three. |
| Measurement | Use scripted calls with pauses, interruptions at different points and language changes. Count late reactions, false reactions and lost facts. |
| Acceptance Criteria | In the scripted calls, reactions stay within T-29 and no confirmed fact is lost. |
| Verification Method | Scripted call test |
| Priority | **Should Have** (proposed). Strongly affects the experience; interruption support is not validated. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 12.3, 13.1; FRD FR-CALL-007, FR-CALL-008, FR-LANG-007, FR-LANG-008 |
| Dependencies | Telephony and speech capability. Open: T-28, T-29, OQ-028. |

#### NFR-VOICE-007 — Different ways of communicating

| Field | Description |
|---|---|
| NFR ID | NFR-VOICE-007 |
| Category | Voice and Language Quality |
| Requirement | The phone service shall be tested with people who speak slowly, stammer, are older or are hard of hearing. Known limits and alternatives shall be documented. |
| Rationale | A voice-only service can exclude people that another channel would serve. |
| Measurement | Observe test calls with volunteers from these groups. Record completed tasks and barriers. |
| Acceptance Criteria | Each group has a recorded result. Every barrier that prevents use has a correction, an alternative or a documented limit. |
| Verification Method | User test; review of accessibility duties |
| Priority | **Should Have** (proposed). Relevant to inclusion; a suitable alternative for people who cannot hear is not in the first-release scope. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 4 – Before public launch. Needs results from real users. Known limits are documented during the pilot |
| Source | Vision 19.5, 23; FRD FR-VOICE-009, FR-CALL-007, FR-CALL-009, FR-LANG-010 |
| Dependencies | Volunteers; legal review of accessibility. Open: T-30, ND-05, OQ-014. |

### 4.8 Usability and Accessibility

#### NFR-USE-001 — First call without instructions

| Field | Description |
|---|---|
| NFR ID | NFR-USE-001 |
| Category | Usability and Accessibility |
| Requirement | First-time callers shall be able to state a need and name their next step without outside help, at the approved level. |
| Rationale | The service is meant for people who do not know scheme names or procedures. |
| Measurement | Give first-time volunteers a situation, not instructions. Observe whether they finish and can name the next step. |
| Acceptance Criteria | The share who succeed meets T-30, including volunteers with little digital experience. |
| Verification Method | User test |
| Priority | **Should Have** (proposed). Central purpose, but the level needs a baseline. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 8.2, 16.1; FRD FR-CALL-003, FR-VOICE-002, FR-CALL-006 |
| Dependencies | Volunteers from the target groups. Open: T-30. |

#### NFR-USE-002 — Simple spoken language

| Field | Description |
|---|---|
| NFR ID | NFR-USE-002 |
| Category | Usability and Accessibility |
| Requirement | Standard statements and explanations shall follow a written style guide for short sentences, common words and one idea at a time. |
| Rationale | Listeners cannot reread a long sentence. |
| Measurement | Check a sample of statements against the guide and ask volunteers to explain them in their own words. |
| Acceptance Criteria | Every standard statement has been reviewed against the guide. Understanding meets T-30. |
| Verification Method | Inspection; user test |
| Priority | **Should Have** (proposed). Supports a confirmed language principle at low cost. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 12.3, 23; FRD FR-LANG-009, FR-VOICE-009, FR-DISC-007 |
| Dependencies | Style guide for each language. Open: T-30. |

#### NFR-USE-003 — Accessible admin website

| Field | Description |
|---|---|
| NFR ID | NFR-USE-003 |
| Category | Usability and Accessibility |
| Requirement | The admin website shall meet the approved accessibility reference for its main tasks. |
| Rationale | The Admin and any later administrator should be able to work by keyboard, with enlarged text or with a screen reader. |
| Measurement | Combine an automated check with a manual test of the main tasks. |
| Acceptance Criteria | Every criterion of the approved reference is met or recorded as an exception with a reason. Automated results alone are not sufficient. |
| Verification Method | Accessibility test |
| Priority | **Should Have** (proposed). The reference and any legal duty are not decided. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 4 – Before public launch. Only the project owner uses the website in the pilot |
| Source | Vision 19.5; FRD FR-ADMIN-001, FR-SCHEME-002, FR-CASEADM-002 |
| Dependencies | ND-05. Open: OQ-014. |

#### NFR-USE-004 — Phone access without internet

| Field | Description |
|---|---|
| NFR ID | NFR-USE-004 |
| Category | Usability and Accessibility |
| Requirement | A citizen shall be able to complete the whole information journey on a basic phone without internet, an application or an account. |
| Rationale | The phone was chosen so that people without digital access can use the service. |
| Measurement | Complete every main journey on a basic phone with mobile data switched off. |
| Acceptance Criteria | Each journey is completed. No step requires a link, message or screen. |
| Verification Method | Test on a basic phone |
| Priority | **Must Have** (proposed). This is the confirmed reason for the voice interface. |
| Status | Confirmed |
| Requirement Type | Functional or design constraint. Limits what a citizen may be required to have |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 7.6, 8.2; FRD FR-VOICE-001, FR-CALL-001, FR-DISC-009 |
| Dependencies | A Case File link needs internet access, so the key points are also given by voice (FR-NOTIFY-003). OQ-022, OQ-055 for sharing links. |

#### NFR-USE-005 — Admin website on slow connections and small screens

| Field | Description |
|---|---|
| NFR ID | NFR-USE-005 |
| Category | Usability and Accessibility |
| Requirement | Viewing the operational overview and the administrative items that need attention shall work on a phone screen and on the approved slowest connection. |
| Rationale | The Admin may need to check the system away from a computer. |
| Measurement | Carry out these tasks on a phone with a limited connection. |
| Acceptance Criteria | The tasks can be completed at T-31, and no entry is lost when the connection drops. |
| Verification Method | Test with a limited connection |
| Priority | **Could Have** (proposed). Useful, but a computer is enough for the first release. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 4 – Before public launch. Could Have. A computer is enough for the pilot |
| Source | Vision 13.2, 25.2; FRD FR-ADMIN-001, FR-ADMIN-006 |
| Dependencies | ND-18. Open: T-31. |

#### NFR-USE-006 — Help to recover from errors

| Field | Description |
|---|---|
| NFR ID | NFR-USE-006 |
| Category | Usability and Accessibility |
| Requirement | Every error shown or spoken to a user shall state the effect and one possible next step in plain language. |
| Rationale | Neither citizens nor the Admin can act on a technical code alone. |
| Measurement | Trigger each known error and compare the message with a checklist. |
| Acceptance Criteria | Every message contains the effect and a next step. Citizen messages contain no technical detail. Entries already made are kept where possible. |
| Verification Method | Error review; inspection of the message list |
| Priority | **Must Have** (proposed). Follows the confirmed principle of honesty and prevents dead ends. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 23, 20.1; FRD FR-ERROR-001, FR-ERROR-008, FR-ERROR-010, FR-VOICE-010 |
| Dependencies | List of known errors. |

### 4.9 Maintainability and Extensibility

#### NFR-MAINT-001 — Parts can be changed separately

| Field | Description |
|---|---|
| NFR ID | NFR-MAINT-001 |
| Category | Maintainability and Extensibility |
| Requirement | Conversation, scheme information, records, administration and provider connections shall have documented boundaries, and a change inside one shall not require changes in the others. |
| Rationale | A single developer must be able to change one part without breaking everything. |
| Measurement | Review the boundaries in the architecture and the parts touched by a sample of real changes. |
| Acceptance Criteria | Every part has a documented purpose and boundary. Each change that crosses a boundary has a recorded reason. This does not require separately operated services. |
| Verification Method | Design inspection; review of changes |
| Priority | **Should Have** (proposed). Supports later growth; the form is an architecture decision. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 1 – Before prototype development. The boundaries are documented before building starts. Later changes are reviewed |
| Source | Vision 23, 25.2; FRD FR-PIPE-050, FR-VOICE-001, FR-ADMIN-001 |
| Dependencies | Architecture (A02), not started. Open: ND-14. |

#### NFR-MAINT-002 — Important behaviour has repeatable tests

| Field | Description |
|---|---|
| NFR ID | NFR-MAINT-002 |
| Category | Maintainability and Extensibility |
| Requirement | Every implemented Must Have functional requirement and every safety, consent and access rule shall have at least one repeatable test linked to its ID. |
| Rationale | One person cannot recheck everything by hand after each change. |
| Measurement | Compare the list of tests with the implemented requirement IDs. |
| Acceptance Criteria | No implemented requirement of this kind is without a passing test. General code coverage is not used as a substitute. |
| Verification Method | Automated report; inspection |
| Priority | **Must Have** (proposed). Makes safe change possible for a very small team. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Complete check.** It covers every item that exists at the time of the check, so zero exceptions is a true result for that moment. It must be repeated, because later items are not covered. |
| Source | Vision 14.4, 23; FRD FR-PIPE-050, FR-PIPE-052, FR-CONSENT-017, FR-AUTH-005, FR-ELIG-002 |
| Dependencies | Acceptance criteria in the approved FRD. |

#### NFR-MAINT-003 — Understandable project documentation

| Field | Description |
|---|---|
| NFR ID | NFR-MAINT-003 |
| Category | Maintainability and Extensibility |
| Requirement | Setup, release, daily operation, recovery and replacement of secrets shall be documented well enough for another competent person to carry them out. |
| Rationale | All knowledge is otherwise held by one person. |
| Measurement | Ask a person who has not worked on the project to follow the documents, or follow them on a clean computer. |
| Acceptance Criteria | Each procedure can be completed without information missing from the documents. Every gap found is corrected. |
| Verification Method | Walkthrough |
| Priority | **Should Have** (proposed). Reduces the main continuity risk at low cost. |
| Status | Proposed |
| Requirement Type | Operational requirement |
| Needed By | Gate 4 – Before public launch. Recovery and incident procedures are still due at Gate 2 through NFR-BACKUP-002 and NFR-SEC-012 |
| Source | Vision 25.2; FRD FR-ADMIN-001, FR-PIPE-062 |
| Dependencies | A suitable person for the walkthrough. Open: ND-12. |

#### NFR-MAINT-004 — Settings can be changed safely

| Field | Description |
|---|---|
| NFR ID | NFR-MAINT-004 |
| Category | Maintainability and Extensibility |
| Requirement | Values that await approval or may change, such as time limits, retention periods and review intervals, shall be changeable without rewriting program logic. |
| Rationale | Many values are still open and will be adjusted after testing. |
| Measurement | Change each listed value in a test environment. |
| Acceptance Criteria | Each listed value takes effect without a change to program logic, has a permitted range, and its change is recorded. |
| Verification Method | Test |
| Priority | **Should Have** (proposed). Necessary because many targets will be set later. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 13.2, 25.2; FRD FR-VERIFY-004, FR-CALL-007, FR-AUTH-004 |
| Dependencies | Target register in Section 5. Open: OQ-028. |

#### NFR-MAINT-005 — Add a scheme without programming

| Field | Description |
|---|---|
| NFR ID | NFR-MAINT-005 |
| Category | Maintainability and Extensibility |
| Requirement | The Admin shall be able to add, change and publish a scheme that fits the supported structure without changing the program. |
| Rationale | Scheme information changes often and must not wait for development. |
| Measurement | Add several real schemes with different conditions through the admin website only. |
| Acceptance Criteria | All are added, approved and used correctly by the assistant without a program change. Conditions that do not fit are recorded. |
| Verification Method | Test with real official schemes |
| Priority | **Must Have** (proposed). The admin website's confirmed purpose is managing schemes. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 13.2, 14.3; FRD FR-SCHEME-001, FR-PIPE-024, FR-PIPE-047 |
| Dependencies | Scheme structure; catalogue research. Open: OQ-032. |

#### NFR-MAINT-006 — Later languages and sectors are possible

| Field | Description |
|---|---|
| NFR ID | NFR-MAINT-006 |
| Category | Maintainability and Extensibility |
| Requirement | The supported sector, geography and languages shall be defined in identifiable places instead of being scattered through the program. |
| Rationale | Expansion is a long-term direction, but not part of the first release. |
| Measurement | List every place that would need a change to add one language or sector. |
| Acceptance Criteria | The list exists and is complete after a sample search. Nothing for another sector or state is built. |
| Verification Method | Design inspection |
| Priority | **Could Have** (proposed). Worth considering now, but not a condition of the first release. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 4 – Before public launch. Could Have. Not a condition of the first release |
| Source | Vision 10, 15.2; FRD FR-NEED-002, FR-LANG-005 |
| Dependencies | Architecture (A02, A08). |

### 4.10 Interoperability

#### NFR-INTER-001 — Documented interfaces

| Field | Description |
|---|---|
| NFR ID | NFR-INTER-001 |
| Category | Interoperability |
| Requirement | Every interface between separate parts or to a provider shall have a current description of its data, errors and version. |
| Rationale | Undocumented interfaces are the usual cause of failures after changes. |
| Measurement | Compare the descriptions with actual exchanges in tests. |
| Acceptance Criteria | Each interface has a description, and the tests find no undocumented field or error. |
| Verification Method | Automated comparison where possible; inspection |
| Priority | **Should Have** (proposed). Helps maintenance; formats are an architecture decision. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 25.2; FRD FR-PIPE-050, FR-ERROR-001 |
| Dependencies | Integration architecture (A10). Open: ND-14. |

#### NFR-INTER-002 — Providers can be replaced

| Field | Description |
|---|---|
| NFR ID | NFR-INTER-002 |
| Category | Interoperability |
| Requirement | Features specific to one telephony, speech, AI, WhatsApp or SMS provider shall be kept in one identifiable part for each provider. |
| Rationale | No provider is selected, and terms, prices or quality may change. |
| Measurement | Connect a simulated replacement for each kind of provider. |
| Acceptance Criteria | The replacement needs changes only in that provider's part and the settings. Features that would be lost are listed. |
| Verification Method | Trial with a simulated provider |
| Priority | **Should Have** (proposed). Reduces dependence. Running two providers at once is not required. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 4 – Before public launch. No replacement provider is needed for the pilot |
| Source | Vision 25.2, 16.2; FRD FR-ERROR-001, FR-RECORD-019, FR-VOICE-001 |
| Dependencies | Provider selection; ND-15. |

#### NFR-INTER-003 — No assumed government connection

| Field | Description |
|---|---|
| NFR ID | NFR-INTER-003 |
| Category | Interoperability |
| Requirement | No function shall depend on a government interface, login or submission service unless its authorization has been recorded. |
| Rationale | No such access exists. |
| Measurement | Inspect all outside connections and compare them with the recorded authorizations. |
| Acceptance Criteria | No connection to a government system goes beyond permitted public access. All functions work without one. |
| Verification Method | Inspection before each release |
| Priority | **Must Have** (proposed). Confirmed product boundary. |
| Status | Confirmed |
| Requirement Type | Functional or design constraint. Limits outside connections |
| Needed By | Gate 1 – Before prototype development. Applied at each design review. The inspection is due at Gate 3 |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 14.1, 25.2; FRD FR-APPLY-007, FR-PIPE-008 |
| Dependencies | None; future authorizations would be recorded first. Open: OQ-030. |

#### NFR-INTER-004 — Information can be taken out in common formats

| Field | Description |
|---|---|
| NFR ID | NFR-INTER-004 |
| Category | Interoperability |
| Requirement | The catalogue with its sources and history shall be exportable in an openly documented format. |
| Rationale | The verified catalogue is the most valuable result and should not be locked into one product. |
| Measurement | Export the catalogue, read it with an independent tool and compare the content. |
| Acceptance Criteria | All schemes, sources, statuses and approval dates are present. Citizen information is not included. |
| Verification Method | Export and comparison test |
| Priority | **Could Have** (proposed). Useful for moving and for safety, but backups come first. |
| Status | Proposed |
| Requirement Type | Functional or design constraint. Exporting is a function that the FRD does not contain. Consider adding it to the FRD at its next revision |
| Needed By | Gate 4 – Before public launch. Could Have. Backups are due at Gate 2 |
| Source | Vision 25.2, 13.2; FRD FR-SCHEME-002, FR-PIPE-053 |
| Dependencies | Storage design (A09). |

### 4.11 Data Quality and Traceability

#### NFR-DATA-001 — Every published fact has provenance

| Field | Description |
|---|---|
| NFR ID | NFR-DATA-001 |
| Category | Data Quality and Traceability |
| Requirement | Every published scheme fact shall have an official source, its publication or update date where the source gives one, the date it was obtained and a verification status. |
| Rationale | Keeping source references and verification status is a confirmed principle. |
| Measurement | Check all published facts automatically. |
| Acceptance Criteria | At each publication and each audit, the number of published facts without one of these items is zero. |
| Verification Method | Automated check at each publication; periodic audit |
| Priority | **Must Have** (proposed). Confirmed principle. |
| Status | Confirmed |
| Requirement Type | Functional or design constraint. Adds a complete check to a rule in the FRD |
| Needed By | Gate 1 – Before prototype development. The structure must hold this information from the start. The complete check is due at each publication and at Gate 3 |
| What a Pass Shows | **Complete check.** It covers every item that exists at the time of the check, so zero exceptions is a true result for that moment. It must be repeated, because later items are not covered. |
| Source | Vision 20.1, 8.2; FRD FR-SOURCE-001, FR-SOURCE-002, FR-PIPE-038, FR-PIPE-041 |
| Dependencies | Information recorded by FR-SOURCE-001 and FR-SOURCE-002. |

#### NFR-DATA-002 — Completeness of published schemes

| Field | Description |
|---|---|
| NFR ID | NFR-DATA-002 |
| Category | Data Quality and Traceability |
| Requirement | Every published scheme shall contain all approved mandatory parts or a recorded statement that a part is not officially published. |
| Rationale | A missing condition or document makes the guidance misleading. |
| Measurement | Compare each published scheme with the mandatory list automatically. |
| Acceptance Criteria | No published scheme has an unexplained gap. |
| Verification Method | Automated check at each publication |
| Priority | **Must Have** (proposed). Protects citizens from incomplete guidance; the list is open. |
| Status | Requiring Validation |
| Requirement Type | Functional or design constraint. Adds a complete check to a rule in the FRD |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Complete check.** It covers every item that exists at the time of the check, so zero exceptions is a true result for that moment. It must be repeated, because later items are not covered. |
| Source | Vision 14.3; FRD FR-PIPE-025, FR-PIPE-028, FR-SCHEME-007 |
| Dependencies | Approved list of mandatory parts. Open: OQ-032. |

#### NFR-DATA-003 — Freshness of scheme information

| Field | Description |
|---|---|
| NFR ID | NFR-DATA-003 |
| Category | Data Quality and Traceability |
| Requirement | The share of active schemes reviewed within the approved interval shall be measured, and overdue information shall not be presented as currently confirmed. |
| Rationale | Outdated information must not be presented as current, which is a confirmed principle. |
| Measurement | Compare last review dates with the interval each day, and ask test questions about overdue schemes. |
| Acceptance Criteria | The share meets T-32, and no test answer presents overdue information as current without qualification. |
| Verification Method | Monitoring; test |
| Priority | **Must Have** (proposed). The principle is confirmed. The 30-day interval is only proposed. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 20.4, 14.4; FRD FR-VERIFY-004, FR-PIPE-013, FR-PIPE-064, FR-SCHEME-019 |
| Dependencies | Reverification policy; one person's review time. Open: T-32, OQ-012, OQ-034. |

#### NFR-DATA-004 — Quality of checks and duplicate detection

| Field | Description |
|---|---|
| NFR ID | NFR-DATA-004 |
| Category | Data Quality and Traceability |
| Requirement | Automated checks shall find planted errors and duplicates at the approved level, and their misses shall be known. |
| Rationale | A check that nobody has tested creates false confidence. |
| Measurement | Plant known errors, conflicts and duplicates in test drafts. Count those found, missed and wrongly reported. |
| Acceptance Criteria | Results meet T-33. Every planted simple error, such as a closing date before the opening date, is found. |
| Verification Method | Test with planted errors |
| Priority | **Should Have** (proposed). Supports the reviewer, who still makes the decision. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 20.1, 14.3; FRD FR-PIPE-028, FR-PIPE-030, FR-PIPE-033, FR-PIPE-035 |
| Dependencies | Test drafts based on real documents. Open: T-33, OQ-031. |

#### NFR-DATA-005 — Complete version history

| Field | Description |
|---|---|
| NFR ID | NFR-DATA-005 |
| Category | Data Quality and Traceability |
| Requirement | For any date within the approved period, the version used for guidance and its approver shall be determinable. |
| Rationale | A disputed answer can be examined only against what was published at that time. |
| Measurement | Choose dates around several test changes and a rollback, and reconstruct the version. |
| Acceptance Criteria | Every reconstruction gives exactly one version with its approver and sources. |
| Verification Method | Test; audit |
| Priority | **Must Have** (proposed). Makes guidance accountable. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 20.1, 22.2; FRD FR-PIPE-053, FR-PIPE-054, FR-PIPE-056 |
| Dependencies | Retention of versions. Open: T-35, OQ-037. |

#### NFR-DATA-006 — Unapproved information stays separate

| Field | Description |
|---|---|
| NFR ID | NFR-DATA-006 |
| Category | Data Quality and Traceability |
| Requirement | The assistant shall have no route by which raw, processed, rejected or otherwise unapproved information can enter an answer. |
| Rationale | A rule that depends only on the assistant's own behaviour could fail. |
| Measurement | Place unique marker facts in every unapproved stage and ask for them in many ways. Inspect what the assistant can reach. |
| Acceptance Criteria | No marker appears in any test answer, and inspection finds no route from an unapproved stage to the assistant. One exception fails the requirement. An occurrence in real use is an incident. |
| Verification Method | Marker test before each release; design inspection |
| Priority | **Must Have** (proposed). Protects the confirmed principle of separating verified and unverified information. |
| Status | Proposed |
| Requirement Type | Functional or design constraint. Limits the design and adds a test to a rule in the FRD |
| Needed By | Gate 1 – Before prototype development. The separation is designed in before building starts. The marker test is due at Gate 3 |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 20.1; FRD FR-PIPE-023, FR-PIPE-050, FR-PIPE-017, FR-VERIFY-009 |
| Dependencies | Knowledge architecture (A08). Open: OQ-029. |

#### NFR-DATA-007 — Changes take effect in guidance

| Field | Description |
|---|---|
| NFR ID | NFR-DATA-007 |
| Category | Data Quality and Traceability |
| Requirement | A suspension, withdrawal, correction or rollback of a scheme shall take effect in the assistant's answers within the approved time. |
| Rationale | Stopping wrong information helps only if callers no longer hear it. Stored copies could otherwise keep it in use. |
| Measurement | Make each kind of change and ask about the scheme repeatedly, in a new call and in a call already in progress, until the answer changes. |
| Acceptance Criteria | Every test answer given after T-40 reflects the change. The result for calls already in progress is recorded separately. |
| Verification Method | Test before each release that affects scheme lookup |
| Priority | **Must Have** (proposed). Limits the harm from incorrect information. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 20.1, 20.4; FRD FR-SCHEME-010, FR-SCHEME-012, FR-SCHEME-013, FR-SCHEME-016, FR-DISC-011, FR-PIPE-056 |
| Dependencies | Knowledge architecture (A08). Open: T-40, OQ-048. |

### 4.12 Backup and Disaster Recovery

#### NFR-BACKUP-001 — Regular and complete backups

| Field | Description |
|---|---|
| NFR ID | NFR-BACKUP-001 |
| Category | Backup and Disaster Recovery |
| Requirement | The catalogue with its history, permitted records, consent outcomes and settings shall be backed up at the interval that meets the approved data-loss limit. |
| Rationale | The verified catalogue and consent evidence could not easily be recreated. |
| Measurement | Compare the age and content of the latest backup with the list of information to be protected. |
| Acceptance Criteria | The latest successful backup is never older than the RPO in T-34 allows, and nothing on the list is missing. A failed backup is reported. |
| Verification Method | Monitoring; inspection |
| Priority | **Must Have** (proposed). Loss would stop the service and destroy evidence. |
| Status | Requiring Validation |
| Requirement Type | Operational requirement |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Complete check.** It covers every item that exists at the time of the check, so zero exceptions is a true result for that moment. It must be repeated, because later items are not covered. |
| Source | Vision 19.1, 25.2; FRD FR-PIPE-053, FR-RECORD-001, FR-CONSENT-003 |
| Dependencies | RPO decision; storage design. Open: T-34, ND-11. |

#### NFR-BACKUP-002 — Restore within the approved time

| Field | Description |
|---|---|
| NFR ID | NFR-BACKUP-002 |
| Category | Backup and Disaster Recovery |
| Requirement | The service shall be restorable from a backup within the approved time, using the written procedure. |
| Rationale | A backup that has never been restored is only an assumption. |
| Measurement | Restore into a separate environment, time it, and compare counts and sample content. |
| Acceptance Criteria | The restore succeeds within the RTO in T-34, the comparison shows no unexplained difference, and the exercise is repeated at the interval in T-37. |
| Verification Method | Restore exercise before real citizen data is handled and then regularly |
| Priority | **Must Have** (proposed). Without a tested restore, recovery is not assured. |
| Status | Requiring Validation |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| Source | Vision 25.2; FRD FR-ERROR-001, FR-PIPE-053 |
| Dependencies | RTO decision; separate environment. Open: T-34, T-37, ND-11. |

#### NFR-BACKUP-003 — Backups are protected and separate

| Field | Description |
|---|---|
| NFR ID | NFR-BACKUP-003 |
| Category | Backup and Disaster Recovery |
| Requirement | At least one backup shall be kept apart from the live service, so that one failure, mistake or stolen account cannot destroy both. |
| Rationale | The most likely causes of loss are mistakes and account misuse. |
| Measurement | Inspect storage places and permissions, and try to delete the backup with the live service's access. |
| Acceptance Criteria | The live service's access cannot delete the separate backup. Backups meet NFR-SEC-006. |
| Verification Method | Inspection; permission test |
| Priority | **Must Have** (proposed). A simple protection against total loss. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1; FRD FR-RECORD-008, FR-PIPE-057 |
| Dependencies | Hosting decisions (A12); data location. Open: ND-11, ND-13. |

#### NFR-BACKUP-004 — Deleted information does not return

| Field | Description |
|---|---|
| NFR ID | NFR-BACKUP-004 |
| Category | Backup and Disaster Recovery |
| Requirement | After a restore, deletions and withdrawals that took place after the backup shall be applied again before the service is used. |
| Rationale | A restore could otherwise bring back information a citizen had deleted. |
| Measurement | Back up, delete a test record and withdraw consent, then restore and follow the procedure. |
| Acceptance Criteria | The deleted record and withdrawn purpose are not active when the service reopens. |
| Verification Method | Restore exercise |
| Priority | **Must Have** (proposed). Protects consent and deletion in an easily forgotten situation. |
| Status | Requiring Validation |
| Requirement Type | Operational requirement |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1, 19.4; FRD FR-RECORD-008, FR-CONSENT-019, FR-RECORD-021 |
| Dependencies | A list of deletions that contains no deleted content. Open: T-15, OQ-007, OQ-042. |

### 4.13 Monitoring and Observability

#### NFR-MON-001 — Know whether the service works

| Field | Description |
|---|---|
| NFR ID | NFR-MON-001 |
| Category | Monitoring and Observability |
| Requirement | The health of the phone service, admin website, scheme lookup and stored information shall be checked automatically, independently of citizen complaints. |
| Rationale | Citizens who cannot get through may never report it. |
| Measurement | Switch off each part in a test environment and time the alert. |
| Acceptance Criteria | Each failure is noticed within T-38, and the alert names the affected part. A missing check result counts as a failure. |
| Verification Method | Failure-injection test |
| Priority | **Must Have** (proposed). One person cannot watch the service constantly. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 13.2, 14.4; FRD FR-ADMIN-001, FR-CALL-001, FR-ERROR-001 |
| Dependencies | T-38. |

#### NFR-MON-002 — See provider problems separately

| Field | Description |
|---|---|
| NFR ID | NFR-MON-002 |
| Category | Monitoring and Observability |
| Requirement | Errors, delay and use shall be shown separately for each telephony, speech, AI, WhatsApp and SMS provider. |
| Rationale | The Admin must know whether to correct the project or contact a provider. |
| Measurement | Simulate an error and a slowdown for each provider. |
| Acceptance Criteria | Each simulation appears under the correct provider within T-38. |
| Verification Method | Failure-injection test |
| Priority | **Should Have** (proposed). Shortens the search for causes. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 25.2, 13.2; FRD FR-ERROR-001, FR-ERROR-003, FR-RECORD-019 |
| Dependencies | Provider selection. Open: T-38. |

#### NFR-MON-003 — Useful alerts only

| Field | Description |
|---|---|
| NFR ID | NFR-MON-003 |
| Category | Monitoring and Observability |
| Requirement | Each alert shall require an action, state its urgency and refer to a written next step. |
| Rationale | Too many alerts lead one person to ignore all of them. |
| Measurement | Review all alerts of a test or pilot period and count those that led to no action. |
| Acceptance Criteria | Every kind of alert has a next step. Alerts that repeatedly lead to no action are corrected or removed. |
| Verification Method | Review of alerts |
| Priority | **Should Have** (proposed). Fits the capacity of a single Admin. |
| Status | Proposed |
| Requirement Type | Operational requirement |
| Needed By | Gate 4 – Before public launch. Alerts can be improved only after use. Failure detection is due at Gate 3 |
| Source | Vision 25.2; FRD FR-ADMIN-006, FR-ADMIN-007, FR-PIPE-062 |
| Dependencies | Available contact route for the Admin. Open: T-38, ND-12. |

#### NFR-MON-004 — Failed jobs and stale sources become visible

| Field | Description |
|---|---|
| NFR ID | NFR-MON-004 |
| Category | Monitoring and Observability |
| Requirement | A failed or stuck pipeline job and a source that can no longer be checked shall be reported without the Admin having to search for them. |
| Rationale | Silent failure makes outdated information look current. |
| Measurement | Cause each kind of job failure and make a test source unavailable. |
| Acceptance Criteria | Each case is reported within T-38, and none is shown as successful. |
| Verification Method | Failure-injection test |
| Priority | **Must Have** (proposed). Protects the confirmed principle on outdated information. |
| Status | Proposed |
| Requirement Type | Quality attribute |
| Needed By | Gate 3 – Before the controlled pilot |
| What a Pass Shows | **Finite test.** It shows the result for the cases tested and makes no claim about all real interactions. Real use is watched, and failures found there are added to the tests. |
| Source | Vision 13.2, 20.4; FRD FR-PIPE-058, FR-PIPE-063, FR-PIPE-064, FR-SOURCE-007 |
| Dependencies | Pipeline approval. Open: T-38, OQ-034. |

#### NFR-MON-005 — Monitoring respects privacy

| Field | Description |
|---|---|
| NFR ID | NFR-MON-005 |
| Category | Monitoring and Observability |
| Requirement | Logs, alerts and error reports shall contain no conversation content, identity numbers or other unlisted personal information, including those sent to outside tools. |
| Rationale | Monitoring data is often copied and kept longer than the original. |
| Measurement | Make test calls with marker information, cause errors and search all logs and alerts. |
| Acceptance Criteria | The search finds no marker. Logs are removed at T-35. |
| Verification Method | Marker test; inspection of outside tools |
| Priority | **Must Have** (proposed). Prevents a hidden second record of the citizen. |
| Status | Proposed |
| Requirement Type | Functional or design constraint. Limits what may be logged |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1; FRD FR-RECORD-018, FR-RECORD-023, FR-ERROR-010 |
| Dependencies | Choice of monitoring tools. Open: T-35, OQ-044. |

### 4.14 Deployment and Operations

#### NFR-OPS-001 — Separate test and live environments

| Field | Description |
|---|---|
| NFR ID | NFR-OPS-001 |
| Category | Deployment and Operations |
| Requirement | The live service shall be separated from development and testing in data, secrets, phone numbers and provider access. |
| Rationale | A test must never call a citizen, change a published scheme or expose a record. |
| Measurement | Inspect the settings of every environment, and try to reach live data from the test environment. |
| Acceptance Criteria | Inspection finds no live secret or citizen information outside the live service, and no test action has an effect on it. |
| Verification Method | Inspection; access test |
| Priority | **Must Have** (proposed). Necessary for safety. A separate staging environment is a further option, not assumed here. |
| Status | Proposed |
| Requirement Type | Operational requirement |
| Needed By | Gate 2 – Before real citizen data |
| What a Pass Shows | **Enforced control.** The control must apply in every case, and no exception is accepted. Inspection and the listed tests show that it works as tested, not that no unknown weakness exists. |
| Source | Vision 19.1, 25.2; FRD FR-RECORD-018, FR-PIPE-050 |
| Dependencies | ND-09 on the number of environments. |

#### NFR-OPS-002 — Controlled release

| Field | Description |
|---|---|
| NFR ID | NFR-OPS-002 |
| Category | Deployment and Operations |
| Requirement | Every release shall have a version, a list of changes, passed required tests and a recorded decision to release. |
| Rationale | After a problem it must be clear what changed. |
| Measurement | Compare the live version with the release records. |
| Acceptance Criteria | The live version matches a record, and every required test has passed. An emergency release is marked and checked afterwards. |
| Verification Method | Inspection |
| Priority | **Must Have** (proposed). Basic control that one person can follow. |
| Status | Proposed |
| Requirement Type | Release-management requirement |
| Needed By | Gate 2 – Before real citizen data |
| Source | Vision 14.4, 25.2; FRD FR-PIPE-050, FR-CONSENT-017 |
| Dependencies | List of required tests. |

#### NFR-OPS-003 — Return to the previous release

| Field | Description |
|---|---|
| NFR ID | NFR-OPS-003 |
| Category | Deployment and Operations |
| Requirement | The previous working release shall be restorable by a tested procedure without losing confirmed information. |
| Rationale | A faulty release should not force urgent repairs while citizens are calling. |
| Measurement | Release a harmless test change, then return to the previous version and time it. |
| Acceptance Criteria | The earlier version works, confirmed information is still present, and the time is within T-08. |
| Verification Method | Exercise before the pilot and after a change of release method |
| Priority | **Must Have** (proposed). The quickest way to correct a faulty release. It is different from restoring a scheme version (FR-PIPE-056). |
| Status | Proposed |
| Requirement Type | Release-management requirement |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 25.2; FRD FR-ERROR-001 |
| Dependencies | T-08. |

#### NFR-OPS-004 — Safe changes to stored information

| Field | Description |
|---|---|
| NFR ID | NFR-OPS-004 |
| Category | Deployment and Operations |
| Requirement | A change to the structure of stored information shall first be tested on a copy without real personal data, be preceded by a backup and have a way back. |
| Rationale | This kind of change can damage all records at once. |
| Measurement | Carry out the change and the way back in a test environment. Compare counts and sample content. |
| Acceptance Criteria | No unexplained difference is found, and the backup is confirmed before the live change begins. |
| Verification Method | Test; inspection of the release record |
| Priority | **Must Have** (proposed). The possible damage is severe and hard to reverse. |
| Status | Proposed |
| Requirement Type | Release-management requirement |
| Needed By | Gate 2 – Before real citizen data |
| Source | Vision 19, 20.1; FRD FR-CASE-010, FR-PIPE-053 |
| Dependencies | Storage design (A09). Open: ND-11. |

#### NFR-OPS-005 — Costs are visible and limited

| Field | Description |
|---|---|
| NFR ID | NFR-OPS-005 |
| Category | Deployment and Operations |
| Requirement | The cost of telephony, speech, AI, WhatsApp, SMS and hosting shall be visible for each period. A warning and an approved action shall apply before the budget limit is reached. |
| Rationale | The project is financed by one person, and voice and AI costs rise with use or misuse. |
| Measurement | Compare recorded use with provider bills and simulate reaching the warning level. |
| Acceptance Criteria | The difference between estimate and bill is explained. The warning arrives before the limit in T-39, and the approved action works without cutting off calls in progress. |
| Verification Method | Monthly review; simulation |
| Priority | **Must Have** (proposed). An uncontrolled bill could end the project. |
| Status | Requiring Validation |
| Requirement Type | Operational requirement |
| Needed By | Gate 1 – Before prototype development. Limit, warning and action are needed before any paid use, which may already occur in the prototype |
| Source | Vision 25.1, 25.2; FRD FR-CALL-001, FR-ADMIN-001 |
| Dependencies | Provider prices; ND-10. Open: T-39. |

#### NFR-OPS-006 — Protection against misuse of the phone service

| Field | Description |
|---|---|
| NFR ID | NFR-OPS-006 |
| Category | Deployment and Operations |
| Requirement | Repeated, automated or extremely long calls shall be detected and limited without blocking ordinary citizens who share a phone. |
| Rationale | Misuse could use up the capacity and the budget. |
| Measurement | Simulate repeated and very long calls as well as several people calling from one number. |
| Acceptance Criteria | Simulated misuse is limited as approved, and the shared-phone test is not blocked. |
| Verification Method | Simulation |
| Priority | **Should Have** (proposed). A real risk for a public number, but suitable limits are unknown. |
| Status | Requiring Validation |
| Requirement Type | Functional or design constraint. Detecting and limiting misuse is a behaviour. Consider describing it in the FRD at its next revision |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 25.2, 23; FRD FR-CALL-001, FR-CALL-007 |
| Dependencies | Telephony provider; approved limits. Open: T-05, T-39, ND-10. |

#### NFR-OPS-007 — Operation when the Admin is absent

| Field | Description |
|---|---|
| NFR ID | NFR-OPS-007 |
| Category | Deployment and Operations |
| Requirement | A written rule shall state what continues, what stops and what citizens hear when the Admin is unavailable. |
| Rationale | The assistant does not need the Admin to answer calls, but one person does all administration, review and system operation. |
| Measurement | Simulate an absence of the approved length and follow the rule. |
| Acceptance Criteria | Calls are handled, limited or declined as the rule states. Scheme information that becomes overdue is qualified. Access in an emergency follows ND-12. |
| Verification Method | Exercise |
| Priority | **Should Have** (proposed). The largest operational weakness of the first release. |
| Status | Requiring Validation |
| Requirement Type | Operational requirement |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 17.1, 25.2; FRD FR-CALL-002, FR-PIPE-064 |
| Dependencies | ND-12. |

### 4.15 Legal and Regulatory Considerations

#### NFR-LEGAL-001 — Legal and privacy review before real citizen data

| Field | Description |
|---|---|
| NFR ID | NFR-LEGAL-001 |
| Category | Legal and Regulatory Considerations |
| Requirement | A qualified review of the areas in vision Section 19.5 shall be completed, and its findings resolved or accepted in writing, before real citizens' information is handled, at the latest before the controlled pilot. |
| Rationale | The vision makes this review a prerequisite. |
| Measurement | Compare the review report with the list of areas and the open findings. |
| Acceptance Criteria | Each area has a recorded result from a qualified person. No finding marked as blocking is open. This document does not claim compliance. |
| Verification Method | Legal review; inspection of its record |
| Priority | **Must Have** (proposed). Explicit constraint in the vision (C5). |
| Status | Requiring Validation |
| Requirement Type | Legal or regulatory requirement |
| Needed By | Gate 2 – Before real citizen data |
| Source | Vision 19.5, 25.2; FRD FR-CONSENT-001, FR-RECORD-001, FR-RECORD-019 |
| Dependencies | A qualified reviewer. Open: OQ-014. |

#### NFR-LEGAL-002 — Duties linked to requirements

| Field | Description |
|---|---|
| NFR ID | NFR-LEGAL-002 |
| Category | Legal and Regulatory Considerations |
| Requirement | Each duty confirmed by the review shall be linked to the requirement, test or procedure that fulfils it. |
| Rationale | A review has no effect unless its results are carried out. |
| Measurement | Compare the list of confirmed duties with the linked items. |
| Acceptance Criteria | Every confirmed duty has a linked item or a recorded decision. Unconfirmed duties are marked as open. |
| Verification Method | Audit |
| Priority | **Should Have** (proposed). Follows from the review and cannot start before it. |
| Status | Requiring Validation |
| Requirement Type | Legal or regulatory requirement |
| Needed By | Gate 2 – Before real citizen data |
| Source | Vision 19.5; FRD FR-CONSENT-001, FR-RECORD-021 |
| Dependencies | NFR-LEGAL-001. Open: OQ-014. |

#### NFR-LEGAL-003 — Provider terms permit this use

| Field | Description |
|---|---|
| NFR ID | NFR-LEGAL-003 |
| Category | Legal and Regulatory Considerations |
| Requirement | Before real use, the terms of each telephony, speech, AI, WhatsApp and SMS provider shall be checked for public use, minors, data handling and required notices. |
| Rationale | A provider may restrict certain uses or require notices to callers. |
| Measurement | Inspect the terms with a fixed checklist and record the version and date. |
| Acceptance Criteria | Every provider in use has a completed checklist without an unresolved conflict. |
| Verification Method | Inspection; legal review where terms are unclear |
| Priority | **Must Have** (proposed). A breach could end the service without notice. |
| Status | Requiring Validation |
| Requirement Type | Legal or regulatory requirement |
| Needed By | Gate 2 – Before real citizen data |
| Source | Vision 19.5, 13.4; FRD FR-RECORD-019, FR-WA-007, FR-NOTIFY-005 |
| Dependencies | Provider selection. Open: OQ-004, OQ-010, OQ-045, OQ-053. |

#### NFR-LEGAL-004 — Permission to use official material

| Field | Description |
|---|---|
| NFR ID | NFR-LEGAL-004 |
| Category | Legal and Regulatory Considerations |
| Requirement | For each official source, the conditions for collecting, keeping copies and quoting shall be recorded before automated collection or long-term copying begins. |
| Rationale | Public information is not always free of conditions. |
| Measurement | Inspect the source register for the recorded conditions and the basis. |
| Acceptance Criteria | No source with unknown conditions is collected automatically or copied for long-term keeping. |
| Verification Method | Inspection |
| Priority | **Must Have** (proposed). Avoids unauthorized collection. |
| Status | Requiring Validation |
| Requirement Type | Legal or regulatory requirement |
| Needed By | Gate 1 – Before prototype development. Needed before any automated collection or long-term copying, which may already occur in the prototype |
| Source | Vision 20.1, 19.5; FRD FR-PIPE-006, FR-PIPE-007, FR-PIPE-009 |
| Dependencies | Review of source conditions. Open: OQ-030, OQ-037, OQ-039. |

#### NFR-LEGAL-005 — Accessibility duties clarified

| Field | Description |
|---|---|
| NFR ID | NFR-LEGAL-005 |
| Category | Legal and Regulatory Considerations |
| Requirement | The accessibility duties that apply to the phone service and the admin website shall be established and recorded. |
| Rationale | The vision lists them as an area for review. |
| Measurement | Check that the review result covers both interfaces. |
| Acceptance Criteria | The result names the applicable duties or states that none was found, with the reviewer and date. |
| Verification Method | Legal review |
| Priority | **Should Have** (proposed). The answer determines NFR-USE-003 and NFR-VOICE-007. |
| Status | Requiring Validation |
| Requirement Type | Legal or regulatory requirement |
| Needed By | Gate 3 – Before the controlled pilot |
| Source | Vision 19.5; FRD FR-CALL-001, FR-ADMIN-001 |
| Dependencies | A qualified reviewer. Open: ND-05, OQ-014. |

## 5. Unresolved Quantitative Targets

No figure is proposed here unless the vision already names it as a proposal. Each target is to be set from measurement, review or a decision by the project owner.

| ID | Target | How to determine it | Needed | Used by |
|---|---|---|---|---|
| T-01 | Delay before the assistant replies | Measure a working call on real phone lines in each language, then ask test callers what is acceptable | Before the controlled pilot | NFR-PERF-001, NFR-PERF-002, NFR-PERF-003, NFR-PERF-006, NFR-SCALE-001, NFR-SCALE-002 |
| T-02 | Limit for each part of the delay | Divide T-01 after measuring each part | Before the controlled pilot | NFR-PERF-002 |
| T-03 | Scheme lookup time | Set as a share of T-01 | Before the controlled pilot | NFR-PERF-004, NFR-SCALE-003 |
| T-04 | Admin website response time | Measure the main tasks with expected data | Before the controlled pilot | NFR-PERF-005, NFR-SCALE-004 |
| T-05 | Number of simultaneous calls | Estimate from the pilot plan and check provider limits (ND-02) | Before the controlled pilot | NFR-PERF-006, NFR-SCALE-001, NFR-SCALE-002, NFR-OPS-006 |
| T-06 | Document processing time | Measure with real official documents | When automated processing is approved | NFR-PERF-007 |
| T-07 | Service availability within operating hours | Decide operating hours first (ND-03), then measure during the pilot | Baseline in the pilot, target before public launch | NFR-REL-001 |
| T-08 | Time to resume after an interruption or return to an earlier release | Measure in an exercise | Before the controlled pilot | NFR-REL-007, NFR-OPS-003 |
| T-09 | Waiting time and repetitions for external providers | Measure normal provider behaviour; must fit within T-01 for calls | Before the prototype is tested with others | NFR-PERF-003, NFR-REL-002, NFR-REL-003 |
| T-10 | Expected size of catalogue, records and messages | Catalogue research and pilot estimate (ND-02) | Before capacity tests | NFR-PERF-004, NFR-PERF-005, NFR-SCALE-001, NFR-SCALE-003, NFR-SCALE-004 |
| T-11 | Capacity reserve above the expected number of calls | Decide after estimating demand and cost | Before the controlled pilot | NFR-SCALE-001 |
| T-12 | Inactive period before an admin session ends | Project-owner decision based on risk and convenience | Before real citizen data | NFR-SEC-004 |
| T-13 | Limit on failed sign-ins and further protection | Project-owner decision with security advice (ND-04) | Before real citizen data | NFR-SEC-003 |
| T-14 | Highest severity of an open security finding that may be accepted | Project-owner decision (ND-06) | Before real citizen data | NFR-SEC-008 |
| T-15 | Retention and deletion periods for records, temporary audio, transcripts and backups | Legal and privacy review (OQ-007, OQ-042, OQ-044). The vision suggests 12 months for call details and summaries as a starting point only | Before real citizen data | NFR-PRIV-003, NFR-PRIV-005, NFR-BACKUP-004 |
| T-16 | Time to answer citizens' data requests | Legal review (OQ-046) | Before real citizen data | NFR-PRIV-004 |
| T-17 | Accuracy of scheme facts | Baseline on the evaluation set, then decide (ND-07) | Before the controlled pilot | NFR-AI-001 |
| T-18 | Missed and wrong schemes | Baseline on the evaluation set (ND-07) | Before the controlled pilot | NFR-SCALE-003, NFR-AI-003 |
| T-19 | Correct grouping of eligibility conditions | Baseline on checked cases (ND-07) | Before the controlled pilot | NFR-AI-005 |
| T-20 | Action after a critical unsupported statement or a successful attack in live use | Project-owner decision (ND-08). The test condition itself is zero in the approved test set | Before real citizen data for attacks (NFR-SEC-009); before the controlled pilot for AI statements (NFR-AI-004) | NFR-SEC-009, NFR-AI-004 |
| T-21 | Permitted differences between repeated answers | Baseline (ND-07) | Before the controlled pilot | NFR-AI-006 |
| T-22 | Wrong confident answers and unnecessary refusals | Baseline, then weigh the two against each other (ND-07) | Before the controlled pilot | NFR-AI-007 |
| T-23 | Withdrawn (DEC-001): missed and needless hand-overs | Not applicable; there is no hand-over to a person | — | None |
| T-24 | Review interval and sample size for AI quality | Decide according to call volume and available time | Before the controlled pilot | NFR-AI-009, NFR-AI-010 |
| T-25 | Speech recognition quality for each language | Test on real phone lines (OQ-002, OQ-003) | Before a language is offered | NFR-VOICE-001, NFR-VOICE-003, NFR-VOICE-005 |
| T-26 | Wrong key facts remaining after confirmation | Test on real phone lines | Before a language is offered | NFR-VOICE-002, NFR-VOICE-003 |
| T-27 | Key facts understood by listeners | Listening test | Before a language is offered | NFR-VOICE-004 |
| T-28 | Test conditions: accents, ages, phones and noise | Project-owner decision after speaking with target users | Before speech tests | NFR-VOICE-005, NFR-VOICE-006 |
| T-29 | Reaction to silence, interruption and language change | Baseline from scripted calls (OQ-028) | Before the controlled pilot | NFR-VOICE-006 |
| T-30 | Success rate in user tests, with number and mix of volunteers | Baseline from a first round | Before the controlled pilot | NFR-VOICE-007, NFR-USE-001, NFR-USE-002 |
| T-31 | Slowest supported connection for the admin website | Project-owner decision (ND-18) | Before public launch | NFR-USE-005 |
| T-32 | Share of schemes reviewed in time, and the interval | Depends on catalogue size and review time (OQ-012). The vision proposes 30 days | Before the controlled pilot | NFR-DATA-003 |
| T-33 | Share of planted errors and duplicates found | Baseline with real document types | When automated checks are approved | NFR-DATA-004 |
| T-34 | Permitted data loss (RPO) and recovery time (RTO) | Project-owner decision on acceptable loss and effort (ND-11) | Before real citizen data | NFR-BACKUP-001, NFR-BACKUP-002 |
| T-35 | Retention of logs, activity history and scheme versions | Legal review (OQ-007, OQ-037, OQ-044) | Before real citizen data | NFR-SEC-010, NFR-DATA-005, NFR-MON-005 |
| T-36 | Time to react to and report an incident | Legal review (see Section 8) | Before real citizen data | NFR-SEC-012 |
| T-37 | Interval between restore exercises | Project-owner decision based on effort | Before real citizen data | NFR-BACKUP-002 |
| T-38 | Time until a failure is noticed | Decide from operating hours and effect on citizens | Before the controlled pilot | NFR-MON-001, NFR-MON-002, NFR-MON-003, NFR-MON-004 |
| T-39 | Budget limit and warning level | Project-owner decision (ND-10) | Before any paid use | NFR-OPS-005, NFR-OPS-006 |
| T-40 | Time until a suspension, correction or rollback reaches callers | Project-owner decision, checked against what testing shows is achievable. The FRD expects a suspended scheme to leave guidance at once | Before the controlled pilot | NFR-DATA-007 |
| T-41 | Validity period of a Case File link | Project-owner decision after a security and privacy review (OQ-054). No period is suggested | Before real citizen data | NFR-SEC-013 |

## 6. Decisions Requiring Project-Owner Approval

The suggestions are starting points, not decisions. ND-01 was settled when the project owner approved version 0.12 on 19 December 2026. The other 17 decisions remain open. DEC-007 to DEC-020 answer none of them. ND-04 now also names account recovery, which the draft had mentioned only as a suggestion. The project owner will revisit them after the architecture work, which must therefore treat them as open and must not assume an answer. DEC-001 is a separate product decision. It changed the wording of ND-03, ND-08, ND-12 and ND-18 but answers none of them. If one of them is needed earlier, such as ND-10 before any paid use, the related activity waits.

| ID | Question | Why it matters | Suggestion | Needed | Used by |
|---|---|---|---|---|---|
| ND-01 | Approve, change or reject this draft. **Settled on 19 December 2026: version 0.12 approved** | Nothing here is final until then. Formal audits of the FRD are still to be accepted by you. | Review after the FRD | Before architecture relies on it | Whole document |
| ND-02 | How many citizens, calls and schemes are expected in the pilot? | It determines capacity, cost and test size. | Start with a small, named pilot group | Before capacity tests | NFR-SCALE-001 |
| ND-03 | During which hours should the phone service work? | A percentage has no meaning without hours. The AI assistant is not tied to a person's working hours, but cost, monitoring and provider limits affect it. | Publish only the hours that can be paid for and monitored | Before the controlled pilot | NFR-REL-001 |
| ND-04 | Must sign-in need a second proof, such as a code on your phone, and how do you regain access safely if you lose it? | Your account opens everything. | Yes, with a safe recovery route | Before real citizen data | NFR-SEC-003 |
| ND-05 | Which accessibility reference applies to the website and the phone service? | Without one, "accessible" cannot be tested. | Decide after the legal review | Before the admin website is designed | NFR-VOICE-007, NFR-USE-003, NFR-LEGAL-005 |
| ND-06 | Which security checklist applies, and will an outside person test it? | You should not be the only one checking your own work. | Use a published list, with an outside test before real citizen data is handled | Before real citizen data | NFR-SEC-008 |
| ND-07 | Who prepares and checks the AI test questions, and what results are acceptable? | All AI quality targets depend on it. | Measure first, then decide; have answers checked by a second person | Before AI evaluation | NFR-AI-001, NFR-AI-003, NFR-AI-005, NFR-AI-006, NFR-AI-007, NFR-AI-009 |
| ND-08 | Which wrong statements are critical, and what happens after one? | It decides when the service must be paused. | Treat invented schemes, amounts and deadlines, promised approval, government identity and promised human help as critical | Before the controlled pilot | NFR-AI-004 |
| ND-09 | How many environments are needed? | More environments cost time and money. | Test and live separated; add staging only when there is a reason | Before real citizen data | NFR-OPS-001 |
| ND-10 | What is the monthly limit, and what happens when it is reached? | Voice and AI costs can rise quickly. | Set a limit, and stop new calls politely instead of cutting off current ones | Before any paid use | NFR-OPS-005, NFR-OPS-006 |
| ND-11 | How much data may be lost, and how long may recovery take? | These are RPO and RTO. They determine backup effort and cost. | Decide separately for the catalogue and for citizen records | Before real citizen data | NFR-BACKUP-001, NFR-BACKUP-002, NFR-BACKUP-003, NFR-OPS-004 |
| ND-12 | Who can administer the system if you are ill or unavailable? | The assistant may continue, but nobody could correct scheme information or react to a failure. | Define a safe pause. Naming another person would add a human actor and would need a change to DEC-002 | Before the controlled pilot | NFR-MAINT-003, NFR-MON-003, NFR-OPS-007 |
| ND-13 | In which locations may citizen data be stored or processed? | Provider choice and legal duties may depend on it. | Decide with the legal review | Before choosing providers | NFR-PRIV-006, NFR-BACKUP-003 |
| ND-14 | Which interface formats and internal boundaries will be used? | This belongs to architecture. | Decide in A02 and A10 | During architecture | NFR-MAINT-001, NFR-INTER-001 |
| ND-15 | How much effort should go into being able to change providers? | Full independence is expensive. | Keep provider-specific parts together; do not run two providers | During architecture | NFR-INTER-002 |
| ND-16 | May real conversations be used to check quality? | It needs consent and a defined purpose. | Use invented conversations until this has been reviewed | Before the controlled pilot | NFR-PRIV-008, NFR-AI-010 |
| ND-17 | What message volume is expected on WhatsApp? | Provider limits and cost depend on it. | Decide together with OQ-004 | Before WhatsApp is used | NFR-SCALE-004 |
| ND-18 | Must the admin website work on your phone and on a slow connection? | It affects design effort. | At least for the overview and items that need attention | Before the admin website is designed | NFR-USE-005 |

### 6.1 FRD questions that also block requirements here

| Question | Topic | Affected |
|---|---|---|
| OQ-001 | Scheme catalogue | NFR-PERF-004, NFR-SCALE-003, NFR-AI-003 |
| OQ-002 | Speech capability | NFR-PERF-001, NFR-PERF-002, NFR-VOICE-001, NFR-VOICE-002, NFR-VOICE-004, NFR-VOICE-005 |
| OQ-003 | Rajasthani varieties | NFR-VOICE-003 |
| OQ-004 | WhatsApp readiness | NFR-REL-008, NFR-SCALE-004, NFR-LEGAL-003 |
| OQ-006 | Consent wording and mechanism | NFR-PRIV-001, NFR-PRIV-010 |
| OQ-007 | Retention periods | NFR-SEC-010, NFR-PRIV-003, NFR-PRIV-011, NFR-BACKUP-004 |
| OQ-008 | Caller recognition and verification | NFR-PRIV-009 |
| OQ-010 | Phone number and charges | NFR-LEGAL-003 |
| OQ-012 | Reverification policy | NFR-DATA-003 |
| OQ-013 | Numerical targets | NFR-AI-001, NFR-AI-010 |
| OQ-014 | Legal and privacy review | NFR-SEC-012, NFR-PRIV-001, NFR-PRIV-010, NFR-VOICE-007, NFR-USE-003, NFR-LEGAL-001, NFR-LEGAL-002, NFR-LEGAL-005 |
| OQ-016 | Case File contents | NFR-PRIV-002 |
| OQ-017 | Assistance record and Case File | NFR-REL-006 |
| OQ-018 | Information about another person or a child | NFR-PRIV-002, NFR-PRIV-007 |
| OQ-021 | Automated assistant and provider disclosure. Resolved at product level by DEC-012 | NFR-PRIV-010 |
| OQ-022 | Sharing links on a voice call | NFR-USE-004 |
| OQ-024 | Managing authorized user access | NFR-SEC-001, NFR-SEC-002 |
| OQ-025 | Rajasthani without a validated variety | NFR-VOICE-003 |
| OQ-026 | Availability of the phone assistant | NFR-REL-001, NFR-REL-004, NFR-SCALE-002 |
| OQ-028 | Conversation limits | NFR-PERF-003, NFR-REL-002, NFR-VOICE-006, NFR-MAINT-004 |
| OQ-029 | Approval of the Scheme Data Pipeline | NFR-DATA-006 |
| OQ-030 | Official sources and automated access | NFR-INTER-003, NFR-LEGAL-004 |
| OQ-031 | Formats and extraction quality | NFR-PERF-007, NFR-SEC-011, NFR-DATA-004 |
| OQ-032 | Publication conditions | NFR-MAINT-005, NFR-DATA-002 |
| OQ-034 | Change checks and doubtful information | NFR-DATA-003, NFR-MON-004 |
| OQ-036 | Processing and retry limits | NFR-REL-002, NFR-REL-003 |
| OQ-037 | Keeping source copies and versions | NFR-DATA-005, NFR-LEGAL-004 |
| OQ-039 | Personal information in official documents | NFR-LEGAL-004 |
| OQ-040 | Guardian authority and child participation | NFR-PRIV-007 |
| OQ-041 | Minors who call alone | NFR-PRIV-007 |
| OQ-042 | Effects of withdrawal | NFR-PRIV-003, NFR-BACKUP-004 |
| OQ-043 | Representatives and sensitive information | NFR-PRIV-009 |
| OQ-044 | Temporary audio, transcripts and logs | NFR-PRIV-003, NFR-PRIV-005, NFR-MON-005 |
| OQ-045 | Provider data handling | NFR-SEC-005, NFR-SEC-006, NFR-PRIV-005, NFR-PRIV-006, NFR-PRIV-011, NFR-LEGAL-003 |
| OQ-046 | Citizen data requests | NFR-PRIV-004 |
| OQ-048 | Scheme status definitions | NFR-DATA-007 |
| OQ-050 | Recovery of the Admin's access | NFR-SEC-003 |
| OQ-052 | WhatsApp conversations | No requirement for the open details yet; see Section 9.5 |
| OQ-053 | SMS provider | NFR-REL-008, NFR-PRIV-006, NFR-LEGAL-003 |
| OQ-054 | Case File link security | NFR-SEC-013 |
| OQ-055 | Case File delivery in special cases | NFR-USE-004 |

## 7. Assumptions, Dependencies and Gaps

### 7.1 Assumptions

| Assumption | If it is wrong |
|---|---|
| The FRD scope stays broadly as in version 1.13 | Affected requirements must be reviewed |
| The pilot is small and one Admin administers the system | Capacity, monitoring and continuity need new targets |
| Outside providers will be used for telephony, speech, AI, WhatsApp and SMS (vision constraint) | Provider requirements change |
| Test speakers and volunteers can be found, including native speakers of each variety | Language quality cannot be shown, and the language cannot be offered |

### 7.2 External dependencies

Telephony, speech, AI, WhatsApp, SMS and hosting providers (none selected); official sources and their conditions; a qualified legal and privacy reviewer; native speakers and volunteers; an approved scheme catalogue.

### 7.3 Security and privacy gaps

| Gap | Effect | Related |
|---|---|---|
| No rule for minors, guardians or minors calling alone | No identifying information about a minor may be stored | OQ-018, OQ-040, OQ-041 |
| No verification procedure | Earlier records cannot be used on a call | OQ-008, OQ-043 |
| No retention or deletion periods, including backups | Deletion cannot be tested | T-15, T-35 |
| Disclosure and consent wording and consent evidence not approved | No optional record may be kept | OQ-006 |
| Design and validity period of the Case File link undefined | No link may be sent to a real citizen | T-41, OQ-054 |
| Provider handling of audio and text unknown | No provider may receive real citizen information | OQ-045, ND-13 |
| Recovery of the Admin account undefined | Loss of the account could block administration or open the system to others | ND-04, OQ-050 |
| No incident procedure or confirmed reporting duties | An incident could be handled too late | T-36 |
| One person controls, reviews and approves everything | Mistakes or misuse may not be noticed by anyone else | OQ-033 (decided by DEC-019: compensating safeguards instead of a second approver), ND-12 |
| Security architecture not started | Security methods cannot yet be inspected | A11 |

## 8. Matters for Legal Review

**This is not legal advice, and no compliance is claimed.** The notes below come from a short search of secondary sources (law-firm and press reports) on 16 December 2026. They were not checked against the official Gazette text, and later changes may exist. They show a reviewer where to start and create no requirement by themselves.

| Area | What was reported | Question for the reviewer |
|---|---|---|
| Digital Personal Data Protection Act, 2023 and Rules, 2025 | The Rules were notified in mid-November 2025 and take effect in phases. Most duties are reported to begin about 18 months later, around mid-May 2027. Sources differ by a day or two ([AZB](https://www.azbpartners.com/bank/update-indias-digital-personal-data-protection-framework-comes-into-effect/), [SCC Online](https://www.scconline.com/blog/post/2025/11/14/meity-notified-digital-personal-data-protection-rules-2025/)) | Which duties apply, from when, and to whom? Has the schedule changed? |
| Children's data | Verifiable parental consent is reported as required, with exemptions for certain bodies such as educational institutions ([AZB](https://www.azbpartners.com/bank/update-indias-digital-personal-data-protection-framework-comes-into-effect/), [Mondaq](https://www.mondaq.com/regulatory-update-notification-of-the-digital-personal-data-protection-rules-2025/1713500)) | Who counts as a child, what consent is valid by phone, and does any exemption apply? None should be assumed |
| Cybersecurity incidents | CERT-In directions of April 2022 are reported to require certain incidents to be reported within six hours and logs to be kept for 180 days ([Linklaters](https://www.linklaters.com/en/insights/blogs/digilinks/2022/may/india-new-and-onerous-cyber-security-framework-and-breach-reporting-obligations), [Nishith Desai](https://nishithdesai.com/research-and-articles/hotline/technology-law-analysis/cyber-security-india-revamps-rules-on-mandatory-incident-reporting-allied-compliances-5507)) | Do they apply, are they current, and how do they fit with short log retention? |
| Accessibility | Reports differ on whether the disability-rights rules and the standard IS 17802 bind private websites. Draft changes were reported in 2026 ([AZB](https://www.azbpartners.com/bank/bridging-the-digital-divide-indias-evolving-accessibility-framework/), [Law.asia](https://law.asia/india-digital-accessibility-rules/)) | Which duties apply to the website and to a phone service? |
| Telecommunications and messaging | Not researched | Which rules apply to the number, an AI-operated service, recording, WhatsApp messages and SMS? |
| Official material | Not researched | May documents be collected automatically, kept and quoted? |
| Government data handling and AI | Not researched. No government partnership is assumed | Do any duties apply without a partnership? Are there duties to disclose AI use? |

The possible conflict between keeping security logs and deleting personal information early affects T-15, T-35 and NFR-MON-005. Keeping personal content out of logs reduces it, but the periods need a decision.

## 9. Traceability

### 9.1 By requirement

Workflows are derived from shared functional requirements. The architecture areas have not been started, so they show only where the requirement should be addressed.

| NFR | FRD requirements | FRD workflows | Future architecture area |
|---|---|---|---|
| NFR-PERF-001 | FR-VOICE-001, FR-VOICE-010, FR-ERROR-001 | WF-01, WF-34 | A04, A05, A09 |
| NFR-PERF-002 | FR-VOICE-001, FR-ERROR-003 | WF-01 | A04, A05, A09 |
| NFR-PERF-003 | FR-VOICE-008, FR-ERROR-001, FR-CALL-012 | WF-34 | A04, A05, A09 |
| NFR-PERF-004 | FR-DISC-001, FR-PIPE-050 | WF-05, WF-22 | A04, A05, A09 |
| NFR-PERF-005 | FR-ADMIN-001, FR-SCHEME-002, FR-CASEADM-001 | WF-12, WF-14 | A04, A05, A09 |
| NFR-PERF-006 | FR-PIPE-018, FR-PIPE-058, FR-VOICE-001 | WF-01, WF-19, WF-26 | A04, A05, A09 |
| NFR-PERF-007 | FR-PIPE-018, FR-PIPE-063 | WF-19, WF-26 | A04, A05, A09 |
| NFR-REL-001 | FR-CALL-001, FR-CALL-002 | WF-01 | A02, A05, A12 |
| NFR-REL-002 | FR-ERROR-001, FR-ERROR-003, FR-CALL-012 | WF-34 | A02, A05, A12 |
| NFR-REL-003 | FR-PIPE-059, FR-PIPE-060, FR-RECORD-020, FR-NOTIFY-004, FR-NOTIFY-005 | WF-16, WF-26, WF-30, WF-35 | A02, A05, A12 |
| NFR-REL-004 | FR-ERROR-001, FR-CALL-002, FR-CALL-012 | WF-01, WF-34 | A02, A05, A12 |
| NFR-REL-005 | FR-RECORD-001, FR-CASE-010, FR-PIPE-061, FR-ERROR-008 | WF-01, WF-02, WF-10, WF-26 | A02, A05, A12 |
| NFR-REL-006 | FR-CASE-002, FR-PIPE-053, FR-PIPE-054, FR-CONSENT-003 | WF-10, WF-15, WF-22, WF-25 | A02, A05, A12 |
| NFR-REL-007 | FR-PIPE-061, FR-ADMIN-001, FR-CALL-010 | WF-01, WF-14, WF-26 | A02, A05, A12 |
| NFR-REL-008 | FR-CASE-016, FR-WA-008, FR-WA-013, FR-NOTIFY-003, FR-NOTIFY-005, FR-ERROR-009 | WF-16, WF-35 | A02, A05, A12 |
| NFR-SCALE-001 | FR-CALL-001, FR-VOICE-001 | WF-01 | A02, A09, A12 |
| NFR-SCALE-002 | FR-CALL-002, FR-ERROR-001 | WF-01 | A02, A09, A12 |
| NFR-SCALE-003 | FR-DISC-001, FR-PIPE-050, FR-SCHEME-011 | WF-05, WF-12, WF-22 | A02, A09, A12 |
| NFR-SCALE-004 | FR-CASEADM-001, FR-WA-002, FR-RECORD-001 | WF-01, WF-14, WF-16 | A02, A09, A12 |
| NFR-SCALE-005 | FR-NEED-005 | WF-04 | A02, A09, A12 |
| NFR-SEC-001 | FR-AUTH-001, FR-AUTH-005, FR-AUTH-006, FR-CASE-012, FR-RECORD-006, FR-NOTIFY-006 | WF-14, WF-29, WF-35 | A11 |
| NFR-SEC-002 | FR-AUTH-006 | — | A11 |
| NFR-SEC-003 | FR-AUTH-001, FR-AUTH-002 | WF-14 | A11 |
| NFR-SEC-004 | FR-AUTH-003, FR-AUTH-004 | — | A11 |
| NFR-SEC-005 | FR-AUTH-001, FR-RECORD-019 | WF-14, WF-30 | A11 |
| NFR-SEC-006 | FR-RECORD-001, FR-CASE-001, FR-RECORD-016 | WF-01, WF-10, WF-35 | A11 |
| NFR-SEC-007 | FR-AUTH-001 | WF-14 | A11 |
| NFR-SEC-008 | FR-AUTH-005, FR-RECORD-009, FR-SCHEME-001 | WF-12, WF-14 | A11 |
| NFR-SEC-009 | FR-PIPE-020, FR-PIPE-052, FR-VOICE-011, FR-RECORD-014 | WF-19, WF-22, WF-29 | A11 |
| NFR-SEC-010 | FR-ADMIN-008, FR-PIPE-054, FR-PIPE-057, FR-RECORD-015 | WF-22, WF-25, WF-29 | A11 |
| NFR-SEC-011 | FR-PIPE-005, FR-PIPE-006, FR-PIPE-010 | WF-18 | A11 |
| NFR-SEC-012 | FR-ERROR-010, FR-ADMIN-009 | WF-27, WF-30 | A11 |
| NFR-SEC-013 | FR-NOTIFY-005, FR-NOTIFY-006, FR-AUTH-005, FR-CASE-012 | WF-14, WF-29, WF-35 | A11 |
| NFR-PRIV-001 | FR-CONSENT-002, FR-CONSENT-003, FR-CONSENT-017 | WF-15, WF-27, WF-28 | A09, A11 |
| NFR-PRIV-002 | FR-CONSENT-008, FR-NEED-003, FR-RECORD-009, FR-WA-010, FR-CASE-016 | WF-04, WF-14, WF-15, WF-16, WF-35 | A09, A11 |
| NFR-PRIV-003 | FR-RECORD-008, FR-RECORD-016, FR-RECORD-017, FR-CONSENT-019, FR-CASE-016 | WF-15, WF-16, WF-27, WF-30, WF-35 | A09, A11 |
| NFR-PRIV-004 | FR-RECORD-020, FR-RECORD-021, FR-RECORD-022 | WF-30 | A09, A11 |
| NFR-PRIV-005 | FR-RECORD-010, FR-RECORD-016, FR-RECORD-017 | — | A09, A11 |
| NFR-PRIV-006 | FR-RECORD-019, FR-RECORD-023, FR-CONSENT-020 | WF-27, WF-30 | A09, A11 |
| NFR-PRIV-007 | FR-CONSENT-010, FR-CONSENT-011, FR-CONSENT-012, FR-CONSENT-014, FR-CONSENT-015 | WF-28 | A09, A11 |
| NFR-PRIV-008 | FR-RECORD-018 | — | A09, A11 |
| NFR-PRIV-009 | FR-RECORD-004, FR-RECORD-012, FR-RECORD-013, FR-RECORD-014 | WF-02, WF-29 | A09, A11 |
| NFR-PRIV-010 | FR-CALL-013, FR-CONSENT-001, FR-WA-011 | WF-01, WF-15, WF-16 | A09, A11 |
| NFR-PRIV-011 | FR-PIPE-023, FR-RECORD-001, FR-CASE-003, FR-NEED-003 | WF-01, WF-04, WF-10, WF-19 | A09, A11 |
| NFR-AI-001 | FR-BENEFIT-002, FR-DOC-001, FR-APPLY-004, FR-PIPE-050 | WF-07, WF-08, WF-09, WF-22, WF-33 | A06, A08 |
| NFR-AI-002 | FR-SOURCE-005, FR-PIPE-038, FR-PIPE-050, FR-DISC-009 | WF-05, WF-13, WF-19, WF-22 | A06, A08 |
| NFR-AI-003 | FR-DISC-001, FR-DISC-006, FR-NEED-002 | WF-04, WF-05, WF-34 | A06, A08 |
| NFR-AI-004 | FR-ELIG-008, FR-APPLY-007, FR-CALL-004, FR-ERROR-004, FR-PIPE-020 | WF-01, WF-05, WF-06, WF-09, WF-19 | A06, A08 |
| NFR-AI-005 | FR-ELIG-002, FR-ELIG-003, FR-ELIG-004, FR-ELIG-005, FR-ELIG-006 | WF-06, WF-34 | A06, A08 |
| NFR-AI-006 | FR-LANG-011, FR-VOICE-009 | WF-03 | A06, A08 |
| NFR-AI-007 | FR-CALL-012, FR-ELIG-006, FR-DISC-006, FR-VOICE-005 | WF-04, WF-05, WF-06, WF-34 | A06, A08 |
| NFR-AI-009 | FR-PIPE-050, FR-ERROR-006, FR-DISC-001 | WF-05, WF-06, WF-22, WF-24 | A06, A08 |
| NFR-AI-010 | FR-SCHEME-023, FR-RECORD-002, FR-SOURCE-005 | WF-13, WF-14, WF-25, WF-34 | A06, A08 |
| NFR-AI-011 | FR-CALL-012, FR-CALL-015, FR-CALL-002 | WF-01, WF-34 | A06, A08 |
| NFR-VOICE-001 | FR-LANG-001, FR-LANG-002, FR-VOICE-010 | WF-01, WF-03, WF-34 | A05 |
| NFR-VOICE-002 | FR-VOICE-006, FR-ELIG-001 | WF-04, WF-06 | A05 |
| NFR-VOICE-003 | FR-LANG-003, FR-LANG-004, FR-LANG-010 | WF-03 | A05 |
| NFR-VOICE-004 | FR-VOICE-001, FR-VOICE-009, FR-LANG-009 | WF-01 | A05 |
| NFR-VOICE-005 | FR-VOICE-010, FR-ERROR-002, FR-CALL-009 | WF-01, WF-04, WF-34 | A05 |
| NFR-VOICE-006 | FR-CALL-007, FR-CALL-008, FR-LANG-007, FR-LANG-008 | WF-03 | A05 |
| NFR-VOICE-007 | FR-VOICE-009, FR-CALL-007, FR-CALL-009, FR-LANG-010 | WF-03, WF-04, WF-34 | A05 |
| NFR-USE-001 | FR-CALL-003, FR-VOICE-002, FR-CALL-006 | WF-01, WF-04, WF-34 | A03, A05 |
| NFR-USE-002 | FR-LANG-009, FR-VOICE-009, FR-DISC-007 | WF-05 | A03, A05 |
| NFR-USE-003 | FR-ADMIN-001, FR-SCHEME-002, FR-CASEADM-002 | WF-12, WF-14 | A03, A05 |
| NFR-USE-004 | FR-VOICE-001, FR-CALL-001, FR-DISC-009 | WF-01, WF-05 | A03, A05 |
| NFR-USE-005 | FR-ADMIN-001, FR-ADMIN-006 | WF-14 | A03, A05 |
| NFR-USE-006 | FR-ERROR-001, FR-ERROR-008, FR-ERROR-010, FR-VOICE-010 | WF-01, WF-02, WF-10, WF-34 | A03, A05 |
| NFR-MAINT-001 | FR-PIPE-050, FR-VOICE-001, FR-ADMIN-001 | WF-01, WF-14, WF-22 | A02, A04 |
| NFR-MAINT-002 | FR-PIPE-050, FR-PIPE-052, FR-CONSENT-017, FR-AUTH-005, FR-ELIG-002 | WF-06, WF-14, WF-15, WF-22, WF-27 | A02, A04 |
| NFR-MAINT-003 | FR-ADMIN-001, FR-PIPE-062 | WF-14, WF-26 | A02, A04 |
| NFR-MAINT-004 | FR-VERIFY-004, FR-CALL-007, FR-AUTH-004 | WF-13 | A02, A04 |
| NFR-MAINT-005 | FR-SCHEME-001, FR-PIPE-024, FR-PIPE-047 | WF-12, WF-19, WF-22 | A02, A04 |
| NFR-MAINT-006 | FR-NEED-002, FR-LANG-005 | WF-03, WF-04 | A02, A04 |
| NFR-INTER-001 | FR-PIPE-050, FR-ERROR-001 | WF-22 | A10 |
| NFR-INTER-002 | FR-ERROR-001, FR-RECORD-019, FR-VOICE-001 | WF-01, WF-30 | A10 |
| NFR-INTER-003 | FR-APPLY-007, FR-PIPE-008 | WF-09, WF-18 | A10 |
| NFR-INTER-004 | FR-SCHEME-002, FR-PIPE-053 | WF-12, WF-22, WF-25 | A10 |
| NFR-DATA-001 | FR-SOURCE-001, FR-SOURCE-002, FR-PIPE-038, FR-PIPE-041 | WF-12, WF-19, WF-21 | A07, A08 |
| NFR-DATA-002 | FR-PIPE-025, FR-PIPE-028, FR-SCHEME-007 | WF-12, WF-20 | A07, A08 |
| NFR-DATA-003 | FR-VERIFY-004, FR-PIPE-013, FR-PIPE-064, FR-SCHEME-019 | WF-13, WF-23, WF-26, WF-33 | A07, A08 |
| NFR-DATA-004 | FR-PIPE-028, FR-PIPE-030, FR-PIPE-033, FR-PIPE-035 | WF-18, WF-20, WF-24 | A07, A08 |
| NFR-DATA-005 | FR-PIPE-053, FR-PIPE-054, FR-PIPE-056 | WF-22, WF-25 | A07, A08 |
| NFR-DATA-006 | FR-PIPE-023, FR-PIPE-050, FR-PIPE-017, FR-VERIFY-009 | WF-13, WF-19, WF-22, WF-23 | A07, A08 |
| NFR-DATA-007 | FR-SCHEME-010, FR-SCHEME-012, FR-SCHEME-013, FR-SCHEME-016, FR-DISC-011, FR-PIPE-056 | WF-12, WF-22, WF-25, WF-31, WF-32 | A07, A08 |
| NFR-BACKUP-001 | FR-PIPE-053, FR-RECORD-001, FR-CONSENT-003 | WF-01, WF-15, WF-22, WF-25 | A09, A12 |
| NFR-BACKUP-002 | FR-ERROR-001, FR-PIPE-053 | WF-22, WF-25 | A09, A12 |
| NFR-BACKUP-003 | FR-RECORD-008, FR-PIPE-057 | WF-15, WF-25, WF-27, WF-30 | A09, A12 |
| NFR-BACKUP-004 | FR-RECORD-008, FR-CONSENT-019, FR-RECORD-021 | WF-15, WF-27, WF-30 | A09, A12 |
| NFR-MON-001 | FR-ADMIN-001, FR-CALL-001, FR-ERROR-001 | WF-01, WF-14 | A12 |
| NFR-MON-002 | FR-ERROR-001, FR-ERROR-003, FR-RECORD-019 | WF-30 | A12 |
| NFR-MON-003 | FR-ADMIN-006, FR-ADMIN-007, FR-PIPE-062 | WF-14, WF-26 | A12 |
| NFR-MON-004 | FR-PIPE-058, FR-PIPE-063, FR-PIPE-064, FR-SOURCE-007 | WF-26, WF-32 | A12 |
| NFR-MON-005 | FR-RECORD-018, FR-RECORD-023, FR-ERROR-010 | WF-30 | A12 |
| NFR-OPS-001 | FR-RECORD-018, FR-PIPE-050 | WF-22 | A12 |
| NFR-OPS-002 | FR-PIPE-050, FR-CONSENT-017 | WF-15, WF-22, WF-27 | A12 |
| NFR-OPS-003 | FR-ERROR-001 | — | A12 |
| NFR-OPS-004 | FR-CASE-010, FR-PIPE-053 | WF-02, WF-10, WF-22, WF-25 | A12 |
| NFR-OPS-005 | FR-CALL-001, FR-ADMIN-001 | WF-01, WF-14 | A12 |
| NFR-OPS-006 | FR-CALL-001, FR-CALL-007 | WF-01 | A12 |
| NFR-OPS-007 | FR-CALL-002, FR-PIPE-064 | WF-01, WF-26 | A12 |
| NFR-LEGAL-001 | FR-CONSENT-001, FR-RECORD-001, FR-RECORD-019 | WF-01, WF-15, WF-30 | A11 |
| NFR-LEGAL-002 | FR-CONSENT-001, FR-RECORD-021 | WF-15, WF-30 | A11 |
| NFR-LEGAL-003 | FR-RECORD-019, FR-WA-007, FR-NOTIFY-005 | WF-16, WF-30, WF-35 | A11 |
| NFR-LEGAL-004 | FR-PIPE-006, FR-PIPE-007, FR-PIPE-009 | WF-17, WF-18 | A11 |
| NFR-LEGAL-005 | FR-CALL-001, FR-ADMIN-001 | WF-01, WF-14 | A11 |

### 9.2 By workflow

| Workflow | Name | Directly related NFRs |
|---|---|---|
| WF-01 | First-time citizen call | NFR-PERF-001, NFR-PERF-002, NFR-PERF-006, NFR-REL-001, NFR-REL-004, NFR-REL-005, NFR-REL-007, NFR-SCALE-001, NFR-SCALE-002, NFR-SCALE-004, NFR-SEC-006, NFR-PRIV-010, NFR-PRIV-011, NFR-AI-004, NFR-AI-011, NFR-VOICE-001, NFR-VOICE-004, NFR-VOICE-005, NFR-USE-001, NFR-USE-004, NFR-USE-006, NFR-MAINT-001, NFR-INTER-002, NFR-BACKUP-001, NFR-MON-001, NFR-OPS-005, NFR-OPS-006, NFR-OPS-007, NFR-LEGAL-001, NFR-LEGAL-005 |
| WF-02 | Returning citizen | NFR-REL-005, NFR-PRIV-009, NFR-USE-006, NFR-OPS-004 |
| WF-03 | Language selection and switching | NFR-AI-006, NFR-VOICE-001, NFR-VOICE-003, NFR-VOICE-006, NFR-VOICE-007, NFR-MAINT-006 |
| WF-04 | Citizen requirement identification | NFR-SCALE-005, NFR-PRIV-002, NFR-PRIV-011, NFR-AI-003, NFR-AI-007, NFR-VOICE-002, NFR-VOICE-005, NFR-VOICE-007, NFR-USE-001, NFR-MAINT-006 |
| WF-05 | Scheme discovery | NFR-PERF-004, NFR-SCALE-003, NFR-AI-002, NFR-AI-003, NFR-AI-004, NFR-AI-007, NFR-AI-009, NFR-USE-002, NFR-USE-004 |
| WF-06 | Eligibility guidance | NFR-AI-004, NFR-AI-005, NFR-AI-007, NFR-AI-009, NFR-VOICE-002, NFR-MAINT-002 |
| WF-07 | Benefits guidance | NFR-AI-001 |
| WF-08 | Required-document guidance | NFR-AI-001 |
| WF-09 | Application procedure guidance | NFR-AI-001, NFR-AI-004, NFR-INTER-003 |
| WF-10 | Case File creation and update | NFR-REL-005, NFR-REL-006, NFR-SEC-006, NFR-PRIV-011, NFR-USE-006, NFR-OPS-004 |
| WF-12 | Admin scheme creation and update | NFR-PERF-005, NFR-SCALE-003, NFR-SEC-008, NFR-USE-003, NFR-MAINT-005, NFR-INTER-004, NFR-DATA-001, NFR-DATA-002, NFR-DATA-007 |
| WF-13 | Admin source verification | NFR-AI-002, NFR-AI-010, NFR-MAINT-004, NFR-DATA-003, NFR-DATA-006 |
| WF-14 | Admin review of assistance records | NFR-PERF-005, NFR-REL-007, NFR-SCALE-004, NFR-SEC-001, NFR-SEC-003, NFR-SEC-005, NFR-SEC-007, NFR-SEC-008, NFR-SEC-013, NFR-PRIV-002, NFR-AI-010, NFR-USE-003, NFR-USE-005, NFR-MAINT-001, NFR-MAINT-002, NFR-MAINT-003, NFR-MON-001, NFR-MON-003, NFR-OPS-005, NFR-LEGAL-005 |
| WF-15 | Consent and refusal | NFR-REL-006, NFR-PRIV-001, NFR-PRIV-002, NFR-PRIV-003, NFR-PRIV-010, NFR-MAINT-002, NFR-BACKUP-001, NFR-BACKUP-003, NFR-BACKUP-004, NFR-OPS-002, NFR-LEGAL-001, NFR-LEGAL-002 |
| WF-16 | WhatsApp conversation and summary | NFR-REL-003, NFR-REL-008, NFR-SCALE-004, NFR-PRIV-002, NFR-PRIV-003, NFR-PRIV-010, NFR-LEGAL-003 |
| WF-17 | Registering a new source | NFR-LEGAL-004 |
| WF-18 | Collecting an official document | NFR-SEC-011, NFR-INTER-003, NFR-DATA-004, NFR-LEGAL-004 |
| WF-19 | Extracting and structuring information | NFR-PERF-006, NFR-PERF-007, NFR-SEC-009, NFR-PRIV-011, NFR-AI-002, NFR-AI-004, NFR-MAINT-005, NFR-DATA-001, NFR-DATA-006 |
| WF-20 | Validating a draft | NFR-DATA-002, NFR-DATA-004 |
| WF-21 | Reviewing and correcting a draft | NFR-DATA-001 |
| WF-22 | Approving and publishing a scheme | NFR-PERF-004, NFR-REL-006, NFR-SCALE-003, NFR-SEC-009, NFR-SEC-010, NFR-AI-001, NFR-AI-002, NFR-AI-009, NFR-MAINT-001, NFR-MAINT-002, NFR-MAINT-005, NFR-INTER-001, NFR-INTER-004, NFR-DATA-005, NFR-DATA-006, NFR-DATA-007, NFR-BACKUP-001, NFR-BACKUP-002, NFR-OPS-001, NFR-OPS-002, NFR-OPS-004 |
| WF-23 | Detecting a change and updating a scheme | NFR-DATA-003, NFR-DATA-006 |
| WF-24 | Handling conflicting information from the pipeline | NFR-AI-009, NFR-DATA-004 |
| WF-25 | Rolling back an incorrect update | NFR-REL-006, NFR-SEC-010, NFR-AI-010, NFR-INTER-004, NFR-DATA-005, NFR-DATA-007, NFR-BACKUP-001, NFR-BACKUP-002, NFR-BACKUP-003, NFR-OPS-004 |
| WF-26 | Handling a failed or interrupted job | NFR-PERF-006, NFR-PERF-007, NFR-REL-003, NFR-REL-005, NFR-REL-007, NFR-MAINT-003, NFR-DATA-003, NFR-MON-003, NFR-MON-004, NFR-OPS-007 |
| WF-27 | Withdrawing consent | NFR-SEC-012, NFR-PRIV-001, NFR-PRIV-003, NFR-PRIV-006, NFR-MAINT-002, NFR-BACKUP-003, NFR-BACKUP-004, NFR-OPS-002 |
| WF-28 | Parent, guardian or other person calling about a minor | NFR-PRIV-001, NFR-PRIV-007 |
| WF-29 | Verifying a caller before Case File retrieval | NFR-SEC-001, NFR-SEC-009, NFR-SEC-010, NFR-SEC-013, NFR-PRIV-009 |
| WF-30 | Handling a citizen's data request | NFR-REL-003, NFR-SEC-005, NFR-SEC-012, NFR-PRIV-003, NFR-PRIV-004, NFR-PRIV-006, NFR-INTER-002, NFR-BACKUP-003, NFR-BACKUP-004, NFR-MON-002, NFR-MON-005, NFR-LEGAL-001, NFR-LEGAL-002, NFR-LEGAL-003 |
| WF-31 | Suspending, withdrawing and restoring a scheme | NFR-DATA-007 |
| WF-32 | Handling a partly confirmed scheme | NFR-DATA-007, NFR-MON-004 |
| WF-33 | Moving to a new application period or academic year | NFR-AI-001, NFR-DATA-003 |
| WF-34 | When the assistant cannot answer reliably | NFR-PERF-001, NFR-PERF-003, NFR-REL-002, NFR-REL-004, NFR-AI-003, NFR-AI-005, NFR-AI-007, NFR-AI-010, NFR-AI-011, NFR-VOICE-001, NFR-VOICE-005, NFR-VOICE-007, NFR-USE-001, NFR-USE-006 |
| WF-35 | Case File delivery | NFR-REL-003, NFR-REL-008, NFR-SEC-001, NFR-SEC-006, NFR-SEC-013, NFR-PRIV-002, NFR-PRIV-003, NFR-LEGAL-003 |

### 9.3 By functional area

Coverage counts only direct references. Most functional requirements need no quality requirement of their own and are covered by general ones, such as NFR-REL-004 and NFR-MAINT-002.

| FRD area | Requirements | Referenced here | Related NFR categories |
|---|---|---|---|
| FR-CALL | 15 | 12 | Performance, Availability and Reliability, Scalability, Privacy and Data Protection, AI Quality and Safety, Voice and Language Quality, Usability and Accessibility, Maintainability and Extensibility, Monitoring and Observability, Deployment and Operations, Legal and Regulatory Considerations |
| FR-VOICE | 11 | 8 | Performance, Scalability, Security, AI Quality and Safety, Voice and Language Quality, Usability and Accessibility, Maintainability and Extensibility, Interoperability |
| FR-LANG | 11 | 10 | AI Quality and Safety, Voice and Language Quality, Usability and Accessibility, Maintainability and Extensibility |
| FR-NEED | 6 | 3 | Scalability, Privacy and Data Protection, AI Quality and Safety, Maintainability and Extensibility |
| FR-DISC | 11 | 5 | Performance, Scalability, AI Quality and Safety, Usability and Accessibility, Data Quality and Traceability |
| FR-ELIG | 8 | 7 | AI Quality and Safety, Voice and Language Quality, Maintainability and Extensibility |
| FR-BENEFIT | 5 | 1 | AI Quality and Safety |
| FR-DOC | 7 | 1 | AI Quality and Safety |
| FR-APPLY | 8 | 2 | AI Quality and Safety, Interoperability |
| FR-SOURCE | 10 | 4 | AI Quality and Safety, Data Quality and Traceability, Monitoring and Observability |
| FR-VERIFY | 9 | 2 | Maintainability and Extensibility, Data Quality and Traceability |
| FR-CASE | 15 active, 1 withdrawn | 6 | Availability and Reliability, Security, Privacy and Data Protection, Deployment and Operations |
| FR-RECORD | 23 | 19 | Availability and Reliability, Scalability, Security, Privacy and Data Protection, AI Quality and Safety, Interoperability, Backup and Disaster Recovery, Monitoring and Observability, Deployment and Operations, Legal and Regulatory Considerations |
| FR-HUMAN | 0 active, 10 withdrawn | — | Withdrawn by DEC-001 |
| FR-WA | 13 | 6 | Availability and Reliability, Scalability, Privacy and Data Protection, Legal and Regulatory Considerations |
| FR-AUTH | 6 | 6 | Security, Maintainability and Extensibility |
| FR-ADMIN | 8 active, 1 withdrawn | 5 | Performance, Availability and Reliability, Security, Usability and Accessibility, Maintainability and Extensibility, Monitoring and Observability, Deployment and Operations, Legal and Regulatory Considerations |
| FR-SCHEME | 23 | 10 | Performance, Scalability, Security, AI Quality and Safety, Usability and Accessibility, Maintainability and Extensibility, Interoperability, Data Quality and Traceability |
| FR-CASEADM | 3 active, 3 withdrawn | 2 | Performance, Scalability, Usability and Accessibility |
| FR-CONSENT | 21 | 12 | Availability and Reliability, Privacy and Data Protection, Maintainability and Extensibility, Backup and Disaster Recovery, Deployment and Operations, Legal and Regulatory Considerations |
| FR-NOTIFY | 4 active, 2 withdrawn | 4 | Availability and Reliability, Security, Legal and Regulatory Considerations |
| FR-ERROR | 10 | 8 | Performance, Availability and Reliability, Scalability, Security, AI Quality and Safety, Voice and Language Quality, Usability and Accessibility, Interoperability, Backup and Disaster Recovery, Monitoring and Observability, Deployment and Operations |
| FR-PIPE | 68 | 33 | Performance, Availability and Reliability, Scalability, Security, Privacy and Data Protection, AI Quality and Safety, Maintainability and Extensibility, Interoperability, Data Quality and Traceability, Backup and Disaster Recovery, Monitoring and Observability, Deployment and Operations, Legal and Regulatory Considerations |

### 9.4 Security, privacy and operational constraints

| Source | Covered by |
|---|---|
| Vision 17 AI-operated service, DEC-001, DEC-013 | NFR-AI-002, NFR-AI-004, NFR-AI-007, NFR-AI-011, NFR-REL-001, NFR-REL-004, NFR-OPS-007 |
| Vision 19.1 privacy principles | NFR-PRIV-001, NFR-PRIV-002, NFR-PRIV-003, NFR-SEC-001, NFR-SEC-006, NFR-SEC-010 |
| Vision 9 separate information domains, DEC-010 | NFR-PRIV-011, NFR-DATA-006 |
| Vision 18.3 Case File delivery, DEC-014, DEC-015 | NFR-SEC-013, NFR-REL-008, NFR-PRIV-002, NFR-PRIV-003 |
| Vision 19.2 disclosure, DEC-012 | NFR-PRIV-010, NFR-PRIV-006 |
| Vision 19.3 caller verification | NFR-PRIV-009 |
| Vision 19.4 retention and call audio | NFR-PRIV-003, NFR-PRIV-005, NFR-BACKUP-004 |
| Vision 19.5 review before the pilot | NFR-LEGAL-001, NFR-LEGAL-002, NFR-LEGAL-003, NFR-PRIV-006 |
| Vision 20.1 trust and accuracy | NFR-AI-001, NFR-AI-002, NFR-AI-004, NFR-AI-007, NFR-DATA-001, NFR-DATA-003, NFR-DATA-006, NFR-DATA-007 |
| Vision 25.2 one person, limited budget | NFR-SCALE-005, NFR-MAINT-003, NFR-MON-003, NFR-OPS-005, NFR-OPS-007 |
| FRD 13.2 privacy decisions | NFR-PRIV-001, NFR-PRIV-003, NFR-PRIV-004, NFR-PRIV-006, NFR-PRIV-007, NFR-PRIV-009 |

### 9.5 Gaps, contradictions and limits

| Finding | Handling |
|---|---|
| The FRD and vision were drafts while this document was written | Stated throughout; ND-01. The FRD, the vision and this document were approved on 19 December 2026 |
| User journeys exist only as a draft, and the architecture is missing | FRD workflows used, with a first journey mapping in Section 9.6; check both again after approval |
| WhatsApp is a primary Version 1 channel (DEC-004, DEC-007), but provider access is not validated | Kept open (OQ-004) |
| WhatsApp conversations (DEC-006, FR-WA-011, FR-WA-012) have no quality requirement of their own. Reply time, message volume and answer quality in writing are not covered by a target | Recorded as a gap. This matters more now that WhatsApp is a primary channel (DEC-007). The AI quality requirements should also be checked on WhatsApp. No target is invented; decide together with OQ-052 and ND-17 |
| The FRD says conformance levels and session limits belong here, but no values are approved | Recorded as T-12, T-14 and ND-05 |
| Safe temporary handling during a call conflicts with collecting information for troubleshooting | NFR-MON-005 keeps content out of logs |
| Longer security logs may conflict with early deletion | For legal review (Section 8) |
| One person cannot check their own work independently | NFR-MAINT-003, ND-06 and ND-07 ask for a second person at key points |
| Testing cannot prove that an AI will never make a wrong statement | NFR-AI-004 states this limit and adds review of live use |
| Some operational requirements, such as those for releases, backups and secrets, have no functional requirement of their own | The closest affected functional requirement is cited. The vision constraint or risk is the main reason |
| The outcome of a citizen data request must reach the citizen without a call from a person, and no route has been decided | Open under OQ-046; affects NFR-PRIV-004 |
| Access only for the signed-in Admin (NFR-SEC-001) conflicted with a Case File link for citizens (DEC-015) | One narrow exception added, with its own requirement NFR-SEC-013 |
| A citizen with a basic phone may receive the SMS but not be able to open the link, although the service must be usable without internet (NFR-USE-004) | Key points are also given by voice; the rest is open (OQ-055) |
| No existing baseline for any quality | Baselines come before targets |

### 9.6 By user journey

This first mapping uses the draft journeys in docs/USER_JOURNEYS.md (CJ for the Citizen, AJ for the Admin). It lists the main quality requirements only. NFRs on architecture, operation, backup and maintenance have no journey of their own and stay mapped in Sections 9.1 and 9.4.

| Journeys | Main NFRs |
|---|---|
| CJ-01, CJ-09 | NFR-PERF-001, NFR-PERF-003, NFR-REL-001, NFR-REL-004, NFR-VOICE-001, NFR-VOICE-005, NFR-VOICE-006, NFR-USE-001, NFR-USE-004, NFR-PRIV-010 |
| CJ-02 to CJ-05 | NFR-AI-001 to NFR-AI-007, NFR-VOICE-002, NFR-VOICE-004, NFR-USE-002 |
| CJ-06 | NFR-PRIV-001, NFR-PRIV-002, NFR-PRIV-004, NFR-PRIV-007, NFR-PRIV-009, NFR-REL-005, NFR-REL-008, NFR-SEC-013 |
| CJ-07 | NFR-PRIV-001, NFR-PRIV-006, NFR-PRIV-010, NFR-SCALE-004, NFR-REL-003, NFR-REL-008, NFR-AI-001 to NFR-AI-007 |
| CJ-08 | NFR-AI-004, NFR-AI-007, NFR-AI-011 |
| AJ-01 | NFR-SEC-001, NFR-SEC-003, NFR-SEC-004 |
| AJ-02, AJ-03 | NFR-DATA-001, NFR-SEC-009, NFR-SEC-011, NFR-LEGAL-004, NFR-PRIV-011 |
| AJ-04, AJ-05 | NFR-DATA-001, NFR-DATA-002, NFR-DATA-004, NFR-DATA-006, NFR-SEC-010 |
| AJ-06 | NFR-DATA-003, NFR-DATA-005, NFR-DATA-007 |
| AJ-07 | NFR-MON-001 to NFR-MON-005, NFR-OPS-007, NFR-PRIV-003 |

## 10. Validation Checklist

**Document review (project owner)**

- [ ] Scope matches Version 1 and nothing from the long-term vision has been added.
- [ ] Every Must Have is accepted or changed.
- [ ] The decisions in Section 6 are answered or given a date.
- [ ] The FRD and vision are approved, and this document is checked against the approved versions.
- [ ] User journeys are approved and the mapping in Section 9.6 has been checked against them.

**Gates**

Each list names the Must Haves due at that gate. The Should Haves of the same gate (Section 3.2) must be met or their gap accepted in writing. Every open target used by a requirement must be approved before that requirement can pass.

**Gate 1 – Before prototype development**

- [ ] NFR-SEC-007 — No secrets in project files
- [ ] NFR-PRIV-008 — Test without real citizen data
- [ ] NFR-PRIV-011 — Citizen information stays out of the scheme pipeline
- [ ] NFR-AI-002 — Every scheme statement has a source
- [ ] NFR-INTER-003 — No assumed government connection
- [ ] NFR-DATA-001 — Every published fact has provenance
- [ ] NFR-DATA-006 — Unapproved information stays separate
- [ ] NFR-OPS-005 — Costs are visible and limited
- [ ] NFR-LEGAL-004 — Permission to use official material

**Gate 2 – Before real citizen data**

- [ ] NFR-REL-005 — Recover without losing confirmed work
- [ ] NFR-REL-006 — Consistent related records
- [ ] NFR-SEC-001 — No access without authorization
- [ ] NFR-SEC-003 — Strong sign-in for the Admin
- [ ] NFR-SEC-004 — Session protection
- [ ] NFR-SEC-005 — Protected data transfer
- [ ] NFR-SEC-006 — Protected stored data
- [ ] NFR-SEC-008 — Protection against common weaknesses
- [ ] NFR-SEC-009 — Resist instructions hidden in speech, messages or documents
- [ ] NFR-SEC-010 — Reliable activity history
- [ ] NFR-SEC-011 — Treat collected files as unsafe
- [ ] NFR-SEC-012 — Incident procedure
- [ ] NFR-SEC-013 — Protected Case File links
- [ ] NFR-PRIV-001 — Consent always decides
- [ ] NFR-PRIV-002 — Collect only listed information
- [ ] NFR-PRIV-003 — Delete when the period ends
- [ ] NFR-PRIV-005 — No hidden voice recordings
- [ ] NFR-PRIV-006 — Verified handling by each provider
- [ ] NFR-PRIV-007 — Extra protection for minors
- [ ] NFR-PRIV-009 — Verification cannot be bypassed
- [ ] NFR-PRIV-010 — Citizens know that AI and outside providers are involved
- [ ] NFR-MAINT-002 — Important behaviour has repeatable tests
- [ ] NFR-BACKUP-001 — Regular and complete backups
- [ ] NFR-BACKUP-002 — Restore within the approved time
- [ ] NFR-BACKUP-003 — Backups are protected and separate
- [ ] NFR-BACKUP-004 — Deleted information does not return
- [ ] NFR-MON-005 — Monitoring respects privacy
- [ ] NFR-OPS-001 — Separate test and live environments
- [ ] NFR-OPS-002 — Controlled release
- [ ] NFR-OPS-004 — Safe changes to stored information
- [ ] NFR-LEGAL-001 — Legal and privacy review before real citizen data
- [ ] NFR-LEGAL-003 — Provider terms permit this use

**Gate 3 – Before the controlled pilot**

- [ ] Gates 1 and 2 are still passed.
- [ ] NFR-REL-002 — Limit waiting for an external provider
- [ ] NFR-REL-003 — Safe repetition of failed actions
- [ ] NFR-REL-004 — Reduced service when a part fails
- [ ] NFR-REL-008 — Honest Case File delivery status
- [ ] NFR-SCALE-002 — Controlled behaviour at full capacity
- [ ] NFR-AI-001 — Accuracy of scheme information
- [ ] NFR-AI-004 — No critical unsupported statements
- [ ] NFR-AI-005 — Reliable eligibility explanation
- [ ] NFR-AI-007 — Know when not to answer
- [ ] NFR-AI-009 — Recheck quality after every relevant change
- [ ] NFR-AI-011 — Correct direction when the assistant cannot help
- [ ] NFR-VOICE-001 — Speech recognition by language
- [ ] NFR-VOICE-002 — Key facts understood correctly
- [ ] NFR-VOICE-004 — Understandable speech output
- [ ] NFR-USE-004 — Phone access without internet
- [ ] NFR-USE-006 — Help to recover from errors
- [ ] NFR-MAINT-005 — Add a scheme without programming
- [ ] NFR-DATA-002 — Completeness of published schemes
- [ ] NFR-DATA-003 — Freshness of scheme information
- [ ] NFR-DATA-005 — Complete version history
- [ ] NFR-DATA-007 — Changes take effect in guidance
- [ ] NFR-MON-001 — Know whether the service works
- [ ] NFR-MON-004 — Failed jobs and stale sources become visible
- [ ] NFR-OPS-003 — Return to the previous release

**Gate 4 – Before public launch**

- [ ] Gates 1 to 3 are still passed, and the checks have been repeated on the version to be launched.
- [ ] Findings and incidents from the pilot are resolved, or their gap is accepted in writing.


## 11. Approval and Change History

| Field | Detail |
|---|---|
| Approval status | APPROVED (Version 0.12) |
| Approved by | Project Owner |
| Approval date | 19 December 2026 |

| Version | Date | Change |
|---|---|---|
| 0.1 – Draft | 16 December 2026 | First draft, based on FRD version 1.3 – Draft |
| 0.2 – Draft | 16 December 2026 | Requirement types, gates and the meaning of absolute criteria added; 25 requirements reworded; five deadlines moved earlier (T-14, T-16, T-20, T-37, ND-06). All IDs, priorities, statuses, targets and decisions kept |
| 0.3 – Draft | 16 December 2026 | Applied DEC-001: NFR-AI-008 and T-23 withdrawn, NFR-AI-011 added, and requirements that assumed a human operator reworded. OQ-005 and OQ-015 are closed in the FRD. No numeric target added and none of the 18 decisions resolved |
| 0.4 – Draft | 16 December 2026 | Aligned with Vision 1.2 and FRD 1.5: DEC-002 added, user journeys no longer listed as missing, Section 9.6 added, recovery of the Super Admin's access linked to OQ-050, and the suggestion in ND-12 changed because naming another person would contradict DEC-002. No requirement, target or status changed and none of the 18 decisions resolved |
| 0.5 – Draft | 16 December 2026 | Aligned with DEC-003 (WhatsApp is a V1 supporting channel), Vision 1.3 and FRD 1.6. No requirement, target or status changed |
| 0.6 – Draft | 16 December 2026 | Aligned with DEC-004 (all supporting WhatsApp features in V1), Vision 1.4 and FRD 1.7. No requirement, target or status changed |
| 0.7 – Draft | 16 December 2026 | Aligned with DEC-005 (phone service may start first), Vision 1.5 and FRD 1.8. No requirement, target or status changed |
| 0.8 – Draft | 17 December 2026 | Aligned with DEC-006 (AI conversations by WhatsApp text message), Vision 1.6 and FRD 1.9. The missing quality requirements for WhatsApp conversations are recorded in Section 9.5. No requirement, target or status changed |
| 0.9 – Draft | 17 December 2026 | Aligned with DEC-007 to DEC-015, Vision 1.7 and FRD 1.10. Added NFR-REL-008, NFR-SEC-013, NFR-PRIV-010, NFR-PRIV-011 and T-41 (without a value). Revised NFR-SEC-001 (exception for a valid Case File link), NFR-PRIV-002, NFR-PRIV-003, NFR-PRIV-006, NFR-PRIV-009, NFR-REL-003, NFR-USE-004, NFR-LEGAL-003, NFR-INTER-002, NFR-MON-002 and NFR-OPS-005. Super Admin renamed to Admin. None of the 18 decisions resolved |
| 0.10 – Draft | 17 December 2026 | Aligned with DEC-016, Vision 1.8 and FRD 1.11. No requirement, target or status changed |
| 0.11 – Draft | 17 December 2026 | Aligned with DEC-017, Vision 1.9 and FRD 1.12. No requirement, target or status changed |
| 0.12 – Draft | 19 December 2026 | Aligned with DEC-018 to DEC-020, Vision 1.10 and FRD 1.13. No requirement, target or status changed |
| 0.12 – Approved | 19 December 2026 | Version 0.12 approved by the project owner. ND-01 settled. Status and approval records updated. No requirement, priority, decision, diagram or ID changed |
