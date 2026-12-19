# JANSAHAAYAK — Architecture Decision Register

> **DRAFT — Pending Review and Approval.** This register is the central record of architecture and planning decisions. Each entry has its own status. A "Recommended" entry is not a decision until the project owner confirms it.

## 1. Document Information

| Field | Detail |
|---|---|
| Document title | JANSAHAAYAK — Architecture Decision Register |
| Version | 0.2 – Draft |
| Status | DRAFT — Pending Review and Approval |
| Created | 19 December 2026 |
| Last updated | 19 December 2026 |
| Location | docs/architecture/DECISION_REGISTER.md |
| Approved by / date | — |

### 1.1 What this register contains

| Kind of decision | Where it is recorded |
|---|---|
| Product decisions DEC-001 to DEC-020 | [PROJECT_VISION.md](../PROJECT_VISION.md) Section 26.2 and [FUNCTIONAL_REQUIREMENTS.md](../FUNCTIONAL_REQUIREMENTS.md) Section 13.3. They are **referenced here, not copied**, so that there is one source for each decision (DOC-02) |
| Architecture decisions (HLA-xx, and later ADR-xxx) | This register, Section 3 |
| Documentation and planning decisions (DOC-xx) | This register, Section 2 |
| Open questions | [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md) |

### 1.2 Status values

| Status | Meaning |
|---|---|
| Confirmed | Decided by the project owner. Changing it needs a new decision that names the one it replaces |
| Recommended | Proposed by the architect with reasons. Not binding until the project owner confirms it |
| Deferred | Deliberately left open. The entry names what must happen before it can be decided |
| Requires validation | Depends on a test, measurement or provider check that has not been done |
| Superseded | Replaced by a later decision, which is named. Never deleted |

### 1.3 Rules

- An entry is never deleted. A replaced entry is marked Superseded with the reason.
- An entry never turns an assumption into a requirement. Where a decision depends on an open question, the question is named.
- A Recommended entry may be used to continue design work, but the documents that rely on it say so.

---

## 2. Documentation and Planning Decisions

| ID | Topic | Decision | Rationale | Alternatives considered | Consequences | Status | Related documents |
|---|---|---|---|---|---|---|---|
| DOC-01 | Documentation structure | Architecture documents live in `docs/architecture/` (activities A01 to A16), detailed design in `docs/design/`, engineering plans in `docs/engineering/`. The six existing documents stay where they are | Keeps the existing layout and the activity list of the architecture README; avoids duplicate documents | One large architecture document; a new top-level structure | Each area has one owning document. The architecture README is the index | Confirmed, 19 December 2026 | [README.md](README.md) |
| DOC-02 | Registers | Architecture and planning decisions are recorded in this register. Product decisions stay in Vision 26.2 and FRD 13.3 and are only referenced. Open questions are indexed in OPEN_QUESTIONS.md, which refers to the existing OQ, ND, T and SCQ items and adds new architecture questions as AQ-xx | One place per kind of decision; no copies that can drift apart | Copy every decision and question into one register | Readers follow links to the owning document | Confirmed, 19 December 2026 | [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md) |
| DOC-03 | Citizen interface | V1 has no citizen web or app frontend. Citizens use voice calls and WhatsApp. The only citizen-facing web element is the access page for the Case File link sent by SMS (DEC-015) | Matches the approved Vision (Sections 9, 13) and the System Context | A citizen web workspace (found only in the superseded earlier brief) | The frontend technology evaluation covers the admin website and the Case File access page only | Confirmed, 19 December 2026 | Vision 13; SYSTEM_CONTEXT.md |
| DOC-04 | Earlier product brief | `info doc.docx` in the project root is a superseded earlier brief (dated 13/12). It is not a source for the architecture. The file is left unchanged | It conflicts with the approved Vision: eight domains, a web workspace, a watch companion, multi-agent AI, human assistance and government actions | Use it as a supplementary source | Nothing in the architecture is derived from it | Confirmed, 19 December 2026 | Vision (approved 1.10) |
| DOC-05 | Implementation order of channels | The voice channel is built before WhatsApp. WhatsApp follows in the same release, and V1 is complete only with both | FRD Section 9.5 places voice in the first stage; DEC-005 allows the phone service to start first; DEC-007 keeps both channels primary | WhatsApp first | The roadmap places WhatsApp integration after the voice foundation | Confirmed, 19 December 2026 | FRD 9.5; DEC-005; DEC-007 |

---

## 3. Architecture Decisions

### 3.1 Summary

| ID | Topic | Status |
|---|---|---|
| HLA-00 | Architecture depth of the HLA | Confirmed |
| HLA-01 | Architecture style: modular monolith with workers and provider adapters | Confirmed |
| HLA-02 | Logical layers, modules and the two data domains | Recommended |
| HLA-03 | Synchronous and asynchronous communication | Recommended |
| HLA-04 | Provider abstraction and integration strategy | Recommended; answers ND-15 if confirmed |
| HLA-05 | AI orchestration: application-controlled workflow, no multi-agent | Recommended |
| HLA-06 | Authoritative scheme store versus search index | Recommended; vector search Requires validation |

### 3.2 Entries

#### HLA-00 — Architecture depth

| Field | Detail |
|---|---|
| Topic | How much the High-Level Architecture decides |
| Decision | The HLA defines major system boundaries, component responsibilities, interactions, communication patterns and architectural relationships. Detailed internal design belongs to the dedicated architecture activities. Security and trust boundaries are considered throughout the HLA |
| Rationale | Keeps the HLA stable while detailed areas evolve, without postponing security |
| Alternatives considered | A detailed HLA covering internals; an HLA without security |
| Consequences | Each dedicated document (A04 to A16) refines one part and must stay inside the HLA boundaries |
| Status | Confirmed by the project owner, 19 December 2026 |
| Related documents | [HIGH_LEVEL_ARCHITECTURE.md](HIGH_LEVEL_ARCHITECTURE.md) |

#### HLA-01 — Architecture style

| Field | Detail |
|---|---|
| Topic | Overall architecture style |
| Decision | A hybrid architecture built around a **modular monolith**: (1) one primary codebase organised into strongly separated modules; (2) defined module interfaces and ownership boundaries; (3) synchronous communication on the live citizen conversation path where appropriate; (4) background workers and a queue for selected asynchronous work; (5) internal events where they give meaningful decoupling; (6) no microservices in V1; (7) voice-media handling and document processing may become independent services later if real operational needs justify it; (8) provider adapters for external providers |
| Rationale | One developer maintains the system. A modular monolith gives clear boundaries without the operational cost of distributed services, and keeps a path to extract the two parts most likely to need separate scaling |
| Alternatives considered | Microservices; a layered monolith without module boundaries; serverless functions |
| Consequences | Module boundaries must be enforced in code and reviews, because a monolith does not enforce them by itself. Extraction later is possible only if modules never share tables |
| Status | Confirmed by the project owner, 19 December 2026. Not to be reopened without a genuine technical contradiction |
| Related documents | [HIGH_LEVEL_ARCHITECTURE.md](HIGH_LEVEL_ARCHITECTURE.md) Section 3; NFR-MAINT-001, NFR-SCALE-005 |

#### HLA-02 — Logical layers, modules and data domains

| Field | Detail |
|---|---|
| Topic | How the monolith is divided |
| Decision | Vertical **modules** grouped into a Citizen domain, a Scheme domain and a Platform group. Each module has internal layers (interface, application, domain, infrastructure), and dependencies point inward. Modules talk only through public module interfaces or internal events, never through each other's tables. Citizen data and scheme data are kept in separate database schemas. The Citizen domain reads scheme information only through one read-only interface that returns the current approved and published version. The Scheme domain never receives citizen information. **The Admin has exactly the access to citizen records that the approved requirements provide** (FR-CASEADM-001 to FR-CASEADM-003, FR-ADMIN-003, FR-ADMIN-004; and FR-RECORD-021 if approved), read only through Citizen-domain interfaces that authorise, limit and record each access. Outbound Delivery belongs to the Citizen domain. Platform modules hold references to citizen records, never their content |
| Rationale | DEC-010 and NFR-PRIV-011 require separate domains; NFR-MAINT-001 requires parts that can be changed separately; HLA-01 requires enforced boundaries |
| Alternatives considered | Horizontal layers across the whole application; fully separate services with separate databases |
| Consequences | Some data is reached through an interface call instead of a database join. Cross-domain queries are impossible by design. The admin website offers no function that copies citizen-record content into scheme work; a citizen's report of wrong scheme information is entered by the Admin by hand (FR-SCHEME-023, AQ-02). The single Admin account protects all citizen records, so its sign-in and recovery (ND-04, OQ-050) are critical |
| Status | Recommended |
| Related documents | [HIGH_LEVEL_ARCHITECTURE.md](HIGH_LEVEL_ARCHITECTURE.md) Sections 4.4 to 4.8 |

#### HLA-03 — Synchronous and asynchronous communication

| Field | Detail |
|---|---|
| Topic | Which work runs immediately and which runs in the background |
| Decision | **Synchronous**: a voice conversation turn, admin website requests, the read of published scheme information. **Asynchronous** through a queue and workers: WhatsApp message processing, document collection and processing, data computed outside the database, Case File generation and delivery, delivery-status handling, retries and scheduled checks. **WhatsApp**: each incoming message is verified, stored with its unique provider identifier and acknowledged at once; conversation jobs run in their own worker lane; one turn runs at a time per conversation, in order; messages that arrive during a turn are answered together in the next turn; temporary send failures are retried for a limited time, permanent refusals are not; delivery status is recorded only as the provider reports it. **Internal events** are written in the same database transaction as the change that causes them (transactional outbox). Every handler is idempotent |
| Rationale | NFR-PERF-006 (background work must not slow calls), NFR-REL-003 (safe repetition), NFR-REL-006 (consistent related records), and provider webhooks that expect a quick answer |
| Alternatives considered | Everything synchronous; everything event-driven; an external message broker in V1 |
| Consequences | A queue and worker runtime are needed; the queue product is chosen in the technology stage (AQ-05). Events give at-least-once delivery, so duplicate handling is mandatory. When a send outcome is unknown and the provider cannot detect a repeat, a rare duplicate reply is accepted in preference to a lost reply. No WhatsApp reply-time target exists yet (AQ-08) |
| Status | Recommended |
| Related documents | [HIGH_LEVEL_ARCHITECTURE.md](HIGH_LEVEL_ARCHITECTURE.md) Sections 5.1 to 5.6 |

#### HLA-04 — Provider abstraction and integration strategy

| Field | Detail |
|---|---|
| Topic | How external providers are connected and replaced |
| Decision | **Ports and adapters at the capability level.** For each external capability the platform owns an interface (port): telephony, WhatsApp messaging, SMS, speech-to-text, text-to-speech, language model, embeddings (only if vector search is validated), document text extraction and OCR, and object storage. One adapter per selected provider implements it, and provider-specific types never leave the adapter. Each adapter declares a **capability profile** whose entries are recorded only after checking with the provider; maps provider errors to fixed **error categories**; and has documented **fallback behaviour** for missing capabilities. Providers are not treated as interchangeable: changing one is a controlled change with contract tests, repeated quality evaluations, a data-handling check and, where data location is affected, the project owner's decision. V1 builds one adapter per capability, with no automatic switching between providers. The language model has separate configurations and credentials for the Citizen and Scheme domains |
| Rationale | NFR-INTER-002 (providers can be replaced), NFR-REL-002 (limit waiting for a provider), NFR-MON-002 (provider problems visible separately). No provider is selected yet, so the platform must not depend on one |
| Alternatives considered | Direct calls to provider software kits from business code; a full multi-provider layer with runtime failover |
| Consequences | Changing a provider means writing one new adapter and passing its contract tests, without changing modules. This is the proposed answer to ND-15 ("how much effort to be able to change providers") |
| Status | Recommended. Needs the project owner's confirmation because it answers ND-15 |
| Related documents | [HIGH_LEVEL_ARCHITECTURE.md](HIGH_LEVEL_ARCHITECTURE.md) Sections 6.1 to 6.7; NFR ND-15 |

#### HLA-05 — AI orchestration

| Field | Detail |
|---|---|
| Topic | How the AI assistant is structured |
| Decision | **An application-controlled conversation workflow**, without multiple agents. Code, not the language model, decides the stage of the conversation and which operation runs. The model returns answers as statements, each naming the retrieved facts it relies on; code checks every statement against current, verified published facts and inserts exact values (amounts, dates, links, official channels) from the published record. When validation fails, the assistant does not go silent: it follows a graded fallback built by code from approved wording and published fields (unconfirmed details named, scheme not recommended, no verified information with the official source or channel, conflicting sources, suspended scheme, prepared message). **Eligibility**: code decides the three groups from structured conditions; a missing fact or an ambiguous condition is always "cannot be determined"; a text-only condition is decided only by the citizen's clear answer to a direct question about it; the AI understands the citizen's words and phrases the result, and never decides or changes a group. The model has no operation that writes scheme information |
| Rationale | FR-VERIFY-009, NFR-AI-002, NFR-AI-004, NFR-AI-007 and NFR-SEC-009 require answers that are grounded, checkable and resistant to injected instructions; a fixed workflow is easier to test (NFR-MAINT-002) and to explain |
| Alternatives considered | A tool-using agent that plans freely; several cooperating agents |
| Consequences | Less flexible phrasing of unusual conversations, in exchange for predictability. Fallback wording needs approval in each language (AQ-09). Whether a second model check of meaning is useful requires validation (AQ-10). Text-only conditions give "cannot be determined" more often until structured conditions are recorded (AQ-03) |
| Status | Recommended |
| Related documents | [HIGH_LEVEL_ARCHITECTURE.md](HIGH_LEVEL_ARCHITECTURE.md) Sections 7.1 to 7.7 |

#### HLA-06 — Authoritative scheme store versus search index

| Field | Detail |
|---|---|
| Topic | Where the truth about schemes is kept, and how it is searched |
| Decision | The **relational database is the only authority** for scheme content, versions, verification status and publication state. One pointer per scheme names its current published version. Search entries are kept in the same database and updated **in the same transaction** as publication, suspension, withdrawal and restoration. The Citizen domain reads only through a published view, with a database role that cannot see drafts, unpublished or old versions; each turn reads in one consistent read transaction; every retrieved fact is checked against the pointer before use; facts reused across turns are checked again. V1 uses structured filters on attributes the understanding step extracts, plus full-text search on names, alternative names and text. **Vector (semantic) search is added only if evaluation shows that it is needed**, preferably in the same database |
| Rationale | BR-029, FR-PIPE-050 and NFR-DATA-006/007 require that only the current approved and published version is used and that a suspension takes effect at once. A first-release catalogue for one sector in one state is expected to be small (OQ-001), which may not need a separate search system |
| Alternatives considered | A separate search cluster; a vector database as the main scheme store |
| Consequences | No separate search infrastructure in V1. The database product must offer transactions, full-text search and read-only roles; it is chosen in the technology stage. Matching in Hindi and Rajasthani relies on structured attributes and on alternative names entered by the Admin; multilingual matching must be evaluated (AQ-04) |
| Status | Recommended. Vector search: Requires validation |
| Related documents | [HIGH_LEVEL_ARCHITECTURE.md](HIGH_LEVEL_ARCHITECTURE.md) Sections 8.1 to 8.6 |

---

## 4. Change History

| Version | Date | Description | Author |
|---|---|---|---|
| 0.1 – Draft | 19 December 2026 | Created. DOC-01 to DOC-05 and HLA-00, HLA-01 recorded as Confirmed; HLA-02 to HLA-06 recorded as Recommended | Project Owner / Individual Project |
| 0.2 – Draft | 19 December 2026 | HLA-02 to HLA-06 revised after the project owner's clarification questions: Admin access to citizen records, WhatsApp processing, adapter profiles and errors, validation fallback and eligibility boundary, same-transaction search and restricted read role. All five remain Recommended | Project Owner / Individual Project |
