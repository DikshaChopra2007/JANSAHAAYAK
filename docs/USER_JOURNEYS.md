# JANSAHAAYAK — User Journeys

> **APPROVED** — Version 0.10, approved by the project owner on 19 December 2026, together with the documents it is based on. It describes intended behaviour. Nothing in it has been built.

## 1. Document Information

| Field | Detail |
|---|---|
| Document title | JANSAHAAYAK — User Journeys |
| Version | 0.10 – Approved |
| Status | APPROVED |
| Created | 16 December 2026 |
| Last updated | 19 December 2026 |
| Location | docs/USER_JOURNEYS.md |
| Approved by / date | Project Owner, 19 December 2026 |

### 1.1 Purpose

This document describes how the two human actors, the Citizen and the Admin, use JANSAHAAYAK from beginning to end. It connects the functional requirements into complete experiences and shows where a decision is missing. It adds no requirement and makes no architecture or technology choice.

### 1.2 Related documents

| Document | Version and state | Use here |
|---|---|---|
| docs/PROJECT_VISION.md | 1.10 – Approved, 19 December 2026 | Authority for the V1 scope |
| docs/FUNCTIONAL_REQUIREMENTS.md (FRD) | 1.13 – Approved, 19 December 2026 | Source of every behaviour described |
| docs/NON_FUNCTIONAL_REQUIREMENTS.md (NFR) | 0.12 – Approved, 19 December 2026 | Quality expectations (Section 10.3) |
| docs/architecture/README.md | Outline; all 12 areas Not Started | Only to decide what to defer |
| DEC-001 | Confirmed by the project owner (Vision 26.2, FRD 13.3) | Citizens are served only by the AI assistant |
| DEC-002 | Confirmed by the project owner (same sections) | Exactly two human actors: Citizen and Admin |
| DEC-003 | Confirmed by the project owner (same sections); superseded in part by DEC-006 and DEC-007 | WhatsApp is in V1 |
| DEC-004 | Confirmed by the project owner (same sections) | All WhatsApp features of the vision are in V1; provider access is not validated |
| DEC-005 | Confirmed by the project owner (same sections) | The phone service may start before WhatsApp is ready |
| DEC-006 | Confirmed by the project owner (same sections) | Citizens can also hold AI conversations by WhatsApp text message |
| DEC-007 | Confirmed by the project owner (same sections) | Voice calling and WhatsApp are the two primary V1 channels |
| DEC-008 | Confirmed by the project owner (same sections) | "Admin" is the only name for the administrative person and role |
| DEC-009 | Confirmed by the project owner (same sections) | Scheme information is collected by the Admin and with AI assistance, with Admin review and approval |
| DEC-010 | Confirmed by the project owner (same sections) | Citizen information and scheme information are separate domains |
| DEC-011 | Confirmed by the project owner (same sections) | Applications are link-only in V1 |
| DEC-012 | Confirmed by the project owner (same sections) | Citizens are told about the AI assistant, outside speech processing and the use of their information |
| DEC-013 | Confirmed by the project owner (same sections) | Human assistance is excluded from the long-term vision |
| DEC-014 | Confirmed by the project owner (same sections) | WhatsApp users receive the Case File PDF as an attachment |
| DEC-015 | Confirmed by the project owner (same sections) | Voice-only citizens receive an SMS with a secure, time-limited link to the Case File PDF |
| DEC-016 | Confirmed by the project owner (same sections) | Admin approval is mandatory before scheme information is published |
| DEC-017 | Confirmed by the project owner (same sections) | Only approved scheme information reaches the assistant, and no automated function can approve or publish it |
| DEC-018 | Confirmed by the project owner (same sections) | A scheme may be published with some details unconfirmed, under eight conditions |
| DEC-019 | Confirmed by the project owner (same sections) | No second human approver in V1; compensating safeguards instead |
| DEC-020 | Confirmed by the project owner (same sections) | Approval and publication are two separate Admin steps |

All three core documents reflect DEC-001 to DEC-020. These decisions do not approve the documents. What was corrected and what remains is listed in Section 11.2.

### 1.3 Scope

| In V1 | Not in V1 |
|---|---|
| Rajasthan State schemes, and Central schemes applicable in Rajasthan | Other states or national coverage |
| Education and scholarships | Healthcare, agriculture, social welfare, identity services and other sectors |
| Voice calling, a primary citizen channel | Citizen website, mobile application or citizen accounts |
| WhatsApp, a primary citizen channel with AI conversations, written information and the Case File PDF (DEC-004, DEC-006, DEC-007, DEC-014). Provider access still requires validation | Voice notes, images and documents from citizens by WhatsApp. They are not confirmed (OQ-052) |
| Admin-only website | Submitting applications, signing in to portals or tracking applications (DEC-011), and official decisions |
| Case File as a PDF, by WhatsApp or by an SMS link for voice-only citizens (DEC-014, DEC-015) | Human assistance, also in the long term (DEC-013) |

The long-term vision names further sectors. They have no journey here.

### 1.4 How to read the journeys

Each requirement ID is followed by the decision status it has in the FRD:

| Mark | FRD status | Meaning |
|---|---|---|
| (C) | Confirmed Scope | Confirmed in the vision |
| (P) | Proposed | Needs approval before it is a V1 commitment |
| (V) | Requires Validation | Depends on testing, a provider or a review |
| (U) | Unresolved | The underlying decision is open |

The sign † after an ID marks a rule or internal process that supports the step but is not itself an actor's step. These are mapped in Section 10.2 and not counted in the journey.

A step that rests only on (P), (V) or (U) is **not confirmed behaviour**. "The assistant" means the AI assistant, on the phone or on WhatsApp. "The Admin" is the only administrative person and role (DEC-008).

## 2. Journey Design Principles

| Principle | What it means in the journeys |
|---|---|
| Citizen first | The journey starts with the citizen's need in their own words. No scheme name, account, document or digital skill is needed for basic help |
| Two primary channels | Voice calling and WhatsApp carry the same guidance under the same rules (DEC-007). Everything a citizen must know can also be given by voice alone, so no citizen needs a screen, link or message |
| Multilingual | Hindi and English are in scope, and Rajasthani only in varieties that pass validation. A language is offered only when it is ready |
| Simple communication | One question at a time, plain language, official terms kept and explained, and repetition on request |
| Source-backed information | Scheme facts come from approved information linked to an official source. Nothing is invented |
| Privacy and consent | Only necessary facts are asked for. Optional records and messages need clear consent, and refusal does not end the help |
| Transparency | The assistant is presented as an automated AI assistant, independent of government. Citizens hear or read that outside providers may process their speech (DEC-012). Missing, outdated or conflicting information is named as such |
| AI-led assistance | The assistant alone handles citizen conversations. When it cannot help, it says so and names the official channel. There is no human operator, now or later (DEC-001, DEC-013, BR-050) |
| Separate information | What a citizen says never enters the scheme data pipeline (DEC-010, BR-052) |
| Links, not submission | Citizens apply themselves on official portals (DEC-011) |
| Admin-controlled approval | No scheme information is published without Admin approval (DEC-016). Only the Admin can verify, approve or restore it. No automated function can do so |

## 3. Actors and Responsibilities

There are exactly **two human actors** (DEC-002).

### 3.1 ACT-01 — Citizen

| Aspect | Description |
|---|---|
| Who | A person seeking education or scholarship information, for themselves or for someone else, such as a parent calling for a child |
| Goals | Find relevant schemes; understand conditions, benefits, documents and procedure; know where to apply; hear honestly what is not known |
| Uses | Voice calling or WhatsApp, the two primary channels |
| Limits | No access to the admin website. No earlier record is revealed without approved verification, and a phone number alone is never proof of identity |

A caller who helps another person is still the Citizen actor. The "WhatsApp User" in FRD Section 4.6 is also this Citizen, not a further actor.

### 3.2 ACT-02 — Admin

| Aspect | Description |
|---|---|
| Who | The single Admin, who is the project owner |
| Goals | Keep scheme information accurate, sourced and current; keep the platform and its records in order |
| Scheme information | Researches schemes, identifies official sources, collects information, reviews what AI-assisted collection proposes, verifies, corrects, resolves conflicts, approves or rejects, and maintains the catalogue |
| Platform | Monitors processing and sources, manages records and privacy matters, and administers the system |
| Limits | Does not answer, join, return or take over citizen calls or queries. Cannot make official government decisions |

Researching and reviewing schemes are responsibilities of this one actor. They are not separate roles or people.

### 3.3 What is not a human actor

| Element | Nature |
|---|---|
| AI assistant | Internal system capability. It handles every citizen conversation, by phone and by WhatsApp, using only approved scheme information |
| AI-assisted collection and automated checks | Internal system capability (DEC-009). They may suggest, collect, extract, organise or flag, but never verify or approve |
| Official government sources, and telephony, WhatsApp, SMS, AI and speech providers (none selected) | External organisations and services. They take no part in a journey as people |

## 4. Channel Overview

| Channel | Used by | Role in V1 | Status |
|---|---|---|---|
| Voice calling | Citizen | **Primary channel.** The complete information journey by voice | Confirmed. Number, charges, service hours and provider are open (OQ-010, OQ-026) |
| WhatsApp | Citizen | **Primary channel.** Two-way AI conversations with the same guidance, written information and the Case File PDF | Confirmed for V1 (DEC-006, DEC-007, DEC-014). Provider, message types and document delivery Require Validation (OQ-004) |
| SMS | Citizen who uses voice only | **Delivery only, not a conversation channel.** Carries the secure, time-limited link to the Case File PDF | Confirmed for V1 (DEC-015). Provider and link design are open (OQ-053, OQ-054) |
| Admin-only website | Admin | Scheme information, sources, approval, records and monitoring | Confirmed. Most of the information pipeline behind it is Proposed (OQ-029) |

- **Citizen-facing:** phone and WhatsApp. **Admin-facing:** the website only. Citizens have no website access.
- Both primary channels follow the same rules. Text messages are the confirmed form of a WhatsApp conversation. Whether citizens can send voice notes or files needs validation (OQ-052).
- The phone service may start before WhatsApp is ready (DEC-005). V1 is complete only with both channels.

## 5. Citizen User Journeys

In every journey the citizen can interrupt, ask for repetition, change language or end the call. Information given during the conversation is used for that conversation only, unless the citizen agrees to more.

### 5.1 CJ-01 — Initiate a Voice Conversation

| Item | Detail |
|---|---|
| Goal | Reach the service and start speaking in a suitable language |
| Trigger | The citizen calls the published JANSAHAAYAK number |
| Before it starts | The service is available. No account or registration is needed |
| Information used | Language preference; consent outcomes where consent is asked |
| Expected outcome | The citizen knows what they are talking to and can explain their need |

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Calls the number | The assistant answers without asking for an account | FR-CALL-001 (C) |
| 2 | Listens | Greets the citizen and states the purpose: government education and scholarship schemes in Rajasthan | FR-CALL-003 (C) |
| 3 | Listens | Says that it is an automated AI assistant and not a human, that outside technology providers may process speech, and that the information given is processed to help. Adds that it is independent of government, and what is known about call charges | FR-CALL-013 (C), FR-CALL-004 (P), FR-CALL-014 (P) |
| 4 | Chooses a language | Asks for a preference and offers only the languages currently available. Identifying the language from speech is optional and unvalidated | FR-LANG-005 (C), FR-LANG-001 (C), FR-LANG-002 (C), FR-LANG-003 (V), FR-LANG-006 (V) |
| 5 | Listens and may ask questions | Gives the approved information notice before collecting anything for retention, and describes provider data handling only as far as it is verified | FR-CALL-005 (P), FR-CONSENT-001 (P), FR-CONSENT-006 (P), FR-RECORD-023 (P) |
| 6 | Explains the need in their own words | Only now asks about the citizen's situation, with an open question, and listens to the whole answer | FR-VOICE-001 (C), FR-VOICE-002 (C) |

**Decisions in this journey**

- Is the language available? If not, see EX-10.
- Does the citizen want to continue with an automated assistant and with outside processing of speech? If not, the assistant says that no person is available and gives the official channel where one is recorded (CJ-08).

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| The call is answered but cannot be served | A short message says that help is unavailable and that the citizen may call again or use official channels | FR-CALL-002 (P) |
| The language or variety is not supported | The limit is stated and the available languages are named | FR-LANG-010 (C) |
| The citizen speaks over a notice | The assistant listens, and completes the notice before it is needed | FR-CALL-008 (V) |

**Open questions:** order of notices and language choice, and the language of the opening (OQ-019); exact wording of the disclosure, notice and consent (OQ-006); verified facts about providers (OQ-045); behaviour if no Rajasthani variety is validated (OQ-025); number, charges and hours (OQ-010, OQ-026).

### 5.2 CJ-02 — Discover Government Schemes

| Item | Detail |
|---|---|
| Goal | Find out which schemes may be relevant |
| Trigger | The citizen describes a need, such as support for a student's studies |
| Before it starts | A conversation has started (CJ-01). Approved schemes exist in the catalogue |
| Information used | Only circumstances linked to documented conditions, such as level of study or place of residence |
| Expected outcome | The citizen knows the possibly relevant schemes and why, or knows that none was found in this catalogue |

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Describes the need | Identifies the purpose and checks that it concerns education or scholarships in Rajasthan | FR-NEED-001 (C), FR-NEED-002 (C) |
| 2 | Says whom the help is for, if willing | Applies later questions to that person. Without an answer, gives general guidance | FR-NEED-006 (P) |
| 3 | Answers short questions | Asks one relevant question at a time, confirms important facts and does not ask again for what is known | FR-NEED-003 (C), FR-VOICE-003 (C), FR-VOICE-006 (P), FR-VOICE-007 (P), FR-VOICE-004 (C) |
| 4 | Waits | Compares the circumstances with approved schemes whose applicability in Rajasthan is recorded, and considers their availability | FR-DISC-001 (C), FR-DISC-002 (C), FR-DISC-003 (C), FR-PIPE-050 (C)† |
| 5 | Listens to the results | Says how many schemes were found, names a few, explains why each may be relevant and which authority is responsible | FR-DISC-007 (P), FR-DISC-005 (C), FR-DISC-004 (C) |
| 6 | Asks follow-up questions or chooses a scheme | Keeps the context, explains the chosen scheme and names its official source | FR-VOICE-004 (C), FR-VOICE-008 (P), FR-DISC-009 (C) |

**Decisions in this journey**

- Is the request in scope? If only partly, the in-scope part is still handled (EX-15).
- Is there enough information to search? If not, the assistant asks, or explains the limit (EX-01).
- None, one or several matches? See EX-02 and EX-03.
- Is the information partly confirmed, outdated, or the scheme not active? See EX-07 and EX-08, and FR-DISC-008 (C), FR-DISC-010 (C), FR-DISC-011 (P).

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| The request is outside the scope | The assistant states what it covers and offers help with that | FR-NEED-005 (C), FR-CALL-011 (C) |
| A fact is missing or withheld | Its effect is explained and the guidance that is still possible is given | FR-NEED-004 (C) |
| No scheme matches | The assistant says that none was found in its own catalogue, and that other government schemes may exist | FR-DISC-006 (C) |

**Open questions:** the first-release catalogue (OQ-001); how many schemes to present at once (OQ-028); information about another person (OQ-018).

### 5.3 CJ-03 — Understand Scheme Eligibility

| Item | Detail |
|---|---|
| Goal | Understand how the citizen's situation compares with a scheme's documented conditions |
| Trigger | The citizen asks whether they, or the person they call for, may qualify |
| Before it starts | A scheme has been chosen, and its conditions are approved |
| Information used | Only facts used by that scheme's conditions, such as class, marks, income or category |
| Expected outcome | The citizen knows which conditions appear to be met, which do not and what is still unknown, and that the authority decides |

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Asks about eligibility | Says that this is guidance and not an official decision | FR-ELIG-008 (C) |
| 2 | Answers questions | Asks only for facts that the conditions use, and explains why when asked | FR-ELIG-001 (C), FR-VOICE-006 (P) |
| 3 | Waits | Places each documented condition in one of three groups | FR-ELIG-002 (C) |
| 4 | Listens | Explains the result in plain language, in the three groups shown below | FR-ELIG-003 (C), FR-ELIG-004 (C), FR-ELIG-005 (C), FR-LANG-009 (C) |
| 5 | Corrects or adds a fact | Updates the comparison during the same call | FR-ELIG-004 (C), FR-ELIG-005 (C) |
| 6 | Asks about exceptions | Describes only officially recorded exceptions, or says that none is recorded | FR-ELIG-007 (C) |

**How results are presented**

| Situation | Condition group in the FRD | What the citizen hears |
|---|---|---|
| Potentially eligible | All assessed conditions *appear satisfied* | The conditions that appear satisfied, based only on what the citizen said. The authority decides |
| Potentially ineligible | At least one condition *does not appear satisfied* | The condition, the stated fact and the documented requirement, with an invitation to correct the fact |
| Insufficient information | At least one condition *cannot be determined* | The condition and the fact that is missing |

The FRD defines groups for **conditions**, not one overall result for a scheme. A scheme can have conditions in several groups, and then each group is explained. No overall verdict is invented here (UD-03).

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| A condition is ambiguous, unverified or not recorded | The assistant names the uncertainty, gives no interpretation and refers to the official authority | FR-ELIG-006 (C) |
| The answers contradict each other | The assistant asks which one applies. If it stays unclear, the fact counts as missing | FR-VOICE-005 (C) |
| The citizen asks for a definite yes or no | The assistant repeats the limit and gives the official channel | FR-ELIG-008 (C) |

**Open questions:** conflicting official conditions (OQ-011); facts about minors or other people (OQ-018, OQ-040).

### 5.4 CJ-04 — Understand Benefits and Required Documents

| Item | Detail |
|---|---|
| Goal | Know what a scheme offers and which documents to prepare |
| Trigger | The citizen asks about benefits or documents |
| Before it starts | A scheme has been chosen, directly or through CJ-02 |
| Information used | Approved benefits and document requirements; the citizen's own statement of which documents they have |
| Expected outcome | The citizen knows the documented benefits and has a list of documents still to obtain |

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Asks what the scheme offers | Explains the documented support in plain language | FR-BENEFIT-001 (C) |
| 2 | Asks how much | States an amount only if it has an official source, with its period and unit, and explains what it depends on | FR-BENEFIT-002 (C), FR-BENEFIT-003 (C), FR-BENEFIT-005 (C) |
| 3 | Asks which documents are needed | Lists them by official name, with conditions, and the reason where it is officially stated | FR-DOC-001 (C), FR-DOC-002 (C), FR-DOC-003 (C) |
| 4 | Says which documents they have | Goes through the list and summarises what is missing. An uncertain document counts as not confirmed | FR-DOC-004 (P) |
| 5 | Asks for a summary | Speaks a short checklist. With agreement, the list is part of the Case File (CJ-06, CJ-07) | FR-DOC-005 (C) |

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| Benefit details are missing or unclear | The assistant says what is not known and names the official source, or says that none is recorded | FR-BENEFIT-004 (C) |
| A document requirement is uncertain | The uncertain requirement is named, with where to check it | FR-DOC-006 (C) |
| The citizen wants to send or read out a document | The assistant declines. Only the authority or institution can verify documents | FR-DOC-007 (C), FR-CONSENT-008 (C) |

**Open questions:** the current academic year (OQ-038); giving links to voice-only citizens (OQ-022).

### 5.5 CJ-05 — Understand the Application Process

| Item | Detail |
|---|---|
| Goal | Know how, where and by when to apply officially |
| Trigger | The citizen asks how to apply |
| Before it starts | A scheme has been chosen |
| Information used | Approved procedure, official channel, authority, application period and dates |
| Expected outcome | The citizen can continue at the official channel. Nothing has been submitted |

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Asks how to apply | Names the responsible authority and the official channel, and whether it is online, at an office or through an institution | FR-APPLY-003 (C), FR-APPLY-002 (C) |
| 2 | Asks whether it is open | Explains the state of the application period and gives a verified deadline, with the advice to check it officially | FR-APPLY-008 (P), FR-APPLY-004 (C) |
| 3 | Follows the explanation | Explains one step at a time. The citizen can pause, repeat or go back | FR-APPLY-001 (C), FR-VOICE-009 (P) |
| 4 | Asks who checks the application | Explains recorded institutional and verification steps | FR-APPLY-005 (C) |
| 5 | Asks for the link | Names the official portal. On WhatsApp the link is sent in the conversation. On a call the portal is given by name | FR-DISC-009 (C), FR-WA-004 (V) |
| 6 | Opens the official portal and applies there | Nothing. JANSAHAAYAK has no connection to the portal | — |
| 7 | Ends or continues | States the next steps the citizen should take | FR-CALL-006 (C) |

**Guidance is not submission.** V1 is link-only (DEC-011). If the citizen asks JANSAHAAYAK to apply, fill in a form, sign in to a portal or track an application, the assistant says that it cannot and explains the official route FR-APPLY-007 (C).

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| The procedure has changed or is unavailable | The assistant says that it cannot be confirmed and gives the official channel | FR-APPLY-006 (C) |
| The deadline is unknown, unverified or past | The assistant says so | FR-APPLY-004 (C) |
| The official channel is recorded as unavailable | The assistant says so, names the authority and gives another recorded channel if one exists | FR-ERROR-005 (P) |

**Open questions:** how a web address is given to a voice-only citizen (OQ-022); review interval for dates (OQ-012).

### 5.6 CJ-06 — Continue or Resume Assistance

| Item | Detail |
|---|---|
| Goal | Ask further questions, or continue an earlier matter safely |
| Trigger | A follow-up question in the same call, or a new call about an earlier matter |
| Before it starts | Within a call: nothing. Across calls: a record kept with consent **and** an approved verification procedure, which does not exist yet |
| Information used | Facts from the current call; with consent, an assistance record and a Case File |
| Expected outcome | The conversation continues without repetition, or a new journey starts and nothing earlier is revealed |

**Part A — Within the same call**

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Asks a follow-up question or changes topic | Uses the facts already given and keeps the context | FR-VOICE-004 (C), FR-VOICE-007 (P) |
| 2 | Changes language | Continues from the same point in the new language with the same facts | FR-LANG-007 (C), FR-LANG-011 (C)† |

**Part B — Deciding whether anything is kept**

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Hears that a record is optional | Explains the benefit, and what works without a record | FR-CONSENT-005 (P), FR-CONSENT-016 (P) |
| 2 | Agrees or refuses | Accepts only a clear yes for that purpose, and records the outcome | FR-CONSENT-002 (C), FR-CONSENT-003 (P), FR-CONSENT-017 (P)† |
| 3a | Agreed | Keeps a limited assistance record and a Case File of the need, schemes, guidance, documents and next actions. Gives a reference number if approved | FR-RECORD-001 (C), FR-RECORD-002 (C), FR-CASE-001 (C), FR-CASE-002 (C)†, FR-CASE-003 (P), FR-CASE-004 (P), FR-CASE-005 (P), FR-CASE-006 (P), FR-CASE-007 (P), FR-CASE-008 (P), FR-CASE-011 (P), FR-CASE-015 (C) |
| 3b | Refused | Continues the guidance and keeps no optional record | FR-CONSENT-004 (C), FR-CASE-014 (P), FR-CONSENT-018 (U)† |

**Part C — Receiving the Case File (voice-only citizen)**

A citizen who uses WhatsApp receives the PDF there instead (CJ-07).

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Is offered the Case File or asks for it | Says what it contains, that it is not a government document, and that it comes by SMS as a link that expires | FR-NOTIFY-003 (C), FR-CASE-015 (C), FR-CONSENT-001 (P) |
| 2 | Confirms the number and agrees, or declines | Continues only after a clear yes. Without it nothing is sent | FR-CASE-014 (P), FR-VOICE-006 (P) |
| 3 | Waits | Generates the PDF and sends the SMS with a secure, time-limited link. The SMS contains no personal details | FR-CASE-016 (C), FR-NOTIFY-005 (C) |
| 4 | Opens the link | Shows only that one PDF while the link is valid | FR-NOTIFY-006 (C) |
| 5 | Cannot open a link | Repeats the key points by voice. Another way is not decided (OQ-055) | FR-NOTIFY-003 (C) |

JANSAHAAYAK says that the SMS was delivered only if the delivery status confirms it.

**Part D — A later call (not available until verification is approved)**

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Says they called before | Treats the call as new until recognition is approved | FR-CALL-010 (P) |
| 2 | Gives a reference and permission | Verifies the citizen by the approved procedure. Caller ID alone is never sufficient | FR-RECORD-003 (P), FR-RECORD-004 (U) |
| 3 | Hears the requested part, or continues | Gives only what was asked for, and updates the Case File | FR-RECORD-011 (P), FR-CASE-010 (C) |

**Part E — Questions about one's own information**

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Asks how information is used | Answers in general terms from the approved notice. If the notice does not answer the question, the assistant states the limit and gives the approved information route, or says that none exists. No person takes over the question | FR-CONSENT-006 (P) |
| 2 | Withdraws consent | Records the withdrawal, stops future use for that purpose and confirms what stops immediately | FR-CONSENT-007 (U), FR-CONSENT-021 (P) |
| 3 | Asks for access, correction or deletion | Records the request and explains that identity must be confirmed first | FR-RECORD-020 (P) |
| 4 | Disagrees with the result | Records a further review linked to the first request | FR-RECORD-022 (P) |

**Consent and minors: what is settled and what is not**

| Kind | Content | Source |
|---|---|---|
| Confirmed privacy principles | Collect only what is needed; obtain consent; explain the purpose; respect refusal; apply retention and deletion; do not routinely keep full call audio | Vision 19.1, 19.4; FR-CONSENT-002 (C), FR-CONSENT-004 (C), FR-CONSENT-008 (C), FR-RECORD-010 (C)† |
| Proposed consent mechanism | Spoken notice, a separate clear yes for each purpose, and a recorded outcome | Vision 19.2; FR-CONSENT-001 (P), FR-CONSENT-003 (P), FR-CONSENT-005 (P); OQ-006 |
| Unresolved handling of minors | Who may consent, how authority is shown by phone, what a minor calling alone may be offered, and what may be kept | OQ-018, OQ-040, OQ-041 |
| Questions for legal review | Which duties apply, who counts as a minor, lawful retention periods, and whether a contact for personal-data questions must be published | OQ-007, OQ-014, OQ-046 |

Until these are decided, a caller who is or may be a minor, or who calls about one, receives general guidance only. The assistant does not request the minor's name, exact date of birth, identity number, contact details or school name for guidance alone, and does not infer an age from the voice FR-CONSENT-010 (P), FR-CONSENT-014 (U).

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| Verification fails or is impossible | Nothing is revealed, not even whether a record exists. General guidance is offered | FR-RECORD-012 (P), FR-RECORD-013 (U), FR-RECORD-014 (P) |
| The caller speaks for a minor, or is one | General guidance continues with the fewest possible facts. Nothing is retained without an approved rule | FR-CONSENT-009 (U), FR-CONSENT-010 (P), FR-CONSENT-011 (U), FR-CONSENT-012 (P), FR-CONSENT-013 (U), FR-CONSENT-014 (U), FR-CONSENT-015 (U)† |
| The PDF cannot be generated | Nothing is sent, and the citizen is told if still on the call | FR-CASE-016 (C) |
| The SMS is not delivered, or its status is unknown | It is not called delivered. The Admin sees the failure | FR-ERROR-009 (P) |
| The link has expired or is invalid | No content is shown, and the page says that the link is no longer valid | FR-NOTIFY-006 (C) |
| The record or request cannot be saved | The citizen is told, and no reference number is given | FR-ERROR-008 (P) |

**Open questions:** recognition and verification (OQ-008); Case File contents and its relation to the record (OQ-016, OQ-017); SMS provider, link security and special cases (OQ-053, OQ-054, OQ-055); minors (OQ-018, OQ-040, OQ-041); effects of withdrawal (OQ-042); data-request route, and how the outcome reaches the citizen without a call from a person (OQ-046).

### 5.7 CJ-07 — Receive Assistance Through WhatsApp

> **Primary V1 channel; provider access requires validation.** Two-way conversations (DEC-006, DEC-007), the written information (DEC-004) and the Case File PDF (DEC-014) are confirmed V1 scope. What the provider and the platform rules allow must still be validated (OQ-004). How a conversation works in detail is open (OQ-052). The call summary, reference number and follow-up depend on the open consent, retention and Case File decisions (OQ-006, OQ-007, OQ-016).

| Item | Detail |
|---|---|
| Goal | Get complete guidance in a WhatsApp conversation, and keep useful information in writing |
| Trigger | Part A: the citizen writes to the JANSAHAAYAK WhatsApp number. Part B: during a call, the assistant offers a message or the citizen asks for one |
| Before it starts | The channel is available. For Part B and for the Case File, the citizen agrees |
| Information used | The phone number, and what the citizen writes or agreed to. Which sensitive details may be asked for by WhatsApp is open (OQ-052) |
| Expected outcome | The citizen has guidance, official links and, if wanted, the Case File PDF, or knows what was not possible and where to check officially |

**Part A — Two-way conversation**

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| A1 | Writes a first message | Says that it is an automated AI assistant and not a human, that outside technology providers may process speech, and that the information is processed to help. Gives the approved notice | FR-WA-011 (C), FR-CONSENT-001 (P) |
| A2 | Explains the need in their own words | Identifies the need and asks only for necessary facts, such as class, place or income range | FR-WA-011 (C), FR-NEED-001 (C), FR-NEED-003 (C) |
| A3 | Answers, corrects and asks further questions | Keeps the context and explains relevant schemes and eligibility, as in CJ-02 and CJ-03 | FR-WA-011 (C), FR-WA-012 (C) |
| A4 | Asks about benefits, documents or how to apply | Explains them from approved information, as in CJ-04 and CJ-05, with limits and sources | FR-WA-012 (C) |
| A5 | Asks where to apply | Sends the link to the official portal. The citizen applies there | FR-WA-004 (V), FR-APPLY-007 (C) |
| A6 | Asks something that has no verified answer | Says so and names the official source or channel, as in CJ-08 | FR-WA-012 (C) |
| A7 | Agrees to receive the Case File | Generates the PDF and sends it as a document attachment, with a note that it is not a government document | FR-CASE-016 (C), FR-WA-013 (V), FR-NOTIFY-003 (C), FR-CASE-015 (C) |
| A8 | Sends content that is not supported, such as a voice note or document | Says that it cannot handle this, and asks the citizen to write or call. Which message types can be supported needs validation | FR-WA-009 (V) |
| A9 | Asks for a person | Says that there is no human operator, and offers to continue | FR-WA-012 (C) |

**Part B — Written information after a call**

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| B1 | Is offered a message or asks for one | Offers it only if the channel is available, and explains the content | FR-WA-001 (V) |
| B2 | Confirms the number and agrees | Says what will be sent and to which number. An unclear answer means nothing is sent | FR-WA-007 (V), FR-VOICE-006 (P) |
| B3 | Receives the message | Sends only agreed items: summary, scheme information with its limits and source, official links, checklist or application steps | FR-WA-002 (V), FR-WA-003 (V), FR-WA-004 (V), FR-WA-005 (V), FR-WA-006 (V), FR-WA-010 (V) |
| B4 | Agrees separately to later messages | Sends only the agreed kind of follow-up, and says how to stop it | FR-NOTIFY-004 (V), FR-RECORD-005 (C) |
| B5 | Asks for the Case File | Sends the PDF as a WhatsApp attachment. Which route applies to a caller who also uses WhatsApp needs a decision (OQ-055) | FR-NOTIFY-003 (C), FR-WA-013 (V), FR-CASE-015 (C) |

**What WhatsApp does not do:** check documents, submit applications, sign in to portals, or connect the citizen with a person.

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| The message or PDF is not delivered, or its status is unknown | It is not called delivered, and the failure becomes visible to the Admin. If the citizen is still on the call, they are told and hear the information | FR-WA-008 (V), FR-WA-013 (V) |
| The assistant cannot reply in a conversation | No answer is invented. Where a message can be sent, it names the phone service | FR-WA-011 (C) |
| No official link is recorded | No link is sent and the citizen is told | FR-WA-004 (V) |
| Consent is missing or withdrawn | Nothing is sent, apart from a reply in a conversation the citizen started | FR-WA-007 (V), FR-CONSENT-017 (P)† |

**Open questions:** access, templates and whether each feature can be delivered (OQ-004); details of a conversation (OQ-052); Case File contents and special cases of delivery (OQ-016, OQ-055).

### 5.8 CJ-08 — AI Cannot Provide a Verified Answer

| Item | Detail |
|---|---|
| Goal | Get an honest response and a usable direction |
| Trigger | Verified information is missing, unclear or conflicting; the matter needs an official decision; or the citizen asks for a person |
| Before it starts | A conversation is in progress |
| Information used | The question, the status of the scheme information and the recorded official channel |
| Expected outcome | The citizen knows the limit and where to check officially, or knows that no channel is recorded |

| Step | Citizen | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Asks a question | Recognises that approved information does not support an answer | FR-CALL-012 (C), FR-PIPE-050 (C)†, FR-VERIFY-009 (C)† |
| 2 | Clarifies, if asked | Asks a specific question where this could help. If it does, guidance continues | FR-CALL-012 (C), FR-VOICE-005 (C), FR-VOICE-011 (C) |
| 3 | Listens | Says that it cannot answer reliably or has no verified information, and does not guess | FR-CALL-012 (C), FR-ERROR-004 (C) |
| 4 | Notes the channel | Names the recorded official source or channel, or says that none is recorded | FR-CALL-012 (C), FR-DISC-009 (C) |
| 5 | Continues or ends | Offers help with another question, or closes with next steps | FR-CALL-006 (C) |

**If the citizen asks for a person, a callback or a transfer,** the assistant says that the service is operated by an AI assistant and that none of these is available. It offers to continue and names the official channel FR-CALL-015 (C). No request is recorded and nothing is passed to the Admin for a reply.

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| Official sources conflict | The assistant says that they differ, chooses no answer and names the authority to ask | FR-ERROR-006 (C) |
| The question remains unclear at the approved limit | The assistant offers to skip it, continue with limited guidance or use the official channel | FR-CALL-009 (P) |
| The citizen says that given information is wrong | The assistant does not change or confirm it. The report is listed for Admin review of the scheme information, not for a reply to the citizen | FR-SCHEME-023 (P) |

**Open questions:** whether citizens hear both versions of a conflict (OQ-011); limits on repeated attempts (OQ-028).

### 5.9 CJ-09 — Conversation Failure and Recovery

| Item | Detail |
|---|---|
| Goal | Recover from a technical or speech problem without being misled |
| Trigger | Speech, the line or a service fails during a call |
| Before it starts | A call is in progress |
| Information used | What was already confirmed in the call |
| Expected outcome | The conversation resumes, or ends with an honest message and a safe next step |

| Problem | What the citizen experiences | What the citizen does next | Requirements |
|---|---|---|---|
| Speech is not recognised | The assistant says that it did not catch the answer and repeats the question. It does not act on a guess | Repeats the answer | FR-VOICE-010 (C) |
| Speech is recognised but not understood | The assistant says what it understood and asks for a rephrase | Rephrases | FR-VOICE-011 (C) |
| Replies stay unclear | After the approved limit the assistant offers alternatives | Skips the question, continues with limits or uses the official channel | FR-CALL-009 (P) |
| Background noise or a poor line | The assistant says that the line is unclear and asks the citizen to move or call again | Moves or calls again | FR-ERROR-002 (P) |
| Silence | The assistant checks whether the citizen is there. After the approved number of prompts it says how to get help again and ends the call | Answers, or calls again | FR-CALL-007 (P) |
| Mixed languages | The assistant interprets the whole statement and asks only about the unclear part | Clarifies that part | FR-LANG-008 (V) |
| Wrong or unsupported language | The assistant asks for the language, or names the available ones | Chooses a language | FR-LANG-005 (C), FR-LANG-010 (C) |
| The assistant cannot produce speech | A prepared message names a problem and suggests calling again or changing language | Calls again | FR-ERROR-003 (V) |
| Scheme lookup or another function is unavailable | The assistant says what it cannot do now and what is still possible, without technical detail | Continues with limits or calls later | FR-ERROR-001 (P), FR-ERROR-010 (C)† |
| The call drops | No further speech is possible. With consent, the record is marked incomplete. Without consent, nothing optional is kept. JANSAHAAYAK does not call back | Calls again, which starts a new journey | FR-CALL-010 (P), FR-CASE-013 (P) |
| The citizen must leave early | One next step is given and the call ends politely | Follows that step | FR-ERROR-007 (P) |

**Open questions:** waiting times and retry limits (OQ-028); what may be kept without consent after a drop (OQ-020); availability messages (OQ-026); speech quality (OQ-002, OQ-003).

## 6. Admin User Journeys

In every journey the Admin works on information, records or the system. None of them contains contact with a citizen.

The Scheme Data Pipeline behind AJ-02 to AJ-07 is **Proposed** (OQ-029), except Admin approval before publication, which is mandatory (DEC-016). Collection by the Admin and with AI assistance is decided (DEC-009), but not the individual requirements, the sources or the permissions. It handles scheme information only and never citizen information (DEC-010). The confirmed core is narrower: recording sources, reviewing information against them, recording the outcome, approving before publication and managing the catalogue.

### 6.0 From research to publication

The same Admin carries out every stage below. They are separate stages so that a detail can be collected without being trusted, and verified without being published.

| Stage | Question it answers | Result | Journey | FRD status of the stage |
|---|---|---|---|---|
| 1. Research | Does a relevant scheme and an official source exist? | A source to register | AJ-02 | Admin research has no requirement (UG-01). AI suggestions Require Validation |
| 2. Collection | What does the source say? | Raw information, unchanged | AJ-03 | Recording sources is Confirmed; collection functions are Proposed |
| 3. Review of extracted information | Was the content captured completely and correctly? | Corrected draft | AJ-04 | Proposed |
| 4. Verification | Does each detail match an official source? | Status: verified, unverified, outdated or conflicting | AJ-04 | Confirmed |
| 5. Conflict resolution | Which official statement applies, and why? | Recorded decision, or an open conflict | AJ-04 | Recording is Confirmed; the decision step is Proposed, and the procedure is open (OQ-011) |
| 6. Approval | May this version be used? | Approved version, or rejection with a reason | AJ-05 | Confirmed (DEC-016). Partial publication allowed under conditions (DEC-018); detailed rules open (OQ-032) |
| 7. Publication for AI retrieval | May the assistant use it now? | Available to the assistant | AJ-05 | Confirmed (DEC-016). A separate Admin step after approval (DEC-020) |

A verified detail is not yet published, and an approved version may contain a detail marked as unconfirmed, under the conditions of DEC-018. The assistant may state a detail as confirmed only when it is verified and belongs to an approved and published version.

### 6.1 AJ-01 — Access the Admin Platform

| Item | Detail |
|---|---|
| Goal | Reach the administrative functions securely |
| Trigger | The Admin opens the admin website |
| Before it starts | The one administrative account exists |
| Information displayed | After sign-in, an overview of the operational areas |
| Expected outcome | The Admin can work. Nobody else sees any content |

| Step | Admin | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Opens the website | Asks for sign-in and shows no content | FR-AUTH-001 (C), FR-AUTH-005 (C) |
| 2 | Signs in | Shows the administrative functions. Only one account has access | FR-AUTH-001 (C), FR-AUTH-006 (C)† |
| 3 | Opens the overview | Shows the areas and marks any part that is unavailable | FR-ADMIN-001 (C) |
| 4 | Finishes work | Signs out, or the inactive session ends after the approved period | FR-AUTH-003 (P), FR-AUTH-004 (P) |

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| Sign-in fails | A general message appears, and another attempt is possible within the approved limits | FR-AUTH-002 (P) |
| Access cannot be regained | A secure recovery route is needed, because there is only one Admin. None is defined, and none is assumed here (UD-06) | FR-AUTH-002 (P); OQ-050 |
| Someone without access opens a direct link | Access is refused without saying whether the item exists | FR-AUTH-005 (C) |

**Open questions:** recovery of the account (OQ-050) and a second proof at sign-in (NFR ND-04); attempt and session limits (NFR T-12, T-13); meaning of "managing authorized user access" with one user (OQ-024).

### 6.2 AJ-02 — Discover and Register Scheme Sources

| Item | Detail |
|---|---|
| Goal | Have a traceable list of official sources |
| Trigger | The Admin researches a scheme or learns of a new official publication |
| Before it starts | The Admin is signed in |
| Information collected | Source name, location, type, issuing authority, and the reason it is considered official |
| Expected outcome | The source is registered, or recorded as not yet confirmed or insufficient |

| Step | Admin | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Researches official sources, and checks suggestions | Suggests possible official sources or documents, where AI-assisted discovery is available and permitted. The Admin's own research takes place outside the platform (UG-01) | FR-PIPE-068 (V) |
| 2 | Enters the source and why it is official | Saves the registration and shows a possible existing entry | FR-PIPE-001 (P), FR-PIPE-004 (P), FR-SOURCE-001 (C) |
| 3 | Chooses a category and records known dates | Keeps them with the source. Unknown dates stay "not available" | FR-PIPE-002 (P), FR-SOURCE-003 (C) |
| 4 | Links the source to schemes or details | Shows the link from both sides | FR-PIPE-003 (P), FR-SOURCE-002 (C), FR-SCHEME-004 (C) |
| 5 | Records whether automated retrieval is permitted | Uses "unknown" until a basis is recorded. Unknown means no automated retrieval | FR-PIPE-007 (P) |

**Decisions in this journey**

- Is the issuing authority confirmed? If not, the source is saved as "authority not confirmed", and information that rests only on it cannot be approved.
- Is the source sufficient for a detail? If not, it is marked insufficient for that detail only FR-SOURCE-010 (P).

**When something goes wrong:** a moved or broken link is updated with the basis for treating it as the same source, or is marked unavailable FR-SOURCE-008 (P).

**Open questions:** which official sources are used, where automated access is permitted and who decides it (OQ-030).

### 6.3 AJ-03 — Collect Scheme Information

| Item | Detail |
|---|---|
| Goal | Bring official information into the platform with its origin |
| Trigger | A source is registered, a check is due or a new document is found |
| Before it starts | The source is registered (AJ-02) |
| Information collected | The official document or content, its address, title, authority, publication date, and collection date and method |
| Expected outcome | An unchanged raw item and, where possible, a structured draft. Citizens cannot receive either |

| Step | Admin | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Uploads an official document, or enters information by hand | Keeps the original unchanged as raw information | FR-PIPE-005 (P), FR-SCHEME-001 (C) |
| 2 | Starts AI-assisted collection, if available for the source | Retrieves only where permission is recorded, and stops at login or access restrictions | FR-PIPE-006 (V), FR-PIPE-008 (P) |
| 3 | Checks the collection details | Records source, date, method and metadata | FR-PIPE-009 (P) |
| 4 | Waits for AI-assisted extraction, if it is available | Extracts text and proposes facts with their place in the source. Leaves absent or unreadable values empty | FR-PIPE-018 (V), FR-PIPE-019 (V), FR-PIPE-020 (P)†, FR-PIPE-021 (V) |
| 5 | Opens the draft | Presents a structured draft, marked as a new scheme or an update, with each year's values kept apart | FR-PIPE-024 (P), FR-PIPE-012 (P), FR-PIPE-026 (P), FR-PIPE-027 (P), FR-SCHEME-022 (P) |

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| The source cannot be reached | The failure and date are recorded. Repeated failures lead to manual review | FR-PIPE-011 (P), FR-SOURCE-006 (P), FR-SOURCE-007 (P) |
| The source has changed its structure | Automated collection pauses until the Admin confirms that it works | FR-SOURCE-009 (V) |
| The format is unsupported, or extraction is partial | The item is marked with the reason and the affected part. Manual entry stays possible | FR-PIPE-010 (P), FR-PIPE-022 (P) |
| The same document is collected again | It is not processed twice. Its additional location is recorded | FR-PIPE-035 (P)† |

**Open questions:** permitted sources and extraction quality (OQ-030, OQ-031); copies of documents (OQ-037); personal information in official lists (OQ-039).

### 6.4 AJ-04 — Review and Verify Scheme Information

| Item | Detail |
|---|---|
| Goal | Make sure that each detail matches an official source |
| Trigger | A draft, a conflict, a report or a due review |
| Before it starts | Information and its source reference exist |
| Information displayed | Original wording, draft value, check results, evidence, status and earlier review dates |
| Expected outcome | Each detail is verified, unverified, outdated or conflicting, and open points stay visible |

| Step | Admin | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Opens an item for review | Shows the information with its sources and last review | FR-VERIFY-001 (C), FR-PIPE-066 (P), FR-SCHEME-002 (C) |
| 2 | Looks at the check results | Lists missing parts, invalid values, broken references and contradictions, separately from human review | FR-PIPE-025 (C), FR-PIPE-028 (P), FR-PIPE-029 (P), FR-PIPE-030 (P), FR-PIPE-032 (P), FR-PIPE-065 (P), FR-SCHEME-007 (C) |
| 3 | Compares each value with the evidence | Shows the source passage where possible | FR-PIPE-042 (C), FR-PIPE-038 (P), FR-PIPE-039 (P), FR-PIPE-040 (P), FR-PIPE-031 (V) |
| 4 | Corrects, completes or rejects a value | Keeps the originally extracted value in the history | FR-PIPE-043 (P), FR-PIPE-044 (P) |
| 5 | Settles possible duplicates and notifications | Combines schemes only after the Admin's decision | FR-PIPE-033 (P), FR-PIPE-034 (P), FR-PIPE-036 (P) |
| 6 | Records the outcome and notes | Updates the visible status and review date. "Verified" requires a linked official source | FR-VERIFY-002 (C), FR-VERIFY-003 (C), FR-SCHEME-005 (C), FR-SCHEME-006 (P), FR-SOURCE-004 (C) |

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| Official sources conflict | All versions are recorded side by side. The detail is marked conflicting until the Admin records a decision and its basis | FR-VERIFY-007 (C), FR-VERIFY-008 (P), FR-SCHEME-009 (C), FR-PIPE-037 (P) |
| A fact has no evidence | It is marked unsupported | FR-PIPE-041 (P) |
| A point cannot be settled now | It stays listed as pending | FR-PIPE-046 (P) |
| The extraction looks wrong | The Admin requests reprocessing from the raw copy | FR-PIPE-045 (P) |

**Open questions:** how a conflict is resolved (OQ-011); a second human approver is not required in V1 (DEC-019).

### 6.5 AJ-05 — Approve and Publish Scheme Information

| Item | Detail |
|---|---|
| Goal | Release only checked information to citizens |
| Trigger | A reviewed draft is ready for a decision |
| Before it starts | Review is complete (AJ-04) |
| Information displayed | A summary of what will change, blocking problems and the current version |
| Expected outcome | An approved version is available to the assistant, or the draft is rejected with a reason |

| Step | Admin | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Opens the final draft | Shows a summary of the changes | FR-PIPE-047 (C) |
| 2 | Requests approval | Checks the conditions, including the review checklist, and lists every reason if approval is blocked | FR-PIPE-049 (C) |
| 3a | Approves | Records who approved what, when and from which draft, and keeps the version | FR-PIPE-047 (C), FR-PIPE-053 (C)†, FR-PIPE-054 (C)† |
| 3b | Rejects | Records the decision and reason. Published information stays unchanged | FR-PIPE-048 (P) |
| 4 | Publishes the approved version | Shows a preview, asks for explicit confirmation, and only then makes the version available to the assistant. Approval alone does not do this | FR-SCHEME-010 (C), FR-PIPE-050 (C)† |

**Rules that always apply**

- Automated functions cannot approve FR-PIPE-052 (C)†.
- Raw, processed, reviewed and approved information stay distinct FR-PIPE-023 (P)†.
- One Admin reviews, approves and publishes. A second human approver is not required in V1. Audit records, version history, before-and-after comparison, the review checklist, the publication preview, explicit confirmation and controlled restoration act as safeguards (DEC-019).
- Approval, blocking of incomplete drafts and publication are confirmed and mandatory (DEC-016). Approval and publication are two separate steps (DEC-020).

**When something goes wrong:** if the draft changed after the summary was shown, approval is refused and the new summary is shown FR-PIPE-047 (C).

**Open questions:** which details are essential or eligibility-critical, which checks may be overridden, and what the review checklist contains (OQ-032).

### 6.6 AJ-06 — Update Existing Scheme Information

| Item | Detail |
|---|---|
| Goal | Keep guidance current, and stop outdated details being given as current |
| Trigger | A review is due, a source changed, an application period ended, or an error was reported |
| Before it starts | The scheme has an approved version |
| Information displayed | Current version, changed content, affected details, differences and history |
| Expected outcome | A new approved version, a changed status, or a recorded "no change" |

| Step | Admin | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Sees that a check is due or a change was found | Lists items due for review and detected changes with the details that may be affected | FR-VERIFY-004 (P), FR-VERIFY-005 (P), FR-PIPE-067 (P), FR-PIPE-014 (V), FR-PIPE-015 (V), FR-PIPE-016 (P) |
| 2 | Checks the source and records the result | Keeps the date and result | FR-PIPE-013 (P) |
| 3 | Marks doubtful details at once | The assistant then withholds or qualifies them without waiting for a new version | FR-SCHEME-008 (C), FR-SCHEME-016 (P), FR-VERIFY-009 (C)† |
| 4 | Edits, or prepares an updated draft | Keeps the approved version in use and the change out of guidance until approval. Edited details lose their verified status | FR-SCHEME-003 (C), FR-PIPE-017 (P)†, FR-PIPE-051 (P) |
| 5 | Compares versions and approves (AJ-04, AJ-05) | Shows added, changed and removed details, and keeps the history | FR-PIPE-055 (C), FR-VERIFY-006 (P), FR-PIPE-057 (C)† |

**Changing the state of a scheme**

| Admin decision | Effect | Requirements |
|---|---|---|
| Suspend | Temporarily out of guidance, with a reason | FR-SCHEME-012 (P) |
| Mark inactive | Stays in the catalogue, described as not currently open | FR-SCHEME-014 (P) |
| Withdraw | Permanently removed from guidance. Discontinuation needs an official source | FR-SCHEME-013 (P) |
| Restore | Returns only after review and approval | FR-SCHEME-015 (P) |
| Record or close an application period | The period is not offered as open after its end date | FR-SCHEME-018 (P), FR-SCHEME-019 (P) |
| Start a new academic year | Earlier values are not reused as current | FR-SCHEME-020 (P), FR-SCHEME-021 (P) |

**When something goes wrong:** for an incorrect update, the Admin reviews its impact and restores an earlier approved version. The incorrect one is kept and marked FR-SCHEME-017 (P), FR-SCHEME-023 (P), FR-PIPE-056 (C).

**Open questions:** review interval; 30 days is only proposed (OQ-012). Treatment of a detail between detection and review (OQ-034). Scheme states (OQ-048). Citizens who already received wrong information (OQ-035).

### 6.7 AJ-07 — Monitor Platform and Information Processing

| Item | Detail |
|---|---|
| Goal | Notice problems and keep information, records and privacy matters in order |
| Trigger | Regular check, or a highlighted problem |
| Before it starts | The Admin is signed in |
| Information displayed | Pending items, job status, source freshness, validation problems, records with limited personal details, privacy matters and activity history |
| Expected outcome | Each problem is handled, postponed with a reason or visibly open |

| Step | Admin | JANSAHAAYAK | Requirements |
|---|---|---|---|
| 1 | Opens the overview | Shows schemes and their status, pending actions and records needing attention | FR-ADMIN-001 (C), FR-ADMIN-002 (C), FR-ADMIN-006 (P), FR-ADMIN-007 (P), FR-SCHEME-011 (P) |
| 2 | Checks processing and sources | Shows each job's stage and status, and the last attempt and last success for each source | FR-PIPE-063 (P), FR-PIPE-064 (P), FR-SOURCE-007 (P) |
| 3 | Handles a failed job | Shows the reason, and allows a retry, manual entry, postponement or closing with a reason | FR-PIPE-058 (P), FR-PIPE-059 (P), FR-PIPE-062 (P) |
| 4 | Reviews records, if needed for administration | Finds and opens permitted details, records each access and allows corrections | FR-ADMIN-003 (C), FR-ADMIN-004 (C), FR-CASEADM-001 (C), FR-CASEADM-002 (C), FR-CASEADM-003 (C), FR-CASE-012 (C), FR-RECORD-006 (C), FR-RECORD-007 (C), FR-RECORD-009 (C), FR-RECORD-015 (P)†, FR-SOURCE-005 (C) |
| 5 | Handles privacy matters | Lists open withdrawals, data requests and failed removals, and records decisions | FR-ADMIN-009 (P), FR-RECORD-021 (P), FR-RECORD-008 (U), FR-CONSENT-019 (U), FR-CONSENT-020 (U), FR-RECORD-019 (V) |
| 6 | Reviews administrative activity | Shows what was done, when and on which item | FR-ADMIN-008 (C) |

Reviewing a record is administration. The Admin does not reply to the citizen's question or contact the citizen. Decisions on data requests concern stored information only.

**When something goes wrong**

| Situation | Behaviour | Requirements |
|---|---|---|
| A Case File message was not delivered | The failure is visible with the related case. The Admin does not contact the citizen | FR-WA-008 (V), FR-ERROR-009 (P) |
| A job is interrupted or repeated | Completed stages are kept, and no duplicate result is created | FR-PIPE-060 (P)†, FR-PIPE-061 (P)† |
| Temporary audio, a transcript or personal information in a log should have been removed | A failed removal is visible and is not reported as completed | FR-RECORD-010 (C)†, FR-RECORD-016 (U)†, FR-RECORD-017 (U)†, FR-RECORD-018 (P)† |
| Part of the overview cannot be loaded | That part is marked as unavailable, not as empty | FR-ADMIN-001 (C) |

**Open questions:** processing and retry limits (OQ-036); alert times (NFR T-38); who administers the system during an absence (NFR ND-12); platform configuration functions (UG-02).

## 7. Alternative and Exception Flows

| ID | Trigger | Expected system behaviour | Actor's next step | Requirements | Unresolved |
|---|---|---|---|---|---|
| EX-01 | The citizen gives incomplete information | Explains the effect of the gap and gives the guidance still possible | Citizen supplies the fact, or continues with limits | FR-NEED-004 (C), FR-ELIG-005 (C) | — |
| EX-02 | No relevant scheme is found | Says that none was found in its own catalogue, not that none exists. Offers official channels | Citizen uses the channel or asks something else | FR-DISC-006 (C) | OQ-001 |
| EX-03 | Several schemes may be relevant | Says how many, names a few, and offers to continue or explore one | Citizen chooses, or hears them one at a time | FR-DISC-007 (P) | Group size, OQ-028 |
| EX-04 | Eligibility cannot be determined | Names the undetermined conditions and why, without interpreting them | Citizen supplies the fact or asks the authority | FR-ELIG-005 (C), FR-ELIG-006 (C) | OQ-011 |
| EX-05 | Official sources conflict | Citizen: says that sources differ and chooses none. Admin: sees all versions as an open conflict | Citizen checks with the authority. Admin records a decision, or leaves it open | FR-ERROR-006 (C), FR-VERIFY-007 (C), FR-VERIFY-008 (P), FR-PIPE-037 (P) | Resolution procedure, OQ-011 |
| EX-06 | A source becomes unavailable | Records the status and date, and flags the dependent information | Admin links another official source or checks by hand | FR-SOURCE-006 (P), FR-SOURCE-007 (P), FR-PIPE-011 (P) | Treatment of dependent details, OQ-034 |
| EX-07 | Scheme information becomes outdated | Withholds the detail, or gives it with its period and a warning | Citizen checks officially. Admin reviews and updates (AJ-06) | FR-DISC-008 (C), FR-BENEFIT-005 (C), FR-VERIFY-009 (C)†, FR-SCHEME-008 (C) | OQ-012, OQ-038 |
| EX-08 | A scheme is suspended, withdrawn, inactive or closed | States the recorded status plainly, does not recommend it as available, and offers to look for others | Citizen asks about another scheme. Admin changes the status when there is evidence | FR-DISC-003 (C), FR-DISC-011 (P), FR-APPLY-008 (P), FR-SCHEME-012 (P), FR-SCHEME-013 (P), FR-SCHEME-014 (P) | Meanings and wording, OQ-048 |
| EX-09 | The assistant cannot retrieve approved information | Says that it cannot look it up now, or has no verified information. Does not answer from general knowledge | Citizen tries later or uses the official channel | FR-ERROR-001 (P), FR-ERROR-004 (C), FR-PIPE-050 (C)† | — |
| EX-10 | Voice communication fails | As described in CJ-09 | Citizen repeats, changes language or calls again | FR-VOICE-010 (C), FR-CALL-009 (P), FR-ERROR-002 (P), FR-ERROR-003 (V), FR-LANG-010 (C) | OQ-025, OQ-028 |
| EX-11 | A WhatsApp message or PDF fails | Shows the failure to the Admin. Gives the key points in the conversation or on the call, if it is still active | Citizen continues in writing or calls. Admin may have it sent again | FR-WA-008 (V), FR-WA-013 (V) | OQ-004 |
| EX-12 | Admin sign-in fails | Shows a general message and allows another attempt within limits | Admin tries again | FR-AUTH-002 (P) | Recovery route undefined, OQ-050 |
| EX-13 | Collection or processing fails | Records stage and reason. Published information is not changed | Admin retries, enters by hand, postpones or closes | FR-PIPE-058 (P), FR-PIPE-059 (P), FR-PIPE-062 (P) | Limits, OQ-036 |
| EX-14 | The Admin rejects information | Keeps the rejected content and the reason in the history only. The approved version stays in use | Admin corrects the draft or closes it | FR-PIPE-044 (P), FR-PIPE-048 (P) | — |
| EX-15 | The request is outside the scope | States the covered area and handles any in-scope part | Citizen asks about education or scholarships | FR-NEED-005 (C), FR-CALL-011 (C), FR-APPLY-007 (C) | — |
| EX-16 | The citizen asks for a person | Says that no person, callback or transfer is available. Offers to continue and names the official channel | Citizen continues or uses the channel | FR-CALL-015 (C) | — |
| EX-17 | The official channel is unavailable or not recorded | Says so, and names the authority or another recorded channel if one exists | Citizen tries the alternative. Admin updates the source | FR-ERROR-005 (P), FR-CALL-012 (C), FR-SOURCE-008 (P) | — |
| EX-18 | Consent is refused or unclear | Continues the guidance and carries out nothing that needs consent | Citizen continues without a record | FR-CONSENT-004 (C), FR-CASE-014 (P), FR-CONSENT-017 (P)† | OQ-006, OQ-020 |
| EX-19 | The caller cannot be verified | Reveals nothing, and offers general guidance | Citizen starts a new journey | FR-RECORD-004 (U), FR-RECORD-012 (P), FR-RECORD-014 (P) | OQ-008, OQ-043 |
| EX-20 | The matter concerns a minor | Gives general guidance with minimal facts, and retains nothing without an approved rule | Citizen continues without a record | FR-CONSENT-010 (P), FR-CONSENT-014 (U), FR-CONSENT-015 (U)† | OQ-018, OQ-040, OQ-041 |
| EX-21 | Published information proves wrong | The doubtful detail is withheld or qualified. An earlier version can be restored | Admin reviews the impact and corrects | FR-SCHEME-016 (P), FR-SCHEME-017 (P), FR-SCHEME-023 (P), FR-PIPE-056 (C) | Citizens already informed, OQ-035 |
| EX-22 | The SMS with the Case File link is not delivered | Does not call it delivered. Shows the failure to the Admin, and repeats the key points if the citizen is still on the call | Citizen calls again | FR-NOTIFY-005 (C), FR-ERROR-009 (P) | Sending again, OQ-053, OQ-054 |
| EX-23 | The Case File link has expired, is invalid or belongs to someone else | Shows no content and does not say whether a Case File exists | Citizen calls or writes to the service | FR-NOTIFY-006 (C) | New link, OQ-054 |
| EX-24 | The Case File PDF cannot be generated | Sends nothing and says so. Shows the failure to the Admin | Citizen continues with the guidance given | FR-CASE-016 (C) | — |
| EX-25 | The citizen asks to apply, sign in or check an application through JANSAHAAYAK | Declines, gives the official portal and asks for no password or one-time code | Citizen uses the official portal | FR-APPLY-007 (C) | — |

## 8. End-to-End Journey Overview

The two actors never meet. They are connected only through approved scheme information.

| Stage | Who acts | What happens | Available to citizens? | Journey |
|---|---|---|---|---|
| 1. Official government information | — | An authority publishes information | Directly from the authority | — |
| 2. Collection | Admin, with AI assistance | The source is registered and the information is collected with its origin | No | AJ-02, AJ-03 |
| 3. Review and verification | Admin | Each detail is compared with its source, and problems are resolved or left open | No | AJ-04 |
| 4. Approval | Admin | The Admin approves or rejects. The version is recorded | No, until approved and published | AJ-05 |
| 5. Availability to AI | System | Only the approved version can be used for guidance | Yes, through the assistant | AJ-05 |
| 6. Citizen assistance | Citizen | The assistant explains the information and its limits | Yes | CJ-01 to CJ-09 |
| 7. Update | Admin | Changes, due reviews and reported errors lead back to stage 2 or 3 | The approved version stays in use. Doubtful details are withheld or qualified | AJ-06, AJ-07 |

**Information that is not approved is never presented as verified scheme information.** If a scheme has no approved version, the assistant says that it has no verified information (CJ-08). An approved scheme may contain a detail marked as unconfirmed. Then the assistant names it as unconfirmed and does not state it as fact. Such partial publication is allowed only under the conditions of DEC-018.

**What citizens say is a separate domain (DEC-010).** It is used for their guidance and, with consent, for their record and Case File. It never enters stages 1 to 5.

A citizen's report of an error can start a review of scheme information. It does not create a conversation between the citizen and the Admin.

## 9. Journey Diagrams

Citizen and Admin are the only people shown. The AI assistant and JANSAHAAYAK are system elements.

### 9.1 Citizen voice assistance (CJ-01 to CJ-06, CJ-08)

```mermaid
sequenceDiagram
    actor C as Citizen
    participant A as AI assistant (system)
    participant S as Approved and published scheme information
    C->>A: Calls the helpline
    A->>C: Greeting and purpose
    A->>C: Automated AI assistant, outside speech processing, use of information
    A->>C: Asks for a language
    C->>A: Chooses a language and explains the need
    A->>A: Checks that the request is in scope
    loop Until enough is known
        A->>C: Asks one relevant question
        C->>A: Answers, or declines to answer
    end
    A->>S: Looks for supported information
    alt Verified information found
        S-->>A: Approved details with status and source
        A->>C: Schemes, conditions, benefits, documents and procedure
        C->>A: Follow-up questions
        A->>C: Answers within the same context
    else No verified answer
        S-->>A: Nothing that supports an answer
        A->>C: States the limit and the official channel, if recorded
    end
    opt Citizen agrees to a record
        A->>A: Keeps a limited assistance record and Case File
        opt Voice-only citizen wants the Case File
            A->>C: SMS with a secure, time-limited link to the PDF
        end
    end
    A->>C: Next steps, and the call closes
```

The order of notices, language choice and the consent question is not decided (OQ-019).

### 9.2 Scheme discovery and eligibility guidance (CJ-02, CJ-03)

```mermaid
flowchart TD
    A[Citizen explains the need] --> B{In scope?}
    B -- No --> B1[State what is covered, offer help with that]
    B -- Yes --> C[Ask relevant questions, confirm key facts]
    C --> D[Search approved and published schemes applicable in Rajasthan]
    D --> E{Schemes found?}
    E -- None --> E1[None in this catalogue, offer official channels]
    E -- One or more --> F[Explain why each may be relevant]
    F --> G[Citizen chooses a scheme]
    G --> H{Conditions recorded and clear?}
    H -- No --> H1[State the uncertainty, refer to the authority]
    H -- Yes --> I[Compare each condition with the stated facts]
    I --> J[Appears satisfied]
    I --> K[Does not appear satisfied]
    I --> L[Cannot be determined]
    J --> M[Explain the groups: guidance only, the authority decides]
    K --> M
    L --> M
    M --> N{Citizen corrects or adds a fact?}
    N -- Yes --> I
    N -- No --> O[Benefits, documents and procedure]
```

### 9.3 AI unable to provide a verified answer (CJ-08)

```mermaid
flowchart TD
    A[Citizen asks a question] --> P{Asks for a person?}
    P -- Yes --> P1[No person, callback or transfer is available]
    P1 --> G
    P -- No --> B{Supported by approved and published information?}
    B -- Yes --> Z[Give the answer with its source and limits]
    B -- No --> C{Could a clarification help?}
    C -- Yes, within the approved limit --> D[Ask a specific question]
    D --> B
    C -- No --> E[Say that no verified answer is available, do not guess]
    E --> G{Official channel recorded?}
    G -- Yes --> H[Name the official source or channel]
    G -- No --> I[Say that none is recorded]
    H --> J{Another question?}
    I --> J
    Z --> J
    J -- Yes --> A
    J -- No --> K[Next steps, and the call closes]
```

### 9.4 Admin scheme research, verification and approval (AJ-02 to AJ-05)

```mermaid
flowchart TD
    A[Admin researches an official source] --> B[Register source and why it is official]
    B --> C{Issuing authority confirmed?}
    C -- No --> C1[Mark as not confirmed]
    C1 --> C2[Cannot be the only basis for approval]
    C2 --> D
    C -- Yes --> D[Collect information with its origin]
    D --> E{Collected and readable?}
    E -- No --> E1[Record failure, retry or enter by hand]
    E1 --> D
    E -- Yes --> F[Admin compares each detail with its source]
    F --> G{Complete, supported and consistent?}
    G -- No --> G1[Correct it, or record an open point or conflict]
    G1 --> F
    G -- Yes --> H[Admin records the verification outcome]
    H --> I{Approval conditions met?}
    I -- No --> I1[Approval blocked, reasons listed]
    I1 --> F
    I -- Yes --> J{Admin decision}
    J -- Reject --> J1[Reason recorded, published information unchanged]
    J -- Approve --> K[Version and approval recorded]
    K --> P{Admin publishes this version?}
    P -- Not yet --> P1[Approved but unpublished. The published version stays in use]
    P -- Yes, after preview and confirmation --> L[Published and available to the AI assistant]
```

The diagram shows complete approval followed by the separate publication step (DEC-020). A scheme may also be published with some details unconfirmed, under the conditions of DEC-018.

### 9.5 Scheme information lifecycle

```mermaid
flowchart LR
    O[Official government information] --> R[Raw: collected]
    R --> P[Processed: draft]
    P --> V[Reviewed by Admin]
    V --> Q{Admin approves?}
    Q -- No --> X[Rejected: history only]
    Q -- Yes --> Y[Approved version]
    Y --> PB{Admin publishes it?}
    PB -- Not yet --> Y
    PB -- Yes, after preview --> PV[Published version]
    PV --> AI[AI assistant]
    AI --> C[Citizen receives guidance]
    PV --> U{Change, due review or reported error?}
    U -- No --> PV
    U -- Yes --> W[Doubtful details withheld or qualified]
    W --> R
    PV --> S[Suspended or inactive]
    S -- Review and approval --> Y
    PV --> D[Withdrawn: record kept]
```

### 9.6 WhatsApp assistance (CJ-07) — primary V1 channel, provider access requires validation

```mermaid
sequenceDiagram
    actor C as Citizen
    participant W as WhatsApp Business Platform
    participant A as AI assistant (system)
    Note over C,A: Provider and message types still need validation
    C->>W: First message
    W->>A: Passes on the message
    A->>C: Automated AI assistant, outside processing, use of information
    loop Until the citizen is finished
        C->>A: Need, circumstances or follow-up question
        alt Verified answer exists
            A->>C: Schemes, eligibility, documents, steps and official links
        else No verified answer
            A->>C: States the limit and names the official source or channel
        else Message type not supported
            A->>C: Asks the citizen to write or call
        end
    end
    opt Citizen agrees to the Case File
        A->>A: Generates the PDF
        A->>W: PDF as a document attachment
        alt Delivery confirmed
            W->>C: Case File PDF
        else Failed or unknown
            W-->>A: Failure or no confirmation
            A->>C: Does not claim delivery, gives the key points
        end
    end
```

All messages pass through the WhatsApp Business Platform. After the first one it is drawn only where it matters. Written information agreed during a call (Part B) follows the same path: agreement, sending, and an honest delivery status.

## 10. Functional Requirement Traceability

### 10.1 Requirements that actors experience

The table is derived from the journeys above and uses the IDs and statuses of FRD version 1.13. It lists only requirements that a Citizen or the Admin meets as a step, a choice or a visible result.

| Journey | Name | Confirmed | Proposed | Requires Validation | Unresolved | Total |
|---|---|---|---|---|---|---|
| CJ-01 | Initiate a Voice Conversation | FR-CALL-001, FR-CALL-003, FR-CALL-013, FR-VOICE-001, FR-VOICE-002, FR-LANG-001, FR-LANG-002, FR-LANG-005, FR-LANG-010 | FR-CALL-002, FR-CALL-004, FR-CALL-005, FR-CALL-014, FR-RECORD-023, FR-CONSENT-001, FR-CONSENT-006 | FR-CALL-008, FR-LANG-003, FR-LANG-006 | — | 19 |
| CJ-02 | Discover Government Schemes | FR-CALL-011, FR-VOICE-003, FR-VOICE-004, FR-NEED-001 to FR-NEED-005, FR-DISC-001 to FR-DISC-006, FR-DISC-008 to FR-DISC-010 | FR-VOICE-006 to FR-VOICE-008, FR-NEED-006, FR-DISC-007, FR-DISC-011 | — | — | 23 |
| CJ-03 | Understand Scheme Eligibility | FR-VOICE-005, FR-LANG-009, FR-ELIG-001 to FR-ELIG-008 | FR-VOICE-006 | — | — | 11 |
| CJ-04 | Understand Benefits and Required Documents | FR-BENEFIT-001 to FR-BENEFIT-005, FR-DOC-001 to FR-DOC-003, FR-DOC-005 to FR-DOC-007, FR-CONSENT-008 | FR-DOC-004 | — | — | 13 |
| CJ-05 | Understand the Application Process | FR-CALL-006, FR-DISC-009, FR-APPLY-001 to FR-APPLY-007 | FR-VOICE-009, FR-APPLY-008, FR-ERROR-005 | FR-WA-004 | — | 13 |
| CJ-06 | Continue or Resume Assistance | FR-VOICE-004, FR-LANG-007, FR-CASE-001, FR-CASE-010, FR-CASE-015, FR-CASE-016, FR-RECORD-001, FR-RECORD-002, FR-CONSENT-002, FR-CONSENT-004, FR-CONSENT-008, FR-NOTIFY-003, FR-NOTIFY-005, FR-NOTIFY-006 | FR-CALL-010, FR-VOICE-006, FR-VOICE-007, FR-CASE-003 to FR-CASE-008, FR-CASE-011, FR-CASE-014, FR-RECORD-003, FR-RECORD-011, FR-RECORD-012, FR-RECORD-014, FR-RECORD-020, FR-RECORD-022, FR-CONSENT-001, FR-CONSENT-003, FR-CONSENT-005, FR-CONSENT-006, FR-CONSENT-010, FR-CONSENT-012, FR-CONSENT-016, FR-CONSENT-021, FR-ERROR-008, FR-ERROR-009 | — | FR-RECORD-004, FR-RECORD-013, FR-CONSENT-007, FR-CONSENT-009, FR-CONSENT-011, FR-CONSENT-013, FR-CONSENT-014 | 48 |
| CJ-07 | Receive Assistance Through WhatsApp | FR-NEED-001, FR-NEED-003, FR-APPLY-007, FR-CASE-015, FR-CASE-016, FR-RECORD-005, FR-WA-011, FR-WA-012, FR-NOTIFY-003 | FR-VOICE-006, FR-CONSENT-001 | FR-WA-001 to FR-WA-010, FR-WA-013, FR-NOTIFY-004 | — | 23 |
| CJ-08 | AI Cannot Provide a Verified Answer | FR-CALL-006, FR-CALL-012, FR-CALL-015, FR-VOICE-005, FR-VOICE-011, FR-DISC-009, FR-ERROR-004, FR-ERROR-006 | FR-CALL-009, FR-SCHEME-023 | — | — | 10 |
| CJ-09 | Conversation Failure and Recovery | FR-VOICE-010, FR-VOICE-011, FR-LANG-005, FR-LANG-010 | FR-CALL-007, FR-CALL-009, FR-CALL-010, FR-CASE-013, FR-ERROR-001, FR-ERROR-002, FR-ERROR-007 | FR-LANG-008, FR-ERROR-003 | — | 13 |
| AJ-01 | Access the Admin Platform | FR-AUTH-001, FR-AUTH-005, FR-ADMIN-001 | FR-AUTH-002 to FR-AUTH-004 | — | — | 6 |
| AJ-02 | Discover and Register Scheme Sources | FR-SOURCE-001 to FR-SOURCE-003, FR-SCHEME-004 | FR-SOURCE-008, FR-SOURCE-010, FR-PIPE-001 to FR-PIPE-004, FR-PIPE-007 | FR-PIPE-068 | — | 12 |
| AJ-03 | Collect Scheme Information | FR-SCHEME-001 | FR-SOURCE-006, FR-SOURCE-007, FR-SCHEME-022, FR-PIPE-005, FR-PIPE-008 to FR-PIPE-012, FR-PIPE-022, FR-PIPE-024, FR-PIPE-026, FR-PIPE-027 | FR-SOURCE-009, FR-PIPE-006, FR-PIPE-018, FR-PIPE-019, FR-PIPE-021 | — | 19 |
| AJ-04 | Review and Verify Scheme Information | FR-SOURCE-004, FR-VERIFY-001 to FR-VERIFY-003, FR-VERIFY-007, FR-SCHEME-002, FR-SCHEME-005, FR-SCHEME-007, FR-SCHEME-009, FR-PIPE-025, FR-PIPE-042 | FR-VERIFY-008, FR-SCHEME-006, FR-PIPE-028 to FR-PIPE-030, FR-PIPE-032 to FR-PIPE-034, FR-PIPE-036 to FR-PIPE-041, FR-PIPE-043 to FR-PIPE-046, FR-PIPE-065, FR-PIPE-066 | FR-PIPE-031 | — | 32 |
| AJ-05 | Approve and Publish Scheme Information | FR-SCHEME-010, FR-PIPE-047, FR-PIPE-049 | FR-PIPE-048 | — | — | 4 |
| AJ-06 | Update Existing Scheme Information | FR-SCHEME-003, FR-SCHEME-008, FR-PIPE-055, FR-PIPE-056 | FR-VERIFY-004 to FR-VERIFY-006, FR-SCHEME-012 to FR-SCHEME-021, FR-SCHEME-023, FR-PIPE-013, FR-PIPE-016, FR-PIPE-051, FR-PIPE-067 | FR-PIPE-014, FR-PIPE-015 | — | 24 |
| AJ-07 | Monitor Platform and Information Processing | FR-SOURCE-005, FR-CASE-012, FR-RECORD-006, FR-RECORD-007, FR-RECORD-009, FR-ADMIN-001 to FR-ADMIN-004, FR-ADMIN-008, FR-CASEADM-001 to FR-CASEADM-003 | FR-SOURCE-007, FR-RECORD-021, FR-ADMIN-006, FR-ADMIN-007, FR-ADMIN-009, FR-SCHEME-011, FR-ERROR-009, FR-PIPE-058, FR-PIPE-059, FR-PIPE-062 to FR-PIPE-064 | FR-RECORD-019, FR-WA-008 | FR-RECORD-008, FR-CONSENT-019, FR-CONSENT-020 | 30 |

- WhatsApp conversations (FR-WA-011, FR-WA-012) are Confirmed Scope. The other WhatsApp requirements and FR-NOTIFY-004 are V1 scope but Require Validation, because they depend on provider access.
- AJ-05, approval and publication, rests on confirmed requirements (DEC-016). Rejecting a draft (FR-PIPE-048) and several supporting rules are still Proposed.
- The decisions DEC-007 to DEC-020 are traced to requirements, journeys, NFRs, the System Context and open questions in FRD Section 10.5.
- Two Admin activities have no functional requirement: the Admin's own research before registration (UG-01) and platform configuration (UG-02).

### 10.2 Requirements mapped to a supporting process

These requirements are rules or internal processing. No actor performs them as a step, so they are not counted as journey coverage. The journeys that rely on them are named.

| Process | Requirements | Supports |
|---|---|---|
| Language readiness and faithful wording | FR-LANG-004 (V), FR-LANG-011 (C) | CJ-01 to CJ-09 |
| Keeping unapproved information away from citizens | FR-VERIFY-009 (C), FR-PIPE-017 (P), FR-PIPE-020 (P), FR-PIPE-023 (P), FR-PIPE-050 (C), FR-PIPE-052 (C) | CJ-02 to CJ-05, CJ-08, AJ-03 to AJ-06 |
| Version and change history | FR-PIPE-053 (C), FR-PIPE-054 (C), FR-PIPE-057 (C) | AJ-05, AJ-06 |
| Safe repetition and recovery of processing | FR-PIPE-035 (P), FR-PIPE-060 (P), FR-PIPE-061 (P) | AJ-03, AJ-07 |
| Consent enforcement and temporary call information | FR-CONSENT-015 (U), FR-CONSENT-017 (P), FR-CONSENT-018 (U), FR-RECORD-010 (C), FR-RECORD-016 (U), FR-RECORD-017 (U), FR-RECORD-018 (P) | CJ-06, CJ-07, CJ-09, AJ-07 |
| Access control and access logging | FR-AUTH-006 (C), FR-RECORD-015 (P) | AJ-01, AJ-07 |
| Consistent linking of records | FR-CASE-002 (C) | CJ-06 |
| Plain error messages without technical detail | FR-ERROR-010 (C) | CJ-09 |

### 10.2.1 Result of the audit

| Group | Confirmed | Proposed | Requires Validation | Unresolved | Total |
|---|---|---|---|---|---|
| Active requirements in the FRD | 126 | 127 | 28 | 14 | **295** |
| Traced to an actor journey (10.1) | 115 | 118 | 27 | 10 | **270** |
| Traced to a supporting process (10.2) | 11 | 9 | 1 | 4 | **25** |
| Not mapped | 0 | 0 | 0 | 0 | **0** |
| Withdrawn, outside the scope | — | — | — | — | 17 |

The FRD also lists 17 withdrawn requirements, which are outside the product scope and not used here: FR-HUMAN-001 to FR-HUMAN-010, FR-CASE-009, FR-ADMIN-005, FR-CASEADM-004 to FR-CASEADM-006, FR-NOTIFY-001 and FR-NOTIFY-002.

**Limit of this audit:** a requirement counts as traced when a journey step or process names it. This shows where it belongs. It does not prove that the journey covers every acceptance criterion.

### 10.3 Related non-functional requirements

These set the quality expected in the journeys. Most of their target values are still open.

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

## 11. Assumptions and Open Questions

### 11.1 Assumptions

None of these is an approved decision.

| ID | Assumption used here |
|---|---|
| UA-01 | Withdrawn: that "Admin" and "Super Admin" are the same person is now decided (DEC-008) |
| UA-02 | The "WhatsApp User" in the FRD is the Citizen |
| UA-03 | Scheme research on the internet is done by the Admin outside the platform |
| UA-04 | Manual upload and entry must work even where AI-assisted collection and extraction are not available |
| UA-05 | Order of opening in CJ-01: greeting, disclosure, language, information notice. It is only for illustration (OQ-019). Decided is only that the disclosure comes before questions about the citizen's situation |
| UA-06 | Journeys describe V1 as a whole, not the proposed prototype or pilot stages |

### 11.2 Contradictions and unclear points in existing documents

| ID | Finding | State |
|---|---|---|
| UC-01 | FR-CONSENT-006 referred a citizen's question to the project owner, against DEC-001 and BR-050 | **Corrected** in FRD 1.5 |
| UC-02 | FR-PIPE-062, an administrative function, was linked to Vision 17.2 on citizen assistance | **Corrected** in FRD 1.5 |
| UC-03 | "Super Admin" and "Admin" named the same actor | **Resolved** by DEC-008. All documents use "Admin"; old records keep the earlier word |
| UC-04 | The vision listed WhatsApp in V1 as only Proposed | **Resolved** by DEC-003 and DEC-004. Provider access stays open (OQ-004) |
| UC-05 | The journey brief asked for overall results ("potentially eligible"), while the FRD groups single conditions | **Open**, UD-03. Both are shown |
| UC-06 | Using only verified information is a confirmed principle, but the controls that enforce it before release were only Proposed | **Resolved** by DEC-016 and DEC-017: FR-PIPE-047, FR-PIPE-049, FR-PIPE-050, FR-PIPE-052 and FR-SCHEME-010 are Confirmed and Must Have |
| UC-07 | FR-CALL-015 (no person available) was Confirmed, but telling callers that the assistant is automated (FR-CALL-013) was only Proposed | **Resolved** by DEC-012 (OQ-021). FR-CALL-013 is Confirmed Scope |
| UC-08 | The vision names future Data Manager, Scheme Reviewer and Auditor roles, and "managing authorized user access" | **Clarified**: not V1 actors. The meaning of user management stays open (OQ-024) |
| UC-09 | FR-RECORD-007 refers to OQ-008, but OQ-008 did not list it | **Corrected** in FRD 1.5 |
| UC-10 | The NFR listed this document as missing | **Corrected** in NFR 0.4 |
| UC-11 | Version 1.0 of the vision had human assistance as a long-term direction. It was removed without stating that this changed the long-term vision | **Resolved** by DEC-013: human assistance is excluded from the long-term vision |
| UC-12 | The FRD has both approval (FR-PIPE-047) and release (FR-SCHEME-010). It suggested two steps but did not decide this | **Resolved** by DEC-020: two separate Admin steps |
| UC-13 | DEC-003 excluded a conversational WhatsApp assistant, while the later System Context brief spoke of citizens interacting through WhatsApp | **Resolved** by DEC-006: conversations by text message are in V1 |
| UC-14 | Earlier versions ranked the phone as the primary and WhatsApp as a supporting channel | **Resolved** by DEC-007: both are primary |
| UC-15 | NFR-SEC-001, FR-AUTH-005 and FR-CASE-012 refused every person except the signed-in Admin, which would have blocked the Case File link in DEC-015 | **Corrected** in FRD 1.10 and NFR 0.9 with one narrow exception. The design of the link is open (OQ-054) |
| UC-16 | DEC-005 lets the phone service start first, while DEC-007 confirms both channels as primary | **Resolved:** the project owner reaffirmed DEC-005 on 17 December 2026. It concerns the start date only |

### 11.3 Potential requirements gaps

| ID | Gap | Effect |
|---|---|---|
| UG-01 | No functional requirement covers the Admin's research of schemes and sources before registration | AJ-02 step 1 has no requirement. It may simply remain outside the platform. AI-assisted suggestions are covered by FR-PIPE-068 |
| UG-02 | The Vision names administrative configuration as an Admin responsibility, but no functional requirement covers it. The FRD covers sign-in, monitoring and records, but not changing settings such as limits or notice texts | Not described in AJ-07. NFR-MAINT-004 mentions safe changes of settings |
| UG-03 | No recovery route for the Admin's access is defined, only that one is needed. Now recorded as OQ-050 | AJ-01 cannot be completed after a loss of access |
| UG-04 | Nothing defines how the outcome of a data request or withdrawal reaches the citizen without a call from a person | CJ-06 Part E stops at the recorded request |
| UG-05 | Giving a web address or long source name by voice is not specified | CJ-05 step 5 gives the source by name only |
| UG-06 | No requirement describes a citizen-facing message when all phone lines are in use. Only the NFR addresses full capacity (NFR-SCALE-002) | Not described in CJ-01 |

### 11.4 Decision register

**Confirmed decisions**

| Decision | Recorded as |
|---|---|
| Exactly two human actors: Citizen and Admin | DEC-002 |
| The Admin combines the research and review of schemes | DEC-002 |
| The AI assistant handles citizen assistance independently | DEC-001 |
| No human operator, callback, escalation or handoff | DEC-001 |
| The Admin does not answer or join citizen calls | DEC-001, DEC-002 |
| WhatsApp belongs to V1 | DEC-003 |
| All WhatsApp features in Vision 13.3 belong to V1 | DEC-004 |
| The phone service may start before WhatsApp is ready | DEC-005 |
| Citizens can hold AI conversations by WhatsApp text message, under the same rules as on the phone | DEC-006 |
| Voice calling and WhatsApp are the two primary V1 channels | DEC-007 |
| "Admin" is the only name for the administrative person and role | DEC-008 |
| Scheme information is collected by the Admin and with AI assistance, with Admin review and approval | DEC-009 |
| Citizen information and scheme information are separate domains | DEC-010 |
| Applications are link-only in V1 | DEC-011 |
| Citizens are told about the AI assistant, outside speech processing and the use of their information | DEC-012 |
| Human assistance is excluded from the long-term vision | DEC-013 |
| WhatsApp users receive the Case File PDF as an attachment | DEC-014 |
| Voice-only citizens receive an SMS with a secure, time-limited link to the Case File PDF | DEC-015 |
| Admin approval is mandatory before scheme information is published | DEC-016 |
| Only approved scheme information reaches the assistant, and no automated function can approve or publish it | DEC-017 |
| A scheme may be published with some details unconfirmed, under eight conditions | DEC-018 |
| No second human approver in V1; compensating safeguards instead | DEC-019 |
| Approval and publication are two separate Admin steps | DEC-020 |

**Decisions still open.** Nothing in this list is approved.

| ID | Question | Related |
|---|---|---|
| UD-01 | **Decided.** Admin approval, blocking of incomplete drafts and publication are Must Have for V1 (DEC-016). The publication conditions are decided at product level (DEC-018); the detailed rules stay open | OQ-032, OQ-051, UC-06 |
| UD-02 | **Decided.** WhatsApp and all its features are in V1 (DEC-003, DEC-004, DEC-007), and the phone service may start first (DEC-005). Only provider access remains to be validated | OQ-004, UC-04 |
| UD-03 | Should citizens hear one overall indication, or only the result for each condition? | UC-05 |
| UD-04 | In which order do the greeting, disclosure, language choice and notice come? | OQ-019, OQ-006 |
| UD-05 | Closed: the corrections to FR-CONSENT-006 and FR-PIPE-062 were requested and made in FRD 1.5 | UC-01, UC-02 |
| UD-06 | How does the only Admin regain access securely after losing it? | OQ-050, ND-04, UG-03 |
| UD-07 | Is returning-caller recognition wanted in V1, and how is a caller verified? | OQ-008 |
| UD-08 | **Decided.** Yes, under eight conditions (DEC-018) | OQ-032 |
| UD-09 | How does a citizen receive the outcome of a data request, and must a contact for such questions be published? | OQ-046, OQ-014, UG-04 |
| UD-10 | Which platform settings must the Admin be able to change on the website? | UG-02 |
| UD-11 | **Decided.** All documents use "Admin" (DEC-008) | UC-03 |
| UD-12 | **Decided.** Two separate Admin steps (DEC-020) | OQ-051, UC-12 |
| UD-13 | What is the consent mechanism and its wording? | OQ-006 |
| UD-14 | Which rules apply to minor callers, to callers acting for a minor and to information kept about them? | OQ-007, OQ-018, OQ-040, OQ-041 |
| UD-15 | **Decided.** No second human approver in V1; compensating safeguards instead (DEC-019) | OQ-033 |
| UD-16 | How are conflicting official sources resolved, and do citizens hear both versions? | OQ-011 |
| UD-17 | How does a WhatsApp conversation work in detail: notice, consent, languages, sensitive details, received files, link with calls and end? | OQ-052 |
| UD-18 | **Decided.** The phone service may still start before WhatsApp, although both channels are primary (DEC-005, reaffirmed on 17 December 2026) | UC-16 |
| UD-19 | How is the Case File link protected, how long is it valid, and what happens after a failed delivery? | OQ-053, OQ-054 |
| UD-20 | Which Case File route applies to a caller who also uses WhatsApp, and what is offered to a citizen who cannot open a link? The routes themselves are decided (OQ-009) | OQ-055 |
| UD-21 | **Decided.** FR-PIPE-050 and FR-PIPE-052 are Must Have for V1 (DEC-017) | UC-06 |

The other open questions named in the journeys keep their entry in FRD Section 13. This document resolves none of them.

### 11.5 Deferred until after architecture design

- How a call, message or processing failure is detected and recovered internally.
- How approved information is stored, searched and delivered to the assistant.
- Session and sign-in mechanisms, after ND-04 is decided.
- Choice and limits of telephony, speech, AI, WhatsApp and SMS providers (OQ-002, OQ-004, OQ-010, OQ-045, OQ-053).
- Design of the Case File link (OQ-054).
- Waiting times and retry limits that need measurement (OQ-028, OQ-036, NFR targets).

## 12. Review Checklist

The author has checked the draft against these points. The boxes are left open for the project owner.

- [ ] Exactly two human actors: Citizen and Admin.
- [ ] No human support operator.
- [ ] No human handoff, callback, transfer or escalation.
- [ ] The AI assistant handles all citizen conversations.
- [ ] The Admin manages scheme information and the platform, and has no contact with citizens.
- [ ] Voice calling and WhatsApp are both primary citizen channels.
- [ ] WhatsApp carries two-way AI conversations and the Case File PDF, and provider-dependent features are shown as requiring validation.
- [ ] Voice-only citizens receive an SMS with a secure, time-limited link, and delivery is never claimed without confirmation.
- [ ] Citizens are told about the AI assistant and outside processing before they describe their situation.
- [ ] Applications are link-only.
- [ ] The website is Admin-only.
- [ ] The V1 scope is preserved: Rajasthan, and education and scholarships.
- [ ] Every journey has requirement traceability. Internal rules are mapped separately, and gaps are named.
- [ ] Research, collection, review, verification, conflict resolution, approval and publication are separate stages of one Admin.
- [ ] All diagrams match the written journeys.
- [ ] Unresolved decisions are recorded in Section 11.
- [ ] No requirement, scheme rule or provider capability has been invented.

## 13. Change History

| Version | Date | Description | Author |
|---|---|---|---|
| 0.1 – Draft | 16 December 2026 | First draft: 9 citizen journeys, 7 Admin journeys, 21 exception flows and 6 diagrams, based on Vision 1.1, FRD 1.4 and NFR 0.3 | Project Owner / Individual Project |
| 0.2 – Draft | 16 December 2026 | Aligned with Vision 1.2, FRD 1.5 and NFR 0.4: DEC-002 added; traceability repeated, with internal rules separated from actor journeys; stages from research to publication, a consent and minors overview, and a decision register added; CJ-07 marked as conditional. Journeys, exception flows and diagrams keep their number and IDs | Project Owner / Individual Project |
| 0.3 – Draft | 16 December 2026 | Recorded DEC-003: WhatsApp confirmed as a V1 supporting channel. CJ-07 keeps its steps, and its features stay Proposed | Project Owner / Individual Project |
| 0.4 – Draft | 16 December 2026 | Recorded DEC-004: all supporting WhatsApp features are V1 scope. Statuses and traceability counts updated; the steps of CJ-07 are unchanged | Project Owner / Individual Project |
| 0.5 – Draft | 16 December 2026 | Recorded DEC-005: the phone service may start before WhatsApp is ready. UD-02 decided | Project Owner / Individual Project |
| 0.6 – Draft | 17 December 2026 | Recorded DEC-006: CJ-07 and its diagram now include AI conversations by WhatsApp text message. UC-13 and UD-17 added. Traceability updated | Project Owner / Individual Project |
| 0.7 – Draft | 17 December 2026 | Applied DEC-007 to DEC-015. CJ-07 is now a complete two-way journey with the Case File PDF. CJ-06 has a new Part C on the SMS link. CJ-01, CJ-04, CJ-05, AJ-02, AJ-03 and AJ-07 revised. EX-22 to EX-25, UC-14 to UC-16 and UD-18 to UD-20 added. UC-03, UC-07, UC-11 and UD-11 settled. Diagrams 9.1 and 9.6 changed. DEC-005 reaffirmed, UD-18 decided | Project Owner / Individual Project |
| 0.8 – Draft | 17 December 2026 | Applied DEC-016: approval and release in AJ-05 are confirmed. UD-01 decided, UC-06 largely resolved, UD-21 added. Traceability updated | Project Owner / Individual Project |
| 0.9 – Draft | 17 December 2026 | Applied DEC-017: FR-PIPE-050 and FR-PIPE-052 are confirmed. UC-06 resolved, UD-21 decided | Project Owner / Individual Project |
| 0.10 – Draft | 19 December 2026 | Applied DEC-018 to DEC-020: AJ-05 has a separate publication step with preview, a review checklist and the single-Admin safeguards. UC-12 resolved; UD-08, UD-12 and UD-15 decided. Scheme lifecycle diagrams updated. The open question on AJ-05 now also names the review checklist. Three diagram labels in Sections 9.1 to 9.3 now say "approved and published" (DEC-020), as in docs/OVERALL_WORKFLOW.md | Project Owner / Individual Project |
| 0.10 – Approved | 19 December 2026 | Version 0.10 approved by the project owner. Status and approval records updated. No requirement, priority, decision, diagram or ID changed | Project Owner / Individual Project |
