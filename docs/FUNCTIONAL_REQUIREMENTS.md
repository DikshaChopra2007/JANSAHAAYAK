# JANSAHAAYAK — Functional Requirements

## 1. Document Information

| Field | Value |
|---|---|
| Document Name | Functional Requirements |
| Project Name | JANSAHAAYAK |
| Document Version | Version 1.13 – Approved |
| Author | Project Owner / Individual Project |
| Document Status | APPROVED |
| Approved by / date | Project Owner, 19 December 2026 |
| Document Location | docs/FUNCTIONAL_REQUIREMENTS.md |
| Date Created | 15 December 2026 |
| Last Updated | 19 December 2026 |
| Source Document | docs/PROJECT_VISION.md, Version 1.10 – Approved, 19 December 2026 |

### 1.1 Purpose

This document defines what JANSAHAAYAK must do from the point of view of its users and its Admin. It turns the Project Vision into individually identified, testable requirements.

### 1.2 Relationship to the Project Vision

The Project Vision is the primary source of requirements. It also includes operational needs stated by the project owner; they are marked as such and are not treated as approved. Where the two documents differ, the Project Vision prevails until the project owner decides otherwise. The vision is itself a draft pending approval, so every "Confirmed" label here means "confirmed in that draft" (OQ-027).

### 1.3 Intended audience

- The project owner, as approver and Admin.
- Anyone who later prepares non-functional requirements, user journeys, architecture, test plans or the project plan.
- Reviewers of privacy, legal, language and scheme-information matters.

### 1.4 Decision status definitions

| Status in this document | Meaning | Label in the vision |
|---|---|---|
| **Confirmed Scope** | Supported by a confirmed decision or principle in the Project Vision. | Confirmed |
| **Proposed** | Recommended but not approved. It must be approved before it becomes a first-release commitment. | Proposed |
| **Requires Validation** | Depends on testing, provider confirmation, research or legal review. | Requires Validation; Assumption |
| **Unresolved** | The underlying decision is open, so the requirement states only the intended result. | Unresolved |
| **Out of Scope** | Excluded from the first release. | Confirmed exclusions and boundaries |
| **Withdrawn** | No longer part of the product. The ID, former text and reason are kept for traceability only. It must not be implemented, and the ID is not reused. | Withdrawn |

**Proposed clarification** marks a requirement that the vision does not state directly but that is needed to make a stated intention usable or testable. Each one needs approval (OQ-023).

**Operational need** marks a requirement added at the project owner's request of 15 December 2026 that goes beyond the vision's direct wording. It supports a stated principle of the vision but still needs approval (OQ-029 for the pipeline, OQ-047 for privacy and OQ-049 for the scheme lifecycle).

Nothing in this document is implemented.

---

## 2. Introduction

### 2.1 Why this document exists

The Project Vision explains the intended direction of JANSAHAAYAK. It does not say in testable terms how the service must behave when, for example, a citizen gives an unclear answer, official sources conflict or consent is refused. This document does.

### 2.2 What it defines

- The functions citizens and the Admin can use.
- The expected behaviour, outcome and failure behaviour of each function.
- Acceptance criteria, business rules, functional workflows, priorities and traceability.
- Decisions that are still open and the requirements they affect.

### 2.3 What it does not define

- How any function is built, or which products or providers are used.
- Data structures, interfaces between components or hosting.
- Measurable quality levels such as performance, availability, security strength or accessibility conformance. These belong to the Non-Functional Requirements.
- Detailed user journeys, test plans, project plans or release dates.
- The list of schemes, legal interpretation, consent wording or retention periods.

### 2.4 How it guides later planning

Later documents should refer to requirement IDs and should not change their meaning. Work that depends on a Proposed, Requires Validation or Unresolved requirement should wait for the related decision or be treated as provisional.

### 2.5 How requirements are identified, reviewed and approved

1. Each requirement has a permanent ID of the form `FR-AREA-NNN`. Business rules use `BR-NNN`, open questions `OQ-NNN` and workflows `WF-NN`.
2. An ID is never reused. A withdrawn requirement keeps its ID and is marked withdrawn.
3. The project owner reviews and approves requirements. A change of status, priority or scope is recorded in Section 14.
4. Approving this document does not by itself approve Proposed items. They need an explicit decision.

### 2.6 Terms used

| Term | Meaning |
|---|---|
| Assistant | The JANSAHAAYAK AI assistant, by phone or on WhatsApp |
| Assistance journey | The steps from a citizen's stated need to clear next steps; it may cover more than one interaction |
| Assistance record | A JANSAHAAYAK record of an interaction and its outcome, kept with consent |
| Case File | Short form of Service-Readiness Case File |
| Service-Readiness Case File | A JANSAHAAYAK record summarising a citizen's assistance journey and readiness, delivered as a PDF; not a government document |
| Citizen information | Information that a citizen provides by voice or WhatsApp, including speech and transcripts (DEC-010) |
| Scheme information | Information about government schemes from official sources. Only this passes through the Scheme Data Pipeline (DEC-010) |
| Case File link | The secure, time-limited link to a Case File PDF that is sent by SMS (DEC-015) |
| Voice-only citizen | A citizen who uses voice calling and not WhatsApp |
| Catalogue | The schemes maintained by JANSAHAAYAK; its contents are not yet decided |
| Human support provider | Withdrawn term (DEC-001). It appears only in withdrawn entries |
| Admin | The one administrative person and role. Earlier versions also said "Super Admin" (DEC-008) |
| Reviewer, human review | The Admin checking scheme information. It is not a separate actor, except where legal or language review before release is meant |
| Approved information route | The route, not yet decided (OQ-046), by which a citizen makes a request about their own information. It is data administration. It is not a way to have a question answered by a person |
| Official channel | A government portal, office, helpline or authority responsible for a scheme |
| Verified | Checked by a person against an identified official source, with the status recorded |
| Raw information | Information exactly as collected from a source |
| Processed information | Information extracted from a raw item or arranged as a draft, and not yet reviewed |
| Reviewed information | Information that the Admin has compared with its source |
| Approved information | The version the Admin has accepted for publication; only this may be used for scheme guidance |
| Minor | A person treated as a child under the rule that legal review still has to confirm; no age is assumed in this document |
| Authorised adult | A person accepted under the approved rule as able to act for a minor; not yet defined |
| Withdrawal | A citizen's decision to end consent given earlier for a purpose |
| Transcript | The text produced from speech during a call, as distinct from a summary |
| Suspended scheme | Temporarily out of guidance; may return after review |
| Inactive scheme | A continuing scheme with no open or announced application period |
| Withdrawn scheme | Permanently removed from guidance |
| Essential detail | A scheme detail without which the scheme may not stay in guidance; the list is not yet approved |
| Draft | A proposed new scheme or update that has not been approved |
| Evidence | The source item, and where possible the passage, that supports a scheme fact |
| Approved limit, period or interval | A value the project owner still has to set |

---

## 3. Product Scope

### 3.1 In scope — Confirmed

| Area | Scope | Vision |
|---|---|---|
| Geography | Rajasthan, India | 11.1 |
| Schemes | Rajasthan State Government schemes, and Central Government schemes applicable to eligible citizens in Rajasthan | 11.1 |
| Sector | Education and Scholarships only | 14.2 |
| Citizen channels | Two primary channels: voice calling and WhatsApp conversations with the AI assistant (DEC-007). WhatsApp provider access requires validation, see Section 3.3 | 13.1, 13.3 |
| Admin interface | Centralized admin website used by one Admin | 13.2 |
| Languages | Hindi, English and Rajasthani; quality still has to be validated | 12.1 |
| Guidance | Scheme discovery, eligibility, benefits, documents, application procedures and official channels | 14.2 |
| Records | Assistance records and Service-Readiness Case Files, with consent | 18.1, 19 |
| Case File delivery | As a PDF: a WhatsApp attachment, or an SMS link for voice-only citizens (DEC-014, DEC-015) | 18.3 |
| Scheme collection | By the Admin and with AI assistance, with Admin review and approval (DEC-009). Sources and permissions are open | 20.2 |
| Disclosure | Citizens are told about the AI assistant, outside speech processing and the use of their information (DEC-012) | 19.2 |
| Applications | Link-only: official links and guidance (DEC-011) | 14.1, 24 |
| Service model | AI-operated. The AI assistant handles every citizen conversation, by phone and by WhatsApp, with no human operator or handoff (DEC-001) | 17.1 |
| Written information | All WhatsApp features of the vision: summaries, scheme information, links, checklists, steps, reference number and agreed follow-up (DEC-004) | 13.3 |
| Information trust | Official sources, recorded verification status and honest uncertainty | 20.1 |

### 3.2 Proposed for the first release — approval needed

| Item | Vision |
|---|---|
| Optional caller recognition across calls | 19.3 |
| Twelve-month retention of call details and summaries | 19.4 |
| Thirty-day reverification of active schemes, as an operational target | 20.4 |
| Toll-free 1800 number as the preferred option | 13.4 |
| Case File contents and reference number | 18.2, 18.3 |
| Explicit consent supported by a voice notice | 19.2 |
| Suspension, inactivity, withdrawal and restoration of schemes; status of single details; handling of application periods and academic years | Not defined in the vision; supports 11.2, 20.1 and 20.4 |
| Scheme Data Pipeline: controlled collection, processing, review, approval and versioning of scheme information | Not described in the vision; supports 13.2, 14.3 and 20 |

### 3.3 Requires validation

| Item | Vision |
|---|---|
| Speech quality in Hindi, English and Rajasthani on phone calls | 12.1, 25.1 |
| Marwari, Mewari, Dhundhari (Jaipuri), Hadoti and Shekhawati, each as an evaluation target and not a supported variety | 12.2 |
| WhatsApp provider or integration method, access, business verification, templates, permissions, message types and document delivery | 13.3 |
| Phone number availability, provider, cost and obligations | 13.4 |
| Rules for minors, withdrawal of consent, access by representatives and provider data handling | 16.1, 19.2, 19.3, 19.5 |
| Automated retrieval, change detection, extraction and text recognition for scheme information. AI assistance is decided (DEC-009); sources, permission and quality are not | 20.2 |
| Legal and privacy review before a public pilot handles real citizens' personal information | 19.5 |

### 3.4 Out of scope for the first release

See Section 12. In short: other sectors, other states, application submission and portal integration, official decisions, human assistance, and additional administrative roles.

### 3.5 Possible future releases

The vision names healthcare, social welfare, and identity and civil documentation as later sectors. It also mentions possible geographical expansion, more administrative roles and authorized application integration. None has a date, and none is a requirement in this document. Human assistance is not a future release; it is excluded from the long-term vision (DEC-013).

### 3.6 Two separate information domains

Citizen information and scheme information are never handled as one flow (DEC-010, BR-052).

| | Scheme information | Citizen information |
|---|---|---|
| What it is | Information about government schemes | Information provided by citizens, such as name where necessary, age, education, location, family income, messages, speech and transcripts |
| Where it comes from | Official sources, through the Admin and AI-assisted collection | Voice calls and WhatsApp conversations |
| What happens to it | Collection, extraction, structuring, validation, duplicate and version checks, Admin review and approval | Understanding the need, finding relevant schemes, eligibility guidance and, with consent, records and the Case File |
| Requirements | Sections 6.10, 6.11, 6.18 and 6.23 | Sections 6.2, 6.4 to 6.6, 6.12, 6.13, 6.15, 6.20 and 6.21 |
| Who may see it | Citizens, once the Admin has approved it | The citizen concerned, and the Admin for administration |

The two meet only when the assistant compares a citizen's circumstances with approved scheme information. Storage, retention, encryption, access control and data location are not decided here. Speech and transcripts are not assumed to be kept (FR-RECORD-010, OQ-044).

---

## 4. Actors and System Users

JANSAHAAYAK has exactly **two human actors**: the Citizen and the Admin (DEC-002). The other entries describe external sources, services or a channel and add no person. The AI assistant is an internal system capability and not an actor.

| Actor | Type | Status |
|---|---|---|
| Citizen / Caller | Human actor | Confirmed Scope |
| Admin | Human actor | Confirmed Scope |
| External Government Information Sources | External source; not a human actor | Confirmed Scope as a source; no partnership |
| Telephony or Communication Provider | External service; not a human actor | Requires Validation; none selected |
| SMS Provider | External service; not a human actor | Needed for DEC-015; none selected |
| WhatsApp User | The Citizen on WhatsApp; not a further actor | Primary V1 channel (DEC-007); provider access Requires Validation |

### 4.1 Citizen / Caller

| Aspect | Description |
|---|---|
| Role | Person seeking education or scholarship information, for themselves or for a family member |
| Primary goals | Find relevant schemes; understand eligibility, benefits, documents and procedure; know where to apply; be told honestly when the assistant cannot answer |
| Interactions | Speaks with the assistant by phone or writes with it on WhatsApp. Provides relevant circumstances. May agree to a record and receive a Case File |
| Permissions and limitations | Needs no account for basic assistance. Can refuse optional retention. Has no access to the admin website and cannot hear an earlier record without approved verification. A caller may be a minor or may call about one; records for minors depend on rules not yet approved |

### 4.2 Admin

| Aspect | Description |
|---|---|
| Role | The only administrative user, who is the project owner. Carries out both the research and the review of scheme information |
| Primary goals | Keep scheme information accurate and traceable; manage records, Case Files and citizens' data requests; operate and monitor the system |
| Interactions | Researches and collects scheme information, reviews what AI-assisted collection proposes, corrects it and approves or rejects it. Uses the admin website after signing in |
| Permissions and limitations | Has access to all administrative functions. Must not mark information verified without an official source, and cannot make official government decisions. Does not answer citizen calls, make callbacks or handle citizen queries (DEC-001) |

### 4.3 Withdrawn actor

The Human Support Provider defined in versions 1.0 to 1.3 was withdrawn by DEC-001. No person answers, calls back or takes over a conversation with a citizen. The section number is kept.

### 4.4 External Government Information Sources

| Aspect | Description |
|---|---|
| Role | Departments, portals and publications that issue official scheme information |
| Primary goals | Not applicable; they are not users of JANSAHAAYAK |
| Interactions | Their published information is referred to, and citizens are directed to their channels |
| Permissions and limitations | No participation, agreement, integration or endorsement exists or is assumed |

### 4.5 Telephony or Communication Provider

| Aspect | Description |
|---|---|
| Role | Carries calls, and possibly messages, between citizens and JANSAHAAYAK |
| Primary goals | Not applicable; it supplies a service |
| Interactions | Delivers calls to the assistant and may carry SMS messages with a Case File link (DEC-015) |
| Permissions and limitations | Not selected. Recording defaults, data handling and capability must be reviewed before use |

### 4.6 WhatsApp User

| Aspect | Description |
|---|---|
| Role | A citizen who uses WhatsApp, the second primary channel |
| Primary goals | Get guidance in a two-way conversation; keep written information and the Case File |
| Interactions | Holds a conversation with the AI assistant, receives agreed written information and the Case File PDF |
| Permissions and limitations | Conversations are confirmed for V1 (DEC-006, DEC-007), but provider access, message types and document delivery need validation. A phone number does not prove who is writing |

### 4.7 Roles that do not exist in the first release

Data Manager, Scheme Reviewer and Auditor are potential future roles in the vision. No requirement in this document gives them access, and the Admin performs their tasks (DEC-002).

---

## 5. Functional Areas and Module Overview

"Module" here means a group of related functions, not a technical component. An area's status is that of its core purpose; individual requirements in it can have a different status.

| # | Functional area | Status | Requirements | Vision | Relationship to the vision |
|---|---|---|---|---|---|
| 1 | Citizen Phone Call Handling | Confirmed Scope | FR-CALL-001 to FR-CALL-015 | 13.1, 13.4 | Start, conduct and end of a phone call. The number and provider are not decided. |
| 2 | Voice Conversation Management | Confirmed Scope | FR-VOICE-001 to FR-VOICE-011 | 13.1, 8.2 | How the spoken conversation is conducted. Speech quality requires validation. |
| 3 | Language Selection and Handling | Confirmed Scope | FR-LANG-001 to FR-LANG-011 | 12 | Hindi, English and Rajasthani. Rajasthani varieties require validation. |
| 4 | Citizen Requirement Understanding | Confirmed Scope | FR-NEED-001 to FR-NEED-006 | 13.1, 7.7 | What the citizen wants and whether it is in scope. |
| 5 | Scheme Discovery | Confirmed Scope | FR-DISC-001 to FR-DISC-011 | 7.2, 11, 14.2 | Finding possibly relevant schemes. The catalogue is unresolved. |
| 6 | Eligibility Guidance | Confirmed Scope | FR-ELIG-001 to FR-ELIG-008 | 7.3, 20.1 | Explaining documented conditions as guidance only. |
| 7 | Benefits Information | Confirmed Scope | FR-BENEFIT-001 to FR-BENEFIT-005 | 14.2, 20.1 | Explaining documented benefits. |
| 8 | Required Document Guidance | Confirmed Scope | FR-DOC-001 to FR-DOC-007 | 14.2, 7.5 | Explaining required documents without verifying them. |
| 9 | Application Procedure Guidance | Confirmed Scope | FR-APPLY-001 to FR-APPLY-008 | 14.2, 7.5 | Explaining official steps and channels. Submission is out of scope. |
| 10 | Official Source Management | Confirmed Scope | FR-SOURCE-001 to FR-SOURCE-010 | 20.1, 13.2 | Recording official sources and linking them to scheme details. |
| 11 | Scheme Information Verification | Confirmed Scope | FR-VERIFY-001 to FR-VERIFY-009 | 20 | Review, status, conflicts and reverification. The interval and the conflict procedure are proposed. |
| 12 | Service-Readiness Case File Management | Confirmed Scope | FR-CASE-001 to FR-CASE-016 | 18 | The concept, the PDF form and the delivery routes are confirmed. Contents and reference number are proposed. FR-CASE-009 is withdrawn. |
| 13 | Citizen Assistance Record Management | Confirmed Scope | FR-RECORD-001 to FR-RECORD-023 | 19 | Records kept with consent. Retention and caller verification are unresolved. |
| 14 | Human Assistance and Escalation | Withdrawn | FR-HUMAN-001 to FR-HUMAN-010, all withdrawn | 17 | Withdrawn by DEC-001. The IDs are kept for traceability. |
| 15 | WhatsApp Conversations and Communication | Confirmed Scope | FR-WA-001 to FR-WA-013 | 13.3 | A primary V1 channel (DEC-007) for AI conversations, written information and the Case File PDF. Delivery depends on provider access, which requires validation. |
| 16 | Administrative Authentication and Access | Confirmed Scope | FR-AUTH-001 to FR-AUTH-006 | 13.2, 19.1 | Access for one Admin. |
| 17 | Administrative Dashboard | Confirmed Scope | FR-ADMIN-001 to FR-ADMIN-009 | 13.2 | Operational overview for the Admin. FR-ADMIN-005 is withdrawn. |
| 18 | Scheme and Source Administration | Confirmed Scope | FR-SCHEME-001 to FR-SCHEME-023 | 13.2, 14.3 | Maintaining the catalogue. |
| 19 | Assistance and Case File Administration | Confirmed Scope | FR-CASEADM-001 to FR-CASEADM-006 | 13.2 | Finding and viewing assistance records and Case Files. FR-CASEADM-004 to FR-CASEADM-006 are withdrawn. |
| 20 | Consent and Citizen Privacy Interactions | Confirmed Scope | FR-CONSENT-001 to FR-CONSENT-021 | 19 | The consent principle is confirmed. The mechanism is proposed, and its wording is unresolved. |
| 21 | Notifications and Follow-up | Confirmed Scope / Requires Validation | FR-NOTIFY-001 to FR-NOTIFY-006 | 13.3, 18.3 | Case File delivery, including the SMS link, is confirmed. Follow-up depends on WhatsApp. FR-NOTIFY-001 and FR-NOTIFY-002 are withdrawn. |
| 22 | Operational Status and Error Handling | Confirmed Scope | FR-ERROR-001 to FR-ERROR-010 | 20.1, 23 | Honest handling of gaps is a confirmed principle. Most service-failure behaviour is a proposed clarification. |
| 23 | Scheme Data Pipeline | Proposed; approval Confirmed Scope | FR-PIPE-001 to FR-PIPE-068 | 13.2, 14.3, 20 | Scheme information only (DEC-010). How official information is collected, by the Admin and with AI assistance (DEC-009), processed, reviewed, approved, published and kept current. The vision confirms official sources, verification and scheme management, but does not describe a pipeline. Automated functions require validation. |

---

## 6. Detailed Functional Requirements

Each requirement states one main capability. "Vision" gives the source section in the Project Vision. Acceptance criteria are numbered within each requirement, so FR-CALL-001 AC2 is its second criterion.

Acceptance criteria that rely on an approved limit, period, list or quality level can be tested only after that value is set.

### 6.1 Citizen Phone Call Handling

**Area status:** Confirmed Scope. Start, conduct and end of a phone call. The number and provider are not decided.

#### FR-CALL-001 — Receive an incoming citizen call

| Field | Detail |
|---|---|
| Description | The system shall accept an incoming phone call from a citizen and connect it to the voice assistant. |
| Actor | Citizen |
| Trigger or precondition | A citizen calls the published JANSAHAAYAK number while the service is available. |
| Expected system behaviour | The call is answered by the voice assistant without requiring an account, a website or an application. |
| Expected outcome | The citizen can begin a spoken interaction. |
| Alternative or failure behaviour | If the call cannot be connected to the assistant, FR-CALL-002 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 14.1 |
| Business rules | BR-001 |
| Dependencies and open questions | Depends on a telephony provider and a phone number, neither of which is selected. See OQ-010, OQ-026. |

**Acceptance criteria**

1. Given the service is available, when a citizen calls the published number, then the voice assistant answers.
2. Given a citizen has never called before, when the call is answered, then no account creation is requested as a condition for basic assistance.

#### FR-CALL-002 — Handle a call that cannot be served

| Field | Detail |
|---|---|
| Description | The system shall give the citizen an understandable message when an answered call cannot be served by the assistant. |
| Actor | Citizen |
| Trigger or precondition | A call reaches JANSAHAAYAK but the assistant cannot start or continue the service. |
| Expected system behaviour | A short spoken message states that assistance is currently unavailable and that the citizen may call again or use official channels. |
| Expected outcome | The citizen knows the service is unavailable and is not left in silence. |
| Alternative or failure behaviour | If no message can be played because the call itself failed, no citizen-facing behaviour is possible; the failure is treated under FR-ERROR-002. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.1, 17.4 |
| Business rules | BR-050 |
| Dependencies and open questions | Depends on what the telephony provider supports when the assistant is unavailable. See OQ-010, OQ-023, OQ-026. |

**Acceptance criteria**

1. Given an answered call cannot be served, when the condition is detected, then a spoken unavailability message is played before the call ends.
2. Given the message is played, then it contains no technical error detail and no promise of when service will resume.

#### FR-CALL-003 — Welcome the citizen

| Field | Detail |
|---|---|
| Description | The system shall welcome the citizen and identify the service as JANSAHAAYAK at the start of each call. |
| Actor | Citizen |
| Trigger or precondition | A call has been answered by the assistant. |
| Expected system behaviour | The assistant speaks a greeting containing the name JANSAHAAYAK and its purpose: help with government education and scholarship schemes in Rajasthan. |
| Expected outcome | The citizen knows which service they have reached and what it helps with. |
| Alternative or failure behaviour | If the citizen speaks during the greeting, FR-CALL-008 applies, and the identity notice in FR-CALL-004 is still delivered. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 13.1 |
| Business rules | BR-009 |
| Dependencies and open questions | The language of the opening, before a preference is known, is an open question. See OQ-019. |

**Acceptance criteria**

1. Given a call is answered, when the assistant first speaks, then the greeting contains the name JANSAHAAYAK.
2. Given the greeting is completed, then the first-release purpose has been stated.
3. Given the citizen speaks before the greeting is complete, then the name and purpose are still stated before the first scheme guidance.

#### FR-CALL-004 — State independence from government

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen that JANSAHAAYAK is an independent assistance project and not a government service. |
| Actor | Citizen |
| Trigger or precondition | The greeting has been given and no assistance content has yet been provided. |
| Expected system behaviour | The assistant states that it is not operated, authorized or endorsed by the government and that official departments make all decisions. |
| Expected outcome | The citizen is not led to believe they are speaking to a government office. |
| Alternative or failure behaviour | If the citizen asks later whether this is a government service, the assistant repeats the statement. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 20.5, 24, 13.1 |
| Business rules | BR-009 |
| Dependencies and open questions | Final wording requires approval and review. The boundary (BR-009) is confirmed. Speaking it at the start of every call is a proposed clarification, because the notices listed in vision Section 19.2 do not include it. See OQ-006, OQ-019, OQ-023. |

**Acceptance criteria**

1. Given any call that reaches scheme guidance, when the call is reviewed, then the independence statement was spoken before the first scheme guidance.
2. Given a citizen asks whether the assistant is a government service, when the assistant replies, then the answer is an unambiguous "no".

#### FR-CALL-005 — Give information notices before collection

| Field | Detail |
|---|---|
| Description | The system shall give the citizen the applicable information notices before asking for information that will be retained. |
| Actor | Citizen |
| Trigger or precondition | The call has started and the assistant is about to request information intended for retention. |
| Expected system behaviour | The assistant delivers the notice content defined in FR-CONSENT-001 at this point in the call. |
| Expected outcome | The citizen hears the notice before, not after, being asked for retained information. |
| Alternative or failure behaviour | If the notice cannot be delivered, the assistant does not retain personal information from the call. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Sections 13.1, 19.2 |
| Business rules | BR-011, BR-012 |
| Dependencies and open questions | Notice wording and mechanism are unresolved and need legal review. See OQ-006, OQ-014, OQ-019, OQ-020. |

**Acceptance criteria**

1. Given information will be retained, when the first request for such information is made, then the notice has already been completed.
2. Given the notice was not completed, when the call ends, then no optional assistance record exists for that call.

#### FR-CALL-006 — End a call with clear next steps

| Field | Detail |
|---|---|
| Description | The system shall close a completed assistance call by stating the citizen's next steps. |
| Actor | Citizen |
| Trigger or precondition | The citizen indicates they have no further questions, or the assistance journey is complete. |
| Expected system behaviour | The assistant states what the citizen should do next, names the official channel where one was identified, and then ends the call. |
| Expected outcome | The citizen leaves the call knowing what to do next. |
| Alternative or failure behaviour | If no next step can be identified, the assistant says so and gives the most relevant official channel known, or states that none is known. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 13.1 |
| Business rules | BR-010 |
| Dependencies and open questions | Depends on the official channel being recorded for the scheme. |

**Acceptance criteria**

1. Given guidance on a scheme was given, when the call is closed, then at least one next step is stated.
2. Given the closing statement, then it contains no assurance of eligibility, approval or acceptance.

#### FR-CALL-007 — Handle silence

| Field | Detail |
|---|---|
| Description | The system shall prompt the citizen when no speech is detected for the approved waiting period. |
| Actor | Citizen |
| Trigger or precondition | The assistant is waiting for a reply and hears nothing for the approved waiting period. |
| Expected system behaviour | The assistant asks whether the citizen is still there and repeats the pending question. After the approved number of unanswered prompts it says the call will end and how to get help again, then ends the call. |
| Expected outcome | The call neither stalls indefinitely nor ends without warning. |
| Alternative or failure behaviour | If the citizen replies after a prompt, the conversation resumes at the pending question. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Section 13.1 |
| Business rules | None |
| Dependencies and open questions | Waiting period and number of prompts are not set. See OQ-023, OQ-028. |

**Acceptance criteria**

1. Given the approved waiting period passes without speech, then a prompt is spoken.
2. Given the citizen answers a prompt, then the earlier context is kept and the pending question continues.
3. Given the approved number of prompts goes unanswered, then a closing statement is spoken before the call ends.

#### FR-CALL-008 — Handle citizen interruptions

| Field | Detail |
|---|---|
| Description | The system shall let the citizen interrupt the assistant while it is speaking. |
| Actor | Citizen |
| Trigger or precondition | The citizen starts speaking during an assistant statement. |
| Expected system behaviour | The assistant stops speaking, listens and responds to what was said. Mandatory notices that were cut off are completed later, before they are needed. |
| Expected outcome | The citizen can correct or redirect the conversation without waiting. |
| Alternative or failure behaviour | If the interruption was not understandable speech, the assistant continues from where it stopped or asks the citizen to repeat. |
| Priority | Should Have |
| Decision status | Requires Validation |
| Vision | Proposed clarification requiring approval; related to Sections 13.1, 12.2 |
| Business rules | None |
| Dependencies and open questions | Depends on telephony and speech capability that has not been validated. See OQ-002, OQ-023, OQ-028. |

**Acceptance criteria**

1. Given the assistant is speaking, when the citizen speaks, then the assistant stops and processes the citizen's statement.
2. Given a mandatory notice was interrupted, when information for retention is next requested, then the notice has been completed first.

#### FR-CALL-009 — Handle repeated unclear responses

| Field | Detail |
|---|---|
| Description | The system shall stop repeating a question after the approved number of unclear responses and offer an alternative. |
| Actor | Citizen |
| Trigger or precondition | The citizen's replies to the same question remain unclear up to the approved limit. |
| Expected system behaviour | The assistant rephrases at least once, then offers to skip the question, continue with limited guidance or use the official channel. |
| Expected outcome | The citizen is not trapped in a loop. |
| Alternative or failure behaviour | If the citizen accepts no alternative, the assistant gives general official-channel information and closes the call. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 17.2, 13.1 |
| Business rules | BR-050 |
| Dependencies and open questions | The limit is not set. See OQ-023, OQ-028. |

**Acceptance criteria**

1. Given the first unclear reply, then the question is rephrased rather than repeated word for word.
2. Given the approved limit is reached, then the assistant offers at least one alternative instead of asking again.
3. Given a question is skipped, then later guidance states which information is missing.

#### FR-CALL-010 — Handle a dropped call

| Field | Detail |
|---|---|
| Description | The system shall treat a call that ends unexpectedly as an interrupted assistance journey. |
| Actor | Citizen |
| Trigger or precondition | The connection is lost before the assistant has closed the call. |
| Expected system behaviour | Where retention consent had been given, what was captured is kept and marked incomplete. Where consent had not been given, optional information from the call is not retained. |
| Expected outcome | An interrupted call neither looks complete nor bypasses consent. |
| Alternative or failure behaviour | If the citizen calls again and caller recognition is not approved, the new call starts as a new journey. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.1, 19.3 |
| Business rules | BR-011 |
| Dependencies and open questions | What minimum operational data may be kept without consent is open. See OQ-008, OQ-020, OQ-023. |

**Acceptance criteria**

1. Given consent was given and the call drops, when the record is viewed, then it is marked incomplete.
2. Given consent was not given and the call drops, then no optional assistance record is kept.
3. Given the call drops, then JANSAHAAYAK makes no outbound call.

#### FR-CALL-011 — Respond to unsupported requests during a call

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when a request is outside the first-release scope. |
| Actor | Citizen |
| Trigger or precondition | The assistant has identified that the request is out of scope (FR-NEED-005). |
| Expected system behaviour | The assistant states that it currently covers only education and scholarship schemes applicable in Rajasthan, and offers to help with that. |
| Expected outcome | The citizen knows the request cannot be handled here and is not given unsupported guidance. |
| Alternative or failure behaviour | If the citizen repeats the same out-of-scope request, the assistant repeats the limit and offers to end the call. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 14.1, 15.1, 23 |
| Business rules | BR-001, BR-002, BR-016 |
| Dependencies and open questions | Whether official channels outside the supported sector may be named needs a decision, because those sources are not maintained. |

**Acceptance criteria**

1. Given a request about a healthcare scheme, when the assistant replies, then it states the limit and gives no healthcare scheme guidance.
2. Given a request for a scheme of another state, when the assistant replies, then it states that only Rajasthan is covered.

#### FR-CALL-012 — Stop safely when assistance cannot continue

| Field | Detail |
|---|---|
| Description | The system shall stop giving guidance, state its limits and offer a safe next step when it cannot answer reliably. |
| Actor | Citizen |
| Trigger or precondition | The request is still unclear after clarification, information is missing, unverified or conflicting, no answer is supported by verified information, or the matter needs judgment or an official decision. |
| Expected system behaviour | The assistant asks a clarifying question where this could help. Otherwise it says that it cannot answer reliably or that verified information is unavailable, does not guess, and directs the citizen to the recorded official source or channel. |
| Expected outcome | The citizen receives an honest limit and a next step rather than an unsupported answer. |
| Alternative or failure behaviour | If no official channel is recorded, the assistant says so plainly. It does not offer or promise help from a person. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 17.2, 20.1 |
| Business rules | BR-010, BR-050 |
| Dependencies and open questions | Depends on the official channel being recorded for the scheme. The responses to repeated unclear replies are covered by FR-CALL-009. |

**Acceptance criteria**

1. Given no supporting verified information exists for a question, when the assistant replies, then it states that it cannot answer reliably.
2. Given the assistant stops, then it names the recorded official source or channel, or states that none is recorded.
3. Given any such reply, then it contains no promise or offer of a callback, a call transfer or help from a person at JANSAHAAYAK.
4. Given a clarifying answer makes a supported reply possible, then the assistant continues with guidance.

#### FR-CALL-013 — Disclose the automated assistant and outside processing

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen that they are speaking to an automated AI assistant and not a human, that external technology providers may process their speech, and that their information may be processed to provide the requested help. |
| Actor | Citizen |
| Trigger or precondition | The start of a call, before the citizen is asked to explain their need; or any time the citizen asks. |
| Expected system behaviour | The assistant gives the disclosure in plain language. |
| Expected outcome | The citizen does not mistake the assistant for a government officer or a human adviser, and knows that outside providers may be involved. |
| Alternative or failure behaviour | If the citizen does not want to continue with an automated assistant or with outside processing, the assistant says that no other way of being served exists, names the official channel where one is recorded and ends the call politely. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 19.2, 13.1, 20.1 |
| Business rules | BR-020, BR-051 |
| Dependencies and open questions | Confirmed by DEC-012. The exact wording, the consent mechanism and provider-specific statements are open. Disclosure alone does not settle privacy or consent duties. WhatsApp is covered by FR-WA-011. See OQ-006, OQ-019, OQ-021, OQ-045. |

**Acceptance criteria**

1. Given a call starts, when the opening statements are complete, then the automated nature of the assistant, possible outside processing of speech and the use of the citizen's information have been stated.
2. Given the citizen asks whether they are speaking to a person, then the assistant says that they are not.
3. Given no provider has been verified, then the disclosure names no provider and makes no claim about how long speech is kept.

#### FR-CALL-014 — Disclose calling charges accurately

| Field | Detail |
|---|---|
| Description | The system shall describe the cost of calling only in line with the verified charging arrangement. |
| Actor | Citizen |
| Trigger or precondition | A citizen asks about the cost, or a published notice mentions it. |
| Expected system behaviour | The service is not described as free unless that has been verified. If a chargeable number is used, the charge notice is disclosed. |
| Expected outcome | Citizens are not misled about cost. |
| Alternative or failure behaviour | If the arrangement is unknown, the assistant says that normal charges from the citizen's provider may apply. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Section 13.4 |
| Business rules | BR-021 |
| Dependencies and open questions | Number type, provider and charges are unresolved. See OQ-010. |

**Acceptance criteria**

1. Given the number is not verified as toll-free, when a citizen asks about cost, then the assistant does not say the call is free.
2. Given a chargeable number is used, then charge information is available to the citizen.

#### FR-CALL-015 — Respond to a request to speak to a person

| Field | Detail |
|---|---|
| Description | The system shall tell a citizen who asks for a person that JANSAHAAYAK has no human operator. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks to speak to a person, to be called back or to be transferred. |
| Expected system behaviour | The assistant says that the service is operated by an AI assistant and that no person, callback or transfer is available. It offers to continue, and names the recorded official channel for the citizen's matter. |
| Expected outcome | The citizen knows the limit and can choose how to continue. |
| Alternative or failure behaviour | If no official channel is recorded or the matter is not yet known, the assistant says so and may ask what the matter concerns. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 17.1, 17.2 |
| Business rules | BR-010, BR-050 |
| Dependencies and open questions | Added by DEC-001. An official channel belongs to the responsible authority and not to JANSAHAAYAK; its availability is not guaranteed. |

**Acceptance criteria**

1. Given the citizen asks for a person, then the assistant states that no human operator is available.
2. Given the citizen asks for a callback or transfer, then no request is recorded and no transfer is attempted.
3. Given an official channel is recorded for the matter, then it is named as a channel of the responsible authority.
4. Given the citizen wants to continue, then the conversation resumes with the facts already given.

### 6.2 Voice Conversation Management

**Area status:** Confirmed Scope. How the spoken conversation is conducted. Speech quality requires validation.

#### FR-VOICE-001 — Hold a spoken conversation

| Field | Detail |
|---|---|
| Description | The system shall conduct the assistance interaction through spoken questions and answers. |
| Actor | Citizen |
| Trigger or precondition | The opening statements are complete. |
| Expected system behaviour | The assistant accepts natural spoken replies and answers in speech. The citizen is not required to read, use a keypad menu or know a scheme name. |
| Expected outcome | The citizen can complete an information journey by speaking. |
| Alternative or failure behaviour | If speech cannot be processed, FR-VOICE-010 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 12.3, 8.2 |
| Business rules | None |
| Dependencies and open questions | Speech quality on phone calls requires validation in every language. See OQ-002. |

**Acceptance criteria**

1. Given a citizen states a need in their own words, then the assistant responds to it without requiring a scheme name.
2. Given a full information journey, then every required citizen input can be given by speech.

#### FR-VOICE-002 — Capture the citizen's stated need

| Field | Detail |
|---|---|
| Description | The system shall invite the citizen to explain their need in their own words. |
| Actor | Citizen |
| Trigger or precondition | The conversation language is established. |
| Expected system behaviour | The assistant asks an open question, listens to the whole answer and uses it as the starting point of the journey. |
| Expected outcome | The assistant has a stated need to work from. |
| Alternative or failure behaviour | If the citizen does not know what to say, the assistant gives neutral examples such as asking about scholarships for a student. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 13.1 |
| Business rules | BR-012 |
| Dependencies and open questions | See OQ-002. |

**Acceptance criteria**

1. Given the language is set, when the assistant asks for the need, then the question is open rather than a list of scheme names.
2. Given the citizen gives several facts in one answer, then those facts are available to the rest of the journey.
3. Given the citizen does not know what to say, then neutral examples are offered and no need is assumed.

#### FR-VOICE-003 — Ask relevant follow-up questions

| Field | Detail |
|---|---|
| Description | The system shall ask follow-up questions needed to identify schemes or explain their documented conditions. |
| Actor | Citizen |
| Trigger or precondition | Information needed for the current step is missing. |
| Expected system behaviour | The assistant asks one question at a time, each linked to a documented condition or to the discovery need. |
| Expected outcome | The assistant obtains what it needs without a long form-like interview. |
| Alternative or failure behaviour | If the citizen cannot or will not answer, FR-NEED-004 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 7.3 |
| Business rules | BR-012 |
| Dependencies and open questions | The questions depend on the scheme catalogue. See OQ-001. |

**Acceptance criteria**

1. Given a follow-up question is asked, when it is reviewed, then it can be linked to a documented condition or a discovery need.
2. Given several facts are missing, then the assistant does not ask for all of them in a single question.

#### FR-VOICE-004 — Maintain context within a journey

| Field | Detail |
|---|---|
| Description | The system shall use information the citizen has already given during the same call. |
| Actor | Citizen |
| Trigger or precondition | The citizen has provided information earlier in the call. |
| Expected system behaviour | Later questions and explanations reflect earlier answers, including after a change of topic or language. |
| Expected outcome | The conversation is coherent and tailored. |
| Alternative or failure behaviour | If earlier information appears contradictory, FR-VOICE-005 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 7.7 |
| Business rules | None |
| Dependencies and open questions | Context across separate calls depends on FR-RECORD-003. |

**Acceptance criteria**

1. Given a citizen said the student is in Class 11, when eligibility is later explained, then the explanation uses that class.
2. Given the citizen switches language, then facts given earlier remain in use.

#### FR-VOICE-005 — Clarify ambiguous or contradictory answers

| Field | Detail |
|---|---|
| Description | The system shall ask for clarification when an answer has more than one reasonable meaning or contradicts an earlier answer. |
| Actor | Citizen |
| Trigger or precondition | The assistant detects ambiguity or contradiction in a fact that matters to the guidance. |
| Expected system behaviour | The assistant states what is unclear and asks a specific clarifying question instead of choosing a meaning. |
| Expected outcome | Guidance is not based on an assumed answer. |
| Alternative or failure behaviour | If it stays unclear, the fact is treated as missing. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 17.2, 20.1 |
| Business rules | None |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given the citizen gives two different income figures, when income matters, then the assistant asks which one applies.
2. Given an answer remains ambiguous, then the related condition is explained as undetermined.

#### FR-VOICE-006 — Confirm important information

| Field | Detail |
|---|---|
| Description | The system shall repeat back important facts and ask the citizen to confirm them before relying on them. |
| Actor | Citizen |
| Trigger or precondition | The citizen has given a fact that affects discovery or eligibility guidance, or a contact detail for an approved written message. |
| Expected system behaviour | The assistant restates the fact and accepts a confirmation or correction. |
| Expected outcome | Recognition errors are caught before they affect guidance. |
| Alternative or failure behaviour | If the citizen corrects the fact, the corrected value replaces the earlier one. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 20.1, 7.3 |
| Business rules | BR-012 |
| Dependencies and open questions | Which facts count as important needs approval. See OQ-002, OQ-023. |

**Acceptance criteria**

1. Given a fact that affects eligibility guidance, when guidance is given, then that fact was confirmed or is described as unconfirmed.
2. Given a correction, then later guidance uses the corrected fact only.

#### FR-VOICE-007 — Avoid unnecessary repeated questions

| Field | Detail |
|---|---|
| Description | The system shall not ask again for a fact the citizen has already given and confirmed in the same call. |
| Actor | Citizen |
| Trigger or precondition | A step needs a fact that was already confirmed. |
| Expected system behaviour | The assistant uses the confirmed fact and may mention it. |
| Expected outcome | The citizen does not have to repeat themselves. |
| Alternative or failure behaviour | If the fact may have changed or is contradicted, the assistant asks once, giving the reason. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Section 13.1 |
| Business rules | BR-012 |
| Dependencies and open questions | See OQ-023. |

**Acceptance criteria**

1. Given a fact was confirmed, when a second scheme needs it, then it is not asked for again.
2. Given a contradiction arises, then the assistant explains why it is asking again.

#### FR-VOICE-008 — Explain what happens next during the journey

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen what the next part of the conversation will cover when moving between stages. |
| Actor | Citizen |
| Trigger or precondition | The assistant moves from one stage to another, for example from eligibility to documents. |
| Expected system behaviour | The assistant names the next topic and lets the citizen skip it or choose another. |
| Expected outcome | The citizen can follow and steer the conversation. |
| Alternative or failure behaviour | If the citizen chooses a different topic, the assistant moves to it and keeps the context. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.1, 23 |
| Business rules | None |
| Dependencies and open questions | See OQ-023. |

**Acceptance criteria**

1. Given a stage ends, then the next topic is named before it begins.
2. Given the citizen asks to skip a topic, then the assistant moves on.

#### FR-VOICE-009 — Repeat or simplify an explanation on request

| Field | Detail |
|---|---|
| Description | The system shall repeat or restate an explanation in simpler words when the citizen asks. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks for repetition or says they did not understand. |
| Expected system behaviour | The assistant repeats the content or restates it more simply, without changing any condition, amount, date or document name. |
| Expected outcome | The citizen gets a second chance to understand. |
| Alternative or failure behaviour | If the citizen still does not understand, the assistant offers the official channel. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 12.3, 23 |
| Business rules | None |
| Dependencies and open questions | See OQ-023. |

**Acceptance criteria**

1. Given a request to repeat, then the same facts are restated.
2. Given a simplified explanation, when compared with the original, then no documented fact is altered or omitted.

#### FR-VOICE-010 — Handle speech recognition failure

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when it could not hear or recognise what was said and ask them to repeat it. |
| Actor | Citizen |
| Trigger or precondition | Speech was detected but could not be recognised. |
| Expected system behaviour | The assistant says it did not catch the answer and repeats the pending question. It does not act on a guess. |
| Expected outcome | The citizen knows to speak again. |
| Alternative or failure behaviour | If failures continue up to the approved limit, FR-CALL-009 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 12.2, 17.2 |
| Business rules | None |
| Dependencies and open questions | Depends on speech capability that requires validation. See OQ-002, OQ-028. |

**Acceptance criteria**

1. Given unrecognised speech, then the assistant does not continue as if an answer had been given.
2. Given a later successful reply, then the conversation continues from the pending question.

#### FR-VOICE-011 — Handle recognised but not understood statements

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when it does not understand the meaning of their statement and ask for it in another way. |
| Actor | Citizen |
| Trigger or precondition | Speech was recognised but no meaning relevant to the journey can be determined. |
| Expected system behaviour | The assistant says what it did understand, if anything, and asks the citizen to rephrase. |
| Expected outcome | The assistant does not invent an intent. |
| Alternative or failure behaviour | If it still cannot understand at the approved limit, FR-CALL-009 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 17.2, 20.1 |
| Business rules | None |
| Dependencies and open questions | See OQ-028. |

**Acceptance criteria**

1. Given a statement with no determinable meaning, then the assistant asks for rephrasing and gives no scheme guidance based on it.
2. Given only part of a statement was understood, then the assistant says what it understood and asks only about the rest.
3. Given the rephrased statement is understood, then the conversation continues and facts given earlier are kept.
4. Given the approved limit is reached without a determinable meaning, then FR-CALL-009 applies and the same question is not asked again.

### 6.3 Language Selection and Handling

**Area status:** Confirmed Scope. Hindi, English and Rajasthani. Rajasthani varieties require validation.

#### FR-LANG-001 — Support Hindi conversations

| Field | Detail |
|---|---|
| Description | The system shall conduct the full assistance journey in Hindi. |
| Actor | Citizen |
| Trigger or precondition | The citizen chooses or uses Hindi. |
| Expected system behaviour | Notices, questions, explanations and closing statements are spoken in Hindi, and Hindi replies are accepted. |
| Expected outcome | A Hindi speaker can complete the journey in Hindi. |
| Alternative or failure behaviour | If Hindi speech quality is not acceptable in testing, the capability is not presented as ready. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 12.1, 14.1 |
| Business rules | BR-015 |
| Dependencies and open questions | Scope is confirmed; quality requires validation and no quality level is set. See OQ-002. |

**Acceptance criteria**

1. Given Hindi is chosen, then every assistant statement in the journey is in Hindi, apart from official names and terms.
2. Given the approved Hindi test set, when evaluated, then results meet the quality level approved by the project owner.
3. Given a statement could not be recognised in Hindi, then FR-VOICE-010 applies and the language is not changed without the citizen's agreement.

#### FR-LANG-002 — Support English conversations

| Field | Detail |
|---|---|
| Description | The system shall conduct the full assistance journey in English. |
| Actor | Citizen |
| Trigger or precondition | The citizen chooses or uses English. |
| Expected system behaviour | Notices, questions, explanations and closing statements are spoken in English, and English replies are accepted. |
| Expected outcome | An English speaker can complete the journey in English. |
| Alternative or failure behaviour | If English speech quality is not acceptable in testing, the capability is not presented as ready. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 12.1, 14.1 |
| Business rules | BR-015 |
| Dependencies and open questions | Scope is confirmed; quality requires validation and no quality level is set. See OQ-002. |

**Acceptance criteria**

1. Given English is chosen, then every assistant statement in the journey is in English, apart from official names and terms.
2. Given the approved English test set, when evaluated, then results meet the quality level approved by the project owner.
3. Given a statement could not be recognised in English, then FR-VOICE-010 applies and the language is not changed without the citizen's agreement.

#### FR-LANG-003 — Support Rajasthani conversations to the validated extent

| Field | Detail |
|---|---|
| Description | The system shall conduct the assistance journey in Rajasthani for each variety that has passed validation. |
| Actor | Citizen |
| Trigger or precondition | The citizen chooses or uses Rajasthani and at least one variety has been validated. |
| Expected system behaviour | The journey is conducted in the validated variety. Limits are stated honestly where the citizen speaks another variety. |
| Expected outcome | A citizen who speaks a validated variety can complete the journey in it. |
| Alternative or failure behaviour | If no suitable variety is validated, the assistant says so and offers Hindi or English. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Requires Validation |
| Vision | Sections 12.1, 12.2, 14.1 |
| Business rules | BR-015 |
| Dependencies and open questions | Rajasthani is confirmed scope, but delivery depends on validation. What happens if no variety passes is open. See OQ-002, OQ-003, OQ-025. |

**Acceptance criteria**

1. Given a variety has not passed validation, then the system does not claim to support it.
2. Given a validated variety, when evaluated with native speakers, then results meet the approved quality level.
3. Given an unvalidated variety is spoken, then Hindi or English is offered.

#### FR-LANG-004 — Evaluate Rajasthani varieties individually

| Field | Detail |
|---|---|
| Description | The system shall offer a Rajasthani variety to citizens only after a recorded validation outcome for that variety. |
| Actor | Admin |
| Trigger or precondition | A variety is proposed for citizen use. |
| Expected system behaviour | Marwari, Mewari, Dhundhari (Jaipuri), Hadoti and Shekhawati are each treated separately, and each has its own outcome. |
| Expected outcome | Support claims match evidence, variety by variety. |
| Alternative or failure behaviour | If evaluation is incomplete, the variety stays unavailable. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Requires Validation |
| Vision | Section 12.2 |
| Business rules | BR-015 |
| Dependencies and open questions | Evaluation method, native-speaker participation and pass criteria are not defined. See OQ-003. |

**Acceptance criteria**

1. Given one variety passes, then the other varieties are not made available because of that result.
2. Given a variety without a recorded outcome, then it is not offered to citizens.

#### FR-LANG-005 — Let the citizen choose a language

| Field | Detail |
|---|---|
| Description | The system shall let the citizen state a preferred language by voice. |
| Actor | Citizen |
| Trigger or precondition | The opening of a call, or any later request. |
| Expected system behaviour | The assistant asks for a preference and offers only the languages currently available. |
| Expected outcome | The conversation proceeds in the chosen language. |
| Alternative or failure behaviour | If the choice is not understood, the assistant asks again and names the options. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 12.3, 13.1 |
| Business rules | BR-015 |
| Dependencies and open questions | Whether the notices come before or after the language choice is open. See OQ-019. |

**Acceptance criteria**

1. Given the citizen names an available language, then the next assistant statement is in that language.
2. Given a language is not currently available, then it is not offered as an option.

#### FR-LANG-006 — Identify the spoken language

| Field | Detail |
|---|---|
| Description | The system shall identify the citizen's language from their speech where that capability is validated. |
| Actor | Citizen |
| Trigger or precondition | The citizen starts speaking without having chosen a language. |
| Expected system behaviour | The assistant identifies the likely language, continues in it and lets the citizen correct it. |
| Expected outcome | The citizen can start speaking without a selection step. |
| Alternative or failure behaviour | If identification is uncertain or unsupported, the assistant asks for the language under FR-LANG-005. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Section 12.3 |
| Business rules | BR-015 |
| Dependencies and open questions | Depends on validated provider capability. See OQ-002. |

**Acceptance criteria**

1. Given the capability is enabled, when a language is identified, then the citizen can change it at once by asking.
2. Given identification is uncertain, then the assistant asks rather than assuming.

#### FR-LANG-007 — Switch language during a conversation

| Field | Detail |
|---|---|
| Description | The system shall change the conversation language when the citizen asks during a call. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks to continue in another available language. |
| Expected system behaviour | The assistant continues in the new language from the same point and keeps the facts already given. |
| Expected outcome | The citizen changes language without starting again. |
| Alternative or failure behaviour | If the requested language is not available, FR-LANG-010 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 12.3 |
| Business rules | BR-015 |
| Dependencies and open questions | See OQ-002. |

**Acceptance criteria**

1. Given a switch request to an available language, then the next statement is in that language.
2. Given a switch, then no confirmed fact is requested again.

#### FR-LANG-008 — Handle mixed-language speech

| Field | Detail |
|---|---|
| Description | The system shall process a statement that mixes supported languages. |
| Actor | Citizen |
| Trigger or precondition | The citizen mixes Hindi, English or a validated Rajasthani variety in one statement. |
| Expected system behaviour | The assistant interprets the whole statement and answers in the current conversation language. |
| Expected outcome | Citizens can speak naturally. |
| Alternative or failure behaviour | If part of the statement is not understood, the assistant asks about that part only. |
| Priority | Should Have |
| Decision status | Requires Validation |
| Vision | Section 12.2 |
| Business rules | BR-015 |
| Dependencies and open questions | Performance requires validation. See OQ-002, OQ-003. |

**Acceptance criteria**

1. Given a Hindi sentence containing common English education terms, then the assistant takes both parts into account.
2. Given an unrecognised part, then the assistant asks about it and does not ignore it silently.

#### FR-LANG-009 — Explain official terms in simple language

| Field | Detail |
|---|---|
| Description | The system shall explain an official term in simple language when it is used or asked about. |
| Actor | Citizen |
| Trigger or precondition | Guidance contains an official term, or the citizen asks what a term means. |
| Expected system behaviour | The assistant keeps the official term and adds a plain explanation that is identified as an explanation. |
| Expected outcome | The citizen understands the term and can recognise it on official material. |
| Alternative or failure behaviour | If the meaning is not supported by available information, the assistant says so and refers to the official source. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 12.3, 7.4 |
| Business rules | BR-020 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given the citizen asks about a term used in the guidance, then the official term and a simple explanation are both given.
2. Given the explanation, then it does not widen or narrow the documented meaning.

#### FR-LANG-010 — Handle unsupported languages and varieties

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when their language or variety is not supported and offer the available languages. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks for, or speaks, an unsupported language or variety. |
| Expected system behaviour | The assistant states the limit and names the available languages. |
| Expected outcome | The citizen can decide whether to continue. |
| Alternative or failure behaviour | If no available language works for the citizen, the assistant gives the official channel where one is recorded and ends the call politely. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 12.2, 23 |
| Business rules | BR-015 |
| Dependencies and open questions | What is released if no Rajasthani variety is validated is open. See OQ-025. |

**Acceptance criteria**

1. Given an unsupported language is requested, then the available languages are named.
2. Given an unsupported variety, then the assistant does not claim that it is supported.

#### FR-LANG-011 — Preserve meaning across languages

| Field | Detail |
|---|---|
| Description | The system shall give the same documented conditions, amounts, dates and document names in every supported language. |
| Actor | Citizen |
| Trigger or precondition | Scheme information is explained in any supported language. |
| Expected system behaviour | The facts match the maintained scheme information. Official names are kept, or given next to their translation. |
| Expected outcome | The answer does not depend on the language chosen. |
| Alternative or failure behaviour | If a faithful translation is not available, the assistant gives the official term and says that the wording should be checked in the official source. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 12.3, 12.2 |
| Business rules | BR-004, BR-015 |
| Dependencies and open questions | Translation accuracy needs validation, including for official terms. See OQ-002. |

**Acceptance criteria**

1. Given the same question is asked in two supported languages, when the answers are compared, then conditions, amounts, dates and documents match.
2. Given a term has no approved translation, then the official term is spoken.

### 6.4 Citizen Requirement Understanding

**Area status:** Confirmed Scope. What the citizen wants and whether it is in scope.

#### FR-NEED-001 — Identify the purpose of the request

| Field | Detail |
|---|---|
| Description | The system shall determine what kind of help the citizen wants. |
| Actor | Citizen |
| Trigger or precondition | The citizen has stated their need. |
| Expected system behaviour | The assistant identifies whether the citizen wants to find schemes, understand a known scheme, learn about documents or procedure, or follow up an earlier matter. If the citizen asks for a person, FR-CALL-015 applies. |
| Expected outcome | The journey starts at the right stage. |
| Alternative or failure behaviour | If the purpose is unclear, the assistant asks a clarifying question. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 13.1 |
| Business rules | None |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given the citizen names a known scheme and asks about documents, then the assistant starts with documents and not general discovery.
2. Given an unclear purpose, then the assistant asks before choosing.

#### FR-NEED-002 — Identify whether the request is about education or scholarships

| Field | Detail |
|---|---|
| Description | The system shall determine whether the request falls within the Education and Scholarships sector. |
| Actor | Citizen |
| Trigger or precondition | The purpose of the request has been identified. |
| Expected system behaviour | The assistant classifies the request as in scope, out of scope or unclear. |
| Expected outcome | Only in-scope requests continue to scheme discovery. |
| Alternative or failure behaviour | If it is unclear, the assistant asks one or more clarifying questions. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 14.2 |
| Business rules | BR-002 |
| Dependencies and open questions | Boundary cases, such as skill training or coaching, need a decision when the catalogue is set. |

**Acceptance criteria**

1. Given a parent asks for help with school fees, then the request is treated as in scope.
2. Given a request about a hospital benefit, then it is treated as out of scope.
3. Given it is unclear whether the request concerns education, then a clarifying question is asked before it is declined or accepted.

#### FR-NEED-003 — Collect contextual information needed for guidance

| Field | Detail |
|---|---|
| Description | The system shall ask the citizen for the circumstances needed to identify relevant schemes. |
| Actor | Citizen |
| Trigger or precondition | The request is in scope and more context is needed. |
| Expected system behaviour | The assistant asks only about circumstances linked to the documented conditions of catalogue schemes, such as level of study or place of residence. |
| Expected outcome | The assistant has enough context to search the catalogue. |
| Alternative or failure behaviour | If information is missing, FR-NEED-004 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 7.7 |
| Business rules | BR-012, BR-052 |
| Dependencies and open questions | The list of circumstances cannot be fixed until the catalogue exists. See OQ-001, OQ-018. |

**Acceptance criteria**

1. Given a student asks about scholarships, then the assistant asks about circumstances used by at least one catalogue scheme.
2. Given a circumstance that no catalogue scheme uses, then it is not requested.

#### FR-NEED-004 — Handle incomplete information

| Field | Detail |
|---|---|
| Description | The system shall continue with qualified guidance when the citizen cannot or does not want to give requested information. |
| Actor | Citizen |
| Trigger or precondition | A requested fact is unknown or withheld. |
| Expected system behaviour | The assistant says what effect the missing fact has and gives the guidance that is still possible. |
| Expected outcome | The citizen is not refused help only because one fact is missing. |
| Alternative or failure behaviour | If no useful guidance is possible without the fact, the assistant explains that and offers official channels. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 7.3, 17.2, 20.1 |
| Business rules | BR-010, BR-012 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given the family income is unknown, when a scheme has an income condition, then the assistant describes the condition and says it could not be assessed.
2. Given a fact is withheld, then the assistant does not press for it after explaining its effect.

#### FR-NEED-005 — Identify out-of-scope requests

| Field | Detail |
|---|---|
| Description | The system shall identify requests outside the first-release geography, sector or permitted functions. |
| Actor | Citizen |
| Trigger or precondition | A citizen makes a request at any stage. |
| Expected system behaviour | The assistant recognises requests about other sectors, other states, application submission or official decisions as out of scope. |
| Expected outcome | The citizen receives the response in FR-CALL-011, or FR-APPLY-007 for submission requests. |
| Alternative or failure behaviour | If only part of a request is out of scope, the in-scope part is still handled. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 14.1, 15.1, 11.3 |
| Business rules | BR-001, BR-002, BR-016 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a request combining a scholarship and a pension, then the scholarship part is handled and the pension part is declined.
2. Given a request to approve or submit an application, then it is identified as outside permitted functions.
3. Given a request about education in another state, then it is identified as out of scope because of geography.

#### FR-NEED-006 — Establish whom the request is for

| Field | Detail |
|---|---|
| Description | The system shall establish whether the caller is asking for themselves or for another person. |
| Actor | Citizen |
| Trigger or precondition | The caller's relationship to the intended beneficiary affects the guidance and is not clear. |
| Expected system behaviour | The assistant asks whom the request is for and applies later questions to that person's circumstances. |
| Expected outcome | Guidance reflects the student's circumstances rather than the caller's. |
| Alternative or failure behaviour | If the caller does not want to say, the assistant gives general guidance. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 16.1, 7.2 |
| Business rules | BR-012, BR-042 |
| Dependencies and open questions | Families are confirmed target users, but consent for another person's information, or a child's, is not addressed in the vision. See OQ-018, OQ-023, OQ-040. |

**Acceptance criteria**

1. Given a parent calls about a child, then questions about education refer to the child.
2. Given the caller asks for another person, then the assistant does not ask for that person's identity details to give basic guidance.
3. Given the person concerned is a minor and only general guidance is wanted, then the guidance continues without a record about the minor.
4. Given retention or follow-up is wanted for a minor, then FR-CONSENT-009 applies first.

### 6.5 Scheme Discovery

**Area status:** Confirmed Scope. Finding possibly relevant schemes. The catalogue is unresolved.

#### FR-DISC-001 — Identify potentially relevant schemes

| Field | Detail |
|---|---|
| Description | The system shall identify education or scholarship schemes that may be relevant to the circumstances the citizen has stated. |
| Actor | Citizen |
| Trigger or precondition | The request is in scope and enough context has been collected. |
| Expected system behaviour | The assistant compares the stated circumstances with the maintained catalogue and presents matching schemes as possibly relevant. |
| Expected outcome | The citizen learns of schemes to consider without knowing their names. |
| Alternative or failure behaviour | If information is insufficient, the assistant asks for clarification or explains the limit. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 7.2, 14.2 |
| Business rules | BR-003, BR-004, BR-006 |
| Dependencies and open questions | The final scheme catalogue is unresolved. See OQ-001. |

**Acceptance criteria**

1. Given sufficient information, when discovery is performed, then every scheme presented is in the maintained catalogue.
2. Given a presented scheme, then it is described as possibly relevant, not as one the citizen will receive.
3. Given required information is missing, then the assistant asks for it or states the limit.

#### FR-DISC-002 — Apply geographical applicability

| Field | Detail |
|---|---|
| Description | The system shall present a scheme only when its recorded applicability includes eligible citizens in Rajasthan. |
| Actor | Citizen |
| Trigger or precondition | Discovery is performed. |
| Expected system behaviour | Schemes without recorded, source-supported applicability in Rajasthan are excluded from results. |
| Expected outcome | Citizens are not sent towards schemes that do not apply in Rajasthan. |
| Alternative or failure behaviour | If applicability is uncertain, the scheme is not presented as applicable. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 11.1, 11.2 |
| Business rules | BR-001, BR-003 |
| Dependencies and open questions | See OQ-001. |

**Acceptance criteria**

1. Given a scheme recorded as not applicable in Rajasthan, then it is not presented as applicable.
2. Given a Central scheme without recorded applicability evidence, then it is not presented as applicable.

#### FR-DISC-003 — Consider scheme availability status

| Field | Detail |
|---|---|
| Description | The system shall state the recorded availability status of each scheme it presents. |
| Actor | Citizen |
| Trigger or precondition | A scheme is about to be presented. |
| Expected system behaviour | The assistant distinguishes schemes recorded as open, closed, suspended or of unknown status. |
| Expected outcome | The citizen does not mistake a closed scheme for an open one. |
| Alternative or failure behaviour | If the status is unknown, the assistant says so and refers to the official channel. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 11.2, 20.1, 20.4 |
| Business rules | BR-006, BR-022, BR-034, BR-047 |
| Dependencies and open questions | How long a status stays valid depends on the reverification policy. Questions about such a scheme by name are covered by FR-DISC-011. See OQ-012, OQ-048. |

**Acceptance criteria**

1. Given a scheme recorded as closed, when it is mentioned, then it is described as closed.
2. Given an unknown status, then the assistant does not say that applications are open.
3. Given a scheme is suspended, inactive or withdrawn, when discovery is performed, then it is not presented as an available option.
4. Given the recorded closing date has passed, then the scheme is not described as open.

#### FR-DISC-004 — Distinguish State and Central schemes

| Field | Detail |
|---|---|
| Description | The system shall state whether a presented scheme is a Rajasthan State Government scheme or a Central Government scheme. |
| Actor | Citizen |
| Trigger or precondition | A scheme is presented. |
| Expected system behaviour | The assistant names the level of government and the responsible authority, and mentions any recorded State-level process for a Central scheme. |
| Expected outcome | The citizen knows which authority is responsible. |
| Alternative or failure behaviour | If the responsible authority is not recorded, the assistant says that it is not confirmed. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 11.1, 11.2 |
| Business rules | BR-003 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given any presented scheme, then its level of government is stated.
2. Given a Central scheme implemented through a State portal, where recorded, then that is stated.
3. Given the level of government or the authority is not recorded, then the assistant says that it is not confirmed.

#### FR-DISC-005 — Explain why a scheme may be relevant

| Field | Detail |
|---|---|
| Description | The system shall explain which of the citizen's stated circumstances make a scheme possibly relevant. |
| Actor | Citizen |
| Trigger or precondition | A scheme is presented. |
| Expected system behaviour | The assistant links at least one stated circumstance to a documented feature of the scheme. |
| Expected outcome | The citizen understands why the scheme was mentioned. |
| Alternative or failure behaviour | If the link is weak or partial, the assistant says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 7.2, 7.7 |
| Business rules | BR-005, BR-010 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a presented scheme, then at least one stated circumstance is given as the reason.
2. Given the reason, then it corresponds to a documented scheme feature.
3. Given the only link is partial, for example because the income is unknown, then the assistant says which fact is missing.

#### FR-DISC-006 — Handle no relevant scheme found

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when no relevant scheme was identified in the supported information. |
| Actor | Citizen |
| Trigger or precondition | Discovery completes without a match. |
| Expected system behaviour | The assistant says that nothing was found in its own supported catalogue, and that this does not mean no government scheme exists. |
| Expected outcome | The citizen is not misled into thinking they are ineligible everywhere. |
| Alternative or failure behaviour | The assistant offers official channels. If none is recorded, it says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 23 |
| Business rules | BR-010 |
| Dependencies and open questions | See OQ-001. |

**Acceptance criteria**

1. Given no match, then the assistant states that none was identified from the available supported information.
2. Given no match, then the assistant does not say that the citizen is ineligible for all schemes.

#### FR-DISC-007 — Present several relevant schemes manageably

| Field | Detail |
|---|---|
| Description | The system shall present multiple matching schemes in small groups and let the citizen choose which to explore. |
| Actor | Citizen |
| Trigger or precondition | The number of matching schemes is larger than the approved group size. |
| Expected system behaviour | The assistant says how many were found, names a few with a one-line description and offers to continue or explore one. |
| Expected outcome | The citizen can choose without being overloaded. |
| Alternative or failure behaviour | If the citizen cannot choose, the assistant offers to explain the first group one at a time. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.1, 23 |
| Business rules | None |
| Dependencies and open questions | Group size and ordering principles need approval. See OQ-023, OQ-028. |

**Acceptance criteria**

1. Given several matches, then the number found is stated.
2. Given a group has been read out, then the citizen can ask for more or select one.
3. Given a limited group is presented, then the assistant does not imply it is the full list.

#### FR-DISC-008 — Handle incomplete or outdated scheme information in discovery

| Field | Detail |
|---|---|
| Description | The system shall warn the citizen when a relevant scheme's information is incomplete or due for review. |
| Actor | Citizen |
| Trigger or precondition | A matching scheme has incomplete, unverified or outdated information. |
| Expected system behaviour | The assistant names the limitation and does not present the affected details as current or confirmed. |
| Expected outcome | The citizen knows which part must be checked officially. |
| Alternative or failure behaviour | If the limitation makes guidance unsafe, only the scheme's existence and official channel are given, and only where those are themselves supported. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 14.3 |
| Business rules | BR-006, BR-022, BR-048 |
| Dependencies and open questions | The exact treatment of overdue information depends on the reverification policy. See OQ-012. |

**Acceptance criteria**

1. Given a scheme marked outdated, when it is mentioned, then the assistant says its information needs checking.
2. Given unverified details, then they are not stated as confirmed facts.
3. Given only some details are affected, then FR-DISC-010 applies and the confirmed details are still explained.

#### FR-DISC-009 — Direct the citizen to the official source

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen the official source or channel for each scheme it explains. |
| Actor | Citizen |
| Trigger or precondition | A scheme has been explained. |
| Expected system behaviour | The assistant names the official authority, portal or publication recorded for the scheme. Links are sent only through an approved supported channel. |
| Expected outcome | The citizen can check the information officially. |
| Alternative or failure behaviour | If no written channel is available, the source is given orally by name. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 20.1 |
| Business rules | BR-004 |
| Dependencies and open questions | How to convey web links on a voice-only call is open. The SMS confirmed by DEC-015 is for the Case File, which may itself contain official links. See OQ-022. |

**Acceptance criteria**

1. Given a scheme is explained, then its official source or channel is named in the same call.
2. Given no approved written channel exists, then the assistant does not promise to send a link.

#### FR-DISC-010 — Explain a scheme with partly confirmed information

| Field | Detail |
|---|---|
| Description | The system shall give the confirmed details of a scheme and name the details that are not confirmed. |
| Actor | Citizen |
| Trigger or precondition | A released scheme has at least one detail that is unverified, outdated, conflicting or unavailable. |
| Expected system behaviour | Confirmed details are explained normally. Each relevant unconfirmed detail is named where it would have been given, with the official channel to check. |
| Expected outcome | The citizen gets useful information and knows its gaps. |
| Alternative or failure behaviour | If an essential detail is not confirmed, the assistant does not recommend the scheme as relevant and names only the responsible authority, where that is verified. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 23, 26.2 |
| Business rules | BR-006, BR-048 |
| Dependencies and open questions | Confirmed by DEC-018: unconfirmed details are named, and no definitive eligibility claim rests on them. Adds the detail level to FR-DISC-008. See OQ-032. |

**Acceptance criteria**

1. Given an unconfirmed amount and verified eligibility, then eligibility is explained and the amount is described as not confirmed.
2. Given several unconfirmed details, then they are summarised and not hidden.
3. Given the citizen asks only about a confirmed detail, then the answer is given without implying that the whole scheme is confirmed.

#### FR-DISC-011 — Respond to a question about a suspended, inactive or withdrawn scheme

| Field | Detail |
|---|---|
| Description | The system shall tell a citizen who asks about a scheme by name when it is recorded as suspended, inactive or withdrawn. |
| Actor | Citizen |
| Trigger or precondition | The citizen names a scheme that is not currently available for guidance. |
| Expected system behaviour | The assistant gives the recorded status in plain language and the official channel. It offers to look for other relevant schemes. |
| Expected outcome | The citizen does not prepare for a scheme that is not available. |
| Alternative or failure behaviour | If the reason is only an internal review, the assistant says that JANSAHAAYAK cannot confirm the information at present. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 11.2, 20.1 |
| Business rules | BR-006, BR-047 |
| Dependencies and open questions | See OQ-048, OQ-049. |

**Acceptance criteria**

1. Given a scheme officially suspended, then it is not described as permanently closed.
2. Given a scheme withdrawn because it was included by mistake, then the assistant does not say that the government discontinued it.
3. Given any of these statuses, then the assistant does not explain how to apply as if the scheme were open.

### 6.6 Eligibility Guidance

**Area status:** Confirmed Scope. Explaining documented conditions as guidance only.

#### FR-ELIG-001 — Collect information needed to explain eligibility

| Field | Detail |
|---|---|
| Description | The system shall ask for the facts needed to explain the documented eligibility conditions of a selected scheme. |
| Actor | Citizen |
| Trigger or precondition | The citizen wants eligibility guidance on a scheme and relevant facts are missing. |
| Expected system behaviour | The assistant asks only for facts used by that scheme's documented conditions and says why each is asked when the citizen wants to know. |
| Expected outcome | The facts needed for the explanation are available or known to be missing. |
| Alternative or failure behaviour | If a fact is withheld, the condition is explained as not assessed. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 7.3 |
| Business rules | BR-012 |
| Dependencies and open questions | See OQ-001, OQ-018. |

**Acceptance criteria**

1. Given a selected scheme, then every eligibility question maps to one of its documented conditions.
2. Given the citizen asks why a fact is needed, then the related condition is named.
3. Given the citizen does not want to answer, then the condition is treated as not assessed and the question is not repeated.

#### FR-ELIG-002 — Compare stated facts with documented criteria

| Field | Detail |
|---|---|
| Description | The system shall compare the citizen's stated facts with each documented eligibility condition of the selected scheme. |
| Actor | Citizen |
| Trigger or precondition | At least one relevant fact is available. |
| Expected system behaviour | Each condition is placed in one of three groups: appears satisfied, does not appear satisfied, or cannot be determined. |
| Expected outcome | The guidance covers every recorded condition. |
| Alternative or failure behaviour | If the conditions are not recorded, FR-ELIG-006 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 7.3, 18.2 |
| Business rules | BR-005 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a scheme with recorded conditions, then each condition appears in exactly one group.
2. Given a test case with known facts, then the grouping matches the documented criteria.
3. Given a fact needed for a condition is missing or ambiguous, then the condition is placed in "cannot be determined".
4. Given a stated value lies exactly on a documented limit, then the result follows the documented wording, such as "up to" or "less than".

#### FR-ELIG-003 — Explain conditions that appear satisfied

| Field | Detail |
|---|---|
| Description | The system shall explain which documented conditions appear to be satisfied by what the citizen said. |
| Actor | Citizen |
| Trigger or precondition | The comparison contains conditions that appear satisfied. |
| Expected system behaviour | The assistant names the conditions in plain language and says the result is based only on the citizen's statements. |
| Expected outcome | The citizen sees which conditions seem to fit. |
| Alternative or failure behaviour | If none appear satisfied, the assistant says so and continues with the other groups. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 7.3 |
| Business rules | BR-005, BR-010 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a condition appears satisfied, then it is described with wording such as "appears to" and not as established.
2. Given all conditions appear satisfied, then the assistant still says that only the official authority decides.

#### FR-ELIG-004 — Explain conditions that do not appear satisfied

| Field | Detail |
|---|---|
| Description | The system shall explain which documented conditions do not appear to be satisfied and why. |
| Actor | Citizen |
| Trigger or precondition | The comparison contains conditions that do not appear satisfied. |
| Expected system behaviour | The assistant names the condition, the stated fact and the documented requirement, and invites correction. |
| Expected outcome | The citizen understands the mismatch and can correct a wrong fact. |
| Alternative or failure behaviour | If the citizen disputes the result, the assistant rechecks the fact and refers to the official authority. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 7.3 |
| Business rules | BR-005 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a mismatch, then both the documented requirement and the stated fact are mentioned.
2. Given a mismatch, then the assistant does not say that the citizen has been rejected.

#### FR-ELIG-005 — Identify missing eligibility information

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen which eligibility conditions could not be assessed because information is missing. |
| Actor | Citizen |
| Trigger or precondition | One or more conditions cannot be determined. |
| Expected system behaviour | The assistant lists the conditions and the fact needed for each. |
| Expected outcome | The citizen knows what to find out. |
| Alternative or failure behaviour | If the fact is later supplied in the same call, the comparison is updated. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 7.3, 18.2 |
| Business rules | BR-005 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given an undetermined condition, then the missing fact is named.
2. Given the fact is supplied, then the explanation is updated.

#### FR-ELIG-006 — Handle ambiguous or unrecorded criteria

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when a documented condition is ambiguous or not available in verified form. |
| Actor | Citizen |
| Trigger or precondition | A condition is marked ambiguous, unverified, conflicting or missing. |
| Expected system behaviour | The assistant says what is uncertain, gives no interpretation of its own and refers to the official authority. |
| Expected outcome | The citizen is not given an invented interpretation. |
| Alternative or failure behaviour | If the ambiguity affects the central condition, the assistant says that no useful eligibility guidance can be given for that scheme. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 17.2, 20.1 |
| Business rules | BR-005, BR-007 |
| Dependencies and open questions | See OQ-011. |

**Acceptance criteria**

1. Given a condition marked ambiguous, then the assistant says it is uncertain.
2. Given no verified criteria, then no satisfied or unsatisfied result is given.

#### FR-ELIG-007 — Explain exceptions only when officially supported

| Field | Detail |
|---|---|
| Description | The system shall explain an exception or relaxation only when it is recorded with an official source. |
| Actor | Citizen |
| Trigger or precondition | A scheme has a recorded exception, or the citizen asks about one. |
| Expected system behaviour | The assistant describes the recorded exception and its conditions, or says that none is recorded. |
| Expected outcome | The citizen is not given false hope from an unsupported exception. |
| Alternative or failure behaviour | If the citizen says that others received an exception, the assistant refers to the official authority. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 7.3, 20.1 |
| Business rules | BR-004, BR-005 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a recorded exception, then its documented conditions are included.
2. Given no recorded exception, then the assistant does not suggest that one exists.

#### FR-ELIG-008 — State the limits of eligibility guidance

| Field | Detail |
|---|---|
| Description | The system shall state that its eligibility explanation is guidance and not a government decision. |
| Actor | Citizen |
| Trigger or precondition | Eligibility guidance is given. |
| Expected system behaviour | The assistant says that the responsible authority decides and that the explanation is based on what the citizen said and on the documented conditions. |
| Expected outcome | The citizen does not treat the guidance as a decision. |
| Alternative or failure behaviour | If the citizen asks for a definite answer, the assistant repeats the limit and gives the official channel. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 7.3, 20.1, 24 |
| Business rules | BR-005, BR-010 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given eligibility guidance was given, then the limit is stated in the same part of the conversation.
2. Given the citizen asks "Will I definitely get it?", then the assistant gives no assurance.

### 6.7 Benefits Information

**Area status:** Confirmed Scope. Explaining documented benefits.

#### FR-BENEFIT-001 — Explain documented benefits

| Field | Detail |
|---|---|
| Description | The system shall explain the benefits recorded for a scheme. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks about benefits or reaches that stage. |
| Expected system behaviour | The assistant explains what kind of support the scheme provides, in plain language. |
| Expected outcome | The citizen understands what the scheme offers. |
| Alternative or failure behaviour | If benefits are not recorded, FR-BENEFIT-004 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 14.2 |
| Business rules | BR-004, BR-020 |
| Dependencies and open questions | See OQ-001. |

**Acceptance criteria**

1. Given recorded benefits, when the explanation is compared with the record, then every benefit stated is in the record.
2. Given a scheme with several recorded benefits, then each one is stated or the assistant says that more are available.
3. Given the citizen asks about a benefit that is not recorded, then the assistant says that it is not recorded and does not confirm it.
4. Given the explanation, then the benefit is described as what the scheme provides and not as what the citizen will receive.

#### FR-BENEFIT-002 — State benefit amounts only with an official source

| Field | Detail |
|---|---|
| Description | The system shall state a benefit amount or form only when it is recorded with a verified official source. |
| Actor | Citizen |
| Trigger or precondition | A benefit amount or form would be part of the answer. |
| Expected system behaviour | The assistant gives the recorded amount with its period and unit. It does not estimate or calculate an unsupported amount. |
| Expected outcome | No unsupported figure is given. |
| Alternative or failure behaviour | If the amount is unverified, the assistant says it cannot confirm it. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 20.1 |
| Business rules | BR-004 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a verified amount, then it is stated with its unit and period as recorded.
2. Given an unverified amount, then no figure is stated as fact.

#### FR-BENEFIT-003 — Explain conditional benefits

| Field | Detail |
|---|---|
| Description | The system shall explain the documented conditions attached to a benefit. |
| Actor | Citizen |
| Trigger or precondition | A benefit varies by category, course, level or another documented condition. |
| Expected system behaviour | The assistant explains the variation relevant to the citizen's stated facts, or describes the variants if the facts are missing. |
| Expected outcome | The citizen does not assume the highest or a wrong benefit. |
| Alternative or failure behaviour | If the applicable variant cannot be determined, the assistant says which fact decides it. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 14.2, 20.1 |
| Business rules | BR-004, BR-005 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a benefit varies by a recorded condition, then that condition is stated with the benefit.
2. Given the deciding fact is missing, then no single variant is presented as applying.

#### FR-BENEFIT-004 — Say when benefit details are unavailable or unclear

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when benefit details are missing or unclear. |
| Actor | Citizen |
| Trigger or precondition | Benefits are requested and the record is missing, unclear or conflicting. |
| Expected system behaviour | The assistant says what is not known and names the official source to check. |
| Expected outcome | The citizen knows the gap instead of receiving a guess. |
| Alternative or failure behaviour | If no official source is recorded, the assistant says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 23 |
| Business rules | BR-006 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given missing benefit details, then the assistant says they are not available.
2. Given missing details, then no estimated benefit is offered.

#### FR-BENEFIT-005 — Distinguish current from outdated benefit information

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when recorded benefit information is marked outdated or relates to an earlier period. |
| Actor | Citizen |
| Trigger or precondition | The benefit information is marked outdated or is tied to a past period. |
| Expected system behaviour | The assistant gives the period the information relates to and says that current details must be checked officially. |
| Expected outcome | Old amounts are not taken as current. |
| Alternative or failure behaviour | If the period is not known, the assistant says the date of the information is unknown. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 20.4 |
| Business rules | BR-022, BR-033 |
| Dependencies and open questions | See OQ-012, OQ-038. |

**Acceptance criteria**

1. Given information tied to an earlier academic year, then that year is stated.
2. Given information marked outdated, then it is not described as current.
3. Given only an earlier year's amount is verified, then FR-SCHEME-021 applies.

### 6.8 Required Document Guidance

**Area status:** Confirmed Scope. Explaining required documents without verifying them.

#### FR-DOC-001 — Identify the documents a scheme requires

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen which documents are recorded as required for a selected scheme. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks about documents or reaches that stage. |
| Expected system behaviour | The assistant lists the documents using their official names with a simple explanation. |
| Expected outcome | The citizen knows what to prepare. |
| Alternative or failure behaviour | If the list is incomplete or unverified, FR-DOC-006 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 14.2 |
| Business rules | BR-004 |
| Dependencies and open questions | See OQ-001. |

**Acceptance criteria**

1. Given a verified document list, then every required document on it is mentioned or offered.
2. Given the list, then no document is mentioned that is not recorded.

#### FR-DOC-002 — Explain why a document is required

| Field | Detail |
|---|---|
| Description | The system shall explain the purpose of a required document when the recorded official information supports it. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks why a document is needed. |
| Expected system behaviour | The assistant links the document to the documented condition or step it supports. |
| Expected outcome | The citizen understands the document's role. |
| Alternative or failure behaviour | If the official information gives no reason, the assistant says that the reason is not stated. |
| Priority | Should Have |
| Decision status | Confirmed Scope |
| Vision | Sections 7.5, 12.3 |
| Business rules | BR-004 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a recorded purpose, then it is explained.
2. Given no recorded purpose, then the assistant does not invent one.

#### FR-DOC-003 — Explain document conditions

| Field | Detail |
|---|---|
| Description | The system shall explain recorded conditions that apply to a document. |
| Actor | Citizen |
| Trigger or precondition | A document has a recorded condition such as issuing authority, validity, format or applicability to certain applicants. |
| Expected system behaviour | The assistant states the condition together with the document. |
| Expected outcome | The citizen prepares the document in the required form. |
| Alternative or failure behaviour | If it is unclear whether the condition applies to the citizen, the assistant says what decides it. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 8.1, 7.5 |
| Business rules | BR-004 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a document required only for some applicants, then that limit is stated.
2. Given a recorded validity or issuing authority, then it is mentioned when the document is explained.

#### FR-DOC-004 — Identify documents the citizen does not yet have

| Field | Detail |
|---|---|
| Description | The system shall let the citizen say which required documents they already have and identify the ones still missing. |
| Actor | Citizen |
| Trigger or precondition | The document list has been explained and the citizen wants to check readiness. |
| Expected system behaviour | The assistant goes through the list, accepts the citizen's answers and summarises what is missing. |
| Expected outcome | The citizen has a personal list of remaining documents. |
| Alternative or failure behaviour | If the citizen is unsure about a document, it is treated as not confirmed. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 18.2, 18.1 |
| Business rules | BR-012, BR-013 |
| Dependencies and open questions | See OQ-023. |

**Acceptance criteria**

1. Given the citizen says a document is not available, then it appears in the missing list.
2. Given the check is complete, then the assistant says it relies only on the citizen's statements.

#### FR-DOC-005 — Present a preparation checklist

| Field | Detail |
|---|---|
| Description | The system shall present the required documents as an ordered preparation checklist. |
| Actor | Citizen |
| Trigger or precondition | Document guidance is complete or the citizen asks for a summary. |
| Expected system behaviour | The assistant speaks a short checklist. A written copy is offered only through an approved channel. |
| Expected outcome | The citizen has a clear list to act on. |
| Alternative or failure behaviour | If no written channel is approved, the spoken checklist can be repeated at a pace that suits the citizen. |
| Priority | Should Have |
| Decision status | Confirmed Scope |
| Vision | Sections 18.2, 21.1 |
| Business rules | BR-013 |
| Dependencies and open questions | See OQ-009, OQ-022. |

**Acceptance criteria**

1. Given a checklist is requested, then it contains every required document discussed.
2. Given no written channel is approved, then no written copy is promised.

#### FR-DOC-006 — Explain uncertain document requirements

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when a document requirement is uncertain. |
| Actor | Citizen |
| Trigger or precondition | The document list or a document condition is incomplete, unverified or conflicting. |
| Expected system behaviour | The assistant says which requirement is uncertain and where to check it officially. |
| Expected outcome | The citizen does not rely on an incomplete list as final. |
| Alternative or failure behaviour | If the whole list is unavailable, the assistant says so and gives the official channel. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 20.1 |
| Business rules | BR-006, BR-007, BR-048 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given an unverified list, then the assistant says it may be incomplete.
2. Given a conflict between sources, then the conflict is mentioned.
3. Given only one document requirement is uncertain, then the confirmed requirements are still explained.

#### FR-DOC-007 — Avoid implying document verification

| Field | Detail |
|---|---|
| Description | The system shall state that it does not check, validate or verify documents. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks whether their documents are valid, or a readiness summary is given. |
| Expected system behaviour | The assistant says that only the responsible authority or institution can verify documents. |
| Expected outcome | The citizen does not treat the checklist as verification. |
| Alternative or failure behaviour | If the citizen offers to send or read out a document, the assistant declines and explains why. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 24, 18.4 |
| Business rules | BR-010, BR-013 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given the citizen asks whether a certificate is valid, then the assistant says that it cannot verify it.
2. Given a readiness summary, then it contains no statement that documents are verified or accepted.

### 6.9 Application Procedure Guidance

**Area status:** Confirmed Scope. Explaining official steps and channels. Submission is out of scope.

#### FR-APPLY-001 — Explain application steps in order

| Field | Detail |
|---|---|
| Description | The system shall explain the recorded application steps for a scheme in their documented order. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks how to apply or reaches that stage. |
| Expected system behaviour | The assistant explains one step at a time and lets the citizen pause, repeat or go back. |
| Expected outcome | The citizen understands the sequence. |
| Alternative or failure behaviour | If the procedure is not recorded, FR-APPLY-006 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 7.5 |
| Business rules | BR-004, BR-008 |
| Dependencies and open questions | See OQ-001. |

**Acceptance criteria**

1. Given a recorded procedure, then the steps are explained in the recorded order.
2. Given the citizen asks to repeat a step, then that step is repeated.
3. Given one step is not verified, then that step is described as not confirmed and the remaining order is preserved.

#### FR-APPLY-002 — Explain where to apply

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen the official place or portal where an application is made. |
| Actor | Citizen |
| Trigger or precondition | Application guidance is given. |
| Expected system behaviour | The assistant names the recorded official channel and whether it is online, at an office or through an institution. |
| Expected outcome | The citizen knows where to go. |
| Alternative or failure behaviour | If the channel is not verified, the assistant says that it is not confirmed. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 7.5, 8.1 |
| Business rules | BR-004, BR-008 |
| Dependencies and open questions | See OQ-022. |

**Acceptance criteria**

1. Given a recorded official channel, then it is named.
2. Given a channel that is not official, then it is not given as the place to apply.

#### FR-APPLY-003 — Identify the responsible authority

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen which department or authority administers the scheme. |
| Actor | Citizen |
| Trigger or precondition | Application guidance is given or the citizen asks whom to contact. |
| Expected system behaviour | The assistant names the recorded authority and any recorded official contact route. |
| Expected outcome | The citizen knows which body is responsible. |
| Alternative or failure behaviour | If the authority is not recorded, the assistant says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 11.2, 20.1 |
| Business rules | BR-004 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a recorded authority, then it is named during application guidance.
2. Given the authority is named, then no relationship between it and JANSAHAAYAK is implied.

#### FR-APPLY-004 — Explain verified deadlines

| Field | Detail |
|---|---|
| Description | The system shall state an application deadline only when it is recorded as verified. |
| Actor | Citizen |
| Trigger or precondition | A deadline is relevant or requested. |
| Expected system behaviour | The assistant gives the deadline, the period it relates to and the advice to check the official channel, because dates can change. |
| Expected outcome | The citizen has a deadline they can check. |
| Alternative or failure behaviour | If the deadline is unknown, unverified or past, the assistant says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 7.5, 20.4 |
| Business rules | BR-006, BR-022, BR-033, BR-034 |
| Dependencies and open questions | The state of the application period is covered by FR-APPLY-008. See OQ-012, OQ-038. |

**Acceptance criteria**

1. Given a verified deadline, then the date and the period it applies to are stated.
2. Given a deadline that has passed, then it is not presented as upcoming.
3. Given an unverified deadline, then no date is stated as fact.
4. Given a deadline from an earlier academic year, then it is not given as the date for the current year.

#### FR-APPLY-005 — Explain institutional and verification steps

| Field | Detail |
|---|---|
| Description | The system shall explain documented steps carried out by an institution or authority after or during an application. |
| Actor | Citizen |
| Trigger or precondition | The procedure includes such steps. |
| Expected system behaviour | The assistant says who performs the step, when it occurs in the sequence and what the citizen must do, if anything. |
| Expected outcome | The citizen knows the application may not be finished when the form is submitted. |
| Alternative or failure behaviour | If responsibility for a step is unclear, the assistant says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 7.5 |
| Business rules | BR-004 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a recorded institutional verification step, then it is mentioned with the body responsible.
2. Given the explanation, then no processing time is stated unless it is officially recorded.

#### FR-APPLY-006 — Handle changed or unavailable procedures

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when the recorded application procedure is unavailable, outdated or under review. |
| Actor | Citizen |
| Trigger or precondition | The procedure record is missing, marked outdated or marked for review. |
| Expected system behaviour | The assistant says that the procedure cannot be confirmed and gives the official channel. |
| Expected outcome | The citizen does not follow an old procedure as if it were current. |
| Alternative or failure behaviour | If the official channel is also unconfirmed, the assistant names the responsible authority only, where that is verified. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 20.4 |
| Business rules | BR-006, BR-022 |
| Dependencies and open questions | See OQ-012. |

**Acceptance criteria**

1. Given a procedure marked for review, then it is not described as current.
2. Given no procedure, then the assistant does not construct one.

#### FR-APPLY-007 — Decline to submit applications

| Field | Detail |
|---|---|
| Description | The system shall decline a request to submit an application for the citizen and refer them to the official channel. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks JANSAHAAYAK to apply, fill in a government form, sign in to an official portal or check the status of an official application. |
| Expected system behaviour | The assistant says that it cannot do this and explains how to proceed through the official channel. |
| Expected outcome | The citizen understands that they must apply officially. |
| Alternative or failure behaviour | If the citizen cannot use the official channel, the assistant names recorded official alternatives, or says that none is recorded. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 14.1, 24, 20.1 |
| Business rules | BR-008 |
| Dependencies and open questions | V1 is link-only (DEC-011). No authorized integration exists. |

**Acceptance criteria**

1. Given a request to submit, then no application data is collected for submission.
2. Given a request to submit, then the official channel is given.
3. Given a request to sign in to a portal or to check an application status, then the assistant declines and asks for no portal user name, password or one-time code.

#### FR-APPLY-008 — Explain the state of the application period

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen whether the recorded application period is open, ended, continuous, announced for the future, not announced or unknown. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks when or whether they can apply, or application guidance is given. |
| Expected system behaviour | The state is explained with the academic year or period and the verified dates, where they exist. |
| Expected outcome | The citizen knows whether to act now, prepare or check officially. |
| Alternative or failure behaviour | If the state cannot be confirmed, the assistant says so and gives the official channel. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 11.2, 20.1, 20.4 |
| Business rules | BR-022, BR-034 |
| Dependencies and open questions | FR-APPLY-004 covers the statement of verified deadlines. See OQ-012, OQ-038, OQ-049. |

**Acceptance criteria**

1. Given the opening date is in the future, then the assistant says that applications are not yet open and gives the verified date.
2. Given a continuous period, then no closing date is invented.
3. Given dates are not announced, then the assistant says so and does not predict them from earlier years.
4. Given the period has ended, then documents may still be explained, but the scheme is not presented as a current opportunity.

### 6.10 Official Source Management

**Area status:** Confirmed Scope. Recording official sources and linking them to scheme details.

#### FR-SOURCE-001 — Record identifiable official sources

| Field | Detail |
|---|---|
| Description | The system shall record the official source behind each item of scheme information. |
| Actor | Admin |
| Trigger or precondition | The Admin adds or updates scheme information. |
| Expected system behaviour | The source record identifies the publication or page, the issuing authority and where it was found. |
| Expected outcome | Any reviewer can find the source again. |
| Alternative or failure behaviour | If no source is given, the information stays marked unverified. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 13.2 |
| Business rules | BR-004 |
| Dependencies and open questions | The exact source fields belong to later specification. The register of sources is covered by FR-PIPE-001. |

**Acceptance criteria**

1. Given scheme information with a source, then the issuing authority and source location are visible.
2. Given scheme information without a source, then it cannot be marked verified.

#### FR-SOURCE-002 — Associate each detail with its supporting source

| Field | Detail |
|---|---|
| Description | The system shall link eligibility, benefit, document, procedure and deadline information to the source that supports it. |
| Actor | Admin |
| Trigger or precondition | Scheme information is recorded. |
| Expected system behaviour | Each of these kinds of information can refer to its own source, because one scheme may rely on several. |
| Expected outcome | A reviewer can see which source supports which detail. |
| Alternative or failure behaviour | If a detail has no linked source, it is shown as unsupported. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 7.1 |
| Business rules | BR-004 |
| Dependencies and open questions | Evidence links for collected information are covered by FR-PIPE-038. |

**Acceptance criteria**

1. Given a scheme with two sources, then each detail shows which source supports it.
2. Given a detail without a source, then it is identifiable as unsupported.

#### FR-SOURCE-003 — Record publication and update dates

| Field | Detail |
|---|---|
| Description | The system shall record the publication date and update date of a source where they are available. |
| Actor | Admin |
| Trigger or precondition | A source is added or reviewed. |
| Expected system behaviour | Known dates are recorded; an unavailable date is recorded as not available. |
| Expected outcome | Reviewers can judge how current a source is. |
| Alternative or failure behaviour | If a date is uncertain, it is recorded as uncertain and not guessed. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 20.1 |
| Business rules | BR-022 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a source with a printed date, then that date is visible on the source record.
2. Given a source without a date, then the record says the date is not available.

#### FR-SOURCE-004 — Show the verification status of information

| Field | Detail |
|---|---|
| Description | The system shall show whether each item of scheme information is verified, unverified, outdated or conflicting. |
| Actor | Admin |
| Trigger or precondition | Scheme information is viewed by the Admin or used for citizen guidance. |
| Expected system behaviour | A visible status accompanies the information and determines how it may be presented to citizens. |
| Expected outcome | Verified information cannot be confused with other information. |
| Alternative or failure behaviour | If no status has been set, the information is treated as unverified. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 20.1 |
| Business rules | BR-006, BR-007 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given new information, then its initial status is unverified.
2. Given any item, then exactly one current status is shown.
3. Given no status has been recorded, then the information is shown and treated as unverified.

#### FR-SOURCE-005 — Trace guidance back to its sources

| Field | Detail |
|---|---|
| Description | The system shall let the Admin identify the scheme information and sources used in recorded guidance. |
| Actor | Admin |
| Trigger or precondition | The Admin reviews a retained assistance record or Case File. |
| Expected system behaviour | The record shows which scheme information was relied on and its source references as they stood when the guidance was given. |
| Expected outcome | A wrong or disputed answer can be investigated. |
| Alternative or failure behaviour | If traceability is incomplete, the record shows that. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 8.2, 22.2 |
| Business rules | BR-004, BR-020 |
| Dependencies and open questions | Applies only to retained records. See OQ-007. |

**Acceptance criteria**

1. Given recorded guidance, then the schemes discussed and their sources can be identified.
2. Given scheme information changed after the call, then the record still shows what was used at the time.
3. Given the sources used cannot be established for a record, then the record states that traceability is incomplete.

#### FR-SOURCE-006 — Handle missing or unavailable source documents

| Field | Detail |
|---|---|
| Description | The system shall let the Admin mark a source as missing or unavailable and see the scheme information affected. |
| Actor | Admin |
| Trigger or precondition | A recorded source cannot be found or opened during a review. |
| Expected system behaviour | The source is marked unavailable with the date observed, and the information relying on it is flagged for review. |
| Expected outcome | Lost evidence is visible and does not go unnoticed. |
| Alternative or failure behaviour | If another official source supports the information, it can be linked instead. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 20.1, 14.3 |
| Business rules | BR-004, BR-006, BR-037 |
| Dependencies and open questions | Whether information stays usable while its source is unavailable depends on the reverification policy. The possible statuses are in FR-SOURCE-007. See OQ-011, OQ-023. |

**Acceptance criteria**

1. Given a source is marked unavailable, then the scheme information relying on it appears as needing review.
2. Given the source is marked unavailable, then its earlier reference is preserved.
3. Given a source is only temporarily unavailable, then the affected information is not treated as reconfirmed or as withdrawn.

#### FR-SOURCE-007 — Record the status of a source

| Field | Detail |
|---|---|
| Description | The system shall show for each source whether it is available, temporarily unavailable, permanently unavailable, moved or no longer sufficient as evidence. |
| Actor | Admin |
| Trigger or precondition | A source is checked, or a failure is recorded. |
| Expected system behaviour | The status is shown with its date, the reason and the last successful collection or check. A single failure does not make a source permanently unavailable. |
| Expected outcome | The Admin can tell a short outage from a lost source. |
| Alternative or failure behaviour | If the cause is not known, the status is "temporarily unavailable – cause unknown" until it is reviewed. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.4 |
| Business rules | BR-037 |
| Dependencies and open questions | FR-SOURCE-006 covers the effect on scheme information, and FR-PIPE-011 covers failed collection. See OQ-034, OQ-049. |

**Acceptance criteria**

1. Given one failed check, then the source is not shown as permanently unavailable.
2. Given the Admin records a source as permanently unavailable, then a reason is required and every detail relying on it is listed for review.
3. Given a source becomes available again, then the details relying on it are not treated as reverified until they are reviewed.

#### FR-SOURCE-008 — Update a moved source or broken link

| Field | Detail |
|---|---|
| Description | The system shall let the Admin replace the location of a moved source while keeping the earlier location in its history. |
| Actor | Admin |
| Trigger or precondition | A page or document has a new official address, or a link is broken or expired. |
| Expected system behaviour | The new location is recorded with the basis for treating it as the same official source. Details that rely on it are listed for review. |
| Expected outcome | References work again without loss of provenance. |
| Alternative or failure behaviour | If no official replacement can be found, the link is marked unavailable and is no longer given to citizens as working. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 13.2 |
| Business rules | BR-004, BR-025, BR-039 |
| Dependencies and open questions | See OQ-049. |

**Acceptance criteria**

1. Given a new location, then the earlier location and the date of change remain visible.
2. Given a new location without a stated basis, when saving is attempted, then it is refused.
3. Given a link is marked broken, then the assistant does not give it as a working link.

#### FR-SOURCE-009 — Pause automated collection after a source changes its structure

| Field | Detail |
|---|---|
| Description | The system shall pause automated collection from a source when its structure, document format or way of downloading no longer matches what is expected. |
| Actor | Admin |
| Trigger or precondition | Automated collection is in use and the expected content cannot be recognised. |
| Expected system behaviour | Collection pauses for that source, the Admin is informed, and manual checking is requested. It resumes only after the Admin confirms that collection works again. |
| Expected outcome | A changed website does not lead to wrong or silently missing updates. |
| Alternative or failure behaviour | If it is unclear whether the structure or the content changed, the collection is treated as failed. |
| Priority | Should Have |
| Decision status | Requires Validation |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.4 |
| Business rules | BR-026, BR-037 |
| Dependencies and open questions | Applies only if automated retrieval is approved. See OQ-030, OQ-034, OQ-049. |

**Acceptance criteria**

1. Given a page that can be reached but does not contain the expected content, then the result is not recorded as "no change".
2. Given collection is paused, then the last successful collection date stays unchanged and the pause is visible.
3. Given the Admin confirms that collection works again, then the next result is shown for review before it is relied on.

#### FR-SOURCE-010 — Record a source as insufficient evidence

| Field | Detail |
|---|---|
| Description | The system shall let the Admin record that a source no longer supports a scheme detail sufficiently. |
| Actor | Admin |
| Trigger or precondition | A source is available, but its content has been shortened, replaced, become unclear or no longer contains the fact. |
| Expected system behaviour | The affected link between source and detail is marked insufficient, with the reason. Other details supported by the same source are not affected. |
| Expected outcome | An available but unhelpful source is not counted as support. |
| Alternative or failure behaviour | If no other sufficient source exists, the detail loses its verified status. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 14.3 |
| Business rules | BR-004, BR-032 |
| Dependencies and open questions | See OQ-049. |

**Acceptance criteria**

1. Given a detail's only source is marked insufficient, then the detail is no longer verified.
2. Given another sufficient official source supports the detail, then its status can be kept after review.
3. Given the mark, then the reason and date are visible.

### 6.11 Scheme Information Verification

**Area status:** Confirmed Scope. Review, status, conflicts and reverification. The interval and the conflict procedure are proposed.

#### FR-VERIFY-001 — Review scheme information against its source

| Field | Detail |
|---|---|
| Description | The system shall let the Admin review scheme information next to its recorded source reference. |
| Actor | Admin |
| Trigger or precondition | The Admin opens an item for review. |
| Expected system behaviour | The information, its source references, its current status and its last review are presented together. |
| Expected outcome | The Admin can make an informed verification decision. |
| Alternative or failure behaviour | If the source is unavailable, FR-SOURCE-006 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 20.1 |
| Business rules | BR-004, BR-006, BR-019, BR-023 |
| Dependencies and open questions | See OQ-012. |

**Acceptance criteria**

1. Given an item under review, then its source reference and current status are visible with it.
2. Given an item that was reviewed before, then the date and outcome of its last review are visible; otherwise "not yet reviewed" is shown.
3. Given the item has no source reference, then the gap is shown and the item cannot be marked verified.
4. Given the source is recorded as unavailable, then this is shown before a verification outcome can be recorded.
5. Given a person who is not signed in as Admin, then the review cannot be opened.

#### FR-VERIFY-002 — Record a verification outcome

| Field | Detail |
|---|---|
| Description | The system shall record the outcome of each verification review. |
| Actor | Admin |
| Trigger or precondition | The Admin completes a review. |
| Expected system behaviour | The outcome (verified, unverified, outdated or conflicting) and any note are recorded, and the visible status changes accordingly. |
| Expected outcome | The current status always follows from a recorded decision. |
| Alternative or failure behaviour | If the review is abandoned, the earlier status remains. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 13.2 |
| Business rules | BR-006 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a completed review, then its outcome is visible in the review history.
2. Given an abandoned review, then the status has not changed.
3. Given information that has not been reviewed by a person, then it is not marked verified.

#### FR-VERIFY-003 — Record review dates

| Field | Detail |
|---|---|
| Description | The system shall record the date of each verification review. |
| Actor | Admin |
| Trigger or precondition | A verification outcome is recorded. |
| Expected system behaviour | The date is kept with the outcome and the latest review date is shown with the information. |
| Expected outcome | The age of verification is visible. |
| Alternative or failure behaviour | If an item has never been reviewed, it shows that. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 14.4 |
| Business rules | BR-022 |
| Dependencies and open questions | See OQ-012. |

**Acceptance criteria**

1. Given a completed review, then its date is shown.
2. Given an item never reviewed, then "not yet reviewed" or an equivalent is shown.

#### FR-VERIFY-004 — Flag information due for scheduled reverification

| Field | Detail |
|---|---|
| Description | The system shall flag active scheme information that has not been reviewed within the approved review interval. |
| Actor | Admin |
| Trigger or precondition | The time since the last review exceeds the approved interval. |
| Expected system behaviour | The item is listed as due for review. The proposed interval is 30 days. |
| Expected outcome | Ageing information is brought to the Admin's attention. |
| Alternative or failure behaviour | If the review is not done, the item remains flagged; a flag alone does not alter the recorded facts. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Sections 20.4, 26.1 |
| Business rules | BR-022, BR-037 |
| Dependencies and open questions | The 30-day interval is a proposed operational target, not a commitment or a guarantee of currency. See OQ-012. |

**Acceptance criteria**

1. Given an active item whose last review is older than the approved interval, then it is listed as due.
2. Given the item is reviewed, then it is no longer listed as due.
3. Given the source could not be checked, then the item remains listed as due.

#### FR-VERIFY-005 — Trigger review after a reported change

| Field | Detail |
|---|---|
| Description | The system shall let the Admin mark scheme information for immediate review when a change is identified. |
| Actor | Admin |
| Trigger or precondition | A new notification, or a change in deadline, benefits, eligibility or scheme status, becomes known. |
| Expected system behaviour | The affected information is marked for review with the reason. |
| Expected outcome | A known change is acted on outside the scheduled cycle. |
| Alternative or failure behaviour | If the affected details are not clear, the whole scheme is marked. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Section 20.4 |
| Business rules | BR-022 |
| Dependencies and open questions | How changes become known is a manual activity unless another method is approved. See OQ-012. |

**Acceptance criteria**

1. Given the Admin marks an item, then it appears as needing review with its reason.
2. Given an item is marked for review, then citizens are not given the affected detail as confirmed current information.

#### FR-VERIFY-006 — Keep a history of changed information

| Field | Detail |
|---|---|
| Description | The system shall preserve the earlier value and the date of change when verified scheme information is changed. |
| Actor | Admin |
| Trigger or precondition | The Admin changes information that had been verified. |
| Expected system behaviour | The earlier value, the new value and the date are kept and can be viewed. |
| Expected outcome | Changes can be reviewed, and past guidance can be understood. |
| Alternative or failure behaviour | If the change is cancelled, no history entry is created. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 20.1, 20.4 |
| Business rules | BR-020 |
| Dependencies and open questions | Whole versions and the person responsible for each change are covered by FR-PIPE-053 and FR-PIPE-054. See OQ-007, OQ-023. |

**Acceptance criteria**

1. Given a verified amount is changed, then the earlier amount and the change date can be viewed.
2. Given verified information is changed, then it is not shown as verified until it is reviewed again.

#### FR-VERIFY-007 — Record conflicting official sources

| Field | Detail |
|---|---|
| Description | The system shall let the Admin record a conflict between official sources while keeping every conflicting reference. |
| Actor | Admin |
| Trigger or precondition | Two or more official sources disagree on the same detail. |
| Expected system behaviour | The conflict, the affected detail and all references are recorded, and the detail is marked conflicting. |
| Expected outcome | The conflict is visible and no source is silently dropped. |
| Alternative or failure behaviour | If it is later found not to be a conflict, the reason is recorded. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 20.3 |
| Business rules | BR-007, BR-023 |
| Dependencies and open questions | The step-by-step procedure is proposed; transparent handling is a confirmed principle. See OQ-011. |

**Acceptance criteria**

1. Given a conflict is recorded, then all conflicting references remain visible.
2. Given a conflict is open, then the detail's status is conflicting and not verified.

#### FR-VERIFY-008 — Refer unresolved conflicts for human decision

| Field | Detail |
|---|---|
| Description | The system shall keep an unresolved source conflict as a pending action until the Admin records a resolution. |
| Actor | Admin |
| Trigger or precondition | A source conflict has been recorded. |
| Expected system behaviour | The conflict stays visible as pending. A resolution records the decision, its basis and the updated information. |
| Expected outcome | Conflicts are resolved by a person and not by the assistant. |
| Alternative or failure behaviour | If it cannot be resolved, it stays open and citizens are told about the uncertainty. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Section 20.3 |
| Business rules | BR-007, BR-023 |
| Dependencies and open questions | See OQ-011. |

**Acceptance criteria**

1. Given an open conflict, then it appears among pending actions.
2. Given a resolution is recorded, then its basis is visible.
3. Given no recorded resolution, then the assistant does not choose one value.

#### FR-VERIFY-009 — Prevent unverified information being presented as confirmed

| Field | Detail |
|---|---|
| Description | The system shall present a scheme detail to citizens as confirmed only when its status is verified. |
| Actor | Citizen |
| Trigger or precondition | The assistant is about to use a scheme detail. |
| Expected system behaviour | Details that are unverified, outdated or conflicting are either withheld or explicitly qualified. |
| Expected outcome | Citizens can rely on the difference between confirmed and unconfirmed information. |
| Alternative or failure behaviour | If the status cannot be determined, the detail is treated as unverified. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 20.1 |
| Business rules | BR-006 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given an unverified detail, when the citizen asks about it, then it is not stated as confirmed.
2. Given a detail's status changes from verified to another status, then later calls no longer state it as confirmed.

### 6.12 Service-Readiness Case File Management

**Area status:** Confirmed Scope. The concept, the PDF form and the delivery routes are confirmed. Contents and reference number are proposed. FR-CASE-009 is withdrawn.

#### FR-CASE-001 — Create a Service-Readiness Case File

| Field | Detail |
|---|---|
| Description | The system shall create a Service-Readiness Case File for an assistance journey when the citizen has consented to its retention. |
| Actor | Citizen |
| Trigger or precondition | A journey has produced guidance worth recording and consent has been given. |
| Expected system behaviour | A Case File is opened and identified as a JANSAHAAYAK assistance record. |
| Expected outcome | The journey has a structured record. |
| Alternative or failure behaviour | If consent is refused, FR-CASE-014 applies. If creation fails, FR-ERROR-008 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 18.1, 14.1, 19 |
| Business rules | BR-011, BR-013, BR-024 |
| Dependencies and open questions | The consent mechanism, contents and lifecycle are not final. See OQ-006, OQ-016, OQ-017. |

**Acceptance criteria**

1. Given consent and a journey with guidance, then a Case File exists after the journey.
2. Given no consent, then no retained Case File is created.

#### FR-CASE-002 — Associate the Case File with its assistance journey

| Field | Detail |
|---|---|
| Description | The system shall link each Case File to the assistance journey it summarises. |
| Actor | Admin |
| Trigger or precondition | A Case File is created. |
| Expected system behaviour | The Case File can be traced to the interactions that belong to the same journey. |
| Expected outcome | The Case File reflects one identifiable journey. |
| Alternative or failure behaviour | If an interaction cannot be linked reliably, it is kept separate. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 18.1, 18.2 |
| Business rules | BR-011 |
| Dependencies and open questions | The exact relationship between assistance records and Case Files needs definition. See OQ-017. |

**Acceptance criteria**

1. Given a Case File, then the originating interaction can be identified.
2. Given two unrelated journeys, then their contents are not combined in one Case File.

#### FR-CASE-003 — Record the stated need and relevant schemes

| Field | Detail |
|---|---|
| Description | The system shall record the citizen's stated requirement and the schemes identified as possibly relevant in the Case File. |
| Actor | Citizen |
| Trigger or precondition | A consented Case File exists and discovery has taken place. |
| Expected system behaviour | The requirement is summarised and each scheme is listed as possibly relevant. |
| Expected outcome | The record shows what was asked and what was identified. |
| Alternative or failure behaviour | If no scheme was identified, that result is recorded. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Section 18.2 |
| Business rules | BR-012, BR-013, BR-052 |
| Dependencies and open questions | Contents are conceptual in the vision and need approval. See OQ-016. |

**Acceptance criteria**

1. Given discovery identified two schemes, then both are listed.
2. Given no scheme was found, then the Case File says so.

#### FR-CASE-004 — Record eligibility guidance discussed

| Field | Detail |
|---|---|
| Description | The system shall record the eligibility guidance discussed, separating conditions that appeared satisfied, did not appear satisfied or could not be determined. |
| Actor | Citizen |
| Trigger or precondition | Eligibility guidance was given in a consented journey. |
| Expected system behaviour | Each condition discussed is recorded in its group with the label "guidance based on the citizen's statements". |
| Expected outcome | The record matches what the citizen was told. |
| Alternative or failure behaviour | If guidance changed after a correction, the final version is recorded. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Section 18.2 |
| Business rules | BR-005, BR-013 |
| Dependencies and open questions | See OQ-016. |

**Acceptance criteria**

1. Given eligibility guidance, then the recorded groups match those spoken.
2. Given the recorded guidance, then it contains no statement of official eligibility.

#### FR-CASE-005 — Record missing eligibility information

| Field | Detail |
|---|---|
| Description | The system shall record the eligibility information that remained missing. |
| Actor | Citizen |
| Trigger or precondition | One or more conditions could not be assessed. |
| Expected system behaviour | The missing facts are listed with the related condition. |
| Expected outcome | The citizen can be told what to find out. |
| Alternative or failure behaviour | If nothing is missing, the Case File says so. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Section 18.2 |
| Business rules | BR-011, BR-012, BR-013 |
| Dependencies and open questions | See OQ-016. |

**Acceptance criteria**

1. Given an undetermined condition, then its missing fact is listed with that condition.
2. Given no information is missing, then the Case File says so and the entry is not left blank.
3. Given a missing fact is supplied later in the same journey, then it is no longer listed as missing.
4. Given the citizen chose not to give a fact, then it is recorded only as not provided and no reason is inferred.
5. Given the citizen declined retention, then no missing information is recorded in a retained Case File.

#### FR-CASE-006 — Record required documents and readiness

| Field | Detail |
|---|---|
| Description | The system shall record the required documents discussed and which of them the citizen said are available or missing. |
| Actor | Citizen |
| Trigger or precondition | Document guidance was given in a consented journey. |
| Expected system behaviour | The documents are listed with the citizen's own statement on availability. |
| Expected outcome | The Case File shows preparedness as stated by the citizen. |
| Alternative or failure behaviour | If availability was not discussed, it is recorded as not known. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Section 18.2 |
| Business rules | BR-013 |
| Dependencies and open questions | See OQ-016. |

**Acceptance criteria**

1. Given a document the citizen said is missing, then it is listed as missing.
2. Given any document entry, then it is not described as verified.

#### FR-CASE-007 — Record application guidance and official sources

| Field | Detail |
|---|---|
| Description | The system shall record the application guidance given together with the official source references relied on. |
| Actor | Citizen |
| Trigger or precondition | Application guidance was given in a consented journey. |
| Expected system behaviour | The official channel, the main steps explained and the source references are included. |
| Expected outcome | The record can be checked against official sources. |
| Alternative or failure behaviour | If a source reference is missing, the gap is visible. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Section 18.2 |
| Business rules | BR-004, BR-006, BR-013 |
| Dependencies and open questions | See OQ-016. |

**Acceptance criteria**

1. Given application guidance, then the official channel is recorded, or its absence is stated.
2. Given application guidance, then at least one source reference is recorded, or the gap is visible.
3. Given the recorded steps, when compared with the guidance given, then they are the same steps in the same order.
4. Given a procedure or deadline was described as unconfirmed, then the Case File also records it as unconfirmed.
5. Given the recorded guidance, then nothing in it states or implies that an application was submitted.

#### FR-CASE-008 — Record pending actions

| Field | Detail |
|---|---|
| Description | The system shall record the actions that remain for the citizen. |
| Actor | Citizen |
| Trigger or precondition | A consented journey ends with something still to do. |
| Expected system behaviour | Each action says what the citizen needs to do and, where known, through which official channel. |
| Expected outcome | Next steps are clear to whoever reads the record. |
| Alternative or failure behaviour | If there are none, the Case File says so. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Section 18.2 |
| Business rules | BR-013 |
| Dependencies and open questions | See OQ-016. |

**Acceptance criteria**

1. Given a missing document and an application still to be made, then both appear as actions for the citizen.
2. Given nothing remains to be done, then the Case File states that there are no pending actions.
3. Given an action is recorded as completed, then it is no longer listed as pending and its completion date is visible.
4. Given any action, then it is recorded as something for the citizen to do and not as something JANSAHAAYAK will do.

#### FR-CASE-009 — Record human escalation details

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | FR-RECORD-002 (records that the assistant could not answer) |
| Former description | The system shall show in the Case File whether human assistance was requested, and its current status. |
| Former priority and status | Should Have; Proposed |
| Former vision reference | Sections 18.2, 17.3 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given a request whose status changes, then the Case File shows the new status and its date. 2. Given human assistance was requested, then the reason recorded under FR-HUMAN-004 is visible in the Case File. 3. Given no request was made, then the Case File does not show a pending or past request. 4. Given the citizen could not be reached, then the Case File does not show the request as resolved. |

#### FR-CASE-010 — Update an existing Case File

| Field | Detail |
|---|---|
| Description | The system shall let a Case File be updated when its journey continues or is corrected. |
| Actor | Admin |
| Trigger or precondition | A later permitted interaction or a correction adds information. |
| Expected system behaviour | New information is added with its date, and earlier guidance remains distinguishable from later guidance. |
| Expected outcome | The Case File reflects the latest state without hiding what came before. |
| Alternative or failure behaviour | If the update fails, the earlier content is unchanged. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.1, 13.2, 18.3 |
| Business rules | BR-011 |
| Dependencies and open questions | Updates from a new call depend on caller recognition being approved. See OQ-008, OQ-016. |

**Acceptance criteria**

1. Given an update, then its date is visible.
2. Given guidance changed, then the earlier and later guidance can be told apart.

#### FR-CASE-011 — Provide a unique reference number

| Field | Detail |
|---|---|
| Description | The system shall give each retained Case File a unique reference number that can be communicated to the citizen. |
| Actor | Citizen |
| Trigger or precondition | A Case File is retained. |
| Expected system behaviour | The reference is spoken clearly and repeated on request. It does not contain personal information. |
| Expected outcome | The citizen can refer to the journey later. |
| Alternative or failure behaviour | If a reference cannot be issued, the citizen is not given an invalid one. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Sections 18.3, 13.3 |
| Business rules | BR-013, BR-018 |
| Dependencies and open questions | The vision proposes this but does not list it among decisions P1–P9. DEC-004 includes sending it by WhatsApp, but its form and lifecycle are still open. See OQ-009, OQ-016. |

**Acceptance criteria**

1. Given two Case Files, then their references differ.
2. Given a reference, then it contains no name, phone number or identity number.
3. Given a reference is communicated, then it is described as a JANSAHAAYAK reference and not a government application number.

#### FR-CASE-012 — Retrieve a Case File with authorization

| Field | Detail |
|---|---|
| Description | The system shall let only an authorized person retrieve a Case File. |
| Actor | Admin |
| Trigger or precondition | The Admin looks for a Case File. |
| Expected system behaviour | A signed-in Admin can find and open it. Anyone else is refused. The one exception is the citizen's own delivered PDF under FR-NOTIFY-006 or FR-WA-013. |
| Expected outcome | Case Files are available for assistance and not exposed. |
| Alternative or failure behaviour | If it is not found, that is stated without revealing other records. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 19.1 |
| Business rules | BR-012, BR-019, BR-043 |
| Dependencies and open questions | Asking for an earlier Case File by phone is covered by FR-RECORD-004 and is not a confirmed capability. See OQ-008, OQ-016, OQ-043, OQ-054. |

**Acceptance criteria**

1. Given a signed-in Admin, then an existing Case File can be opened.
2. Given a person who is not signed in and has no valid Case File link, then no Case File content is shown.
3. Given a caller asks for a Case File by phone, then FR-RECORD-004 and FR-RECORD-014 apply before anything is disclosed.
4. Given access is refused, then the reply does not say whether the Case File exists.

#### FR-CASE-013 — Identify incomplete Case Files

| Field | Detail |
|---|---|
| Description | The system shall mark a Case File as incomplete when its journey ended before guidance was finished. |
| Actor | Admin |
| Trigger or precondition | The call was interrupted, or a required step was not reached. |
| Expected system behaviour | The Case File shows that it is incomplete and which stage was reached. |
| Expected outcome | Nobody mistakes partial guidance for a complete summary. |
| Alternative or failure behaviour | If completeness cannot be determined, it is shown as incomplete. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 18.2, 13.2 |
| Business rules | BR-013 |
| Dependencies and open questions | See OQ-016, OQ-023. |

**Acceptance criteria**

1. Given a dropped call with consent, then the Case File is marked incomplete.
2. Given an incomplete Case File, then the last stage reached is visible.

#### FR-CASE-014 — Continue when record retention is declined

| Field | Detail |
|---|---|
| Description | The system shall let a citizen who declines optional record retention continue to receive basic information without a retained Case File. |
| Actor | Citizen |
| Trigger or precondition | The citizen declines retention of optional records. |
| Expected system behaviour | The assistant continues the informational journey and explains that no reference, written copy Case File PDF or later continuation will be available. |
| Expected outcome | Declining a record does not mean losing basic help. |
| Alternative or failure behaviour | If a requested function needs retained information, such as a written copy, the assistant explains why. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Sections 19.2, 18.1 |
| Business rules | BR-011, BR-012 |
| Dependencies and open questions | The vision says "where feasible". Which functions need retained information is explained under FR-CONSENT-016. See OQ-006, OQ-020. |

**Acceptance criteria**

1. Given refusal, when the citizen asks about a scheme, then guidance is still given.
2. Given refusal, when the call ends, then no optional Case File is retained.
3. Given refusal, then its effects are explained once and the citizen is not pressed to change their mind.
4. Given refusal, then the call is not ended for that reason alone.

#### FR-CASE-015 — Identify the Case File as a non-government record

| Field | Detail |
|---|---|
| Description | The system shall state, wherever a Case File is described, shown or delivered, that it is a JANSAHAAYAK assistance record and not a government document. |
| Actor | Citizen |
| Trigger or precondition | A Case File or its summary is presented to anyone. |
| Expected system behaviour | The statement says that it is not a government application, an eligibility certificate, an approval, proof of a scholarship or benefit, or confirmation of an application. |
| Expected outcome | Everyone who sees or hears the Case File is told that it is not an official document. |
| Alternative or failure behaviour | If the statement cannot be included in a delivery, the delivery is not made. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 18.4, 24 |
| Business rules | BR-013 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given any Case File view or copy, then the statement is present.
2. Given a Case File, then it carries no government emblem, title or wording suggesting official issue.

#### FR-CASE-016 — Generate the Case File as a PDF

| Field | Detail |
|---|---|
| Description | The system shall generate the Case File as a PDF document for delivery to the citizen. |
| Actor | Citizen |
| Trigger or precondition | A Case File exists, and the citizen has agreed to receive it. |
| Expected system behaviour | The PDF contains the approved Case File contents and the statement required by FR-CASE-015. |
| Expected outcome | The citizen can receive the Case File as a document. |
| Alternative or failure behaviour | If the PDF cannot be generated, nothing is sent, the citizen is told if they can still be reached in the conversation, and the failure is visible to the Admin. |
| Priority | Should Have |
| Decision status | Confirmed Scope |
| Vision | Sections 18.3, 18.4, 26.2 |
| Business rules | BR-011, BR-012, BR-013, BR-024 |
| Dependencies and open questions | Confirmed by DEC-014 and DEC-015. The contents are still proposed, and how long a generated PDF is kept is open. See OQ-007, OQ-016. |

**Acceptance criteria**

1. Given a generated PDF, then its content matches the Case File and adds nothing to the approved contents.
2. Given a generated PDF, then it contains the statement required by FR-CASE-015 and no government emblem or title.
3. Given generation fails, then the citizen is not told that a Case File was sent.

### 6.13 Citizen Assistance Record Management

**Area status:** Confirmed Scope. Records kept with consent. Retention and caller verification are unresolved.

#### FR-RECORD-001 — Create a citizen assistance record

| Field | Detail |
|---|---|
| Description | The system shall create an assistance record for an interaction when the citizen has consented to retention. |
| Actor | Citizen |
| Trigger or precondition | An interaction has taken place and the applicable consent exists. |
| Expected system behaviour | The record contains a summary of the interaction and excludes information not needed for assistance. |
| Expected outcome | Assistance can be continued and reviewed. |
| Alternative or failure behaviour | If consent is absent, no optional assistance record is created. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 19, 13.1 |
| Business rules | BR-011, BR-012, BR-024, BR-045, BR-052 |
| Dependencies and open questions | The boundary between this record and the Case File needs definition. Transcripts are covered by FR-RECORD-017. See OQ-006, OQ-007, OQ-017. |

**Acceptance criteria**

1. Given consent, then a record exists after the call.
2. Given no consent, then no optional assistance record exists after the call.
3. Given a record, then it contains no full call audio.
4. Given the citizen mentioned details not needed for assistance, then the retained summary leaves them out.

#### FR-RECORD-002 — Record the assistance outcome

| Field | Detail |
|---|---|
| Description | The system shall record how each consented assistance interaction ended. |
| Actor | Admin |
| Trigger or precondition | A consented interaction ends. |
| Expected system behaviour | An outcome is recorded, for example guidance completed, no scheme found, out of scope, could not be answered reliably, declined or interrupted. |
| Expected outcome | The result of assistance can be reviewed. |
| Alternative or failure behaviour | If the outcome is not known, it is recorded as unknown. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 19, 25.3, 13.1 |
| Business rules | None |
| Dependencies and open questions | The outcome list needs approval. See OQ-017. |

**Acceptance criteria**

1. Given a completed interaction with a record, then exactly one final outcome is shown.
2. Given a dropped call, then the outcome is not shown as completed.
3. Given the assistant could not answer reliably, then that outcome is recorded and is not shown as completed guidance.

#### FR-RECORD-003 — Link a new interaction to an earlier journey

| Field | Detail |
|---|---|
| Description | The system shall link a new interaction to an earlier record only after the citizen has been verified and has given permission. |
| Actor | Citizen |
| Trigger or precondition | The citizen wants to continue an earlier journey and recognition has been approved. |
| Expected system behaviour | The assistant asks whether the citizen wants to continue, locates the record using a reference, verifies the citizen and asks permission to link. |
| Expected outcome | The citizen can continue without starting again, and records are not linked silently. |
| Alternative or failure behaviour | If verification or permission fails, the call continues as a new journey and nothing from the earlier record is revealed. |
| Priority | Could Have |
| Decision status | Proposed |
| Vision | Sections 19.3, 26.1 |
| Business rules | BR-011, BR-018, BR-024, BR-040, BR-043 |
| Dependencies and open questions | The verification procedure is unresolved. See OQ-008. |

**Acceptance criteria**

1. Given permission is refused, then the interactions are not linked.
2. Given verification fails, then the assistant neither reveals earlier personal information nor confirms that a record exists.

#### FR-RECORD-004 — Verify the citizen before revealing personal information

| Field | Detail |
|---|---|
| Description | The system shall verify the citizen by the approved procedure before revealing personal information from an earlier record. |
| Actor | Citizen |
| Trigger or precondition | A caller asks for information from an earlier record. |
| Expected system behaviour | The approved procedure is applied. Caller ID alone is never sufficient. |
| Expected outcome | A person's information is not revealed to someone else. |
| Alternative or failure behaviour | If verification is not possible, only general guidance is given. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Sections 19.3, 26 |
| Business rules | BR-012, BR-018, BR-043 |
| Dependencies and open questions | No procedure exists yet. Until one is approved, earlier records are not disclosed by phone. See OQ-008, OQ-014, OQ-043. |

**Acceptance criteria**

1. Given a call from the number on a record and no further verification, then no personal information from the record is spoken.
2. Given verification succeeds, then only information needed for the request is revealed.
3. Given a caller gives only a phone number, a reference number or both, then no personal information is spoken.
4. Given verification cannot be completed, then FR-RECORD-012 applies.
5. Given no procedure has been approved, then no personal information from an earlier record is disclosed by phone.

#### FR-RECORD-005 — Record follow-up requirements

| Field | Detail |
|---|---|
| Description | The system shall record whether a consented assistance interaction leaves something open and what kind. |
| Actor | Admin |
| Trigger or precondition | A consented interaction leaves something open, such as an action for the citizen, an agreed written message or a point of scheme information to check. |
| Expected system behaviour | The open point and its reason are recorded and shown as pending. It does not create a callback or a personal consultation. |
| Expected outcome | The Admin can see which records or scheme information need administrative attention. |
| Alternative or failure behaviour | If the citizen did not agree to receive messages, the record says that none may be sent. |
| Priority | Should Have |
| Decision status | Confirmed Scope |
| Vision | Sections 19, 18.2 |
| Business rules | BR-011 |
| Dependencies and open questions | Written follow-up depends on an approved channel. See OQ-004. |

**Acceptance criteria**

1. Given an open point, then it appears as pending with its kind.
2. Given no agreement to messages, then the record shows that limit.
3. Given an open point, then no outbound call to the citizen is planned.

#### FR-RECORD-006 — Retrieve assistance records with authorization

| Field | Detail |
|---|---|
| Description | The system shall let only an authorized person retrieve assistance records. |
| Actor | Admin |
| Trigger or precondition | The Admin looks for an assistance record. |
| Expected system behaviour | The signed-in Admin can open it. Others are refused. |
| Expected outcome | Records support assistance without being exposed. |
| Alternative or failure behaviour | If no record is found, that is stated. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 19.1 |
| Business rules | BR-012, BR-019 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a signed-in Admin, then an existing record can be opened.
2. Given a person who is not signed in, then no record content is shown.

#### FR-RECORD-007 — Correct an assistance record

| Field | Detail |
|---|---|
| Description | The system shall let the Admin correct inaccurate information in an assistance record. |
| Actor | Admin |
| Trigger or precondition | An error is found or a citizen asks for a correction. |
| Expected system behaviour | The correction and its date are recorded, and it remains visible that a correction was made. |
| Expected outcome | Records can be kept accurate. |
| Alternative or failure behaviour | If the correction cannot be confirmed, it is noted as reported by the citizen. |
| Priority | Should Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 19 |
| Business rules | BR-012, BR-046 |
| Dependencies and open questions | How a requester's identity is confirmed depends on OQ-008. See OQ-014, OQ-024, OQ-046. |

**Acceptance criteria**

1. Given a correction, then the corrected value is shown with its date.
2. Given a correction, then the record shows that it was changed.
3. Given the request comes from a citizen whose identity is not confirmed, then the request is recorded but the record is not changed on that basis alone.
4. Given a correction affects earlier eligibility guidance, then that guidance is marked as based on the earlier information.

#### FR-RECORD-008 — Handle retention limits and deletion requests

| Field | Detail |
|---|---|
| Description | The system shall let citizen information be deleted according to the approved retention and deletion policy. |
| Actor | Admin |
| Trigger or precondition | An approved retention period ends, or a valid deletion request is received. |
| Expected system behaviour | The information covered by the policy is removed and the completion of the action is recorded without keeping the deleted content. |
| Expected outcome | Information is not kept longer than the policy allows. |
| Alternative or failure behaviour | If something must be kept under the approved policy, the reason is recorded and can be explained to the citizen. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Sections 19.1, 19.4 |
| Business rules | BR-011, BR-017, BR-044, BR-046 |
| Dependencies and open questions | No period is final. Twelve months for call details and summaries is proposed only. See OQ-007, OQ-008, OQ-014, OQ-045, OQ-046. |

**Acceptance criteria**

1. Given an approved period has ended for a record, then its covered information is no longer retrievable.
2. Given a deletion request is completed, then the action and its date are recorded.
3. Given part of the information must be kept under the approved policy, then only that part remains and its reason is recorded.
4. Given a provider may hold a copy, then completion is not reported for that copy until it is confirmed.
5. Given identity or authority has not been confirmed, then a deletion request is not carried out.

#### FR-RECORD-009 — Limit citizen data shown in lists and summaries

| Field | Detail |
|---|---|
| Description | The system shall show only the citizen information needed for the task in lists, search results and summaries. |
| Actor | Admin |
| Trigger or precondition | Assistance records, Case Files or requests are listed. |
| Expected system behaviour | Lists show enough to identify the item. Full personal details appear only when an item is opened. |
| Expected outcome | Citizen information is not exposed unnecessarily. |
| Alternative or failure behaviour | If a detail's need is unclear, it is not shown in lists. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 19.1 |
| Business rules | BR-012 |
| Dependencies and open questions | Exactly which details appear needs specification. |

**Acceptance criteria**

1. Given a list of records, then full contact details are not displayed in the list.
2. Given an item is opened, then the details needed to act on it are available.

#### FR-RECORD-010 — Do not routinely retain full call audio

| Field | Detail |
|---|---|
| Description | The system shall not retain full call audio as part of routine operation. |
| Actor | Citizen |
| Trigger or precondition | Any call ends. |
| Expected system behaviour | Only permitted details and summaries are kept. |
| Expected outcome | No full recording of the conversation is stored by JANSAHAAYAK in normal operation. |
| Alternative or failure behaviour | If a provider records by default, the service is not used with real citizens until this has been reviewed. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 19.4 |
| Business rules | BR-017, BR-045 |
| Dependencies and open questions | Provider recording defaults require validation. See OQ-007, OQ-014, OQ-021, OQ-044, OQ-045. |

**Acceptance criteria**

1. Given a completed ordinary call, then no full call audio is available in JANSAHAAYAK records.
2. Given the Admin opens a record, then it offers no full call recording.
3. Given temporary audio is needed during a call, then FR-RECORD-016 applies and it is not offered as a recording.

#### FR-RECORD-011 — Let a verified citizen hear their own earlier information

| Field | Detail |
|---|---|
| Description | The system shall let a verified citizen hear the summary of their own earlier assistance record or Case File. |
| Actor | Citizen |
| Trigger or precondition | A citizen asks what was recorded in an earlier journey, and caller recognition has been approved. |
| Expected system behaviour | After successful verification under FR-RECORD-004, the assistant gives the requested part of the summary. |
| Expected outcome | The citizen can use their own earlier guidance. |
| Alternative or failure behaviour | If verification fails, FR-RECORD-012 applies. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.3 |
| Business rules | BR-012, BR-018, BR-043 |
| Dependencies and open questions | Requests for all information held are covered by FR-RECORD-020. See OQ-008, OQ-043, OQ-047. |

**Acceptance criteria**

1. Given successful verification, then only the part needed for the request is spoken.
2. Given the earlier guidance is no longer current, then the assistant says so before repeating it.
3. Given caller recognition has not been approved, then the assistant says that earlier records cannot be accessed by phone.

#### FR-RECORD-012 — Handle failed caller verification

| Field | Detail |
|---|---|
| Description | The system shall refuse access to an earlier record when verification fails, without revealing whether a record exists. |
| Actor | Citizen |
| Trigger or precondition | The caller does not complete the approved verification. |
| Expected system behaviour | The assistant says that it cannot confirm access and offers general guidance as a new journey. After the approved number of attempts it stops offering verification in that call. |
| Expected outcome | A wrong person learns nothing, and a genuine citizen can still get help. |
| Alternative or failure behaviour | If the citizen says the failure is a mistake, the approved alternative route is given, if one exists. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.3, 19.1 |
| Business rules | BR-018, BR-043 |
| Dependencies and open questions | The attempt limit and the alternative route are not set. See OQ-008, OQ-028, OQ-047. |

**Acceptance criteria**

1. Given verification fails, then the reply does not say which answer was wrong.
2. Given verification fails, then the reply is the same whether or not a record exists.
3. Given the approved number of attempts is reached, then no further attempt is offered in that call.
4. Given failure, then general scheme guidance is still available.

#### FR-RECORD-013 — Require additional verification for sensitive information

| Field | Detail |
|---|---|
| Description | The system shall require the approved additional verification before revealing information classified as sensitive. |
| Actor | Citizen |
| Trigger or precondition | A verified caller asks for information that the approved classification treats as sensitive. |
| Expected system behaviour | The sensitive part is withheld until the additional step succeeds. Other permitted information can still be given. |
| Expected outcome | More sensitive information has stronger protection. |
| Alternative or failure behaviour | If no classification or additional step has been approved, sensitive information is not given by phone. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Sections 19.3, 19.1 |
| Business rules | BR-018, BR-043 |
| Dependencies and open questions | The temporary list in the second criterion is a cautious proposal until a classification is approved. See OQ-008, OQ-043, OQ-047. |

**Acceptance criteria**

1. Given only basic verification succeeded, when sensitive information is requested, then it is not spoken.
2. Given no approved classification exists, then income, social category, disability, health and contact details are treated as sensitive.
3. Given the additional step fails, then the caller is told only that the information cannot be given by phone.

#### FR-RECORD-014 — Refuse access by another person without approved authority

| Field | Detail |
|---|---|
| Description | The system shall refuse a person other than the citizen access to a record unless that person's authority has been established under the approved rule. |
| Actor | Citizen |
| Trigger or precondition | A caller asks about another person's record or Case File. |
| Expected system behaviour | The assistant does not confirm that a record exists and offers general guidance. |
| Expected outcome | Family members, intermediaries and others cannot obtain a citizen's information by asking for it. |
| Alternative or failure behaviour | If an approved rule allows a representative, that rule is applied and the access is recorded. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.3 |
| Business rules | BR-012, BR-042, BR-043 |
| Dependencies and open questions | See OQ-040, OQ-043, OQ-047. |

**Acceptance criteria**

1. Given a caller knows the citizen's name, phone number and reference number but has no approved authority, then no record content is given.
2. Given a person says they are the citizen's parent, then that statement alone does not give access.
3. Given no approved rule for representatives exists, then access is refused in every such case.

#### FR-RECORD-015 — Record access to citizen records

| Field | Detail |
|---|---|
| Description | The system shall record when an assistance record or Case File is opened, disclosed, changed or deleted, and when access is refused. |
| Actor | Admin |
| Trigger or precondition | One of these events occurs. |
| Expected system behaviour | The entry shows the date and time, the kind of event, the record concerned and who acted. It does not repeat the record's content. |
| Expected outcome | Unusual or improper access can be noticed and examined. |
| Alternative or failure behaviour | If an access cannot be recorded, the record is not disclosed. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.1, 13.2 |
| Business rules | BR-019, BR-039, BR-043 |
| Dependencies and open questions | How long these entries are kept depends on the retention decision. See OQ-007, OQ-020, OQ-047. |

**Acceptance criteria**

1. Given the Admin opens a Case File, then an entry exists for it.
2. Given a failed verification, then the attempt is recorded without storing the answers given.
3. Given an entry, then it contains no income, category or other guidance content.

#### FR-RECORD-016 — Remove temporary audio after use

| Field | Detail |
|---|---|
| Description | The system shall keep audio held temporarily to conduct a call only for as long as the approved rule requires. |
| Actor | Citizen |
| Trigger or precondition | The assistant handles speech during a call. |
| Expected system behaviour | Temporary audio is used only to conduct the call and is removed afterwards. It is not available through the admin website. |
| Expected outcome | Temporary handling does not turn into recording. |
| Alternative or failure behaviour | If removal fails, the failure is visible to the Admin and is not reported as completed. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Section 19.4 |
| Business rules | BR-017, BR-045 |
| Dependencies and open questions | Covers only JANSAHAAYAK's own handling. Provider copies are covered by FR-RECORD-019. See OQ-044, OQ-045, OQ-047. |

**Acceptance criteria**

1. Given a completed call, when the approved period has passed, then no temporary audio from it remains in JANSAHAAYAK.
2. Given a call that was dropped or failed, then the same rule applies.
3. Given removal failed, then it is listed as needing attention.

#### FR-RECORD-017 — Limit the retention of transcripts

| Field | Detail |
|---|---|
| Description | The system shall not keep a full transcript of a conversation unless a purpose, period and consent rule for transcripts have been approved. |
| Actor | Citizen |
| Trigger or precondition | Speech has been converted to text during a call. |
| Expected system behaviour | The text is used for the current call and, with consent, to prepare a summary. The transcript is then removed under the approved rule. |
| Expected outcome | A transcript does not become a substitute for the recording that the project intends not to keep. |
| Alternative or failure behaviour | If no rule has been approved, the transcript is not kept after the call and any permitted summary are complete. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Sections 19.4, 19.1 |
| Business rules | BR-011, BR-012, BR-045 |
| Dependencies and open questions | The vision mentions audio, call details and summaries but not transcripts. See OQ-007, OQ-044, OQ-047. |

**Acceptance criteria**

1. Given no approved transcript rule, when the call and any permitted summary are complete, then no full transcript remains in JANSAHAAYAK.
2. Given the citizen refused retention, then no transcript or summary is kept in assistance records.
3. Given a summary is kept, then it does not reproduce the conversation word for word.

#### FR-RECORD-018 — Keep citizen information out of operational and error logs

| Field | Detail |
|---|---|
| Description | The system shall exclude conversation content and unnecessary personal information from operational and error logs. |
| Actor | Admin |
| Trigger or precondition | An event or failure is logged. |
| Expected system behaviour | A log entry describes the event. Where a link to a call or record is needed, a neutral reference is used. |
| Expected outcome | Logs do not become an uncontrolled second record. |
| Alternative or failure behaviour | If personal information is found in a log, it can be removed under the approved rule and the cause is listed for correction. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 19.1 |
| Business rules | BR-012, BR-045 |
| Dependencies and open questions | See OQ-020, OQ-044, OQ-047. |

**Acceptance criteria**

1. Given a failure during a call, then its log entry contains no citizen statement, income, category or identity number.
2. Given a citizen refused retention, then logs do not allow the facts they stated to be reconstructed.
3. Given a phone number is needed for operation, then its use and period follow the approved rule.

#### FR-RECORD-019 — Record how each provider handles citizen information

| Field | Detail |
|---|---|
| Description | The system shall let the Admin record the verified data-handling terms of each provider that receives citizen information. |
| Actor | Admin |
| Trigger or precondition | A telephony, speech recognition, speech generation, AI or messaging provider is considered or used. |
| Expected system behaviour | The entry covers what is received, whether it is recorded or logged, retention, use for training, location and deletion options. Each point shows its evidence and the date verified, or "not verified". |
| Expected outcome | Privacy statements and decisions rest on evidence. |
| Alternative or failure behaviour | If a point cannot be verified, it stays "not verified" and is listed as a pilot blocker until it is resolved or accepted after review. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Requires Validation |
| Vision | Operational need requiring approval; supports Sections 19.5, 25.2 |
| Business rules | BR-024, BR-044 |
| Dependencies and open questions | No provider has been selected, and nothing about provider behaviour is assumed. See OQ-021, OQ-045, OQ-047. |

**Acceptance criteria**

1. Given a provider point without evidence, then it is shown as not verified.
2. Given a provider's terms change, then the earlier entry is preserved and the point needs verification again.
3. Given JANSAHAAYAK's own retention rule, then it is shown separately from the provider's.

#### FR-RECORD-020 — Receive a citizen's request about their information

| Field | Detail |
|---|---|
| Description | The system shall let a citizen ask for access to, correction of or deletion of information held about them. |
| Actor | Citizen |
| Trigger or precondition | The citizen makes such a request by an approved route. |
| Expected system behaviour | The kind of request and only the details needed to handle it are recorded. The citizen is told that identity must be confirmed before information is disclosed or changed. |
| Expected outcome | Citizens have a usable way to raise the request. |
| Alternative or failure behaviour | If the request cannot be recorded, the citizen is told and given the approved route for such requests. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.2, 19.5 |
| Business rules | BR-018, BR-043, BR-046 |
| Dependencies and open questions | Which rights apply and by which route must be confirmed by legal review. See OQ-014, OQ-046, OQ-047. |

**Acceptance criteria**

1. Given a request for deletion during a call, then it is recorded as a deletion request and confirmed to the citizen.
2. Given the caller is not verified, then the request may be recorded but no information is disclosed, changed or deleted.
3. Given a request is recorded, then no completion time is promised unless one has been approved.

#### FR-RECORD-021 — Decide and answer a citizen's data request

| Field | Detail |
|---|---|
| Description | The system shall let the Admin record the decision on a citizen's data request and give the citizen an outcome or an explanation. |
| Actor | Admin |
| Trigger or precondition | A request has been recorded and identity or authority has been confirmed. |
| Expected system behaviour | The decision is fulfilled, partly fulfilled or not fulfilled. For the last two, the approved reason is recorded and explained in plain language. |
| Expected outcome | No request ends without an answer. |
| Alternative or failure behaviour | If part of the information must be kept, the remaining part is still corrected or deleted. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.4, 19.5 |
| Business rules | BR-017, BR-039, BR-046 |
| Dependencies and open questions | Deciding a data request is data administration and not citizen assistance. How the outcome reaches the citizen without a call from a person is open. Grounds for refusal require legal review. See OQ-007, OQ-014, OQ-046, OQ-047. |

**Acceptance criteria**

1. Given a fulfilled correction, then FR-RECORD-007 applies and the outcome is made available to the citizen by the approved route.
2. Given a request that cannot be fulfilled, then the reason and the approved route for a further review are given.
3. Given an approved obligation requires an entry to be kept, then the citizen is not told that everything was deleted.
4. Given an unanswered request, then it remains listed as open.

#### FR-RECORD-022 — Request a further review of a data request

| Field | Detail |
|---|---|
| Description | The system shall let a citizen ask for a further review of an unresolved or refused data request. |
| Actor | Citizen |
| Trigger or precondition | The citizen disagrees with the outcome or has received none. |
| Expected system behaviour | The further request is linked to the original one, and the approved route for a further review is explained. |
| Expected outcome | A refusal is not the end of the citizen's options. |
| Alternative or failure behaviour | If no route outside JANSAHAAYAK has been approved or confirmed, the assistant says so and does not name one. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.5 |
| Business rules | BR-046 |
| Dependencies and open questions | The single Admin would otherwise review their own decision. The route needs a decision and legal input. See OQ-046, OQ-047. |

**Acceptance criteria**

1. Given a refused request, when the citizen asks for review, then the review is recorded and linked to the first request.
2. Given a review outcome, then it is recorded separately from the first decision.

#### FR-RECORD-023 — Make only verified statements about provider data handling

| Field | Detail |
|---|---|
| Description | The system shall state that a provider deletes or does not keep information only when that has been verified under FR-RECORD-019. |
| Actor | Citizen |
| Trigger or precondition | A notice, answer or message refers to data handled by a provider. |
| Expected system behaviour | JANSAHAAYAK's own practice and the provider's practice are described separately. Unverified points are described as not confirmed. |
| Expected outcome | Citizens are not given false assurance. |
| Alternative or failure behaviour | If the citizen asks for a detail that is not known, the assistant says so and gives the approved information route. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.4, 19.5 |
| Business rules | BR-044, BR-051 |
| Dependencies and open questions | See OQ-006, OQ-021, OQ-045, OQ-047. |

**Acceptance criteria**

1. Given a provider's retention is not verified, when a citizen asks whether the call is recorded anywhere, then the assistant does not answer with an unqualified "no".
2. Given JANSAHAAYAK keeps no full audio, then this is stated only for JANSAHAAYAK's own records.
3. Given a provider point becomes unverified, then statements that rely on it are no longer used.

### 6.14 Human Assistance and Escalation

**Area status:** Withdrawn by DEC-001. JANSAHAAYAK provides no human assistance to citizens. The entries below are history only and must not be implemented. Behaviour when the assistant cannot answer is covered by FR-CALL-012, FR-CALL-015 and WF-34.

**Review of the withdrawn requirements.** The table covers all 17 entries withdrawn by DEC-001, including those in other areas. Where a useful capability remained, an existing requirement already covers it, so no entry was restored and no new ID was needed.

| Requirement | Purpose | Only about human support? | Capability that remains |
|---|---|---|---|
| FR-HUMAN-001 | Recognise that a person is needed | Partly | Recognising that the assistant cannot answer: FR-CALL-012 |
| FR-HUMAN-002 | Offer help from a person | Yes | None. FR-CALL-015 states that no person is available |
| FR-HUMAN-003 | Record a request for help from a person | Yes | None |
| FR-HUMAN-004 | Record why a person is needed | Partly | Recording that a question could not be answered reliably: FR-RECORD-002 |
| FR-HUMAN-005 | Track such a request | Yes | None. Data requests are tracked separately under FR-ADMIN-009 |
| FR-HUMAN-006 | Callback request | Yes | None |
| FR-HUMAN-007 | Say that no person is available now | Partly | Stating a limit honestly: FR-CALL-012 |
| FR-HUMAN-008 | Explain what happens after a request | Partly | Explaining the citizen's own next steps: FR-CALL-006 |
| FR-HUMAN-009 | Record the result of human help | Partly | Recording the outcome of the AI interaction: FR-RECORD-002 |
| FR-HUMAN-010 | Record attempts to contact the citizen | Yes | None |
| FR-CASE-009 | Show escalation details in the Case File | Yes | None |
| FR-ADMIN-005 | List requests for human help | Yes | None. FR-ADMIN-006 covers administrative items only |
| FR-CASEADM-004 | List open assistance cases | Partly | Open administrative items: FR-RECORD-005 and FR-ADMIN-006 |
| FR-CASEADM-005 | Change the status of a request | Yes | None |
| FR-CASEADM-006 | Show what is needed to resolve a case | Partly | Viewing records and Case Files: FR-CASEADM-002 and FR-CASEADM-003 |
| FR-NOTIFY-001 | Acknowledge a request for human help | Yes | None |
| FR-NOTIFY-002 | Report a callback status change | Yes | None. FR-NOTIFY-003 and FR-NOTIFY-004 concern written information and remain |

#### FR-HUMAN-001 — Recognise when automated assistance is insufficient

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | FR-CALL-012 and FR-CALL-015 |
| Former description | The system shall recognise the approved situations in which human assistance may be needed. |
| Former priority and status | Must Have; Confirmed Scope |
| Former vision reference | Sections 17.2, 20.1 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given the citizen asks for a person, then the human-assistance step begins without requiring further automated questions. 2. Given each listed situation in a test case, then the step is reached. |

#### FR-HUMAN-002 — Offer human assistance

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | FR-CALL-015 (explains that no person is available) |
| Former description | The system shall offer the citizen human assistance when it is needed and available. |
| Former priority and status | Must Have; Confirmed Scope |
| Former vision reference | Sections 17.1, 17.2, 14.1 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given a need is identified, then the citizen is asked before any request is created. 2. Given the offer, then no immediate answer, live transfer or round-the-clock support is promised. |

#### FR-HUMAN-003 — Record a human-assistance request

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | None |
| Former description | The system shall record a human-assistance request when the citizen asks for one and agrees to the necessary information being kept. |
| Former priority and status | Must Have; Confirmed Scope |
| Former vision reference | Sections 17.1, 13.2, 19.2 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given acceptance and consent, then a request is visible to the Super Admin. 2. Given consent is refused, then no request is created and the reason is explained. 3. Given the request would keep information about a minor, then it is created only if FR-CONSENT-011 and FR-CONSENT-015 permit it; otherwise official channels are given. |

#### FR-HUMAN-004 — Capture the reason for escalation

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | None |
| Former description | The system shall record the reason for each human-assistance request. |
| Former priority and status | Should Have (recommended as Must Have once approved or validated); Proposed |
| Former vision reference | Sections 17.2, 17.3 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given a request, then its reason is visible and corresponds to a situation listed in FR-HUMAN-001 or is "unspecified". 2. Given the reason is unclear, then "unspecified" is recorded together with the citizen's own description. 3. Given the citizen asked for a person without giving a reason, then "requested by citizen" is recorded and no other reason is invented. 4. Given the citizen describes the problem, then details not needed for the request are left out of the reason. |

#### FR-HUMAN-005 — Track the status of a request

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | None |
| Former description | The system shall show the current status of each human-assistance request. |
| Former priority and status | Should Have (recommended as Must Have once approved or validated); Proposed |
| Former vision reference | Proposed clarification requiring approval; related to Sections 17.3, 14.4 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given a new request, then its initial status is new. 2. Given a status change, then the new status and its date are visible. 3. Given a request is neither completed nor recorded as unable to complete, then it remains listed as open whatever its age. |

#### FR-HUMAN-006 — Support a callback request

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | None |
| Former description | The system shall let the citizen ask for a callback from the human support provider. |
| Former priority and status | Should Have (recommended as Must Have once approved or validated); Proposed |
| Former vision reference | Sections 17.3, 14.1, 26.1 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given a callback is requested, then the contact number has been confirmed by the citizen. 2. Given a preferred time is recorded, then the citizen is told it is not guaranteed. |

#### FR-HUMAN-007 — Handle unavailable human support

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | FR-CALL-012 |
| Former description | The system shall tell the citizen when human support is not available. |
| Former priority and status | Must Have; Confirmed Scope |
| Former vision reference | Section 17.4 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given support is unavailable, then the assistant does not say that a person will respond immediately. 2. Given support is unavailable, then an alternative is offered or its absence is stated. |

#### FR-HUMAN-008 — Communicate expected next steps for a request

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | FR-CALL-006 (next steps the citizen can take) |
| Former description | The system shall tell the citizen what will happen after a human-assistance request without promising a time or result. |
| Former priority and status | Must Have; Confirmed Scope |
| Former vision reference | Sections 17.4, 13.1 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given a request is recorded, then no response time is stated unless one has been approved. 2. Given a request is recorded, then no resolution is promised. |

#### FR-HUMAN-009 — Record the outcome of human assistance

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | None |
| Former description | The system shall let the human support provider record the outcome of a human-assistance request. |
| Former priority and status | Should Have (recommended as Must Have once approved or validated); Proposed |
| Former vision reference | Sections 17.3, 18.2, 13.2 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given an outcome is recorded, then it is visible with the request. 2. Given the citizen could not be reached, then the request is not shown as resolved. 3. Given contact attempts were made, then they are visible with the outcome. |

#### FR-HUMAN-010 — Record contact attempts

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | None |
| Former description | The system shall let the human support provider record each attempt to contact a citizen about a request. |
| Former priority and status | Should Have; Proposed |
| Former vision reference | Operational need requiring approval; supports Sections 17.3, 13.2, 14.4 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given an unanswered attempt, then it is listed with its date and the request stays open until the approved limit is reached. 2. Given another person answers, then the record notes that the citizen was not reached and the request's subject is not disclosed. 3. Given contact consent was withdrawn, then no further attempt is made. |

### 6.15 WhatsApp Conversations and Communication

**Area status:** Confirmed Scope. WhatsApp is a primary V1 channel (DEC-007) and carries AI conversations, written information and the Case File PDF. Conversations are Confirmed Scope. The other features stay Requires Validation, because they depend on provider access and platform rules.

#### FR-WA-001 — Offer an optional assistance summary by WhatsApp

| Field | Detail |
|---|---|
| Description | The system shall offer the citizen an optional assistance summary by WhatsApp when this channel is approved and available. |
| Actor | Citizen |
| Trigger or precondition | Guidance is complete, and WhatsApp features have been approved and validated. |
| Expected system behaviour | The assistant asks whether the citizen wants the summary and explains what it will contain. |
| Expected outcome | The citizen can keep a written summary if they want one. |
| Alternative or failure behaviour | If the channel is not available, it is not offered. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Sections 13.3, 18.3, 26.1 |
| Business rules | BR-011, BR-013 |
| Dependencies and open questions | Depends on business access, number approval and messaging permission. The summary is a message and not the Case File PDF (FR-WA-013). Whether both are needed is open. See OQ-004, OQ-009, OQ-055. |

**Acceptance criteria**

1. Given the channel is not approved or available, then the assistant does not offer it.
2. Given the citizen declines, then nothing is sent.

#### FR-WA-002 — Send the agreed assistance summary

| Field | Detail |
|---|---|
| Description | The system shall send the assistance summary to the WhatsApp number the citizen confirmed. |
| Actor | Citizen |
| Trigger or precondition | The citizen accepted the offer and gave consent. |
| Expected system behaviour | The summary covers the guidance discussed, identifies itself as a JANSAHAAYAK record and includes the reference number if one exists. |
| Expected outcome | The citizen has a written summary. |
| Alternative or failure behaviour | If sending fails, FR-WA-008 applies. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Sections 13.3, 18.3 |
| Business rules | BR-010, BR-013, BR-024, BR-040 |
| Dependencies and open questions | Message content may need provider approval. See OQ-004, OQ-009. |

**Acceptance criteria**

1. Given a sent summary, then it matches the guidance in the Case File.
2. Given a sent summary, then it contains the statement required by FR-CASE-015.
3. Given the number was not confirmed by the citizen, then the summary is not sent.

#### FR-WA-003 — Send relevant scheme information

| Field | Detail |
|---|---|
| Description | The system shall send the scheme information the citizen asked for by WhatsApp. |
| Actor | Citizen |
| Trigger or precondition | The channel is available, and the citizen asked for information on a scheme and consented. |
| Expected system behaviour | The message contains maintained information with its verification limits and source. |
| Expected outcome | The citizen can read what was explained. |
| Alternative or failure behaviour | If the information is unverified, the message says so or the item is left out. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Section 13.3 |
| Business rules | BR-004, BR-006, BR-011, BR-040 |
| Dependencies and open questions | See OQ-004. |

**Acceptance criteria**

1. Given a scheme message, then its facts match the maintained scheme information.
2. Given an unverified detail, then it is not presented as confirmed.
3. Given the citizen has not agreed to this kind of message, then it is not sent.

#### FR-WA-004 — Send official links

| Field | Detail |
|---|---|
| Description | The system shall send recorded official links by WhatsApp. |
| Actor | Citizen |
| Trigger or precondition | The channel is available and the citizen wants the link. |
| Expected system behaviour | Only links recorded as official sources or channels are sent. |
| Expected outcome | The citizen can open the correct official page. |
| Alternative or failure behaviour | If no official link is recorded, none is sent and the citizen is told. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Sections 13.3, 13.1 |
| Business rules | BR-004, BR-011, BR-040 |
| Dependencies and open questions | See OQ-004, OQ-022. |

**Acceptance criteria**

1. Given a link is sent, then it is a recorded official link.
2. Given a link is marked unavailable, then it is not sent.
3. Given the citizen has not agreed to this kind of message, then it is not sent.

#### FR-WA-005 — Send a document checklist

| Field | Detail |
|---|---|
| Description | The system shall send the document checklist for a selected scheme by WhatsApp. |
| Actor | Citizen |
| Trigger or precondition | The channel is available, and the citizen wants the checklist and consented. |
| Expected system behaviour | The message lists the recorded required documents and any known uncertainty. |
| Expected outcome | The citizen has a written preparation list. |
| Alternative or failure behaviour | If the list is incomplete, the message says so. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Section 13.3 |
| Business rules | BR-004, BR-006, BR-011, BR-013, BR-040 |
| Dependencies and open questions | See OQ-004. |

**Acceptance criteria**

1. Given a checklist message, then it contains the same documents as the spoken guidance for that scheme.
2. Given a document requirement is uncertain or incomplete, then the message says so next to that requirement.
3. Given the citizen has not agreed to receive the message, then it is not sent.
4. Given the message, then it states that JANSAHAAYAK has not checked or verified any document.
5. Given the message is not delivered, then FR-WA-008 applies and the citizen is not told that it was delivered.

#### FR-WA-006 — Send application procedure guidance

| Field | Detail |
|---|---|
| Description | The system shall send the explained application steps by WhatsApp. |
| Actor | Citizen |
| Trigger or precondition | The channel is available, and the citizen wants the steps and consented. |
| Expected system behaviour | The message lists the recorded steps in order and the official channel. |
| Expected outcome | The citizen can follow the steps later. |
| Alternative or failure behaviour | If the procedure is under review, the message says that it must be checked officially. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Section 13.3 |
| Business rules | BR-004, BR-008, BR-011, BR-040 |
| Dependencies and open questions | See OQ-004. |

**Acceptance criteria**

1. Given a procedure message, then the order matches the maintained record.
2. Given a procedure message, then it does not suggest that applications can be made by reply.
3. Given the citizen has not agreed to this kind of message, then it is not sent.

#### FR-WA-007 — Obtain consent for WhatsApp messages

| Field | Detail |
|---|---|
| Description | The system shall obtain the citizen's agreement before sending any WhatsApp message other than a reply in a conversation the citizen started. |
| Actor | Citizen |
| Trigger or precondition | A WhatsApp message is about to be offered or sent. |
| Expected system behaviour | The assistant says what will be sent and to which number, and asks for agreement. Follow-up messages need their own agreement. Writing to JANSAHAAYAK is not agreement to later messages. |
| Expected outcome | No citizen receives an unrequested message. |
| Alternative or failure behaviour | If agreement is unclear, nothing is sent. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Requires Validation |
| Vision | Sections 13.3, 19.2 |
| Business rules | BR-011, BR-040, BR-041 |
| Dependencies and open questions | Required for any use of WhatsApp; provider opt-in rules need validation. The notice and consent at the start of a WhatsApp conversation are open. See OQ-004, OQ-006, OQ-052. |

**Acceptance criteria**

1. Given no recorded agreement, then no message is sent except a reply in a conversation the citizen started.
2. Given agreement to one summary, then later follow-up messages are not sent on that basis alone.
3. Given consent for WhatsApp messages was withdrawn, then no further message is sent.

#### FR-WA-008 — Handle WhatsApp delivery failure

| Field | Detail |
|---|---|
| Description | The system shall record a failed WhatsApp delivery and avoid telling the citizen that it was delivered. |
| Actor | Citizen |
| Trigger or precondition | A message is not accepted or not delivered. |
| Expected system behaviour | The failure is visible to the Admin. If the citizen is still on the call, they are told and given the information orally. |
| Expected outcome | A missing message does not go unnoticed. |
| Alternative or failure behaviour | If delivery status is not available, it is recorded as unknown. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Section 13.3; clarification approved by DEC-004 |
| Business rules | None |
| Dependencies and open questions | Delivery reporting depends on the provider. See OQ-004. |

**Acceptance criteria**

1. Given a delivery failure, then it is visible to the Admin.
2. Given unknown delivery status, then it is not shown as delivered.

#### FR-WA-009 — Handle messages the channel does not support

| Field | Detail |
|---|---|
| Description | The system shall tell a WhatsApp user who sends unsupported content what they can do instead. |
| Actor | Citizen |
| Trigger or precondition | A citizen sends content that the channel does not support, such as a voice note, an image or a document. |
| Expected system behaviour | A short reply says that this kind of content cannot be handled, asks the citizen to write the question as text and names the phone service. |
| Expected outcome | The citizen is not left waiting for an answer and knows how to continue. |
| Alternative or failure behaviour | If replying is not permitted or possible, this limit is stated in the messages that are sent. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Section 13.3; clarification approved by DEC-004 and revised by DEC-006 |
| Business rules | BR-016 |
| Dependencies and open questions | Text messages are the confirmed form. Whether voice notes, images or documents from citizens can be supported needs validation and a decision (DEC-007), and how received files are treated is open. See OQ-004, OQ-052. |

**Acceptance criteria**

1. Given unsupported content, then the reply does not claim that it was read, heard or checked.
2. Given unsupported content, then the reply, where sent, offers text messages and the phone service.
3. Given a supported text question, then FR-WA-011 applies instead.

#### FR-WA-010 — Limit citizen information in WhatsApp messages

| Field | Detail |
|---|---|
| Description | The system shall include only the citizen information necessary for the message purpose in a WhatsApp message. |
| Actor | Citizen |
| Trigger or precondition | A WhatsApp message is prepared. |
| Expected system behaviour | Sensitive personal details given by the citizen in a call or message, such as income or social category, are left out of JANSAHAAYAK's messages unless approved as necessary. The Case File PDF contains only the approved Case File contents. |
| Expected outcome | A message seen by someone else reveals as little as possible. |
| Alternative or failure behaviour | If a message cannot be useful without sensitive details, the citizen is told and the information is given orally. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Requires Validation |
| Vision | Sections 13.3, 19.1 |
| Business rules | BR-012 |
| Dependencies and open questions | The approved list does not exist yet. Which sensitive details may be asked for in a WhatsApp conversation is open. See OQ-004, OQ-014, OQ-016, OQ-052. |

**Acceptance criteria**

1. Given a summary message, then it contains no identity number or bank detail.
2. Given a summary message, then each personal detail in it is on the approved list.
3. Given a WhatsApp conversation, then no identity number, bank detail or document is asked for.

#### FR-WA-011 — Hold an AI conversation by WhatsApp

| Field | Detail |
|---|---|
| Description | The system shall let a citizen hold a two-way conversation with the AI assistant by WhatsApp. |
| Actor | Citizen |
| Trigger or precondition | The channel is available, and a citizen writes to the JANSAHAAYAK WhatsApp number. |
| Expected system behaviour | The first reply gives the disclosure: an automated AI assistant and not a human, possible processing by external technology providers, and use of the information to give the requested help. The assistant then answers in a language that is ready for use, asks only for necessary facts, accepts the circumstances the citizen provides and keeps the context of the conversation. |
| Expected outcome | The citizen receives scheme, eligibility, document and application guidance in the conversation. |
| Alternative or failure behaviour | If the assistant cannot reply or the channel is unavailable, the citizen is not given an invented answer. Where a message can be sent, it names the phone service. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.3, 17.1, 26.2 |
| Business rules | BR-012, BR-015, BR-018, BR-050, BR-051, BR-052 |
| Dependencies and open questions | Confirmed by DEC-006, DEC-007 and DEC-012. Text messages are the confirmed form; other message types need validation. Delivery depends on provider access. Wording, languages, sensitive details, linking with calls and the end of a conversation are open. See OQ-004, OQ-006, OQ-021, OQ-052. |

**Acceptance criteria**

1. Given a citizen's text question within scope, then the assistant answers it or asks a relevant question in the same conversation.
2. Given a first message, then the reply contains the disclosure before the citizen is asked for personal circumstances.
3. Given an earlier record exists for the same phone number, then nothing from it is revealed on the basis of the number alone.
4. Given the citizen answers a question, then later replies take the answer into account.

#### FR-WA-012 — Apply the same guidance rules on WhatsApp as on calls

| Field | Detail |
|---|---|
| Description | The system shall apply the rules for spoken scheme guidance equally to WhatsApp conversations. |
| Actor | Citizen |
| Trigger or precondition | The assistant gives guidance or states a limit in a WhatsApp conversation. |
| Expected system behaviour | Scheme discovery, eligibility, benefit, document and application guidance use the same approved information and limits as on calls. Official portal links are given in the conversation. When no verified answer exists, the assistant says so and names the official source or channel. |
| Expected outcome | A citizen receives guidance of the same meaning on either channel. |
| Alternative or failure behaviour | If a rule cannot be met in a message, the assistant does not give that guidance and says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.3, 17.1, 17.2, 20.1 |
| Business rules | BR-004, BR-005, BR-006, BR-008, BR-009, BR-010, BR-016, BR-050 |
| Dependencies and open questions | Confirmed by DEC-006 and DEC-007, so that both primary channels follow the same rules. Delivery depends on provider access. See OQ-004, OQ-052. |

**Acceptance criteria**

1. Given the same question and facts on both channels, then the scheme facts and limits stated have the same meaning.
2. Given an unverified detail, then it is withheld or explicitly qualified.
3. Given an eligibility question, then the answer is presented as guidance and not as a decision.
4. Given the citizen asks for a person, then the assistant says that no human operator is available and offers no callback or transfer.
5. Given the citizen asks to apply by message, then the assistant declines and names the official channel.

#### FR-WA-013 — Send the Case File PDF as a WhatsApp attachment

| Field | Detail |
|---|---|
| Description | The system shall send the Case File PDF to a citizen who uses WhatsApp as a document attachment. |
| Actor | Citizen |
| Trigger or precondition | The PDF exists, the citizen uses WhatsApp and has agreed to receive it. |
| Expected system behaviour | The PDF is sent in the citizen's WhatsApp conversation, with a short message that says what it is. |
| Expected outcome | The citizen has the Case File in WhatsApp. |
| Alternative or failure behaviour | If the attachment cannot be sent, FR-WA-008 applies, and the key points are given in the conversation. A link is not silently sent instead. |
| Priority | Should Have |
| Decision status | Requires Validation |
| Vision | Sections 13.3, 18.3, 26.2 |
| Business rules | BR-011, BR-012, BR-013, BR-024, BR-040 |
| Dependencies and open questions | The delivery route is confirmed by DEC-014. Whether the chosen provider and the platform rules allow it must be validated. See OQ-004, OQ-014, OQ-055. |

**Acceptance criteria**

1. Given agreement, when the provider supports attachments, then the PDF arrives as a document and not only as a link.
2. Given the citizen has not agreed, then no PDF is sent.
3. Given the delivery status is failed or unknown, then the Case File is not reported as delivered.

### 6.16 Administrative Authentication and Access

**Area status:** Confirmed Scope. Access for one Admin.

#### FR-AUTH-001 — Sign in to the admin website

| Field | Detail |
|---|---|
| Description | The system shall require the Admin to sign in before any administrative function is available. |
| Actor | Admin |
| Trigger or precondition | A person opens the admin website. |
| Expected system behaviour | The person is asked to sign in. After successful sign-in the administrative functions are shown. |
| Expected outcome | Only the Admin reaches administrative functions. |
| Alternative or failure behaviour | If sign-in fails, FR-AUTH-002 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 19.1 |
| Business rules | BR-019 |
| Dependencies and open questions | Sign-in method and strength belong to later documents. |

**Acceptance criteria**

1. Given valid sign-in details, then the administrative functions become available.
2. Given no sign-in, then no scheme administration, record or Case File content is shown.

#### FR-AUTH-002 — Handle failed sign-in

| Field | Detail |
|---|---|
| Description | The system shall refuse access after an unsuccessful sign-in and show a message that does not reveal which detail was wrong. |
| Actor | Admin |
| Trigger or precondition | Incorrect sign-in details are submitted. |
| Expected system behaviour | Access is refused, a general message is shown and another attempt is possible within the approved limits. |
| Expected outcome | Access is protected and the legitimate user knows to try again. |
| Alternative or failure behaviour | If access cannot be regained, the approved recovery route is needed; none is defined yet. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.2, 19.1 |
| Business rules | BR-019 |
| Dependencies and open questions | Attempt limits belong to later documents. The recovery route is open, and there is only one administrative account. See OQ-023, OQ-050. |

**Acceptance criteria**

1. Given incorrect details, then no administrative content is shown.
2. Given incorrect details, then the message is the same whether the user name or the secret was wrong.

#### FR-AUTH-003 — Sign out

| Field | Detail |
|---|---|
| Description | The system shall let the Admin sign out at any time. |
| Actor | Admin |
| Trigger or precondition | The Admin chooses to sign out. |
| Expected system behaviour | Access ends and sign-in is required again. |
| Expected outcome | Nobody using the same device afterwards can reach administrative content. |
| Alternative or failure behaviour | If sign-out cannot be confirmed, the user is told. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.2, 19.1 |
| Business rules | BR-019 |
| Dependencies and open questions | Whether signing out also ends sessions on other devices belongs to the Non-Functional Requirements. See OQ-023. |

**Acceptance criteria**

1. Given the Admin has signed out, when a previously opened administrative page is requested, then sign-in is required.
2. Given the Admin has signed out, when the user navigates back, then no citizen record or scheme administration content can be used without sign-in.
3. Given sign-out succeeds, then the user sees a confirmation.
4. Given sign-out cannot be confirmed, then the user is told and is not shown a confirmation.

#### FR-AUTH-004 — End an inactive session

| Field | Detail |
|---|---|
| Description | The system shall require a new sign-in after the approved period of inactivity. |
| Actor | Admin |
| Trigger or precondition | The Admin has been inactive for the approved period. |
| Expected system behaviour | Access is suspended and the user is told why they must sign in again. |
| Expected outcome | An unattended session does not stay open. |
| Alternative or failure behaviour | If unsaved work would be lost, the user is warned where possible. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Section 19.1 |
| Business rules | BR-019 |
| Dependencies and open questions | The period is to be set in the Non-Functional Requirements. See OQ-023. |

**Acceptance criteria**

1. Given the approved period has passed, then the next action requires sign-in.
2. Given a session has ended, then the message says that it ended through inactivity.
3. Given the session ended, then no change submitted afterwards is accepted without a new sign-in.

#### FR-AUTH-005 — Refuse unauthorized access

| Field | Detail |
|---|---|
| Description | The system shall refuse any request for administrative or citizen information from a person without authorized access. A citizen who opens a valid Case File link has access to that one PDF only (FR-NOTIFY-006). |
| Actor | Admin |
| Trigger or precondition | Someone who is not signed in as Admin tries to reach a protected page or record. |
| Expected system behaviour | Access is refused without showing the content or confirming that a particular record exists. |
| Expected outcome | Citizen records are protected from unauthorized viewing. |
| Alternative or failure behaviour | If authorization cannot be determined, access is refused. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 19.1 |
| Business rules | BR-012, BR-019 |
| Dependencies and open questions | The only exception is the delivery confirmed by DEC-015. See OQ-054. |

**Acceptance criteria**

1. Given the address of a Case File on the admin website, when it is opened without sign-in, then no content is shown.
2. Given access is refused, then the message does not say whether the record exists.

#### FR-AUTH-006 — Keep first-release access to one Admin

| Field | Detail |
|---|---|
| Description | The system shall provide administrative access for one Admin only in the first release. |
| Actor | Admin |
| Trigger or precondition | Administrative access is set up or requested. |
| Expected system behaviour | No function offers Data Manager, Scheme Reviewer or Auditor access. |
| Expected outcome | The first release matches the confirmed operating model. |
| Alternative or failure behaviour | If another role is needed, it requires project-owner approval and a change to this document. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 14.1 |
| Business rules | BR-019 |
| Dependencies and open questions | The vision also lists "managing authorized user access" as an intended responsibility. Its first-release meaning needs clarification. See OQ-024. |

**Acceptance criteria**

1. Given the first release, then exactly one administrative account is active.
2. Given the admin website, then it offers no way to create another role.

### 6.17 Administrative Dashboard

**Area status:** Confirmed Scope. Operational overview for the Admin.

#### FR-ADMIN-001 — View an operational overview

| Field | Detail |
|---|---|
| Description | The system shall show the Admin an overview of current operational information. |
| Actor | Admin |
| Trigger or precondition | The Admin opens the dashboard. |
| Expected system behaviour | The overview shows items in the areas covered by FR-ADMIN-002 to FR-ADMIN-004, FR-ADMIN-006 and FR-ADMIN-007 and gives access to each. |
| Expected outcome | The Admin can see the state of the service in one place. |
| Alternative or failure behaviour | If part of the information is unavailable, that part is marked and the rest is still shown. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 13.2 |
| Business rules | BR-019 |
| Dependencies and open questions | No numerical target or performance indicator is defined. See OQ-013. |

**Acceptance criteria**

1. Given items exist in an area, then the overview reflects them.
2. Given an area fails to load, then it is shown as unavailable and not as empty.

#### FR-ADMIN-002 — View scheme information and verification status

| Field | Detail |
|---|---|
| Description | The system shall show the Admin the maintained schemes with their verification status. |
| Actor | Admin |
| Trigger or precondition | The Admin opens the scheme overview. |
| Expected system behaviour | Each scheme shows its status and last review date, and can be opened. |
| Expected outcome | The verification state of the catalogue is visible. |
| Alternative or failure behaviour | If no schemes exist, the view says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 22.2 |
| Business rules | BR-006, BR-019 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a list of schemes, then each shows a verification status and a last review date or "not yet reviewed".
2. Given a scheme whose details have different statuses, then the list shows that at least one detail is not verified.
3. Given a scheme in the list, when it is selected, then its full information opens under FR-SCHEME-002.
4. Given no schemes exist, then the view says so.
5. Given the list cannot be loaded, then a failure is shown and not an empty list.

#### FR-ADMIN-003 — View assistance records from the dashboard

| Field | Detail |
|---|---|
| Description | The system shall let the Admin reach assistance records from the dashboard. |
| Actor | Admin |
| Trigger or precondition | The Admin selects assistance records. |
| Expected system behaviour | Recent records are listed with limited citizen information and can be opened. |
| Expected outcome | Records are easy to find. |
| Alternative or failure behaviour | If none exist, the view says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 13.2 |
| Business rules | BR-012, BR-019 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given records exist, then they can be reached from the dashboard.
2. Given the list, then FR-RECORD-009 is respected.
3. Given no records exist, then the view says so; given they cannot be loaded, then a failure is shown instead.

#### FR-ADMIN-004 — View Case Files from the dashboard

| Field | Detail |
|---|---|
| Description | The system shall let the Admin reach Case Files from the dashboard. |
| Actor | Admin |
| Trigger or precondition | The Admin selects Case Files. |
| Expected system behaviour | Case Files are listed with their state and can be opened. |
| Expected outcome | Case Files are easy to find. |
| Alternative or failure behaviour | If none exist, the view says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 13.2 |
| Business rules | BR-013, BR-019 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given Case Files exist, then they can be reached from the dashboard.
2. Given an incomplete Case File, where that marking is approved, then the list shows it.
3. Given no Case Files exist, then the view says so; given they cannot be loaded, then a failure is shown instead.

#### FR-ADMIN-005 — View human-assistance requests

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | None |
| Former description | The system shall show the Super Admin the human-assistance requests. |
| Former priority and status | Must Have; Confirmed Scope |
| Former vision reference | Sections 13.2, 17.1 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given a new request, then it appears in the view. 2. Given a completed request, then it can be told apart from an open one. 3. Given the requests cannot be loaded, then a failure is shown and not an empty list. |

#### FR-ADMIN-006 — Identify pending actions

| Field | Detail |
|---|---|
| Description | The system shall show the Admin the actions waiting for attention. |
| Actor | Admin |
| Trigger or precondition | Open data requests, follow-up points, source conflicts or reviews exist. |
| Expected system behaviour | Pending items are grouped by type and can be opened. |
| Expected outcome | The Admin can decide what to do next. |
| Alternative or failure behaviour | If there are none, the view says so. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.2, 18.2, 22.2 |
| Business rules | None |
| Dependencies and open questions | See OQ-011, OQ-012, OQ-023. |

**Acceptance criteria**

1. Given an open conflict and an open data request, then both appear under their own type.
2. Given an action is completed, then it no longer appears as pending.

#### FR-ADMIN-007 — Identify records requiring attention

| Field | Detail |
|---|---|
| Description | The system shall highlight records that are incomplete, outdated, conflicting or affected by a failure. |
| Actor | Admin |
| Trigger or precondition | A scheme, Case File, assistance record or message has such a condition. |
| Expected system behaviour | The record is highlighted with the reason. |
| Expected outcome | Problems are visible without opening every record. |
| Alternative or failure behaviour | If the reason is not known, the record is still highlighted. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.2, 20.1 |
| Business rules | BR-006, BR-033, BR-034 |
| Dependencies and open questions | See OQ-012, OQ-023. |

**Acceptance criteria**

1. Given a scheme marked outdated, then it is highlighted with that reason.
2. Given the condition is resolved, then the highlight is removed.
3. Given an application period has ended or a current-year detail is missing, then the scheme is highlighted with that reason.

#### FR-ADMIN-008 — View the history of administrative activity

| Field | Detail |
|---|---|
| Description | The system shall show the Admin a history of significant administrative actions. |
| Actor | Admin |
| Trigger or precondition | The Admin opens the activity history. |
| Expected system behaviour | The history shows what was done, when and on which item, without showing unnecessary citizen information. |
| Expected outcome | Administrative activity can be reviewed. |
| Alternative or failure behaviour | If an entry could not be recorded, that gap is noticeable. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 19.1, 26.2 |
| Business rules | BR-019 |
| Dependencies and open questions | Confirmed by DEC-019 as a compensating safeguard for the single Admin (OQ-033). The list of significant actions and the retention period are not defined. Access to citizen records is covered by FR-RECORD-015, and scheme history by FR-PIPE-054 and FR-PIPE-057. See OQ-007, OQ-024. |

**Acceptance criteria**

1. Given a verification status was changed, then the action and its date appear.
2. Given the history, then entries cannot be edited through the admin website.
3. Given a verification, approval, rejection, restoration, correction or deletion, then the action appears with its date and the affected item.
4. Given an entry on a citizen record, then it does not show the record's content.

#### FR-ADMIN-009 — View open privacy matters

| Field | Detail |
|---|---|
| Description | The system shall show the Admin open withdrawals, data requests, failed removals and unverified provider points. |
| Actor | Admin |
| Trigger or precondition | The Admin opens the privacy view. |
| Expected system behaviour | Each matter shows its kind, date, status and next step, with limited citizen information. |
| Expected outcome | Privacy obligations are not lost among other work. |
| Alternative or failure behaviour | If there are none, the view says so. If the list cannot be loaded, the failure is shown. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 13.2, 19.1 |
| Business rules | BR-019, BR-041, BR-046 |
| Dependencies and open questions | See OQ-046, OQ-047. |

**Acceptance criteria**

1. Given one open withdrawal and one open deletion request, then both are listed under their own kind.
2. Given a matter is completed, then it leaves the open list and stays in the history.
3. Given the list, then FR-RECORD-009 is respected.

### 6.18 Scheme and Source Administration

**Area status:** Confirmed Scope. Maintaining the catalogue.

#### FR-SCHEME-001 — Add scheme information

| Field | Detail |
|---|---|
| Description | The system shall let the Admin add a scheme with its eligibility, benefit, document, procedure, authority and applicability information. |
| Actor | Admin |
| Trigger or precondition | A scheme has been selected for the catalogue. |
| Expected system behaviour | The Admin enters the information. Missing parts can be left marked as missing. |
| Expected outcome | The scheme exists in the maintained catalogue as unverified. |
| Alternative or failure behaviour | If saving fails, the user is told and the entered information is not shown as saved. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 14.2 |
| Business rules | BR-001, BR-002, BR-003 |
| Dependencies and open questions | Selection of schemes is a separate research exercise. See OQ-001. |

**Acceptance criteria**

1. Given a new scheme is saved, then it is shown as unverified.
2. Given a missing part, then it is shown as missing and not left unexplained.

#### FR-SCHEME-002 — View complete scheme information

| Field | Detail |
|---|---|
| Description | The system shall let the Admin view all recorded information on a scheme. |
| Actor | Admin |
| Trigger or precondition | The Admin opens a scheme. |
| Expected system behaviour | Information, sources, statuses, review dates and open issues are shown together. |
| Expected outcome | The full state of a scheme is visible. |
| Alternative or failure behaviour | If the scheme cannot be opened, the user is told. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 13.2 |
| Business rules | BR-006, BR-019 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a scheme, then its information, sources and statuses are all visible.
2. Given a detail, then its own status and source can be identified and not only those of the whole scheme.
3. Given a missing part, then it is shown as missing and not left out of the view.
4. Given an open conflict or a due review, then it is visible in the scheme view.
5. Given the scheme cannot be opened, then the user is told and no partial content is presented as complete.

#### FR-SCHEME-003 — Edit scheme information

| Field | Detail |
|---|---|
| Description | The system shall let the Admin change scheme information. |
| Actor | Admin |
| Trigger or precondition | The Admin edits a scheme. |
| Expected system behaviour | The change is saved, and changed details that had been verified lose that status until reviewed. |
| Expected outcome | Information can be kept up to date without carrying over old verification. |
| Alternative or failure behaviour | If saving fails, the earlier information stays in effect. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Section 13.2 |
| Business rules | BR-006 |
| Dependencies and open questions | If the pipeline is approved, a change to a published scheme is prepared in a separate draft (FR-PIPE-051), and the loss of verified status applies to the edited value in that draft. |

**Acceptance criteria**

1. Given a verified detail is edited, then its status is no longer verified.
2. Given saving fails, then the earlier value is still used.

#### FR-SCHEME-004 — Manage source references of a scheme

| Field | Detail |
|---|---|
| Description | The system shall let the Admin add, change or withdraw the source references of a scheme. |
| Actor | Admin |
| Trigger or precondition | The Admin manages the sources of a scheme. |
| Expected system behaviour | References can be linked to details. Before a reference is withdrawn, the affected details are shown. |
| Expected outcome | Source links stay accurate. |
| Alternative or failure behaviour | If the withdrawal leaves a verified detail without a source, that detail becomes unverified. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 20.1 |
| Business rules | BR-004 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given the only source of a detail is withdrawn, then the detail is no longer verified.
2. Given a withdrawal, then the affected details are shown before it is confirmed.

#### FR-SCHEME-005 — Change the verification status of scheme information

| Field | Detail |
|---|---|
| Description | The system shall let the Admin change a verification status only as part of a recorded review. |
| Actor | Admin |
| Trigger or precondition | The Admin wants to change a status. |
| Expected system behaviour | The change requires a review outcome under FR-VERIFY-002. Marking as verified requires a linked official source. |
| Expected outcome | No information becomes verified by accident. |
| Alternative or failure behaviour | If a requirement is not met, the change is refused with the reason. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 20.1 |
| Business rules | BR-004, BR-006 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given no linked source, when the Admin tries to mark a detail verified, then the change is refused.
2. Given a status change, then a matching review entry exists.

#### FR-SCHEME-006 — Record review notes

| Field | Detail |
|---|---|
| Description | The system shall let the Admin record notes with a scheme review. |
| Actor | Admin |
| Trigger or precondition | A review is carried out. |
| Expected system behaviour | The note is kept with the review and is not presented to citizens. |
| Expected outcome | The reasoning behind a decision is preserved. |
| Alternative or failure behaviour | If no note is added, the review can still be completed. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.2, 20.1 |
| Business rules | None |
| Dependencies and open questions | See OQ-023. |

**Acceptance criteria**

1. Given a review note, then it is visible in the review history.
2. Given a review note, then the assistant does not speak it to citizens.

#### FR-SCHEME-007 — Identify incomplete schemes

| Field | Detail |
|---|---|
| Description | The system shall show which parts of a scheme are missing. |
| Actor | Admin |
| Trigger or precondition | A scheme lacks eligibility, benefit, document, procedure, authority, applicability or source information. |
| Expected system behaviour | The missing parts are named in the scheme view and the scheme is shown as incomplete. |
| Expected outcome | The Admin knows what to complete. |
| Alternative or failure behaviour | If a part is officially not published, it can be recorded as such instead of missing. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 14.3, 20.1 |
| Business rules | BR-006 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a scheme without document information, then "documents" is named as missing.
2. Given all parts are recorded, then the scheme is not shown as incomplete.

#### FR-SCHEME-008 — Mark information as outdated

| Field | Detail |
|---|---|
| Description | The system shall let the Admin mark scheme information as outdated. |
| Actor | Admin |
| Trigger or precondition | The Admin finds that information is no longer current. |
| Expected system behaviour | The information gets the outdated status with a reason and stays visible for review. |
| Expected outcome | Old information is kept as history and not presented as current. |
| Alternative or failure behaviour | If only part of a scheme is outdated, only that part is marked. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 20.4 |
| Business rules | BR-022, BR-048 |
| Dependencies and open questions | FR-SCHEME-016 covers the immediate effect of a changed detail status on guidance. This requirement covers only the decision that information is outdated. See OQ-012. |

**Acceptance criteria**

1. Given a detail is marked outdated, then citizens are not given it as current.
2. Given one detail is outdated, then the status of other details is unchanged.
3. Given information is marked outdated, then the reason, date and person are recorded.

#### FR-SCHEME-009 — Manage open conflicts of a scheme

| Field | Detail |
|---|---|
| Description | The system shall show the open source conflicts of a scheme in the scheme view. |
| Actor | Admin |
| Trigger or precondition | A scheme has a conflict recorded under FR-VERIFY-007. |
| Expected system behaviour | The affected detail, each version and its source are shown side by side. |
| Expected outcome | The Admin can review the conflict in context. |
| Alternative or failure behaviour | If a source is unavailable, its recorded reference is still shown. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 20.3 |
| Business rules | BR-007, BR-023 |
| Dependencies and open questions | See OQ-011. |

**Acceptance criteria**

1. Given an open conflict, then each conflicting version and its source are visible in the scheme view.
2. Given one of the sources is unavailable, then its recorded reference and version are still shown.
3. Given an open conflict, when the Admin tries to mark the detail verified without recording a resolution, then this is refused.
4. Given a resolution is recorded under FR-VERIFY-008, then the conflict is no longer shown as open and remains in the history.
5. Given a conflict on one detail, then the status of unrelated details is unchanged.

#### FR-SCHEME-010 — Control whether a scheme is available to the assistant

| Field | Detail |
|---|---|
| Description | The system shall make a scheme version available for citizen guidance only when the Admin explicitly publishes an approved version. |
| Actor | Admin |
| Trigger or precondition | A scheme has been prepared and reviewed. |
| Expected system behaviour | Release is refused when applicability in Rajasthan or the official source is not recorded. Publication is a separate action from approval (DEC-020). Before publishing, the Admin sees a preview of what citizens will receive, including the details marked as unconfirmed, and confirms explicitly (DEC-019). An approved but unpublished version does not replace the published one. The Admin can withdraw a released scheme at any time. |
| Expected outcome | Draft schemes do not reach citizens. |
| Alternative or failure behaviour | If a released scheme is withdrawn, later calls no longer use it for guidance. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 14.3, 20.1, 26.2 |
| Business rules | BR-001, BR-002, BR-006, BR-047 |
| Dependencies and open questions | The control is confirmed by DEC-016. In this document, release means publication (DEC-020). Publication requires an approved version (FR-PIPE-047, FR-PIPE-050). In this requirement, "withdraw" means removing the release. The distinct statuses are in FR-SCHEME-012 to FR-SCHEME-014. See OQ-001, OQ-012, OQ-051. |

**Acceptance criteria**

1. Given an unreleased scheme, then discovery does not present it.
2. Given a scheme without recorded Rajasthan applicability, then release is refused.
3. Given a scheme is withdrawn, then later discovery does not present it.
4. Given an approved version, then it is not available to the assistant until the Admin publishes it.
5. Given the Admin starts publication, then a preview is shown and explicit confirmation is required.
6. Given a newer version is approved but not published, then the assistant keeps using the published version.

#### FR-SCHEME-011 — Find a scheme

| Field | Detail |
|---|---|
| Description | The system shall let the Admin find schemes by name, level of government and verification status. |
| Actor | Admin |
| Trigger or precondition | The Admin looks for a scheme. |
| Expected system behaviour | Matching schemes are listed with their status. |
| Expected outcome | The Admin can find a scheme without reading through the whole catalogue. |
| Alternative or failure behaviour | If nothing matches, the view says so. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Section 13.2 |
| Business rules | None |
| Dependencies and open questions | See OQ-023. |

**Acceptance criteria**

1. Given a scheme name, then the matching scheme is listed.
2. Given a status is chosen, then only schemes with that status are listed.
3. Given no scheme matches, then the view says so and does not show unrelated schemes as matches.

#### FR-SCHEME-012 — Suspend a scheme temporarily

| Field | Detail |
|---|---|
| Description | The system shall let the Admin suspend an approved scheme temporarily. |
| Actor | Admin |
| Trigger or precondition | The authority has suspended the scheme, or its information is too doubtful for guidance. |
| Expected system behaviour | A reason is required. It shows whether the authority suspended the scheme or JANSAHAAYAK paused its own guidance. The approved version and history are kept. |
| Expected outcome | A scheme is taken out of guidance without being lost or called discontinued. |
| Alternative or failure behaviour | If suspension cannot be saved, the Admin is told and the scheme is shown as still active. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 11.2, 13.2, 20.4 |
| Business rules | BR-029, BR-039, BR-047 |
| Dependencies and open questions | Official suspension requires an official source reference. See OQ-048, OQ-049. |

**Acceptance criteria**

1. Given a scheme is suspended, when discovery is next performed, then the scheme is not presented as an available option.
2. Given JANSAHAAYAK paused its own guidance, then the assistant does not say that the government suspended the scheme.
3. Given no reason is entered, then suspension is not carried out.
4. Given a suspended scheme, then it can still be viewed with its full history.

#### FR-SCHEME-013 — Withdraw a scheme permanently

| Field | Detail |
|---|---|
| Description | The system shall let the Admin record a scheme as permanently withdrawn. |
| Actor | Admin |
| Trigger or precondition | An official source states that the scheme has been discontinued, or it was included in the catalogue by mistake. |
| Expected system behaviour | The reason is recorded. Discontinuation by the authority requires an official source. The scheme is removed from guidance, and its record is kept for the approved period. |
| Expected outcome | A discontinued scheme is not offered, and past guidance can still be understood. |
| Alternative or failure behaviour | If there is no official confirmation of discontinuation, suspension is offered instead. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 11.2, 13.2, 20.4 |
| Business rules | BR-004, BR-039, BR-047 |
| Dependencies and open questions | See OQ-037, OQ-048, OQ-049. |

**Acceptance criteria**

1. Given discontinuation is selected without an official source, when saving is attempted, then it is refused.
2. Given a withdrawn scheme, then discovery does not present it.
3. Given a withdrawn scheme, then earlier versions and Case Files that refer to it are not changed.
4. Given a scheme is withdrawn, then the user is asked to confirm, and the summary says that this differs from suspension.

#### FR-SCHEME-014 — Mark a scheme as inactive

| Field | Detail |
|---|---|
| Description | The system shall let the Admin mark a continuing scheme as inactive when it currently has no open or announced application period. |
| Actor | Admin |
| Trigger or precondition | The scheme still exists, but citizens cannot apply for it at present. |
| Expected system behaviour | The scheme stays in the catalogue and remains subject to review. Guidance may describe it as not currently open. |
| Expected outcome | A recurring scheme between two periods is neither offered as open nor treated as discontinued. |
| Alternative or failure behaviour | If it is not known whether the scheme continues, its availability is shown as unknown. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 11.2, 13.2 |
| Business rules | BR-034, BR-047 |
| Dependencies and open questions | See OQ-048, OQ-049. |

**Acceptance criteria**

1. Given an inactive scheme, when a citizen asks about it by name, then the assistant says that no open application period is recorded.
2. Given an inactive scheme, then it is still listed for scheduled review.
3. Given a verified new application period is approved, then the scheme can become active again.

#### FR-SCHEME-015 — Restore a suspended or inactive scheme after review

| Field | Detail |
|---|---|
| Description | The system shall make a suspended or inactive scheme available again only after its information has been reviewed and approved. |
| Actor | Admin |
| Trigger or precondition | The reason for suspension or inactivity no longer applies. |
| Expected system behaviour | Details that may have changed are listed for review. Approval and restoration are recorded. |
| Expected outcome | A scheme does not return with old information. |
| Alternative or failure behaviour | If some details remain unconfirmed, the approved rule on partial publication applies. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 13.2, 20.1 |
| Business rules | BR-029, BR-047, BR-049 |
| Dependencies and open questions | See OQ-048, OQ-049. |

**Acceptance criteria**

1. Given a suspended scheme that has not been reviewed since its suspension, when restoration is attempted, then it is refused.
2. Given a restoration, then the person, date, reason and approved version are recorded.
3. Given a permanently withdrawn scheme, then ordinary restoration is not offered; including it again requires a new approval with a reason.
4. Given a deadline passed during suspension, then it is not shown as active after restoration.

#### FR-SCHEME-016 — Change the status of a single scheme detail

| Field | Detail |
|---|---|
| Description | The system shall let the Admin mark a single published detail as unverified, outdated, conflicting or unavailable without taking the whole scheme out of guidance. |
| Actor | Admin |
| Trigger or precondition | One detail is doubtful while the rest of the scheme remains supported. |
| Expected system behaviour | The change takes effect at once for the assistant. Other details keep their own status. |
| Expected outcome | Citizens keep access to what is confirmed and are told what is not. |
| Alternative or failure behaviour | If the detail is essential under the approved rule, for example applicability in Rajasthan, the Admin is asked to suspend the scheme. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 13.2 |
| Business rules | BR-006, BR-048 |
| Dependencies and open questions | Partial publication is allowed under DEC-018. The list of essential details depends on OQ-032. FR-SCHEME-008 covers marking information as outdated. See OQ-032, OQ-049. |

**Acceptance criteria**

1. Given a benefit amount is marked unverified, when a citizen asks about the benefit, then no amount is stated as confirmed and the eligibility guidance is unaffected.
2. Given a deadline is marked outdated and eligibility remains verified, then eligibility can still be explained.
3. Given two sources conflict on a required document, then only that requirement is described as uncertain.
4. Given a detail is marked, then the reason, date and person are recorded.

#### FR-SCHEME-017 — Review the impact of an incorrect update

| Field | Detail |
|---|---|
| Description | The system shall show which retained assistance records and Case Files relied on a scheme version found to be incorrect. |
| Actor | Admin |
| Trigger or precondition | The Admin identifies a published version or detail as incorrect. |
| Expected system behaviour | The period in which it was in use and the retained records that relied on it are shown, with limited citizen information. |
| Expected outcome | The Admin knows how far the error may have reached. |
| Alternative or failure behaviour | If some calls were not retained, the view says that its result may be incomplete. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 14.4 |
| Business rules | BR-036, BR-039 |
| Dependencies and open questions | Taking the information out of use and restoring an earlier version are covered by FR-SCHEME-016 and FR-PIPE-056. See OQ-035, OQ-049. |

**Acceptance criteria**

1. Given an incorrect version was used in two retained Case Files, then both are listed.
2. Given calls without retained records may have used it, then the view states that they cannot be identified.
3. Given the impact view is opened, then no citizen is contacted automatically.

#### FR-SCHEME-018 — Record the kind of application period

| Field | Detail |
|---|---|
| Description | The system shall record whether a scheme's application period is dated, continuous, announced for the future, not announced or unknown. |
| Actor | Admin |
| Trigger or precondition | Application information is entered or reviewed. |
| Expected system behaviour | A dated period has an opening and closing date where officially stated. A continuous period needs an official basis. "Not announced" and "unknown" have no dates. |
| Expected outcome | The assistant can describe the real situation without inventing a date. |
| Alternative or failure behaviour | If only one date is published, the other is recorded as not announced. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 11.2, 20.4 |
| Business rules | BR-022, BR-034 |
| Dependencies and open questions | See OQ-038, OQ-049. |

**Acceptance criteria**

1. Given the closing date is published but not the opening date, then the opening date is shown as not announced.
2. Given "continuous" is selected without an official source, when approval is attempted, then it is refused.
3. Given no date has been announced, then last year's date is not entered or shown as an expected date.

#### FR-SCHEME-019 — Identify an application period that has ended

| Field | Detail |
|---|---|
| Description | The system shall treat a dated application period as ended once its recorded closing date has passed and list the scheme for review. |
| Actor | Admin |
| Trigger or precondition | The verified closing date has passed. |
| Expected system behaviour | From then on the period is not offered as open. An extension counts only after it has been verified and approved. |
| Expected outcome | Citizens are not sent to an application that has closed. |
| Alternative or failure behaviour | If the closing date is unverified or conflicting, the status is "not confirmed" and not open. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.4 |
| Business rules | BR-022, BR-034 |
| Dependencies and open questions | This is a change of availability caused by a date, not an approval of new information. See OQ-012, OQ-049. |

**Acceptance criteria**

1. Given a closing date of yesterday, when a citizen asks today, then the assistant says that the recorded period has ended.
2. Given a closing date of today, then the assistant says that today is the recorded last day and that the official channel must be checked.
3. Given an extension is reported but not approved, then the new date is not stated as confirmed.
4. Given a period has ended, then the scheme appears for review without being marked as discontinued.

#### FR-SCHEME-020 — Show scheme information by academic year

| Field | Detail |
|---|---|
| Description | The system shall show the Admin which year-specific details of a scheme exist for each academic year and which are missing. |
| Actor | Admin |
| Trigger or precondition | A scheme has details that can change by year. |
| Expected system behaviour | Eligibility, income limits, benefits, documents, application dates and other yearly conditions are shown by year with their status. |
| Expected outcome | Gaps for the new year are visible before citizens ask. |
| Alternative or failure behaviour | If a detail applies to several years, its stated range is shown. If no year is stated, "not stated" is shown. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 13.2 |
| Business rules | BR-033 |
| Dependencies and open questions | FR-PIPE-026 covers how the year is kept with each value. See OQ-038, OQ-049. |

**Acceptance criteria**

1. Given details for two years, then they can be viewed separately.
2. Given an income limit for last year only, then the current year shows it as missing.
3. Given a detail that officially applies until changed, then it is shown as continuing with its source and is not listed as missing.

#### FR-SCHEME-021 — Prevent unverified reuse of an earlier year's information

| Field | Detail |
|---|---|
| Description | The system shall not present an earlier year's detail as current-year guidance unless its continued application has been verified. |
| Actor | Citizen |
| Trigger or precondition | A citizen asks about a scheme whose current-year detail is missing or unverified. |
| Expected system behaviour | The assistant says that the current-year detail is not confirmed. It may mention the earlier year's detail only if it clearly names that year and says that it may change. |
| Expected outcome | Last year's rule is not taken for this year's. |
| Alternative or failure behaviour | If the citizen asks whether the earlier detail still applies, the assistant refers to the official channel. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.4 |
| Business rules | BR-022, BR-029, BR-033 |
| Dependencies and open questions | Whether the earlier detail should be mentioned at all needs approval. See OQ-038, OQ-049. |

**Acceptance criteria**

1. Given only last year's income limit is verified, when a citizen asks for this year's, then the assistant says that it is not confirmed.
2. Given the earlier limit is mentioned, then its academic year is stated in the same answer.
3. Given eligibility is compared with an earlier year's condition, then the result is described as not confirmed for the current year.
4. Given an earlier year's detail exists only in a superseded version, then it is not mentioned to the citizen.

#### FR-SCHEME-022 — Distinguish the kind of scheme or notification

| Field | Detail |
|---|---|
| Description | The system shall record whether a catalogue entry is an ongoing scheme, a recurring programme, a single-year scholarship, a one-time programme or a temporary announcement. |
| Actor | Admin |
| Trigger or precondition | An entry is created or reviewed. |
| Expected system behaviour | The kind is shown with the entry and affects its review. An announcement is linked to its scheme where one exists and is not presented as a separate scheme. |
| Expected outcome | Short-lived notices and continuing schemes are not confused. |
| Alternative or failure behaviour | If the kind is unclear, it is recorded as undecided and the entry cannot be released. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 14.2, 20.1 |
| Business rules | BR-035 |
| Dependencies and open questions | See OQ-038, OQ-048, OQ-049. |

**Acceptance criteria**

1. Given an announcement of dates for an existing scheme, then discovery presents the scheme once and not the announcement as a second scheme.
2. Given a one-time programme has ended, then it is not shown as expected again unless an official source says so.
3. Given a recurring programme's period has ended, then the programme is not marked withdrawn for that reason.
4. Given an announcement expires, then the continuing information of the scheme is unchanged.

#### FR-SCHEME-023 — Record a report of incorrect scheme information

| Field | Detail |
|---|---|
| Description | The system shall record a report that published scheme information or given guidance may be wrong. |
| Actor | Admin |
| Trigger or precondition | A citizen or the Admin points out a possible error. |
| Expected system behaviour | The scheme, the detail, what is said to be wrong and the date are recorded and listed for review. The reporting citizen's identity is recorded only if follow-up is wanted and consent exists. |
| Expected outcome | Possible errors are examined and not lost. |
| Alternative or failure behaviour | If the detail cannot be identified, the report is linked to the scheme as a whole or kept as general. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 14.4, 20.1 |
| Business rules | BR-012, BR-022, BR-039 |
| Dependencies and open questions | Found in audit round one: without it, an incorrect update could be identified only by chance. See OQ-035, OQ-049. |

**Acceptance criteria**

1. Given a citizen says during a call that an amount is wrong, then the assistant does not change or confirm the amount, and the report is listed for review.
2. Given a report, then the published information is unchanged until the Admin acts.
3. Given the citizen does not consent to retention, then the report contains no information that identifies them.
4. Given a report is closed, then the decision and reason are recorded.

### 6.19 Assistance and Case File Administration

**Area status:** Confirmed Scope. Finding and viewing assistance records and Case Files. FR-CASEADM-004 to FR-CASEADM-006 are withdrawn.

#### FR-CASEADM-001 — Search assistance records and Case Files

| Field | Detail |
|---|---|
| Description | The system shall let the Admin search assistance records and Case Files. |
| Actor | Admin |
| Trigger or precondition | The Admin looks for a record. |
| Expected system behaviour | The search uses approved criteria such as reference, date, scheme or status, and returns limited information. |
| Expected outcome | The right record can be found. |
| Alternative or failure behaviour | If nothing matches, the view says so. |
| Priority | Should Have |
| Decision status | Confirmed Scope |
| Vision | Section 13.2 |
| Business rules | BR-012, BR-019 |
| Dependencies and open questions | Search criteria need specification; the reference number is proposed. See OQ-016. |

**Acceptance criteria**

1. Given an existing reference number, then its record is found.
2. Given the results, then FR-RECORD-009 is respected.
3. Given no record matches, then the view says so and reveals nothing about other records.

#### FR-CASEADM-002 — View an assistance record in full

| Field | Detail |
|---|---|
| Description | The system shall let the Admin view the permitted call details and summary of an assistance record. |
| Actor | Admin |
| Trigger or precondition | The Admin opens an assistance record. |
| Expected system behaviour | The permitted details, the summary, outcome, consent outcome and follow-up needs are shown. |
| Expected outcome | The Admin understands what happened. |
| Alternative or failure behaviour | If a part is missing, it is shown as missing. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 19.4 |
| Business rules | BR-012, BR-017, BR-019 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a record, then its summary, outcome and consent outcome are visible.
2. Given a record, then no full call audio is offered.

#### FR-CASEADM-003 — View a Case File in full

| Field | Detail |
|---|---|
| Description | The system shall let the Admin view the full recorded contents of a Case File. |
| Actor | Admin |
| Trigger or precondition | The Admin opens a Case File. |
| Expected system behaviour | All recorded parts are shown with the statement required by FR-CASE-015. |
| Expected outcome | The Admin sees the same guidance the citizen received. |
| Alternative or failure behaviour | If a part is empty, the view says whether it was not discussed or is missing. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 18.2 |
| Business rules | BR-013, BR-019 |
| Dependencies and open questions | Final contents are proposed. See OQ-016. |

**Acceptance criteria**

1. Given a Case File, then every recorded part is visible.
2. Given a Case File view, then the non-government statement is visible.

#### FR-CASEADM-004 — Review pending assistance

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | FR-RECORD-005 and FR-ADMIN-006 (remaining administrative items) |
| Former description | The system shall let the Super Admin see which assistance cases are still open. |
| Former priority and status | Must Have; Confirmed Scope |
| Former vision reference | Sections 13.2, 17.1 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given one open and one completed case, then only the open case is listed as open. 2. Given an open case, then its creation date is visible. |

#### FR-CASEADM-005 — Update the status of a human-assistance request

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | None |
| Former description | The system shall let the Super Admin change the status of a human-assistance request. |
| Former priority and status | Should Have (recommended as Must Have once approved or validated); Proposed |
| Former vision reference | Proposed clarification requiring approval; related to Sections 13.2, 17.3 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given a request is moved to in progress, then every view shows that status. 2. Given a request is completed, then an outcome under FR-HUMAN-009 is required. 3. Given saving the new status fails, then the earlier status remains and the user is told. |

#### FR-CASEADM-006 — See the information needed to resolve a case

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | FR-CASEADM-002 and FR-CASEADM-003 (viewing records and Case Files) |
| Former description | The system shall show the Super Admin the reason, summary, relevant schemes and permitted contact details of a human-assistance request together. |
| Former priority and status | Must Have; Confirmed Scope |
| Former vision reference | Sections 13.2, 17.3 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given a request with a Case File, then the Case File can be reached from the request. 2. Given a request, then its reason and permitted contact details are visible. 3. Given no Case File exists, then the request still shows its reason and permitted contact details and says that there is no Case File. |

### 6.20 Consent and Citizen Privacy Interactions

**Area status:** Confirmed Scope. The consent principle is confirmed. The mechanism is proposed, and its wording is unresolved.

#### FR-CONSENT-001 — Give the required notice content

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen what information is collected, why, how it is used, that external technology providers may process it, whether follow-up will occur, whether a Case File or summary will be sent and by which route, and how to ask about their information. |
| Actor | Citizen |
| Trigger or precondition | Information is about to be collected for retention. |
| Expected system behaviour | The approved notice is given in the conversation language, by voice or in writing on WhatsApp, in a form the citizen can follow, and can be repeated. |
| Expected outcome | The citizen can make an informed choice. |
| Alternative or failure behaviour | If the notice is not available in the language used, the assistant does not ask for retention consent in that language. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Sections 19.2, 19.1 |
| Business rules | BR-011, BR-044, BR-051 |
| Dependencies and open questions | Wording is unresolved and requires legal review. No compliance is claimed. See OQ-006, OQ-014, OQ-018, OQ-021, OQ-045. |

**Acceptance criteria**

1. Given the notice is spoken, then every content item named in the description is covered.
2. Given the citizen asks for repetition, then the notice is repeated.
3. Given the notice mentions data handled by a provider, then FR-RECORD-023 applies.

#### FR-CONSENT-002 — Obtain consent before retention

| Field | Detail |
|---|---|
| Description | The system shall obtain the citizen's consent before retaining their information in an assistance record or Case File. |
| Actor | Citizen |
| Trigger or precondition | The notice has been given. |
| Expected system behaviour | The assistant asks a clear question and accepts only a clear agreement. Silence or an unclear answer is not agreement. |
| Expected outcome | No optional record is kept without agreement. |
| Alternative or failure behaviour | If the answer is unclear, the assistant asks once more and then treats it as a refusal. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 19, 19.1, 19.2 |
| Business rules | BR-011, BR-024, BR-040, BR-042 |
| Dependencies and open questions | The consent principle is confirmed; the mechanism is proposed and unresolved. See OQ-006, OQ-014, OQ-018. |

**Acceptance criteria**

1. Given no clear agreement, then no optional record is retained.
2. Given silence after the question, then it is not recorded as consent.
3. Given consent is refused, then FR-CONSENT-004 applies.
4. Given the information concerns a minor, then FR-CONSENT-011 applies before anything is retained.
5. Given consent was given for retention, then it is not treated as consent for messages.

#### FR-CONSENT-003 — Record the consent outcome

| Field | Detail |
|---|---|
| Description | The system shall record the consent outcome for each purpose the citizen was asked about. |
| Actor | Admin |
| Trigger or precondition | The citizen answered a consent question. |
| Expected system behaviour | The outcome, date and time, purpose, notice version, conversation language and the call or other context are recorded as the approved consent-evidence rule requires. |
| Expected outcome | It can later be shown what was agreed. |
| Alternative or failure behaviour | If the outcome cannot be recorded, the information is not retained. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Section 19.2 |
| Business rules | BR-011, BR-040 |
| Dependencies and open questions | What may be kept after a refusal, as evidence of that refusal, requires review. See OQ-006, OQ-007, OQ-020. |

**Acceptance criteria**

1. Given agreement to retention but not to messages, then the two outcomes are recorded separately.
2. Given a recorded outcome, then the notice version it refers to can be identified.
3. Given any recorded outcome, then its date and time, language and context can be identified.
4. Given a citizen changes their answer, then both outcomes remain visible in order and the latest one applies.
5. Given consent was given for a minor, then the stated relationship of the consenting person is recorded.

#### FR-CONSENT-004 — Respect refusal of consent

| Field | Detail |
|---|---|
| Description | The system shall accept a refusal of consent without pressing the citizen to change it. |
| Actor | Citizen |
| Trigger or precondition | The citizen refuses consent for a purpose. |
| Expected system behaviour | The assistant acknowledges the refusal, explains any practical effect once and does not carry out that purpose. |
| Expected outcome | The citizen's choice is respected. |
| Alternative or failure behaviour | If a requested function cannot work without the information, the assistant explains this and offers an alternative. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 19.2, 19.1 |
| Business rules | BR-011, BR-012 |
| Dependencies and open questions | Continuing with basic information after refusal is covered by FR-CASE-014. Temporary information after a refusal is covered by FR-CONSENT-018. See OQ-020. |

**Acceptance criteria**

1. Given a refusal, then the purpose refused is not carried out.
2. Given a refusal, then the same consent question is not asked again unless the citizen requests a function that needs it.
3. Given a refusal of retention, then general scheme guidance remains available in the same call.

#### FR-CONSENT-005 — Explain that record retention is optional

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen that keeping an assistance record is optional and what it makes possible. |
| Actor | Citizen |
| Trigger or precondition | Retention consent is requested. |
| Expected system behaviour | The assistant explains in plain language the benefit of a record and that basic information is available without one. |
| Expected outcome | The citizen does not think they must agree to get basic help. |
| Alternative or failure behaviour | If the citizen asks for more detail, FR-CONSENT-006 applies. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Sections 19.2, 19.3 |
| Business rules | BR-011 |
| Dependencies and open questions | Wording requires review. See OQ-006. |

**Acceptance criteria**

1. Given the consent question, then its optional nature was stated before the answer.
2. Given the explanation, then it names what a record makes possible and says that basic information is available without one.
3. Given the explanation, then it contains no statement that refusal affects eligibility or any government decision.
4. Given the citizen asks a question before deciding, then FR-CONSENT-006 applies, and the question is not recorded as agreement.
5. Given the citizen refuses after the explanation, then FR-CONSENT-004 applies.

#### FR-CONSENT-006 — Answer questions about citizen information

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen how to ask for clarification about information held about them. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks what is held, why, or whom to contact. |
| Expected system behaviour | The assistant answers in general terms from the approved notice and gives the approved information route. It does not reveal specific record contents without verification. |
| Expected outcome | The citizen has a general answer or knows its limit, and knows how to make a request about their own information. |
| Alternative or failure behaviour | If the assistant cannot answer, it asks for clarification where this could help. Otherwise it says that it has no verified answer, does not guess, and gives the approved information route or says that none has been approved. The question is not passed to a person, and no callback is offered (BR-050). |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Section 19.2 |
| Business rules | BR-012, BR-018, BR-050 |
| Dependencies and open questions | The information route is not defined. This requirement covers general questions only; a request for access, correction or deletion falls under FR-RECORD-020 and FR-RECORD-021. Whether a contact for questions about personal data must be published needs legal review. See OQ-006, OQ-008, OQ-014, OQ-046. |

**Acceptance criteria**

1. Given a question about information use, then the answer is consistent with the approved notice.
2. Given an unverified caller, then no specific record content is revealed.
3. Given a question that the approved notice does not answer, then the assistant states the limit and invents no answer.
4. Given such a question, then it is not recorded for a person to answer and no callback is offered.

#### FR-CONSENT-007 — Handle withdrawal of consent

| Field | Detail |
|---|---|
| Description | The system shall let a citizen withdraw consent they gave earlier. |
| Actor | Citizen |
| Trigger or precondition | The citizen says they no longer agree to retention or contact. |
| Expected system behaviour | The request is recorded, further use for that purpose stops, and the approved deletion policy is applied. |
| Expected outcome | Consent remains the citizen's choice after it was given. |
| Alternative or failure behaviour | If the citizen's identity must be confirmed first, the assistant explains this. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Proposed clarification requiring approval; related to Sections 19.1, 19.5 |
| Business rules | BR-011, BR-040, BR-041 |
| Dependencies and open questions | The vision lists withdrawal only as a matter for legal review. The procedure is undefined. Effects on existing records, providers and communication are in FR-CONSENT-019 to FR-CONSENT-021. See OQ-006, OQ-007, OQ-008, OQ-014, OQ-023, OQ-042. |

**Acceptance criteria**

1. Given a withdrawal of contact consent is recorded, then no further follow-up is started for that purpose.
2. Given a withdrawal during a call, then information covered by it is not retained after the call.
3. Given a withdrawal is recorded, then its date and time, purpose and route are recorded.
4. Given a withdrawal for one purpose, then consent for other purposes is unchanged unless the citizen withdraws it too.
5. Given identity cannot be confirmed, then the request is recorded, the approved alternative route is given and no information is disclosed.

#### FR-CONSENT-008 — Avoid collecting unnecessary or sensitive information

| Field | Detail |
|---|---|
| Description | The system shall not ask for personal information that is not needed for the current assistance purpose. |
| Actor | Citizen |
| Trigger or precondition | Any point in a call. |
| Expected system behaviour | The assistant gives basic guidance without asking for identity numbers, bank details, passwords or one-time codes, and advises the citizen not to share them if they begin to. |
| Expected outcome | Citizens do not hand over information the service does not need. |
| Alternative or failure behaviour | If the citizen shares such information anyway, it is not included in the record or summary. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 19.1, 23 |
| Business rules | BR-012 |
| Dependencies and open questions | The specific list of excluded information is a proposed clarification of the confirmed minimum-collection principle. See OQ-014. |

**Acceptance criteria**

1. Given any standard guidance journey, then no identity number, bank detail, password or one-time code is requested.
2. Given the citizen states an identity number, then it does not appear in the assistance record.

#### FR-CONSENT-009 — Establish the caller's relationship to a minor

| Field | Detail |
|---|---|
| Description | The system shall ask whether the caller is the parent, the guardian or another person when information about a minor is to be retained. |
| Actor | Citizen |
| Trigger or precondition | The request concerns a person who is a minor under the approved rule, and retention or follow-up is wanted. |
| Expected system behaviour | The caller states the relationship. It is treated as a statement and not as proof of authority. |
| Expected outcome | The correct approved rule can be applied before anything about the minor is retained. |
| Alternative or failure behaviour | If the caller does not answer or the answer is unclear, FR-CONSENT-012 applies. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Sections 16.1, 19.1, 19.5 |
| Business rules | BR-012, BR-042 |
| Dependencies and open questions | Who counts as a minor, and what evidence of authority is needed, must be settled by legal review. No age is assumed here. See OQ-018, OQ-040, OQ-047. |

**Acceptance criteria**

1. Given retention is wanted for a minor's journey, when consent is about to be requested, then the caller's relationship has been asked.
2. Given only general guidance is wanted, then the relationship is not requested.
3. Given the caller says they are the parent, then the record shows "stated by caller" and not "verified".
4. Given the caller's answer is unclear, then no information about the minor is retained.

#### FR-CONSENT-010 — Limit information collected about a minor

| Field | Detail |
|---|---|
| Description | The system shall ask about a minor only for facts used by a documented scheme condition or needed for an agreed follow-up. |
| Actor | Citizen |
| Trigger or precondition | The caller asks for help for a person who may be a minor. |
| Expected system behaviour | General facts such as class or course are used for guidance. The minor's name, exact date of birth, identity number, contact details and school name are not requested for guidance alone. |
| Expected outcome | Guidance for a child does not create an unnecessary profile of the child. |
| Alternative or failure behaviour | If a documented condition needs one of these facts, the least detailed form that is sufficient is requested, and the reason is given. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.1, 16.1 |
| Business rules | BR-012, BR-042 |
| Dependencies and open questions | The permitted list needs approval. See OQ-018, OQ-047. |

**Acceptance criteria**

1. Given guidance for a child in a stated class, then the child's name and identity number are not requested.
2. Given a scheme has an age condition, then the question asks only what is needed to assess that condition and does not ask for a full date of birth unless the condition requires it.
3. Given the caller volunteers unnecessary details about the minor, then they do not appear in any retained record.

#### FR-CONSENT-011 — Obtain an authorised adult's consent for a minor's information

| Field | Detail |
|---|---|
| Description | The system shall retain information about a minor only after consent has been given by a person accepted under the approved rule. |
| Actor | Citizen |
| Trigger or precondition | A journey concerns a minor, retention is wanted, and the caller's relationship has been stated. |
| Expected system behaviour | The approved notice for minors is given and the consent question is asked. The record shows who consented, the stated relationship, the purpose, and the date and time. |
| Expected outcome | A minor's information is not retained on the basis of unsuitable consent. |
| Alternative or failure behaviour | If no approved rule, notice or sufficient authority exists, the information is not retained and general guidance continues. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.2, 19.5 |
| Business rules | BR-011, BR-024, BR-042 |
| Dependencies and open questions | Legal review must confirm whose consent is valid and how it is obtained over the phone. See OQ-006, OQ-018, OQ-040, OQ-047. |

**Acceptance criteria**

1. Given no approved rule for minors exists, then no retained record or Case File about a minor is created.
2. Given valid consent under the approved rule, then the consent record contains the stated relationship, purpose, and date and time.
3. Given the authorised adult refuses, then FR-CONSENT-004 applies and general guidance remains available.
4. Given consent was given for one minor, then it is not used for another.

#### FR-CONSENT-012 — Assist a caller without established authority for a minor

| Field | Detail |
|---|---|
| Description | The system shall limit a caller whose authority for a minor is not established to general guidance. |
| Actor | Citizen |
| Trigger or precondition | The caller is another person, such as a relative, neighbour or teacher, or the relationship is unclear. |
| Expected system behaviour | The assistant gives scheme information based on general facts and explains that records, follow-up and earlier information need an authorised person. |
| Expected outcome | The caller can still get useful information without putting the minor's privacy at risk. |
| Alternative or failure behaviour | If the caller insists on a record, the assistant explains the limit once and gives official channels. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 16.1, 19.1 |
| Business rules | BR-011, BR-012, BR-042 |
| Dependencies and open questions | See OQ-040, OQ-047. |

**Acceptance criteria**

1. Given a neighbour asks about scholarships for a child, then general guidance is given and no record about the child is retained.
2. Given such a caller asks for an earlier record about the child, then access is refused without confirming that a record exists.
3. Given the limit is explained, then the caller is not accused of wrongdoing or asked for identity documents.

#### FR-CONSENT-013 — Apply the approved rule on a child's participation

| Field | Detail |
|---|---|
| Description | The system shall ask for a minor to take part in a call only when the approved rule requires it. |
| Actor | Citizen |
| Trigger or precondition | A parent or guardian is calling about a minor. |
| Expected system behaviour | The conversation proceeds with the adult. The child is asked to speak only where an approved rule gives a reason. |
| Expected outcome | Children are not brought into calls without need. |
| Alternative or failure behaviour | If participation is required but the child is not available or not willing, general guidance continues without the function that needs it. |
| Priority | Should Have |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.5 |
| Business rules | BR-042 |
| Dependencies and open questions | Whether the child's own view must be considered is a legal and product question. See OQ-040, OQ-047. |

**Acceptance criteria**

1. Given no approved rule requires participation, then the assistant does not ask to speak to the child.
2. Given the child is not available, then general guidance is not refused for that reason.

#### FR-CONSENT-014 — Handle a minor who calls alone

| Field | Detail |
|---|---|
| Description | The system shall give general guidance to a caller who appears to be a minor without retaining their personal information until an approved rule permits it. |
| Actor | Citizen |
| Trigger or precondition | The caller says, or the stated circumstances indicate, that they are a minor and are calling for themselves. |
| Expected system behaviour | The assistant answers scheme questions using general facts. It does not create a record or arrange a message unless the approved rule allows this, and it suggests involving a parent or guardian where needed. |
| Expected outcome | A student can get information without unsuitable data collection. |
| Alternative or failure behaviour | If it is not clear whether the caller is a minor, the assistant applies the approved rule for uncertain cases and does not infer an age from the voice. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Sections 7.2, 16.1, 19.5 |
| Business rules | BR-011, BR-012, BR-042 |
| Dependencies and open questions | The vision's example of a citizen in Class 11 makes this a common case and not an exception. See OQ-018, OQ-041, OQ-047. |

**Acceptance criteria**

1. Given a caller says they are in Class 11 and asks about scholarships, then scheme guidance is available to them.
2. Given no approved rule for minors who call alone, then no optional record or follow-up message is arranged for a caller identified as a minor.
3. Given the caller's age is unknown, then no age is inferred from the voice or stored.

#### FR-CONSENT-015 — Apply purpose-specific rules for minors

| Field | Detail |
|---|---|
| Description | The system shall apply the approved rule for each purpose separately when information concerns a minor. |
| Actor | Citizen |
| Trigger or precondition | Guidance, retention or written delivery is requested for a minor. |
| Expected system behaviour | Permission for one purpose is not used for another. General guidance without retention is kept separate from purposes that need a record or contact. |
| Expected outcome | The level of protection matches the purpose. |
| Alternative or failure behaviour | If no rule exists for a purpose, that purpose is not carried out for the minor. |
| Priority | Should Have |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.5 |
| Business rules | BR-040, BR-042 |
| Dependencies and open questions | Whether the rules differ by purpose must be decided. See OQ-018, OQ-040, OQ-047. |

**Acceptance criteria**

1. Given consent covers a record but not a message, then no message about the minor is sent.
2. Given no approved rule for messages concerning minors, then no message is arranged and the reason is explained.

#### FR-CONSENT-016 — Explain which assistance needs personal information

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen which requested function needs personal information to be kept and which does not. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks for a function that needs retention or contact, or has refused consent. |
| Expected system behaviour | General scheme guidance is named as available without a retained record. Case Files, later continuation and written delivery are named as needing specific information. |
| Expected outcome | The citizen can refuse one function and still use the others. |
| Alternative or failure behaviour | If it is not decided whether a function needs retention, the function is not offered to a citizen who has refused. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.2 |
| Business rules | BR-011, BR-012 |
| Dependencies and open questions | See OQ-006, OQ-020, OQ-047. |

**Acceptance criteria**

1. Given the citizen refuses retention, when they ask about a scheme, then the call continues with guidance.
2. Given the citizen refuses retention and then asks for a written copy, then the assistant says what information the copy needs and asks for consent only for that purpose.
3. Given the citizen refuses that as well, then no copy is sent and official channels are given.
4. Given any refusal, then the call is not ended for that reason alone.

#### FR-CONSENT-017 — Prevent processing outside the recorded consent

| Field | Detail |
|---|---|
| Description | The system shall carry out a purpose that needs consent only when the latest recorded outcome for that purpose is agreement. |
| Actor | Citizen |
| Trigger or precondition | Retention, linking, follow-up, delivery or another consent-based purpose is about to begin. |
| Expected system behaviour | The latest outcome for that purpose is checked first. A missing, unclear, refused or withdrawn outcome means no. |
| Expected outcome | Consent controls what happens and is not merely recorded. |
| Alternative or failure behaviour | If the outcome cannot be checked, the purpose is not carried out and the reason is recorded without personal details. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.2 |
| Business rules | BR-011, BR-040 |
| Dependencies and open questions | Whether any processing may rest on a basis other than consent is a legal question. See OQ-006, OQ-014, OQ-047. |

**Acceptance criteria**

1. Given agreement to a record but not to messages, when a message would be sent, then it is not sent.
2. Given consent was withdrawn, when a scheduled follow-up becomes due, then it does not take place.
3. Given the consent outcome cannot be retrieved, then the purpose is not carried out.
4. Given a new purpose not covered by the original question, then separate consent is needed.

#### FR-CONSENT-018 — Keep temporary operational information separate after refusal

| Field | Detail |
|---|---|
| Description | The system shall limit information handled after a refusal to what is needed to conduct the current call, plus any minimum the approved rule allows to remain. |
| Actor | Citizen |
| Trigger or precondition | The citizen has refused retention and the call continues. |
| Expected system behaviour | Facts given during the call are used for that call only. They are not moved into an assistance record, Case File or summary. |
| Expected outcome | The citizen can continue without a hidden record being created. |
| Alternative or failure behaviour | If the approved minimum has not been decided, real citizens' information is not handled in a public pilot (BR-024). |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.4, 19.5 |
| Business rules | BR-012, BR-017, BR-045 |
| Dependencies and open questions | Which temporary information is necessary and lawful must be reviewed. See OQ-014, OQ-020, OQ-044, OQ-047. |

**Acceptance criteria**

1. Given refusal, when the call ends, then the facts stated during the call cannot be found in assistance records, Case Files or summaries.
2. Given the approved rule allows a minimum operational entry, then the entry contains only the approved items.
3. Given the citizen asks whether anything is kept, then the answer matches the approved rule and does not claim that nothing is kept unless that is verified.

#### FR-CONSENT-019 — Apply a withdrawal to existing records and Case Files

| Field | Detail |
|---|---|
| Description | The system shall apply the approved withdrawal rule to the assistance records and Case Files kept for the withdrawn purpose. |
| Actor | Admin |
| Trigger or precondition | A withdrawal has been recorded and the citizen's identity or authority has been confirmed as required. |
| Expected system behaviour | The affected records are identified, taken out of optional use at once, and then deleted or kept in limited form according to the approved rule. |
| Expected outcome | A withdrawal also affects information already held. |
| Alternative or failure behaviour | If some information must be kept, only that part remains, with its reason, and it is not used for the withdrawn purpose. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Sections 19.1, 19.4 |
| Business rules | BR-017, BR-041, BR-046 |
| Dependencies and open questions | The effect of withdrawal on past records must be decided with legal review. See OQ-007, OQ-042, OQ-047. |

**Acceptance criteria**

1. Given a withdrawal for retention, then every assistance record and Case File under that purpose is identified and the action taken on each is recorded.
2. Given the approved rule is still being applied, then the affected records are not used for continuation, follow-up or delivery.
3. Given an open data request depends on the information, then the citizen is told of the effect before the request is closed, where the approved route allows it.

#### FR-CONSENT-020 — Apply a withdrawal to information shared with providers

| Field | Detail |
|---|---|
| Description | The system shall record what must be requested from each provider that received the citizen's information when consent is withdrawn. |
| Actor | Admin |
| Trigger or precondition | A withdrawal concerns information that was shared with an authorized service provider. |
| Expected system behaviour | The providers concerned are identified. The approved request or step for each one and its result are recorded. |
| Expected outcome | Copies outside JANSAHAAYAK are not forgotten. |
| Alternative or failure behaviour | If a provider cannot confirm deletion, this is recorded and the citizen is not told that deletion took place. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Unresolved |
| Vision | Operational need requiring approval; supports Sections 19.5, 19.1 |
| Business rules | BR-041, BR-044 |
| Dependencies and open questions | What providers can and must do depends on their verified terms. See OQ-042, OQ-045, OQ-047. |

**Acceptance criteria**

1. Given information was shared with a provider, when consent is withdrawn, then that provider is listed with the step required.
2. Given a provider has not confirmed, then its status is "not confirmed".
3. Given consent is withdrawn, then no further optional information is shared with the provider for that purpose.

#### FR-CONSENT-021 — Tell the citizen the outcome of a withdrawal

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen what has stopped, what will be removed and what may be kept after a withdrawal. |
| Actor | Citizen |
| Trigger or precondition | A withdrawal is received or has been completed. |
| Expected system behaviour | During the call, the assistant confirms that the request was recorded and what stops immediately. The final outcome is given through an approved route if contact is still permitted. |
| Expected outcome | The citizen knows the actual result. |
| Alternative or failure behaviour | If the withdrawal could not be recorded, the citizen is told and given the approved information route. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 19.2, 19.1 |
| Business rules | BR-041, BR-044, BR-046 |
| Dependencies and open questions | The route and timing of the final answer are not decided. See OQ-042, OQ-046, OQ-047. |

**Acceptance criteria**

1. Given a withdrawal is recorded, then the citizen hears what stops immediately.
2. Given some information must be kept, then this and the approved reason are explained in plain language.
3. Given deletion is not complete, then the citizen is not told that it is complete.
4. Given the citizen asks about consequences before withdrawing, then they are explained without discouraging the choice.

### 6.21 Notifications and Follow-up

**Area status:** Confirmed Scope / Requires Validation. Case File delivery by WhatsApp and SMS link is confirmed (DEC-014, DEC-015). Follow-up messages require validation. FR-NOTIFY-001 and FR-NOTIFY-002 are withdrawn.

#### FR-NOTIFY-001 — Acknowledge an assistance request

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | None |
| Former description | The system shall acknowledge a recorded human-assistance request during the same call. |
| Former priority and status | Should Have (recommended as Must Have once approved or validated); Proposed |
| Former vision reference | Proposed clarification requiring approval; related to Sections 13.1, 17.3 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given a request was recorded, then a spoken acknowledgement is given before the call ends. 2. Given recording failed, then no acknowledgement is given. |

#### FR-NOTIFY-002 — Inform the citizen of a callback status change

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Reason | Citizen queries are handled directly by the AI voice assistant. No human operator or handoff is in scope |
| Replaced by | None |
| Former description | The system shall inform the citizen of a change in their callback request through an approved channel. |
| Former priority and status | Could Have; Proposed |
| Former vision reference | Proposed clarification requiring approval; related to Sections 17.3, 13.3 (Project Vision Version 1.0) |
| Former acceptance criteria | 1. Given no approved channel, then the assistant does not promise status updates. 2. Given a message is sent, then consent for follow-up exists. |

#### FR-NOTIFY-003 — Deliver the Case File through the citizen's channel

| Field | Detail |
|---|---|
| Description | The system shall deliver the Case File PDF by the route confirmed for the channel the citizen uses. |
| Actor | Citizen |
| Trigger or precondition | A Case File exists, and the citizen has agreed to receive it. |
| Expected system behaviour | A citizen who uses WhatsApp receives the PDF as a document attachment (FR-WA-013). A voice-only citizen receives an SMS with a Case File link (FR-NOTIFY-005). No other method is offered. |
| Expected outcome | The citizen receives the Case File. |
| Alternative or failure behaviour | If the route is not available or the citizen cannot use it, the assistant says so and repeats the key points by voice or in writing. |
| Priority | Should Have |
| Decision status | Confirmed Scope |
| Vision | Sections 18.3, 26.2 |
| Business rules | BR-011, BR-013, BR-024, BR-040 |
| Dependencies and open questions | Confirmed by DEC-014 and DEC-015, which replace the earlier open list of methods. Citizens who use both channels or cannot open a link are an open case. See OQ-009, OQ-014, OQ-055. |

**Acceptance criteria**

1. Given the citizen has not agreed, then no Case File is delivered.
2. Given a delivered Case File, then it contains the statement required by FR-CASE-015.
3. Given a WhatsApp conversation, then the Case File is sent as a PDF attachment and not only as a link.
4. Given the route is unavailable, then no delivery is promised.

#### FR-NOTIFY-004 — Send follow-up information with consent

| Field | Detail |
|---|---|
| Description | The system shall send follow-up information only to a citizen who agreed to that kind of follow-up. |
| Actor | Citizen |
| Trigger or precondition | There is follow-up information, an approved channel and recorded agreement. |
| Expected system behaviour | The message is limited to the agreed purpose and says how to stop further messages. |
| Expected outcome | Citizens receive only the follow-up they agreed to. |
| Alternative or failure behaviour | If agreement has been withdrawn, nothing is sent. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Sections 13.3, 19.2 |
| Business rules | BR-011, BR-012, BR-040, BR-041 |
| Dependencies and open questions | The feature is in V1 (DEC-004). Which kinds of follow-up message are justified still needs approval. See OQ-004, OQ-006, OQ-009. |

**Acceptance criteria**

1. Given no agreement to follow-up, then no follow-up message is sent.
2. Given a follow-up message, then it states how to stop further messages.

#### FR-NOTIFY-005 — Send a Case File link by SMS

| Field | Detail |
|---|---|
| Description | The system shall send a voice-only citizen an SMS with a secure, time-limited link to the Case File PDF. |
| Actor | Citizen |
| Trigger or precondition | The PDF exists, and the citizen has confirmed the phone number and agreed to the SMS. |
| Expected system behaviour | The SMS names JANSAHAAYAK, contains the link and says that it expires. It contains no personal details from the Case File. |
| Expected outcome | A citizen without WhatsApp can open the Case File. |
| Alternative or failure behaviour | If the SMS is not accepted or not delivered, FR-ERROR-009 applies. If the citizen cannot open links, the key points are repeated by voice. |
| Priority | Should Have |
| Decision status | Confirmed Scope |
| Vision | Sections 18.3, 26.2 |
| Business rules | BR-011, BR-012, BR-013, BR-024, BR-040 |
| Dependencies and open questions | Confirmed by DEC-015. No SMS provider is selected. The link design and expiry belong to later architecture and security stages. See OQ-014, OQ-053, OQ-054, OQ-055. |

**Acceptance criteria**

1. Given the citizen has not agreed or the number is not confirmed, then no SMS is sent.
2. Given a sent SMS, then it contains no eligibility detail, income, category or identity number.
3. Given the delivery status does not confirm delivery, then the citizen and the Admin are not told that the SMS was delivered.

#### FR-NOTIFY-006 — Control access through a Case File link

| Field | Detail |
|---|---|
| Description | The system shall give access through a Case File link only to that one PDF, and only while the link is valid. |
| Actor | Citizen |
| Trigger or precondition | Someone opens a Case File link. |
| Expected system behaviour | A valid link opens the one PDF after any approved access check. An expired, invalid or withdrawn link shows no content and does not say whether a Case File exists. |
| Expected outcome | A link that is forwarded, guessed or opened late reveals as little as possible. |
| Alternative or failure behaviour | If the citizen opens an expired link, the page says that it is no longer valid and how to contact the service. |
| Priority | Should Have |
| Decision status | Confirmed Scope |
| Vision | Sections 18.3, 19.1, 26.2 |
| Business rules | BR-012, BR-018, BR-043 |
| Dependencies and open questions | DEC-015 confirms that the link is secure and time-limited. The validity period, access check, withdrawal of a link and renewal are open; no period is assumed. See OQ-054. |

**Acceptance criteria**

1. Given a link after its approved validity period, then no Case File content is shown.
2. Given a changed link address, then no other citizen's Case File is shown.
3. Given a valid link, then it gives no access to the admin website, other records or other Case Files.

### 6.22 Operational Status and Error Handling

**Area status:** Confirmed Scope. Honest handling of gaps is a confirmed principle. Most service-failure behaviour is a proposed clarification.

#### FR-ERROR-001 — Inform users of an unavailable service

| Field | Detail |
|---|---|
| Description | The system shall tell the user when a function they need is temporarily unavailable. |
| Actor | Citizen, Admin |
| Trigger or precondition | A function needed for the current task is unavailable. |
| Expected system behaviour | The citizen hears, or the Admin sees, which function is unavailable and what they can still do. |
| Expected outcome | The user can decide how to continue. |
| Alternative or failure behaviour | If the whole service is unavailable to callers, FR-CALL-002 applies. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.1, 23 |
| Business rules | BR-050 |
| Dependencies and open questions | See OQ-023, OQ-026. |

**Acceptance criteria**

1. Given scheme information cannot be reached during a call, then the citizen is told that the assistant cannot look it up now.
2. Given any citizen message, then it contains no technical detail.

#### FR-ERROR-002 — Handle a communication failure during a call

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when poor call quality prevents reliable assistance. |
| Actor | Citizen |
| Trigger or precondition | The connection stays open, but the citizen cannot be heard reliably. |
| Expected system behaviour | The assistant says the line is unclear, asks the citizen to move or call again, and does not act on unreliable input. |
| Expected outcome | The citizen knows the problem is the connection. |
| Alternative or failure behaviour | If the connection is lost, FR-CALL-010 applies. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Section 13.1 |
| Business rules | None |
| Dependencies and open questions | See OQ-023, OQ-028. |

**Acceptance criteria**

1. Given persistently unreliable audio, then the assistant names the connection as a possible cause.
2. Given unreliable audio, then no eligibility guidance is based on it.

#### FR-ERROR-003 — Handle failure to produce speech

| Field | Detail |
|---|---|
| Description | The system shall use a prepared spoken message when it cannot produce its normal spoken reply. |
| Actor | Citizen |
| Trigger or precondition | The assistant cannot speak a reply in the conversation language. |
| Expected system behaviour | A prepared message says that there is a problem and asks the citizen to call again or change language. |
| Expected outcome | The citizen does not experience unexplained silence. |
| Alternative or failure behaviour | If no message can be played, the call ends and is treated as interrupted. |
| Priority | Should Have |
| Decision status | Requires Validation |
| Vision | Proposed clarification requiring approval; related to Sections 13.1, 12.2 |
| Business rules | None |
| Dependencies and open questions | Depends on provider capability. Recognition failure is covered by FR-VOICE-010. See OQ-002, OQ-020, OQ-023, OQ-028. |

**Acceptance criteria**

1. Given a reply cannot be spoken, then a prepared message is played where the call allows it.
2. Given the prepared message, then it is in the conversation language where available, and otherwise in another available language.
3. Given speech becomes available again during the call, then the conversation continues from the pending point and earlier facts are kept.
4. Given no message can be played, then the call is treated as interrupted under FR-CALL-010 and is not recorded as completed.
5. Given the message, then it contains no technical or provider detail.

#### FR-ERROR-004 — Handle missing scheme information

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when the scheme or detail they ask about is not in the supported information. |
| Actor | Citizen |
| Trigger or precondition | The citizen asks about a scheme or detail that is not recorded. |
| Expected system behaviour | The assistant says it has no verified information on it and gives an official channel where one is recorded. |
| Expected outcome | The citizen is not given an invented answer. |
| Alternative or failure behaviour | If no channel is recorded, the assistant says so. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 23 |
| Business rules | BR-006, BR-010 |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given a scheme name that is not in the catalogue, then the assistant gives no details about that scheme.
2. Given a missing scheme, then the assistant does not say that the scheme does not exist.

#### FR-ERROR-005 — Handle an unavailable official channel

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when the official source or channel is recorded as unavailable. |
| Actor | Citizen |
| Trigger or precondition | The official source or portal for the guidance is marked unavailable. |
| Expected system behaviour | The assistant says when the channel was last recorded as available, if known, and names the responsible authority. |
| Expected outcome | The citizen is prepared for the problem. |
| Alternative or failure behaviour | If another official channel is recorded, it is given. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 20.1, 13.2 |
| Business rules | BR-004 |
| Dependencies and open questions | Depends on the Admin recording it; automatic checking is not assumed. The status comes from FR-SOURCE-007. See OQ-023. |

**Acceptance criteria**

1. Given a portal marked unavailable, then the citizen is told when it is named.
2. Given a portal marked unavailable, then no unofficial site is suggested.
3. Given the channel's status is unknown, then the assistant does not say that it is working.

#### FR-ERROR-006 — Tell the citizen about conflicting official information

| Field | Detail |
|---|---|
| Description | The system shall tell the citizen when official sources conflict on a detail they ask about. |
| Actor | Citizen |
| Trigger or precondition | The detail is marked conflicting. |
| Expected system behaviour | The assistant says that official sources differ and are under review, chooses no answer and gives the official authority to ask. |
| Expected outcome | The citizen knows not to rely on one version. |
| Alternative or failure behaviour | If the conflict affects a deadline, the assistant advises checking with the authority before relying on either date. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 20.3 |
| Business rules | BR-007 |
| Dependencies and open questions | Whether both versions are read out to the citizen needs approval. See OQ-011. |

**Acceptance criteria**

1. Given a conflicting detail, then neither version is presented as the correct one.
2. Given a conflicting detail, then the responsible authority or official channel is named where recorded.
3. Given no responsible authority or channel is recorded, then the assistant says so and still does not choose a version.

#### FR-ERROR-007 — Handle an incomplete or abandoned journey

| Field | Detail |
|---|---|
| Description | The system shall let a citizen end the journey at any point and still receive the most useful next step. |
| Actor | Citizen |
| Trigger or precondition | The citizen wants to stop before the journey is complete. |
| Expected system behaviour | The assistant gives one next step based on what is known and ends the call politely. |
| Expected outcome | Leaving early does not mean leaving with nothing. |
| Alternative or failure behaviour | If the citizen hangs up, FR-CALL-010 applies. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.1, 14.4 |
| Business rules | BR-011 |
| Dependencies and open questions | See OQ-017, OQ-023. |

**Acceptance criteria**

1. Given the citizen says they must go, then no more questions are asked except one needed for a pending consent decision or data request.
2. Given consent exists, then the record is marked incomplete.

#### FR-ERROR-008 — Handle failed record creation or retrieval

| Field | Detail |
|---|---|
| Description | The system shall tell the user when a record could not be created, updated or retrieved. |
| Actor | Citizen, Admin |
| Trigger or precondition | A record operation fails. |
| Expected system behaviour | The citizen is told that the record or request was not saved and what to do instead. The Admin sees that the operation failed. |
| Expected outcome | Nobody relies on a record that does not exist. |
| Alternative or failure behaviour | If it is not known whether saving succeeded, the user is told that it is not confirmed. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 19, 18.1 |
| Business rules | BR-011 |
| Dependencies and open questions | See OQ-023. |

**Acceptance criteria**

1. Given a Case File could not be created, then no reference number is given.
2. Given a data request could not be saved, then the citizen is told before the call ends.
3. Given retrieval fails, then the view shows a failure and not "no records".

#### FR-ERROR-009 — Handle failed message delivery

| Field | Detail |
|---|---|
| Description | The system shall show the Admin when an SMS with a Case File link was not delivered. |
| Actor | Citizen, Admin |
| Trigger or precondition | An SMS with a Case File link is not accepted or not delivered. |
| Expected system behaviour | The failure is visible with its date and the affected case. The content remains available for another attempt. |
| Expected outcome | The Admin can decide on an alternative. |
| Alternative or failure behaviour | If the delivery status cannot be determined, it is shown as unknown. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Proposed clarification requiring approval; related to Sections 13.3, 18.3 |
| Business rules | None |
| Dependencies and open questions | WhatsApp failures are covered by FR-WA-008. What the citizen is told after the call has ended, and whether sending is repeated, is open. See OQ-009, OQ-023, OQ-053, OQ-054. |

**Acceptance criteria**

1. Given a failed delivery, then it is visible with the related case.
2. Given unknown status, then it is not shown as delivered.
3. Given a failed delivery while the citizen is still on the call, then the citizen is told and hears the key points.

#### FR-ERROR-010 — Hide internal technical detail from citizens

| Field | Detail |
|---|---|
| Description | The system shall describe every failure to citizens in plain language without internal technical detail. |
| Actor | Citizen |
| Trigger or precondition | Any failure is communicated to a citizen. |
| Expected system behaviour | The message states the practical effect and one safe next step, in the conversation language where possible. |
| Expected outcome | The citizen understands what to do. |
| Alternative or failure behaviour | If the cause is unknown, the assistant says that there is a problem and does not speculate. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 23, 20.1 |
| Business rules | None |
| Dependencies and open questions | None identified. |

**Acceptance criteria**

1. Given any failure message, then it contains no error code, system name or provider name.
2. Given any failure message, then it contains a next step.

### 6.23 Scheme Data Pipeline

**Area status:** Proposed, except approval, publication and their safeguards (FR-PIPE-025, FR-PIPE-042, FR-PIPE-047, FR-PIPE-049, FR-PIPE-050, FR-PIPE-052 to FR-PIPE-057), which are confirmed (DEC-016 to DEC-020). How official information is collected, processed, reviewed, approved, published and kept current. The vision confirms official sources, verification and scheme management, but does not describe a pipeline. Automated functions require validation. The pipeline handles scheme information only; citizen information never enters it (DEC-010). Collection is both Admin-led and AI-assisted (DEC-009).

**Stage: Source discovery and registration**

#### FR-PIPE-001 — Register an official source

| Field | Detail |
|---|---|
| Description | The system shall let the Admin register an official source before information is collected from it. |
| Actor | Admin |
| Trigger or precondition | The Admin has identified a government website, portal, notification, circular or document that may contain scheme information. |
| Expected system behaviour | The registration records the source name, its location, its type, the issuing department or authority where known, and why it is considered official. |
| Expected outcome | Every collected item comes from a known source. |
| Alternative or failure behaviour | If the issuing authority is not known, the source can be saved as "authority not confirmed", but information supported only by it cannot be approved for publication. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 13.2 |
| Business rules | BR-004, BR-025 |
| Dependencies and open questions | This adds a register of sources. FR-SOURCE-001 still covers the source reference held with each scheme detail. See OQ-029. |

**Acceptance criteria**

1. Given a name, location, type and basis for official status, when the source is saved, then it appears in the source register.
2. Given the location or the basis for official status is missing, when saving is attempted, then it is refused and the missing item is named.
3. Given a source marked "authority not confirmed", when approval of information supported only by it is attempted, then approval is refused.

#### FR-PIPE-002 — Categorise a registered source

| Field | Detail |
|---|---|
| Description | The system shall let the Admin assign a source category to each registered source. |
| Actor | Admin |
| Trigger or precondition | A source is registered or edited. |
| Expected system behaviour | The category is one of: notification or order, department website, scheme or scholarship portal, application portal, or other official publication. |
| Expected outcome | Reviewers can apply the proposed source order. |
| Alternative or failure behaviour | If no category fits, "other official publication" is used with a short description. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.2, 13.2 |
| Business rules | BR-023, BR-025 |
| Dependencies and open questions | The source order is itself proposed (BR-023). See OQ-029. |

**Acceptance criteria**

1. Given a registered source, then exactly one category is shown.
2. Given two sources in different categories support the same detail, when the detail is reviewed, then both categories are visible.
3. Given the category "other official publication" without a description, when saving is attempted, then a description is requested.

#### FR-PIPE-003 — Associate a source with schemes

| Field | Detail |
|---|---|
| Description | The system shall let the Admin associate a registered source with one or more schemes. |
| Actor | Admin |
| Trigger or precondition | A source is known to concern a scheme. |
| Expected system behaviour | The association is visible from both the source and the scheme. A source may be registered before any scheme is known. |
| Expected outcome | It is clear which schemes a change in a source may affect. |
| Alternative or failure behaviour | If an association is removed, the details that rely on the source are listed first. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 7.1 |
| Business rules | BR-004 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given a source associated with two schemes, then it is visible in both schemes, and both schemes are visible from the source.
2. Given a source with no scheme, then it is listed as not yet associated.
3. Given details rely on the source, when removal of the association is requested, then those details are listed before the removal is confirmed.

#### FR-PIPE-004 — Prevent duplicate source registration

| Field | Detail |
|---|---|
| Description | The system shall warn the Admin when a source with the same location is already registered. |
| Actor | Admin |
| Trigger or precondition | A source is being registered or its location changed. |
| Expected system behaviour | The existing registration is shown, and the Admin decides whether to use it or continue. |
| Expected outcome | The same source is not maintained twice by accident. |
| Alternative or failure behaviour | If the locations differ only slightly, the possible match is still shown and nothing is merged automatically. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 20.1 |
| Business rules | BR-025 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given an identical location, when registration is attempted, then the existing source is shown before saving.
2. Given the Admin continues with a reason, then both registrations are kept and the reason is recorded.
3. Given a similar but not identical location, then it is shown as a possible match and nothing is merged.

**Stage: Data collection and ingestion**

#### FR-PIPE-005 — Upload an official document manually

| Field | Detail |
|---|---|
| Description | The system shall let the Admin add an official document by manual upload. |
| Actor | Admin |
| Trigger or precondition | The Admin holds a document obtained from a registered official source. |
| Expected system behaviour | The document is linked to its registered source and kept as raw information, unchanged. |
| Expected outcome | The catalogue can be populated without automated retrieval. |
| Alternative or failure behaviour | If the upload fails or is interrupted, no partial item is shown as collected. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 13.2, 14.3 |
| Business rules | BR-004, BR-025 |
| Dependencies and open questions | See OQ-029, OQ-031, OQ-039. |

**Acceptance criteria**

1. Given a supported document and a registered source, when the upload completes, then a raw item linked to that source exists.
2. Given no registered source is selected, when upload is attempted, then it is refused and source registration is offered.
3. Given the upload is interrupted, then no raw item is listed as complete, and the upload can be tried again.

#### FR-PIPE-006 — Retrieve permitted public information automatically

| Field | Detail |
|---|---|
| Description | The system shall retrieve publicly accessible information from a registered source automatically only when retrieval is recorded as permitted for that source. |
| Actor | Admin |
| Trigger or precondition | The source is recorded as permitted, and retrieval is due or requested. |
| Expected system behaviour | The retrieved content is kept as raw information and enters the same steps as an uploaded document. |
| Expected outcome | Updates need less manual work without weaker controls. |
| Alternative or failure behaviour | If permission is refused, unknown or withdrawn, no retrieval takes place and manual collection is used. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Operational need requiring approval; supports Sections 20.1, 13.2 |
| Business rules | BR-026 |
| Dependencies and open questions | AI-assisted collection beside the Admin's own research is decided (DEC-009). Automated retrieval is still not assumed to be allowed by any particular website, or to be ready for the start of V1. See OQ-029, OQ-030, OQ-036, OQ-039. |

**Acceptance criteria**

1. Given a source recorded as permitted, when retrieval succeeds, then a raw item linked to that source exists.
2. Given permission is recorded as unknown, when retrieval is due or requested, then nothing is retrieved and the reason is shown.
3. Given an item was retrieved automatically, then it is not available for citizen guidance before approval.

#### FR-PIPE-007 — Record whether automated retrieval is permitted

| Field | Detail |
|---|---|
| Description | The system shall record for each source whether automated retrieval is permitted, not permitted or unknown. |
| Actor | Admin |
| Trigger or precondition | A source is registered, or its conditions of use are reviewed. |
| Expected system behaviour | The default is unknown. A change to permitted requires the basis and the date of the decision. |
| Expected outcome | Automated retrieval never rests on an assumption. |
| Alternative or failure behaviour | If the conditions of use change, the value can be withdrawn at once. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 19.5 |
| Business rules | BR-026 |
| Dependencies and open questions | How permission is judged requires a decision and possibly legal review. See OQ-029, OQ-030. |

**Acceptance criteria**

1. Given a new source, then its retrieval permission is unknown.
2. Given a change to permitted without a basis, when saving is attempted, then it is refused.
3. Given permission is withdrawn, then no later automated retrieval starts for that source.

#### FR-PIPE-008 — Respect access restrictions

| Field | Detail |
|---|---|
| Description | The system shall stop collection when a source requires a login, a human check or another access restriction that has not been authorized. |
| Actor | Admin |
| Trigger or precondition | Automated collection meets an access restriction. |
| Expected system behaviour | Collection stops for that source. The restriction is recorded and manual collection is suggested. |
| Expected outcome | No website restriction is bypassed. |
| Alternative or failure behaviour | If it is unclear whether something is a restriction, it is treated as one. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 24 |
| Business rules | BR-026 |
| Dependencies and open questions | See OQ-029, OQ-030. |

**Acceptance criteria**

1. Given a source asks for a login, then collection stops and no login details are submitted.
2. Given a source presents a human check, then no attempt is made to complete it automatically.
3. Given collection stopped for this reason, then the reason is visible to the Admin and automatic retries do not continue.

#### FR-PIPE-009 — Record collection details and document metadata

| Field | Detail |
|---|---|
| Description | The system shall record where, when and how each raw item was collected, together with its available document details. |
| Actor | Admin |
| Trigger or precondition | An item is uploaded or retrieved. |
| Expected system behaviour | The source location, collection date and time, collection method, document title, issuing authority and publication date are recorded. Unavailable details are recorded as not available. |
| Expected outcome | The origin of every item can be shown later. |
| Alternative or failure behaviour | If the exact web address of an uploaded document is not known, that is stated and the item is identified by its source and title. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 20.1 |
| Business rules | BR-004, BR-022, BR-032 |
| Dependencies and open questions | See OQ-029, OQ-037. |

**Acceptance criteria**

1. Given any raw item, then its source, collection date and time, and method are visible.
2. Given a document without a publication date, then "not available" is shown and no date is estimated.
3. Given processing later changes, then the recorded collection details remain unchanged.

#### FR-PIPE-010 — Reject unsupported documents

| Field | Detail |
|---|---|
| Description | The system shall refuse to process a document in an unsupported format and state the reason. |
| Actor | Admin |
| Trigger or precondition | A collected document is of an unsupported, empty, damaged or protected kind. |
| Expected system behaviour | The item is marked as not processable with the reason. Manual entry from the document remains possible. |
| Expected outcome | The Admin knows what to do with the document. |
| Alternative or failure behaviour | If the format cannot be identified, the document is treated as unsupported. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 13.2 |
| Business rules | BR-038 |
| Dependencies and open questions | The supported formats are not decided. See OQ-029, OQ-031. |

**Acceptance criteria**

1. Given an unsupported format, then no extraction is started and the supported formats are named.
2. Given a damaged or password-protected document, then that specific reason is shown.
3. Given a refused document, then existing scheme information is unchanged.

#### FR-PIPE-011 — Handle an unavailable source during collection

| Field | Detail |
|---|---|
| Description | The system shall record a failed collection attempt without treating the existing information as reconfirmed. |
| Actor | Admin |
| Trigger or precondition | A registered source cannot be reached, or the expected page or document is not there. |
| Expected system behaviour | The failure, its date and its apparent reason are recorded. The last successful collection date stays unchanged. |
| Expected outcome | An inaccessible source does not look like an unchanged source. |
| Alternative or failure behaviour | If failures continue up to the approved limit, the source is listed for manual review. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.4 |
| Business rules | BR-037 |
| Dependencies and open questions | FR-SOURCE-006 covers the effect on recorded source references. See OQ-029, OQ-034, OQ-036. |

**Acceptance criteria**

1. Given a failed attempt, then the last successful collection date is not updated.
2. Given a failed attempt, then information relying on the source is not given a new review date.
3. Given the source is reachable but its layout or location has changed so that the expected content is missing, then the attempt is recorded as failed and not as "no change".

#### FR-PIPE-012 — Distinguish initial population from updates

| Field | Detail |
|---|---|
| Description | The system shall show whether a processed item is intended to create a new scheme or update an existing one. |
| Actor | Admin |
| Trigger or precondition | A draft is produced from collected information. |
| Expected system behaviour | The draft is marked as new scheme or update, and an update names the scheme concerned. |
| Expected outcome | The Admin knows what approval would change. |
| Alternative or failure behaviour | If this cannot be determined, the draft is marked undecided and cannot be approved until it is settled. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 14.3, 20.4 |
| Business rules | BR-029 |
| Dependencies and open questions | Initial population is expected to be manual; this depends on no automated function. See OQ-029. |

**Acceptance criteria**

1. Given a draft for an existing scheme, then that scheme is named.
2. Given an undecided draft, when approval is attempted, then it is refused with that reason.

**Stage: Change detection and update monitoring**

#### FR-PIPE-013 — Record a manual source check

| Field | Detail |
|---|---|
| Description | The system shall let the Admin record the result of checking a source for changes. |
| Actor | Admin |
| Trigger or precondition | The Admin has looked at a source, for example during scheduled reverification. |
| Expected system behaviour | The result is recorded as unchanged, changed, new document found, withdrawn or could not be checked, with the date. |
| Expected outcome | Change monitoring works even without automation. |
| Alternative or failure behaviour | If the source could not be checked, the review remains due. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.4, 13.2 |
| Business rules | BR-022, BR-037 |
| Dependencies and open questions | See OQ-029, OQ-034. |

**Acceptance criteria**

1. Given the result "unchanged", then the check date is updated and the scheme information is not altered.
2. Given the result "could not be checked", then the related information is still listed as due for review.
3. Given the result "changed" or "withdrawn", then the associated schemes are listed for review.

#### FR-PIPE-014 — Detect new or changed source content

| Field | Detail |
|---|---|
| Description | The system shall identify when a permitted, monitored source contains a new document or content that differs from the last collected version. |
| Actor | Admin |
| Trigger or precondition | A new collection of the source has succeeded. |
| Expected system behaviour | The new content is compared with the last collected version. A difference creates an item for review that shows both versions. |
| Expected outcome | Likely changes reach the Admin sooner. |
| Alternative or failure behaviour | If the comparison cannot be made, a manual check is requested. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Operational need requiring approval; supports Section 20.4 |
| Business rules | BR-022, BR-026 |
| Dependencies and open questions | Part of the AI assistance decided by DEC-009. Reliability must be measured. A manual check under FR-PIPE-013 remains necessary. See OQ-029, OQ-030, OQ-034, OQ-036. |

**Acceptance criteria**

1. Given a page whose content differs from the last collected version, then an item for review is created.
2. Given a listed document that was not there before, then it is reported as new.
3. Given no difference, then no review item is created and the successful check is recorded.
4. Given a detection result, then it is described as a possible change and not as a confirmed one.

#### FR-PIPE-015 — Show which scheme details may be affected by a change

| Field | Detail |
|---|---|
| Description | The system shall show which recorded scheme details may be affected by a changed source. |
| Actor | Admin |
| Trigger or precondition | A possible change has been identified and scheme details are linked to the source. |
| Expected system behaviour | Details linked to the changed part are listed, including eligibility, benefit amount, deadline, document requirement and availability. |
| Expected outcome | Review can start with the details at risk. |
| Alternative or failure behaviour | If the affected part cannot be determined, every detail linked to the source is listed. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Operational need requiring approval; supports Section 20.4 |
| Business rules | BR-022, BR-032 |
| Dependencies and open questions | See OQ-029, OQ-031, OQ-034. |

**Acceptance criteria**

1. Given a changed deadline in a source linked to a recorded deadline, then that deadline is listed.
2. Given the changed part cannot be located, then all details linked to the source are listed.
3. Given a listed detail, then its published value has not been altered by the detection.

#### FR-PIPE-016 — Identify a withdrawn or removed notification

| Field | Detail |
|---|---|
| Description | The system shall let a source document be marked as withdrawn, superseded or no longer published, and list the scheme details that rely on it. |
| Actor | Admin |
| Trigger or precondition | An official withdrawal is found, or a document is no longer at its recorded location. |
| Expected system behaviour | An official withdrawal or replacement is distinguished from a document that has only disappeared. |
| Expected outcome | A missing document is neither ignored nor taken as proof that the scheme has ended. |
| Alternative or failure behaviour | If the reason is not known, the status is "no longer published – reason unknown" and review is required. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.4, 20.1 |
| Business rules | BR-022, BR-037 |
| Dependencies and open questions | See OQ-029, OQ-034. |

**Acceptance criteria**

1. Given an official withdrawal is recorded, then its own source reference is recorded.
2. Given a document has disappeared without explanation, then the scheme is not marked as closed for that reason alone.
3. Given either status, then every detail relying on the document is listed for review.

#### FR-PIPE-017 — Keep detected changes out of published information

| Field | Detail |
|---|---|
| Description | The system shall not change published scheme information as a result of collecting or detecting content. |
| Actor | Citizen |
| Trigger or precondition | New or changed content has been collected or detected. |
| Expected system behaviour | The content is available only for processing and review. Published information changes only through approval under FR-PIPE-047. |
| Expected outcome | A source change cannot reach citizens without review. |
| Alternative or failure behaviour | If review shows that a published detail is doubtful before an update is ready, it is qualified under FR-VERIFY-005. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.4 |
| Business rules | BR-029, BR-030 |
| Dependencies and open questions | How a published detail is treated between detection and review is an open question. See OQ-029, OQ-034. |

**Acceptance criteria**

1. Given a changed benefit amount is detected, when a citizen asks before approval, then the new amount is not given as approved guidance.
2. Given a detection, then the published value and its approval record are unchanged.
3. Given the Admin marks the detail for immediate review, then the assistant does not present the published value as confirmed and current.

**Stage: Document and webpage extraction**

#### FR-PIPE-018 — Extract text and tables

| Field | Detail |
|---|---|
| Description | The system shall extract readable text and tables from supported documents and collected webpages. |
| Actor | Admin |
| Trigger or precondition | A supported raw item is ready for processing. |
| Expected system behaviour | The extracted content is kept separately from the raw item, with its order and table relationships preserved as far as possible. |
| Expected outcome | The content can be reviewed and used to prepare scheme information. |
| Alternative or failure behaviour | If a table cannot be extracted reliably, it is marked for manual reading. |
| Priority | Should Have |
| Decision status | Requires Validation |
| Vision | Operational need requiring approval; supports Sections 20.1, 13.2 |
| Business rules | BR-027 |
| Dependencies and open questions | See OQ-029, OQ-031, OQ-039. |

**Acceptance criteria**

1. Given a document with selectable text, when it is processed, then its text is available with the page or section it came from.
2. Given a table with amounts by category, then each amount is shown with its row and column headings, or the table is marked for manual reading.
3. Given any extraction, then the raw item is unchanged.

#### FR-PIPE-019 — Identify scheme facts in extracted content

| Field | Detail |
|---|---|
| Description | The system shall propose scheme facts found in extracted content for human review. |
| Actor | Admin |
| Trigger or precondition | Extraction has produced readable content. |
| Expected system behaviour | Proposals may cover the scheme name and description, eligibility, benefits, documents, procedure, deadlines, academic year, responsible department and official links. Each proposal points to the text it came from. |
| Expected outcome | The Admin reviews proposals instead of starting from an empty form. |
| Alternative or failure behaviour | If no fact of a given kind is found, it is shown as not found. |
| Priority | Should Have |
| Decision status | Requires Validation |
| Vision | Operational need requiring approval; supports Sections 14.2, 14.3 |
| Business rules | BR-027, BR-032 |
| Dependencies and open questions | See OQ-029, OQ-031. |

**Acceptance criteria**

1. Given a proposed fact, then the supporting text can be opened from it.
2. Given the content contains no deadline, then the deadline is shown as "not found" and is not filled in.
3. Given a proposed fact, then its status is unverified.

#### FR-PIPE-020 — Prevent invented or inferred facts

| Field | Detail |
|---|---|
| Description | The system shall not propose a scheme fact that has no supporting text in the collected content. |
| Actor | Admin |
| Trigger or precondition | Scheme facts are proposed by an automated function. |
| Expected system behaviour | A value that is absent, unreadable or implied only by general knowledge is left empty and marked. |
| Expected outcome | Automated processing does not add unsupported facts to the catalogue. |
| Alternative or failure behaviour | If support is uncertain, the proposal is marked uncertain. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 20.1 |
| Business rules | BR-004, BR-027, BR-032 |
| Dependencies and open questions | Applies whatever method is later chosen for extraction. See OQ-029, OQ-031. |

**Acceptance criteria**

1. Given a document that names no income limit, then no income limit is proposed.
2. Given a proposed fact without a link to supporting text, then it cannot enter review as a supported fact.
3. Given a review test set with known gaps, then each gap is reported as missing and not filled.

#### FR-PIPE-021 — Recognise text in scanned documents

| Field | Detail |
|---|---|
| Description | The system shall attempt text recognition on a scanned document when no readable text is present. |
| Actor | Admin |
| Trigger or precondition | A supported document contains images of text. |
| Expected system behaviour | Recognised text is marked as recognised from an image. Passages of doubtful quality are highlighted where the quality can be determined. |
| Expected outcome | Scanned notifications can be used, with their risk visible. |
| Alternative or failure behaviour | If recognition fails or the language is not supported, manual entry is offered. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Operational need requiring approval; supports Sections 13.2, 14.3 |
| Business rules | BR-027 |
| Dependencies and open questions | Quality for Hindi and English documents must be validated. See OQ-029, OQ-031. |

**Acceptance criteria**

1. Given a scanned document, then every proposal taken from it is marked as coming from text recognition.
2. Given an amount, date or percentage from text recognition, when approval is attempted, then it is refused until a person has confirmed that value against the image.
3. Given recognition produces no usable text, then the item is recorded as failed with that reason.

#### FR-PIPE-022 — Report partial or failed extraction

| Field | Detail |
|---|---|
| Description | The system shall state which parts of a document were not extracted. |
| Actor | Admin |
| Trigger or precondition | Extraction ends with unreadable pages, missing parts or an error. |
| Expected system behaviour | The result is recorded as complete, partial or failed. For a partial result, the affected pages or sections are named. |
| Expected outcome | A partial result is not mistaken for a complete one. |
| Alternative or failure behaviour | If the missing parts cannot be named, the whole result is treated as partial and must be checked against the original. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 13.2 |
| Business rules | BR-038 |
| Dependencies and open questions | See OQ-029, OQ-036. |

**Acceptance criteria**

1. Given two unreadable pages in a ten-page document, then the result is partial and both pages are identified.
2. Given a failed extraction, then no draft is created from it and manual entry is offered.
3. Given a partial result, when a draft is made from it, then the draft shows that it is based on incomplete extraction.

**Stage: Structured data, normalisation and cleaning**

#### FR-PIPE-023 — Keep raw, processed, reviewed and approved information distinct

| Field | Detail |
|---|---|
| Description | The system shall show for each item of pipeline information whether it is raw, processed, reviewed or approved. |
| Actor | Admin |
| Trigger or precondition | Information enters or moves through the pipeline. |
| Expected system behaviour | Raw is the item as collected. Processed is extracted or structured content. Reviewed has been checked by the Admin. Approved has been accepted for publication. A later stage never overwrites an earlier one. |
| Expected outcome | Nobody mistakes unreviewed content for approved guidance. |
| Alternative or failure behaviour | If the stage cannot be determined, the item is treated as not reviewed. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 20.1 |
| Business rules | BR-029, BR-052 |
| Dependencies and open questions | This stage is separate from the verification status in FR-SOURCE-004, which applies to individual details. See OQ-029, OQ-037. |

**Acceptance criteria**

1. Given any item, then exactly one stage is shown.
2. Given processed information, when it has not been reviewed, then it cannot become approved.
3. Given reviewed information is changed, then it returns to processed and needs review again.
4. Given approved information, then the raw and processed items behind it can still be identified, subject to the approved retention rule.

#### FR-PIPE-024 — Prepare a structured scheme draft

| Field | Detail |
|---|---|
| Description | The system shall organise extracted or manually entered information into a common scheme draft. |
| Actor | Admin |
| Trigger or precondition | Usable information on a scheme exists. |
| Expected system behaviour | The draft covers scheme identity, level of government, applicability, eligibility, benefits, documents, procedure, application period, academic year, authority, official links and source references. |
| Expected outcome | Every scheme can be reviewed in the same way. |
| Alternative or failure behaviour | If information does not fit any part, it is kept as a note for the reviewer and is not discarded. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 14.2, 13.2 |
| Business rules | BR-027, BR-029 |
| Dependencies and open questions | The draft's technical structure is outside this document. See OQ-029, OQ-032. |

**Acceptance criteria**

1. Given extracted information, then each proposed fact appears in its part of the draft.
2. Given a manually entered scheme, then it uses the same parts as an extracted one.
3. Given information that does not fit, then it is visible to the reviewer.

#### FR-PIPE-025 — Distinguish mandatory and optional information

| Field | Detail |
|---|---|
| Description | The system shall show which parts of a scheme draft are mandatory for publication and which are optional. |
| Actor | Admin |
| Trigger or precondition | A draft is prepared or reviewed. |
| Expected system behaviour | Mandatory parts that are missing are named. A part that the official source does not publish can be recorded as "not officially published", with the source checked. |
| Expected outcome | The Admin knows what still prevents publication. |
| Alternative or failure behaviour | If the approved list of mandatory parts changes, drafts are checked again. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 14.3, 26.2 |
| Business rules | BR-029, BR-048 |
| Dependencies and open questions | Confirmed by DEC-018, which requires essential details to be verified before publication. The list of essential details is to be defined. See OQ-032. |

**Acceptance criteria**

1. Given a missing mandatory part, then it is named and the draft is not ready for approval.
2. Given a missing optional part, then it is named but does not by itself prevent approval.
3. Given a part is recorded as "not officially published", then the source checked and the date are recorded.

#### FR-PIPE-026 — Keep year-specific information with its year

| Field | Detail |
|---|---|
| Description | The system shall keep the academic year or period to which year-specific information applies. |
| Actor | Admin |
| Trigger or precondition | Eligibility, income limits, benefits, documents or application dates apply to a particular year or period. |
| Expected system behaviour | The value is kept with its year. A new year's value does not overwrite the earlier one. |
| Expected outcome | Last year's information is not taken for this year's. |
| Alternative or failure behaviour | If the source names no year, the period is "not stated" and the value cannot be presented as applying to the current year. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.4 |
| Business rules | BR-022, BR-033, BR-034 |
| Dependencies and open questions | How the current academic year is determined is not decided. See OQ-029, OQ-038. |

**Acceptance criteria**

1. Given values for two academic years, then both are kept and each shows its year.
2. Given no verified value for the current year, then last year's value is not shown as the current one.
3. Given the year is not stated in the source, then it is marked "not stated" and is not guessed.

#### FR-PIPE-027 — Normalise values without changing their meaning

| Field | Detail |
|---|---|
| Description | The system shall present dates, amounts, names and repeated terms in a consistent form while keeping the original wording. |
| Actor | Admin |
| Trigger or precondition | Information is placed in a structured draft. |
| Expected system behaviour | The consistent form is shown next to the original text. Surplus spaces, page headers and repeated fragments may be removed from the processed copy only. |
| Expected outcome | Schemes can be compared without loss of official wording. |
| Alternative or failure behaviour | If a value can be read in more than one way, it is left as written and marked for review. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 12.3, 20.1 |
| Business rules | BR-032 |
| Dependencies and open questions | See OQ-029, OQ-031. |

**Acceptance criteria**

1. Given an amount written in words or local number grouping, then its consistent form and its original text are both visible.
2. Given a date whose day and month could be exchanged, then it is marked ambiguous and not converted.
3. Given a condition such as "up to" or "less than", when it is normalised, then the limit and its direction are preserved.
4. Given cleaning was applied, then the raw item is unchanged.

**Stage: Validation, duplicates and conflicts**

#### FR-PIPE-028 — Check completeness and value validity

| Field | Detail |
|---|---|
| Description | The system shall check each scheme draft for missing mandatory parts and invalid values. |
| Actor | Admin |
| Trigger or precondition | A draft is created, changed or submitted for approval. |
| Expected system behaviour | Each problem is listed with the affected part and the reason. Checks include impossible dates, a closing date before its opening date, and amounts without a unit or period. |
| Expected outcome | Obvious errors are found before review ends. |
| Alternative or failure behaviour | If a check cannot be completed, it is shown as not completed and not as passed. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 14.3, 20.1 |
| Business rules | BR-028, BR-029 |
| Dependencies and open questions | See OQ-029, OQ-032. |

**Acceptance criteria**

1. Given a closing date earlier than the opening date, then both dates are listed as inconsistent.
2. Given a missing mandatory part, then the check fails and names it.
3. Given all checks pass, then the draft is still not marked verified.
4. Given the draft is changed after a check, then the earlier result is no longer shown as current.

#### FR-PIPE-029 — Check source references and links

| Field | Detail |
|---|---|
| Description | The system shall identify scheme details with no source reference and official links that are incomplete or unreachable. |
| Actor | Admin |
| Trigger or precondition | A draft is validated or its links are checked. |
| Expected system behaviour | Missing references, malformed links and links that could not be reached are listed separately. |
| Expected outcome | Citizens are not directed to broken or unsupported locations. |
| Alternative or failure behaviour | If a link cannot be tested, for example because checking is not permitted, it is marked "not tested". |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 20.1 |
| Business rules | BR-004, BR-028, BR-032 |
| Dependencies and open questions | See OQ-029, OQ-030. |

**Acceptance criteria**

1. Given a detail with no source reference, then it is listed as unsupported.
2. Given an incomplete web address, then it is listed as invalid.
3. Given a link that could not be reached, then the date of the attempt is shown and the link is not deleted automatically.

#### FR-PIPE-030 — Identify contradictions within a draft

| Field | Detail |
|---|---|
| Description | The system shall identify details in the same draft that contradict each other. |
| Actor | Admin |
| Trigger or precondition | A draft contains more than one statement on the same condition, amount or date. |
| Expected system behaviour | The contradicting values and their sources are shown together for review. |
| Expected outcome | Contradictions are settled by a person. |
| Alternative or failure behaviour | If it is unclear whether values contradict each other or apply to different groups or years, they are shown as a possible contradiction. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.3 |
| Business rules | BR-007, BR-028 |
| Dependencies and open questions | A conflict between official sources is then recorded under FR-VERIFY-007. See OQ-011, OQ-029, OQ-031. |

**Acceptance criteria**

1. Given two income limits for the same category and year, then both are listed as contradicting.
2. Given two income limits for different academic years, then they are not listed as contradicting for that reason.
3. Given a contradiction, then no value is selected automatically.

#### FR-PIPE-031 — Compare details with their supporting source

| Field | Detail |
|---|---|
| Description | The system shall flag a draft detail that does not appear to match its linked source text. |
| Actor | Admin |
| Trigger or precondition | A draft detail has linked source text. |
| Expected system behaviour | The value and the source text are compared, and an apparent mismatch is shown to the reviewer. |
| Expected outcome | Extraction and typing errors are easier to find. |
| Alternative or failure behaviour | If no comparison is possible, the detail is marked "not compared". |
| Priority | Should Have |
| Decision status | Requires Validation |
| Vision | Operational need requiring approval; supports Sections 20.1, 14.4 |
| Business rules | BR-028, BR-032 |
| Dependencies and open questions | See OQ-029, OQ-031. |

**Acceptance criteria**

1. Given a draft amount that differs from the amount in its linked text, then the detail is flagged.
2. Given no mismatch is found, then the detail is not marked verified for that reason.
3. Given the comparison could not be made, then "not compared" is shown.

#### FR-PIPE-032 — Separate automated checks from human verification

| Field | Detail |
|---|---|
| Description | The system shall show automated check results separately from the Admin's verification outcome. |
| Actor | Admin |
| Trigger or precondition | A draft has been checked automatically or reviewed by a person. |
| Expected system behaviour | The two results have different names and are shown side by side. |
| Expected outcome | A passed check is not taken for verification. |
| Alternative or failure behaviour | If an automated check and a human decision disagree, the Admin records a reason before approval. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 13.2 |
| Business rules | BR-006, BR-028, BR-030 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given all automated checks passed and no human review, then the verification status is unverified.
2. Given a human review, then its outcome, reviewer and date are shown separately from automated results.
3. Given an automated check failed and the Admin wants to continue, then a reason is required where overriding is allowed under FR-PIPE-049.

#### FR-PIPE-033 — Identify possible duplicate schemes

| Field | Detail |
|---|---|
| Description | The system shall show possible duplicates when a scheme draft resembles an existing scheme or another draft. |
| Actor | Admin |
| Trigger or precondition | A draft is created or its identity details change. |
| Expected system behaviour | Possible matches are shown with what is similar and what differs, including the same scheme published by several departments or portals. |
| Expected outcome | The catalogue does not contain the same scheme twice by accident. |
| Alternative or failure behaviour | If there is not enough information to compare, that is stated. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 7.1, 14.3 |
| Business rules | BR-031 |
| Dependencies and open questions | See OQ-029, OQ-031. |

**Acceptance criteria**

1. Given a draft with the same scheme name and authority as an existing scheme, then the existing scheme is shown as a possible duplicate.
2. Given two similar names with different authorities, then they are shown as possible and not confirmed duplicates.
3. Given a possible duplicate, then no scheme is merged or deleted automatically.

#### FR-PIPE-034 — Decide on a possible duplicate

| Field | Detail |
|---|---|
| Description | The system shall let the Admin decide whether possible duplicates are the same scheme, related schemes or different schemes. |
| Actor | Admin |
| Trigger or precondition | A possible duplicate has been identified. |
| Expected system behaviour | The decision and reason are recorded. Schemes judged to be the same are combined only after this decision, and the source references of both are kept. |
| Expected outcome | Combining is deliberate and no evidence is lost. |
| Alternative or failure behaviour | If the Admin is not sure, the items remain separate and the decision remains pending. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 13.2, 20.1 |
| Business rules | BR-031, BR-039 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given no recorded decision, then the schemes remain separate.
2. Given a decision "same scheme", then the source references of both remain available.
3. Given details differ between combined schemes, then each difference is listed for review and no value is chosen automatically.
4. Given a decision "different schemes", then the same pair is not reported again unless its identity details change.

#### FR-PIPE-035 — Recognise repeated and updated documents

| Field | Detail |
|---|---|
| Description | The system shall show whether a collected document is identical to, or a possible newer version of, a document already held. |
| Actor | Admin |
| Trigger or precondition | A document is collected from any source. |
| Expected system behaviour | An identical document is not processed again, but its additional location is recorded. A possible newer version is linked to the earlier one. |
| Expected outcome | Repeated copies cause no repeated work, and new versions are not overlooked. |
| Alternative or failure behaviour | If the relationship is unclear, both documents are kept and shown as possibly related. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.4 |
| Business rules | BR-022, BR-038 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given an identical document from another portal, then no second draft is created and both locations are recorded.
2. Given a possible newer version, then the earlier version is kept and the two are linked.
3. Given a possible newer version, then it does not replace published information without approval.

#### FR-PIPE-036 — Relate notifications to the underlying scheme

| Field | Detail |
|---|---|
| Description | The system shall let a notification be linked to an existing scheme without replacing the scheme's continuing information. |
| Actor | Admin |
| Trigger or precondition | A notification announces dates, amendments or yearly conditions for a scheme. |
| Expected system behaviour | The Admin records whether it changes the continuing scheme, applies to one year or only announces an application period. |
| Expected outcome | A temporary notice does not overwrite a permanent scheme. |
| Alternative or failure behaviour | If its effect is unclear, it stays linked and unresolved, and nothing in the scheme is changed. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.4 |
| Business rules | BR-035 |
| Dependencies and open questions | See OQ-029, OQ-038. |

**Acceptance criteria**

1. Given a notification that only announces dates, when its update is approved, then only the application period changes.
2. Given a notification limited to one academic year, then its conditions are kept with that year.
3. Given several notifications for one scheme, then each is visible with its date and effect.

#### FR-PIPE-037 — Send a source conflict to review

| Field | Detail |
|---|---|
| Description | The system shall mark a draft as having a source conflict when new information disagrees with information from another official source. |
| Actor | Admin |
| Trigger or precondition | A draft detail differs from another official source for the same scheme, group and period. |
| Expected system behaviour | The conflict is recorded under FR-VERIFY-007 with all versions and references, and the detail cannot be published as verified. |
| Expected outcome | Conflicts found by the pipeline follow the same route as those found by hand. |
| Alternative or failure behaviour | If it may be an update rather than a conflict, the dates of both sources are shown and the Admin decides. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 20.3 |
| Business rules | BR-007, BR-029 |
| Dependencies and open questions | See OQ-011, OQ-029. |

**Acceptance criteria**

1. Given two official sources state different amounts for the same year and category, then a conflict is recorded with both references.
2. Given one source is newer, then it does not replace the other without a recorded decision.
3. Given an open conflict on a detail, when approval of that detail as verified is attempted, then it is refused.

**Stage: Source-to-field traceability and provenance**

#### FR-PIPE-038 — Link each scheme fact to its evidence

| Field | Detail |
|---|---|
| Description | The system shall link every important scheme fact to the source item that supports it. |
| Actor | Admin |
| Trigger or precondition | A fact is extracted, entered or corrected. |
| Expected system behaviour | The link identifies the document or webpage, its title, address, publication date where available, collection date and the fact's verification status. A fact may have several sources. |
| Expected outcome | Every published fact can be checked. |
| Alternative or failure behaviour | If no source supports the fact, FR-PIPE-041 applies. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 8.2 |
| Business rules | BR-004, BR-032 |
| Dependencies and open questions | Extends FR-SOURCE-002 to information produced by the pipeline. See OQ-029. |

**Acceptance criteria**

1. Given an eligibility condition, benefit, document, deadline, procedure or authority in a draft, then at least one supporting source is shown or the fact is marked unsupported.
2. Given two sources support one fact, then both are shown.
3. Given a fact is corrected by hand, then the corrected value needs its own supporting source.

#### FR-PIPE-039 — Record where in the source a fact was found

| Field | Detail |
|---|---|
| Description | The system shall record the page, section, heading, table or text passage that supports a fact, where this can be determined. |
| Actor | Admin |
| Trigger or precondition | A fact is linked to a source item. |
| Expected system behaviour | The most precise available location is recorded automatically or by the Admin. |
| Expected outcome | Checking does not require reading the whole document again. |
| Alternative or failure behaviour | If no precise location is available, that is stated. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 20.1 |
| Business rules | BR-032 |
| Dependencies and open questions | See OQ-029, OQ-031. |

**Acceptance criteria**

1. Given a fact extracted from a document with pages, then its page number is shown.
2. Given a fact entered by hand, then the Admin can enter its location.
3. Given the location is not determined, then "location not recorded" is shown and no location is invented.

#### FR-PIPE-040 — Inspect the evidence for a scheme detail

| Field | Detail |
|---|---|
| Description | The system shall let the Admin open the original evidence behind any scheme detail. |
| Actor | Admin |
| Trigger or precondition | The Admin is viewing a draft or a published scheme. |
| Expected system behaviour | The evidence is shown as it was collected, at the recorded location where possible, with its collection date. |
| Expected outcome | The Admin can judge whether the source supports the detail. |
| Alternative or failure behaviour | If the collected copy is no longer held, the reference and the reason are shown. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.1, 22.2 |
| Business rules | BR-032 |
| Dependencies and open questions | How long copies may be kept is not decided. See OQ-029, OQ-037. |

**Acceptance criteria**

1. Given a supported detail, when its evidence is opened, then the collected version is shown and not only the current live page.
2. Given the live page has since changed, then the evidence used at the time is still identifiable.
3. Given the copy is not available, then that is stated and the detail is not shown as newly verified.

#### FR-PIPE-041 — Mark unsupported facts

| Field | Detail |
|---|---|
| Description | The system shall mark a fact without supporting evidence as unsupported and prevent it from becoming verified. |
| Actor | Admin |
| Trigger or precondition | A fact has no linked evidence, or its only evidence is withdrawn. |
| Expected system behaviour | The mark is visible in the draft and the scheme view. |
| Expected outcome | Unsupported facts cannot silently become verified information. |
| Alternative or failure behaviour | If evidence is added later, the fact still needs human review. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 20.1 |
| Business rules | BR-004, BR-006, BR-032 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given an unsupported fact, when the Admin tries to mark it verified, then this is refused with the reason.
2. Given the only evidence of a verified fact is withdrawn, then the fact loses its verified status.
3. Given evidence is added, then the fact is unverified until it is reviewed.

**Stage: Human review and correction**

#### FR-PIPE-042 — Compare a draft with its source

| Field | Detail |
|---|---|
| Description | The system shall let the Admin review each draft value together with its source evidence and any published value. |
| Actor | Admin |
| Trigger or precondition | A draft is ready for review. |
| Expected system behaviour | For each value the Admin can see the original wording, the draft value, automated check results and the currently published value if there is one. |
| Expected outcome | The decision rests on the source and not on the draft alone. |
| Alternative or failure behaviour | If the evidence cannot be opened, the value cannot be marked as reviewed against its source. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 20.1, 26.2 |
| Business rules | BR-027, BR-028 |
| Dependencies and open questions | Confirmed by DEC-019 as a compensating safeguard for the single Admin (OQ-033). |

**Acceptance criteria**

1. Given an update draft, then values that differ from the published version are identifiable.
2. Given a value is reviewed, then the reviewer and date are recorded for it.
3. Given review stops part way, then completed decisions are kept and the remaining values stay unreviewed.

#### FR-PIPE-043 — Correct or complete a draft

| Field | Detail |
|---|---|
| Description | The system shall let the Admin correct a wrong value or add a missing one in a draft. |
| Actor | Admin |
| Trigger or precondition | Review shows an error or a gap. |
| Expected system behaviour | The corrected value is saved with its source. The originally extracted value stays visible in the history. |
| Expected outcome | Extraction errors do not reach the catalogue. |
| Alternative or failure behaviour | If the corrected value is invalid, saving is refused or the problem is flagged under FR-PIPE-028. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 13.2 |
| Business rules | BR-032, BR-039 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given a correction, then the extracted value, the corrected value, the person and the date are visible.
2. Given a value is added without a source, then it is marked unsupported.
3. Given a correction, then validation runs again on the changed draft before approval.

#### FR-PIPE-044 — Reject extracted information

| Field | Detail |
|---|---|
| Description | The system shall let the Admin reject a single value or a whole draft, with a reason. |
| Actor | Admin |
| Trigger or precondition | Review shows that information is wrong, irrelevant or outside the first-release scope. |
| Expected system behaviour | The rejected information is kept in the history but is not available for approval. |
| Expected outcome | Wrong information is stopped and the decision can be understood. |
| Alternative or failure behaviour | If a rejected value is mandatory, the draft shows it as missing. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 13.2 |
| Business rules | BR-029, BR-039 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given a rejection without a reason, when saving is attempted, then a reason is requested.
2. Given a rejected draft for an existing scheme, then the published version is unchanged.
3. Given the same unchanged document is processed again, then the earlier rejection is shown.

#### FR-PIPE-045 — Request reprocessing

| Field | Detail |
|---|---|
| Description | The system shall let the Admin request that a collected item be processed again. |
| Actor | Admin |
| Trigger or precondition | Extraction was poor, incomplete or wrong. |
| Expected system behaviour | The item is processed again from the raw copy. The earlier result and human corrections remain available. |
| Expected outcome | A better result can be obtained without losing work. |
| Alternative or failure behaviour | If reprocessing fails, the earlier result stays in place. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 13.2 |
| Business rules | BR-038 |
| Dependencies and open questions | See OQ-029, OQ-031, OQ-036. |

**Acceptance criteria**

1. Given reprocessing succeeds, then the new result is a new draft version and is not reviewed.
2. Given the Admin had corrected values, then they are not overwritten silently; differences are shown.
3. Given reprocessing fails, then the earlier draft is unchanged and the failure is recorded.

#### FR-PIPE-046 — Keep unresolved review points open

| Field | Detail |
|---|---|
| Description | The system shall let the Admin mark a review point as unresolved and keep it visible until it is settled. |
| Actor | Admin |
| Trigger or precondition | The Admin cannot decide on a value, for example because the source is ambiguous. |
| Expected system behaviour | The point, its reason and the affected value are listed as pending. |
| Expected outcome | Uncertain points are not forgotten or hidden. |
| Alternative or failure behaviour | If the rest of the draft is approved, the unresolved value is published only as unconfirmed, or is left out, according to the approved rule. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 20.3, 13.2 |
| Business rules | BR-007, BR-029 |
| Dependencies and open questions | Review notes are covered by FR-SCHEME-006. Controlled partial publication is allowed (DEC-018). An open point on an essential detail means that detail is not verified, so approval is refused under FR-PIPE-049. See OQ-011, OQ-029, OQ-032. |

**Acceptance criteria**

1. Given an unresolved point, then it appears among pending reviews.
2. Given an unresolved point on a value, then that value cannot be approved as verified.
3. Given the point is settled, then the decision, reason and date are recorded.

**Stage: Approval and publishing**

#### FR-PIPE-047 — Approve a scheme draft

| Field | Detail |
|---|---|
| Description | The system shall make a scheme draft available for publication only through an explicit approval by the Admin. |
| Actor | Admin |
| Trigger or precondition | A draft has been reviewed and meets the approval conditions. |
| Expected system behaviour | The Admin sees a summary of what will change, completes the review checklist and confirms (DEC-019). Approval does not publish the version (DEC-020). The approval records who approved what, when and from which draft. |
| Expected outcome | Publication is always the result of a recorded human decision. |
| Alternative or failure behaviour | If the draft changed after the summary was shown, approval is refused and the new summary is shown. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 20.1, 26.2 |
| Business rules | BR-029, BR-030, BR-039 |
| Dependencies and open questions | Confirmed by DEC-016. One Admin collects, reviews, approves and publishes. No second human approver is required in V1; the compensating safeguards of DEC-019 apply instead (OQ-033). Approval and publication are separate steps (DEC-020, OQ-051). The content of the review checklist is not defined. See OQ-032. |

**Acceptance criteria**

1. Given a reviewed draft that meets the conditions, when the Admin approves it, then an approval with person, date and draft version is recorded.
2. Given a person who is not signed in as Admin, when approval is attempted, then it is refused.
3. Given the draft changes after approval, then the approval does not cover the changed version.
4. Given the review checklist is incomplete, when approval is attempted, then it is refused.
5. Given a version is approved, then it is not available to citizens until the Admin publishes it under FR-SCHEME-010.

#### FR-PIPE-048 — Reject a scheme update

| Field | Detail |
|---|---|
| Description | The system shall let the Admin refuse approval of a submitted draft and return it for correction or close it. |
| Actor | Admin |
| Trigger or precondition | A draft is awaiting approval. |
| Expected system behaviour | The decision and reason are recorded, and the draft shows whether it was returned or closed. |
| Expected outcome | An unsuitable update does not reach citizens. |
| Alternative or failure behaviour | If the draft was for a new scheme, no scheme becomes available. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 13.2 |
| Business rules | BR-029, BR-039 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given a draft is returned, then it can be corrected and submitted again.
2. Given a draft is closed, then it can no longer be approved.
3. Given either decision on an update, then citizens continue to receive the earlier approved version, subject to its status.

#### FR-PIPE-049 — Block approval when conditions are not met

| Field | Detail |
|---|---|
| Description | The system shall refuse approval of a draft that does not meet the approved publication conditions. |
| Actor | Admin |
| Trigger or precondition | The Admin attempts to approve a draft. |
| Expected system behaviour | Approval is refused when a mandatory part is missing, Rajasthan applicability or the sector is not established, an official source is missing, the issuing authority of the only source is not confirmed, a required human review is incomplete, an open conflict would be published as verified, an essential detail is not verified, an unverified eligibility-critical detail would be presented as confirmed, an unconfirmed detail is not identified as such, or the review checklist is incomplete (DEC-018, DEC-019). Every reason is listed. |
| Expected outcome | Incomplete or disputed information is not published by mistake. |
| Alternative or failure behaviour | If a failed check is one that the approved rules allow to be overridden, a recorded reason is required. The conditions named above cannot be overridden. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 14.3, 26.2 |
| Business rules | BR-001, BR-002, BR-028, BR-029, BR-032, BR-048 |
| Dependencies and open questions | The control is confirmed by DEC-016, and the publication conditions by DEC-018. Which details are essential or eligibility-critical, and which other checks may be overridden, are still to be defined in the requirements. See OQ-032. |

**Acceptance criteria**

1. Given a draft without an official source, when approval is attempted, then it is refused and the reason is shown.
2. Given a draft whose only source is marked "authority not confirmed", when approval is attempted, then it is refused.
3. Given a draft with two unmet conditions, then both are listed.
4. Given a required review is incomplete, then approval is refused even if all automated checks passed.
5. Given all conditions are met, then approval is possible.
6. Given an essential detail is not verified, when approval is attempted, then it is refused.
7. Given an unverified eligibility-critical detail would be presented as confirmed, then approval is refused.
8. Given every detail presented as confirmed is verified, essential details are verified and every unconfirmed detail is identified, then approval is possible although some details are unconfirmed.

#### FR-PIPE-050 — Give citizens only approved scheme information

| Field | Detail |
|---|---|
| Description | The system shall use only the current approved and published version of a scheme for citizen guidance. |
| Actor | Citizen |
| Trigger or precondition | The assistant looks for scheme information. |
| Expected system behaviour | Raw, processed, reviewed-but-not-approved, rejected and superseded information, and approved but unpublished versions, are never retrieved or presented as scheme guidance. |
| Expected outcome | Citizens receive only information that passed review and approval. |
| Alternative or failure behaviour | If a scheme has no approved version, FR-ERROR-004 applies. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 26.2 |
| Business rules | BR-006, BR-029 |
| Dependencies and open questions | Confirmed by DEC-017. Approval and publication are separate steps (DEC-020). Works together with the release control in FR-SCHEME-010. See OQ-032. |

**Acceptance criteria**

1. Given a scheme record has not completed the required approval, when a citizen asks about it, then the assistant does not retrieve or present it as approved scheme guidance.
2. Given an approved version and a newer unapproved draft, then guidance uses only the approved version.
3. Given an approved scheme with an unverified detail, then FR-VERIFY-009 applies to that detail.
4. Given it cannot be determined whether a version is approved, then it is not used.
5. Given a year-specific detail is held in the current approved version with its earlier year, then it is not superseded information, and FR-SCHEME-021 governs whether it may be mentioned.
6. Given a newer version is approved but not yet published, then guidance uses the current published version.

#### FR-PIPE-051 — Review changes to a published scheme separately

| Field | Detail |
|---|---|
| Description | The system shall prepare changes to a published scheme in a separate draft until they are approved. |
| Actor | Admin |
| Trigger or precondition | A change to a published scheme is started by hand or by the pipeline. |
| Expected system behaviour | The approved version stays in use during review. If a published detail is found to be doubtful, its status is changed at once without waiting for the draft. |
| Expected outcome | A half-finished change never reaches citizens, and a known problem is not left standing. |
| Alternative or failure behaviour | If two drafts for the same scheme exist, the overlap is shown before either is approved. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 13.2, 20.4 |
| Business rules | BR-029, BR-031 |
| Dependencies and open questions | Clarifies how FR-SCHEME-003 applies once a scheme has been published. See OQ-029, OQ-034. |

**Acceptance criteria**

1. Given a change is being drafted, then citizens receive the approved version and not the draft value.
2. Given the published deadline is marked doubtful, then the assistant stops presenting it as confirmed before the new draft is approved.
3. Given another update was approved after the draft was started, when the draft is approved, then the differences must first be reviewed.

#### FR-PIPE-052 — Prevent approval by an automated function

| Field | Detail |
|---|---|
| Description | The system shall not allow an automated function to verify, approve, publish or restore scheme information. |
| Actor | Admin |
| Trigger or precondition | Any automated extraction, checking or recommendation has finished. |
| Expected system behaviour | Automated functions can only propose, flag or prevent. Each verification, approval and restoration requires an action by the signed-in Admin. |
| Expected outcome | Responsibility for published information stays with a person. |
| Alternative or failure behaviour | If an approval cannot be attributed to a signed-in person, it is invalid and the information is not published. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 13.2, 26.2 |
| Business rules | BR-030 |
| Dependencies and open questions | Confirmed by DEC-017. |

**Acceptance criteria**

1. Given an automated recommendation to approve, then the draft remains unapproved until the Admin acts.
2. Given every automated check passed, then no scheme is published as a result.
3. Given any published version, then a person is recorded as its approver.

**Stage: Version history and rollback**

#### FR-PIPE-053 — Preserve approved versions

| Field | Detail |
|---|---|
| Description | The system shall keep each earlier approved version of a scheme when a new version is approved. |
| Actor | Admin |
| Trigger or precondition | An update to a published scheme is approved. |
| Expected system behaviour | Every version shows its approval date, approver, source references and the period in which it was in use. |
| Expected outcome | It can be established what citizens were told at a given time. |
| Alternative or failure behaviour | If the earlier version cannot be kept, the new version is not published. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 20.1, 22.2, 26.2 |
| Business rules | BR-036, BR-039 |
| Dependencies and open questions | Confirmed by DEC-019 as a compensating safeguard for the single Admin (OQ-033). Complements FR-VERIFY-006, which covers single values. See OQ-037. |

**Acceptance criteria**

1. Given two successive approvals, then both versions can be viewed.
2. Given a date, then the version in use on that date can be identified.
3. Given an earlier version, then it is marked as superseded and is not used for guidance.

#### FR-PIPE-054 — Record who changed and approved a detail

| Field | Detail |
|---|---|
| Description | The system shall record the person or automated function behind each change to a scheme detail, and the date and time. |
| Actor | Admin |
| Trigger or precondition | A detail is proposed, corrected, approved, rejected or restored. |
| Expected system behaviour | The entry names the detail, the earlier and new value, the origin of the change and the approver where there is one. |
| Expected outcome | The history explains how each value came about. |
| Alternative or failure behaviour | If the entry cannot be recorded, the change is not completed. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 19.1, 26.2 |
| Business rules | BR-039 |
| Dependencies and open questions | Confirmed by DEC-019 as a compensating safeguard for the single Admin (OQ-033). |

**Acceptance criteria**

1. Given an extracted value is corrected and approved, then the automated proposal, the correction and the approval are separate entries.
2. Given any change, then its date and time are visible.
3. Given an entry cannot be saved, then the change does not take effect and the user is told.

#### FR-PIPE-055 — Compare two versions

| Field | Detail |
|---|---|
| Description | The system shall show the differences between two versions of a scheme. |
| Actor | Admin |
| Trigger or precondition | The Admin selects two versions, or a draft and the approved version. |
| Expected system behaviour | Added, changed and removed details are shown with both values and their sources. |
| Expected outcome | The Admin can see every effect of a change in one place. |
| Alternative or failure behaviour | If there is no difference, that is stated. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 22.2, 26.2 |
| Business rules | BR-039 |
| Dependencies and open questions | Confirmed by DEC-019 as a compensating safeguard for the single Admin (OQ-033). |

**Acceptance criteria**

1. Given a changed income limit, then the earlier and later limits are both shown.
2. Given a removed document requirement, then it is shown as removed.
3. Given identical versions, then "no differences" is shown.

#### FR-PIPE-056 — Restore an earlier approved version

| Field | Detail |
|---|---|
| Description | The system shall let the Admin replace an incorrect published version with an earlier approved one. |
| Actor | Admin |
| Trigger or precondition | A published update is found to be wrong. |
| Expected system behaviour | The Admin sees what would change, gives a reason and confirms. The restored content becomes a new current version, and the incorrect one is kept and marked. |
| Expected outcome | Wrong information is taken out of use without rewriting history. |
| Alternative or failure behaviour | If the earlier version is itself outdated, or its source is no longer valid, the affected details are restored as unconfirmed. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 13.2, 20.1, 26.2 |
| Business rules | BR-029, BR-030, BR-034, BR-036, BR-039 |
| Dependencies and open questions | Confirmed by DEC-019 as a compensating safeguard for the single Admin (OQ-033). What is done for citizens who already received incorrect guidance is open. See OQ-035. |

**Acceptance criteria**

1. Given a restoration is confirmed, when a citizen asks afterwards, then the incorrect version is not used.
2. Given no reason is entered, then the restoration is not carried out.
3. Given a restoration, then the incorrect version, the reason, the person and the date remain in the history.
4. Given the earlier version contains a deadline that has passed, then it is not restored as an active deadline.
5. Given a restoration is being considered, then the impact under FR-SCHEME-017 can be viewed before it is confirmed.

#### FR-PIPE-057 — Protect the change history

| Field | Detail |
|---|---|
| Description | The system shall prevent approval and change history entries from being edited or removed through ordinary administrative functions. |
| Actor | Admin |
| Trigger or precondition | A history entry exists. |
| Expected system behaviour | Entries can be viewed. A mistake is corrected by adding a new entry. |
| Expected outcome | The history can be relied on in a later review. |
| Alternative or failure behaviour | If an approved retention rule requires removal, the removal itself is recorded. |
| Priority | Must Have |
| Decision status | Confirmed Scope |
| Vision | Sections 19.1, 13.2, 26.2 |
| Business rules | BR-039 |
| Dependencies and open questions | Confirmed by DEC-019 as a compensating safeguard for the single Admin (OQ-033). How the records are made immutable belongs to the security design. See OQ-037. |

**Acceptance criteria**

1. Given a history entry, then the admin website offers no function to edit or delete it.
2. Given a restoration or rejection, then no earlier entry disappears.
3. Given entries are removed under an approved rule, then the date and the rule are recorded.

**Stage: Failed ingestion and reprocessing**

#### FR-PIPE-058 — Record a failed job with its reason

| Field | Detail |
|---|---|
| Description | The system shall record each failed pipeline job with the stage at which it failed and an understandable reason. |
| Actor | Admin |
| Trigger or precondition | Collection, extraction, structuring or validation ends with an error. |
| Expected system behaviour | The job is marked failed with its source, stage, date and reason. Its failure does not change published information. |
| Expected outcome | The Admin knows what failed and what to do next. |
| Alternative or failure behaviour | If the reason is not known, it is shown as unknown with the stage. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 13.2, 20.1 |
| Business rules | BR-038 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given a download fails, then the stage "collection" and the reason are shown.
2. Given a failed job, then published information on the scheme is unchanged.
3. Given a failure, then the description can be understood without technical logs.

#### FR-PIPE-059 — Retry a failed job

| Field | Detail |
|---|---|
| Description | The system shall let a failed job be tried again from the last successful stage or from the beginning. |
| Actor | Admin |
| Trigger or precondition | A job has failed and its cause may be temporary or has been corrected. |
| Expected system behaviour | The Admin can retry. Automatic retries, if approved, stop at the approved limit. Each attempt is recorded. |
| Expected outcome | Temporary failures do not require starting over. |
| Alternative or failure behaviour | If the approved limit is reached, the job is listed for manual handling. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 13.2 |
| Business rules | BR-026, BR-038 |
| Dependencies and open questions | Retry limits are not set. See OQ-029, OQ-036. |

**Acceptance criteria**

1. Given extraction failed after successful collection, when it is retried, then the document does not have to be collected again.
2. Given the retry limit is reached, then no further automatic attempt is made and the job needs manual handling.
3. Given collection was stopped by an access restriction, then it is not retried automatically.

#### FR-PIPE-060 — Prevent duplicate results from repeated processing

| Field | Detail |
|---|---|
| Description | The system shall ensure that repeating a job does not create duplicate schemes, drafts or documents. |
| Actor | Admin |
| Trigger or precondition | A job is retried, started twice or repeated after an interruption. |
| Expected system behaviour | The repeated job updates or replaces its own unfinished result, or is reported as already completed. |
| Expected outcome | The catalogue remains consistent after recovery. |
| Alternative or failure behaviour | If it cannot be established whether an earlier attempt succeeded, the job is stopped and shown for manual handling. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 13.2 |
| Business rules | BR-031, BR-038 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given the same job is started twice, then at most one resulting draft exists.
2. Given a completed job is started again without a reprocessing request, then no second draft is created and the existing result is shown.
3. Given a retry succeeds, then the results of the failed attempt are not shown as a separate draft.

#### FR-PIPE-061 — Recover from an interrupted job

| Field | Detail |
|---|---|
| Description | The system shall identify a job that stopped before finishing and prevent its partial result from being treated as complete. |
| Actor | Admin |
| Trigger or precondition | Processing stops unexpectedly, for example because of a connection or service failure. |
| Expected system behaviour | The job is marked interrupted, and completed stages are kept. |
| Expected outcome | An interruption leaves no hidden half-finished result. |
| Alternative or failure behaviour | If completed stages cannot be confirmed, the job starts again from the raw item. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 13.2 |
| Business rules | BR-038 |
| Dependencies and open questions | How long a job may run before it counts as interrupted is not set. See OQ-029, OQ-036. |

**Acceptance criteria**

1. Given an interrupted extraction, then it is shown as interrupted and not as running or complete.
2. Given an interrupted job, then its partial result cannot be approved.
3. Given the job is resumed or restarted, then FR-PIPE-060 is respected.

#### FR-PIPE-062 — Hand a job over for manual handling

| Field | Detail |
|---|---|
| Description | The system shall let the Admin complete, postpone or close a job that cannot be processed automatically. |
| Actor | Admin |
| Trigger or precondition | A job has reached its retry limit or needs a human decision. |
| Expected system behaviour | The Admin can enter the information by hand from the source, postpone the job with a reason or close it with a reason. |
| Expected outcome | No failed item stays without an owner or next step. |
| Alternative or failure behaviour | If the job is closed without a result, the affected scheme still shows that its check was not completed. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 13.2 |
| Business rules | BR-038 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given manual entry, then the result follows the same validation, review and approval as an extracted draft.
2. Given a job is closed or postponed without a reason, then a reason is requested.
3. Given a closed job for a source check, then the review remains due.

**Stage: Monitoring and error visibility**

#### FR-PIPE-063 — View the status of pipeline jobs

| Field | Detail |
|---|---|
| Description | The system shall show the Admin the current stage and status of each pipeline job. |
| Actor | Admin |
| Trigger or precondition | The Admin opens the pipeline view. |
| Expected system behaviour | Each job shows its source, related scheme if known, stage, status and dates. Status is waiting, running, completed, partial, failed, interrupted or needs manual handling. |
| Expected outcome | The Admin understands the state of the pipeline without technical logs. |
| Alternative or failure behaviour | If the status cannot be obtained, it is shown as unknown with the time of the last known status. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 13.2, 22.2 |
| Business rules | BR-019 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given one running and one failed job, then each is shown with its own status.
2. Given a status filter, then only jobs with that status are listed.
3. Given status information is unavailable, then the view does not show the jobs as completed.

#### FR-PIPE-064 — View collection results and source freshness

| Field | Detail |
|---|---|
| Description | The system shall show for each source the last attempt, its result and the last successful collection or check. |
| Actor | Admin |
| Trigger or precondition | The Admin views the source register or the pipeline. |
| Expected system behaviour | The last attempt and the last success are separate. Sources whose latest attempt failed are highlighted. |
| Expected outcome | A source that has silently stopped working is noticed. |
| Alternative or failure behaviour | If a source has never been collected or checked, that is stated. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 13.2, 20.4, 14.4 |
| Business rules | BR-022, BR-037 |
| Dependencies and open questions | See OQ-012, OQ-029. |

**Acceptance criteria**

1. Given a successful check followed by a failure, then both dates are shown and the source is highlighted.
2. Given a source never checked, then "never checked" is shown.
3. Given automated and manual checks, then the method of each is shown.

#### FR-PIPE-065 — View validation problems

| Field | Detail |
|---|---|
| Description | The system shall show the Admin the open validation problems of all drafts. |
| Actor | Admin |
| Trigger or precondition | One or more drafts have validation problems. |
| Expected system behaviour | Problems are listed with the scheme, affected part, kind of problem and whether it blocks approval. |
| Expected outcome | The Admin can correct problems in a sensible order. |
| Alternative or failure behaviour | If there are none, the view says so. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Section 13.2 |
| Business rules | BR-028 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given a blocking and a non-blocking problem, then the two can be told apart.
2. Given a problem is corrected and the check passes, then it is no longer listed as open.
3. Given a listed problem, then the affected draft can be opened from it.

#### FR-PIPE-066 — View pending reviews and approvals

| Field | Detail |
|---|---|
| Description | The system shall show the Admin the drafts waiting for review and those waiting for approval as separate lists. |
| Actor | Admin |
| Trigger or precondition | Drafts exist that are not yet approved, rejected or closed. |
| Expected system behaviour | Each entry shows the scheme, whether it is new or an update, the waiting time and any open conflict. |
| Expected outcome | Work waiting for a decision is visible. |
| Alternative or failure behaviour | If there are none, the view says so. |
| Priority | Should Have (recommended as Must Have once approved or validated) |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 13.2, 22.2 |
| Business rules | BR-029 |
| Dependencies and open questions | See OQ-029. |

**Acceptance criteria**

1. Given a draft not yet reviewed and one already reviewed, then they appear in different lists.
2. Given a draft is approved, rejected or closed, then it leaves the lists.
3. Given a draft has an open conflict, then this is visible in the list.

#### FR-PIPE-067 — View recently detected source changes

| Field | Detail |
|---|---|
| Description | The system shall show the Admin the source changes that have been recorded or detected and not yet dealt with. |
| Actor | Admin |
| Trigger or precondition | A manual check or an automated detection has reported a change. |
| Expected system behaviour | Each change shows the source, date, kind of change, schemes that may be affected and how it was found. |
| Expected outcome | A known change is not left without action. |
| Alternative or failure behaviour | If the Admin decides that a change is irrelevant, it is closed with a reason. |
| Priority | Should Have |
| Decision status | Proposed |
| Vision | Operational need requiring approval; supports Sections 13.2, 20.4 |
| Business rules | BR-022 |
| Dependencies and open questions | See OQ-029, OQ-034. |

**Acceptance criteria**

1. Given a detected change, then it stays listed until a review or a reasoned closure is recorded.
2. Given a change is closed as irrelevant, then the reason can be viewed.
3. Given only manual checks are in use, then changes found by hand appear in the same list.

#### FR-PIPE-068 — Suggest possible official sources and documents with AI assistance

| Field | Detail |
|---|---|
| Description | The system shall suggest official sources or documents that may contain relevant scheme information, for the Admin to check. |
| Actor | Admin |
| Trigger or precondition | AI-assisted discovery is used, within the sources and access methods permitted. |
| Expected system behaviour | Each suggestion shows where it was found and why it may be relevant. It is only a suggestion until the Admin registers the source under FR-PIPE-001. |
| Expected outcome | The Admin needs less searching and stays in control of what counts as an official source. |
| Alternative or failure behaviour | If nothing suitable is found or access is not permitted, the Admin continues with their own research. |
| Priority | Could Have |
| Decision status | Requires Validation |
| Vision | Section 20.2; supports Sections 13.2, 14.3 |
| Business rules | BR-004, BR-025, BR-026, BR-030 |
| Dependencies and open questions | DEC-009 confirms that AI may assist with discovery. Permitted sources, methods and quality are not decided. No website is assumed to allow automated access. See OQ-029, OQ-030. |

**Acceptance criteria**

1. Given a suggestion, then it is not used for guidance or approval before the Admin has registered the source and reviewed the information.
2. Given a source without recorded permission, then it is not searched automatically.
3. Given the Admin rejects a suggestion, then nothing is added to the catalogue.

---

## 7. Business Rules

A business rule applies wherever a related requirement is used. Breaking a confirmed rule is a defect even if the requirement itself appears to be met.

### BR-001 — Geographical scope

| Field | Detail |
|---|---|
| Description | The service covers only schemes applicable in Rajasthan. It does not claim coverage of any other state. |
| Status | Confirmed Scope |
| Rationale | Confirmed first-release geography. |
| Vision | 11.1, 11.3 |
| Related requirements | FR-CALL-001, FR-CALL-011, FR-NEED-005, FR-DISC-002, FR-SCHEME-001, FR-SCHEME-010, FR-PIPE-049 |

### BR-002 — First-release sector

| Field | Detail |
|---|---|
| Description | The service gives guidance only on education and scholarship schemes. |
| Status | Confirmed Scope |
| Rationale | A narrow sector can be verified and tested more carefully. |
| Vision | 14.2, 15.1 |
| Related requirements | FR-CALL-011, FR-NEED-002, FR-NEED-005, FR-SCHEME-001, FR-SCHEME-010, FR-PIPE-049 |

### BR-003 — Applicability of Central schemes

| Field | Detail |
|---|---|
| Description | A Central Government scheme is presented only when an official source supports its applicability to eligible citizens in Rajasthan. Applicability to a given citizen is never assumed. |
| Status | Confirmed Scope |
| Rationale | Central schemes do not apply automatically to every citizen. |
| Vision | 11.2 |
| Related requirements | FR-DISC-001, FR-DISC-002, FR-DISC-004, FR-SCHEME-001 |

### BR-004 — Official source first

| Field | Detail |
|---|---|
| Description | Scheme facts come only from identifiable official government sources, and the reference is kept. |
| Status | Confirmed Scope |
| Rationale | Guidance must be traceable. |
| Vision | 20.1, 23 |
| Related requirements | FR-LANG-011, FR-DISC-001, FR-DISC-009, FR-ELIG-007, FR-BENEFIT-001 to FR-BENEFIT-003, FR-DOC-001 to FR-DOC-003, FR-APPLY-001 to FR-APPLY-003, FR-APPLY-005, FR-SOURCE-001, FR-SOURCE-002, FR-SOURCE-005, FR-SOURCE-006, FR-SOURCE-008, FR-SOURCE-010, FR-VERIFY-001, FR-CASE-007, FR-WA-003 to FR-WA-006, FR-WA-012, FR-SCHEME-004, FR-SCHEME-005, FR-SCHEME-013, FR-ERROR-005, FR-PIPE-001, FR-PIPE-003, FR-PIPE-005, FR-PIPE-009, FR-PIPE-020, FR-PIPE-029, FR-PIPE-038, FR-PIPE-041, FR-PIPE-068 |

### BR-005 — Eligibility is guidance only

| Field | Detail |
|---|---|
| Description | Eligibility explanations compare the citizen's statements with documented conditions. They are never an official decision. |
| Status | Confirmed Scope |
| Rationale | Only the responsible authority can decide. |
| Vision | 7.3, 20.1, 24 |
| Related requirements | FR-DISC-005, FR-ELIG-002 to FR-ELIG-008, FR-BENEFIT-003, FR-CASE-004, FR-WA-012 |

### BR-006 — Verification status governs presentation

| Field | Detail |
|---|---|
| Description | Only information with the status verified may be presented as confirmed. All other information is withheld or qualified. |
| Status | Confirmed Scope |
| Rationale | Verified and unverified information must be distinguishable. |
| Vision | 20.1 |
| Related requirements | FR-DISC-001, FR-DISC-003, FR-DISC-008, FR-DISC-010, FR-DISC-011, FR-BENEFIT-004, FR-DOC-006, FR-APPLY-004, FR-APPLY-006, FR-SOURCE-004, FR-SOURCE-006, FR-VERIFY-001, FR-VERIFY-002, FR-VERIFY-009, FR-CASE-007, FR-WA-003, FR-WA-005, FR-WA-012, FR-ADMIN-002, FR-ADMIN-007, FR-SCHEME-002, FR-SCHEME-003, FR-SCHEME-005, FR-SCHEME-007, FR-SCHEME-010, FR-SCHEME-016, FR-ERROR-004, FR-PIPE-032, FR-PIPE-041, FR-PIPE-050 |

### BR-007 — Conflicts are not silently resolved

| Field | Detail |
|---|---|
| Description | When official sources conflict, all references are kept and the information is marked for review. The assistant does not choose an answer. |
| Status | Confirmed Scope |
| Rationale | Transparent handling is a confirmed principle. The detailed procedure is proposed. |
| Vision | 20.1, 20.3 |
| Related requirements | FR-ELIG-006, FR-DOC-006, FR-SOURCE-004, FR-VERIFY-007, FR-VERIFY-008, FR-SCHEME-009, FR-ERROR-006, FR-PIPE-030, FR-PIPE-037, FR-PIPE-046 |

### BR-008 — No unauthorized submission

| Field | Detail |
|---|---|
| Description | V1 is link-only. JANSAHAAYAK does not submit applications, sign in to application portals for citizens or retrieve an application status. A later integration would need authorized access and a new decision. |
| Status | Confirmed Scope |
| Rationale | Decision DEC-011. |
| Vision | 14.1, 24 |
| Related requirements | FR-APPLY-001, FR-APPLY-002, FR-APPLY-007, FR-WA-006, FR-WA-012 |

### BR-009 — No government impersonation

| Field | Detail |
|---|---|
| Description | JANSAHAAYAK never presents itself as government-operated, authorized, endorsed or partnered. |
| Status | Confirmed Scope |
| Rationale | It is an individual project. |
| Vision | 20.5, 24 |
| Related requirements | FR-CALL-003, FR-CALL-004, FR-WA-012 |

### BR-010 — No guarantee of approval or acceptance

| Field | Detail |
|---|---|
| Description | No statement, record or message may guarantee eligibility, approval, acceptance or payment of a benefit. |
| Status | Confirmed Scope |
| Rationale | Outcomes depend on official decisions. |
| Vision | 20.1, 24 |
| Related requirements | FR-CALL-006, FR-CALL-012, FR-CALL-015, FR-NEED-004, FR-DISC-005, FR-DISC-006, FR-ELIG-003, FR-ELIG-008, FR-DOC-007, FR-WA-002, FR-WA-012, FR-ERROR-004 |

### BR-011 — Consent before retention and follow-up

| Field | Detail |
|---|---|
| Description | Citizen information is retained in optional records, and follow-up messages are sent, only with the citizen's consent for that purpose. |
| Status | Confirmed Scope |
| Rationale | Consent is a confirmed condition of record keeping. Its wording and mechanism are unresolved. |
| Vision | 19, 19.1, 19.2 |
| Related requirements | FR-CALL-005, FR-CALL-010, FR-CASE-001, FR-CASE-002, FR-CASE-005, FR-CASE-010, FR-CASE-014, FR-CASE-016, FR-RECORD-001, FR-RECORD-003, FR-RECORD-005, FR-RECORD-008, FR-RECORD-017, FR-WA-001, FR-WA-003 to FR-WA-007, FR-WA-013, FR-CONSENT-001 to FR-CONSENT-005, FR-CONSENT-007, FR-CONSENT-011, FR-CONSENT-012, FR-CONSENT-014, FR-CONSENT-016, FR-CONSENT-017, FR-NOTIFY-003 to FR-NOTIFY-005, FR-ERROR-007, FR-ERROR-008 |

### BR-012 — Minimum necessary information

| Field | Detail |
|---|---|
| Description | Only information needed for the assistance purpose is requested, recorded, shown or sent. |
| Status | Confirmed Scope |
| Rationale | Confirmed privacy principle. |
| Vision | 19.1 |
| Related requirements | FR-CALL-005, FR-VOICE-002, FR-VOICE-003, FR-VOICE-006, FR-VOICE-007, FR-NEED-003, FR-NEED-004, FR-NEED-006, FR-ELIG-001, FR-DOC-004, FR-CASE-003, FR-CASE-005, FR-CASE-012, FR-CASE-014, FR-CASE-016, FR-RECORD-001, FR-RECORD-004, FR-RECORD-006, FR-RECORD-007, FR-RECORD-009, FR-RECORD-011, FR-RECORD-014, FR-RECORD-017, FR-RECORD-018, FR-WA-010, FR-WA-011, FR-WA-013, FR-AUTH-005, FR-ADMIN-003, FR-SCHEME-023, FR-CASEADM-001, FR-CASEADM-002, FR-CONSENT-004, FR-CONSENT-006, FR-CONSENT-008 to FR-CONSENT-010, FR-CONSENT-012, FR-CONSENT-014, FR-CONSENT-016, FR-CONSENT-018, FR-NOTIFY-004 to FR-NOTIFY-006 |

### BR-013 — Case File identity

| Field | Detail |
|---|---|
| Description | The Service-Readiness Case File is a JANSAHAAYAK assistance record. It is never presented as a government record, certificate, approval or acknowledgement. |
| Status | Confirmed Scope |
| Rationale | Prevents citizens and others from relying on it as an official document. |
| Vision | 18.4 |
| Related requirements | FR-DOC-004, FR-DOC-005, FR-DOC-007, FR-CASE-001, FR-CASE-003 to FR-CASE-008, FR-CASE-011, FR-CASE-013, FR-CASE-015, FR-CASE-016, FR-WA-001, FR-WA-002, FR-WA-005, FR-WA-013, FR-ADMIN-004, FR-CASEADM-003, FR-NOTIFY-003, FR-NOTIFY-005 |

### BR-014 — Limits of human assistance

| Field | Detail |
|---|---|
| Status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Replaced by | BR-050 |
| Former description | No immediate response, round-the-clock support, live transfer, response time or resolution is promised. |
| Former vision reference | 17.4 (Project Vision Version 1.0) |

### BR-015 — Honest language support

| Field | Detail |
|---|---|
| Description | A language or variety is offered only to the extent that it has been validated. No Rajasthani variety is claimed as supported without a recorded result. |
| Status | Confirmed Scope |
| Rationale | Language quality must be measured and not assumed. |
| Vision | 12.2, 12.3 |
| Related requirements | FR-LANG-001 to FR-LANG-008, FR-LANG-010, FR-LANG-011, FR-WA-011 |

### BR-016 — Out-of-scope requests

| Field | Detail |
|---|---|
| Description | A request outside the supported scope is declined clearly and without unsupported guidance. |
| Status | Confirmed Scope |
| Rationale | Honesty about limits is a confirmed principle. |
| Vision | 14.1, 23 |
| Related requirements | FR-CALL-011, FR-NEED-005, FR-WA-009, FR-WA-012 |

### BR-017 — Retention limits

| Field | Detail |
|---|---|
| Description | Full call audio is not routinely retained. Other information is kept only for the approved period and purpose. |
| Status | Confirmed Scope |
| Rationale | No routine audio retention is a confirmed intention. The periods are unresolved. |
| Vision | 19.4 |
| Related requirements | FR-RECORD-008, FR-RECORD-010, FR-RECORD-016, FR-RECORD-021, FR-CASEADM-002, FR-CONSENT-018, FR-CONSENT-019 |

### BR-018 — Caller ID is not identity

| Field | Detail |
|---|---|
| Description | A phone number alone never verifies a citizen. Personal information from an earlier record is not revealed without the approved verification. |
| Status | Proposed |
| Rationale | Phones are shared and numbers change. The rule belongs to the proposed caller-recognition model. |
| Vision | 19.3 |
| Related requirements | FR-CASE-011, FR-RECORD-003, FR-RECORD-004, FR-RECORD-011 to FR-RECORD-013, FR-RECORD-020, FR-WA-011, FR-CONSENT-006, FR-NOTIFY-006 |

### BR-019 — Administrative access

| Field | Detail |
|---|---|
| Description | Only the signed-in Admin can use administrative functions and view citizen information in the first release. |
| Status | Confirmed Scope |
| Rationale | Confirmed operating model. |
| Vision | 13.2, 19.1 |
| Related requirements | FR-VERIFY-001, FR-CASE-012, FR-RECORD-006, FR-RECORD-015, FR-AUTH-001 to FR-AUTH-006, FR-ADMIN-001 to FR-ADMIN-004, FR-ADMIN-008, FR-ADMIN-009, FR-SCHEME-002, FR-CASEADM-001 to FR-CASEADM-003, FR-PIPE-063 |

### BR-020 — Facts and explanations are distinguished

| Field | Detail |
|---|---|
| Description | Documented government facts are kept distinguishable from explanations produced by the assistant. |
| Status | Confirmed Scope |
| Rationale | Citizens must not mistake an explanation for official wording. |
| Vision | 20.1 |
| Related requirements | FR-CALL-013, FR-LANG-009, FR-BENEFIT-001, FR-SOURCE-005, FR-VERIFY-006 |

### BR-021 — Honest description of call charges

| Field | Detail |
|---|---|
| Description | Calls are not described as free until the number and charging arrangement have been verified. Charges are disclosed if they apply. |
| Status | Proposed |
| Rationale | The number type is only proposed. |
| Vision | 13.4 |
| Related requirements | FR-CALL-014 |

### BR-022 — Outdated information is not current

| Field | Detail |
|---|---|
| Description | Information known to be outdated, or tied to an earlier period, is not presented as current. |
| Status | Confirmed Scope |
| Rationale | Scheme information changes. |
| Vision | 20.1, 20.4 |
| Related requirements | FR-DISC-003, FR-DISC-008, FR-BENEFIT-005, FR-APPLY-004, FR-APPLY-006, FR-APPLY-008, FR-SOURCE-003, FR-VERIFY-003 to FR-VERIFY-005, FR-SCHEME-008, FR-SCHEME-018, FR-SCHEME-019, FR-SCHEME-021, FR-SCHEME-023, FR-PIPE-009, FR-PIPE-013 to FR-PIPE-016, FR-PIPE-026, FR-PIPE-035, FR-PIPE-064, FR-PIPE-067 |

### BR-023 — Source order for review

| Field | Detail |
|---|---|
| Description | Review considers sources in this order: the latest official notification or order, the department website, the official scheme portal, and then other official publications. The order guides review and does not settle a conflict by itself. |
| Status | Proposed |
| Rationale | Gives reviewers a consistent starting point. |
| Vision | 20.2 |
| Related requirements | FR-VERIFY-001, FR-VERIFY-007, FR-VERIFY-008, FR-SCHEME-009, FR-PIPE-002 |

### BR-024 — Review before a public pilot

| Field | Detail |
|---|---|
| Description | Real citizens' personal information is not handled in a public pilot until legal and privacy review has been completed. |
| Status | Requires Validation |
| Rationale | The vision sets this review as a prerequisite. |
| Vision | 19.5, 25.2 |
| Related requirements | FR-CASE-001, FR-CASE-016, FR-RECORD-001, FR-RECORD-003, FR-RECORD-019, FR-WA-002, FR-WA-013, FR-CONSENT-002, FR-CONSENT-011, FR-NOTIFY-003, FR-NOTIFY-005 |

### BR-025 — Registered sources only

| Field | Detail |
|---|---|
| Description | Scheme information is collected only from sources registered with their location and the basis for treating them as official. |
| Status | Proposed |
| Rationale | Official status must be established before information is relied on. |
| Vision | 20.1 |
| Related requirements | FR-SOURCE-008, FR-PIPE-001, FR-PIPE-002, FR-PIPE-004, FR-PIPE-005, FR-PIPE-068 |

### BR-026 — Permitted collection only

| Field | Detail |
|---|---|
| Description | Information is retrieved automatically only where this is recorded as permitted. Login requirements, human checks and other access restrictions are never bypassed. |
| Status | Proposed |
| Rationale | Public availability does not by itself mean that automated retrieval is allowed. |
| Vision | 20.1, 24 |
| Related requirements | FR-SOURCE-009, FR-PIPE-006 to FR-PIPE-008, FR-PIPE-014, FR-PIPE-059, FR-PIPE-068 |

### BR-027 — Extracted information is unverified

| Field | Detail |
|---|---|
| Description | Information produced by extraction, text recognition or another automated function starts as unverified, whatever its apparent quality. |
| Status | Proposed |
| Rationale | Applies the confirmed verification principle (BR-006) to automated processing. |
| Vision | 20.1 |
| Related requirements | FR-PIPE-018 to FR-PIPE-021, FR-PIPE-024, FR-PIPE-042 |

### BR-028 — Automated checks are not verification

| Field | Detail |
|---|---|
| Description | Passing automated checks never makes information verified. Verification is a recorded decision by a person. |
| Status | Proposed |
| Rationale | Automated checks can miss errors. |
| Vision | 20.1, 13.2 |
| Related requirements | FR-PIPE-028 to FR-PIPE-032, FR-PIPE-042, FR-PIPE-049, FR-PIPE-065 |

### BR-029 — Approval before publication

| Field | Detail |
|---|---|
| Description | Only the current version approved and then published by the Admin may be used for scheme guidance. Raw, processed, reviewed-but-not-approved, rejected and superseded information may not. |
| Status | Confirmed Scope |
| Rationale | Decision DEC-016. Prevents unreviewed information from reaching citizens. |
| Vision | 20.1 |
| Related requirements | FR-SCHEME-012, FR-SCHEME-015, FR-SCHEME-021, FR-PIPE-012, FR-PIPE-017, FR-PIPE-023 to FR-PIPE-025, FR-PIPE-028, FR-PIPE-037, FR-PIPE-044, FR-PIPE-046 to FR-PIPE-051, FR-PIPE-056, FR-PIPE-066 |

### BR-030 — No approval by automated functions

| Field | Detail |
|---|---|
| Description | No automated function, including an AI-based one, may verify, approve, publish or restore scheme information. |
| Status | Confirmed Scope |
| Rationale | Decision DEC-017. Responsibility for published information stays with a person. |
| Vision | 20.1, 13.2 |
| Related requirements | FR-PIPE-017, FR-PIPE-032, FR-PIPE-047, FR-PIPE-052, FR-PIPE-056, FR-PIPE-068 |

### BR-031 — No automatic merging

| Field | Detail |
|---|---|
| Description | Possible duplicate schemes are combined only after a recorded decision by the Admin. |
| Status | Proposed |
| Rationale | Schemes with similar names can have different conditions. |
| Vision | 7.1, 20.1 |
| Related requirements | FR-PIPE-033, FR-PIPE-034, FR-PIPE-051, FR-PIPE-060 |

### BR-032 — Every fact has evidence

| Field | Detail |
|---|---|
| Description | Every published scheme fact can be traced to at least one official source item. A fact without evidence cannot become verified. |
| Status | Proposed |
| Rationale | Extends the confirmed official-source rule (BR-004) to single facts. |
| Vision | 20.1 |
| Related requirements | FR-SOURCE-010, FR-PIPE-009, FR-PIPE-015, FR-PIPE-019, FR-PIPE-020, FR-PIPE-027, FR-PIPE-029, FR-PIPE-031, FR-PIPE-038 to FR-PIPE-041, FR-PIPE-043, FR-PIPE-049 |

### BR-033 — No automatic carry-over between years

| Field | Detail |
|---|---|
| Description | Conditions, amounts, documents and dates from one academic year are not presented as applying to another year without verification. |
| Status | Proposed |
| Rationale | Education schemes can change each year. |
| Vision | 20.1, 20.4 |
| Related requirements | FR-BENEFIT-005, FR-APPLY-004, FR-ADMIN-007, FR-SCHEME-020, FR-SCHEME-021, FR-PIPE-026 |

### BR-034 — Past dates are not active opportunities

| Field | Detail |
|---|---|
| Description | An application period that has ended is never presented, published again or restored as open. |
| Status | Proposed |
| Rationale | Applies the confirmed rule on outdated information (BR-022) to application periods. |
| Vision | 20.1, 20.4 |
| Related requirements | FR-DISC-003, FR-APPLY-004, FR-APPLY-008, FR-ADMIN-007, FR-SCHEME-014, FR-SCHEME-018, FR-SCHEME-019, FR-PIPE-026, FR-PIPE-056 |

### BR-035 — Notifications do not replace schemes

| Field | Detail |
|---|---|
| Description | A temporary or yearly notification changes only the details and period it concerns. It does not replace continuing scheme information. |
| Status | Proposed |
| Rationale | A short-term notice and a continuing scheme have different lifetimes. |
| Vision | 20.1, 20.4 |
| Related requirements | FR-SCHEME-022, FR-PIPE-036 |

### BR-036 — Rollback preserves history

| Field | Detail |
|---|---|
| Description | Restoring an earlier version creates a new current version. The incorrect version and the reason for replacing it are kept. |
| Status | Confirmed Scope |
| Rationale | Decision DEC-019. It must remain possible to establish what citizens were told. |
| Vision | 20.1 |
| Related requirements | FR-SCHEME-017, FR-PIPE-053, FR-PIPE-056 |

### BR-037 — A failed check confirms nothing

| Field | Detail |
|---|---|
| Description | A failed, blocked or incomplete collection or check never renews a verification or review date. |
| Status | Proposed |
| Rationale | An unreachable source may have changed. |
| Vision | 20.1, 20.4 |
| Related requirements | FR-SOURCE-006, FR-SOURCE-007, FR-SOURCE-009, FR-VERIFY-004, FR-PIPE-011, FR-PIPE-013, FR-PIPE-016, FR-PIPE-064 |

### BR-038 — Failed work changes nothing published

| Field | Detail |
|---|---|
| Description | Failed, interrupted or repeated processing does not change published information or create duplicate entries. |
| Status | Proposed |
| Rationale | The catalogue must remain consistent when processing fails. |
| Vision | 20.1 |
| Related requirements | FR-PIPE-010, FR-PIPE-022, FR-PIPE-035, FR-PIPE-045, FR-PIPE-058 to FR-PIPE-062 |

### BR-039 — Change history is permanent

| Field | Detail |
|---|---|
| Description | Entries on verification, approval, rejection, change and restoration cannot be edited through ordinary administrative functions. Removal under an approved retention rule is itself recorded. |
| Status | Confirmed Scope |
| Rationale | Decision DEC-019. The history supports later review and accountability. |
| Vision | 13.2, 19.1 |
| Related requirements | FR-SOURCE-008, FR-RECORD-015, FR-RECORD-021, FR-SCHEME-012, FR-SCHEME-013, FR-SCHEME-017, FR-SCHEME-023, FR-PIPE-034, FR-PIPE-043, FR-PIPE-044, FR-PIPE-047, FR-PIPE-048, FR-PIPE-053 to FR-PIPE-057 |

### BR-040 — Consent limits processing

| Field | Detail |
|---|---|
| Description | A purpose that needs consent is carried out only while the latest recorded outcome for that purpose is agreement. Missing, unclear, refused or withdrawn consent means no. |
| Status | Proposed |
| Rationale | Gives practical effect to the confirmed consent rule (BR-011). |
| Vision | 19.1, 19.2 |
| Related requirements | FR-RECORD-003, FR-WA-002 to FR-WA-007, FR-WA-013, FR-CONSENT-002, FR-CONSENT-003, FR-CONSENT-007, FR-CONSENT-015, FR-CONSENT-017, FR-NOTIFY-003 to FR-NOTIFY-005 |

### BR-041 — Withdrawal stops optional use

| Field | Detail |
|---|---|
| Description | A recorded withdrawal stops future optional processing for that purpose at once. Information already held is handled under the approved withdrawal rule. |
| Status | Proposed |
| Rationale | Consent must remain the citizen's choice after it was given. |
| Vision | 19.1, 19.5 |
| Related requirements | FR-WA-007, FR-ADMIN-009, FR-CONSENT-007, FR-CONSENT-019 to FR-CONSENT-021, FR-NOTIFY-004 |

### BR-042 — Information about minors

| Field | Detail |
|---|---|
| Description | Only the minimum about a minor is requested. Nothing about a minor is retained until an approved rule for minors exists and its consent condition is met. |
| Status | Unresolved |
| Rationale | Students may be children, and the vision sets no rule for them. No age threshold or legal interpretation is assumed. |
| Vision | 16.1, 19.1, 19.5 |
| Related requirements | FR-NEED-006, FR-RECORD-014, FR-CONSENT-002, FR-CONSENT-009 to FR-CONSENT-015 |

### BR-043 — Identity or authority before access

| Field | Detail |
|---|---|
| Description | Information from an earlier record or Case File is given only after the approved verification of the citizen, or of another person's authority. A phone number, a reference number, a stated relationship or any combination of these is not sufficient by itself. |
| Status | Proposed |
| Rationale | Extends the caller-ID rule (BR-018) to references and representatives. |
| Vision | 19.1, 19.3 |
| Related requirements | FR-CASE-012, FR-RECORD-003, FR-RECORD-004, FR-RECORD-011 to FR-RECORD-015, FR-RECORD-020, FR-NOTIFY-006 |

### BR-044 — Provider statements need evidence

| Field | Detail |
|---|---|
| Description | JANSAHAAYAK's own data handling and that of its providers are described separately. No statement on provider deletion or retention is made without verified evidence. |
| Status | Proposed |
| Rationale | Provider behaviour depends on contracts and technical settings that are not yet known. |
| Vision | 19.4, 19.5 |
| Related requirements | FR-RECORD-008, FR-RECORD-019, FR-RECORD-023, FR-CONSENT-001, FR-CONSENT-020, FR-CONSENT-021 |

### BR-045 — Temporary data stays temporary

| Field | Detail |
|---|---|
| Description | Temporary audio, transcripts and logs are not used as additional citizen records, and are removed under the approved rule. |
| Status | Proposed |
| Rationale | Otherwise the intention not to retain full call audio could be defeated by other copies. |
| Vision | 19.1, 19.4 |
| Related requirements | FR-RECORD-001, FR-RECORD-010, FR-RECORD-016 to FR-RECORD-018, FR-CONSENT-018 |

### BR-046 — Data requests receive an answer

| Field | Detail |
|---|---|
| Description | Each request for access, correction or deletion ends with an outcome or an explanation. Information that must be kept under an approved obligation is limited to what is necessary and explained. |
| Status | Proposed |
| Rationale | Deletion cannot always be complete or immediate, but the citizen must know the result. |
| Vision | 19.1, 19.5 |
| Related requirements | FR-RECORD-007, FR-RECORD-008, FR-RECORD-020 to FR-RECORD-022, FR-ADMIN-009, FR-CONSENT-019, FR-CONSENT-021 |

### BR-047 — Suspended, inactive and withdrawn are different

| Field | Detail |
|---|---|
| Description | A suspended scheme is temporarily out of guidance. An inactive scheme continues but has no open or announced application period. A withdrawn scheme is permanently removed from guidance. Suspension or discontinuation is attributed to the authority only with an official source. |
| Status | Proposed |
| Rationale | Citizens must not be told that a scheme has ended when it is only paused or between periods. |
| Vision | 11.2, 20.1, 20.4 |
| Related requirements | FR-DISC-003, FR-DISC-011, FR-SCHEME-010, FR-SCHEME-012 to FR-SCHEME-015 |

### BR-048 — Each detail has its own status

| Field | Detail |
|---|---|
| Description | The status of one scheme detail does not change the status of another. A scheme with unconfirmed details may be published or stay in guidance only if its essential details are verified, no unverified eligibility-critical detail is presented as confirmed and every unconfirmed detail is identified (DEC-018). |
| Status | Confirmed Scope |
| Rationale | Decision DEC-018. Removes doubtful information without hiding reliable information. |
| Vision | 20.1 |
| Related requirements | FR-DISC-008, FR-DISC-010, FR-DOC-006, FR-SCHEME-008, FR-SCHEME-016, FR-PIPE-025, FR-PIPE-049 |

### BR-049 — Return to guidance needs review

| Field | Detail |
|---|---|
| Description | A suspended, inactive or withdrawn scheme returns to guidance only after review and approval. |
| Status | Proposed |
| Rationale | Information may have changed while the scheme was out of guidance. |
| Vision | 20.1, 20.4 |
| Related requirements | FR-SCHEME-015 |

### BR-050 — Citizen queries are handled only by the AI assistant

| Field | Detail |
|---|---|
| Description | The AI assistant handles every citizen conversation, by phone and by WhatsApp. No human operator, callback, call transfer or handoff is offered, promised or provided. When the assistant cannot answer reliably, it says so and gives the official source or channel where one is recorded. |
| Status | Confirmed Scope |
| Rationale | Decision DEC-001. The Admin's review of scheme information and decisions on data requests are administration and not citizen assistance. |
| Vision | 17.1, 17.2, 17.4, 26.2 |
| Related requirements | FR-CALL-002, FR-CALL-009, FR-CALL-012, FR-CALL-015, FR-WA-011, FR-WA-012, FR-CONSENT-006, FR-ERROR-001 |

### BR-051 — Citizens are told about AI and outside processing

| Field | Detail |
|---|---|
| Description | On both channels, citizens are told that they are interacting with an automated AI assistant, that external technology providers may process their speech, and that their information may be processed to give the requested help. Disclosure does not replace consent. |
| Status | Confirmed Scope |
| Rationale | Decision DEC-012. |
| Vision | 19.2 |
| Related requirements | FR-CALL-013, FR-RECORD-023, FR-WA-011, FR-CONSENT-001 |

### BR-052 — Citizen and scheme information are kept apart

| Field | Detail |
|---|---|
| Description | Citizen information never enters the Scheme Data Pipeline or the catalogue, and scheme information is never changed by what a citizen says. They meet only when circumstances are compared with approved scheme information. |
| Status | Confirmed Scope |
| Rationale | Decision DEC-010. |
| Vision | 9 |
| Related requirements | FR-NEED-003, FR-CASE-003, FR-RECORD-001, FR-WA-011, FR-PIPE-023 |

---

## 8. Functional Workflows

These workflows show how requirements work together. They are not detailed user journeys and do not add requirements.

### 8.1 WF-01 — First-time citizen call

| Field | Detail |
|---|---|
| Initiating event | A citizen calls for the first time |
| Primary actor | Citizen |
| Expected outcome | The citizen knows the relevant options and next steps. |
| Decision status | Confirmed Scope; notices and consent mechanism Proposed |
| Related requirements | FR-CALL-001 to FR-CALL-006, FR-CALL-010, FR-CALL-013, FR-VOICE-001, FR-VOICE-002, FR-VOICE-010, FR-NEED-001, FR-CASE-001, FR-RECORD-001 |

**Main steps**

1. The assistant answers, welcomes the citizen and gives the approved statements.
2. The citizen chooses a language and explains the need.
3. The assistant checks scope and collects the necessary context.
4. The assistant gives guidance on schemes, eligibility, benefits, documents and procedure.
5. Where consent is given, a record or Case File is created.
6. The assistant states the next steps and the call ends.

**Alternative paths**

- The citizen asks only about one known scheme.
- The citizen refuses retention and continues with basic information.
- The citizen asks for a person; the assistant explains that no human operator is available (FR-CALL-015).
- The assistant cannot answer reliably, and WF-34 applies.

**Case File.** With the citizen's agreement, WF-35 delivers the Case File by SMS link.

**Failure paths**

- The call cannot be served.
- The call drops.
- Speech cannot be recognised.

### 8.2 WF-02 — Returning citizen

| Field | Detail |
|---|---|
| Initiating event | A citizen wants to continue an earlier journey, and recognition has been approved |
| Primary actor | Citizen |
| Expected outcome | The citizen continues safely, or starts again without disclosure. |
| Decision status | Proposed |
| Related requirements | FR-RECORD-003, FR-RECORD-004, FR-CASE-010, FR-CASE-011, FR-ERROR-008 |

**Main steps**

1. The assistant asks whether the citizen wants to continue an earlier journey.
2. The citizen gives a reference.
3. The assistant applies the approved verification.
4. The citizen permits linking.
5. The journey continues, and the Case File is updated.

**Alternative paths**

- The citizen prefers a new journey.
- The citizen has no reference.

**Failure paths**

- Verification fails, so nothing is revealed and a new journey starts.
- The record cannot be retrieved.

### 8.3 WF-03 — Language selection and switching

| Field | Detail |
|---|---|
| Initiating event | A call has started, or the citizen asks for another language |
| Primary actor | Citizen |
| Expected outcome | The conversation takes place in an available language the citizen accepts. |
| Decision status | Confirmed Scope; quality Requires Validation |
| Related requirements | FR-LANG-001 to FR-LANG-003, FR-LANG-005 to FR-LANG-008, FR-LANG-010, FR-LANG-011 |

**Main steps**

1. The assistant names the available languages.
2. The citizen chooses.
3. The conversation continues in that language.
4. The citizen may switch later without losing context.

**Alternative paths**

- The language is identified from speech, if validated.
- The citizen mixes languages.

**Failure paths**

- The language or variety is not supported.
- The choice is not understood.

### 8.4 WF-04 — Citizen requirement identification

| Field | Detail |
|---|---|
| Initiating event | The conversation language is set |
| Primary actor | Citizen |
| Expected outcome | The request is understood well enough to continue, or is declined clearly. |
| Decision status | Confirmed Scope |
| Related requirements | FR-VOICE-002, FR-VOICE-003, FR-VOICE-005, FR-VOICE-006, FR-NEED-001 to FR-NEED-006, FR-CALL-009, FR-CALL-011 |

**Main steps**

1. The citizen explains the need.
2. The assistant identifies the purpose and the sector.
3. The assistant asks necessary follow-up questions.
4. The assistant confirms important facts.

**Alternative paths**

- The request is for another person.
- The citizen withholds a fact.

**Failure paths**

- The request is out of scope.
- The answers remain unclear.

### 8.5 WF-05 — Scheme discovery

| Field | Detail |
|---|---|
| Initiating event | The request is in scope |
| Primary actor | Citizen |
| Expected outcome | The citizen knows which schemes may be relevant, or that none was identified. |
| Decision status | Confirmed Scope; catalogue Unresolved |
| Related requirements | FR-DISC-001 to FR-DISC-009, FR-ERROR-004 |

**Main steps**

1. The assistant compares the stated circumstances with the catalogue.
2. Schemes not applicable in Rajasthan are excluded.
3. The assistant presents possibly relevant schemes with their level, status and reason.
4. The citizen chooses one to explore.

**Alternative paths**

- Many schemes match, so they are presented in groups.
- The citizen names a scheme.

**Failure paths**

- No scheme is found.
- Scheme information is incomplete or outdated.

### 8.6 WF-06 — Eligibility guidance

| Field | Detail |
|---|---|
| Initiating event | The citizen has chosen a scheme |
| Primary actor | Citizen |
| Expected outcome | The citizen understands the conditions and the gaps, without any decision being implied. |
| Decision status | Confirmed Scope |
| Related requirements | FR-ELIG-001 to FR-ELIG-008, FR-ERROR-006 |

**Main steps**

1. The assistant asks for the missing relevant facts.
2. The assistant compares the facts with the documented conditions.
3. The assistant explains which conditions appear satisfied, do not appear satisfied or cannot be determined.
4. The assistant states that this is guidance only.

**Alternative paths**

- The citizen corrects a fact.
- A recorded exception applies.

**Failure paths**

- The criteria are ambiguous, conflicting or not recorded.

### 8.7 WF-07 — Benefits guidance

| Field | Detail |
|---|---|
| Initiating event | The citizen asks what a scheme provides |
| Primary actor | Citizen |
| Expected outcome | The citizen understands the documented benefits and their limits. |
| Decision status | Confirmed Scope |
| Related requirements | FR-BENEFIT-001 to FR-BENEFIT-005 |

**Main steps**

1. The assistant explains the recorded benefits.
2. The assistant states verified amounts and conditions.
3. The assistant names the period the information relates to.

**Alternative paths**

- The benefit varies, and the deciding fact is missing.

**Failure paths**

- Benefit details are missing, unclear or outdated.

### 8.8 WF-08 — Required-document guidance

| Field | Detail |
|---|---|
| Initiating event | The citizen asks about documents |
| Primary actor | Citizen |
| Expected outcome | The citizen knows what to prepare; nothing is described as verified. |
| Decision status | Confirmed Scope; readiness check Proposed |
| Related requirements | FR-DOC-001 to FR-DOC-007 |

**Main steps**

1. The assistant lists the recorded documents.
2. The assistant explains conditions and purposes where supported.
3. The citizen says which documents are available.
4. The assistant gives a checklist of what remains.

**Alternative paths**

- The citizen wants only the list.

**Failure paths**

- The list is incomplete, uncertain or conflicting.

### 8.9 WF-09 — Application procedure guidance

| Field | Detail |
|---|---|
| Initiating event | The citizen asks how to apply |
| Primary actor | Citizen |
| Expected outcome | The citizen knows how and where to apply officially. |
| Decision status | Confirmed Scope |
| Related requirements | FR-APPLY-001 to FR-APPLY-007, FR-ERROR-005 |

**Main steps**

1. The assistant names the responsible authority and the official channel.
2. The assistant explains the recorded steps in order.
3. The assistant gives the verified deadline and any institutional steps.
4. The assistant directs the citizen to the official channel.

**Alternative paths**

- The citizen asks to repeat a step.
- The citizen asks JANSAHAAYAK to apply, and this is declined.

**Failure paths**

- The procedure is missing or under review.
- The official channel is recorded as unavailable.

### 8.10 WF-10 — Case File creation and update

| Field | Detail |
|---|---|
| Initiating event | Guidance has been given, and the citizen has been asked about retention |
| Primary actor | Citizen |
| Expected outcome | The journey is recorded as a JANSAHAAYAK record, or the citizen continues without one. |
| Decision status | Confirmed Scope as a concept; contents Proposed |
| Related requirements | FR-CASE-001 to FR-CASE-008, FR-CASE-010, FR-CASE-011, FR-CASE-013 to FR-CASE-015, FR-ERROR-008 |

**Main steps**

1. The citizen agrees to retention.
2. A Case File is created and linked to the journey.
3. The approved contents are recorded.
4. The reference is given, if approved.
5. Later permitted information updates the Case File.

**Alternative paths**

- The citizen declines retention.
- The journey ends early, and the Case File is marked incomplete.

**Failure paths**

- The Case File cannot be created or updated.

### 8.11 WF-11 — Human-assistance escalation

| Field | Detail |
|---|---|
| Decision status | Withdrawn |
| Withdrawn by | DEC-001, 16 December 2026 |
| Replaced by | WF-34 |
| Former content | The assistant offered human assistance, recorded a request with consent, and the human support provider contacted the citizen and recorded the outcome. |

### 8.12 WF-12 — Admin scheme creation and update

| Field | Detail |
|---|---|
| Initiating event | The Admin has signed in and has scheme information to add or change |
| Primary actor | Admin |
| Expected outcome | The catalogue is updated, and unverified information is not treated as verified. |
| Decision status | Confirmed Scope; release step Proposed |
| Related requirements | FR-SCHEME-001 to FR-SCHEME-004, FR-SCHEME-007, FR-SCHEME-010, FR-SCHEME-011, FR-VERIFY-006, FR-SOURCE-001, FR-SOURCE-002 |

**Main steps**

1. The Admin adds or opens a scheme.
2. The Admin enters information and links official sources.
3. Missing parts are identified.
4. The information is reviewed.
5. The scheme is released for guidance, if that step is approved.

**Alternative paths**

- Only one detail is changed and needs review again.
- A released scheme is withdrawn.

**Failure paths**

- Saving fails.
- Rajasthan applicability or a source is missing, so release is refused.

### 8.13 WF-13 — Admin source verification

| Field | Detail |
|---|---|
| Initiating event | Information is new, changed, due for review or disputed |
| Primary actor | Admin |
| Expected outcome | Every status follows from a recorded review. |
| Decision status | Confirmed Scope; interval and conflict procedure Proposed |
| Related requirements | FR-SOURCE-003 to FR-SOURCE-006, FR-VERIFY-001 to FR-VERIFY-005, FR-VERIFY-007 to FR-VERIFY-009, FR-SCHEME-005, FR-SCHEME-006, FR-SCHEME-008, FR-SCHEME-009 |

**Main steps**

1. The Admin opens the information with its source.
2. The Admin compares them.
3. The outcome, date and note are recorded.
4. The status is updated.

**Alternative paths**

- Sources conflict, so all references are kept and the conflict stays open.
- The information is marked outdated.

**Failure paths**

- The source is unavailable.
- The review is abandoned, and the status stays the same.

### 8.14 WF-14 — Admin review of assistance records

| Field | Detail |
|---|---|
| Initiating event | The Admin has signed in |
| Primary actor | Admin |
| Expected outcome | Records are reviewed without unnecessary exposure of citizen information. |
| Decision status | Confirmed Scope |
| Related requirements | FR-AUTH-001, FR-AUTH-005, FR-ADMIN-001, FR-ADMIN-003, FR-ADMIN-004, FR-ADMIN-006, FR-CASEADM-001 to FR-CASEADM-003, FR-RECORD-002, FR-RECORD-005 to FR-RECORD-007, FR-RECORD-009, FR-CASE-012 |

**Main steps**

1. The Admin opens the overview or searches.
2. The Admin opens a record or Case File.
3. The Admin corrects information or marks an open administrative point. The citizen is not called.

**Alternative paths**

- No record matches.

**Failure paths**

- The record cannot be retrieved.
- The person is not signed in, so access is refused.

### 8.15 WF-15 — Consent and refusal

| Field | Detail |
|---|---|
| Initiating event | Information is about to be collected for retention or follow-up |
| Primary actor | Citizen |
| Expected outcome | Information is retained only with clear agreement. |
| Decision status | Principle Confirmed Scope; mechanism Proposed; wording Unresolved |
| Related requirements | FR-CONSENT-001 to FR-CONSENT-008, FR-CONSENT-016 to FR-CONSENT-018, FR-CASE-014, FR-RECORD-008, FR-CALL-005 |

**Main steps**

1. The assistant gives the approved notice.
2. The assistant says that retention is optional.
3. The assistant asks a clear question.
4. The answer is recorded for each purpose.

**Alternative paths**

- The citizen asks for clarification.
- The citizen refuses and continues with basic information.
- The citizen withdraws consent later.

**Failure paths**

- The answer is unclear and is treated as refusal.
- The outcome cannot be recorded, so the information is not retained.

### 8.16 WF-16 — WhatsApp conversation and summary

| Field | Detail |
|---|---|
| Initiating event | WhatsApp is available, and the citizen writes to JANSAHAAYAK or guidance on a call is complete |
| Primary actor | Citizen |
| Expected outcome | The citizen has guidance in the conversation, the agreed written information or the Case File PDF, or knows what was not possible. |
| Decision status | Conversation Confirmed Scope; written information and PDF attachment Requires Validation |
| Related requirements | FR-WA-001 to FR-WA-013, FR-CASE-016, FR-NOTIFY-003, FR-NOTIFY-004 |

**Main steps: conversation**

1. The citizen writes to JANSAHAAYAK.
2. The assistant gives the disclosure and the approved notice.
3. The citizen explains the need and answers necessary questions.
4. The assistant explains relevant schemes, eligibility, documents and steps from approved information, and shares official portal links. Without a verified answer it states its limit and names the official source or channel.
5. With the citizen's agreement, the Case File is generated and sent as a PDF attachment (WF-35).

**Main steps: summary after a call**

1. The assistant offers a summary and says what it contains.
2. The citizen agrees and confirms the number.
3. The approved message is sent.
4. The delivery result is recorded where it is available.

**Alternative paths**

- The citizen declines.
- The citizen wants only links or the checklist.

**Failure paths**

- The message is not delivered.
- The citizen sends content that is not supported and is asked to write the question or call.
- The assistant cannot reply, and no answer is invented.

### 8.17 WF-17 — Registering a new source

| Field | Detail |
|---|---|
| Initiating event | The Admin finds an official source that is not registered |
| Primary actor | Admin |
| Expected outcome | The source is registered and can be used for collection. |
| Decision status | Proposed |
| Related requirements | FR-PIPE-001 to FR-PIPE-004, FR-PIPE-007 |

**Main steps**

1. The Admin enters the name, location, type and basis for official status.
2. Possible duplicates are shown.
3. A category and, where known, the authority are assigned.
4. The source is linked to schemes where known.
5. Retrieval permission is recorded or left unknown.

**Alternative paths**

- The source already exists, and the existing registration is used.
- No scheme is known yet.

**Failure paths**

- The basis for official status is missing, so saving is refused.
- The authority is not confirmed, so information supported only by it cannot be approved.

### 8.18 WF-18 — Collecting an official document

| Field | Detail |
|---|---|
| Initiating event | A registered source contains information to be collected |
| Primary actor | Admin |
| Expected outcome | An unchanged raw item with its origin is held, or the failure is recorded. |
| Decision status | Proposed; automated retrieval Requires Validation |
| Related requirements | FR-PIPE-005 to FR-PIPE-011, FR-PIPE-035 |

**Main steps**

1. The Admin uploads the document, or permitted retrieval runs.
2. Collection details are recorded.
3. The format is checked.
4. The document is compared with those already held.
5. A raw item is ready for processing.

**Alternative paths**

- The document is identical to one already held.
- It is a possible newer version.

**Failure paths**

- The source is unavailable.
- An access restriction stops collection.
- The format is unsupported or the upload is interrupted.

### 8.19 WF-19 — Extracting and structuring information

| Field | Detail |
|---|---|
| Initiating event | A supported raw item is ready |
| Primary actor | Admin |
| Expected outcome | A processed, unverified draft exists, or manual entry is offered. |
| Decision status | Proposed; extraction functions Require Validation |
| Related requirements | FR-PIPE-018 to FR-PIPE-024, FR-PIPE-026, FR-PIPE-027, FR-PIPE-036, FR-PIPE-038, FR-PIPE-039 |

**Main steps**

1. Text and tables are extracted.
2. Scheme facts are proposed with their supporting text.
3. Values are normalised, and the original wording is kept.
4. A structured draft is prepared with year and source information.

**Alternative paths**

- The document is scanned and needs text recognition.
- The Admin enters the information by hand.

**Failure paths**

- Extraction is partial or fails.
- No supporting text exists, so the part stays empty.

### 8.20 WF-20 — Validating a draft

| Field | Detail |
|---|---|
| Initiating event | A draft is created or changed |
| Primary actor | Admin |
| Expected outcome | Problems are visible, and nothing is marked verified automatically. |
| Decision status | Proposed |
| Related requirements | FR-PIPE-025, FR-PIPE-028 to FR-PIPE-034, FR-PIPE-037, FR-PIPE-065 |

**Main steps**

1. Completeness and values are checked.
2. Source references and links are checked.
3. Contradictions, conflicts and possible duplicates are identified.
4. The results are shown for review.

**Alternative paths**

- A possible duplicate is judged to be a different scheme.
- A part is recorded as not officially published.

**Failure paths**

- A check cannot be completed and is shown as such.
- A mandatory part is missing.

### 8.21 WF-21 — Reviewing and correcting a draft

| Field | Detail |
|---|---|
| Initiating event | A validated draft is waiting for review |
| Primary actor | Admin |
| Expected outcome | The draft is reviewed, or its open points are listed. |
| Decision status | Proposed |
| Related requirements | FR-PIPE-040 to FR-PIPE-046, FR-PIPE-066, FR-SCHEME-006, FR-VERIFY-001, FR-VERIFY-002 |

**Main steps**

1. The Admin opens the draft with its evidence.
2. Each value is compared with its source.
3. Wrong values are corrected, and missing ones are added with a source.
4. Outcomes and notes are recorded.

**Alternative paths**

- A value or the whole draft is rejected.
- Reprocessing is requested.
- A point stays unresolved.

**Failure paths**

- The evidence is not available.
- A value has no support and stays unsupported.

### 8.22 WF-22 — Approving and publishing a scheme

| Field | Detail |
|---|---|
| Initiating event | A reviewed draft is submitted for approval |
| Primary actor | Admin |
| Expected outcome | Only the approved version reaches citizens, with a person recorded as approver. |
| Decision status | Approval and publication Confirmed Scope as two separate steps (DEC-016, DEC-020); version history, comparison and restoration Confirmed Scope (DEC-019); other steps Proposed |
| Related requirements | FR-PIPE-047 to FR-PIPE-050, FR-PIPE-052 to FR-PIPE-054, FR-SCHEME-010 |

**Main steps**

1. The approval conditions are checked.
2. The Admin sees what will change.
3. The Admin approves the draft.
4. The approval and the new version are recorded.
5. The assistant uses the approved version once the scheme is released.

**Alternative paths**

- The draft is returned for correction or closed.

**Failure paths**

- A condition is not met, so approval is refused with every reason.
- The draft changed in the meantime.

### 8.23 WF-23 — Detecting a change and updating a scheme

| Field | Detail |
|---|---|
| Initiating event | A manual check or permitted monitoring finds a possible change |
| Primary actor | Admin |
| Expected outcome | The scheme is updated through approval, and no detected change is published directly. |
| Decision status | Proposed; automated detection Requires Validation |
| Related requirements | FR-PIPE-012 to FR-PIPE-017, FR-PIPE-036, FR-PIPE-051, FR-PIPE-055, FR-PIPE-067, FR-VERIFY-005, FR-SOURCE-009 |

**Main steps**

1. The change is recorded, and the affected schemes are listed.
2. Doubtful published details are qualified at once.
3. A separate update draft is prepared, validated and reviewed.
4. The versions are compared.
5. The update is approved.

**Alternative paths**

- The change is irrelevant and is closed with a reason.
- A notification affects only one year or period.

**Failure paths**

- The source cannot be checked, so the review remains due.
- A document has disappeared without explanation.

### 8.24 WF-24 — Handling conflicting information from the pipeline

| Field | Detail |
|---|---|
| Initiating event | New information disagrees with another official source |
| Primary actor | Admin |
| Expected outcome | No value is chosen silently. |
| Decision status | Proposed |
| Related requirements | FR-PIPE-030, FR-PIPE-037, FR-PIPE-046, FR-VERIFY-007, FR-VERIFY-008, FR-SCHEME-009, FR-ERROR-006 |

**Main steps**

1. The conflict is recorded with all references.
2. The affected detail is blocked from publication as verified.
3. The Admin examines the sources, their dates and their scope.
4. A resolution and its basis are recorded.

**Alternative paths**

- It is an update or concerns another year, and not a conflict.

**Failure paths**

- The conflict cannot be resolved, so it stays open and citizens are told about the uncertainty.

### 8.25 WF-25 — Rolling back an incorrect update

| Field | Detail |
|---|---|
| Initiating event | A published update is found to be wrong |
| Primary actor | Admin |
| Expected outcome | The incorrect information is out of use and the history is complete. |
| Decision status | Proposed |
| Related requirements | FR-PIPE-051, FR-PIPE-053 to FR-PIPE-057, FR-VERIFY-005, FR-SCHEME-017, FR-SCHEME-023 |

**Main steps**

1. The affected details are marked doubtful at once.
2. The versions are compared.
3. The Admin selects the earlier approved version and gives a reason.
4. The restoration is confirmed and recorded.

**Alternative paths**

- Only one detail is wrong, and a corrected draft is approved instead.

**Failure paths**

- The earlier version is outdated, so the affected details are restored as unconfirmed.

### 8.26 WF-26 — Handling a failed or interrupted job

| Field | Detail |
|---|---|
| Initiating event | A pipeline job fails or stops |
| Primary actor | Admin |
| Expected outcome | The job is recovered or closed without duplicates or changes to published information. |
| Decision status | Proposed |
| Related requirements | FR-PIPE-058 to FR-PIPE-064 |

**Main steps**

1. The failure, stage and reason are recorded.
2. The Admin sees the job in the pipeline view.
3. The job is retried from a safe stage.
4. The result continues through validation and review.

**Alternative paths**

- The information is entered by hand.
- The job is postponed or closed with a reason.

**Failure paths**

- The retry limit is reached.
- It is unclear whether an earlier attempt succeeded, so the job is stopped for manual handling.

### 8.27 WF-27 — Withdrawing consent

| Field | Detail |
|---|---|
| Initiating event | A citizen says they no longer agree to a purpose |
| Primary actor | Citizen |
| Expected outcome | The purpose has stopped, and the citizen knows what was removed, kept or is not confirmed. |
| Decision status | Proposed; effects on existing information Unresolved |
| Related requirements | FR-CONSENT-007, FR-CONSENT-017, FR-CONSENT-019 to FR-CONSENT-021, FR-RECORD-008, FR-ADMIN-009 |

**Main steps**

1. The assistant establishes which purpose is meant and explains the effect.
2. Identity is confirmed as far as the approved rule requires.
3. The withdrawal is recorded, and future optional use stops.
4. Existing records, Case Files and provider copies are handled under the approved rule.
5. The citizen is told the outcome.

**Alternative paths**

- The withdrawal concerns the current call only.
- Only one of several purposes is withdrawn.

**Failure paths**

- Identity cannot be confirmed.
- The withdrawal cannot be recorded.
- A provider does not confirm deletion.

### 8.28 WF-28 — Parent, guardian or other person calling about a minor

| Field | Detail |
|---|---|
| Initiating event | A caller asks for help for a minor |
| Primary actor | Citizen |
| Expected outcome | Useful guidance is given, and no information about the minor is retained without an approved basis. |
| Decision status | Proposed; rules for minors Unresolved |
| Related requirements | FR-NEED-006, FR-CONSENT-002, FR-CONSENT-009 to FR-CONSENT-015 |

**Main steps**

1. The assistant establishes whom the request is for.
2. General guidance is given using the minimum facts.
3. If a record or follow-up is wanted, the caller's relationship is asked.
4. The approved notice and consent rule for minors is applied.
5. The outcome is recorded, or the call continues without a record.

**Alternative paths**

- The caller wants only general guidance.
- The minor calls alone.
- The caller is neither parent nor guardian.

**Failure paths**

- No approved rule exists, so nothing about the minor is retained.
- The relationship is unclear or consent is refused.

### 8.29 WF-29 — Verifying a caller before Case File retrieval

| Field | Detail |
|---|---|
| Initiating event | A caller asks for information from an earlier record or Case File |
| Primary actor | Citizen |
| Expected outcome | Only the citizen, or a person with established authority, receives the information. |
| Decision status | Proposed; procedure Unresolved |
| Related requirements | FR-CASE-012, FR-RECORD-003, FR-RECORD-004, FR-RECORD-011 to FR-RECORD-015 |

**Main steps**

1. The caller gives a reference or other locating detail.
2. The assistant applies the approved verification.
3. Additional verification is applied for sensitive information.
4. Only the requested and permitted part is given.
5. The access is recorded.

**Alternative paths**

- The caller acts for another person and the approved rule for representatives is applied.
- The caller prefers a new journey.

**Failure paths**

- Verification fails, so nothing is disclosed or confirmed.
- No procedure has been approved, so records are not disclosed by phone.

### 8.30 WF-30 — Handling a citizen's data request

| Field | Detail |
|---|---|
| Initiating event | A citizen asks for access, correction or deletion |
| Primary actor | Citizen |
| Expected outcome | The request has an outcome, and no incorrect claim of deletion is made. |
| Decision status | Proposed; applicable rights Require Validation |
| Related requirements | FR-RECORD-007, FR-RECORD-008, FR-RECORD-019 to FR-RECORD-023, FR-ADMIN-009 |

**Main steps**

1. The request is recorded and confirmed.
2. Identity or authority is confirmed.
3. The Admin decides under the approved policy.
4. The action is carried out and recorded.
5. The citizen receives the outcome or an explanation.

**Alternative paths**

- The request is only partly fulfilled.
- The citizen asks for a further review.

**Failure paths**

- Identity cannot be confirmed.
- Information must be kept under an approved obligation.
- A provider copy is not confirmed as deleted.

### 8.31 WF-31 — Suspending, withdrawing and restoring a scheme

| Field | Detail |
|---|---|
| Initiating event | A scheme is suspended, between periods or discontinued, or its information is too doubtful |
| Primary actor | Admin |
| Expected outcome | Citizens receive the correct status, and the history is kept. |
| Decision status | Proposed |
| Related requirements | FR-SCHEME-012 to FR-SCHEME-016, FR-DISC-003, FR-DISC-011 |

**Main steps**

1. The Admin opens the scheme and selects the suitable status.
2. A reason and, where required, an official source are recorded.
3. The scheme leaves guidance at once.
4. When the reason ends, the information is reviewed.
5. The scheme is approved and restored.

**Alternative paths**

- The scheme is permanently withdrawn and not restored.
- Only one detail is doubtful, so only that detail is marked.

**Failure paths**

- Discontinuation has no official source, so only suspension is possible.
- Review is incomplete, so restoration is refused.

### 8.32 WF-32 — Handling a partly confirmed scheme

| Field | Detail |
|---|---|
| Initiating event | One detail of a published scheme becomes doubtful |
| Primary actor | Admin |
| Expected outcome | Reliable details stay available, and the doubtful one is named as such. |
| Decision status | Proposed |
| Related requirements | FR-SCHEME-016, FR-SOURCE-007, FR-SOURCE-008, FR-SOURCE-010, FR-DISC-008, FR-DISC-010, FR-DOC-006, FR-PIPE-051 |

**Main steps**

1. The detail is marked with its new status and a reason.
2. The assistant stops presenting it as confirmed.
3. Other confirmed details remain available.
4. The detail is reviewed, and a corrected version is approved.

**Alternative paths**

- Another official source supports the detail.

**Failure paths**

- The detail is essential, so the scheme is suspended.

### 8.33 WF-33 — Moving to a new application period or academic year

| Field | Detail |
|---|---|
| Initiating event | An application period ends, or information for a new academic year is published |
| Primary actor | Admin |
| Expected outcome | The current year has its own verified details, and the earlier year is preserved. |
| Decision status | Proposed |
| Related requirements | FR-SCHEME-014, FR-SCHEME-018 to FR-SCHEME-022, FR-APPLY-004, FR-APPLY-008, FR-PIPE-026, FR-PIPE-036 |

**Main steps**

1. The ended period is no longer offered as open, and the scheme is listed for review.
2. The new notification is linked and its effect is recorded.
3. Missing current-year details are identified.
4. The new details are reviewed and approved.
5. The new period becomes available.

**Alternative paths**

- The scheme accepts applications continuously.
- The new dates are not yet announced, so the scheme is inactive.

**Failure paths**

- Only last year's details exist, so current-year details are described as not confirmed.
- An extension is reported but not verified.

### 8.34 WF-34 — When the assistant cannot answer reliably

| Field | Detail |
|---|---|
| Initiating event | The assistant has no reliable answer, or the citizen asks for a person |
| Primary actor | Citizen |
| Expected outcome | The citizen knows the limit and has an official direction, or knows that none is recorded. |
| Decision status | Confirmed Scope |
| Related requirements | FR-CALL-006, FR-CALL-009, FR-CALL-012, FR-CALL-015, FR-VOICE-005, FR-VOICE-010, FR-ELIG-006, FR-DISC-006, FR-RECORD-002 |

**Main steps**

1. The assistant asks a clarifying question where this could help.
2. If no reliable answer is possible, the assistant says so and does not guess.
3. The assistant explains whether verified information is missing or under review.
4. The assistant names the recorded official source or channel.
5. The assistant offers to help with another question, and states the next steps.

**Alternative paths**

- The clarification makes a supported answer possible, and guidance continues.
- The citizen asks for a person, a callback or a transfer, and the assistant explains that none is available.

**Failure paths**

- No official channel is recorded, and the assistant says so.
- The citizen's replies stay unclear up to the approved limit.

### 8.35 WF-35 — Case File delivery

| Field | Detail |
|---|---|
| Initiating event | A Case File exists, and the citizen is offered or asks for it |
| Primary actor | Citizen |
| Expected outcome | The citizen has the Case File as a PDF, or knows that it was not delivered. |
| Decision status | Delivery routes Confirmed Scope; WhatsApp attachment Requires Validation; link design open |
| Related requirements | FR-CASE-001, FR-CASE-015, FR-CASE-016, FR-NOTIFY-003, FR-NOTIFY-005, FR-NOTIFY-006, FR-WA-008, FR-WA-013, FR-ERROR-009 |

**Main steps**

1. The assistant says what the Case File contains and how it will be delivered.
2. The citizen agrees and confirms the number.
3. The PDF is generated.
4. A WhatsApp user receives it as an attachment. A voice-only citizen receives an SMS with a secure, time-limited link.
5. The delivery status is recorded where it is available.

**Alternative paths**

- The citizen declines, and nothing is sent.
- The citizen cannot open a link and hears the key points again.

**Failure paths**

- The PDF cannot be generated, so nothing is sent.
- The message is not delivered or its status is unknown, and it is not reported as delivered.
- The link has expired or is invalid, and no content is shown.

---

## 9. Functional Priorities

### 9.1 How priorities are assigned

| Priority | Rule used |
|---|---|
| Must Have | Confirmed Scope only, and the first release could not give safe, honest or usable assistance without it. |
| Should Have | Either confirmed but not essential, or important but not yet approved, validated or decided. |
| Could Have | Optional functions that the core service can work without, mostly dependent on an unapproved or unvalidated channel or capability. |
| Out of Scope | Excluded from the first release. Listed in Section 12 and given no requirement ID. |

Some Should Have requirements carry the note "recommended as Must Have once approved or validated". They are important for safety or basic use, but cannot be called committed while their decision is open. The project owner decides whether to raise them.

### 9.2 Number of requirements by priority and status

| Priority | Confirmed Scope | Proposed | Requires Validation | Unresolved | Total |
|---|---|---|---|---|---|
| Must Have | 117 | 0 | 0 | 0 | 117 |
| Should Have, recommended as Must Have later | 0 | 94 | 5 | 12 | 111 |
| Should Have | 9 | 32 | 8 | 2 | 51 |
| Could Have | 0 | 1 | 15 | 0 | 16 |
| **Total** | 126 | 127 | 28 | 14 | 295 |

The table counts the 295 active requirements. 17 further requirements are withdrawn (DEC-001), so 312 IDs have been issued in total.

### 9.3 Requirements by priority

| Priority | Requirements |
|---|---|
| Must Have | FR-CALL-001, FR-CALL-003, FR-CALL-006, FR-CALL-011 to FR-CALL-013, FR-CALL-015, FR-VOICE-001 to FR-VOICE-005, FR-VOICE-010, FR-VOICE-011, FR-LANG-001, FR-LANG-002, FR-LANG-005, FR-LANG-007, FR-LANG-009 to FR-LANG-011, FR-NEED-001 to FR-NEED-005, FR-DISC-001 to FR-DISC-006, FR-DISC-008 to FR-DISC-010, FR-ELIG-001 to FR-ELIG-008, FR-BENEFIT-001 to FR-BENEFIT-005, FR-DOC-001, FR-DOC-003, FR-DOC-006, FR-DOC-007, FR-APPLY-001 to FR-APPLY-007, FR-SOURCE-001 to FR-SOURCE-005, FR-VERIFY-001 to FR-VERIFY-003, FR-VERIFY-007, FR-VERIFY-009, FR-CASE-001, FR-CASE-002, FR-CASE-010, FR-CASE-012, FR-CASE-015, FR-RECORD-001, FR-RECORD-002, FR-RECORD-006, FR-RECORD-009, FR-RECORD-010, FR-WA-011, FR-WA-012, FR-AUTH-001, FR-AUTH-005, FR-AUTH-006, FR-ADMIN-001 to FR-ADMIN-004, FR-ADMIN-008, FR-SCHEME-001 to FR-SCHEME-005, FR-SCHEME-007 to FR-SCHEME-010, FR-CASEADM-002, FR-CASEADM-003, FR-CONSENT-002, FR-CONSENT-004, FR-CONSENT-008, FR-ERROR-004, FR-ERROR-006, FR-ERROR-010, FR-PIPE-025, FR-PIPE-042, FR-PIPE-047, FR-PIPE-049, FR-PIPE-050, FR-PIPE-052 to FR-PIPE-057 |
| Should Have, recommended as Must Have later | FR-CALL-002, FR-CALL-004, FR-CALL-005, FR-CALL-007, FR-CALL-009, FR-VOICE-006, FR-LANG-003, FR-LANG-004, FR-NEED-006, FR-DISC-011, FR-DOC-004, FR-APPLY-008, FR-SOURCE-006 to FR-SOURCE-008, FR-SOURCE-010, FR-VERIFY-004 to FR-VERIFY-006, FR-VERIFY-008, FR-CASE-003, FR-CASE-004, FR-CASE-006, FR-CASE-007, FR-CASE-014, FR-RECORD-004, FR-RECORD-008, FR-RECORD-012 to FR-RECORD-021, FR-RECORD-023, FR-WA-007, FR-WA-010, FR-AUTH-002 to FR-AUTH-004, FR-ADMIN-006, FR-ADMIN-009, FR-SCHEME-012, FR-SCHEME-013, FR-SCHEME-015 to FR-SCHEME-023, FR-CONSENT-001, FR-CONSENT-003, FR-CONSENT-005 to FR-CONSENT-007, FR-CONSENT-009 to FR-CONSENT-012, FR-CONSENT-014, FR-CONSENT-016 to FR-CONSENT-021, FR-ERROR-001, FR-ERROR-008, FR-PIPE-001, FR-PIPE-003, FR-PIPE-005, FR-PIPE-007 to FR-PIPE-011, FR-PIPE-013, FR-PIPE-016, FR-PIPE-017, FR-PIPE-020, FR-PIPE-022 to FR-PIPE-024, FR-PIPE-026, FR-PIPE-028, FR-PIPE-029, FR-PIPE-032, FR-PIPE-034, FR-PIPE-036 to FR-PIPE-038, FR-PIPE-040, FR-PIPE-041, FR-PIPE-043, FR-PIPE-044, FR-PIPE-046, FR-PIPE-048, FR-PIPE-051, FR-PIPE-058 to FR-PIPE-060, FR-PIPE-062 to FR-PIPE-064, FR-PIPE-066 |
| Should Have | FR-CALL-008, FR-CALL-010, FR-CALL-014, FR-VOICE-007 to FR-VOICE-009, FR-LANG-008, FR-DISC-007, FR-DOC-002, FR-DOC-005, FR-SOURCE-009, FR-CASE-005, FR-CASE-008, FR-CASE-011, FR-CASE-013, FR-CASE-016, FR-RECORD-005, FR-RECORD-007, FR-RECORD-011, FR-RECORD-022, FR-WA-013, FR-ADMIN-007, FR-SCHEME-006, FR-SCHEME-011, FR-SCHEME-014, FR-CASEADM-001, FR-CONSENT-013, FR-CONSENT-015, FR-NOTIFY-003, FR-NOTIFY-005, FR-NOTIFY-006, FR-ERROR-002, FR-ERROR-003, FR-ERROR-005, FR-ERROR-007, FR-ERROR-009, FR-PIPE-002, FR-PIPE-004, FR-PIPE-012, FR-PIPE-018, FR-PIPE-019, FR-PIPE-027, FR-PIPE-030, FR-PIPE-031, FR-PIPE-033, FR-PIPE-035, FR-PIPE-039, FR-PIPE-045, FR-PIPE-061, FR-PIPE-065, FR-PIPE-067 |
| Could Have | FR-LANG-006, FR-RECORD-003, FR-WA-001 to FR-WA-006, FR-WA-008, FR-WA-009, FR-NOTIFY-004, FR-PIPE-006, FR-PIPE-014, FR-PIPE-015, FR-PIPE-021, FR-PIPE-068 |
| Withdrawn | FR-CASE-009, FR-HUMAN-001 to FR-HUMAN-010, FR-ADMIN-005, FR-CASEADM-004 to FR-CASEADM-006, FR-NOTIFY-001, FR-NOTIFY-002 |

### 9.4 Proposed clarifications requiring approval

These 31 requirements go beyond the vision's direct wording. None is committed until approved (OQ-023).

| Requirement | Title | Recommendation |
|---|---|---|
| FR-CALL-002 | Handle a call that cannot be served | Should Have (recommended as Must Have once approved or validated) |
| FR-CALL-004 | State independence from government | Should Have (recommended as Must Have once approved or validated) |
| FR-CALL-007 | Handle silence | Should Have (recommended as Must Have once approved or validated) |
| FR-CALL-008 | Handle citizen interruptions | Should Have |
| FR-CALL-009 | Handle repeated unclear responses | Should Have (recommended as Must Have once approved or validated) |
| FR-CALL-010 | Handle a dropped call | Should Have |
| FR-VOICE-006 | Confirm important information | Should Have (recommended as Must Have once approved or validated) |
| FR-VOICE-007 | Avoid unnecessary repeated questions | Should Have |
| FR-VOICE-008 | Explain what happens next during the journey | Should Have |
| FR-VOICE-009 | Repeat or simplify an explanation on request | Should Have |
| FR-NEED-006 | Establish whom the request is for | Should Have (recommended as Must Have once approved or validated) |
| FR-DISC-007 | Present several relevant schemes manageably | Should Have |
| FR-DOC-004 | Identify documents the citizen does not yet have | Should Have (recommended as Must Have once approved or validated) |
| FR-SOURCE-006 | Handle missing or unavailable source documents | Should Have (recommended as Must Have once approved or validated) |
| FR-VERIFY-006 | Keep a history of changed information | Should Have (recommended as Must Have once approved or validated) |
| FR-CASE-013 | Identify incomplete Case Files | Should Have |
| FR-AUTH-002 | Handle failed sign-in | Should Have (recommended as Must Have once approved or validated) |
| FR-AUTH-003 | Sign out | Should Have (recommended as Must Have once approved or validated) |
| FR-AUTH-004 | End an inactive session | Should Have (recommended as Must Have once approved or validated) |
| FR-ADMIN-006 | Identify pending actions | Should Have (recommended as Must Have once approved or validated) |
| FR-ADMIN-007 | Identify records requiring attention | Should Have |
| FR-SCHEME-006 | Record review notes | Should Have |
| FR-SCHEME-011 | Find a scheme | Should Have |
| FR-CONSENT-007 | Handle withdrawal of consent | Should Have (recommended as Must Have once approved or validated) |
| FR-ERROR-001 | Inform users of an unavailable service | Should Have (recommended as Must Have once approved or validated) |
| FR-ERROR-002 | Handle a communication failure during a call | Should Have |
| FR-ERROR-003 | Handle failure to produce speech | Should Have |
| FR-ERROR-005 | Handle an unavailable official channel | Should Have |
| FR-ERROR-007 | Handle an incomplete or abandoned journey | Should Have |
| FR-ERROR-008 | Handle failed record creation or retrieval | Should Have (recommended as Must Have once approved or validated) |
| FR-ERROR-009 | Handle failed message delivery | Should Have |

### 9.5 Proposed implementation stages

This is a suggested order and needs approval (OQ-049). It does not change the V1 scope, a priority or a status. A stage includes the stages before it. Placing a Proposed or Unresolved requirement in a stage does not approve it.

| Stage | Purpose and limits | Number | Requirements |
|---|---|---|---|
| 1. Working prototype | Shows the core voice guidance on a small, manually prepared and approved catalogue. Uses test callers and test data only. | 111 | FR-CALL-001 to FR-CALL-004, FR-CALL-006, FR-CALL-009, FR-CALL-011 to FR-CALL-013, FR-CALL-015, FR-VOICE-001 to FR-VOICE-006, FR-VOICE-010, FR-VOICE-011, FR-LANG-001, FR-LANG-002, FR-LANG-005, FR-LANG-010, FR-LANG-011, FR-NEED-001 to FR-NEED-005, FR-DISC-001 to FR-DISC-006, FR-DISC-008 to FR-DISC-010, FR-ELIG-001 to FR-ELIG-008, FR-BENEFIT-001 to FR-BENEFIT-005, FR-DOC-001, FR-DOC-003, FR-DOC-006, FR-DOC-007, FR-APPLY-001 to FR-APPLY-008, FR-SOURCE-001 to FR-SOURCE-006, FR-VERIFY-001 to FR-VERIFY-003, FR-VERIFY-007, FR-VERIFY-009, FR-RECORD-010, FR-RECORD-016, FR-AUTH-001 to FR-AUTH-003, FR-AUTH-005, FR-AUTH-006, FR-SCHEME-001 to FR-SCHEME-005, FR-SCHEME-007, FR-SCHEME-008, FR-SCHEME-010, FR-SCHEME-016, FR-SCHEME-018, FR-SCHEME-019, FR-SCHEME-021, FR-CONSENT-008, FR-ERROR-004, FR-ERROR-006, FR-ERROR-010, FR-PIPE-001, FR-PIPE-005, FR-PIPE-009, FR-PIPE-023 to FR-PIPE-025, FR-PIPE-028, FR-PIPE-038, FR-PIPE-041 to FR-PIPE-043, FR-PIPE-047, FR-PIPE-049, FR-PIPE-050, FR-PIPE-052 |
| 2. Controlled public pilot | Adds records, consent, privacy controls and full catalogue controls. May start only after legal and privacy review. | 122 | FR-CALL-005, FR-CALL-007, FR-CALL-010, FR-CALL-014, FR-LANG-007, FR-LANG-009, FR-NEED-006, FR-DISC-011, FR-DOC-004, FR-SOURCE-007, FR-SOURCE-008, FR-SOURCE-010, FR-VERIFY-004 to FR-VERIFY-006, FR-VERIFY-008, FR-CASE-001 to FR-CASE-004, FR-CASE-006, FR-CASE-007, FR-CASE-010, FR-CASE-012 to FR-CASE-015, FR-RECORD-001, FR-RECORD-002, FR-RECORD-004, FR-RECORD-006 to FR-RECORD-009, FR-RECORD-012, FR-RECORD-014, FR-RECORD-015, FR-RECORD-017 to FR-RECORD-023, FR-AUTH-004, FR-ADMIN-001 to FR-ADMIN-004, FR-ADMIN-006 to FR-ADMIN-009, FR-SCHEME-009, FR-SCHEME-012 to FR-SCHEME-015, FR-SCHEME-017, FR-SCHEME-020, FR-SCHEME-022, FR-SCHEME-023, FR-CASEADM-001 to FR-CASEADM-003, FR-CONSENT-001 to FR-CONSENT-007, FR-CONSENT-009 to FR-CONSENT-021, FR-ERROR-001 to FR-ERROR-003, FR-ERROR-005, FR-ERROR-007, FR-ERROR-008, FR-PIPE-003, FR-PIPE-007, FR-PIPE-008, FR-PIPE-010, FR-PIPE-011, FR-PIPE-013, FR-PIPE-016, FR-PIPE-017, FR-PIPE-026, FR-PIPE-029, FR-PIPE-032, FR-PIPE-034, FR-PIPE-036, FR-PIPE-037, FR-PIPE-040, FR-PIPE-044, FR-PIPE-046, FR-PIPE-048, FR-PIPE-051, FR-PIPE-053, FR-PIPE-054, FR-PIPE-056 to FR-PIPE-064, FR-PIPE-066 |
| 3. Complete V1 | Completes the approved first-release scope, including Rajasthani to the validated extent. | 53 | FR-CALL-008, FR-VOICE-007 to FR-VOICE-009, FR-LANG-003, FR-LANG-004, FR-LANG-008, FR-DISC-007, FR-DOC-002, FR-DOC-005, FR-SOURCE-009, FR-CASE-005, FR-CASE-008, FR-CASE-011, FR-CASE-016, FR-RECORD-005, FR-WA-001 to FR-WA-013, FR-SCHEME-006, FR-SCHEME-011, FR-NOTIFY-003 to FR-NOTIFY-006, FR-ERROR-009, FR-PIPE-002, FR-PIPE-004, FR-PIPE-012, FR-PIPE-018 to FR-PIPE-020, FR-PIPE-022, FR-PIPE-027, FR-PIPE-030, FR-PIPE-031, FR-PIPE-033, FR-PIPE-035, FR-PIPE-039, FR-PIPE-045, FR-PIPE-055, FR-PIPE-065, FR-PIPE-067 |
| 4. Optional or deferrable | Depends on caller recognition or unvalidated automation. Not needed by the core service. | 9 | FR-LANG-006, FR-RECORD-003, FR-RECORD-011, FR-RECORD-013, FR-PIPE-006, FR-PIPE-014, FR-PIPE-015, FR-PIPE-021, FR-PIPE-068 |

WhatsApp is a primary V1 channel (DEC-007), and Case File delivery is confirmed (DEC-014, DEC-015). Both are listed in stage 3, because provider access is not validated. The phone service may start before WhatsApp is ready (DEC-005), but V1 is complete only with both channels. AI-assisted collection is decided (DEC-009); its automated functions stay in stages 3 and 4 until sources, permission and quality are validated.

Before stage 2, every question marked as blocking a public pilot in Section 13 must be resolved. If a feature in stage 3 or 4 is started earlier, the controls connected with it move with it: for example, consent and information limits for WhatsApp messages, or additional verification for earlier records.

### 9.6 Proposed priority changes

The Must Have list was reviewed. Only the change to FR-ADMIN-008 has been applied, by DEC-019. Each other change needs approval (OQ-049). No control for security, privacy, consent, source verification or approval is proposed for a lower priority.

| Requirement | Title | Current priority | Proposed priority | Reason |
|---|---|---|---|---|
| FR-ADMIN-003 | View assistance records from the dashboard | Must Have | Should Have | The same records can be reached through FR-CASEADM-001 and FR-CASEADM-002. |
| FR-ADMIN-004 | View Case Files from the dashboard | Must Have | Should Have | The same Case Files can be reached through FR-CASEADM-001 and FR-CASEADM-003. |
| FR-CASE-010 | Update an existing Case File | Must Have | Should Have | Updates from a later call depend on caller recognition, which is not approved. |
| FR-ADMIN-008 | View the history of administrative activity | Should Have | Must Have (applied by DEC-019) | Administrative activity must be reviewable before real citizens' data is handled. |
| FR-RECORD-007 | Correct an assistance record | Should Have | Must Have | Inaccurate personal information must be correctable before a public pilot. |
| FR-CALL-010 | Handle a dropped call | Should Have | Should Have, recommended as Must Have once approved | A dropped call must not bypass consent. |
| FR-ERROR-005 | Handle an unavailable official channel | Should Have | Should Have, recommended as Must Have once approved | Citizens must not be sent to a channel known to be unavailable. |

---

## 10. Requirements Traceability Matrix

"PC" marks a proposed clarification and "ON" an operational need. For both, the vision sections are related context and not direct support.

### 10.1 Requirements to vision

| Requirement | Title | Functional area | Vision sections | Business rules | Decision status | Priority |
|---|---|---|---|---|---|---|
| FR-CALL-001 | Receive an incoming citizen call | Citizen Phone Call Handling | 13.1, 14.1 | BR-001 | Confirmed Scope | Must Have |
| FR-CALL-002 | Handle a call that cannot be served | Citizen Phone Call Handling | 13.1, 17.4 (PC) | BR-050 | Proposed | Should Have |
| FR-CALL-003 | Welcome the citizen | Citizen Phone Call Handling | 13.1 | BR-009 | Confirmed Scope | Must Have |
| FR-CALL-004 | State independence from government | Citizen Phone Call Handling | 20.5, 24, 13.1 (PC) | BR-009 | Proposed | Should Have |
| FR-CALL-005 | Give information notices before collection | Citizen Phone Call Handling | 13.1, 19.2 | BR-011, BR-012 | Proposed | Should Have |
| FR-CALL-006 | End a call with clear next steps | Citizen Phone Call Handling | 13.1 | BR-010 | Confirmed Scope | Must Have |
| FR-CALL-007 | Handle silence | Citizen Phone Call Handling | 13.1 (PC) | — | Proposed | Should Have |
| FR-CALL-008 | Handle citizen interruptions | Citizen Phone Call Handling | 13.1, 12.2 (PC) | — | Requires Validation | Should Have |
| FR-CALL-009 | Handle repeated unclear responses | Citizen Phone Call Handling | 17.2, 13.1 (PC) | BR-050 | Proposed | Should Have |
| FR-CALL-010 | Handle a dropped call | Citizen Phone Call Handling | 13.1, 19.3 (PC) | BR-011 | Proposed | Should Have |
| FR-CALL-011 | Respond to unsupported requests during a call | Citizen Phone Call Handling | 14.1, 15.1, 23 | BR-001, BR-002, BR-016 | Confirmed Scope | Must Have |
| FR-CALL-012 | Stop safely when assistance cannot continue | Citizen Phone Call Handling | 17.2, 20.1 | BR-010, BR-050 | Confirmed Scope | Must Have |
| FR-CALL-013 | Disclose the automated assistant and outside processing | Citizen Phone Call Handling | 19.2, 13.1, 20.1 | BR-020, BR-051 | Confirmed Scope | Must Have |
| FR-CALL-014 | Disclose calling charges accurately | Citizen Phone Call Handling | 13.4 | BR-021 | Proposed | Should Have |
| FR-CALL-015 | Respond to a request to speak to a person | Citizen Phone Call Handling | 17.1, 17.2 | BR-010, BR-050 | Confirmed Scope | Must Have |
| FR-VOICE-001 | Hold a spoken conversation | Voice Conversation Management | 13.1, 12.3, 8.2 | — | Confirmed Scope | Must Have |
| FR-VOICE-002 | Capture the citizen's stated need | Voice Conversation Management | 13.1 | BR-012 | Confirmed Scope | Must Have |
| FR-VOICE-003 | Ask relevant follow-up questions | Voice Conversation Management | 13.1, 7.3 | BR-012 | Confirmed Scope | Must Have |
| FR-VOICE-004 | Maintain context within a journey | Voice Conversation Management | 13.1, 7.7 | — | Confirmed Scope | Must Have |
| FR-VOICE-005 | Clarify ambiguous or contradictory answers | Voice Conversation Management | 17.2, 20.1 | — | Confirmed Scope | Must Have |
| FR-VOICE-006 | Confirm important information | Voice Conversation Management | 20.1, 7.3 (PC) | BR-012 | Proposed | Should Have |
| FR-VOICE-007 | Avoid unnecessary repeated questions | Voice Conversation Management | 13.1 (PC) | BR-012 | Proposed | Should Have |
| FR-VOICE-008 | Explain what happens next during the journey | Voice Conversation Management | 13.1, 23 (PC) | — | Proposed | Should Have |
| FR-VOICE-009 | Repeat or simplify an explanation on request | Voice Conversation Management | 12.3, 23 (PC) | — | Proposed | Should Have |
| FR-VOICE-010 | Handle speech recognition failure | Voice Conversation Management | 12.2, 17.2 | — | Confirmed Scope | Must Have |
| FR-VOICE-011 | Handle recognised but not understood statements | Voice Conversation Management | 17.2, 20.1 | — | Confirmed Scope | Must Have |
| FR-LANG-001 | Support Hindi conversations | Language Selection and Handling | 12.1, 14.1 | BR-015 | Confirmed Scope | Must Have |
| FR-LANG-002 | Support English conversations | Language Selection and Handling | 12.1, 14.1 | BR-015 | Confirmed Scope | Must Have |
| FR-LANG-003 | Support Rajasthani conversations to the validated extent | Language Selection and Handling | 12.1, 12.2, 14.1 | BR-015 | Requires Validation | Should Have |
| FR-LANG-004 | Evaluate Rajasthani varieties individually | Language Selection and Handling | 12.2 | BR-015 | Requires Validation | Should Have |
| FR-LANG-005 | Let the citizen choose a language | Language Selection and Handling | 12.3, 13.1 | BR-015 | Confirmed Scope | Must Have |
| FR-LANG-006 | Identify the spoken language | Language Selection and Handling | 12.3 | BR-015 | Requires Validation | Could Have |
| FR-LANG-007 | Switch language during a conversation | Language Selection and Handling | 12.3 | BR-015 | Confirmed Scope | Must Have |
| FR-LANG-008 | Handle mixed-language speech | Language Selection and Handling | 12.2 | BR-015 | Requires Validation | Should Have |
| FR-LANG-009 | Explain official terms in simple language | Language Selection and Handling | 12.3, 7.4 | BR-020 | Confirmed Scope | Must Have |
| FR-LANG-010 | Handle unsupported languages and varieties | Language Selection and Handling | 12.2, 23 | BR-015 | Confirmed Scope | Must Have |
| FR-LANG-011 | Preserve meaning across languages | Language Selection and Handling | 12.3, 12.2 | BR-004, BR-015 | Confirmed Scope | Must Have |
| FR-NEED-001 | Identify the purpose of the request | Citizen Requirement Understanding | 13.1 | — | Confirmed Scope | Must Have |
| FR-NEED-002 | Identify whether the request is about education or scholarships | Citizen Requirement Understanding | 13.1, 14.2 | BR-002 | Confirmed Scope | Must Have |
| FR-NEED-003 | Collect contextual information needed for guidance | Citizen Requirement Understanding | 13.1, 7.7 | BR-012, BR-052 | Confirmed Scope | Must Have |
| FR-NEED-004 | Handle incomplete information | Citizen Requirement Understanding | 7.3, 17.2, 20.1 | BR-010, BR-012 | Confirmed Scope | Must Have |
| FR-NEED-005 | Identify out-of-scope requests | Citizen Requirement Understanding | 14.1, 15.1, 11.3 | BR-001, BR-002, BR-016 | Confirmed Scope | Must Have |
| FR-NEED-006 | Establish whom the request is for | Citizen Requirement Understanding | 16.1, 7.2 (PC) | BR-012, BR-042 | Proposed | Should Have |
| FR-DISC-001 | Identify potentially relevant schemes | Scheme Discovery | 13.1, 7.2, 14.2 | BR-003, BR-004, BR-006 | Confirmed Scope | Must Have |
| FR-DISC-002 | Apply geographical applicability | Scheme Discovery | 11.1, 11.2 | BR-001, BR-003 | Confirmed Scope | Must Have |
| FR-DISC-003 | Consider scheme availability status | Scheme Discovery | 11.2, 20.1, 20.4 | BR-006, BR-022, BR-034, BR-047 | Confirmed Scope | Must Have |
| FR-DISC-004 | Distinguish State and Central schemes | Scheme Discovery | 11.1, 11.2 | BR-003 | Confirmed Scope | Must Have |
| FR-DISC-005 | Explain why a scheme may be relevant | Scheme Discovery | 7.2, 7.7 | BR-005, BR-010 | Confirmed Scope | Must Have |
| FR-DISC-006 | Handle no relevant scheme found | Scheme Discovery | 20.1, 23 | BR-010 | Confirmed Scope | Must Have |
| FR-DISC-007 | Present several relevant schemes manageably | Scheme Discovery | 13.1, 23 (PC) | — | Proposed | Should Have |
| FR-DISC-008 | Handle incomplete or outdated scheme information in discovery | Scheme Discovery | 20.1, 14.3 | BR-006, BR-022, BR-048 | Confirmed Scope | Must Have |
| FR-DISC-009 | Direct the citizen to the official source | Scheme Discovery | 13.1, 20.1 | BR-004 | Confirmed Scope | Must Have |
| FR-DISC-010 | Explain a scheme with partly confirmed information | Scheme Discovery | 20.1, 23, 26.2 | BR-006, BR-048 | Confirmed Scope | Must Have |
| FR-DISC-011 | Respond to a question about a suspended, inactive or withdrawn scheme | Scheme Discovery | 11.2, 20.1 (ON) | BR-006, BR-047 | Proposed | Should Have |
| FR-ELIG-001 | Collect information needed to explain eligibility | Eligibility Guidance | 13.1, 7.3 | BR-012 | Confirmed Scope | Must Have |
| FR-ELIG-002 | Compare stated facts with documented criteria | Eligibility Guidance | 7.3, 18.2 | BR-005 | Confirmed Scope | Must Have |
| FR-ELIG-003 | Explain conditions that appear satisfied | Eligibility Guidance | 7.3 | BR-005, BR-010 | Confirmed Scope | Must Have |
| FR-ELIG-004 | Explain conditions that do not appear satisfied | Eligibility Guidance | 7.3 | BR-005 | Confirmed Scope | Must Have |
| FR-ELIG-005 | Identify missing eligibility information | Eligibility Guidance | 7.3, 18.2 | BR-005 | Confirmed Scope | Must Have |
| FR-ELIG-006 | Handle ambiguous or unrecorded criteria | Eligibility Guidance | 17.2, 20.1 | BR-005, BR-007 | Confirmed Scope | Must Have |
| FR-ELIG-007 | Explain exceptions only when officially supported | Eligibility Guidance | 7.3, 20.1 | BR-004, BR-005 | Confirmed Scope | Must Have |
| FR-ELIG-008 | State the limits of eligibility guidance | Eligibility Guidance | 7.3, 20.1, 24 | BR-005, BR-010 | Confirmed Scope | Must Have |
| FR-BENEFIT-001 | Explain documented benefits | Benefits Information | 13.1, 14.2 | BR-004, BR-020 | Confirmed Scope | Must Have |
| FR-BENEFIT-002 | State benefit amounts only with an official source | Benefits Information | 20.1 | BR-004 | Confirmed Scope | Must Have |
| FR-BENEFIT-003 | Explain conditional benefits | Benefits Information | 14.2, 20.1 | BR-004, BR-005 | Confirmed Scope | Must Have |
| FR-BENEFIT-004 | Say when benefit details are unavailable or unclear | Benefits Information | 20.1, 23 | BR-006 | Confirmed Scope | Must Have |
| FR-BENEFIT-005 | Distinguish current from outdated benefit information | Benefits Information | 20.1, 20.4 | BR-022, BR-033 | Confirmed Scope | Must Have |
| FR-DOC-001 | Identify the documents a scheme requires | Required Document Guidance | 13.1, 14.2 | BR-004 | Confirmed Scope | Must Have |
| FR-DOC-002 | Explain why a document is required | Required Document Guidance | 7.5, 12.3 | BR-004 | Confirmed Scope | Should Have |
| FR-DOC-003 | Explain document conditions | Required Document Guidance | 8.1, 7.5 | BR-004 | Confirmed Scope | Must Have |
| FR-DOC-004 | Identify documents the citizen does not yet have | Required Document Guidance | 18.2, 18.1 (PC) | BR-012, BR-013 | Proposed | Should Have |
| FR-DOC-005 | Present a preparation checklist | Required Document Guidance | 18.2, 21.1 | BR-013 | Confirmed Scope | Should Have |
| FR-DOC-006 | Explain uncertain document requirements | Required Document Guidance | 20.1 | BR-006, BR-007, BR-048 | Confirmed Scope | Must Have |
| FR-DOC-007 | Avoid implying document verification | Required Document Guidance | 24, 18.4 | BR-010, BR-013 | Confirmed Scope | Must Have |
| FR-APPLY-001 | Explain application steps in order | Application Procedure Guidance | 13.1, 7.5 | BR-004, BR-008 | Confirmed Scope | Must Have |
| FR-APPLY-002 | Explain where to apply | Application Procedure Guidance | 7.5, 8.1 | BR-004, BR-008 | Confirmed Scope | Must Have |
| FR-APPLY-003 | Identify the responsible authority | Application Procedure Guidance | 11.2, 20.1 | BR-004 | Confirmed Scope | Must Have |
| FR-APPLY-004 | Explain verified deadlines | Application Procedure Guidance | 7.5, 20.4 | BR-006, BR-022, BR-033, BR-034 | Confirmed Scope | Must Have |
| FR-APPLY-005 | Explain institutional and verification steps | Application Procedure Guidance | 7.5 | BR-004 | Confirmed Scope | Must Have |
| FR-APPLY-006 | Handle changed or unavailable procedures | Application Procedure Guidance | 20.1, 20.4 | BR-006, BR-022 | Confirmed Scope | Must Have |
| FR-APPLY-007 | Decline to submit applications | Application Procedure Guidance | 14.1, 24, 20.1 | BR-008 | Confirmed Scope | Must Have |
| FR-APPLY-008 | Explain the state of the application period | Application Procedure Guidance | 11.2, 20.1, 20.4 (ON) | BR-022, BR-034 | Proposed | Should Have |
| FR-SOURCE-001 | Record identifiable official sources | Official Source Management | 20.1, 13.2 | BR-004 | Confirmed Scope | Must Have |
| FR-SOURCE-002 | Associate each detail with its supporting source | Official Source Management | 20.1, 7.1 | BR-004 | Confirmed Scope | Must Have |
| FR-SOURCE-003 | Record publication and update dates | Official Source Management | 20.1 | BR-022 | Confirmed Scope | Must Have |
| FR-SOURCE-004 | Show the verification status of information | Official Source Management | 20.1 | BR-006, BR-007 | Confirmed Scope | Must Have |
| FR-SOURCE-005 | Trace guidance back to its sources | Official Source Management | 20.1, 8.2, 22.2 | BR-004, BR-020 | Confirmed Scope | Must Have |
| FR-SOURCE-006 | Handle missing or unavailable source documents | Official Source Management | 20.1, 14.3 (PC) | BR-004, BR-006, BR-037 | Proposed | Should Have |
| FR-SOURCE-007 | Record the status of a source | Official Source Management | 20.1, 20.4 (ON) | BR-037 | Proposed | Should Have |
| FR-SOURCE-008 | Update a moved source or broken link | Official Source Management | 20.1, 13.2 (ON) | BR-004, BR-025, BR-039 | Proposed | Should Have |
| FR-SOURCE-009 | Pause automated collection after a source changes its structure | Official Source Management | 20.1, 20.4 (ON) | BR-026, BR-037 | Requires Validation | Should Have |
| FR-SOURCE-010 | Record a source as insufficient evidence | Official Source Management | 20.1, 14.3 (ON) | BR-004, BR-032 | Proposed | Should Have |
| FR-VERIFY-001 | Review scheme information against its source | Scheme Information Verification | 13.2, 20.1 | BR-004, BR-006, BR-019, BR-023 | Confirmed Scope | Must Have |
| FR-VERIFY-002 | Record a verification outcome | Scheme Information Verification | 20.1, 13.2 | BR-006 | Confirmed Scope | Must Have |
| FR-VERIFY-003 | Record review dates | Scheme Information Verification | 20.1, 14.4 | BR-022 | Confirmed Scope | Must Have |
| FR-VERIFY-004 | Flag information due for scheduled reverification | Scheme Information Verification | 20.4, 26.1 | BR-022, BR-037 | Proposed | Should Have |
| FR-VERIFY-005 | Trigger review after a reported change | Scheme Information Verification | 20.4 | BR-022 | Proposed | Should Have |
| FR-VERIFY-006 | Keep a history of changed information | Scheme Information Verification | 20.1, 20.4 (PC) | BR-020 | Proposed | Should Have |
| FR-VERIFY-007 | Record conflicting official sources | Scheme Information Verification | 20.1, 20.3 | BR-007, BR-023 | Confirmed Scope | Must Have |
| FR-VERIFY-008 | Refer unresolved conflicts for human decision | Scheme Information Verification | 20.3 | BR-007, BR-023 | Proposed | Should Have |
| FR-VERIFY-009 | Prevent unverified information being presented as confirmed | Scheme Information Verification | 20.1 | BR-006 | Confirmed Scope | Must Have |
| FR-CASE-001 | Create a Service-Readiness Case File | Service-Readiness Case File Management | 18.1, 14.1, 19 | BR-011, BR-013, BR-024 | Confirmed Scope | Must Have |
| FR-CASE-002 | Associate the Case File with its assistance journey | Service-Readiness Case File Management | 18.1, 18.2 | BR-011 | Confirmed Scope | Must Have |
| FR-CASE-003 | Record the stated need and relevant schemes | Service-Readiness Case File Management | 18.2 | BR-012, BR-013, BR-052 | Proposed | Should Have |
| FR-CASE-004 | Record eligibility guidance discussed | Service-Readiness Case File Management | 18.2 | BR-005, BR-013 | Proposed | Should Have |
| FR-CASE-005 | Record missing eligibility information | Service-Readiness Case File Management | 18.2 | BR-011, BR-012, BR-013 | Proposed | Should Have |
| FR-CASE-006 | Record required documents and readiness | Service-Readiness Case File Management | 18.2 | BR-013 | Proposed | Should Have |
| FR-CASE-007 | Record application guidance and official sources | Service-Readiness Case File Management | 18.2 | BR-004, BR-006, BR-013 | Proposed | Should Have |
| FR-CASE-008 | Record pending actions | Service-Readiness Case File Management | 18.2 | BR-013 | Proposed | Should Have |
| FR-CASE-009 | Record human escalation details | Service-Readiness Case File Management | 18.2, 17.3 in Version 1.0 | — | Withdrawn | — |
| FR-CASE-010 | Update an existing Case File | Service-Readiness Case File Management | 13.1, 13.2, 18.3 | BR-011 | Confirmed Scope | Must Have |
| FR-CASE-011 | Provide a unique reference number | Service-Readiness Case File Management | 18.3, 13.3 | BR-013, BR-018 | Proposed | Should Have |
| FR-CASE-012 | Retrieve a Case File with authorization | Service-Readiness Case File Management | 13.2, 19.1 | BR-012, BR-019, BR-043 | Confirmed Scope | Must Have |
| FR-CASE-013 | Identify incomplete Case Files | Service-Readiness Case File Management | 18.2, 13.2 (PC) | BR-013 | Proposed | Should Have |
| FR-CASE-014 | Continue when record retention is declined | Service-Readiness Case File Management | 19.2, 18.1 | BR-011, BR-012 | Proposed | Should Have |
| FR-CASE-015 | Identify the Case File as a non-government record | Service-Readiness Case File Management | 18.4, 24 | BR-013 | Confirmed Scope | Must Have |
| FR-CASE-016 | Generate the Case File as a PDF | Service-Readiness Case File Management | 18.3, 18.4, 26.2 | BR-011, BR-012, BR-013, BR-024 | Confirmed Scope | Should Have |
| FR-RECORD-001 | Create a citizen assistance record | Citizen Assistance Record Management | 19, 13.1 | BR-011, BR-012, BR-024, BR-045, BR-052 | Confirmed Scope | Must Have |
| FR-RECORD-002 | Record the assistance outcome | Citizen Assistance Record Management | 19, 25.3, 13.1 | — | Confirmed Scope | Must Have |
| FR-RECORD-003 | Link a new interaction to an earlier journey | Citizen Assistance Record Management | 19.3, 26.1 | BR-011, BR-018, BR-024, BR-040, BR-043 | Proposed | Could Have |
| FR-RECORD-004 | Verify the citizen before revealing personal information | Citizen Assistance Record Management | 19.3, 26 | BR-012, BR-018, BR-043 | Unresolved | Should Have |
| FR-RECORD-005 | Record follow-up requirements | Citizen Assistance Record Management | 19, 18.2 | BR-011 | Confirmed Scope | Should Have |
| FR-RECORD-006 | Retrieve assistance records with authorization | Citizen Assistance Record Management | 13.2, 19.1 | BR-012, BR-019 | Confirmed Scope | Must Have |
| FR-RECORD-007 | Correct an assistance record | Citizen Assistance Record Management | 13.2, 19 | BR-012, BR-046 | Confirmed Scope | Should Have |
| FR-RECORD-008 | Handle retention limits and deletion requests | Citizen Assistance Record Management | 19.1, 19.4 | BR-011, BR-017, BR-044, BR-046 | Unresolved | Should Have |
| FR-RECORD-009 | Limit citizen data shown in lists and summaries | Citizen Assistance Record Management | 19.1 | BR-012 | Confirmed Scope | Must Have |
| FR-RECORD-010 | Do not routinely retain full call audio | Citizen Assistance Record Management | 19.4 | BR-017, BR-045 | Confirmed Scope | Must Have |
| FR-RECORD-011 | Let a verified citizen hear their own earlier information | Citizen Assistance Record Management | 19.1, 19.3 (ON) | BR-012, BR-018, BR-043 | Proposed | Should Have |
| FR-RECORD-012 | Handle failed caller verification | Citizen Assistance Record Management | 19.3, 19.1 (ON) | BR-018, BR-043 | Proposed | Should Have |
| FR-RECORD-013 | Require additional verification for sensitive information | Citizen Assistance Record Management | 19.3, 19.1 (ON) | BR-018, BR-043 | Unresolved | Should Have |
| FR-RECORD-014 | Refuse access by another person without approved authority | Citizen Assistance Record Management | 19.1, 19.3 (ON) | BR-012, BR-042, BR-043 | Proposed | Should Have |
| FR-RECORD-015 | Record access to citizen records | Citizen Assistance Record Management | 19.1, 13.2 (ON) | BR-019, BR-039, BR-043 | Proposed | Should Have |
| FR-RECORD-016 | Remove temporary audio after use | Citizen Assistance Record Management | 19.4 (ON) | BR-017, BR-045 | Unresolved | Should Have |
| FR-RECORD-017 | Limit the retention of transcripts | Citizen Assistance Record Management | 19.4, 19.1 (ON) | BR-011, BR-012, BR-045 | Unresolved | Should Have |
| FR-RECORD-018 | Keep citizen information out of operational and error logs | Citizen Assistance Record Management | 19.1 (ON) | BR-012, BR-045 | Proposed | Should Have |
| FR-RECORD-019 | Record how each provider handles citizen information | Citizen Assistance Record Management | 19.5, 25.2 (ON) | BR-024, BR-044 | Requires Validation | Should Have |
| FR-RECORD-020 | Receive a citizen's request about their information | Citizen Assistance Record Management | 19.1, 19.2, 19.5 (ON) | BR-018, BR-043, BR-046 | Proposed | Should Have |
| FR-RECORD-021 | Decide and answer a citizen's data request | Citizen Assistance Record Management | 19.1, 19.4, 19.5 (ON) | BR-017, BR-039, BR-046 | Proposed | Should Have |
| FR-RECORD-022 | Request a further review of a data request | Citizen Assistance Record Management | 19.1, 19.5 (ON) | BR-046 | Proposed | Should Have |
| FR-RECORD-023 | Make only verified statements about provider data handling | Citizen Assistance Record Management | 19.4, 19.5 (ON) | BR-044, BR-051 | Proposed | Should Have |
| FR-HUMAN-001 | Recognise when automated assistance is insufficient | Human Assistance and Escalation | 17.2, 20.1 in Version 1.0 | — | Withdrawn | — |
| FR-HUMAN-002 | Offer human assistance | Human Assistance and Escalation | 17.1, 17.2, 14.1 in Version 1.0 | — | Withdrawn | — |
| FR-HUMAN-003 | Record a human-assistance request | Human Assistance and Escalation | 17.1, 13.2, 19.2 in Version 1.0 | — | Withdrawn | — |
| FR-HUMAN-004 | Capture the reason for escalation | Human Assistance and Escalation | 17.2, 17.3 in Version 1.0 | — | Withdrawn | — |
| FR-HUMAN-005 | Track the status of a request | Human Assistance and Escalation | 17.3, 14.4 (PC) in Version 1.0 | — | Withdrawn | — |
| FR-HUMAN-006 | Support a callback request | Human Assistance and Escalation | 17.3, 14.1, 26.1 in Version 1.0 | — | Withdrawn | — |
| FR-HUMAN-007 | Handle unavailable human support | Human Assistance and Escalation | 17.4 in Version 1.0 | — | Withdrawn | — |
| FR-HUMAN-008 | Communicate expected next steps for a request | Human Assistance and Escalation | 17.4, 13.1 in Version 1.0 | — | Withdrawn | — |
| FR-HUMAN-009 | Record the outcome of human assistance | Human Assistance and Escalation | 17.3, 18.2, 13.2 in Version 1.0 | — | Withdrawn | — |
| FR-HUMAN-010 | Record contact attempts | Human Assistance and Escalation | 17.3, 13.2, 14.4 (ON) in Version 1.0 | — | Withdrawn | — |
| FR-WA-001 | Offer an optional assistance summary by WhatsApp | WhatsApp Conversations and Communication | 13.3, 18.3, 26.1 | BR-011, BR-013 | Requires Validation | Could Have |
| FR-WA-002 | Send the agreed assistance summary | WhatsApp Conversations and Communication | 13.3, 18.3 | BR-010, BR-013, BR-024, BR-040 | Requires Validation | Could Have |
| FR-WA-003 | Send relevant scheme information | WhatsApp Conversations and Communication | 13.3 | BR-004, BR-006, BR-011, BR-040 | Requires Validation | Could Have |
| FR-WA-004 | Send official links | WhatsApp Conversations and Communication | 13.3, 13.1 | BR-004, BR-011, BR-040 | Requires Validation | Could Have |
| FR-WA-005 | Send a document checklist | WhatsApp Conversations and Communication | 13.3 | BR-004, BR-006, BR-011, BR-013, BR-040 | Requires Validation | Could Have |
| FR-WA-006 | Send application procedure guidance | WhatsApp Conversations and Communication | 13.3 | BR-004, BR-008, BR-011, BR-040 | Requires Validation | Could Have |
| FR-WA-007 | Obtain consent for WhatsApp messages | WhatsApp Conversations and Communication | 13.3, 19.2 | BR-011, BR-040, BR-041 | Requires Validation | Should Have |
| FR-WA-008 | Handle WhatsApp delivery failure | WhatsApp Conversations and Communication | 13.3 | — | Requires Validation | Could Have |
| FR-WA-009 | Handle messages the channel does not support | WhatsApp Conversations and Communication | 13.3 | BR-016 | Requires Validation | Could Have |
| FR-WA-010 | Limit citizen information in WhatsApp messages | WhatsApp Conversations and Communication | 13.3, 19.1 | BR-012 | Requires Validation | Should Have |
| FR-WA-011 | Hold an AI conversation by WhatsApp | WhatsApp Conversations and Communication | 13.3, 17.1, 26.2 | BR-012, BR-015, BR-018, BR-050, BR-051, BR-052 | Confirmed Scope | Must Have |
| FR-WA-012 | Apply the same guidance rules on WhatsApp as on calls | WhatsApp Conversations and Communication | 13.3, 17.1, 17.2, 20.1 | BR-004, BR-005, BR-006, BR-008, BR-009, BR-010, BR-016, BR-050 | Confirmed Scope | Must Have |
| FR-WA-013 | Send the Case File PDF as a WhatsApp attachment | WhatsApp Conversations and Communication | 13.3, 18.3, 26.2 | BR-011, BR-012, BR-013, BR-024, BR-040 | Requires Validation | Should Have |
| FR-AUTH-001 | Sign in to the admin website | Administrative Authentication and Access | 13.2, 19.1 | BR-019 | Confirmed Scope | Must Have |
| FR-AUTH-002 | Handle failed sign-in | Administrative Authentication and Access | 13.2, 19.1 (PC) | BR-019 | Proposed | Should Have |
| FR-AUTH-003 | Sign out | Administrative Authentication and Access | 13.2, 19.1 (PC) | BR-019 | Proposed | Should Have |
| FR-AUTH-004 | End an inactive session | Administrative Authentication and Access | 19.1 (PC) | BR-019 | Proposed | Should Have |
| FR-AUTH-005 | Refuse unauthorized access | Administrative Authentication and Access | 13.2, 19.1 | BR-012, BR-019 | Confirmed Scope | Must Have |
| FR-AUTH-006 | Keep first-release access to one Admin | Administrative Authentication and Access | 13.2, 14.1 | BR-019 | Confirmed Scope | Must Have |
| FR-ADMIN-001 | View an operational overview | Administrative Dashboard | 13.2 | BR-019 | Confirmed Scope | Must Have |
| FR-ADMIN-002 | View scheme information and verification status | Administrative Dashboard | 13.2, 22.2 | BR-006, BR-019 | Confirmed Scope | Must Have |
| FR-ADMIN-003 | View assistance records from the dashboard | Administrative Dashboard | 13.2 | BR-012, BR-019 | Confirmed Scope | Must Have |
| FR-ADMIN-004 | View Case Files from the dashboard | Administrative Dashboard | 13.2 | BR-013, BR-019 | Confirmed Scope | Must Have |
| FR-ADMIN-005 | View human-assistance requests | Administrative Dashboard | 13.2, 17.1 in Version 1.0 | — | Withdrawn | — |
| FR-ADMIN-006 | Identify pending actions | Administrative Dashboard | 13.2, 18.2, 22.2 (PC) | — | Proposed | Should Have |
| FR-ADMIN-007 | Identify records requiring attention | Administrative Dashboard | 13.2, 20.1 (PC) | BR-006, BR-033, BR-034 | Proposed | Should Have |
| FR-ADMIN-008 | View the history of administrative activity | Administrative Dashboard | 13.2, 19.1, 26.2 | BR-019 | Confirmed Scope | Must Have |
| FR-ADMIN-009 | View open privacy matters | Administrative Dashboard | 13.2, 19.1 (ON) | BR-019, BR-041, BR-046 | Proposed | Should Have |
| FR-SCHEME-001 | Add scheme information | Scheme and Source Administration | 13.2, 14.2 | BR-001, BR-002, BR-003 | Confirmed Scope | Must Have |
| FR-SCHEME-002 | View complete scheme information | Scheme and Source Administration | 13.2 | BR-006, BR-019 | Confirmed Scope | Must Have |
| FR-SCHEME-003 | Edit scheme information | Scheme and Source Administration | 13.2 | BR-006 | Confirmed Scope | Must Have |
| FR-SCHEME-004 | Manage source references of a scheme | Scheme and Source Administration | 13.2, 20.1 | BR-004 | Confirmed Scope | Must Have |
| FR-SCHEME-005 | Change the verification status of scheme information | Scheme and Source Administration | 13.2, 20.1 | BR-004, BR-006 | Confirmed Scope | Must Have |
| FR-SCHEME-006 | Record review notes | Scheme and Source Administration | 13.2, 20.1 (PC) | — | Proposed | Should Have |
| FR-SCHEME-007 | Identify incomplete schemes | Scheme and Source Administration | 14.3, 20.1 | BR-006 | Confirmed Scope | Must Have |
| FR-SCHEME-008 | Mark information as outdated | Scheme and Source Administration | 20.1, 20.4 | BR-022, BR-048 | Confirmed Scope | Must Have |
| FR-SCHEME-009 | Manage open conflicts of a scheme | Scheme and Source Administration | 20.1, 20.3 | BR-007, BR-023 | Confirmed Scope | Must Have |
| FR-SCHEME-010 | Control whether a scheme is available to the assistant | Scheme and Source Administration | 14.3, 20.1, 26.2 | BR-001, BR-002, BR-006, BR-047 | Confirmed Scope | Must Have |
| FR-SCHEME-011 | Find a scheme | Scheme and Source Administration | 13.2 (PC) | — | Proposed | Should Have |
| FR-SCHEME-012 | Suspend a scheme temporarily | Scheme and Source Administration | 11.2, 13.2, 20.4 (ON) | BR-029, BR-039, BR-047 | Proposed | Should Have |
| FR-SCHEME-013 | Withdraw a scheme permanently | Scheme and Source Administration | 11.2, 13.2, 20.4 (ON) | BR-004, BR-039, BR-047 | Proposed | Should Have |
| FR-SCHEME-014 | Mark a scheme as inactive | Scheme and Source Administration | 11.2, 13.2 (ON) | BR-034, BR-047 | Proposed | Should Have |
| FR-SCHEME-015 | Restore a suspended or inactive scheme after review | Scheme and Source Administration | 13.2, 20.1 (ON) | BR-029, BR-047, BR-049 | Proposed | Should Have |
| FR-SCHEME-016 | Change the status of a single scheme detail | Scheme and Source Administration | 20.1, 13.2 (ON) | BR-006, BR-048 | Proposed | Should Have |
| FR-SCHEME-017 | Review the impact of an incorrect update | Scheme and Source Administration | 20.1, 14.4 (ON) | BR-036, BR-039 | Proposed | Should Have |
| FR-SCHEME-018 | Record the kind of application period | Scheme and Source Administration | 11.2, 20.4 (ON) | BR-022, BR-034 | Proposed | Should Have |
| FR-SCHEME-019 | Identify an application period that has ended | Scheme and Source Administration | 20.1, 20.4 (ON) | BR-022, BR-034 | Proposed | Should Have |
| FR-SCHEME-020 | Show scheme information by academic year | Scheme and Source Administration | 20.1, 13.2 (ON) | BR-033 | Proposed | Should Have |
| FR-SCHEME-021 | Prevent unverified reuse of an earlier year's information | Scheme and Source Administration | 20.1, 20.4 (ON) | BR-022, BR-029, BR-033 | Proposed | Should Have |
| FR-SCHEME-022 | Distinguish the kind of scheme or notification | Scheme and Source Administration | 14.2, 20.1 (ON) | BR-035 | Proposed | Should Have |
| FR-SCHEME-023 | Record a report of incorrect scheme information | Scheme and Source Administration | 14.4, 20.1 (ON) | BR-012, BR-022, BR-039 | Proposed | Should Have |
| FR-CASEADM-001 | Search assistance records and Case Files | Assistance and Case File Administration | 13.2 | BR-012, BR-019 | Confirmed Scope | Should Have |
| FR-CASEADM-002 | View an assistance record in full | Assistance and Case File Administration | 13.2, 19.4 | BR-012, BR-017, BR-019 | Confirmed Scope | Must Have |
| FR-CASEADM-003 | View a Case File in full | Assistance and Case File Administration | 13.2, 18.2 | BR-013, BR-019 | Confirmed Scope | Must Have |
| FR-CASEADM-004 | Review pending assistance | Assistance and Case File Administration | 13.2, 17.1 in Version 1.0 | — | Withdrawn | — |
| FR-CASEADM-005 | Update the status of a human-assistance request | Assistance and Case File Administration | 13.2, 17.3 (PC) in Version 1.0 | — | Withdrawn | — |
| FR-CASEADM-006 | See the information needed to resolve a case | Assistance and Case File Administration | 13.2, 17.3 in Version 1.0 | — | Withdrawn | — |
| FR-CONSENT-001 | Give the required notice content | Consent and Citizen Privacy Interactions | 19.2, 19.1 | BR-011, BR-044, BR-051 | Proposed | Should Have |
| FR-CONSENT-002 | Obtain consent before retention | Consent and Citizen Privacy Interactions | 19, 19.1, 19.2 | BR-011, BR-024, BR-040, BR-042 | Confirmed Scope | Must Have |
| FR-CONSENT-003 | Record the consent outcome | Consent and Citizen Privacy Interactions | 19.2 | BR-011, BR-040 | Proposed | Should Have |
| FR-CONSENT-004 | Respect refusal of consent | Consent and Citizen Privacy Interactions | 19.2, 19.1 | BR-011, BR-012 | Confirmed Scope | Must Have |
| FR-CONSENT-005 | Explain that record retention is optional | Consent and Citizen Privacy Interactions | 19.2, 19.3 | BR-011 | Proposed | Should Have |
| FR-CONSENT-006 | Answer questions about citizen information | Consent and Citizen Privacy Interactions | 19.2 | BR-012, BR-018, BR-050 | Proposed | Should Have |
| FR-CONSENT-007 | Handle withdrawal of consent | Consent and Citizen Privacy Interactions | 19.1, 19.5 (PC) | BR-011, BR-040, BR-041 | Unresolved | Should Have |
| FR-CONSENT-008 | Avoid collecting unnecessary or sensitive information | Consent and Citizen Privacy Interactions | 19.1, 23 | BR-012 | Confirmed Scope | Must Have |
| FR-CONSENT-009 | Establish the caller's relationship to a minor | Consent and Citizen Privacy Interactions | 16.1, 19.1, 19.5 (ON) | BR-012, BR-042 | Unresolved | Should Have |
| FR-CONSENT-010 | Limit information collected about a minor | Consent and Citizen Privacy Interactions | 19.1, 16.1 (ON) | BR-012, BR-042 | Proposed | Should Have |
| FR-CONSENT-011 | Obtain an authorised adult's consent for a minor's information | Consent and Citizen Privacy Interactions | 19.1, 19.2, 19.5 (ON) | BR-011, BR-024, BR-042 | Unresolved | Should Have |
| FR-CONSENT-012 | Assist a caller without established authority for a minor | Consent and Citizen Privacy Interactions | 16.1, 19.1 (ON) | BR-011, BR-012, BR-042 | Proposed | Should Have |
| FR-CONSENT-013 | Apply the approved rule on a child's participation | Consent and Citizen Privacy Interactions | 19.1, 19.5 (ON) | BR-042 | Unresolved | Should Have |
| FR-CONSENT-014 | Handle a minor who calls alone | Consent and Citizen Privacy Interactions | 7.2, 16.1, 19.5 (ON) | BR-011, BR-012, BR-042 | Unresolved | Should Have |
| FR-CONSENT-015 | Apply purpose-specific rules for minors | Consent and Citizen Privacy Interactions | 19.1, 19.5 (ON) | BR-040, BR-042 | Unresolved | Should Have |
| FR-CONSENT-016 | Explain which assistance needs personal information | Consent and Citizen Privacy Interactions | 19.1, 19.2 (ON) | BR-011, BR-012 | Proposed | Should Have |
| FR-CONSENT-017 | Prevent processing outside the recorded consent | Consent and Citizen Privacy Interactions | 19.1, 19.2 (ON) | BR-011, BR-040 | Proposed | Should Have |
| FR-CONSENT-018 | Keep temporary operational information separate after refusal | Consent and Citizen Privacy Interactions | 19.1, 19.4, 19.5 (ON) | BR-012, BR-017, BR-045 | Unresolved | Should Have |
| FR-CONSENT-019 | Apply a withdrawal to existing records and Case Files | Consent and Citizen Privacy Interactions | 19.1, 19.4 (ON) | BR-017, BR-041, BR-046 | Unresolved | Should Have |
| FR-CONSENT-020 | Apply a withdrawal to information shared with providers | Consent and Citizen Privacy Interactions | 19.5, 19.1 (ON) | BR-041, BR-044 | Unresolved | Should Have |
| FR-CONSENT-021 | Tell the citizen the outcome of a withdrawal | Consent and Citizen Privacy Interactions | 19.2, 19.1 (ON) | BR-041, BR-044, BR-046 | Proposed | Should Have |
| FR-NOTIFY-001 | Acknowledge an assistance request | Notifications and Follow-up | 13.1, 17.3 (PC) in Version 1.0 | — | Withdrawn | — |
| FR-NOTIFY-002 | Inform the citizen of a callback status change | Notifications and Follow-up | 17.3, 13.3 (PC) in Version 1.0 | — | Withdrawn | — |
| FR-NOTIFY-003 | Deliver the Case File through the citizen's channel | Notifications and Follow-up | 18.3, 26.2 | BR-011, BR-013, BR-024, BR-040 | Confirmed Scope | Should Have |
| FR-NOTIFY-004 | Send follow-up information with consent | Notifications and Follow-up | 13.3, 19.2 | BR-011, BR-012, BR-040, BR-041 | Requires Validation | Could Have |
| FR-NOTIFY-005 | Send a Case File link by SMS | Notifications and Follow-up | 18.3, 26.2 | BR-011, BR-012, BR-013, BR-024, BR-040 | Confirmed Scope | Should Have |
| FR-NOTIFY-006 | Control access through a Case File link | Notifications and Follow-up | 18.3, 19.1, 26.2 | BR-012, BR-018, BR-043 | Confirmed Scope | Should Have |
| FR-ERROR-001 | Inform users of an unavailable service | Operational Status and Error Handling | 13.1, 23 (PC) | BR-050 | Proposed | Should Have |
| FR-ERROR-002 | Handle a communication failure during a call | Operational Status and Error Handling | 13.1 (PC) | — | Proposed | Should Have |
| FR-ERROR-003 | Handle failure to produce speech | Operational Status and Error Handling | 13.1, 12.2 (PC) | — | Requires Validation | Should Have |
| FR-ERROR-004 | Handle missing scheme information | Operational Status and Error Handling | 20.1, 23 | BR-006, BR-010 | Confirmed Scope | Must Have |
| FR-ERROR-005 | Handle an unavailable official channel | Operational Status and Error Handling | 20.1, 13.2 (PC) | BR-004 | Proposed | Should Have |
| FR-ERROR-006 | Tell the citizen about conflicting official information | Operational Status and Error Handling | 20.1, 20.3 | BR-007 | Confirmed Scope | Must Have |
| FR-ERROR-007 | Handle an incomplete or abandoned journey | Operational Status and Error Handling | 13.1, 14.4 (PC) | BR-011 | Proposed | Should Have |
| FR-ERROR-008 | Handle failed record creation or retrieval | Operational Status and Error Handling | 19, 18.1 (PC) | BR-011 | Proposed | Should Have |
| FR-ERROR-009 | Handle failed message delivery | Operational Status and Error Handling | 13.3, 18.3 (PC) | — | Proposed | Should Have |
| FR-ERROR-010 | Hide internal technical detail from citizens | Operational Status and Error Handling | 23, 20.1 | — | Confirmed Scope | Must Have |
| FR-PIPE-001 | Register an official source | Scheme Data Pipeline | 20.1, 13.2 (ON) | BR-004, BR-025 | Proposed | Should Have |
| FR-PIPE-002 | Categorise a registered source | Scheme Data Pipeline | 20.2, 13.2 (ON) | BR-023, BR-025 | Proposed | Should Have |
| FR-PIPE-003 | Associate a source with schemes | Scheme Data Pipeline | 20.1, 7.1 (ON) | BR-004 | Proposed | Should Have |
| FR-PIPE-004 | Prevent duplicate source registration | Scheme Data Pipeline | 20.1 (ON) | BR-025 | Proposed | Should Have |
| FR-PIPE-005 | Upload an official document manually | Scheme Data Pipeline | 13.2, 14.3 (ON) | BR-004, BR-025 | Proposed | Should Have |
| FR-PIPE-006 | Retrieve permitted public information automatically | Scheme Data Pipeline | 20.1, 13.2 (ON) | BR-026 | Requires Validation | Could Have |
| FR-PIPE-007 | Record whether automated retrieval is permitted | Scheme Data Pipeline | 20.1, 19.5 (ON) | BR-026 | Proposed | Should Have |
| FR-PIPE-008 | Respect access restrictions | Scheme Data Pipeline | 20.1, 24 (ON) | BR-026 | Proposed | Should Have |
| FR-PIPE-009 | Record collection details and document metadata | Scheme Data Pipeline | 20.1 (ON) | BR-004, BR-022, BR-032 | Proposed | Should Have |
| FR-PIPE-010 | Reject unsupported documents | Scheme Data Pipeline | 13.2 (ON) | BR-038 | Proposed | Should Have |
| FR-PIPE-011 | Handle an unavailable source during collection | Scheme Data Pipeline | 20.1, 20.4 (ON) | BR-037 | Proposed | Should Have |
| FR-PIPE-012 | Distinguish initial population from updates | Scheme Data Pipeline | 14.3, 20.4 (ON) | BR-029 | Proposed | Should Have |
| FR-PIPE-013 | Record a manual source check | Scheme Data Pipeline | 20.4, 13.2 (ON) | BR-022, BR-037 | Proposed | Should Have |
| FR-PIPE-014 | Detect new or changed source content | Scheme Data Pipeline | 20.4 (ON) | BR-022, BR-026 | Requires Validation | Could Have |
| FR-PIPE-015 | Show which scheme details may be affected by a change | Scheme Data Pipeline | 20.4 (ON) | BR-022, BR-032 | Requires Validation | Could Have |
| FR-PIPE-016 | Identify a withdrawn or removed notification | Scheme Data Pipeline | 20.4, 20.1 (ON) | BR-022, BR-037 | Proposed | Should Have |
| FR-PIPE-017 | Keep detected changes out of published information | Scheme Data Pipeline | 20.1, 20.4 (ON) | BR-029, BR-030 | Proposed | Should Have |
| FR-PIPE-018 | Extract text and tables | Scheme Data Pipeline | 20.1, 13.2 (ON) | BR-027 | Requires Validation | Should Have |
| FR-PIPE-019 | Identify scheme facts in extracted content | Scheme Data Pipeline | 14.2, 14.3 (ON) | BR-027, BR-032 | Requires Validation | Should Have |
| FR-PIPE-020 | Prevent invented or inferred facts | Scheme Data Pipeline | 20.1 (ON) | BR-004, BR-027, BR-032 | Proposed | Should Have |
| FR-PIPE-021 | Recognise text in scanned documents | Scheme Data Pipeline | 13.2, 14.3 (ON) | BR-027 | Requires Validation | Could Have |
| FR-PIPE-022 | Report partial or failed extraction | Scheme Data Pipeline | 20.1, 13.2 (ON) | BR-038 | Proposed | Should Have |
| FR-PIPE-023 | Keep raw, processed, reviewed and approved information distinct | Scheme Data Pipeline | 20.1 (ON) | BR-029, BR-052 | Proposed | Should Have |
| FR-PIPE-024 | Prepare a structured scheme draft | Scheme Data Pipeline | 14.2, 13.2 (ON) | BR-027, BR-029 | Proposed | Should Have |
| FR-PIPE-025 | Distinguish mandatory and optional information | Scheme Data Pipeline | 14.3, 26.2 | BR-029, BR-048 | Confirmed Scope | Must Have |
| FR-PIPE-026 | Keep year-specific information with its year | Scheme Data Pipeline | 20.1, 20.4 (ON) | BR-022, BR-033, BR-034 | Proposed | Should Have |
| FR-PIPE-027 | Normalise values without changing their meaning | Scheme Data Pipeline | 12.3, 20.1 (ON) | BR-032 | Proposed | Should Have |
| FR-PIPE-028 | Check completeness and value validity | Scheme Data Pipeline | 14.3, 20.1 (ON) | BR-028, BR-029 | Proposed | Should Have |
| FR-PIPE-029 | Check source references and links | Scheme Data Pipeline | 20.1 (ON) | BR-004, BR-028, BR-032 | Proposed | Should Have |
| FR-PIPE-030 | Identify contradictions within a draft | Scheme Data Pipeline | 20.1, 20.3 (ON) | BR-007, BR-028 | Proposed | Should Have |
| FR-PIPE-031 | Compare details with their supporting source | Scheme Data Pipeline | 20.1, 14.4 (ON) | BR-028, BR-032 | Requires Validation | Should Have |
| FR-PIPE-032 | Separate automated checks from human verification | Scheme Data Pipeline | 20.1, 13.2 (ON) | BR-006, BR-028, BR-030 | Proposed | Should Have |
| FR-PIPE-033 | Identify possible duplicate schemes | Scheme Data Pipeline | 7.1, 14.3 (ON) | BR-031 | Proposed | Should Have |
| FR-PIPE-034 | Decide on a possible duplicate | Scheme Data Pipeline | 13.2, 20.1 (ON) | BR-031, BR-039 | Proposed | Should Have |
| FR-PIPE-035 | Recognise repeated and updated documents | Scheme Data Pipeline | 20.1, 20.4 (ON) | BR-022, BR-038 | Proposed | Should Have |
| FR-PIPE-036 | Relate notifications to the underlying scheme | Scheme Data Pipeline | 20.1, 20.4 (ON) | BR-035 | Proposed | Should Have |
| FR-PIPE-037 | Send a source conflict to review | Scheme Data Pipeline | 20.1, 20.3 (ON) | BR-007, BR-029 | Proposed | Should Have |
| FR-PIPE-038 | Link each scheme fact to its evidence | Scheme Data Pipeline | 20.1, 8.2 (ON) | BR-004, BR-032 | Proposed | Should Have |
| FR-PIPE-039 | Record where in the source a fact was found | Scheme Data Pipeline | 20.1 (ON) | BR-032 | Proposed | Should Have |
| FR-PIPE-040 | Inspect the evidence for a scheme detail | Scheme Data Pipeline | 20.1, 22.2 (ON) | BR-032 | Proposed | Should Have |
| FR-PIPE-041 | Mark unsupported facts | Scheme Data Pipeline | 20.1 (ON) | BR-004, BR-006, BR-032 | Proposed | Should Have |
| FR-PIPE-042 | Compare a draft with its source | Scheme Data Pipeline | 13.2, 20.1, 26.2 | BR-027, BR-028 | Confirmed Scope | Must Have |
| FR-PIPE-043 | Correct or complete a draft | Scheme Data Pipeline | 13.2 (ON) | BR-032, BR-039 | Proposed | Should Have |
| FR-PIPE-044 | Reject extracted information | Scheme Data Pipeline | 13.2 (ON) | BR-029, BR-039 | Proposed | Should Have |
| FR-PIPE-045 | Request reprocessing | Scheme Data Pipeline | 13.2 (ON) | BR-038 | Proposed | Should Have |
| FR-PIPE-046 | Keep unresolved review points open | Scheme Data Pipeline | 20.3, 13.2 (ON) | BR-007, BR-029 | Proposed | Should Have |
| FR-PIPE-047 | Approve a scheme draft | Scheme Data Pipeline | 13.2, 20.1, 26.2 | BR-029, BR-030, BR-039 | Confirmed Scope | Must Have |
| FR-PIPE-048 | Reject a scheme update | Scheme Data Pipeline | 13.2 (ON) | BR-029, BR-039 | Proposed | Should Have |
| FR-PIPE-049 | Block approval when conditions are not met | Scheme Data Pipeline | 20.1, 14.3, 26.2 | BR-001, BR-002, BR-028, BR-029, BR-032, BR-048 | Confirmed Scope | Must Have |
| FR-PIPE-050 | Give citizens only approved scheme information | Scheme Data Pipeline | 20.1, 26.2 | BR-006, BR-029 | Confirmed Scope | Must Have |
| FR-PIPE-051 | Review changes to a published scheme separately | Scheme Data Pipeline | 13.2, 20.4 (ON) | BR-029, BR-031 | Proposed | Should Have |
| FR-PIPE-052 | Prevent approval by an automated function | Scheme Data Pipeline | 20.1, 13.2, 26.2 | BR-030 | Confirmed Scope | Must Have |
| FR-PIPE-053 | Preserve approved versions | Scheme Data Pipeline | 20.1, 22.2, 26.2 | BR-036, BR-039 | Confirmed Scope | Must Have |
| FR-PIPE-054 | Record who changed and approved a detail | Scheme Data Pipeline | 13.2, 19.1, 26.2 | BR-039 | Confirmed Scope | Must Have |
| FR-PIPE-055 | Compare two versions | Scheme Data Pipeline | 13.2, 22.2, 26.2 | BR-039 | Confirmed Scope | Must Have |
| FR-PIPE-056 | Restore an earlier approved version | Scheme Data Pipeline | 13.2, 20.1, 26.2 | BR-029, BR-030, BR-034, BR-036, BR-039 | Confirmed Scope | Must Have |
| FR-PIPE-057 | Protect the change history | Scheme Data Pipeline | 19.1, 13.2, 26.2 | BR-039 | Confirmed Scope | Must Have |
| FR-PIPE-058 | Record a failed job with its reason | Scheme Data Pipeline | 13.2, 20.1 (ON) | BR-038 | Proposed | Should Have |
| FR-PIPE-059 | Retry a failed job | Scheme Data Pipeline | 13.2 (ON) | BR-026, BR-038 | Proposed | Should Have |
| FR-PIPE-060 | Prevent duplicate results from repeated processing | Scheme Data Pipeline | 13.2 (ON) | BR-031, BR-038 | Proposed | Should Have |
| FR-PIPE-061 | Recover from an interrupted job | Scheme Data Pipeline | 13.2 (ON) | BR-038 | Proposed | Should Have |
| FR-PIPE-062 | Hand a job over for manual handling | Scheme Data Pipeline | 13.2 (ON) | BR-038 | Proposed | Should Have |
| FR-PIPE-063 | View the status of pipeline jobs | Scheme Data Pipeline | 13.2, 22.2 (ON) | BR-019 | Proposed | Should Have |
| FR-PIPE-064 | View collection results and source freshness | Scheme Data Pipeline | 13.2, 20.4, 14.4 (ON) | BR-022, BR-037 | Proposed | Should Have |
| FR-PIPE-065 | View validation problems | Scheme Data Pipeline | 13.2 (ON) | BR-028 | Proposed | Should Have |
| FR-PIPE-066 | View pending reviews and approvals | Scheme Data Pipeline | 13.2, 22.2 (ON) | BR-029 | Proposed | Should Have |
| FR-PIPE-067 | View recently detected source changes | Scheme Data Pipeline | 13.2, 20.4 (ON) | BR-022 | Proposed | Should Have |
| FR-PIPE-068 | Suggest possible official sources and documents with AI assistance | Scheme Data Pipeline | 20.2, 13.2, 14.3 | BR-004, BR-025, BR-026, BR-030 | Requires Validation | Could Have |

### 10.2 Vision to requirements

| Vision section | Requirements | Business rules |
|---|---|---|
| 7.1 Fragmented government information | FR-SOURCE-002, FR-PIPE-003, FR-PIPE-033 | BR-031 |
| 7.2 Lack of awareness of government schemes and benefits | FR-NEED-006, FR-DISC-001, FR-DISC-005, FR-CONSENT-014 | — |
| 7.3 Confusion about eligibility criteria | FR-VOICE-003, FR-VOICE-006, FR-NEED-004, FR-ELIG-001 to FR-ELIG-005, FR-ELIG-007, FR-ELIG-008 | BR-005 |
| 7.4 Language barriers | FR-LANG-009 | — |
| 7.5 Complex application procedures | FR-DOC-002, FR-DOC-003, FR-APPLY-001, FR-APPLY-002, FR-APPLY-004, FR-APPLY-005 | — |
| 7.6 Digital literacy barriers | Addressed as a whole by the phone interface: FR-CALL-001, FR-VOICE-001 | — |
| 7.7 Lack of personalized assistance | FR-VOICE-004, FR-NEED-003, FR-DISC-005 | — |
| 7.8 Difficulty getting an explanation when confused | Addressed as a whole by the voice assistant: FR-CALL-001, FR-CALL-012, FR-VOICE-009 | — |
| 8.1 Information availability is not information accessibility | FR-DOC-003, FR-APPLY-002 | — |
| 8.2 Why these approaches | FR-VOICE-001, FR-SOURCE-005, FR-PIPE-038 | — |
| 11.1 Initial geography — Confirmed | FR-DISC-002, FR-DISC-004 | BR-001 |
| 11.2 Applicability principles | FR-DISC-002 to FR-DISC-004, FR-DISC-011, FR-APPLY-003, FR-APPLY-008, FR-SCHEME-012 to FR-SCHEME-014, FR-SCHEME-018 | BR-003, BR-047 |
| 11.3 Future expansion | FR-NEED-005 | BR-001 |
| 12.1 Supported languages — Confirmed | FR-LANG-001 to FR-LANG-003 | — |
| 12.2 Rajasthani varieties to evaluate — Requires Validation | FR-CALL-008, FR-VOICE-010, FR-LANG-003, FR-LANG-004, FR-LANG-008, FR-LANG-010, FR-LANG-011, FR-ERROR-003 | BR-015 |
| 12.3 Language principles | FR-VOICE-001, FR-VOICE-009, FR-LANG-005 to FR-LANG-007, FR-LANG-009, FR-LANG-011, FR-DOC-002, FR-PIPE-027 | BR-015 |
| 13.1 Citizen interface — Voice phone assistant (Confirmed, first release) | FR-CALL-001 to FR-CALL-010, FR-CALL-013, FR-VOICE-001 to FR-VOICE-004, FR-VOICE-007, FR-VOICE-008, FR-LANG-005, FR-NEED-001 to FR-NEED-003, FR-DISC-001, FR-DISC-007, FR-DISC-009, FR-ELIG-001, FR-BENEFIT-001, FR-DOC-001, FR-APPLY-001, FR-CASE-010, FR-RECORD-001, FR-RECORD-002, FR-WA-004, FR-ERROR-001 to FR-ERROR-003, FR-ERROR-007 | — |
| 13.2 Admin interface — Centralized admin website (Confirmed, first release) | FR-SOURCE-001, FR-SOURCE-008, FR-VERIFY-001, FR-VERIFY-002, FR-CASE-010, FR-CASE-012, FR-CASE-013, FR-RECORD-006, FR-RECORD-007, FR-RECORD-015, FR-AUTH-001 to FR-AUTH-003, FR-AUTH-005, FR-AUTH-006, FR-ADMIN-001 to FR-ADMIN-004, FR-ADMIN-006 to FR-ADMIN-009, FR-SCHEME-001 to FR-SCHEME-006, FR-SCHEME-011 to FR-SCHEME-016, FR-SCHEME-020, FR-CASEADM-001 to FR-CASEADM-003, FR-ERROR-005, FR-PIPE-001, FR-PIPE-002, FR-PIPE-005, FR-PIPE-006, FR-PIPE-010, FR-PIPE-013, FR-PIPE-018, FR-PIPE-021, FR-PIPE-022, FR-PIPE-024, FR-PIPE-032, FR-PIPE-034, FR-PIPE-042 to FR-PIPE-048, FR-PIPE-051, FR-PIPE-052, FR-PIPE-054 to FR-PIPE-068 | BR-019, BR-028, BR-030, BR-039 |
| 13.3 WhatsApp — primary channel (Confirmed, first release) | FR-CASE-011, FR-WA-001 to FR-WA-013, FR-NOTIFY-004, FR-ERROR-009 | — |
| 13.4 Phone number and accessibility — Proposed | FR-CALL-014 | BR-021 |
| 14.1 Summary | FR-CALL-001, FR-CALL-011, FR-LANG-001 to FR-LANG-003, FR-NEED-005, FR-APPLY-007, FR-CASE-001, FR-AUTH-006 | BR-008, BR-016 |
| 14.2 First-release sector — Education and Scholarships (Confirmed) | FR-NEED-002, FR-DISC-001, FR-BENEFIT-001, FR-BENEFIT-003, FR-DOC-001, FR-SCHEME-001, FR-SCHEME-022, FR-PIPE-019, FR-PIPE-024 | BR-002 |
| 14.3 Scheme selection principles — Proposed process | FR-DISC-008, FR-SOURCE-006, FR-SOURCE-010, FR-SCHEME-007, FR-SCHEME-010, FR-PIPE-005, FR-PIPE-012, FR-PIPE-019, FR-PIPE-021, FR-PIPE-025, FR-PIPE-028, FR-PIPE-033, FR-PIPE-049, FR-PIPE-068 | — |
| 14.4 Measuring first-release success — Proposed | FR-VERIFY-003, FR-SCHEME-017, FR-SCHEME-023, FR-ERROR-007, FR-PIPE-031, FR-PIPE-064 | — |
| 15.1 Later-release sectors — Confirmed | FR-CALL-011, FR-NEED-005 | BR-002 |
| 16.1 Citizens (first release) | FR-NEED-006, FR-CONSENT-009, FR-CONSENT-010, FR-CONSENT-012, FR-CONSENT-014 | BR-042 |
| 17.1 AI-operated service — Confirmed | FR-CALL-015, FR-WA-011, FR-WA-012 | BR-050 |
| 17.2 When the assistant cannot answer reliably — Confirmed | FR-CALL-009, FR-CALL-012, FR-CALL-015, FR-VOICE-005, FR-VOICE-010, FR-VOICE-011, FR-NEED-004, FR-ELIG-006, FR-WA-012 | BR-050 |
| 17.3 Callback-based model — Withdrawn | None; the former requirements are withdrawn | — |
| 17.4 Limitations | FR-CALL-002 | BR-050 |
| 18.1 Concept — Confirmed | FR-DOC-004, FR-CASE-001, FR-CASE-002, FR-CASE-014, FR-ERROR-008 | — |
| 18.2 Potential contents — Proposed | FR-ELIG-002, FR-ELIG-005, FR-DOC-004, FR-DOC-005, FR-CASE-002 to FR-CASE-008, FR-CASE-013, FR-RECORD-005, FR-ADMIN-006, FR-CASEADM-003 | — |
| 18.3 Delivery to the citizen — Confirmed | FR-CASE-010, FR-CASE-011, FR-CASE-016, FR-WA-001, FR-WA-002, FR-WA-013, FR-NOTIFY-003, FR-NOTIFY-005, FR-NOTIFY-006, FR-ERROR-009 | — |
| 18.4 What the Case File is and is not | FR-DOC-007, FR-CASE-015, FR-CASE-016 | BR-013 |
| 19 Citizen Records and Privacy Principles | FR-CASE-001, FR-RECORD-001, FR-RECORD-002, FR-RECORD-005, FR-RECORD-007, FR-CONSENT-002, FR-ERROR-008 | BR-011 |
| 19.1 Privacy principles | FR-CASE-012, FR-RECORD-006, FR-RECORD-008, FR-RECORD-009, FR-RECORD-011 to FR-RECORD-015, FR-RECORD-017, FR-RECORD-018, FR-RECORD-020 to FR-RECORD-022, FR-WA-010, FR-AUTH-001 to FR-AUTH-005, FR-ADMIN-008, FR-ADMIN-009, FR-CONSENT-001, FR-CONSENT-002, FR-CONSENT-004, FR-CONSENT-007 to FR-CONSENT-013, FR-CONSENT-015 to FR-CONSENT-021, FR-NOTIFY-006, FR-PIPE-054, FR-PIPE-057 | BR-011, BR-012, BR-019, BR-039, BR-040, BR-041, BR-042, BR-043, BR-045, BR-046 |
| 19.2 Disclosure and consent — Disclosure Confirmed; consent approach Proposed | FR-CALL-005, FR-CALL-013, FR-CASE-014, FR-RECORD-020, FR-WA-007, FR-CONSENT-001 to FR-CONSENT-006, FR-CONSENT-011, FR-CONSENT-016, FR-CONSENT-017, FR-CONSENT-021, FR-NOTIFY-004 | BR-011, BR-040, BR-051 |
| 19.3 Caller recognition — Proposed | FR-CALL-010, FR-RECORD-003, FR-RECORD-004, FR-RECORD-011 to FR-RECORD-014, FR-CONSENT-005 | BR-018, BR-043 |
| 19.4 Retention | FR-RECORD-008, FR-RECORD-010, FR-RECORD-016, FR-RECORD-017, FR-RECORD-021, FR-RECORD-023, FR-CASEADM-002, FR-CONSENT-018, FR-CONSENT-019 | BR-017, BR-044, BR-045 |
| 19.5 Legal, privacy and governance review — Requires Validation | FR-RECORD-019 to FR-RECORD-023, FR-CONSENT-007, FR-CONSENT-009, FR-CONSENT-011, FR-CONSENT-013 to FR-CONSENT-015, FR-CONSENT-018, FR-CONSENT-020, FR-PIPE-007 | BR-024, BR-041, BR-042, BR-044, BR-046 |
| 20.1 Principles | FR-CALL-012, FR-CALL-013, FR-VOICE-005, FR-VOICE-006, FR-VOICE-011, FR-NEED-004, FR-DISC-003, FR-DISC-006, FR-DISC-008 to FR-DISC-011, FR-ELIG-006 to FR-ELIG-008, FR-BENEFIT-002 to FR-BENEFIT-005, FR-DOC-006, FR-APPLY-003, FR-APPLY-006 to FR-APPLY-008, FR-SOURCE-001 to FR-SOURCE-010, FR-VERIFY-001 to FR-VERIFY-003, FR-VERIFY-006, FR-VERIFY-007, FR-VERIFY-009, FR-WA-012, FR-ADMIN-007, FR-SCHEME-004 to FR-SCHEME-010, FR-SCHEME-015 to FR-SCHEME-017, FR-SCHEME-019 to FR-SCHEME-023, FR-ERROR-004 to FR-ERROR-006, FR-ERROR-010, FR-PIPE-001, FR-PIPE-003, FR-PIPE-004, FR-PIPE-006 to FR-PIPE-009, FR-PIPE-011, FR-PIPE-016 to FR-PIPE-018, FR-PIPE-020, FR-PIPE-022, FR-PIPE-023, FR-PIPE-026 to FR-PIPE-032, FR-PIPE-034 to FR-PIPE-042, FR-PIPE-047, FR-PIPE-049, FR-PIPE-050, FR-PIPE-052, FR-PIPE-053, FR-PIPE-056, FR-PIPE-058 | BR-004, BR-005, BR-006, BR-007, BR-010, BR-020, BR-022, BR-025, BR-026, BR-027, BR-028, BR-029, BR-030, BR-031, BR-032, BR-033, BR-034, BR-035, BR-036, BR-037, BR-038, BR-047, BR-048, BR-049 |
| 20.2 Source hierarchy — Proposed | FR-PIPE-002, FR-PIPE-068 | BR-023 |
| 20.3 Conflicting sources — Proposed procedure | FR-VERIFY-007, FR-VERIFY-008, FR-SCHEME-009, FR-ERROR-006, FR-PIPE-030, FR-PIPE-037, FR-PIPE-046 | BR-007 |
| 20.4 Reverification — Proposed | FR-DISC-003, FR-BENEFIT-005, FR-APPLY-004, FR-APPLY-006, FR-APPLY-008, FR-SOURCE-007, FR-SOURCE-009, FR-VERIFY-004 to FR-VERIFY-006, FR-SCHEME-008, FR-SCHEME-012, FR-SCHEME-013, FR-SCHEME-018, FR-SCHEME-019, FR-SCHEME-021, FR-PIPE-011 to FR-PIPE-017, FR-PIPE-026, FR-PIPE-035, FR-PIPE-036, FR-PIPE-051, FR-PIPE-064, FR-PIPE-067 | BR-022, BR-033, BR-034, BR-035, BR-037, BR-047, BR-049 |
| 20.5 Government authority | FR-CALL-004 | BR-009 |
| 21.1 Intended characteristics | FR-DOC-005 | — |
| 22.2 For the project owner and future administrators | FR-SOURCE-005, FR-ADMIN-002, FR-ADMIN-006, FR-PIPE-040, FR-PIPE-053, FR-PIPE-055, FR-PIPE-063, FR-PIPE-066 | — |
| 23 Product Principles | FR-CALL-011, FR-VOICE-008, FR-VOICE-009, FR-LANG-010, FR-DISC-006, FR-DISC-007, FR-DISC-010, FR-BENEFIT-004, FR-CONSENT-008, FR-ERROR-001, FR-ERROR-004, FR-ERROR-010 | BR-004, BR-016 |
| 24 Product Boundaries | FR-CALL-004, FR-ELIG-008, FR-DOC-007, FR-APPLY-007, FR-CASE-015, FR-PIPE-008 | BR-005, BR-008, BR-009, BR-010, BR-026 |
| 25.3 Glossary | FR-RECORD-002 | — |
| 26 Unresolved Decisions | FR-RECORD-004 | — |
| 26.1 Proposed decisions awaiting approval | FR-VERIFY-004, FR-RECORD-003, FR-WA-001 | — |
| 26.2 Decision record (DEC-001 to DEC-020) | FR-DISC-010, FR-CASE-016, FR-WA-011, FR-WA-013, FR-ADMIN-008, FR-SCHEME-010, FR-NOTIFY-003, FR-NOTIFY-005, FR-NOTIFY-006, FR-PIPE-025, FR-PIPE-042, FR-PIPE-047, FR-PIPE-049, FR-PIPE-050, FR-PIPE-052 to FR-PIPE-057 | BR-050 |

### 10.3 Vision content without a functional requirement

| Vision content | Reason |
|---|---|
| Sections 1 to 6, 9 (except the two information domains, BR-052), 10 and 22.1, 22.3, 22.4 | Identity, background, direction and value statements; they set context and not functions |
| 14.4 Success measures | The measures are suggestions and no targets exist. Functions to calculate them or to collect citizen satisfaction are not specified until OQ-013 is decided |
| 15 Future sectors and 11.3 expansion | Outside the first release |
| 16.2 and 13.2 future roles | Not first-release accounts |
| 25.1 and 25.2 Assumptions and constraints | Covered in Section 11 |

### 10.4 Administrative capability check

This check covers functions only. Page layout and navigation belong to a separate website specification.

| Capability | Requirements | Result |
|---|---|---|
| Dashboard and operational overview | FR-ADMIN-001, FR-ADMIN-006, FR-ADMIN-007 | Covered |
| Scheme catalogue browsing and searching | FR-ADMIN-002, FR-SCHEME-011 | Covered |
| Scheme detail inspection | FR-SCHEME-002, FR-SCHEME-020, FR-PIPE-040 | Covered; view by academic year added |
| Source registry management | FR-PIPE-001 to FR-PIPE-004, FR-PIPE-007, FR-SOURCE-007, FR-SOURCE-008, FR-SOURCE-010 | Covered; source status and moved links added |
| Data collection and pipeline monitoring | FR-PIPE-005, FR-PIPE-063, FR-PIPE-064, FR-PIPE-067, FR-PIPE-068 | Covered |
| Extraction and validation review | FR-PIPE-022, FR-PIPE-042 to FR-PIPE-045, FR-PIPE-065 | Covered |
| Pending review queue | FR-PIPE-046, FR-PIPE-066 | Covered |
| Approval and publishing controls | FR-PIPE-047 to FR-PIPE-049, FR-PIPE-052, FR-SCHEME-010 | Covered |
| Source conflict management | FR-VERIFY-007, FR-VERIFY-008, FR-SCHEME-009, FR-PIPE-037 | Covered |
| Scheme suspension and withdrawal | FR-SCHEME-012 to FR-SCHEME-016 | Gap closed in version 1.3 |
| Version history and comparison | FR-PIPE-053 to FR-PIPE-055 | Covered |
| Rollback of incorrect updates | FR-PIPE-056, FR-SCHEME-017, FR-SCHEME-023 | Covered; impact review added |
| Assistance record management | FR-CASEADM-001, FR-CASEADM-002, FR-RECORD-005 to FR-RECORD-008 | Covered |
| Case File management | FR-CASEADM-001, FR-CASEADM-003, FR-CASE-010, FR-CASE-012, FR-CASE-013 | Covered |
| Case File delivery monitoring | FR-WA-008, FR-ERROR-009 | Covered: failed and unknown deliveries are visible |
| Human-support and callback management | — | Withdrawn by DEC-001; not part of the product |
| Administrative audit history | FR-ADMIN-008, FR-PIPE-054, FR-PIPE-057, FR-RECORD-015 | Covered |

### 10.5 Traceability of the decisions of 17 December 2026

The journeys are in docs/USER_JOURNEYS.md, the NFRs in docs/NON_FUNCTIONAL_REQUIREMENTS.md, and SCI and EXT elements in docs/architecture/SYSTEM_CONTEXT.md.

| Decision | Requirements and rules | Journeys | NFRs | System Context | Still open |
|---|---|---|---|---|---|
| DEC-007 Two primary channels | FR-CALL-001, FR-WA-011, FR-WA-012 | CJ-01, CJ-07 | NFR-REL-004, NFR-INTER-002, NFR-LEGAL-003 | SCI-01, SCI-02, SCI-04, SCI-05 | OQ-004, OQ-010, OQ-052 |
| DEC-008 One name: Admin | FR-AUTH-006, BR-019 | AJ-01 to AJ-07 | NFR-SEC-001 | ACT-02 | OQ-024, OQ-050 |
| DEC-009 Collection by the Admin and with AI assistance | FR-PIPE-001, FR-PIPE-005, FR-PIPE-006, FR-PIPE-014, FR-PIPE-018, FR-PIPE-019, FR-PIPE-047, FR-PIPE-052, FR-PIPE-068 | AJ-02 to AJ-06 | NFR-DATA-001, NFR-DATA-006, NFR-LEGAL-004 | SCI-03, SCI-06, EXT-03 | OQ-029, OQ-030, OQ-031 |
| DEC-010 Separate information domains | FR-PIPE-023, FR-NEED-003, FR-CASE-003, FR-RECORD-001, FR-WA-011, BR-052 | CJ-02, CJ-03, CJ-07, AJ-03 | NFR-PRIV-011, NFR-DATA-006 | Section 9.1 | OQ-007, OQ-044, OQ-045 |
| DEC-011 Link-only applications | FR-APPLY-002, FR-APPLY-007, FR-WA-004, BR-008 | CJ-05, CJ-07 | NFR-INTER-003 | SCI-07, EXT-04 | OQ-022 |
| DEC-012 Disclosure | FR-CALL-013, FR-CONSENT-001, FR-WA-011, BR-051 | CJ-01, CJ-07 | NFR-PRIV-010, NFR-PRIV-006 | SCI-01, SCI-02 | OQ-006, OQ-019, OQ-045 |
| DEC-013 No human assistance in the long term | FR-CALL-015, BR-050 | CJ-08 | NFR-AI-004, NFR-AI-011 | ACT-02 | None |
| DEC-014 Case File by WhatsApp | FR-CASE-016, FR-NOTIFY-003, FR-WA-008, FR-WA-013 | CJ-06, CJ-07 | NFR-REL-008, NFR-PRIV-002 | SCI-02, SCI-04, EXT-01 | OQ-004, OQ-016, OQ-055 |
| DEC-015 Case File by SMS link | FR-CASE-016, FR-NOTIFY-003, FR-NOTIFY-005, FR-NOTIFY-006, FR-ERROR-009 | CJ-06 | NFR-SEC-013, NFR-REL-008, NFR-PRIV-003 | SCI-08, SCI-09, EXT-07 | OQ-053, OQ-054, OQ-055 |
| DEC-016 Mandatory Admin approval | FR-PIPE-047, FR-PIPE-049, FR-SCHEME-010, BR-029 | AJ-05 | NFR-DATA-002, NFR-DATA-006, NFR-DATA-007 | SCI-03, ACT-02 | OQ-032, OQ-033, OQ-051 |
| DEC-017 Approved information only, no automated approval | FR-PIPE-050, FR-PIPE-052, BR-030 | CJ-02, CJ-08, AJ-05 | NFR-DATA-006, NFR-AI-001, NFR-AI-002 | SCI-03, ACT-02 | OQ-032 |
| DEC-018 Controlled partial publication | FR-DISC-010, FR-PIPE-025, FR-PIPE-046, FR-PIPE-049, FR-SCHEME-016, BR-048 | CJ-02, CJ-08, AJ-05 | NFR-DATA-002, NFR-DATA-006 | SCI-03 | OQ-032 |
| DEC-019 Safeguards for the single Admin | FR-PIPE-042, FR-PIPE-047, FR-PIPE-053 to FR-PIPE-057, FR-ADMIN-008, BR-036, BR-039 | AJ-04, AJ-05, AJ-07 | NFR-DATA-007 | ACT-02 | OQ-033 |
| DEC-020 Approval and publication as two steps | FR-PIPE-047, FR-PIPE-050, FR-SCHEME-010, BR-029 | AJ-05 | NFR-DATA-006, NFR-DATA-007 | SCI-03 | OQ-051 |

---

## 11. Dependencies and External Constraints

No provider is selected or recommended here.

### 11.1 Confirmed constraints

| Constraint | Effect on requirements | Vision |
|---|---|---|
| Individual project with limited time, budget and administrative capacity | The service is operated by the AI assistant, and administration is limited to one Admin | 25.2 C1 |
| No government partnership, authorization or API access | Guidance ends at the official link; nothing is submitted (DEC-011) | 25.2 C2 |
| Rajasthan, and Education and Scholarships only | Other requests are declined | 25.2 C3 |
| Dependence on outside providers for telephony, AI, speech, WhatsApp and SMS | Failure behaviour is needed, and capability must be tested | 25.2 C4 |
| Legal and privacy review before real personal data is handled in a public pilot | Retention requirements cannot go live with real citizens before the review | 25.2 C5 |
| Government information changes | Verification and reverification are continuing work | 25.2 C6 |

### 11.2 Assumptions

| Assumption | If it proves false | Vision |
|---|---|---|
| Enough official scheme information can be found and verified | The catalogue may be too small to be useful | A1 |
| Hindi and English phone speech can be handled at usable quality | The voice channel, one of the two primary channels, is at risk | A2 |
| Some Rajasthani varieties can be supported | OQ-025 must be decided | A3 |
| Withdrawn by DEC-001: callback capacity | Not applicable | A4 |
| A suitable Indian phone number can be obtained | Citizens cannot call | A5 |
| WhatsApp Business messaging can be obtained | One of the two primary channels cannot be delivered, and DEC-004, DEC-006, DEC-007 and DEC-014 must be reconsidered. The voice service is not affected | A6 |
| Citizens will agree to records and summaries | Case Files and follow-up would be used less | A7 |

### 11.3 Dependencies requiring validation

| Dependency | What must be validated | Open question |
|---|---|---|
| Telephony provider | Call delivery, interruption support, recording defaults, obligations | OQ-010, OQ-026 |
| Speech capability | Quality by language and variety on phone audio | OQ-002, OQ-003 |
| WhatsApp access | Provider or integration method, business verification, templates, message types, document attachments, permission to message, delivery reporting | OQ-004 |
| SMS provider | Delivery, delivery status, messaging rules, data handling | OQ-053 |
| Case File link | Secure access, validity period, withdrawal of a link | OQ-054 |
| Government sources | Continued availability and clarity of published information | OQ-011, OQ-012, OQ-034 |
| Automated collection and extraction | Permission for each source; quality on real official documents | OQ-030, OQ-031 |
| Legal and privacy review | Consent, retention, children's information, provider data use, telecommunications | OQ-006, OQ-007, OQ-014, OQ-018, OQ-020, OQ-021, OQ-040 to OQ-046 |
| Providers that receive citizen information | What each one records, keeps, reuses and deletes | OQ-045 |

---

## 12. Out-of-Scope Functionalities

The following are excluded from the first release. The exclusions do not prevent later expansion, which would need its own approval and requirements.

| Excluded functionality | Reason | Vision |
|---|---|---|
| Healthcare schemes and services | Later sector | 15.1 |
| Social welfare schemes outside education and scholarships | Later sector | 15.1 |
| Identity and civil documentation assistance | Later sector. Naming such a document as a scheme requirement is still in scope | 15.1 |
| Coverage of other states or the whole country | Geography is limited to Rajasthan | 11.3 |
| Official eligibility decisions or approval of benefits | Only the responsible authority decides | 24 |
| Application submission, form filling or sign-in on government portals, and tracking of official applications | V1 is link-only (DEC-011) | 14.1, 24 |
| Integration with government systems | No authorization or access exists | 25.2 C2 |
| Guarantee of eligibility, approval or acceptance | Product boundary | 24 |
| Human support operators, human call handling, callbacks, escalation or handoff to a person, and live call transfer | Project-owner decisions DEC-001 and DEC-013. Also excluded from the long-term vision | 10, 17.1, 17.3, 26.2 |
| Voice notes, images and documents sent by citizens on WhatsApp | Not confirmed. Needs provider validation and a decision (OQ-052). Sending the Case File PDF to the citizen is in scope | 13.3 |
| Validation or verification of citizens' documents | Outside an informational service | 18.4, 24 |
| Data Manager, Scheme Reviewer and Auditor access | Possible future roles | 13.2 |
| Routine retention of full call audio | Confirmed intention not to retain it | 19.4 |
| Mandatory citizen accounts | Not required for basic assistance | 19.3 |
| A citizen website or mobile application | Not part of the vision's first-release interfaces | 13 |
| Substitute for official legal, medical or government decisions | Product boundary | 24 |
| Any other function not supported by the Project Vision | Scope control | 14.1 |

---

## 13. Open Questions and Unresolved Decisions

"Blocks first release" is a planning judgement for the project owner to confirm. The affected requirements are those that refer to the question.

### 13.1 Open questions register

| ID | Topic | Question | Why it matters | Affected requirements | Current status | Evidence or approval needed | Blocks first release |
|---|---|---|---|---|---|---|---|
| OQ-001 | Scheme catalogue | Which schemes are in the first-release catalogue? | Discovery and guidance cannot be tested without it. | FR-VOICE-003, FR-NEED-003, FR-DISC-001, FR-DISC-002, FR-DISC-006, FR-ELIG-001, FR-BENEFIT-001, FR-DOC-001, FR-APPLY-001, FR-SCHEME-001, FR-SCHEME-010 | Unresolved | Separate research and verification exercise; project-owner approval | Yes |
| OQ-002 | Speech capability | Which speech capability gives usable quality in Hindi, English and Rajasthani on phone calls? No speech provider is selected | Voice is one of the two primary channels. | FR-CALL-008, FR-VOICE-001, FR-VOICE-002, FR-VOICE-006, FR-VOICE-010, FR-LANG-001 to FR-LANG-003, FR-LANG-006 to FR-LANG-008, FR-LANG-011, FR-ERROR-003 | Requires Validation | Tests on phone audio; approved quality levels | Yes |
| OQ-003 | Rajasthani varieties | Which varieties reach usable quality, and how is that judged? | No variety may be claimed as supported without evidence. | FR-LANG-003, FR-LANG-004, FR-LANG-008 | Requires Validation | Evaluation with native speakers | Yes, for Rajasthani |
| OQ-004 | WhatsApp provider and capabilities | Which WhatsApp Business provider or integration method is used, and can it support conversations, the features in DEC-004 and the PDF attachment in DEC-014 under the platform rules? | Every WhatsApp requirement depends on it. | FR-RECORD-005, FR-WA-001 to FR-WA-013, FR-NOTIFY-004 | Requires Validation | Provider selection; access, verification, template, document and permission checks. The channel itself is decided (DEC-007) | No |
| OQ-005 | Support hours and capacity | When is human support available, and how many cases can be handled? | No longer applies: there is no human support for citizens. | None; the affected requirements are withdrawn or revised | Closed by DEC-001, 16 December 2026 | None | No |
| OQ-006 | Consent wording and mechanism | What exactly is the citizen told and asked, and what counts as valid consent? | Retention depends on it. | FR-CALL-004, FR-CALL-005, FR-CALL-013, FR-CASE-001, FR-CASE-014, FR-RECORD-001, FR-RECORD-023, FR-WA-007, FR-WA-011, FR-CONSENT-001 to FR-CONSENT-003, FR-CONSENT-005 to FR-CONSENT-007, FR-CONSENT-011, FR-CONSENT-016, FR-CONSENT-017, FR-NOTIFY-004 | Unresolved | Legal review; approved wording in each language | Yes, for real personal data |
| OQ-007 | Retention periods | How long is each record category kept, including consent and activity records? | Deletion and withdrawal cannot be completed without it. | FR-SOURCE-005, FR-VERIFY-006, FR-CASE-016, FR-RECORD-001, FR-RECORD-008, FR-RECORD-010, FR-RECORD-015, FR-RECORD-017, FR-RECORD-021, FR-ADMIN-008, FR-CONSENT-003, FR-CONSENT-007, FR-CONSENT-019 | Unresolved | Legal and privacy review; decision on P5 | Yes, for real personal data |
| OQ-008 | Caller recognition and verification | Is recognition approved, and how is a citizen verified? | A wrong approach could reveal personal information. | FR-CALL-010, FR-CASE-010, FR-CASE-012, FR-RECORD-003, FR-RECORD-004, FR-RECORD-007, FR-RECORD-008, FR-RECORD-011 to FR-RECORD-013, FR-CONSENT-006, FR-CONSENT-007 | Unresolved | Privacy review; decision on P4 | No; needed before any earlier record is disclosed |
| OQ-009 | Case File delivery | Which delivery method is approved? | Decided: PDF by WhatsApp attachment, or by an SMS link for voice-only citizens. | FR-DOC-005, FR-CASE-011, FR-WA-001, FR-WA-002, FR-NOTIFY-003, FR-NOTIFY-004, FR-ERROR-009 | Resolved for V1 by DEC-014 and DEC-015, 17 December 2026 | None. Details continue in OQ-004, OQ-053, OQ-054 and OQ-055 | No |
| OQ-010 | Phone number and charges | Which provider and number type are used, and what does a call cost? | Citizens cannot call without a number, and charges must be described accurately. | FR-CALL-001, FR-CALL-002, FR-CALL-014 | Unresolved | Provider confirmation; telecommunications review; decision on P7 | Yes |
| OQ-011 | Source-conflict procedure | How is a conflict resolved, and are citizens told both versions? | The vision proposes steps but lists the procedure as unresolved. | FR-ELIG-006, FR-SOURCE-006, FR-VERIFY-007, FR-VERIFY-008, FR-ADMIN-006, FR-SCHEME-009, FR-ERROR-006, FR-PIPE-030, FR-PIPE-037, FR-PIPE-046 | Unresolved | Project-owner decision | Yes |
| OQ-012 | Reverification policy | What review interval applies, and how is overdue information treated? | It decides when guidance must be qualified. | FR-DISC-003, FR-DISC-008, FR-BENEFIT-005, FR-APPLY-004, FR-APPLY-006, FR-APPLY-008, FR-VERIFY-001, FR-VERIFY-003 to FR-VERIFY-005, FR-ADMIN-006, FR-ADMIN-007, FR-SCHEME-008, FR-SCHEME-010, FR-SCHEME-019, FR-PIPE-064 | Unresolved | Decision on P6; trial of the workload | Yes |
| OQ-013 | Numerical targets | What targets and baseline method apply to the suggested measures? | Success cannot be judged without them. No targets are assumed here. | FR-ADMIN-001 | Unresolved | Baseline testing | No |
| OQ-014 | Legal and privacy review | Which legal and privacy obligations apply, and do these requirements meet them? | The vision makes this a prerequisite for a public pilot. | FR-CALL-005, FR-RECORD-004, FR-RECORD-007, FR-RECORD-008, FR-RECORD-010, FR-RECORD-020, FR-RECORD-021, FR-WA-010, FR-WA-013, FR-CONSENT-001, FR-CONSENT-002, FR-CONSENT-006 to FR-CONSENT-008, FR-CONSENT-017, FR-CONSENT-018, FR-NOTIFY-003, FR-NOTIFY-005 | Requires Validation | Qualified review of vision Section 19.5 | Yes, before a public pilot |
| OQ-015 | Human-assistance model | Is the callback model approved, including request statuses and contact attempts? | No longer applies: there is no human support for citizens. | None; the affected requirements are withdrawn or revised | Closed by DEC-001, 16 December 2026 | None | No |
| OQ-016 | Case File contents | Which contents, lifecycle and reference number are approved? | The vision leaves them to later specification. | FR-CASE-001, FR-CASE-003 to FR-CASE-008, FR-CASE-010 to FR-CASE-013, FR-CASE-016, FR-WA-010, FR-CASEADM-001, FR-CASEADM-003 | Proposed | Project-owner decision; privacy review | Yes, for contents |
| OQ-017 | Assistance record and Case File | How do the assistance record and the Case File relate, and when is each created? | The vision describes both without a clear boundary, so there is a risk of duplicate data and retention rules. | FR-CASE-001, FR-CASE-002, FR-RECORD-001, FR-RECORD-002, FR-ERROR-007 | Unresolved | Project-owner decision | Yes |
| OQ-018 | Information about another person or a child | What may a parent or other caller provide about a student, and what consent applies? | Families are target users and students may be children. The vision does not address this. | FR-NEED-003, FR-NEED-006, FR-ELIG-001, FR-CONSENT-001, FR-CONSENT-002, FR-CONSENT-009 to FR-CONSENT-011, FR-CONSENT-014, FR-CONSENT-015 | Unresolved | Legal review | Yes, for real personal data |
| OQ-019 | Order of notices and language choice | Are notices given before or after language choice, and in which language is the opening? | The vision places notices first, when the language is not yet known. | FR-CALL-003 to FR-CALL-005, FR-CALL-013, FR-LANG-005 | Unresolved | Project-owner decision; testing with callers | Yes |
| OQ-020 | Data without consent | What minimum operational information may be kept when consent is refused or a call drops? | Operation and proof of refusal may need some data, while refusal must be respected. | FR-CALL-005, FR-CALL-010, FR-CASE-014, FR-RECORD-015, FR-RECORD-018, FR-CONSENT-003, FR-CONSENT-004, FR-CONSENT-016, FR-CONSENT-018, FR-ERROR-003 | Unresolved | Legal and privacy review | Yes, for real personal data |
| OQ-021 | Automated assistant and provider disclosure | Are citizens told that the assistant is automated and that outside providers may process their speech? | Decided: they are told both, and that their information is processed to help them. | FR-CALL-013, FR-RECORD-010, FR-RECORD-019, FR-RECORD-023, FR-WA-011, FR-CONSENT-001 | Resolved at product level by DEC-012, 17 December 2026 | Wording and consent continue in OQ-006, verified provider facts in OQ-045 | No; OQ-006 and OQ-045 do |
| OQ-022 | Sharing links on a voice call | How is an official link given when no written channel is approved? | The vision says links are shared through supported channels. WhatsApp can carry links, and the Case File PDF may contain them, but nothing covers a voice-only citizen who wants only a link. | FR-DISC-009, FR-DOC-005, FR-APPLY-002, FR-WA-004 | Unresolved | Project-owner decision; testing with callers | No |
| OQ-023 | Approval of proposed clarifications | Which proposed clarifications in Section 9.4 are approved? | They go beyond the vision's direct wording. | FR-CALL-002, FR-CALL-004, FR-CALL-007 to FR-CALL-010, FR-VOICE-006 to FR-VOICE-009, FR-NEED-006, FR-DISC-007, FR-DOC-004, FR-SOURCE-006, FR-VERIFY-006, FR-CASE-013, FR-AUTH-002 to FR-AUTH-004, FR-ADMIN-006, FR-ADMIN-007, FR-SCHEME-006, FR-SCHEME-011, FR-CONSENT-007, FR-ERROR-001 to FR-ERROR-003, FR-ERROR-005, FR-ERROR-007 to FR-ERROR-009 | Proposed | Project-owner decision on each | Yes, for those wanted in the first release |
| OQ-024 | Managing authorized user access | What does this vision responsibility mean while there is only one Admin? | It could be read as a function for creating users, which the single-user decision excludes. | FR-RECORD-007, FR-AUTH-006, FR-ADMIN-008 | Unresolved | Project-owner decision | No |
| OQ-025 | Rajasthani without a validated variety | What is released if no variety reaches usable quality? | Rajasthani is confirmed scope, but quality is not assured. | FR-LANG-003, FR-LANG-010 | Unresolved | Project-owner decision after OQ-003 | Yes, for Rajasthani |
| OQ-026 | Availability of the phone assistant | At what hours does the assistant answer, and what can callers hear when it does not? | The vision gives no operating hours for the assistant. They depend on the AI service and its providers, not on a person's working hours. | FR-CALL-001, FR-CALL-002, FR-ERROR-001 | Unresolved | Project-owner decision; provider confirmation | Yes |
| OQ-027 | Approval of the Project Vision | Is the Project Vision approved? | Decided: Version 1.10 was approved by the project owner on 19 December 2026. | All requirements | Resolved, 19 December 2026 | None | No |
| OQ-028 | Conversation limits | What waiting periods, retry limits and group sizes apply? | The related requirements cannot be fully tested without them. | FR-CALL-007 to FR-CALL-009, FR-VOICE-010, FR-VOICE-011, FR-DISC-007, FR-RECORD-012, FR-ERROR-002, FR-ERROR-003 | Unresolved | Testing with callers; project-owner decision | Yes |
| OQ-029 | Approval of the Scheme Data Pipeline | Is the detailed pipeline area approved, and which of its requirements belong to the first release? | DEC-009 confirms Admin-led and AI-assisted collection with Admin approval, DEC-016 makes approval before publication mandatory, and DEC-017 confirms FR-PIPE-050 and FR-PIPE-052. The other individual requirements are not approved. | FR-PIPE-001 to FR-PIPE-024, FR-PIPE-026 to FR-PIPE-041, FR-PIPE-043 to FR-PIPE-046, FR-PIPE-048, FR-PIPE-051, FR-PIPE-058 to FR-PIPE-068 | Proposed | Project-owner decision on Section 6.23 | Yes, for the review and approval requirements |
| OQ-030 | Official sources and automated access | Which official sources are used, for which of them is automated access permitted and by which method, who decides that, and must it be ready for the start of V1? | That AI may assist is decided (DEC-009). Public websites may restrict automated access, and no API or database access is assumed. | FR-SOURCE-009, FR-PIPE-006 to FR-PIPE-008, FR-PIPE-014, FR-PIPE-029, FR-PIPE-068 | Requires Validation | Review of each source's conditions of use; legal review where they are unclear | No; manual collection is possible |
| OQ-031 | Formats and extraction quality | Which document formats and languages are supported, and what extraction and text-recognition quality is acceptable? | Poor extraction increases review work and the risk of errors. | FR-PIPE-005, FR-PIPE-010, FR-PIPE-015, FR-PIPE-018 to FR-PIPE-021, FR-PIPE-027, FR-PIPE-030, FR-PIPE-031, FR-PIPE-033, FR-PIPE-039, FR-PIPE-045 | Requires Validation | Tests on real official documents in Hindi and English | No; manual entry is possible |
| OQ-032 | Publication conditions | Which parts are mandatory, which checks may be overridden, and may a scheme be published with some details unconfirmed? | Decided: controlled partial publication is allowed under eight conditions (DEC-018). This product-level decision stays confirmed and is not reopened. Four detailed rules still need to be defined: (a) which scheme details are essential; (b) which details affect eligibility; (c) whether any check may be overridden, and under which conditions; (d) the exact contents of the Admin review checklist. | FR-DISC-010, FR-SCHEME-016, FR-PIPE-024, FR-PIPE-025, FR-PIPE-028, FR-PIPE-046, FR-PIPE-047, FR-PIPE-049, FR-PIPE-050 | Resolved at product-decision level by DEC-018, 19 December 2026 | Detailed rules to be defined in the requirements after the catalogue research | Yes, for the detailed rules |
| OQ-033 | One person reviewing and approving | Is a further safeguard needed when the same person collects, reviews and approves information? | Decided: no second human approver in V1; compensating safeguards instead (DEC-019). | FR-ADMIN-008, FR-PIPE-042, FR-PIPE-047, FR-PIPE-053 to FR-PIPE-057 | Resolved for V1 by DEC-019, 19 December 2026 | Further safeguards in the detailed security and requirements design | No |
| OQ-034 | Change checks and doubtful information | How often are sources checked, and how is a published detail treated between detecting a possible change and reviewing it, or while its source is unreachable? | Citizens could otherwise receive information that is already known to be doubtful. | FR-SOURCE-007, FR-SOURCE-009, FR-PIPE-011, FR-PIPE-013 to FR-PIPE-017, FR-PIPE-051, FR-PIPE-067 | Unresolved | Project-owner decision together with OQ-012 | Yes |
| OQ-035 | Citizens affected by incorrect guidance | What is done when citizens or Case Files already received information that is later found to be wrong? | A rollback corrects only future guidance. | FR-SCHEME-017, FR-SCHEME-023, FR-PIPE-056 | Unresolved | Project-owner decision; privacy review of any renewed contact | No; decide before a public pilot |
| OQ-036 | Processing and retry limits | How many attempts are allowed, how long may a job run, and how many source failures lead to manual review? | The related requirements cannot be fully tested without these values. | FR-PIPE-006, FR-PIPE-011, FR-PIPE-014, FR-PIPE-022, FR-PIPE-045, FR-PIPE-059, FR-PIPE-061 | Unresolved | Measurement with real sources; project-owner decision | No |
| OQ-037 | Keeping source copies and versions | May copies of official documents be kept, and how long are copies, versions and history entries retained? | Traceability needs evidence, but copying and retention may be subject to conditions. | FR-SCHEME-013, FR-PIPE-009, FR-PIPE-023, FR-PIPE-040, FR-PIPE-053, FR-PIPE-057 | Unresolved | Review of conditions of use; project-owner decision | No; decide before a public pilot |
| OQ-038 | Current academic year | How is the current academic year determined, and how are schemes treated while new-year information is not yet published? | Year-specific guidance could otherwise be wrong during the changeover. | FR-BENEFIT-005, FR-APPLY-004, FR-APPLY-008, FR-SCHEME-018, FR-SCHEME-020 to FR-SCHEME-022, FR-PIPE-026, FR-PIPE-036 | Unresolved | Project-owner decision after the catalogue research | Yes |
| OQ-039 | Personal information in official documents | How are official documents handled when they contain personal information, such as merit or beneficiary lists? | Collecting them could bring citizens' information into the catalogue without need or consent. | FR-PIPE-005, FR-PIPE-006, FR-PIPE-018 | Unresolved | Privacy review; project-owner decision | Yes, before such documents are collected |
| OQ-040 | Guardian authority and child participation | Which adults may consent for a minor, how is their authority established by phone, must the child take part, and do the rules differ by purpose? | Retention and Case Files for children depend on it. | FR-NEED-006, FR-RECORD-014, FR-CONSENT-009, FR-CONSENT-011 to FR-CONSENT-013, FR-CONSENT-015 | Unresolved | Legal and privacy review; project-owner decision | Yes, for minors' personal data |
| OQ-041 | Minors who call alone | What may be offered to a student who is a minor and calls without a parent or guardian, and how are uncertain cases treated? | Students are the main target group, and some will be minors. | FR-CONSENT-014 | Unresolved | Legal and privacy review; project-owner decision | Yes, for minors' personal data |
| OQ-042 | Effects of withdrawal | What happens to existing records, Case Files, open data requests and information shared with providers when consent is withdrawn? | Stopping future use is clear, but treatment of past information is not. | FR-CONSENT-007, FR-CONSENT-019 to FR-CONSENT-021 | Unresolved | Legal and privacy review; project-owner decision | Yes, for real personal data |
| OQ-043 | Representatives and sensitive information | May another person be authorised to access a record, which information is sensitive, and what additional verification does it need? | Verification strength should match the risk. | FR-CASE-012, FR-RECORD-004, FR-RECORD-011, FR-RECORD-013, FR-RECORD-014 | Unresolved | Privacy review; project-owner decision | No; needed before any earlier record is disclosed |
| OQ-044 | Temporary audio, transcripts and logs | How long are temporary audio and logs kept, and is any transcript retention justified? | The vision covers audio, call details and summaries, but not these items. | FR-RECORD-010, FR-RECORD-016 to FR-RECORD-018, FR-CONSENT-018 | Unresolved | Technical verification; legal and privacy review | Yes, for real personal data |
| OQ-045 | Provider data handling | What do the telephony, speech, AI and messaging providers record, retain, reuse and delete? | Notices and withdrawal cannot be accurate without verified facts. | FR-CALL-013, FR-RECORD-008, FR-RECORD-010, FR-RECORD-016, FR-RECORD-019, FR-RECORD-023, FR-CONSENT-001, FR-CONSENT-020 | Requires Validation | Contract terms and technical settings of each selected provider | Yes, for real personal data |
| OQ-046 | Citizen data requests | By which route, with what response time, on what grounds and with what further review are access, correction and deletion requests handled, and how does the outcome reach the citizen without a call from a person? | Citizens need a workable route, and refusals need a proper basis. | FR-RECORD-007, FR-RECORD-008, FR-RECORD-020 to FR-RECORD-022, FR-ADMIN-009, FR-CONSENT-006, FR-CONSENT-021 | Unresolved | Legal and privacy review; project-owner decision | Yes, for real personal data |
| OQ-047 | Approval of added privacy requirements | Are the privacy requirements added in version 1.2 approved? | They go beyond the vision's direct wording, although they support its privacy principles. | FR-RECORD-011 to FR-RECORD-023, FR-ADMIN-009, FR-CONSENT-009 to FR-CONSENT-021 | Proposed | Project-owner decision, together with legal and privacy review | Yes, for real personal data |
| OQ-048 | Scheme status definitions | Are the proposed meanings of suspended, inactive and withdrawn approved, and what exactly are citizens told in each case? | The vision mentions open, suspended, withdrawn and closed schemes without defining them. | FR-DISC-003, FR-DISC-011, FR-SCHEME-012 to FR-SCHEME-015, FR-SCHEME-022 | Proposed | Project-owner decision | Yes |
| OQ-049 | Approval of lifecycle additions, priorities and staging | Are the lifecycle requirements added in version 1.3, the proposed priority changes and the proposed stages approved? | They guide later planning but are not part of the vision. | FR-DISC-011, FR-APPLY-008, FR-SOURCE-007 to FR-SOURCE-010, FR-SCHEME-012 to FR-SCHEME-023 | Proposed | Project-owner decision | Yes, for those wanted in the first release |
| OQ-050 | Recovery of the Admin's access | How does the only Admin regain access safely after losing it? | One account gives access to everything. Loss would stop administration, and a weak recovery route could open the system to others. | FR-AUTH-002 | Unresolved | Project-owner decision with security advice, together with ND-04 in the NFR | Yes, before real personal data |
| OQ-051 | Approval and release | Are approval (FR-PIPE-047) and release to the assistant (FR-SCHEME-010) one action or two? | Decided: two separate Admin steps; approval never publishes automatically (DEC-020). | FR-SCHEME-010, FR-PIPE-047 | Resolved for V1 by DEC-020, 19 December 2026 | None | No |
| OQ-052 | WhatsApp conversations | How does a WhatsApp conversation work in detail: wording of the notice, consent, languages, sensitive details, received voice notes and files, link with a call, and end of a conversation? | Citizens may write personal details to an outside platform, and some of them are minors. Written messages also remain on the citizen's phone. | FR-WA-007, FR-WA-009, FR-WA-010, FR-WA-011, FR-WA-012 | Partially resolved: conversations, the disclosure and their place as a primary channel are decided (DEC-006, DEC-007, DEC-012); details Unresolved | Project-owner decision; legal and privacy review; provider validation | No, the phone service may start first (DEC-005) |
| OQ-053 | SMS provider | Which SMS provider is used, and what delivery status, messaging rules and data handling apply? | The Case File link for voice-only citizens depends on it. | FR-NOTIFY-005, FR-ERROR-009 | Unresolved | Provider selection in a later architecture stage; legal review of messaging rules | No; needed before Case File delivery by SMS |
| OQ-054 | Case File link security | How is the link protected: validity period, access check, document authorization, withdrawal, renewal and behaviour after a failed delivery? | The PDF contains personal information, and a phone may be shared or an SMS forwarded. | FR-CASE-012, FR-AUTH-005, FR-NOTIFY-005, FR-NOTIFY-006, FR-ERROR-009 | Unresolved | Security architecture; privacy review; project-owner decision | Yes, for real personal data |
| OQ-055 | Case File delivery in special cases | Which route applies to a caller who also uses WhatsApp, what is offered to a citizen who cannot open a link or a PDF, and is a WhatsApp summary still needed beside the PDF? | DEC-014 and DEC-015 cover WhatsApp users and voice-only citizens. Citizens with a basic phone may receive an SMS but not be able to open the link. | FR-WA-001, FR-WA-013, FR-NOTIFY-003, FR-NOTIFY-005 | Unresolved | Project-owner decision; testing with users | No |

### 13.2 Privacy decisions register

This register adds risk, ownership and gating to the privacy-related questions above. The question and the reason it matters are repeated so that the register can be read on its own.

**Privacy readiness: not ready for public use.** Essential decisions on consent, retention, identity verification and minors are open. No real citizens' personal information may be handled in a public pilot until they are resolved and reviewed (BR-024).

| ID | Question | Why it matters | Risk if left unresolved | Decision owner | Legal or privacy review needed | Blocks |
|---|---|---|---|---|---|---|
| OQ-006 | What exactly is the citizen told and asked, and what counts as valid consent? | Retention depends on it. | Consent may be invalid, or citizens may not understand it | Project owner | Yes | Public pilot |
| OQ-007 | How long is each record category kept, including consent and activity records? | Deletion and withdrawal cannot be completed without it. | Information is kept too long, or deleted too early | Project owner | Yes | Public pilot |
| OQ-008 | Is recognition approved, and how is a citizen verified? | A wrong approach could reveal personal information. | Personal information is revealed to the wrong person | Project owner | Yes | Later feature: access to earlier records |
| OQ-014 | Which legal and privacy obligations apply, and do these requirements meet them? | The vision makes this a prerequisite for a public pilot. | The service could handle personal data unlawfully | Project owner | Yes | Public pilot |
| OQ-018 | What may a parent or other caller provide about a student, and what consent applies? | Families are target users and students may be children. The vision does not address this. | Excessive or unauthorised information about another person is kept | Project owner | Yes | Public pilot |
| OQ-020 | What minimum operational information may be kept when consent is refused or a call drops? | Operation and proof of refusal may need some data, while refusal must be respected. | A hidden record is created despite refusal, or a refusal cannot be shown | Project owner | Yes | Public pilot |
| OQ-021 | Are citizens told that the assistant is automated and that outside providers may process their speech? | Decided by DEC-012: they are told both. | None at product level. The wording and provider facts stay open (OQ-006, OQ-045) | Project owner | Yes, for the wording | See OQ-006 and OQ-045 |
| OQ-035 | What is done when citizens or Case Files already received information that is later found to be wrong? | A rollback corrects only future guidance. | Citizens act on wrong guidance, or are contacted without a basis | Project owner | Yes | Public pilot |
| OQ-037 | May copies of official documents be kept, and how long are copies, versions and history entries retained? | Traceability needs evidence, but copying and retention may be subject to conditions. | Source copies or histories are kept without a basis | Project owner | Partly; conditions of use and any personal information | Public pilot |
| OQ-039 | How are official documents handled when they contain personal information, such as merit or beneficiary lists? | Collecting them could bring citizens' information into the catalogue without need or consent. | Information about students named in official lists is collected without need | Project owner | Yes | Collecting documents that contain such lists |
| OQ-040 | Which adults may consent for a minor, how is their authority established by phone, must the child take part, and do the rules differ by purpose? | Retention and Case Files for children depend on it. | A child's information is kept on the word of an unauthorised person | Project owner | Yes | Public pilot, if minors' information is retained or used for contact |
| OQ-041 | What may be offered to a student who is a minor and calls without a parent or guardian, and how are uncertain cases treated? | Students are the main target group, and some will be minors. | Students are turned away, or children's information is collected improperly | Project owner | Yes | Public pilot |
| OQ-042 | What happens to existing records, Case Files, open data requests and information shared with providers when consent is withdrawn? | Stopping future use is clear, but treatment of past information is not. | Information continues to be used or held after withdrawal | Project owner | Yes | Public pilot |
| OQ-043 | May another person be authorised to access a record, which information is sensitive, and what additional verification does it need? | Verification strength should match the risk. | Relatives or intermediaries obtain sensitive information | Project owner | Yes | Later feature: access to earlier records |
| OQ-044 | How long are temporary audio and logs kept, and is any transcript retention justified? | The vision covers audio, call details and summaries, but not these items. | Transcripts or logs become an undeclared recording | Project owner | Yes | Public pilot |
| OQ-045 | What do the telephony, speech, AI and messaging providers record, retain, reuse and delete? | Notices and withdrawal cannot be accurate without verified facts. | Citizens receive false assurance about deletion or recording | Project owner | Yes | Public pilot |
| OQ-046 | By which route, with what response time, on what grounds and with what further review are access, correction and deletion requests handled, and how does the outcome reach the citizen without a call from a person? | Citizens need a workable route, and refusals need a proper basis. | Citizens cannot exercise choices over their information | Project owner | Yes | Public pilot |
| OQ-047 | Are the privacy requirements added in version 1.2 approved? | They go beyond the vision's direct wording, although they support its privacy principles. | Privacy behaviour is built without an approved basis | Project owner | Yes | Public pilot |
| OQ-052 | Which sensitive details may be asked for in a WhatsApp conversation, and how are received files treated? | Messages pass through an outside platform and stay on the citizen's phone. | Sensitive details are exposed or collected without need | Project owner | Yes | Public pilot of WhatsApp |
| OQ-053 | What does the SMS provider receive, record and keep? | It receives the phone number and the link. | The link or the number is kept or seen by others | Project owner | Yes | Case File delivery by SMS |
| OQ-054 | How is a Case File link protected? | The PDF contains personal information. | Someone else opens a citizen's Case File | Project owner | Yes | Case File delivery by SMS |

### 13.3 Decision record

| ID | Decision | Status | Decided by | Date | Effect on this document |
|---|---|---|---|---|---|
| DEC-001 | No human operator or human handoff is included in JANSAHAAYAK's citizen assistance workflow. Citizen queries are handled directly by the AI voice assistant. The Super Admin is responsible only for administration and system/data management. | Confirmed | Project Owner | 16 December 2026 | 17 requirements, BR-014, WF-11 and the Human Support Provider actor withdrawn; FR-CALL-015, BR-050 and WF-34 added; OQ-005 and OQ-015 closed; OQ-026, OQ-040, OQ-042 and OQ-046 revised |
| DEC-002 | JANSAHAAYAK has exactly two human actors: the Citizen and the Admin (the Super Admin). The Admin researches, collects, reviews, verifies and approves scheme information; researcher and reviewer are not separate actors. The Admin does not answer or join citizen calls. The AI assistant is an internal system capability and not an actor. | Confirmed | Project Owner | 16 December 2026 | Section 4 clarified. No requirement, priority or status changed |
| DEC-003 | WhatsApp is part of V1 as a supporting channel for written information. The phone helpline remains the primary channel, and there is no conversational WhatsApp assistant. This does not decide which supporting features are included or that provider access is available. | Superseded in part by DEC-006 (conversations) and DEC-007 (primary channel). WhatsApp in V1 stays confirmed | Project Owner | 16 December 2026 | Sections 3, 4.6, 5, 6.15, 9.5, 11 and 13 updated. OQ-004 stays open for features and readiness. No requirement, priority or status changed |
| DEC-004 | All supporting WhatsApp features listed in Vision Section 13.3 belong to V1: assistance summaries, scheme information, official links, document checklists, application procedure guidance, the assistance reference number, and follow-up information with consent. Consent, message limits and failure handling apply to each. Delivery still depends on provider access and on the open consent, retention and Case File decisions. | Confirmed | Project Owner | 16 December 2026 | FR-WA-001 to FR-WA-010 and FR-NOTIFY-004 changed from Proposed to Requires Validation and moved to stage 3. Priorities kept. FR-WA-008 and FR-WA-009 no longer need approval as clarifications |
| DEC-005 | The phone service may start before WhatsApp is ready. WhatsApp stays part of V1 and is added once provider access is validated. This does not set a launch date or remove any other condition for launch. | Confirmed; reaffirmed on 17 December 2026 after DEC-007 | Project Owner | 16 December 2026 | Section 9.5 and OQ-004 updated. No requirement, priority or status changed |
| DEC-006 | Citizens can also hold an AI conversation with JANSAHAAYAK by WhatsApp text message in V1. The same rules apply as on the phone: verified information only, guidance and not decisions, honest limits and no human operator. The phone helpline remains the primary channel. This does not include voice notes, file uploads or application submission, and does not settle the details in OQ-052. | Confirmed; the sentence on the primary channel is replaced by DEC-007 | Project Owner | 17 December 2026 | FR-WA-011, FR-WA-012 and OQ-052 added; FR-WA-007, FR-WA-009, FR-WA-010, BR-050 and WF-16 revised; the exclusion of a WhatsApp assistant removed from Section 12; counts, stages and traceability updated |
| DEC-007 | JANSAHAAYAK V1 has two primary citizen channels: voice calling and WhatsApp. Both are confirmed V1 features, and WhatsApp carries two-way conversations with the AI assistant. The exact WhatsApp capabilities, such as message types, still need provider and platform validation. | Confirmed | Project Owner | 17 December 2026 | FR-WA-011 and FR-WA-012 raised to Confirmed Scope and Must Have; Sections 3, 4, 5, 6.15 and 9.5 updated |
| DEC-008 | The one administrative person and role is called "Admin" in all documents. "Super Admin" was another name for the same person and is no longer used. | Confirmed | Project Owner | 17 December 2026 | "Super Admin" replaced by "Admin", except in withdrawn entries, DEC-001, DEC-002, Section 14.6 and the change history. No permission changed |
| DEC-009 | Scheme information is collected in two ways: by the Admin and with AI assistance. AI may help to discover, collect, extract and organise information from official sources. Nothing collected this way is approved automatically; Admin review and approval still apply. The official sources, the permitted access methods and the collection permissions are not decided. | Confirmed | Project Owner | 17 December 2026 | FR-PIPE-068 added; FR-PIPE-006 and FR-PIPE-014 revised. Statuses of all pipeline requirements kept |
| DEC-010 | Citizen information and scheme information are separate domains with separate workflows. Information that citizens provide is never part of the scheme data pipeline. Storage, retention, encryption, access control and data location are decided later. | Confirmed | Project Owner | 17 December 2026 | Section 3.6 and BR-052 added |
| DEC-011 | In V1 application channels are link-only. JANSAHAAYAK explains eligibility, documents and steps and gives links to official portals, where citizens apply themselves. It does not submit applications, sign in to portals for citizens or retrieve an application status. Any later integration is outside the V1 commitment. | Confirmed | Project Owner | 17 December 2026 | BR-008 and FR-APPLY-007 revised |
| DEC-012 | Citizens are told that they are interacting with an automated AI assistant and not a human, that their speech may be processed by external technology providers, and that their information may be processed to provide the assistance they ask for. This applies to calls and, where relevant, to WhatsApp conversations. The wording, consent mechanism and provider details are decided later. Disclosure alone does not settle privacy or consent duties. | Confirmed | Project Owner | 17 December 2026 | FR-CALL-013 raised from Proposed to Confirmed Scope and Must Have; FR-CONSENT-001 revised; BR-051 added; OQ-021 resolved |
| DEC-013 | Human assistance is excluded from the long-term product vision: no human support operators, call transfers, human assistance workflows or future human-assisted service. The Admin manages the platform and scheme information and is not a citizen support operator. | Confirmed | Project Owner | 17 December 2026 | Sections 3.5 and 12 updated |
| DEC-014 | For citizens who use WhatsApp, the Case File is generated as a PDF and sent as a WhatsApp document attachment, subject to the provider's capabilities and platform rules. A link alone does not replace the attachment. | Confirmed | Project Owner | 17 December 2026 | FR-CASE-016 and FR-WA-013 added; FR-NOTIFY-003 revised and confirmed; OQ-009 resolved |
| DEC-015 | For citizens who use voice calling and not WhatsApp, the Case File is generated as a PDF, and an SMS with a secure, time-limited link to it is sent. The SMS provider, link design, access check, expiry and failure handling are decided later. Delivery is never claimed unless the delivery status confirms it. | Confirmed | Project Owner | 17 December 2026 | FR-NOTIFY-005 and FR-NOTIFY-006 added; FR-ERROR-009, FR-AUTH-005 and FR-CASE-012 revised; OQ-053 to OQ-055 added |
| DEC-016 | Admin approval is mandatory before any scheme information is published. Only a draft approved by the Admin may be published, approval is refused while a required condition is not met, and only a scheme released by the Admin is available to the assistant. Whether a scheme may be published with some details unconfirmed (OQ-032), and whether approval and release are one action or two (OQ-051), stay open. | Confirmed | Project Owner | 17 December 2026 | FR-PIPE-047, FR-PIPE-049 and FR-SCHEME-010 raised to Confirmed Scope and Must Have; BR-029 confirmed |
| DEC-017 | Citizens receive only the current approved version of scheme information (FR-PIPE-050), and no automated function, including an AI-based one, may verify, approve, publish or restore scheme information (FR-PIPE-052). Both are Must Have for V1. | Confirmed | Project Owner | 17 December 2026 | FR-PIPE-050 and FR-PIPE-052 raised to Confirmed Scope and Must Have; BR-030 confirmed |
| DEC-018 | Controlled partial publication is permitted in V1. A scheme may be published with some details unconfirmed only if: (1) the source is identifiable and traceable; (2) the Admin has manually reviewed and verified all information presented as confirmed; (3) essential scheme information is verified; (4) unverified eligibility-critical information is not presented as confirmed; (5) missing, unavailable or unconfirmed details are clearly identified; (6) no definitive eligibility claim is made from unverified information; (7) scheme version and source provenance are kept; (8) the Admin explicitly approves and publishes. AI may identify missing information and flag inconsistencies, but cannot verify or authorize publication. Detailed validation rules may be elaborated in the requirements. | Confirmed | Project Owner | 19 December 2026 | OQ-032 decided at product level. FR-DISC-010 and FR-PIPE-025 confirmed as Must Have; FR-PIPE-049 conditions extended; BR-048 confirmed |
| DEC-019 | A second human approver is not mandatory in V1. The single Admin researches, collects, reviews, verifies, approves and publishes. V1 includes compensating safeguards instead: immutable audit records, scheme version history, before-and-after comparisons, a review checklist, a publication preview, explicit confirmation before publication, traceability of Admin actions and controlled restoration of earlier versions by the Admin. Automated validation may flag errors or inconsistencies but must not verify, approve, publish or restore scheme information. Further safeguards remain subject to the detailed security and requirements design. | Confirmed | Project Owner | 19 December 2026 | OQ-033 decided. FR-PIPE-042, FR-PIPE-053 to FR-PIPE-057 and FR-ADMIN-008 confirmed as Must Have; review checklist added to FR-PIPE-047 and FR-PIPE-049, publication preview to FR-SCHEME-010; BR-036 and BR-039 confirmed |
| DEC-020 | Approval and publication are two separate Admin-controlled steps in V1. Step 1: the Admin reviews and approves a specific scheme version. Step 2: the Admin explicitly publishes that approved version, which makes it the current citizen-facing version. The same Admin may do both, but approval never triggers publication automatically. An approved but unpublished version does not replace the current published version. The assistant uses only the current approved and published version (FR-PIPE-050). | Confirmed | Project Owner | 19 December 2026 | OQ-051 decided. FR-SCHEME-010, FR-PIPE-047, FR-PIPE-050 and BR-029 updated |

Confirming DEC-001 to DEC-020 does not approve this document or any other Proposed item. The numbers used in the project owner's instructions of 17 December 2026 are mapped to these records in Vision Section 26.3.

**Important decisions that are still open.** None of them is approved. The list is a guide; the full register is in Section 13.1.

| Decision needed | Recorded in |
|---|---|
| In which order do the greeting, disclosure, notices and language choice come? | OQ-019 |
| How does the Admin regain access? | OQ-050 |
| What is the consent mechanism and wording? | OQ-006 |
| Which rules apply to minor callers, to callers acting for a minor and to their retained information? | OQ-018, OQ-040, OQ-041, OQ-007 |
| What are the minimum conditions for approving and publishing a scheme? | OQ-029, OQ-032, OQ-051 |
| Is a safeguard needed when one person reviews and approves? A second person would change DEC-002 | OQ-033 |
| How are earlier callers recognised and verified? | OQ-008, OQ-043 |
| How does a citizen make a data request and learn its outcome, and must a contact for such questions be published? | OQ-046, OQ-014 |
| How are conflicting official sources resolved, and what are citizens told? | OQ-011 |
| How does a WhatsApp conversation work in detail, and which sensitive details may be discussed there? | OQ-052 |
| Which providers are used for telephony, WhatsApp, AI, speech and SMS, and where may citizen information be processed? | OQ-002, OQ-004, OQ-010, OQ-045, OQ-053, ND-13 in the NFR |
| How is the Case File link protected, and what happens in special cases? | OQ-054, OQ-055 |
| Which official sources are used, and where is automated access permitted? | OQ-030 |

---

## 14. Acceptance and Approval

### 14.1 Document review criteria

- Every section of this document is present and complete.
- No implementation, provider or architecture decision is included.
- Scope is no wider than the Project Vision.
- No legal conclusion, scheme list or numerical target has been invented.

### 14.2 Requirements quality criteria

- Each active requirement has one ID, one main capability and at least one testable acceptance criterion.
- Each active requirement states its failure or alternative behaviour.
- Priority is consistent with decision status: no Proposed, Requires Validation or Unresolved requirement is a Must Have.
- Terms are used as defined in Section 2.6.

### 14.3 Traceability review

- Each active requirement refers to existing vision sections or is marked as a proposed clarification or operational need.
- Each active business rule is used by at least one requirement.
- Each question that is still open refers to the requirements it affects, or is marked as concerning the whole document.

### 14.4 Approval

| Item | Value |
|---|---|
| Approval status | APPROVED (Version 1.13) |
| Approver | Project Owner |
| Approval date | 19 December 2026 |

### 14.5 Change history

| Version | Date | Description | Author |
|---|---|---|---|
| 1.0 – Draft | 15 December 2026 | Initial Functional Requirements draft | Project Owner / Individual Project |
| 1.1 – Draft | 15 December 2026 | Added the Scheme Data Pipeline (Section 6.23) with its business rules, workflows and open questions; strengthened the 15 requirements that had one acceptance criterion; added cross-references to five related requirements | Project Owner / Individual Project |
| 1.2 – Draft | 15 December 2026 | Expanded privacy and consent: minors, refusal, withdrawal, caller verification, temporary data, provider data handling and citizen data requests; strengthened 14 related requirements and linked six others to the new rules; added the privacy decisions register | Project Owner / Individual Project |
| 1.3 – Draft | 16 December 2026 | Added scheme lifecycle, source status, application-period and academic-year requirements; added the administrative capability check, proposed priority changes and proposed implementation stages; corrected the findings of two audit rounds | Project Owner / Individual Project |
| 1.4 – Draft | 16 December 2026 | Applied DEC-001: withdrew human assistance, callbacks and escalation (17 requirements, BR-014, WF-11 and one actor); added FR-CALL-015, BR-050 and WF-34; revised related requirements; closed OQ-005 and OQ-015; recalculated priorities, stages and traceability | Project Owner / Individual Project |
| 1.5 – Draft | 16 December 2026 | Recorded DEC-002 (exactly two human actors); corrected FR-CONSENT-006, which still referred a citizen's question to the project owner; recorded the review of the 17 withdrawn requirements; added OQ-050 and OQ-051. No requirement ID, priority or status changed. Details are in Section 14.6 | Project Owner / Individual Project |
| 1.6 – Draft | 16 December 2026 | Recorded DEC-003: WhatsApp confirmed as a V1 supporting channel. FR-WA-001 to FR-WA-010 remain Proposed, and OQ-004 stays open for the features and provider readiness | Project Owner / Individual Project |
| 1.7 – Draft | 16 December 2026 | Recorded DEC-004: all supporting WhatsApp features belong to V1. 11 requirements changed from Proposed to Requires Validation; counts, stages and the list of clarifications recalculated | Project Owner / Individual Project |
| 1.8 – Draft | 16 December 2026 | Recorded DEC-005: the phone service may start before WhatsApp is ready. OQ-004 now covers provider access only | Project Owner / Individual Project |
| 1.9 – Draft | 17 December 2026 | Recorded DEC-006: AI conversations by WhatsApp text message belong to V1. Added FR-WA-011, FR-WA-012 and OQ-052; revised FR-WA-007, FR-WA-009 and FR-WA-010, which assumed no conversation. No other requirement, priority or status changed | Project Owner / Individual Project |
| 1.10 – Draft | 17 December 2026 | Recorded DEC-007 to DEC-015. Added FR-CASE-016, FR-WA-013, FR-NOTIFY-005, FR-NOTIFY-006, FR-PIPE-068, BR-051, BR-052, WF-35, OQ-053 to OQ-055 and Sections 3.6 and 10.5. FR-CALL-013, FR-WA-011, FR-WA-012 and FR-NOTIFY-003 changed to Confirmed Scope. Revised FR-CONSENT-001, FR-AUTH-005, FR-CASE-012, FR-CASE-015, FR-APPLY-007, FR-ERROR-009 and BR-008. OQ-009 and OQ-021 resolved. Super Admin renamed to Admin. DEC-005 reaffirmed: the phone service may start first | Project Owner / Individual Project |
| 1.11 – Draft | 17 December 2026 | Recorded DEC-016. FR-PIPE-047, FR-PIPE-049 and FR-SCHEME-010 changed from Proposed to Confirmed Scope and Must Have, and BR-029 confirmed. OQ-032, OQ-033 and OQ-051 stay open | Project Owner / Individual Project |
| 1.12 – Draft | 17 December 2026 | Recorded DEC-017. FR-PIPE-050 and FR-PIPE-052 changed from Proposed to Confirmed Scope and Must Have, and BR-030 confirmed | Project Owner / Individual Project |
| 1.13 – Draft | 19 December 2026 | Recorded DEC-018 to DEC-020. Confirmed as Must Have: FR-DISC-010, FR-PIPE-025, FR-PIPE-042, FR-PIPE-053 to FR-PIPE-057, FR-ADMIN-008. Extended FR-PIPE-047, FR-PIPE-049, FR-PIPE-050 and FR-SCHEME-010 (review checklist, preview, two steps). Confirmed BR-036, BR-039, BR-048. OQ-032, OQ-033 and OQ-051 decided. The project owner confirmed that the nine requirements stay Must Have. OQ-032 lists four detailed rules still to be defined. BR-048 linked to FR-PIPE-025 and FR-PIPE-049 | Project Owner / Individual Project |
| 1.13 – Approved | 19 December 2026 | Version 1.13 approved by the project owner. OQ-027 resolved. Status and approval records updated. No requirement, priority, decision, diagram or ID changed | Project Owner / Individual Project |

### 14.6 Changes in version 1.5

| Item | Change | Reason |
|---|---|---|
| FR-CONSENT-006 | Failure behaviour, outcome, rule, dependencies and two acceptance criteria revised. ID, purpose, priority and status kept | An unanswered question was passed to the project owner, against DEC-001. The requirement was not split, because requests about a citizen's own data already have FR-RECORD-020 and FR-RECORD-021 |
| FR-CONSENT-005 | Acceptance criterion 4 no longer says "referred" | Follows FR-CONSENT-006 |
| FR-CONSENT-021, FR-RECORD-023 | "Contact route" replaced by "information route" | The old term could be read as contact with a person |
| FR-AUTH-002 | Recovery linked to OQ-050 | The open decision had no entry here |
| FR-SCHEME-010, FR-PIPE-047 | Resolved by DEC-020 | Approval and publication are two separate Admin steps |
| FR-PIPE-062 | Reference to Vision 17.2 removed | It is administrative work and not citizen assistance |
| BR-050 | FR-CONSENT-006 added to the related requirements | Follows the correction |
| BR-014 | No change; remains withdrawn and replaced by BR-050 | Checked again |
| FR-HUMAN-001 to FR-HUMAN-010, FR-CASE-009, FR-ADMIN-005, FR-CASEADM-004 to FR-CASEADM-006, FR-NOTIFY-001, FR-NOTIFY-002 | No change; remain withdrawn. Review table added in Section 6.14 | Records the reason for each entry |
| OQ-008, OQ-046 | FR-RECORD-007 and FR-CONSENT-006 added to the affected requirements | Cross-references were incomplete |
| OQ-050, OQ-051 | New open questions | Decisions were missing from the register |
| Sections 2.6, 4 and 13.3 | Terms, actor types, DEC-002 and a list of important open decisions added | Two-actor model |
