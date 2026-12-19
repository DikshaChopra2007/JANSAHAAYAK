# JANSAHAAYAK — System Context Architecture

> **APPROVED** — Version 0.6, approved by the project owner on 19 December 2026. This document describes intended architecture at C4 Level 1. Nothing in it has been built, and no provider has been selected.

## 1. Document Information

| Field | Detail |
|---|---|
| Document title | JANSAHAAYAK — System Context Architecture |
| Project name | JANSAHAAYAK |
| Architecture activity | A01 — System Context |
| Architecture level | C4 Model, Level 1 (System Context) |
| Version | 0.6 – Approved |
| Status | APPROVED |
| Date | Created 16 December 2026; last updated 19 December 2026 |
| Location | docs/architecture/SYSTEM_CONTEXT.md |
| Diagram file | docs/architecture/system-context.drawio |
| Approved by / date | Project Owner, 19 December 2026 |

### 1.1 Purpose

This document shows JANSAHAAYAK as one system, who uses it, and which external systems and information sources it touches. It sets the boundary that all later architecture activities must respect. It records decisions already made and makes no new product, provider or technology decision.

### 1.2 Sources

| Source | Version | Used for |
|---|---|---|
| docs/PROJECT_VISION.md (Vision) | 1.10 – Approved | Purpose, scope, boundaries, decisions DEC-001 to DEC-020 |
| docs/FUNCTIONAL_REQUIREMENTS.md (FRD) | 1.13 – Approved | Evidence for each interaction, and open questions (OQ) |
| docs/NON_FUNCTIONAL_REQUIREMENTS.md (NFR) | 0.12 – Approved | Decisions on providers and data location (ND) |
| docs/USER_JOURNEYS.md | 0.10 – Approved | Citizen and Admin behaviour |
| Project owner's brief for this activity | 16 December 2026 | First scope of this activity |
| Project owner's decisions | 17 December 2026 | DEC-007 to DEC-020. Vision 26.3 maps the owner's numbering for DEC-007 to DEC-015 |

**All sources are approved.** The project owner approved Vision 1.10, FRD 1.13, NFR 0.12 and User Journeys 0.10 on 19 December 2026, together with this document (version 0.6). Confirmed decisions are still used here as decisions; items marked Proposed, Unknown or open stay so.

### 1.3 Status labels

| Label | Meaning here |
|---|---|
| **Confirmed** | Decided by the project owner or confirmed in the Vision or FRD. It does not mean built or operational |
| **Proposed** | Recommended in the source documents but not approved |
| **Optional** | A candidate the service can work without |
| **Unknown** | No decision exists |

A confirmed integration can still depend on a provider that has not been selected or validated. Where that is so, the text says it separately.

---

## 2. System Purpose

| Question | Answer |
|---|---|
| What is it? | A voice-first, multilingual, AI-operated government assistance platform. It is an individual public-service project, not a government service, and has no government endorsement or partnership |
| Why does it exist? | Publishing scheme information does not make it usable. Citizens may struggle to find a scheme, understand its conditions, prepare documents and reach the right official channel |
| What problem does it address? | Scattered information, low awareness of schemes, unclear eligibility conditions, language and digital barriers, complex procedures, and a lack of personal explanation |
| Who benefits? | Citizens in Rajasthan, starting with students and families who need education or scholarship assistance |
| How is it used? | Citizens use one of two primary channels: they call and speak with an AI assistant, or hold a conversation with it on WhatsApp. With their agreement they receive a Case File as a PDF. The Admin maintains the scheme information behind the answers |

**Broad capabilities:** scheme discovery, eligibility guidance, document and application guidance, honest limits with direction to official channels, and controlled management of scheme information.

JANSAHAAYAK gives guidance, not decisions. It does not approve benefits, guarantee eligibility or replace official portals.

---

## 3. System Scope

### 3.1 Included in V1

| Area | V1 scope | Status | Evidence |
|---|---|---|---|
| Geography | Rajasthan | Confirmed | Vision 11.1 |
| Schemes | Rajasthan Government schemes, and Central Government schemes applicable to eligible citizens in Rajasthan | Confirmed | Vision 11.1, 14.1 |
| Sector | Education and scholarships, the only V1 sector | Confirmed | Vision 14.2 |
| Languages | Hindi, English and Rajasthani | Confirmed scope; quality, and the Rajasthani varieties, need validation | Vision 12 |
| Citizen channel 1 | Voice calling, a primary channel | Confirmed | Vision 13.1, DEC-007 |
| Citizen channel 2 | WhatsApp, a primary channel: two-way AI conversations, written information and the Case File PDF | Confirmed | DEC-004, DEC-006, DEC-007, DEC-014 |
| Case File delivery | PDF as a WhatsApp attachment; for voice-only citizens an SMS with a secure, time-limited link | Confirmed | DEC-014, DEC-015 |
| Scheme collection | By the Admin and with AI assistance, always with Admin review and approval | Confirmed; sources and access not decided | DEC-009 |
| Applications | Link-only: official links and guidance | Confirmed | DEC-011 |
| Disclosure | Citizens are told about the AI assistant, outside speech processing and the use of their information | Confirmed; wording open | DEC-012 |
| Citizen assistance | Handled only by the AI assistant | Confirmed | DEC-001 |
| Administration | One Admin, through an admin-only website | Confirmed | Vision 13.2, DEC-002 |

The exact scheme catalogue is not yet defined (OQ-001).

### 3.2 What WhatsApp covers in V1

| Confirmed features | Not included or not confirmed |
|---|---|
| **Two-way AI conversation** (DEC-006, DEC-007). Text messages are the confirmed form | Voice notes from citizens: not confirmed, need validation |
| **Case File PDF as a document attachment** (DEC-014) | Applying or signing in to a portal: not included (DEC-011) |
| Assistance summary (DEC-004) | Document and image uploads: not confirmed, need validation |
| Scheme information (DEC-004) | Application submission: not included |
| Official links (DEC-004) | Messages that the citizen has not agreed to, apart from replies in a conversation the citizen started |
| Document checklist (DEC-004) | |
| Application procedure guidance (DEC-004) | |
| Assistance reference number (DEC-004) | |
| Follow-up information, with consent (DEC-004) | |

A WhatsApp conversation follows the same rules as a call: disclosure first, verified information only, guidance and not decisions, honest limits, and no human operator (FR-WA-011, FR-WA-012). If a citizen sends content that is not supported, the assistant asks them to write or call (FR-WA-009). The details of a conversation are open (OQ-052).

The channel is confirmed. The provider or integration method is not selected, and access, message types and document delivery must be validated (OQ-004). The phone service may start first (DEC-005), but V1 is complete only with both channels.

### 3.3 Admin responsibilities

The single Admin researches and collects scheme information, reviews what AI-assisted collection proposes, and verifies, corrects, approves or rejects, and updates it. The Admin also operates the platform, monitors it and manages records. The Admin never answers, joins or returns a citizen's conversation.

### 3.4 Outside the current scope

- Other states, national coverage and other sectors.
- Submitting or tracking applications, signing in to portals, and filling in government forms (DEC-011).
- Official eligibility decisions, and checking citizens' documents.
- Integration with government systems or databases. No authorization exists.
- Human operators, callbacks, call transfer, escalation or handoff. These are also excluded from the long-term vision (DEC-013).
- A citizen website, mobile application or mandatory account.
- Routine storage of full call audio.

### 3.5 Long-term vision, not V1

| Possibility | Condition |
|---|---|
| Healthcare, social welfare, and identity and civil documentation | Later releases; no dates |
| Expansion beyond Rajasthan | Possible; nothing committed |
| Further administrative roles | Needs a new decision |
| Connection to authorized application systems | Outside the V1 commitment. Only with authorized access and a new decision (DEC-011) |

None of these appears in the diagrams. Human assistance is not a future possibility: DEC-013 excludes it permanently.

---

## 4. System Boundary

### 4.1 Inside JANSAHAAYAK

At this level JANSAHAAYAK is **one system** (SYS-01). The list describes its responsibilities. It does not describe separate systems, containers or services.

| Responsibility | Status in the source documents |
|---|---|
| Voice-based citizen assistance, including the AI assistant | Confirmed |
| WhatsApp-based citizen assistance (two-way conversations, written information, Case File PDF) | Confirmed; delivery needs validation |
| Scheme discovery and information retrieval | Confirmed |
| Eligibility, document and application guidance | Confirmed |
| Assistance records and the Service-Readiness Case File, generated as a PDF | Confirmed; contents Proposed |
| Control of access through a Case File link | Confirmed; design open (OQ-054) |
| Scheme information management, sources and verification status | Confirmed |
| Admin review of scheme information against its source | Confirmed |
| Mandatory Admin approval, then a separate publication step; only approved and published information reaches the assistant; no automated approval; controlled partial publication; safeguards for the single Admin | Confirmed (DEC-016 to DEC-020); detailed rules open (OQ-032) |
| Scheme data collection, by the Admin and with AI assistance | Confirmed as a direction (DEC-009); detailed requirements Proposed (OQ-029) |
| AI-assisted extraction from official documents | Requires validation (FR-PIPE-018, FR-PIPE-019) |
| Administrative management and monitoring | Confirmed |

### 4.2 Outside JANSAHAAYAK

- The Citizen and the Admin as people.
- The public telephone network and the telephony service.
- The WhatsApp Business Platform.
- The SMS delivery service.
- Official government information sources and their publications.
- Official application channels, where citizens apply.
- Any speech or AI provider that may be chosen later.

### 4.3 Boundary decisions

| Element | Side | Reason |
|---|---|---|
| AI assistant | Inside | It is a capability of the system, not an actor (DEC-002). If an outside AI provider is used, only that provider's service is external |
| Admin website | Inside | It is JANSAHAAYAK's own interface. The Admin is the person outside it |
| WhatsApp channel behaviour (what is sent, consent, limits) | Inside | JANSAHAAYAK decides the content and when it may be sent |
| WhatsApp Business Platform (message transport) | Outside | It is operated by a third party under its own rules |
| Case File, its PDF and access through the link | Inside | JANSAHAAYAK generates the PDF and decides who may open it |
| SMS delivery service (message transport) | Outside | It carries only the SMS with the link, not the PDF |
| Conversation and guidance, by call or WhatsApp | Inside | This is the core service |
| Phone number and call delivery | Outside | A provider must carry calls; it is not selected |
| Approved scheme information | Inside | The Admin verifies and maintains it here |
| Original notifications, guidelines and portals | Outside | Government authorities own and change them |
| Decision on eligibility, and the application itself | Outside | Only the responsible authority decides, and citizens apply there directly |

### 4.4 Who is responsible for what

| JANSAHAAYAK | External parties |
|---|---|
| Correct, source-backed and understandable guidance | Issuing official scheme information (government authorities) |
| Honest limits, and naming the official channel | Deciding on applications and benefits (government authorities) |
| Consent, minimum information and control of what is published | Carrying calls (telephony provider) |
| Content and timing of WhatsApp messages and SMS | Transporting the messages (WhatsApp platform, SMS provider) |

---

## 5. Human Actors

There are exactly **two** human actors (DEC-002).

| Actor ID | Actor | Description | Responsibilities |
|---|---|---|---|
| ACT-01 | Citizen | Primary user. A person seeking education or scholarship information, for themselves or for someone else | Calls JANSAHAAYAK or holds a conversation on WhatsApp, explains the need, provides relevant circumstances, agrees to or refuses records and messages, receives the Case File, and applies through the official portal |
| ACT-02 | Admin | Platform administrator. One person, the project owner | Manages the platform; researches and collects scheme information; reviews AI-assisted extraction; verifies, corrects, approves or rejects it, and keeps it up to date |

- "Admin" is the only name for this person and role (DEC-008). Earlier documents also said "Super Admin". No different permission level was found.
- The "WhatsApp User" in FRD Section 4.6 is the Citizen on WhatsApp.
- The AI assistant is an internal capability and not an actor.
- Scheme research, verification and review are tasks of the Admin and not separate roles.

---

## 6. Stakeholders

Stakeholders have an interest in JANSAHAAYAK. Being listed here does not make them an actor or an integrated system.

| Stakeholder | Interest | Relationship | Interacts directly? | Status |
|---|---|---|---|---|
| Citizens | Understandable and reliable guidance | Primary users | Yes, as ACT-01 | Confirmed |
| Platform owner | A useful, trustworthy and manageable service | Owns and operates it; also the Admin | Yes, as ACT-02 | Confirmed |
| Government departments and scheme-owning authorities (Rajasthan and Central) | Correct representation of their schemes; better prepared applicants | Their published information is used and citizens are directed to them. **No partnership, agreement or endorsement exists** | No | Confirmed as a source only |
| Telephony, WhatsApp and SMS providers | Use of their service within their terms | Suppliers | Through their service, not as people | The need is confirmed. No provider is selected |
| Possible AI and speech providers | Use of their service within their terms | Possible suppliers | Not decided | Anticipated |
| Data protection, telecommunications and other public authorities | Lawful handling of personal data, calls and messages | Their rules may apply; legal review is pending (OQ-014) | No | Anticipated |

---

## 7. External Systems and Information Sources

### 7.1 Included in the main diagram

**EXT-01 — WhatsApp Business Platform**

| Field | Detail |
|---|---|
| Category | External messaging platform |
| Purpose | Carries WhatsApp messages between JANSAHAAYAK and the citizen |
| Interaction | Citizens' messages arrive through it, and JANSAHAAYAK sends answers and agreed information through it. The integration method is open |
| Information exchanged | Phone number, the citizen's messages, the assistant's answers, agreed written information, the Case File PDF, and delivery results where available |
| Status | **Confirmed** V1 integration category. Provider, method, access and exact capabilities are open (OQ-004) |
| Dependency | Yes, for the WhatsApp channel. The voice channel works without it |
| Evidence | DEC-004, DEC-006, DEC-007, DEC-014; FR-WA-001 to FR-WA-013; FR-NOTIFY-004 |

**EXT-02 — Telephony Service**

| Field | Detail |
|---|---|
| Category | External telephony service |
| Purpose | Provides the phone number and carries citizen calls |
| Interaction | Delivers an incoming call and carries speech in both directions. The method is open |
| Information exchanged | Caller number where provided, call audio, and call start and end |
| Status | The need is **Confirmed**, because voice calling is confirmed. The provider is **Unknown** (OQ-010) |
| Dependency | Yes, critical. Without it citizens cannot call |
| Evidence | Vision 13.1, 13.4 and constraint C4; FR-CALL-001; FRD 4.5 and 11.3 |

**EXT-03 — Official Government Information Sources**

| Field | Detail |
|---|---|
| Category | External information sources: department websites, scheme portals, notifications, circulars and official documents of the Rajasthan and Central Governments |
| Purpose | The authority for every scheme detail |
| Interaction | **No system connection is confirmed.** The Admin reads these sources and brings the information into JANSAHAAYAK. AI-assisted collection is decided (DEC-009), but not from which sources or how |
| Information exchanged | Published scheme information, documents and dates, carried by the Admin |
| Status | **Confirmed** as a source. The list of sources, access methods and permissions for automated access are not decided (Section 7.2). No API, database access or partnership is assumed |
| Dependency | Yes, for content. No technical dependency is confirmed |
| Evidence | Vision 20; FR-SOURCE-001, FR-VERIFY-001; FRD 4.4; BR-004 |

**EXT-04 — Official Application Channels**

| Field | Detail |
|---|---|
| Category | External portals and offices where citizens apply |
| Purpose | The place where an application is made and decided |
| Interaction | **No connection.** Link-only (DEC-011). JANSAHAAYAK explains the steps and gives the official link. The citizen opens the portal and applies there. JANSAHAAYAK does not submit, sign in or retrieve a status |
| Information exchanged | None with JANSAHAAYAK |
| Status | **Confirmed** as a destination. Integration is outside the V1 commitment |
| Dependency | No technical dependency |
| Evidence | FR-APPLY-002, FR-APPLY-007; BR-008; Vision 24 and constraint C2 |

**EXT-07 — SMS Delivery Service**

| Field | Detail |
|---|---|
| Category | External SMS delivery |
| Purpose | Sends a voice-only citizen the link to the Case File PDF |
| Interaction | JANSAHAAYAK hands over the SMS text. The service delivers it and may report the result. The method is open |
| Information exchanged | Phone number, SMS text with the secure, time-limited link, and delivery result where available. Never the PDF itself |
| Status | The need is **Confirmed** (DEC-015). The provider is **Unknown** (OQ-053) |
| Dependency | Yes, for Case File delivery to voice-only citizens. Guidance by voice works without it |
| Evidence | DEC-015; FR-NOTIFY-003, FR-NOTIFY-005, FR-NOTIFY-006, FR-ERROR-009 |

EXT-03 and EXT-04 are shown so that readers can see where information comes from and where citizens go. The diagram marks both as not connected.

### 7.2 Not confirmed: kept out of the main diagram

These appear only in the separate view in Section 14.2.

| External ID | Name | Category | Purpose | Interaction and information | Status | Dependency | Evidence |
|---|---|---|---|---|---|---|---|
| EXT-05 | Speech services | Speech-to-text and text-to-speech | Turn speech into text and text into speech | Citizen speech and spoken answers | Unknown. Outside processing is possible, and citizens are told so (DEC-012), but whether this is a separate external service, and which, is not decided | Likely | Vision C4, A2; OQ-002, OQ-045 |
| EXT-06 | AI language service | AI provider | Language understanding and answers, and possibly extraction | Conversation text, approved scheme information | Unknown. An outside provider is mentioned as a possibility | Not decided | Vision 19.5; OQ-045 |
| EXT-03 (automated) | AI-assisted collection from official sources | Collection of public information | Collect new or changed information | Public documents and pages, only where retrieval is permitted | AI assistance is decided (DEC-009). Sources, access and permission are not, and no website is assumed to allow it | No. Manual collection must work without it | FR-PIPE-006, FR-PIPE-014, FR-PIPE-068; OQ-029, OQ-030 |

### 7.3 Considered and left out

| Candidate | Reason |
|---|---|
| Government databases and APIs | No authorization or access exists (Vision C2) |
| Integrated application portals | V1 is link-only (DEC-011). Portals appear only as a destination (EXT-04) |
| External identity provider | No requirement names one. How the Admin signs in belongs to later activities |
| Government departments as systems | They are organizations and stakeholders, not software systems |
| Hosting and monitoring services | Deployment detail, outside Level 1 |

---

## 8. System Interactions and Relationships

### 8.1 Interactions across the JANSAHAAYAK boundary

| ID | Between | Started by | Trigger | Sent to JANSAHAAYAK | Returned by JANSAHAAYAK | Direction and timing | Status |
|---|---|---|---|---|---|---|---|
| SCI-01 | Citizen ↔ JANSAHAAYAK, **voice call** | Citizen | The citizen needs information about a scheme | Questions, relevant circumstances, language choice, consent or refusal | Spoken guidance, questions, sources, official channel, honest limits | Two-way, live | Confirmed |
| SCI-02 | Citizen ↔ JANSAHAAYAK, **WhatsApp** | The citizen, by writing; or JANSAHAAYAK, after the citizen agrees | The citizen has a question, or agreed to receive information | Questions, relevant circumstances, agreement, request to stop | Guidance, questions, sources, official links, honest limits, the DEC-004 information and the Case File PDF | Two-way, by message; not live like a call | Confirmed; provider validation open |
| SCI-03 | Admin ↔ JANSAHAAYAK, **admin website** | Admin | Scheme work, a review that is due, or monitoring | Scheme information, official documents and sources, review of AI-assisted extraction, corrections, approval or rejection | Scheme status, items to review, records, operational information | Two-way, interactive | Confirmed |
| SCI-04 | JANSAHAAYAK ↔ WhatsApp Business Platform | Either | A citizen writes, or an agreed message or document must be sent | The citizen's messages; delivery results where available | Answers, agreed messages and the Case File PDF | Two-way, by message | Confirmed; provider and access need validation |
| SCI-05 | Telephony Service ↔ JANSAHAAYAK | Telephony Service | An incoming call | The call, the citizen's speech, caller number where provided | Spoken answers | Two-way, live | Confirmed need; provider unknown |
| SCI-08 | JANSAHAAYAK ↔ SMS Delivery Service | JANSAHAAYAK | A voice-only citizen agreed to receive the Case File | Delivery result where available | SMS with the secure, time-limited link | Mainly outgoing | Confirmed need; provider unknown |
| SCI-09 | Citizen ↔ JANSAHAAYAK, **Case File link** | Citizen | The citizen opens the link in the SMS | The opened link | The one Case File PDF while the link is valid; otherwise no content | Two-way, on request | Confirmed; link design open (OQ-054) |

On both channels the citizen is told about the AI assistant, outside speech processing and the use of their information before being asked about their situation (DEC-012). Nothing is reported as delivered unless the delivery status confirms it.

SCI-01 and SCI-02 describe **what the citizen does with JANSAHAAYAK**. SCI-05 and SCI-04 describe **the external service that carries it**. Each pair is one exchange seen from two sides, not two separate exchanges.

### 8.2 Related interactions outside the boundary

| ID | Between | Description | Status |
|---|---|---|---|
| SCI-06 | Admin → Official Government Information Sources | The Admin researches, collects and checks scheme information there. The result enters JANSAHAAYAK through SCI-03 | Confirmed as manual work |
| SCI-07 | Citizen → Official Application Channels | The citizen opens the official link and applies directly. JANSAHAAYAK sends nothing to the portal and receives no result | Confirmed |

### 8.3 When JANSAHAAYAK cannot answer

The assistant may ask for clarification. Otherwise it says that it has no verified answer and names the official source or channel. The question is not passed to the Admin or to any other person (DEC-001, BR-050).

---

## 9. Information Exchanged

### 9.1 Two separate information domains

Citizen information and scheme information have separate workflows and must not be drawn or designed as one flow (DEC-010, BR-052).

| | Scheme information | Citizen information |
|---|---|---|
| Comes from | Official government sources, through the Admin and AI-assisted collection | The citizen, by voice or WhatsApp |
| Steps | Research or discovery, collection, extraction, structuring, checks, Admin review and approval, guidance | Understanding the need, finding schemes, eligibility guidance and, with consent, the Case File |
| Crosses the boundary in | SCI-03, SCI-06; answers in SCI-01 and SCI-02 | SCI-01, SCI-02, SCI-04, SCI-05, SCI-08, SCI-09 |
| Nature | Public | Personal |

They meet only when the assistant compares a citizen's circumstances with approved scheme information. Storage, database, retention, encryption, access control and data location are not decided. Speech and transcripts are not assumed to be kept.

### 9.2 Information categories

| Category | Examples | Crosses the boundary in | Privacy consideration |
|---|---|---|---|
| Citizen questions and answers | Need, follow-up questions, guidance | SCI-01, SCI-02 | May reveal personal circumstances |
| Eligibility information | Class or course, residence, income range, category, marks | SCI-01; SCI-02 to the extent approved | **Sensitive.** Ask only for what is necessary; may concern a minor. Which details may be asked for by WhatsApp is open (OQ-052) |
| Voice and call data | Speech, caller number, call times | SCI-01, SCI-05 | Passes through a provider. Full audio is not routinely kept |
| WhatsApp messages | Questions, answers, agreed information, delivery result | SCI-02, SCI-04 | Citizens may write personal details. JANSAHAAYAK's own messages leave out sensitive details unless approved as necessary (FR-WA-010) |
| Case File PDF | Need, schemes, documents to prepare, next steps. Contents are not approved (OQ-016) | SCI-02, SCI-04, SCI-09 | Personal. It is not a government application, approval, certificate, eligibility confirmation, proof of a scholarship or confirmation of an application |
| SMS and Case File link | Phone number, link, delivery result | SCI-08 | The text contains no personal details. An SMS can be forwarded or read on a shared phone |
| Consent information | Agreement, refusal, withdrawal | SCI-01, SCI-02 | Consent mechanism and wording are open (OQ-006) |
| Scheme information | Conditions, benefits, documents, procedure, dates | SCI-01, SCI-02, SCI-03 | Public. Accuracy and freshness are the main concern |
| Government notifications and documents | Official publications | SCI-03, SCI-06 | May contain personal data, such as merit lists (OQ-039) |
| Verification and approval information | Source, status, corrections, approval or rejection | SCI-03 | Must stay traceable |
| Administrative information | Records, Case Files, monitoring | SCI-03 | Contains citizen information; Admin only |

No legal compliance is claimed. Legal and privacy review is required before real citizens' data is handled in a public pilot (Vision 19.5).

---

## 10. Trust Boundaries and Privacy Considerations

### 10.1 Trust boundaries

| ID | Boundary | What crosses it | Main concern |
|---|---|---|---|
| TB-01 | Citizen ↔ platform | Personal circumstances, consent | The caller or writer is not identified. A phone number alone is never proof of identity (BR-018) |
| TB-02 | Admin ↔ platform | Scheme changes, citizen records | One account has full access, and its recovery is undefined (OQ-050) |
| TB-03 | Telephony Service ↔ platform | Call audio, caller number | What the provider records or keeps is unknown (OQ-045) |
| TB-04 | WhatsApp Business Platform ↔ platform | Phone number, conversation and message content | Personal details written by citizens pass through a third party and stay on the citizen's phone, outside JANSAHAAYAK's control. Provider handling is open (OQ-045) |
| TB-05 | Possible AI and speech providers ↔ platform | Speech, conversation text | Applies only if such providers are chosen. Citizens are told that outside processing is possible (DEC-012). This does not settle data use, location or consent (OQ-006, OQ-045, ND-13) |
| TB-06 | Official sources → platform | Published information | Official origin must be established, and content can change, conflict or disappear |
| TB-07 | SMS Delivery Service ↔ platform | Phone number, link | What the provider records or keeps is unknown (OQ-053) |
| TB-08 | Anyone with a Case File link ↔ platform | One Case File PDF | Someone else may open the link. Access check, validity period, withdrawal and failure handling are open (OQ-054) |

### 10.2 Information risks

| Risk | What the context requires |
|---|---|
| Inaccurate or outdated scheme information | A link to the official source, a verification status and repeated checks |
| Unverified AI-generated information | It is never presented as confirmed (FR-VERIFY-009), and no automated function may approve it (BR-030) |
| Conflicting official sources | The conflict is shown to the Admin and not silently resolved (BR-007) |
| Guidance taken as an official decision | It is always presented as guidance, independent of government (BR-005, BR-009) |
| Citizen information mixed with scheme information | Separate domains and no shared flow (BR-052) |
| A message wrongly reported as delivered | Delivery is claimed only when it is confirmed (NFR-REL-008) |
| Unnecessary exposure of citizen information | Minimum information at every boundary (BR-012) |

**Source traceability and controlled publication** are needed because the Admin is the only point where official information enters the system. Using only verified information is a confirmed principle. Admin approval before publication is confirmed and mandatory (DEC-016).

Security controls are designed in A11 Security Architecture.

---

## 11. Decisions, Assumptions and Constraints

### 11.1 Confirmed decisions

| Decision | Reference |
|---|---|
| Citizens are helped only by the AI assistant, with no human operator, callback, transfer, escalation or handoff | DEC-001 |
| Exactly two human actors; the AI assistant is not an actor | DEC-002 |
| WhatsApp is in V1. Its place as a supporting channel is replaced by DEC-007 | DEC-003 |
| The supporting WhatsApp features listed in Section 3.2 are in V1 | DEC-004 |
| The phone service may start before WhatsApp is ready | DEC-005, reaffirmed after DEC-007 |
| Citizens hold AI conversations by WhatsApp under the same rules as on the phone | DEC-006 |
| Voice calling and WhatsApp are the two primary channels | DEC-007 |
| "Admin" is the only name for the administrative role | DEC-008 |
| Scheme information is collected by the Admin and with AI assistance, with Admin review and approval | DEC-009 |
| Citizen and scheme information are separate domains | DEC-010 |
| Applications are link-only in V1 | DEC-011 |
| Citizens are told about the AI assistant, outside speech processing and the use of their information | DEC-012 |
| Human assistance is excluded from the long-term vision | DEC-013 |
| WhatsApp users receive the Case File PDF as an attachment | DEC-014 |
| Voice-only citizens receive an SMS with a secure, time-limited link to the PDF | DEC-015 |
| Admin approval is mandatory before scheme information is published | DEC-016 |
| Only approved scheme information reaches the assistant, and no automated function can approve or publish it | DEC-017 |
| A scheme may be published with some details unconfirmed, under eight conditions | DEC-018 |
| No second human approver in V1; compensating safeguards instead | DEC-019 |
| Approval and publication are two separate Admin steps | DEC-020 |
| V1 covers Rajasthan, and education and scholarships only | Vision 11.1, 14.2 |
| The website is for the Admin only | Vision 13.2 |

### 11.2 Proposed decisions

| Proposal | Reference |
|---|---|
| Detailed Scheme Data Pipeline requirements, other than the controls confirmed by DEC-016 to DEC-020 | OQ-029, OQ-032 |
| Which sources may be accessed automatically, and what extraction quality is enough | OQ-030, OQ-031 |
| Toll-free 1800 number | Vision P7, OQ-010 |
| Recognition of returning callers | Vision P4, OQ-008 |

### 11.3 Assumptions

| ID | Assumption |
|---|---|
| SCA-01 | The Admin researches official sources outside JANSAHAAYAK (User Journeys UA-03) |
| SCA-02 | One telephony service carries all citizen calls. The number of providers is not decided |
| SCA-03 | Messages from citizens reach JANSAHAAYAK through the WhatsApp Business Platform |
| SCA-04 | A suitable phone number and WhatsApp Business access can be obtained, and the platform allows conversations and PDF attachments (Vision A5, A6) |
| SCA-05 | Enough official information can be found and verified for useful guidance (Vision A1) |

### 11.4 Constraints

| Constraint | Reference |
|---|---|
| Individual project with limited time, budget and administrative capacity | Vision C1 |
| No government partnership, authorization or API access | Vision C2 |
| Rajasthan, and education and scholarships only | Vision C3 |
| Dependence on third parties for telephony, AI, speech, WhatsApp and SMS | Vision C4 |
| Legal and privacy review before a public pilot with real data | Vision C5 |
| Government information changes and must be checked again | Vision C6 |

---

## 12. Out of Scope for This Document

A C4 Level 1 document does not cover the following. The last column shows where each is expected to be handled.

| Detail | Later activity |
|---|---|
| React components, frontend page structure | A03 |
| Backend modules and controllers, NestJS or FastAPI details | A04 |
| Individual AI agents, LangChain or LangGraph workflows | A06 |
| Detailed ingestion pipeline stages | A07 |
| RAG chunking and embedding design | A08 |
| Database tables, ER diagrams, SQL schemas | A09 |
| Redis configuration | A09 or A12 |
| API endpoint definitions | A04, A10 |
| Authentication implementation | A11 |
| Docker, cloud deployment, CI/CD, infrastructure topology | A12 |

Naming a technology in this list does not select it.

---

## 13. Conflicts, Open Questions and Decisions Required

### 13.1 Conflicts found between sources

| ID | Finding | Treatment in this document |
|---|---|---|
| SCF-01 | The brief for this activity said citizens **interact** with JANSAHAAYAK through WhatsApp, while DEC-003 excluded a conversational assistant | **Resolved** by the project owner on 17 December 2026 (DEC-006): AI conversations by text message are in V1. The Vision, FRD, NFR and User Journeys were updated |
| SCF-02 | The first brief treated the journeys as approved, while each file said "DRAFT — Pending Review and Approval" | **Resolved** on 17 December 2026: no source document is approved. Approval is pending after the revision Since 19 December 2026 all source documents and this document are approved |
| SCF-03 | The brief lists ingestion and AI-assisted extraction as system responsibilities. In the FRD they are Proposed or require validation | They are listed inside the boundary with their real status. Only the approval controls were confirmed later (DEC-016) |
| SCF-04 | The brief said "Admin"; the source documents mostly said "Super Admin" | **Resolved** by DEC-008. All documents use "Admin" |
| SCF-05 | Access rules allowed only the signed-in Admin to open a Case File, which conflicts with a link for citizens | **Resolved** in FRD 1.10 and NFR 0.9 by one narrow exception (FR-NOTIFY-006, NFR-SEC-013). The design is open (SCQ-16) |
| SCF-06 | DEC-005 lets the phone service start before WhatsApp, while DEC-007 makes both channels primary | **Resolved:** the project owner reaffirmed DEC-005 on 17 December 2026. V1 is complete only with both channels |

### 13.2 Question register

Resolved questions keep their number and their place.

| ID | Question | State | Why it matters | Related |
|---|---|---|---|---|
| SCQ-01 | Which telephony provider and number type will be used? | **Open** | EXT-02 is critical, and TB-03 cannot be assessed without it | OQ-010 |
| SCQ-02 | Which WhatsApp Business provider or integration method will be used? | **Open.** WhatsApp and its conversations are confirmed | Decides who handles message content, and whether delivery results are available | OQ-004 |
| SCQ-03 | Can conversations, every DEC-004 feature and the PDF attachment be delivered under the platform's rules? | **Requires validation** | A feature that cannot be delivered would need a new decision | OQ-004 |
| SCQ-04 | Will AI and speech come from outside providers, and which? | **Open** | Adds or removes EXT-05, EXT-06 and TB-05, and decides where citizen speech goes | OQ-002, OQ-045 |
| SCQ-05 | Where may citizen data be stored or processed? | **Open** | May rule out some providers | ND-13 |
| SCQ-06 | Will scheme information be collected by the Admin only, automatically, or both? | **Resolved:** both, with Admin approval (DEC-009). Detailed requirements and sources stay open | Both ways must work | OQ-029, OQ-030 |
| SCQ-07 | Which official sources may be accessed automatically, if any? | **Open** | Websites may restrict it | OQ-030 |
| SCQ-08 | Will application channels stay link-only? | **Resolved for V1:** link-only (DEC-011) | EXT-04 stays unconnected | Vision C2 |
| SCQ-09 | How is the Case File delivered? | **Resolved for V1:** PDF attachment on WhatsApp (DEC-014), SMS link for voice-only citizens (DEC-015) | Made EXT-07 a confirmed dependency | OQ-009 (resolved), OQ-053, OQ-054, OQ-055 |
| SCQ-10 | Are citizens told that they speak with an automated assistant and that outside providers may process their speech? | **Resolved at product-decision level:** yes (DEC-012). Wording and consent stay open | Affects trust at TB-01, TB-03 and TB-05 | OQ-021 (resolved), OQ-006, OQ-045 |
| SCQ-11 | Which rules apply to minors and to people who call for them? | **Open** | Students are the main audience, and eligibility information is sensitive | OQ-018, OQ-040, OQ-041 |
| SCQ-12 | How does the only Admin regain access after losing it? | **Open** | Scheme information could not be maintained meanwhile | OQ-050 |
| SCQ-13 | Is human assistance excluded from the long-term vision permanently? | **Resolved:** yes (DEC-013) | None | Vision U15 |
| SCQ-14 | How does a WhatsApp conversation work in detail: notice, consent, languages, sensitive details, received files, link with calls and end? | **Partially resolved:** two-way AI conversations, the disclosure and their place as a primary channel are decided. Details are open | Decides what personal information crosses SCI-02, SCI-04 and TB-04 | OQ-052 |
| SCQ-15 | Which SMS provider will be used, and does it report delivery? | **Open** | EXT-07 and TB-07 cannot be assessed without it | OQ-053 |
| SCQ-16 | How is a Case File link protected: access check, validity period, withdrawal and renewal? | **Open** | Decides who can open personal information at TB-08 | OQ-054 |
| SCQ-17 | Which delivery applies to a caller who also uses WhatsApp, and to a citizen who cannot open a link? | **Open** | DEC-014 and DEC-015 do not cover these cases | OQ-055 |

WhatsApp as a primary V1 channel with AI conversations is **not** an open question.

### 13.3 Architecture decision records

No ADR was created. This activity made no new architecture decision. The decisions it relies on are recorded as DEC-001 to DEC-020 in Vision Section 26.2. FRD Section 10.5 traces DEC-007 to DEC-020 to requirements, journeys, NFRs, the elements used here and open questions.

---

## 14. System Context Diagrams

The editable version is [system-context.drawio](system-context.drawio), with one page for each view. The Mermaid versions below show the same elements and relationships, so that the diagrams can be read without another tool.

### 14.1 Main view — confirmed V1 context

```mermaid
flowchart LR
  CIT(["<b>Citizen</b><br/>[ACT-01 · Person]<br/>Seeks education or<br/>scholarship information"])
  ADM(["<b>Admin</b><br/>[ACT-02 · Person]<br/>Manages the platform;<br/>collects, reviews and<br/>approves scheme<br/>information"])
  subgraph BND["JANSAHAAYAK system boundary"]
    SYS["<b>JANSAHAAYAK</b><br/>[SYS-01 · Software system]<br/>AI-operated assistance<br/>platform with two primary<br/>channels, voice and<br/>WhatsApp. Explains<br/>Rajasthan and applicable<br/>Central Government<br/>schemes for education and<br/>scholarships, based on<br/>official sources"]
  end
  TEL["<b>Telephony Service</b><br/>[EXT-02 · External system]<br/>Provides the number and<br/>carries calls. Provider<br/>not selected"]
  WAB["<b>WhatsApp Business<br/>Platform</b><br/>[EXT-01 · External system]<br/>Carries conversations and<br/>the Case File PDF.<br/>Provider not selected"]
  SMS["<b>SMS Delivery Service</b><br/>[EXT-07 · External system]<br/>Carries the SMS with the<br/>Case File link. Provider<br/>not selected"]
  APP["<b>Official Application<br/>Channels</b><br/>[EXT-04 · Link only]<br/>Official portals and<br/>offices where citizens<br/>apply"]
  SRC["<b>Official Government<br/>Information Sources</b><br/>[EXT-03 · No connection]<br/>Rajasthan and Central<br/>websites, portals,<br/>notifications and<br/>circulars"]
  CIT <-->|"SCI-01<br/>Voice call: questions<br/>and spoken guidance"| SYS
  CIT <-->|"SCI-02<br/>WhatsApp: two-way AI<br/>conversation"| SYS
  CIT <-->|"SCI-09<br/>Opens the secure link to<br/>the Case File PDF"| SYS
  SYS <-->|"SCI-03<br/>Admin website: manages,<br/>reviews and approves<br/>scheme information"| ADM
  SYS <-->|"SCI-04<br/>Conversation, agreed<br/>messages, Case File PDF"| WAB
  SYS <-->|"SCI-05<br/>Delivers calls, carries<br/>speech both ways"| TEL
  SYS <-->|"SCI-08<br/>SMS with Case File link;<br/>delivery result"| SMS
  ADM -.->|"SCI-06<br/>Researches and collects<br/>scheme information"| SRC
  CIT -.->|"SCI-07<br/>Opens the official link<br/>and applies directly"| APP
  classDef person fill:#08427B,stroke:#052E56,color:#ffffff
  class CIT,ADM person
  classDef system fill:#1168BD,stroke:#0B4884,color:#ffffff
  class SYS system
  classDef ext fill:#6B6B6B,stroke:#4D4D4D,color:#ffffff
  class TEL,WAB,SMS ext
  classDef ref fill:#ffffff,stroke:#6B6B6B,color:#333333,stroke-dasharray:5 4
  class APP,SRC ref
  style BND fill:none,stroke:#1168BD,stroke-dasharray:6 4
```

**Legend**

| Symbol | Meaning |
|---|---|
| Dark blue shape | Person (human actor) |
| Blue box | JANSAHAAYAK, the system described here |
| Dashed frame | System boundary |
| Grey box | External system that JANSAHAAYAK depends on. The need is confirmed; no provider is selected |
| White box with a dashed border | External source or channel with **no** connection to JANSAHAAYAK |
| Solid arrow | Interaction with JANSAHAAYAK. A double-headed arrow means that information flows both ways |
| Dashed arrow | Activity by a person outside JANSAHAAYAK |

"Confirmed" means decided, not built. No integration is operational.

### 14.2 Separate view — not confirmed

This view shows possible external interactions that are **proposed or undecided**. It must not be read as part of V1. U-01 to U-03 are labels for this view only. The evidence for each element is in Section 7.2.

```mermaid
flowchart LR
  subgraph BND["JANSAHAAYAK system boundary"]
    SYS["<b>JANSAHAAYAK</b><br/>[SYS-01 · Software system]<br/>AI-operated assistance<br/>platform"]
  end
  SPE["<b>Speech services</b><br/>[EXT-05 · Undecided]<br/>Speech-to-text and<br/>text-to-speech. Provider<br/>not selected"]
  LLM["<b>AI language service</b><br/>[EXT-06 · Undecided]<br/>Possible outside AI<br/>provider. Not selected"]
  SRC["<b>Official Government<br/>Information Sources</b><br/>[EXT-03 · Automated access undecided]<br/>Only sources where<br/>automated access is<br/>permitted"]
  SYS <-.->|"U-01<br/>May exchange speech and<br/>text"| SPE
  SYS <-.->|"U-02<br/>May exchange<br/>conversation text"| LLM
  SYS -.->|"U-03<br/>May collect public<br/>information with AI<br/>assistance"| SRC
  classDef system fill:#1168BD,stroke:#0B4884,color:#ffffff
  class SYS system
  classDef maybe fill:#FFF8E1,stroke:#B26A00,color:#333333,stroke-dasharray:5 4
  class SPE,LLM,SRC maybe
  style BND fill:none,stroke:#1168BD,stroke-dasharray:6 4
```

### 14.3 Notation and limitations

- Both formats use ordinary boxes and arrows with C4 Level 1 content, following the Mermaid diagrams already used in this project. No plugin or new tool is needed.
- For later C4 levels, continuing with draw.io is recommended, because it is already used here and can be edited without installation.
- The citizen's two channels are drawn directly to JANSAHAAYAK because this shows the purpose. The telephony service and the WhatsApp platform, which carry them, are drawn separately (see the note in Section 8.1). The SMS reaches the citizen through the SMS service, and the citizen then opens the link (SCI-09). SMS is a delivery route and not a conversation channel.
- The draw.io file and the Mermaid versions must be changed together.

---

## 15. Review Checklist

The author has checked the draft against these points. The boxes are left open for the project owner.

- [ ] Exactly two human actors: Citizen and Admin.
- [ ] No human operator, separate researcher or separate reviewer.
- [ ] The AI assistant is inside the system and not an actor.
- [ ] Voice calling and WhatsApp are both confirmed, primary V1 citizen channels.
- [ ] The WhatsApp Business Platform, telephony and SMS are confirmed external needs without a selected provider.
- [ ] The Case File reaches WhatsApp users as a PDF attachment and voice-only citizens through an SMS link.
- [ ] Application channels are link-only.
- [ ] Citizen information and scheme information are separate domains.
- [ ] The approval status of each source document is stated correctly.
- [ ] No government API, partnership or automatic connection is suggested.
- [ ] Manual research by the Admin is not shown as an integration.
- [ ] Unconfirmed external services appear only in the separate view.
- [ ] No provider or technology has been selected.
- [ ] WhatsApp conversations are two-way. Voice notes and uploads are not shown as confirmed.

---

## 16. Change History

| Version | Date | Description | Author |
|---|---|---|---|
| 0.1 – Draft | 16 December 2026 | First draft of the System Context, based on Vision 1.5, FRD 1.8, NFR 0.7 and User Journeys 0.5 | Project Owner / Individual Project |
| 0.2 – Draft | 17 December 2026 | Applied DEC-006: WhatsApp carries AI conversations by text message. SCF-01 resolved, SCQ-14 added, interactions, information, trust boundary and both diagram formats updated | Project Owner / Individual Project |
| 0.3 – Draft | 17 December 2026 | Applied DEC-007 to DEC-015: two primary channels, SMS Delivery Service (EXT-07, SCI-08, SCI-09, TB-07, TB-08) moved into the main view, link-only applications, separate information domains, AI-assisted collection, disclosure. Source approval corrected to pending. SCQ register given states; SCQ-06, SCQ-08, SCQ-09, SCQ-10 and SCQ-13 resolved, SCQ-14 partially; SCQ-15 to SCQ-17 and SCF-05, SCF-06 added. Both diagram formats updated. DEC-005 reaffirmed, SCF-06 resolved | Project Owner / Individual Project |
| 0.4 – Draft | 17 December 2026 | Applied DEC-016: Admin approval before publication is confirmed. Diagrams unchanged | Project Owner / Individual Project |
| 0.5 – Draft | 17 December 2026 | Applied DEC-017: FR-PIPE-050 and FR-PIPE-052 confirmed. Diagrams unchanged | Project Owner / Individual Project |
| 0.6 – Draft | 19 December 2026 | Applied DEC-018 to DEC-020. Diagrams unchanged | Project Owner / Individual Project |
| 0.6 – Approved | 19 December 2026 | Version 0.6 approved by the project owner. Status and approval records updated. No requirement, priority, decision, diagram or ID changed. Status line in the draw.io title boxes updated | Project Owner / Individual Project |
