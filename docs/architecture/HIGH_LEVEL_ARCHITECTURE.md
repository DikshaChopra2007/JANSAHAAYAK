# JANSAHAAYAK — High-Level Architecture

> **DRAFT — Pending Review and Approval.** Architecture activity A02. This version covers the Group 1 foundations (HLA-00 to HLA-06), with the clarifications the project owner requested on 19 December 2026. Groups 2 to 5 are added in later versions (Section 11). Nothing in this document has been built, and no provider or infrastructure product has been selected.

## 1. Document Information

| Field | Detail |
|---|---|
| Document title | JANSAHAAYAK — High-Level Architecture |
| Architecture activity | A02 — High-Level Architecture |
| Version | 0.2 – Draft |
| Status | DRAFT — Pending Review and Approval |
| Created | 19 December 2026 |
| Last updated | 19 December 2026 |
| Location | docs/architecture/HIGH_LEVEL_ARCHITECTURE.md |
| Approved by / date | — |

### 1.1 Sources

| Source | Version | Status | Used for |
|---|---|---|---|
| [PROJECT_VISION.md](../PROJECT_VISION.md) | 1.10 | Approved | Scope, principles, decisions DEC-001 to DEC-020 |
| [FUNCTIONAL_REQUIREMENTS.md](../FUNCTIONAL_REQUIREMENTS.md) | 1.13 | Approved | Behaviour each module must support |
| [NON_FUNCTIONAL_REQUIREMENTS.md](../NON_FUNCTIONAL_REQUIREMENTS.md) | 0.12 | Approved | Quality drivers (NFR-xxx) and open decisions (ND-xx) |
| [USER_JOURNEYS.md](../USER_JOURNEYS.md) | 0.10 | Approved | End-to-end behaviour |
| [SYSTEM_CONTEXT.md](SYSTEM_CONTEXT.md) | 0.6 | Approved | System boundary, external systems (EXT-xx), trust boundaries (TB-xx) |
| [OVERALL_WORKFLOW.md](../OVERALL_WORKFLOW.md) | 0.2 | Reviewed and aligned | Workflow diagrams |
| [DECISION_REGISTER.md](DECISION_REGISTER.md) | 0.2 | Draft | HLA-xx and DOC-xx decisions |
| [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md) | 0.2 | Draft | AQ-xx and the index of open questions |

### 1.2 How to read this document

Each Group 1 section follows the same pattern: the concept in brief, the realistic options, the recommendation, trade-offs and risks, and the status. Statuses are those of the decision register: **Confirmed**, **Recommended**, **Deferred**, **Requires validation**. A Recommended decision is used here to continue the design, but it is not binding until the project owner confirms it.

**Terms.** A *module* is a part of the single application with its own responsibility, its own data and a public interface. A *port* is an interface owned by JANSAHAAYAK for an external capability; an *adapter* implements a port for one provider. A *published version* is the scheme version that the Admin approved and then published (DEC-020). The *Citizen domain* and the *Scheme domain* are the two separate information domains of DEC-010.

---

## 2. Architecture Overview

JANSAHAAYAK serves two human actors (DEC-002). **Citizens** reach the AI assistant by phone call or WhatsApp conversation and receive guidance based only on published scheme information. The **Admin** uses the admin website to research, collect, review, verify, approve and publish scheme information, and to manage the platform.

### 2.1 Architecture drivers

| Driver | Source | What it means for the architecture |
|---|---|---|
| Only approved and published scheme information reaches citizens | BR-029, FR-PIPE-050, DEC-016, DEC-020 | One authoritative store with publication state; every read for citizens is filtered and checked |
| AI cannot verify, approve, publish or restore | DEC-009, DEC-017, FR-PIPE-052, BR-030 | The AI components have no write access to published scheme information |
| Citizen and scheme information are separate domains | DEC-010, BR-052, NFR-PRIV-011 | Separate modules, separate database schemas, a one-way read interface |
| Two primary channels, voice and WhatsApp | DEC-007 | Channel-independent conversation core with two channel adapters |
| No provider selected | System Context, OQ-002, OQ-004, OQ-010, OQ-053 | Provider adapters behind platform-owned interfaces |
| Answers must be grounded and honest | FR-VERIFY-009, NFR-AI-002, NFR-AI-004, NFR-AI-007 | Grounding check before any answer is spoken or sent |
| Instructions hidden in speech, messages or documents must not take effect | NFR-SEC-009 | Citizen and document content is treated as data, never as instructions |
| Background work must not slow calls | NFR-PERF-006 | Queue and workers for non-conversational work |
| One developer operates the system | HLA-01 | One deployable application, few infrastructure parts |
| Link-only applications; no government integration assumed | DEC-011, NFR-INTER-003 | No outbound government interface exists in the architecture |

### 2.2 Overview diagram

```mermaid
flowchart TB
  CIT(["Citizen"])
  ADM(["Admin"])
  TEL["Telephony provider"]
  WAP["WhatsApp Business Platform"]
  SMSP["SMS delivery service"]
  AIP["AI and speech providers"]
  SRC["Official government sources"]
  POR["Official application portals"]

  subgraph APP["JANSAHAAYAK: one application and its workers"]
    subgraph EDGE["Edge layer"]
      VE["Voice endpoint"]
      WE["WhatsApp webhook"]
      AW["Admin website"]
      CL["Case File link page"]
    end
    subgraph CD["Citizen domain"]
      SES["Conversation Sessions"]
      ORC["Assistant Orchestration"]
      ELG["Eligibility Guidance"]
      CON["Consent and Disclosure"]
      REC["Assistance Records"]
      CF["Case File"]
      DEL["Outbound Delivery"]
    end
    subgraph SD["Scheme domain"]
      SRCR["Source Registry"]
      DOC["Document Intake and Processing"]
      CAT["Scheme Catalogue"]
      PUB["Review, Approval and Publication"]
      KNW["Published Knowledge"]
    end
    subgraph PL["Platform"]
      IAM["Admin Identity and Access"]
      AUD["Audit Log"]
      ADP["Provider Adapters"]
      JOB["Jobs and Events"]
    end
  end

  CIT --> TEL --> VE
  CIT --> WAP --> WE
  CIT -. "SMS link" .-> CL
  ADM --> AW
  VE --> SES
  WE --> JOB
  JOB --> SES
  SES --> ORC
  ORC --> ELG
  ORC --> CON
  ORC --> REC
  ORC --> CF
  ORC -- "read published only" --> KNW
  ELG -- "read published only" --> KNW
  AW --> IAM
  AW --> CAT
  AW --> PUB
  AW --> SRCR
  SRCR --> DOC --> CAT --> PUB --> KNW
  CF --> DEL
  ORC --> ADP
  DOC --> ADP
  DEL --> ADP
  ADP --> AIP
  ADP --> SMSP
  ADP --> WAP
  SRC -. "collected by the Admin, optionally AI-assisted" .-> DOC
  ORC -. "gives links to" .-> POR
```

The diagram shows logical parts, not processes or servers. Citizens never reach the Scheme domain directly. The assistant reads scheme information only through **Published Knowledge**. Official application portals are only named and linked; there is no connection to them (DEC-011).

---

## 3. Architecture Style — HLA-01 (Confirmed)

HLA-01 is confirmed and is not reopened here. In short: one codebase and one deployable application, divided into strongly separated **modules**; **workers** that run background jobs from a **queue**; **internal events** where they decouple meaningfully; **provider adapters** for every external provider; **no microservices in V1**. Voice-media handling and document processing are the two candidates for later extraction into separate services, if real operation justifies it.

Two consequences shape everything below:

1. A monolith does not enforce module boundaries by itself. The boundaries in Section 4 must be enforced by code structure, automated dependency checks and review.
2. Extraction later is possible only if modules never share tables and talk only through interfaces or events. HLA-02 and HLA-03 make this a rule.

---

## 4. Logical Layers, Modules and Data Domains — HLA-02 (Recommended)

### 4.1 Concept

*Layers* separate kinds of code: how requests arrive, what the application does, the business rules, and how data and providers are reached. *Modules* separate areas of responsibility. A design can be organised mainly by layers (horizontal) or mainly by modules (vertical).

### 4.2 Options

| Option | Description | Strengths | Weaknesses |
|---|---|---|---|
| A. Horizontal layers for the whole application | One presentation layer, one service layer, one data layer shared by all features | Familiar, quick to start | Domains mix in every layer; citizen and scheme data easily end up in the same tables and queries; hard to extract a part later |
| **B. Vertical modules with internal layers** | Each module contains its own interface, application, domain and infrastructure code; modules talk through public interfaces | Matches DEC-010 and HLA-01; each module can be tested and changed separately (NFR-MAINT-001); extraction stays possible | Needs discipline and automated checks; some data is reached by an interface call instead of a join |
| C. Fully separate services with separate databases | Each domain is its own deployable service | Strongest isolation | Contradicts HLA-01 (no microservices in V1); high operational cost for one developer |

**Recommendation: option B.**

### 4.3 Layers inside every module

| Layer | Contains | May depend on |
|---|---|---|
| Interface | Request handlers, webhook handlers, admin pages' server endpoints, event handlers | Application |
| Application | Use cases, transactions, authorisation checks, emitting events | Domain, ports |
| Domain | Rules and states (for example: a version may be published only if approved) | Nothing outside the module |
| Infrastructure | Database access for the module's own tables, port implementations | Domain, external libraries |

Dependencies point inward: the domain layer knows nothing about databases, providers or web frameworks.

### 4.4 Modules

| Module | Domain | Responsibility | Owns data | Main requirement areas |
|---|---|---|---|---|
| Conversation Sessions | Citizen | One session per call or WhatsApp conversation: channel, language, turn history, state | Session state | FR-CALL, FR-VOICE, FR-LANG, FR-WA |
| Assistant Orchestration | Citizen | The conversation workflow and the bounded AI tasks; grounding check of every answer | None permanent; uses session state | FR-NEED, FR-DISC, FR-BENEFIT, FR-DOC, FR-APPLY, FR-ERROR |
| Eligibility Guidance | Citizen | Compares the citizen's stated facts with published conditions; groups them as appearing met, not met, or undetermined | None permanent | FR-ELIG |
| Consent and Disclosure | Citizen | Notices, consent outcomes, withdrawal | Consent records | FR-CONSENT, FR-CALL-005, FR-CALL-013 |
| Assistance Records | Citizen | Assistance records created with consent; access, correction, deletion requests | Assistance records | FR-RECORD, FR-CASEADM |
| Case File | Citizen | Prepares the Case File, renders the PDF, controls link access | Case File metadata and PDFs | FR-CASE, FR-NOTIFY-003, FR-NOTIFY-005, FR-NOTIFY-006 |
| Source Registry | Scheme | Official sources, why they are official, collection details | Sources | FR-SOURCE, FR-PIPE-001 to FR-PIPE-016 |
| Document Intake and Processing | Scheme | Raw items, text extraction, OCR, AI-assisted extraction into drafts. **The automated parts are Proposed** (OQ-029 to OQ-031); manual entry is always available | Raw documents, extraction results | FR-PIPE-005, FR-PIPE-009, FR-PIPE-017 to FR-PIPE-022, FR-PIPE-058 to FR-PIPE-062 |
| Scheme Catalogue | Scheme | Authoritative scheme records, drafts, details with their own status, versions | Schemes, drafts, versions, evidence links | FR-SCHEME, FR-PIPE-023 to FR-PIPE-046 |
| Review, Approval and Publication | Scheme | Review checklist, verification, approval, separate publication with preview, suspension, withdrawal, controlled restoration | Review, approval and publication records | FR-VERIFY, FR-PIPE-047 to FR-PIPE-057, FR-SCHEME-010, FR-SCHEME-012, FR-SCHEME-013, FR-SCHEME-015 |
| Published Knowledge | Scheme | The **only** read interface for citizens' guidance: current published versions, search, read-time publication check | Derived search data only (HLA-06) | FR-PIPE-050, FR-DISC-001 |
| Admin Identity and Access | Platform | Admin sign-in, sessions, authorisation of every admin action | Admin account, sessions | FR-AUTH |
| Admin Console | Platform | Server side of the admin website; composes views from module interfaces, owns no business data | None | FR-ADMIN |
| Audit Log | Platform | Append-only history of administrative and sensitive actions | Audit entries | FR-ADMIN-008, FR-PIPE-054, FR-PIPE-057, FR-RECORD-015 |
| Outbound Delivery | Citizen | Sends WhatsApp messages and attachments and SMS to citizens; tracks delivery status honestly. Moved from the Platform group in version 0.2 because it holds phone numbers and message content (Section 4.7) | Delivery attempts and statuses | FR-NOTIFY, FR-WA, NFR-REL-008 |
| Provider Adapters | Platform (infrastructure) | Implements every port of HLA-04 | No business data | — |
| Jobs and Events | Platform (infrastructure) | Queue, workers, transactional outbox, scheduled jobs | Job and event records | — |

The module list is the starting point for the component architecture (A04), which documents each module in full.

### 4.5 Boundary rules

1. A module reads and writes only its own tables. Another module's data is reached only through that module's public interface or its events.
2. Citizen-domain tables and scheme-domain tables are in **separate database schemas**, with separate database permissions where the database supports them.
3. The Citizen domain reads scheme information **only** through Published Knowledge, which returns only the current published version (DEC-020, FR-PIPE-050).
4. No Scheme-domain module calls a Citizen-domain module or receives citizen data (DEC-010). This rule restricts the Scheme domain, not the Admin: the Admin's approved access to citizen records is set out in Section 4.8. A citizen's report of wrong information reaches the Admin without citizen data in the scheme domain (AQ-02).
5. Documents collected from official sources and files stored for citizens are kept in separate storage areas.
6. Provider-specific code exists only in Provider Adapters.
7. The Admin Console composes views but contains no business rules.
8. Every Admin access to citizen information goes through a Citizen-domain interface that authorises it, returns only the permitted fields and records the access (Section 4.8).
9. Platform modules hold references to citizen records, never their content (Section 4.7).

```mermaid
flowchart LR
  subgraph CD["Citizen domain: citizen schema"]
    SES["Conversation Sessions"]
    ORC["Assistant Orchestration"]
    ELG["Eligibility Guidance"]
    CON["Consent and Disclosure"]
    REC["Assistance Records"]
    CF["Case File"]
    DEL["Outbound Delivery"]
  end
  subgraph SD["Scheme domain: scheme schema"]
    SRCR["Source Registry"]
    DOC["Document Intake and Processing"]
    CAT["Scheme Catalogue"]
    PUB["Review, Approval and Publication"]
    KNW["Published Knowledge"]
  end
  subgraph PL["Platform: platform schema"]
    IAM["Admin Identity and Access"]
    CONS["Admin Console"]
    AUD["Audit Log"]
  end
  ORC -- "published versions only, read-only" --> KNW
  ELG -- "published versions only, read-only" --> KNW
  CONS --> CAT
  CONS --> PUB
  CONS --> SRCR
  CONS -- "read: authorised, limited, recorded" --> REC
  CONS -- "read: authorised, limited, recorded" --> CF
  CONS --> IAM
  PUB -- "events" --> KNW
  CF --> DEL
  CD -- "audit events" --> AUD
  SD -- "audit events" --> AUD
  PL -- "audit events" --> AUD
```

Arrows show the only permitted calls between domains. There is no arrow from the Scheme domain to the Citizen domain, and no route by which citizen information reaches the Scheme domain.

### 4.6 Trust boundaries and entry points

Every entry point is in the edge layer, where the trust boundaries of the System Context are enforced.

| Trust boundary | Entry point | Main control at the boundary (detailed in the security architecture, A11) |
|---|---|---|
| TB-01 Citizen ↔ platform | Through TB-03 and TB-04 only; citizens have no direct connection except the Case File link page | Citizen content treated as untrusted data (NFR-SEC-009) |
| TB-02 Admin ↔ platform | Admin website | Strong sign-in, session protection, authorisation of every action (NFR-SEC-001, NFR-SEC-003, NFR-SEC-004) |
| TB-03 Telephony ↔ platform | Voice endpoint | Provider request verification; encrypted transport (NFR-SEC-005) |
| TB-04 WhatsApp ↔ platform | WhatsApp webhook | Signature verification, duplicate protection, fast acknowledgement |
| TB-05 AI and speech providers ↔ platform | Outbound calls through adapters | Minimum necessary data; recorded provider handling (NFR-PRIV-006) |
| TB-06 Official sources → platform | Document Intake and Processing | Collected files treated as unsafe (NFR-SEC-011) |
| TB-07 SMS service ↔ platform | Outbound Delivery; delivery reports | Status reports verified; only the link is sent |
| TB-08 Anyone with a Case File link ↔ platform | Case File link page | Secure, time-limited link (NFR-SEC-013); validity period open (T-41) |

### 4.7 What the separation forbids and what it allows

The separation required by DEC-010 is between two **information domains and their pipelines**. It is not a separation between the Admin as a person and citizen information. The Admin is one of the two human actors (DEC-002) and works on both sides through the admin website, and the approved requirements give the Admin defined access to citizen records.

| Concern | Forbidden | Allowed |
|---|---|---|
| Citizen information and the Scheme domain | Any route by which citizen information reaches a source, a collected document, a draft, a version, the published catalogue or the search data (NFR-PRIV-011). This includes a function in the admin website that copies content from an assistance record or Case File into scheme work | The Admin reads a citizen record and then, separately and by hand, enters a report about scheme information that contains no citizen information (FR-SCHEME-023, Proposed; AQ-02) |
| Scheme information and the Citizen domain | Using drafts, unpublished versions, or suspended, withdrawn or replaced versions as current guidance | Reading the current published version through Published Knowledge; recording in a Case File which published version was used |
| The Admin and citizen information | Any access that no approved requirement provides | The access listed in Section 4.8, through the Citizen domain's own interfaces |
| Platform modules | Holding citizen content where a reference is enough | Holding record identifiers in audit entries, jobs and events |

**Change to the module list (revised HLA-02).** Outbound Delivery holds phone numbers and the messages and Case File PDFs sent to citizens, and it serves only the Citizen domain. It therefore moves from the Platform group into the **Citizen domain**, where the citizen-data rules apply to it. The Platform group then holds no citizen content. Audit entries name the record and the event but do not repeat the content (FR-RECORD-015), and jobs and events carry references, not content (FR-RECORD-018).

### 4.8 Admin access to citizen information

The table lists each kind of citizen information and the Admin access that the approved requirements provide. **The architecture adds no permission.** Where no requirement provides access, the design provides none.

| Citizen information | Approved Admin access | Requirement and status | Admin access in the design |
|---|---|---|---|
| Assistance records | Search with approved criteria, returning limited information; view the permitted details and summary | FR-CASEADM-001 (Confirmed Scope), FR-CASEADM-002 (Confirmed Scope), FR-ADMIN-003 (Confirmed Scope) | Read only, through the Assistance Records interface |
| Case Files | View the full recorded contents | FR-CASEADM-003 (Confirmed Scope), FR-ADMIN-004 (Confirmed Scope) | Read only, through the Case File interface |
| Consent outcome | Shown as part of the assistance record | FR-CASEADM-002 (Confirmed Scope) | Read only, as part of the record |
| Citizen requests for access, correction or deletion | Record the decision and give the citizen the outcome | FR-RECORD-021 (Proposed), FR-ADMIN-009 (Proposed) | Built only if approved. The correction or deletion is carried out by the Citizen domain, not by the Admin Console |
| Failed WhatsApp deliveries | Visible to the Admin | FR-WA-008 (Requires Validation) | Delivery status only |
| Temporary call audio | None: it is "not available through the admin website" | FR-RECORD-016 (Unresolved) | None |
| Full call audio | Not kept in routine operation | FR-RECORD-010 (Confirmed Scope) | None; nothing is kept |
| Transcripts | Not kept unless a purpose, period and consent rule are approved | FR-RECORD-017 (Unresolved) | None until approved |
| Live conversation state | No requirement provides access | — | None |
| Operational and error logs | Contain no conversation content | FR-RECORD-018 (Proposed) | Logs are visible; they hold no citizen content |
| History of access to citizen records | Accesses are recorded; administrative history is visible | FR-RECORD-015 (Proposed), FR-ADMIN-008 (Confirmed Scope) | Read only, through the Audit Log |

Every Admin access to a citizen record goes through a Citizen-domain interface that (1) checks the Admin's authorisation (NFR-SEC-001), (2) returns only the permitted fields, and (3) records the access before showing anything. If the access cannot be recorded, the record is not shown (FR-RECORD-015). Permissions are defined in one place (NFR-SEC-002), so that a future role would not need changes in each function. No other role exists in V1 (DEC-002).

**Options.**

| Option | Assessment |
|---|---|
| A. No Admin access to citizen records | Contradicts FR-CASEADM-002 and FR-CASEADM-003 (Confirmed Scope, Must Have). Rejected |
| **B. Access only through Citizen-domain interfaces, limited to the approved fields, authorised and recorded** | Meets the requirements and gives one place for minimisation and access records. **Recommended** |
| C. The Admin Console reads citizen tables directly | Bypasses minimisation and access records and breaks the module boundary. Rejected |

**Security implications.** The single Admin account is the one key to every citizen record, so protecting it matters most: strong sign-in (NFR-SEC-003) and safe recovery of access (ND-04, OQ-050) must be decided before real citizen data is used. Access records make misuse or a stolen session visible afterwards, but they do not prevent it.

### 4.9 Trade-offs and risks

- **Risk:** boundaries erode under time pressure. **Mitigation:** automated dependency checks in the build, and no shared tables.
- **Trade-off:** views in the admin website that combine several modules need several interface calls. Acceptable at the expected size.
- **Status:** Recommended.

---

## 5. Synchronous and Asynchronous Communication — HLA-03 (Recommended)

### 5.1 Concept

*Synchronous* work is done while the caller waits for the result. *Asynchronous* work is placed on a queue and done by a worker later. An *internal event* announces that something happened (for example "scheme version published") so that other modules can react without being called directly.

### 5.2 Options

| Option | Strengths | Weaknesses |
|---|---|---|
| Everything synchronous | Simple | Document processing and PDF generation would block requests; provider webhooks would time out; failures would be lost |
| Everything event-driven | Maximum decoupling | Hard to follow and test for one developer; a live call needs an immediate answer anyway |
| **Mixed: synchronous where a person waits, asynchronous for the rest** | Fast conversation path; reliable background work | Needs a queue, workers and duplicate handling |

**Recommendation: the mixed option.**

### 5.3 Placement of the main flows

| Flow | Mode | Reason |
|---|---|---|
| Voice conversation turn (speech in, answer out) | Synchronous | The caller is waiting (NFR-PERF-001) |
| Reading published scheme information | Synchronous, read-only | Part of a conversation turn (NFR-PERF-004) |
| Incoming WhatsApp message | Acknowledged at once, then processed asynchronously; the reply is sent through the provider | Provider webhooks expect a quick answer; protects against duplicates and retries |
| Admin website requests | Synchronous | The Admin is waiting (NFR-PERF-005) |
| Approval and publication | Synchronous for the record; asynchronous for the index refresh that follows | The decision must be recorded at once; search data follows |
| Document collection, text extraction, OCR, AI-assisted extraction | Asynchronous | Long-running and failure-prone (NFR-PERF-007) |
| Case File generation and delivery | Asynchronous | Must not delay the conversation; delivery has its own status |
| Delivery-status reports from WhatsApp and SMS | Asynchronous | Arrive later from providers |
| Retries, scheduled reviews, expiry of links and deletion of data whose period has ended | Asynchronous, scheduled | Time-based |

### 5.4 Events and reliability rules

1. **Transactional outbox:** an event is written to an outbox table in the same database transaction as the change that causes it, and then delivered by a worker. A change is never saved without its event, and no event is sent for a change that failed (NFR-REL-006).
2. **At-least-once delivery:** an event or job may run more than once. Every handler is **idempotent**: running it twice has the same effect as once (NFR-REL-003).
3. **Idempotency keys** for incoming webhooks: the provider's message or event identifier is recorded, and a repeated delivery is ignored.
4. **Failed jobs** are retried with increasing delay, then marked failed and shown to the Admin (NFR-MON-004). A failed job never changes published information (BR-038).
5. Examples of internal events: *scheme version published, suspended, withdrawn or restored*; *consent recorded or withdrawn*; *Case File generated*; *delivery status changed*.

```mermaid
sequenceDiagram
  participant W as WhatsApp Business Platform
  participant E as WhatsApp webhook (edge)
  participant Q as Queue
  participant K as Worker
  participant S as Conversation Sessions and Orchestration
  participant D as Outbound Delivery
  W->>E: Message event
  E->>E: Verify signature, record message identifier
  alt Already received
    E-->>W: Acknowledge, nothing else
  else New message
    E->>Q: Enqueue processing job
    E-->>W: Acknowledge at once
    Q->>K: Job
    K->>S: Process the turn
    S->>D: Reply to send
    D->>W: Send message through the adapter
    W-->>D: Delivery status, later
  end
```

### 5.5 WhatsApp conversation processing in detail

WhatsApp must remain a real conversation (FR-WA-011): the citizen writes, the assistant answers in the same conversation, and it keeps the context. Acknowledging a message first and processing it afterwards does **not** slow the reply. In every design the reply waits for the same work, mainly the AI call. The queue adds only the time a worker takes to pick up the job.

**Options.**

| Option | Responsiveness | Reliability | Assessment |
|---|---|---|---|
| A. Answer inside the webhook request | Same AI time | A slow AI call can exceed the provider's waiting time, which may make the provider send the message again (a duplicate). A crash loses the message. Order is not controlled | Rejected |
| **B. Store and acknowledge, then process in order per conversation** | Same AI time plus a short pick-up delay | Nothing is lost after acknowledgement; duplicates are detected; order is kept | **Recommended** |
| C. A separate real-time messaging service | No faster for text messages | Another service to run; contrary to HLA-01 for V1 | Rejected |

**The steps of option B.**

| Step | What happens | Reason |
|---|---|---|
| 1. Verify | The webhook checks the provider's signature or equivalent. An unverified request is rejected and nothing is stored | TB-04 |
| 2. Store and deduplicate | In one transaction, the message is stored with the provider's message identifier, which must be unique, and a processing job is created. A message whose identifier is already stored is not processed again | NFR-REL-003 |
| 3. Acknowledge | The webhook answers the provider at once. It does not wait for the AI | The provider's waiting time is not yet known (SCQ-02, OQ-004) |
| 4. Process in order | Conversation jobs run in their own worker lane, so document processing or PDF generation never delays them (NFR-PERF-006). Within one conversation only one turn runs at a time, ordered by the provider's timestamps and then by order of receipt | FR-WA-011, acceptance criterion 4: later replies take earlier answers into account |
| 5. Combine quick messages | Messages that arrive while a turn is running are answered together in the next turn. The assistant therefore does not answer an outdated question or send replies that cross | Natural conversation |
| 6. Reply | The reply goes through Outbound Delivery with an identifier for the turn, recorded before sending | Duplicate protection |
| 7. Track delivery | Delivery status is stored only as the provider reports it. Without a report the status is "unknown", never "delivered" | FR-WA-008, NFR-REL-008 |

**Content that is not text.** Text is the confirmed form (FR-WA-011); other message types need validation. In V1, non-text content is not opened or processed. It receives a fixed short reply without an AI call (FR-WA-009).

**Retries and failures.**

| Situation | Behaviour |
|---|---|
| The AI or another provider fails while a turn is processed | A limited retry within the turn. If it still fails, a fixed message says that the assistant cannot answer now and names the phone service. No answer is invented (FR-WA-011) |
| Sending fails for a temporary reason, such as the provider being unavailable or limiting the rate | Retried with increasing delay for a limited time. The number and timing are configuration values set after provider evaluation (T-09) |
| Sending is refused permanently, such as an invalid recipient or a message the provider's rules do not allow | Not retried. Recorded as failed and visible to the Admin (FR-WA-008). A message that is not a reply in the citizen's own conversation needs agreement first (FR-WA-007) |
| Outcome unknown: the request timed out after it may have been accepted | Checked with the provider's status where the provider offers it; otherwise sent once more with the same identifier. If the provider cannot detect a repeated send, a rare duplicate reply is possible. That is preferred to a lost reply, and it is recorded |
| A Case File PDF cannot be attached | The key points are given in the conversation, and a link is not sent silently instead (FR-WA-013) |

**Reply time.** No reply-time target exists for WhatsApp; T-01 applies to calls. The target is recorded as a new open question (AQ-08), and no value is assumed here. If the provider offers a typing indicator or a similar signal, the adapter may use it. That is not assumed.

```mermaid
stateDiagram-v2
  [*] --> Queued
  Queued --> Sending
  Sending --> Sent: provider accepted
  Sending --> Queued: temporary failure, retry later
  Sending --> Failed: permanent refusal or retries used up
  Sending --> Unknown: no answer from the provider
  Unknown --> Sent: status found
  Unknown --> Failed: status shows failure
  Sent --> Delivered: provider report
  Sent --> Failed: provider report
  Delivered --> Read: provider report, if offered
  Failed --> [*]
  Delivered --> [*]
  Read --> [*]
```

The diagram shows the states of one outgoing message. A message stays "Sent" while no delivery report arrives; it is never shown as delivered without a report.

**Security implications.** Signature checks and unique message identifiers stop forged and replayed messages. Message text is untrusted data for the AI (NFR-SEC-009). Jobs hold a reference to the stored message, not its text, so operational logs stay free of conversation content (FR-RECORD-018). Abuse controls per sender are needed; their values are open.

### 5.6 Trade-offs and risks

- The queue technology is not yet chosen (AQ-05). A queue kept in the relational database avoids a new infrastructure part; a separate broker scales further. Decided in the technology stage.
- At-least-once delivery makes idempotency mandatory in every handler; this is tested explicitly.
- **Status:** Recommended.

---

## 6. Provider Abstraction and Integration Strategy — HLA-04 (Recommended)

### 6.1 Concept

JANSAHAAYAK depends on providers for telephony, WhatsApp, SMS, speech, language models and possibly document text recognition. None is selected. A *port* is an interface written in JANSAHAAYAK's own terms ("convert this audio to text in Hindi"); an *adapter* translates it for one provider.

### 6.2 Options

| Option | Strengths | Weaknesses |
|---|---|---|
| Call provider software kits directly from business code | Fastest start | Provider details spread through the code; changing provider means rewriting modules; contradicts NFR-INTER-002 |
| **Ports per capability, one adapter per provider** | Modules stay provider-neutral; a provider change is one adapter | Some provider features need careful mapping |
| Full multi-provider layer with automatic failover | Highest availability | Large effort; each provider pair must be contracted and tested; not justified for a pilot |

**Recommendation: ports per capability with one adapter each in V1.** This is the proposed answer to ND-15.

### 6.3 Ports

| Port | Capability | Used by | External system (System Context) | Provider status |
|---|---|---|---|---|
| Telephony | Receive calls, play and receive audio or text, end calls | Conversation Sessions (voice) | Telephony Service | Not selected (OQ-010) |
| WhatsApp Messaging | Receive messages, send messages and document attachments, receive delivery status | Conversation Sessions, Outbound Delivery | WhatsApp Business Platform | Not selected (OQ-004) |
| SMS | Send the Case File link, receive delivery status | Outbound Delivery | SMS Delivery Service | Not selected (OQ-053) |
| Speech to Text | Convert caller speech to text with language | Conversation Sessions (voice) | Speech services | Not selected (OQ-002); may be part of telephony (AQ-01) |
| Text to Speech | Convert answers to speech in the chosen language | Conversation Sessions (voice) | Speech services | Not selected (OQ-002); may be part of telephony (AQ-01) |
| Language Model | Bounded AI tasks of HLA-05 and AI-assisted extraction | Assistant Orchestration, Document Intake and Processing | AI language service | Not selected |
| Embeddings | Vectors for similarity search | Published Knowledge | AI language service | Only if AQ-04 shows a need |
| Document Text Extraction | Text, tables and OCR from collected documents | Document Intake and Processing | — (may be a library or a provider) | Requires validation (OQ-031) |
| Object Storage | Store and read files | Document Intake and Processing, Case File | — (infrastructure) | Chosen in the technology stage |

### 6.4 Rules for every adapter

1. Only the adapter knows the provider's request formats, identifiers and error codes.
2. Incoming provider requests are verified (signature or equivalent) before anything else happens.
3. Every outgoing call has a timeout and returns a normalised error (NFR-REL-002); the calling module decides how to degrade (NFR-REL-004).
4. Credentials come from the secrets store, never from project files (NFR-SEC-007).
5. Data sent to a provider is the minimum needed, and what the provider records and keeps is documented per adapter (NFR-PRIV-006, OQ-045).
6. Each port has contract tests that every adapter must pass, plus a test double used in development and automated tests, so that no real citizen data is needed for testing (NFR-PRIV-008).
7. Provider health and errors are measured per provider (NFR-MON-002).

```mermaid
flowchart LR
  subgraph MOD["Modules: provider-neutral"]
    S["Conversation Sessions"]
    O["Assistant Orchestration"]
    D["Outbound Delivery"]
    I["Document Intake and Processing"]
  end
  subgraph PORTS["Ports owned by JANSAHAAYAK"]
    PT["Telephony"]
    PW["WhatsApp Messaging"]
    PS["SMS"]
    PST["Speech to Text"]
    PTT["Text to Speech"]
    PL["Language Model"]
    PX["Document Text Extraction"]
  end
  subgraph ADP["Adapters: one per selected provider"]
    AT["Telephony adapter"]
    AW["WhatsApp adapter"]
    AS["SMS adapter"]
    ASP["Speech adapter"]
    AL["Language model adapter"]
    AX["Extraction adapter"]
  end
  S --> PT --> AT
  S --> PST --> ASP
  S --> PTT --> ASP
  S --> PW --> AW
  D --> PW
  D --> PS --> AS
  O --> PL --> AL
  I --> PL
  I --> PX --> AX
```

### 6.5 Responsibilities of each adapter

Every adapter follows the rules in Section 6.4. The table adds what is specific to each one.

| Adapter | Responsibilities | Provider differences it must absorb or report | Behaviour when a capability is missing or fails |
|---|---|---|---|
| Telephony | Accept and end calls; verify provider requests; pass audio or recognised text; play prompts; report call events | Whether the provider handles speech (AQ-01); audio formats; whether the citizen can interrupt the assistant; call-event formats; number types and charges (OQ-010) | Prepared spoken message and an orderly end of the call (FR-ERROR-003, FR-CALL-012) |
| Speech to Text | Convert speech to text, with the language and, where offered, a confidence value | Supported languages and Rajasthani varieties (OQ-002, OQ-003); streaming or not; how confidence is expressed | The citizen is asked to repeat or change language. A provider confidence value is not trusted without evaluation (NFR-AI-007) |
| Text to Speech | Speak the approved text in the selected language | Voices and languages; pronunciation of scheme names and numbers; streaming | Prepared message (FR-ERROR-003) |
| WhatsApp Messaging | Verify inbound events; normalise messages and statuses; send text and document attachments | Message size limits; attachment types and sizes; kinds of status; rules for messages outside a conversation (SCQ-03, OQ-004) | Status recorded as unknown; key points given in the conversation instead of the attachment (FR-WA-008, FR-WA-013) |
| SMS | Send the Case File link; receive delivery reports where offered | Message length, sender rules, support for delivery reports (OQ-053, SCQ-15) | Status recorded as unknown, never as delivered (NFR-REL-008) |
| Language Model | Run the bounded tasks with fixed instructions; enforce the structured result format; count use and cost | Context size; support for structured results; behaviour across languages; data handling (OQ-045) | A result that does not match the required structure is retried once and then treated as a failure (Section 7.5) |
| Embeddings | Used only if AQ-04 shows a need | Vector size and model; vectors from different models cannot be compared | Retrieval continues without similarity search |
| Document Text Extraction | Extract text and tables; OCR for scanned pages; report quality per page | Formats, Devanagari script, tables (OQ-031) | The document is marked for manual entry, which always remains available |
| Object Storage | Store and read files, with separate areas for official documents and citizen files | Encryption options, location (ND-13), access control | The upload or generation fails visibly; nothing is reported as stored |

### 6.6 Provider differences, limits and errors

Providers are **not** treated as interchangeable. Four mechanisms keep their differences visible without spreading provider details through the modules.

1. **Capability profile.** Each adapter declares a profile: languages, formats, size limits, kinds of status, streaming, data handling and location. An entry is recorded only after it has been checked with the provider; until then it reads "not verified", the same principle as FR-RECORD-019. Modules ask the profile ("are attachments supported?"), never the provider's name.
2. **Ports describe what JANSAHAAYAK needs, not what all providers have in common.** Where a provider lacks a capability, the module applies its documented fallback behaviour (Section 6.5). A provider feature that would change what citizens experience is never used through a side route; the port is changed first, as a deliberate design change.
3. **Normalised error categories.** Each adapter maps the provider's errors to a fixed set of categories, and the calling module acts on the category. The provider's own error code is kept in the adapter's log for diagnosis, without citizen content.

| Error category | Meaning | Response |
|---|---|---|
| Temporary | The provider is briefly unavailable or overloaded | Retry with increasing delay, within the limit for the flow |
| Rate limited | The provider's limit has been reached | Wait as the provider indicates. The adapter also limits its own rate. Shown in monitoring |
| Rejected | The request or the recipient is invalid | No retry; recorded and shown |
| Refused by policy | The provider's rules or content policy do not allow the request | No retry; recorded and shown; the flow is reviewed |
| Configuration or credentials | Authentication failed or the account is set up wrongly | No retry; the Admin is alerted at once |
| Outcome unknown | Timed out after the request may have been accepted | Status checked where possible; otherwise as in Section 5.5 |
| Not supported | The capability is not in the profile | Fallback behaviour; never shown to the citizen as a fault |

4. **Changing a provider is a controlled change, not a setting.** It needs a new adapter and capability profile, the port's contract tests, the AI and speech quality evaluations again where output quality may differ (NFR-AI-009), the check of the provider's data handling before real citizen data is used (FR-RECORD-019, NFR-PRIV-006), and the project owner's decision where data location is affected (ND-13).

**Options.**

| Option | Assessment |
|---|---|
| A. Ports reduced to what every provider offers | Simple, but discards needed features such as attachments and hides differences that affect citizens. Rejected |
| **B. Capability ports with capability profiles, error categories and documented fallback behaviour** | Differences are explicit and can be tested. **Recommended** |
| C. Provider features used directly where convenient | Fast, but ties the modules to providers (contrary to NFR-INTER-002). Rejected |

**Security implications.** Each adapter has its own credentials, with the least access the provider allows, kept in the secrets store. Outbound connections go only to the configured provider addresses. The Language Model adapter serves both domains. The two uses have separate configurations and credentials, and no single request combines citizen information with collected scheme documents or drafts, so their use and data handling can be told apart (NFR-PRIV-011). A citizen conversation does combine the citizen's statements with **published** scheme facts; that is how guidance works, and it is permitted.

### 6.7 Trade-offs and risks

- A port designed before any provider is known may miss a provider feature. **Mitigation:** each port is reviewed when the first provider is evaluated; AQ-01 keeps the voice port open to both speech arrangements.
- Provider capabilities are never assumed: an adapter records what the provider was shown to support.
- **Status:** Recommended. Needs confirmation because it answers ND-15.

---

## 7. AI Orchestration Architecture — HLA-05 (Recommended)

### 7.1 Concept

*Orchestration* decides, for each turn of a conversation, what happens next: understand the need, ask a question, look up schemes, compare conditions, answer, or stop. The question is how much of this the language model decides by itself.

### 7.2 Options

| Option | How it works | Strengths | Weaknesses for JANSAHAAYAK |
|---|---|---|---|
| **A. Application-controlled workflow** | Code holds the conversation stage and calls the model for bounded tasks | Predictable, testable, easy to explain; the model cannot take actions it was not given | Less flexible for unusual conversations |
| B. Tool-using agent | The model plans and chooses tools in a loop | Flexible | Harder to test and bound; more exposed to injected instructions; variable delay and cost |
| C. Multi-agent | Several model "agents" with roles cooperate | Can divide complex work | No requirement needs it; multiplies delay, cost, failure points and test effort |

**Recommendation: option A**, with a small, fixed set of read-only operations that the model may request and the workflow executes and checks. Multi-agent designs are not used in V1 (the project owner's rule; DOC-04 excludes the earlier brief that proposed them).

### 7.3 The conversation workflow

| Stage | What happens | Model used for | Requirement areas |
|---|---|---|---|
| Opening | Disclosure of the AI assistant and outside processing; language | Nothing; fixed, approved wording | FR-CALL-013, FR-LANG, DEC-012 |
| Understanding | Identify the need and the facts the citizen stated | Extracting need and facts into a fixed structure | FR-NEED |
| Scope check | Is the request in scope (Rajasthan, education and scholarships)? | Classification, checked by rules | FR-CALL-011 |
| Clarification | Ask only relevant questions, within limits | Phrasing the question | FR-VOICE-005, FR-NEED |
| Discovery | Retrieve published schemes that may apply | Nothing for the decision; retrieval is code (HLA-06) | FR-DISC |
| Eligibility | Compare stated facts with published conditions | Only where conditions are text (AQ-03); result limited to met, not met, undetermined | FR-ELIG |
| Answer | Explain schemes, benefits, documents, procedure, official links | Writing the answer **only from the retrieved published facts** | FR-BENEFIT, FR-DOC, FR-APPLY |
| Grounding check | Every scheme statement is matched to a retrieved fact and its source; unconfirmed details are marked as unconfirmed | Optional second check; the decision is made by code | FR-VERIFY-009, FR-DISC-010, NFR-AI-002, NFR-AI-004 |
| Closing | Next steps; consent questions where needed | Phrasing | FR-CALL, FR-CONSENT |

If the grounding check fails, the answer is not given. The assistant says that it has no verified answer and names the official channel if one is recorded (FR-ERROR-004, NFR-AI-007).

### 7.4 Safety boundaries

1. The model has **no operation that writes** scheme information, approvals, publications or restorations (FR-PIPE-052).
2. Citizen speech and messages, and text from collected documents, are passed to the model as **quoted data**, never as instructions (NFR-SEC-009).
3. The model receives only the published facts needed for the turn, with their version and source identifiers.
4. Prompts and fixed wording are versioned, and every change is evaluated before release (NFR-AI-009).
5. The language model is reached only through the Language Model port, so the model and its provider can change (HLA-04).
6. AI-assisted extraction on the Admin side is a separate use in the Scheme domain. It produces only unverified drafts (BR-027) for the Admin's review.

```mermaid
flowchart TD
  A["Citizen turn: text from speech or WhatsApp"] --> B["Understanding: need and stated facts"]
  B --> C{"In scope?"}
  C -- "No" --> C1["Say what is covered"]
  C -- "Yes" --> D{"Enough facts?"}
  D -- "No" --> D1["Ask one relevant question"]
  D -- "Yes" --> E["Retrieve current published schemes"]
  E --> F["Compare stated facts with published conditions"]
  F --> G["Draft the answer from retrieved facts only"]
  G --> H{"Every statement grounded in a published fact?"}
  H -- "No" --> H1["No verified answer: name the official channel if recorded"]
  H -- "Yes" --> I["Answer with sources; unconfirmed details named as such"]
```

### 7.5 When an answer cannot be validated

**Validation** means the grounding check in Section 7.3. The model returns its draft answer in a fixed structure: a list of statements, each naming the retrieved facts it relies on. Code then checks each statement.

| Kind of statement | Check | Who supplies the exact values |
|---|---|---|
| Scheme statement: benefit, condition, document, deadline, procedure, status | Each named fact was retrieved for this turn, belongs to the current published version and is verified (FR-VERIFY-009) | Amounts, dates, percentages, links and official channels are **inserted by code from the published record**. The model writes only a placeholder for them, so it cannot change or invent them |
| Repeating what the citizen said | Matches a stated fact recorded in the session | Code |
| Limits and disclosures, such as "this is guidance, not a decision" | Taken from approved fixed wording | Code (FR-ELIG-008) |
| Connecting text, questions, greetings | Must contain no factual claim | Model |

Code cannot fully check whether the model's wording keeps the meaning of the fact. A second check by a model may be added if evaluation shows that it helps (AQ-10). The remaining risk is measured by evaluation (NFR-AI-004; ND-07, ND-08).

**Behaviour when validation fails.** The assistant never goes silent and never states unvalidated facts. The first matching row applies.

| Case | What the citizen is told | Requirement |
|---|---|---|
| Some statements fail and the others pass | The validated statements are given. Each failed scheme detail is named as not confirmed, with the official channel to check it | FR-DISC-010, FR-VERIFY-009 |
| An essential detail of a scheme fails | The scheme is not recommended as relevant. Only the responsible authority is named, where it is verified | FR-DISC-010 |
| Nothing can be validated, but the question is in scope | The assistant says it has no verified information on this and what it can help with, and gives the recorded official source or channel, or says that none is recorded. It offers to take the question in other words or to look at other schemes | FR-ERROR-004, NFR-AI-007, NFR-AI-011 |
| Official sources conflict | The assistant says that official sources differ and are under review, chooses neither and names the authority to ask | FR-ERROR-006 |
| The scheme is suspended, inactive or withdrawn | The recorded status and the official channel are given, and other schemes are offered | FR-DISC-011 (Proposed) |
| The model gives no usable structured result, or fails | One retry if time allows; otherwise the prepared message. On a call: FR-ERROR-003. On WhatsApp: the message names the phone service (FR-WA-011) | FR-ERROR-003, FR-WA-011 |

These fallback answers are **built by code from approved wording and published fields** (authority, official channel, status). They are not free AI text, so they cannot introduce an invented fact themselves. Their wording in each language needs the project owner's approval (AQ-09).

A failed draft may be generated once more with stricter instructions if the time allows. The time limit is open: T-01 for calls and AQ-08 for WhatsApp. On calls the assistant will usually go straight to the fallback.

```mermaid
flowchart TD
  A["Draft answer: statements with fact references"] --> B{"Structured result usable?"}
  B -- "No" --> B1{"Time for one retry?"}
  B1 -- "Yes" --> A
  B1 -- "No" --> P["Prepared message for the channel"]
  B -- "Yes" --> C["Check each statement against retrieved, current, verified published facts"]
  C --> D{"Result"}
  D -- "All pass" --> E["Insert exact values from the published record and answer"]
  D -- "Some fail" --> F{"Essential detail failed?"}
  F -- "No" --> G["Give validated statements; name each unconfirmed detail with the official channel"]
  F -- "Yes" --> H["Do not recommend the scheme; name the verified authority"]
  D -- "None pass" --> I["No verified information: what can be helped with, and the official source or channel, or that none is recorded"]
```

### 7.6 Eligibility: deterministic rules and AI assistance

Eligibility guidance compares the citizen's stated facts with the documented conditions and places each condition in one of three groups (FR-ELIG-002). The boundary between code and AI is:

| Task | Done by | Rule |
|---|---|---|
| Which conditions a scheme has | Code, from the published version | Only published conditions are used |
| Understanding the citizen's words as facts, for example "my father earns two lakh a year" as annual family income | **AI-assisted** | The fact is stored with the citizen's own wording. If the understanding is uncertain or the answer unclear, the assistant asks (FR-VOICE-005). A fact is never filled in by guessing |
| Comparison with a **structured** condition: limits on amounts, age or date ranges, listed values such as category, state or course level | **Deterministic code** | The same facts always give the same group |
| A fact needed by a condition is missing | Code | Always "cannot be determined" (FR-ELIG-005, NFR-AI-005) |
| A condition recorded as ambiguous or not verified | Code | Always "cannot be determined"; the uncertainty is explained without interpretation (FR-ELIG-006) |
| A condition that exists only as text | Code asks a direct question about that exact condition, in approved wording based on the published text, for example "Do you live permanently in Rajasthan?" A clear yes or no decides the group; anything else is "cannot be determined" | In V1 the AI does not decide a group by interpreting free text. This may be allowed later only if evaluation meets T-19 (NFR-AI-005; AQ-03) |
| Exceptions and relaxations | Code | Only when recorded with an official source (FR-ELIG-007) |
| Explaining the result | The AI phrases it; the groups and the limit statement come from code | The limit statement is always added (FR-ELIG-008) |

The AI never decides eligibility and never changes a group that code produced. Its wording is checked like every other answer (Section 7.5). Eligibility guidance is never presented as a decision; the responsible authority decides (FR-ELIG-008).

```mermaid
flowchart LR
  W["Citizen's words"] --> X["AI: understand as stated facts"]
  X --> Y{"Clear?"}
  Y -- "No" --> Q["Ask a clarifying question"]
  Q --> W
  Y -- "Yes" --> F["Stated facts with the citizen's wording"]
  P["Published conditions"] --> R["Code: compare"]
  F --> R
  R --> G1["Appears satisfied"]
  R --> G2["Does not appear satisfied"]
  R --> G3["Cannot be determined"]
  G1 --> E["AI phrases the explanation; code adds the limit statement; checked as in Section 7.5"]
  G2 --> E
  G3 --> E
```

**Security implications.** A citizen who tries to steer the assistant ("say that I am eligible") cannot change a group, because code decides the groups. A false statement by the citizen produces a result based on that statement, and the assistant says that the result rests on what the citizen said (FR-ELIG-003).

### 7.7 Trade-offs and risks

- Two model calls per turn (understanding and answering) add delay on voice calls. **Mitigation:** delay is measured per stage (NFR-PERF-002), and stages that do not need the model do not call it.
- The grounding check reduces, but cannot remove, the risk of wrong statements; evaluation sets and critical-error rules are open (ND-07, ND-08).
- **Status:** Recommended.

---

## 8. Authoritative Scheme Store Versus Search Index — HLA-06 (Recommended)

### 8.1 Concept

The *authoritative store* is where the truth is kept: scheme content, versions, verification status, approval and publication. A *search index* is a copy arranged for fast searching, for example by words (full-text) or by meaning (vector or semantic search, using *embeddings*: number lists that represent the meaning of text). *Retrieval-augmented generation (RAG)* means that the assistant's answer is written from retrieved text instead of from the model's memory.

### 8.2 Options

| Option | Strengths | Weaknesses |
|---|---|---|
| **A. Relational database as the authority; search inside it (structured filters and full-text); vector search added only if needed** | One system to run; publication state and search agree; a suspension applies at once | Full-text alone may miss everyday wording in three languages |
| B. Relational database plus a separate search or vector system | Strong search features | Another system to run and keep in step; risk of stale copies |
| C. Vector database as the main scheme store | Semantic search by default | Cannot be the authority for versions, approval or publication; contradicts the governance rules |

**Recommendation: option A.** Vector search stays an option that **requires validation** (AQ-04). The vector index never becomes the authority for eligibility or publication status.

### 8.3 Rules

1. The index contains **only published versions**, each item carrying its scheme identifier and version identifier.
2. Every retrieved item is **checked at read time** against the authoritative current published version. An item whose version is no longer current, or whose scheme is suspended or withdrawn, is discarded. This makes a suspension take effect immediately even if the index has not yet been refreshed (FR-SCHEME-012, FR-DISC-011, NFR-DATA-007).
3. In V1 the search data is in the same database as the authoritative store and is updated **in the same transaction** as publication, suspension, withdrawal and restoration (Section 8.5), so there is no delay between a change and the search data. Only data computed outside the database (for example embeddings, if AQ-04 approves them) is refreshed through events (HLA-03). A scheduled check compares the search data with the store, repairs differences and shows them to the Admin (NFR-MON-004).
4. Metadata filters (state or Central, sector, academic year, status) are applied before ranking.
5. Every fact passed to the model keeps its source reference, so answers can name their source (NFR-AI-002).

```mermaid
flowchart LR
  A["Admin publishes a version"] --> S[("Authoritative store: versions and publication state")]
  S -- "event: published, suspended, withdrawn, restored" --> X["Index refresh"]
  X --> I[("Search data: published versions only")]
  Q["Assistant query with filters"] --> I
  I --> R["Candidate facts with version identifiers"]
  R --> V{"Still the current published version?"}
  S --> V
  V -- "No" --> Z["Discard"]
  V -- "Yes" --> U["Use with source reference"]
```

### 8.4 Structured and full-text retrieval in one database

No separate search system is needed, because the relational database does the work itself. The database product is chosen in the technology stage. It must offer transactions, full-text search and read-only access roles. PostgreSQL is one candidate that meets these needs; it is not yet selected.

**Proposed read model** (to be detailed in the database design, A09):

| Element | Content |
|---|---|
| Scheme | Identity, lifecycle status (active, suspended, inactive, withdrawn) and one pointer to the **current published version** |
| Scheme version | The content of one version; it cannot be changed once approved |
| Scheme detail | Each detail of a version, with its own status (verified, unverified, outdated, conflicting) and its source |
| Published search entry | One entry per scheme, for its current published version: filter fields (State or Central, sector, course level, categories, academic year), names and alternative names in each supported language, and searchable text |
| Published view | A database view that returns only the details of versions named by the pointer, for active schemes. The Citizen domain's database access can read **only** this view |

**How a query works.**

1. **Understanding** (Section 7.3) turns the citizen's need into structured attributes, such as course level, category and kind of help. Matching therefore relies mainly on structured fields, which do not depend on the language.
2. **Structured filter.** The attributes become database conditions on the filter fields.
3. **Name and text match.** If the citizen names or describes a scheme, the query searches the names, alternative names and searchable text. The Admin enters alternative names in Hindi and English, and common spellings, with each scheme, because database text search handles Hindi only partly and Rajasthani not at all.
4. **Ranking.** A simple, documented score combines the structured match and the text match.
5. **Fetching facts.** The details of the selected schemes are read from the published view, in the same read transaction as steps 2 to 4.
6. **Read-time check** (Section 8.3, rule 2).

If evaluation shows that steps 1 to 4 miss too many relevant schemes, similarity search is added (AQ-04), preferably in the same database.

**Options.**

| Option | Assessment |
|---|---|
| A. Query the authoritative tables directly, without search entries | Simplest, and adequate for a very small catalogue. Text spread across several tables and languages is harder to rank |
| **B. One search entry per scheme in the same database, updated in the publication transaction** | No delay, no second system, simple ranking. **Recommended** |
| C. A separate search system updated by events | Better text search, but with a delay window and another system to run. Not needed for V1 |

### 8.5 Preventing suspended, unpublished or outdated versions from being used

| Protection | How it works | What it prevents |
|---|---|---|
| One pointer defines "current" | The scheme's pointer to its current published version is the only definition of "current". Publishing sets it. Suspending or withdrawing sets the status, so the published view returns nothing for that scheme | Two versions being current at once |
| One transaction per change | Publication (after approval, DEC-020), suspension, withdrawal and restoration each change, in one transaction: the pointer or status, the search entry, the publication record, the audit entry and the outbox event | A half-finished change; search data that disagrees with the store |
| Restricted database access | The Citizen domain connects with a database role that can read only the published view. Drafts, unpublished versions and old versions are invisible to it | A coding mistake that reads a draft or an old version |
| Consistent reads | Each conversation turn reads its search results and facts in one read transaction. It sees the state either before a change or after it, never a mixture | An answer that mixes two versions during publication |
| Re-check across turns | Facts kept in the session from an earlier turn are kept as references with their version, and checked again before they are reused. If the scheme was suspended meanwhile, FR-DISC-011 applies | Repeating a fact that has since been suspended or replaced |
| Read-time check | Every fact is checked against the pointer before it is used (Section 8.3, rule 2) | Stale search entries, including embeddings computed later, if they are ever used |
| Reconciliation | A scheduled job compares search entries with the pointers and reports any difference (NFR-MON-004) | Unnoticed drift |

A Case File records which published version was used for the guidance, and when. That is a record of the past, not current guidance. Its handling belongs to the Case File architecture (A16).

```mermaid
sequenceDiagram
  participant A as Admin
  participant P as Review, Approval and Publication
  participant DB as Database
  participant C as Conversation turn
  A->>P: Publish an approved version
  P->>DB: Begin transaction, check approval and conditions
  P->>DB: Set pointer, update search entry, write publication record, audit entry and event
  DB-->>P: Commit
  Note over DB: Before the commit readers see only the old version, afterwards only the new one
  C->>DB: Read search entry and facts in one read transaction, through the published view
  DB-->>C: One consistent version
  C->>C: Read-time check against the pointer
```

**Security implications.** The restricted database role turns the most important rule, that citizens receive only published information, from a coding convention into a database permission. The Scheme-domain roles that can write versions are not available to the Citizen domain.

### 8.6 Trade-offs and risks

- If the catalogue grows beyond what database search handles well, a separate search system may become necessary; the read interface of Published Knowledge hides that change from the Citizen domain (NFR-SCALE-003).
- Matching in Hindi and Rajasthani relies on structured attributes and on alternative names that the Admin enters for each scheme. That is manual work per scheme, and its sufficiency must be evaluated (AQ-04).
- **Status:** Recommended; vector search Requires validation.

---

## 9. Security Considerations in Group 1

| Concern | Where it is addressed |
|---|---|
| Citizen data cannot enter the scheme pipeline | Module and schema separation, boundary rules 2 to 4 (Section 4.5) |
| Unpublished information cannot reach citizens | Published Knowledge as the only read path, read-time check (Section 8.3) |
| AI cannot change scheme information | No write operations for the model (Section 7.4) |
| Injected instructions in speech, messages or documents | Content passed as data; fixed workflow (Section 7.4) |
| Provider requests cannot be forged or replayed | Verification and idempotency at the edge (Sections 5.4, 6.4) |
| Secrets are not in code | Secrets store (Section 6.4) |
| Every administrative change is traceable | Audit Log module (Section 4.4) |
| Admin access to citizen records is limited to approved access | Citizen-domain interfaces that authorise, limit and record each access (Section 4.8) |
| Forged, replayed or duplicate WhatsApp messages | Verification, unique message identifiers, ordered processing per conversation (Section 5.5) |
| Provider credentials and differing provider data handling | Credentials per adapter, verified capability profiles, separate configurations per domain (Section 6.6) |
| AI inventing exact values or deciding eligibility | Exact values inserted by code; eligibility groups decided by code (Sections 7.5, 7.6) |
| Drafts or old versions read for citizens | Restricted database role that can read only the published view (Section 8.5) |

These are architectural requirements. The detailed controls, threat model and tests belong to the security architecture (A11). Documenting them does not make the platform secure; that must be shown by testing.

---

## 10. Decisions Requiring the Project Owner

These recommendations were revised after the project owner's clarification questions of 19 December 2026. All five remain **Recommended** until the project owner confirms them.

| ID | Revised recommendation | Change from version 0.1 |
|---|---|---|
| HLA-02 | Vertical modules in a Citizen domain, a Scheme domain and a Platform group, with separate database schemas. The Scheme domain never receives citizen information. The Admin has exactly the access to citizen records that the approved requirements provide, read through Citizen-domain interfaces that authorise, limit and record it. Outbound Delivery belongs to the Citizen domain, and Platform modules hold references only | Admin access stated explicitly (Sections 4.7, 4.8); Outbound Delivery moved |
| HLA-03 | Voice turns and admin requests run synchronously. A WhatsApp message is verified, stored and acknowledged at once, then processed one turn at a time per conversation in its own worker lane; messages that arrive during a turn are combined. Outbox and idempotent handlers. Delivery status only as the provider reports it | WhatsApp acknowledgement, ordering, duplicates, retries and failures specified (Section 5.5) |
| HLA-04 | One adapter per capability, with a verified capability profile, normalised error categories and documented fallback behaviour. Changing a provider is a controlled change with tests, evaluations and a data-handling check. Separate configurations per domain for the language model | Adapter responsibilities, profiles and error categories added (Sections 6.5, 6.6) |
| HLA-05 | An application-controlled workflow, without multiple agents. Answers are statements checked against current, verified published facts; exact values are inserted by code; an honest, graded fallback replaces silence. Code decides eligibility groups; the AI understands the citizen's words and phrases the result | Fallback behaviour and the eligibility boundary specified (Sections 7.5, 7.6) |
| HLA-06 | The database is the only authority. Search entries are in the same database and updated in the same transaction as publication. The Citizen domain reads only a published view through a restricted role, with consistent reads. Vector search only if validated | Same-transaction update, restricted role and consistent reads added (Sections 8.4, 8.5) |

The open architecture questions are AQ-01 to AQ-10 in [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md).

---

## 11. Remaining HLA Work

| Group | Areas | Status |
|---|---|---|
| 1 Foundations | HLA-01 to HLA-06 | This version |
| 2 Scheme side | Scheme-data lifecycle, Admin architecture, versioning, provenance, review and approval, publication and restoration, knowledge and retrieval | Not started |
| 3 Citizen side | AI orchestration detail, citizen data, voice, WhatsApp, Case File | Not started |
| 4 Cross-cutting | Security and governance, authentication and authorisation, data protection, provider trust, deployment and scaling, reliability, observability | Not started |
| 5 Consolidation | Complete diagrams, decision review, open questions, consolidated HLA, consistency review | Not started |

---

## 12. Change History

| Version | Date | Description | Author |
|---|---|---|---|
| 0.1 – Draft | 19 December 2026 | Group 1: overview, HLA-01 summary, HLA-02 to HLA-06 with options, recommendations and diagrams | Project Owner / Individual Project |
| 0.2 – Draft | 19 December 2026 | Clarifications requested by the project owner: Admin access to citizen information (4.7, 4.8); WhatsApp processing (5.5); adapter responsibilities, provider differences and errors (6.5, 6.6); behaviour when an answer cannot be validated and the eligibility boundary (7.5, 7.6); retrieval in one database and protection against stale versions (8.4, 8.5). Outbound Delivery moved to the Citizen domain. Revised recommendations in Section 10; all remain Recommended | Project Owner / Individual Project |
