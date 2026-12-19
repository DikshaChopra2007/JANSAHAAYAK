# JANSAHAAYAK — Open-Question Register

> **DRAFT — Pending Review and Approval.** This register lists the questions that are still open and that affect the architecture. Existing questions are referenced in the document that owns them and are not copied (DOC-02). New architecture questions are recorded here as AQ-xx.

## 1. Document Information

| Field | Detail |
|---|---|
| Document title | JANSAHAAYAK — Open-Question Register |
| Version | 0.2 – Draft |
| Status | DRAFT — Pending Review and Approval |
| Created | 19 December 2026 |
| Last updated | 19 December 2026 |
| Location | docs/architecture/OPEN_QUESTIONS.md |
| Approved by / date | — |

## 2. Where Questions Are Kept

| Series | Owning document | Content |
|---|---|---|
| OQ-001 to OQ-055 | [FUNCTIONAL_REQUIREMENTS.md](../FUNCTIONAL_REQUIREMENTS.md) Section 13.1 | Product and requirement questions |
| ND-01 to ND-18 | [NON_FUNCTIONAL_REQUIREMENTS.md](../NON_FUNCTIONAL_REQUIREMENTS.md) Section 6 | Quality decisions for the project owner (ND-01 settled) |
| T-01 to T-41 | [NON_FUNCTIONAL_REQUIREMENTS.md](../NON_FUNCTIONAL_REQUIREMENTS.md) Section 5 | Numerical targets without an approved value |
| SCQ-01 to SCQ-17 | [SYSTEM_CONTEXT.md](SYSTEM_CONTEXT.md) | System-context questions |
| UD-xx | [USER_JOURNEYS.md](../USER_JOURNEYS.md) | Journey decisions |
| AQ-xx | This register, Section 4 | Questions raised during architecture work |

A question is answered in its owning document. This register is then updated to show it as closed.

## 3. Existing Questions That Affect the Architecture

The list names only the questions that shape an architecture decision. The wording is in the owning document.

| ID | Short topic | Architecture areas affected | Can design continue? |
|---|---|---|---|
| OQ-001 | First-release scheme catalogue | Knowledge, scheme data, capacity | Yes; size is an assumption until answered |
| OQ-002, OQ-003, OQ-025 | Speech quality; Rajasthani varieties | Voice, AI, provider choice | Yes; behind provider interfaces |
| OQ-004, SCQ-02, SCQ-03 | WhatsApp provider and capabilities | WhatsApp, integration | Yes; behind provider interfaces |
| OQ-006 | Consent wording and mechanism | Citizen data, voice, WhatsApp | Yes; mechanism designed, wording open |
| OQ-007, OQ-044 | Retention periods; temporary audio, transcripts and logs | Citizen data, storage, deletion jobs | Yes; periods are configuration, never invented |
| OQ-008 | Caller recognition and verification | Citizen data, sessions | Yes; V1 design assumes no recognition |
| OQ-010, SCQ-01 | Telephony provider and number type | Voice, integration | Yes; behind provider interfaces |
| OQ-016, OQ-017 | Case File contents; relation to the assistance record | Case File, citizen data | Yes; contents are a template |
| OQ-029 to OQ-031 | Pipeline approval; official sources and automated access; extraction quality | Scheme data, document processing | Yes; manual entry is the base path, automation is optional |
| OQ-032 | Detailed publication rules and review checklist | Admin, scheme data | Yes; rules are data, not code |
| OQ-045 | What each provider records and retains | Security, provider trust | Yes; recorded per adapter |
| OQ-050, ND-04, SCQ-12 | Admin sign-in second factor and access recovery | Security, Admin | Partly; the mechanism must be decided before real citizen data |
| OQ-052 | Details of WhatsApp conversations | WhatsApp, AI | Yes |
| OQ-053, OQ-054, OQ-055 | SMS provider; Case File link security; special delivery cases | Case File, integration, security | Partly; link validity period (T-41) open |
| ND-02, ND-17 | Expected pilot volume; WhatsApp volume | Deployment, capacity | Yes; sized for a small pilot |
| ND-09 | Number of environments | Deployment | Partly; at least test and live (NFR-OPS-001) |
| ND-10 | Monthly cost limit | Technology, providers | Partly; blocks paid provider choices |
| ND-11 | Acceptable data loss and recovery time | Deployment, backup | Partly; blocks backup design values |
| ND-13, SCQ-05 | Where citizen data may be stored or processed | Deployment, providers | **No** for hosting and provider choices |
| ND-14 | Interface formats and internal boundaries | HLA | Answered in part by HLA-02 and HLA-03 if confirmed |
| ND-15 | Effort to be able to change providers | HLA | Answered by HLA-04 if confirmed |

## 4. Architecture Questions (AQ)

| ID | Question | Why it matters | Options | Impact of leaving it open | Decided by | Needed before | Status |
|---|---|---|---|---|---|---|---|
| AQ-01 | Does the telephony provider handle speech recognition and synthesis, or does the platform send audio to separate speech services? | Determines where citizen audio flows, the main source of voice delay and whether voice media later needs its own service (HLA-01 point 7) | (a) Provider-managed speech; (b) platform streams audio to speech services; (c) mixed | The voice port is designed to support both; the call flow cannot be timed | Provider evaluation (OQ-002, OQ-010), then the project owner | Voice integration milestone | Open |
| AQ-02 | How does a citizen's report of wrong scheme information reach the Admin without citizen data entering the scheme domain? | DEC-010 forbids citizen data in the scheme pipeline; FR-SCHEME-023 is Proposed and entered by the Admin | (a) The Admin enters the report by hand after reading the assistance record; the admin website offers no copy function; (b) the assistant creates a report that contains only the scheme, the detail and the date | Reports are handled manually by the Admin | Project owner | Citizen conversation milestone | Open |
| AQ-03 | Are eligibility conditions stored as structured rules, as text, or both? | Structured rules allow repeatable comparison (NFR-AI-005); text is faster to enter | (a) Structured where possible, text otherwise; (b) text only, compared by the language model; (c) structured only | Eligibility guidance cannot be finalised | Architect after the catalogue research (OQ-001, OQ-032) | Eligibility milestone | Open; option (a) is recommended. Under HLA-05 (Section 7.6), a text-only condition is decided only by the citizen's clear answer to a direct question about it; the AI does not interpret free text to decide a group in V1 |
| AQ-04 | Is vector (semantic) search needed in addition to structured filters and full-text search? | Everyday wording in Hindi, English and Rajasthani may not match scheme wording | (a) Not needed; (b) add similarity search inside the database; (c) separate search system | Retrieval is built without it; a later addition stays possible (HLA-06) | Evaluation with real questions (NFR-AI-003) | Knowledge retrieval milestone | Requires validation |
| AQ-05 | Which queue and worker technology is used? | HLA-03 needs reliable background work | (a) A queue kept in the relational database; (b) a separate message broker | None for design; needed before the development foundation | Technology stage | Development foundation | Open |
| AQ-06 | Are a citizen's voice call and WhatsApp conversation ever linked? | Linking needs reliable identification, which is not approved (OQ-008), and affects Case File delivery (OQ-055) | (a) Never linked in V1; (b) linked after verification | V1 treats them as separate journeys | Project owner, with OQ-008 and OQ-055 | Before linking is built | Open; option (a) is the V1 assumption |
| AQ-07 | How long is live conversation state kept after a call or conversation ends? | Session state may contain citizen statements before consent is given | (a) Deleted when the session ends, apart from what consent allows; (b) kept for a period | Session state is kept apart from assistance records and deleted by a configurable rule | Project owner, with OQ-007, OQ-020 and OQ-044 | Before real citizen data | Open |
| AQ-08 | What reply time is acceptable on WhatsApp, and when must a citizen be told that a reply is delayed? | No target exists; T-01 and NFR-PERF-003 apply to calls. Retry timing and the fallback in HLA-03 and HLA-05 depend on it | (a) Add a target like T-01 after measuring; (b) no target, only monitoring | Retry and fallback timing are configuration values without an approved limit | Project owner, after measurement | Before WhatsApp is used with citizens | Open |
| AQ-09 | What is the approved wording of the fallback answers (no verified information, unconfirmed detail, conflicting sources, prepared messages) in each language? | Fallback answers are built from fixed wording (HLA-05, Section 7.5); fixed wording shown to citizens needs approval | (a) Wording drafted by the architect and approved by the project owner; (b) wording generated by the AI | Fallbacks cannot be finalised | Project owner | Before the controlled pilot | Open; option (a) is recommended |
| AQ-10 | Is a second model check of the meaning of each statement useful in addition to the code checks? | Code checks facts, values and versions, but cannot fully check that a paraphrase keeps the meaning (HLA-05, Section 7.5) | (a) Code checks only; (b) code checks plus a second model check | Residual risk is measured by evaluation only | Evaluation (NFR-AI-004; ND-07, ND-08) | AI evaluation milestone | Requires validation |

## 5. Change History

| Version | Date | Description | Author |
|---|---|---|---|
| 0.1 – Draft | 19 December 2026 | Created with the index of existing questions and AQ-01 to AQ-07 | Project Owner / Individual Project |
| 0.2 – Draft | 19 December 2026 | AQ-02 and AQ-03 refined; AQ-08 to AQ-10 added after the HLA clarifications | Project Owner / Individual Project |
