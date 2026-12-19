# JANSAHAAYAK — Overall Workflow

> **Reviewed and aligned — not a separately approved document.** It is aligned with the five documents that the project owner approved on 19 December 2026. It brings together the workflow diagrams that already exist in the project documents. It adds no requirement and no decision. Nothing in it has been built.

## Document Information

| Field | Detail |
|---|---|
| Document title | JANSAHAAYAK — Overall Workflow |
| Version | 0.2 |
| Status | Reviewed and aligned with the approved source documents (19 December 2026). Not a separately approved document |
| Created | 19 December 2026 |
| Last updated | 19 December 2026 |
| Location | docs/OVERALL_WORKFLOW.md |
| Approved by / date | Not applicable: workflow reference, aligned with approved documents |

**Document purpose.** One visual reference for how JANSAHAAYAK is intended to work, for citizens and for the Admin. It helps the project owner review the complete platform workflow before the High-Level Architecture is started.

**Scope.** The intended workflows of V1: Rajasthan, Education and Scholarships, the voice phone assistant and the WhatsApp assistant, the Case File, and the Admin's work on scheme information. Section 9 shows later sectors only as a direction. This document is not a system architecture, technology choice, data design, interface specification, AI design or infrastructure plan.

**Related documents.** All five were approved by the project owner on 19 December 2026.

| Document | Version | Use here |
|---|---|---|
| [docs/PROJECT_VISION.md](PROJECT_VISION.md) | 1.10 – Approved | Source of the diagrams in Sections 7 to 9; decision record in Section 26.2 |
| [docs/FUNCTIONAL_REQUIREMENTS.md](FUNCTIONAL_REQUIREMENTS.md) | 1.13 – Approved | Requirements behind each step; decision record in Section 13.3 |
| [docs/NON_FUNCTIONAL_REQUIREMENTS.md](NON_FUNCTIONAL_REQUIREMENTS.md) | 0.12 – Approved | Quality expectations; not repeated here |
| [docs/USER_JOURNEYS.md](USER_JOURNEYS.md) | 0.10 – Approved | Source of the diagrams in Sections 1 to 6, with the steps, exceptions and requirement references |
| [docs/architecture/SYSTEM_CONTEXT.md](architecture/SYSTEM_CONTEXT.md) | 0.6 – Approved | System boundary, actors and external systems |

**How the diagrams were prepared.** Each diagram is copied from the document named under it. Four labels were changed so that every diagram uses the same term, "approved and published", for the information the assistant may use (DEC-017, DEC-020). The same change was then made in the source documents, so the diagrams here and there are identical. The changes are listed in Section 12.1. No step was removed and none was added.

**Terms used in all diagrams.**

| Term | Meaning |
|---|---|
| Citizen | The person who calls or writes on WhatsApp. One of exactly two human actors (DEC-002) |
| Admin | The only person who manages JANSAHAAYAK. The same person earlier called Super Admin (DEC-008) |
| AI assistant | The automated assistant that serves citizens by voice and on WhatsApp. It is a system element, not a person |
| Approved and published scheme information | The current scheme version that the Admin approved and then published. The only scheme information the assistant uses (FR-PIPE-050) |
| Case File | The Service-Readiness Case File, a PDF created only with the citizen's consent |

**Revision history.**

| Version | Date | Description | Author |
|---|---|---|---|
| 0.1 – Draft | 19 December 2026 | Created from the nine diagrams in USER_JOURNEYS.md (Sections 9.1 to 9.6) and PROJECT_VISION.md (Sections 9, 13.1 and 15.2). Four labels aligned with DEC-020 | Project Owner / Individual Project |
| 0.2 – Draft | 19 December 2026 | The source diagrams in USER_JOURNEYS.md and PROJECT_VISION.md now use the same four labels. Section 12.1 updated | Project Owner / Individual Project |
| 0.2 – Reviewed | 19 December 2026 | Recorded as reviewed and aligned with Vision 1.10, FRD 1.13, NFR 0.12, User Journeys 0.10 and System Context 0.6, approved on 19 December 2026. No content or diagram changed | Project Owner / Individual Project |

---

## 1. Citizen Voice Interaction Workflow

A citizen calls the helpline. The assistant says that it is an automated AI assistant and that outside providers may process speech (DEC-012). The citizen chooses a language and explains the need. The assistant asks only relevant questions, looks for approved and published scheme information, and either explains it or states the limit and names the official channel. With consent, it keeps a limited assistance record and Case File. A voice-only citizen who wants the Case File receives an SMS with a secure, time-limited link to the PDF (DEC-015).

**Source:** USER_JOURNEYS.md Section 9.1 (journeys CJ-01 to CJ-06 and CJ-08).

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

The order of the notices, the language choice and the consent question is not decided (OQ-019).

## 2. Scheme Discovery and Eligibility Assessment

The assistant checks that the request is in scope, asks relevant questions and searches approved and published schemes that apply in Rajasthan. It explains why each scheme may be relevant. For the scheme the citizen chooses, it compares each recorded condition with the facts the citizen gave and groups the conditions as appearing satisfied, not appearing satisfied, or not determinable. This is guidance only; the issuing authority decides. It then explains benefits, documents and procedure.

**Source:** USER_JOURNEYS.md Section 9.2 (journeys CJ-02 and CJ-03).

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

## 3. Unsupported Questions and Out-of-Scope Requests

When a citizen asks for a person, the assistant explains that no person, callback or transfer is available (DEC-001, DEC-013). When approved and published information does not support an answer, the assistant may ask a clarifying question. Otherwise it says that no verified answer is available, does not guess, and names the official source or channel if one is recorded.

**Source:** USER_JOURNEYS.md Section 9.3 (journey CJ-08).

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

## 4. Admin Scheme Collection, Verification and Publication

The Admin researches official sources, records why each source is official and collects the information with its origin. AI assistance may help to find, collect, extract and organise information, and may flag missing information and inconsistencies (DEC-009, DEC-018). It cannot verify, approve, publish or restore anything (DEC-017, FR-PIPE-052). The Admin compares each detail with its source and records the verification outcome. Approval is blocked while a publication condition is not met (FR-PIPE-049). After approval, publication is a separate Admin action with a preview and explicit confirmation (DEC-020, FR-SCHEME-010). An approved but unpublished version is not used for citizens.

**Source:** USER_JOURNEYS.md Section 9.4 (journeys AJ-02 to AJ-05).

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

The diagram shows complete approval. A scheme may also be published with some details unconfirmed, under the eight conditions of DEC-018. One Admin does all of this without a second approver; the safeguards of DEC-019 apply instead (Section 10).

## 5. Scheme Information Lifecycle

Scheme information moves from raw to processed, reviewed and approved. Only a version that the Admin then publishes reaches the AI assistant. A change, a due review or a reported error leads to new collection and review, while doubtful details are withheld or qualified. A published scheme can be suspended or marked inactive, and return only after review, approval and publication. A withdrawn scheme and a rejected draft are kept as records.

**Source:** USER_JOURNEYS.md Section 9.5.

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

## 6. WhatsApp Conversational Workflow

WhatsApp is a primary V1 channel for two-way conversations with the same AI assistant (DEC-006, DEC-007). The first reply gives the AI and outside-processing notice. Answers are verified, or the limit and the official channel are named. An unsupported message type leads to a request to write or call. With consent, the Case File PDF is sent as a WhatsApp document attachment (DEC-014). If delivery fails or is not confirmed, the assistant does not claim delivery and gives the key points.

**Source:** USER_JOURNEYS.md Section 9.6 (journey CJ-07).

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

The WhatsApp provider and the message types it supports still need validation (OQ-004).

## 7. Overall Platform Interaction

The citizen reaches the same AI assistant by phone or on WhatsApp. The assistant uses only approved and published scheme information, which the Admin maintains on the admin website. With consent, the assistant creates the Case File, which reaches the citizen as a WhatsApp attachment or, for voice-only citizens, as an SMS link. For applications, the assistant only gives links to official government portals (DEC-011).

**Source:** PROJECT_VISION.md Section 9.

```mermaid
flowchart LR
  C[Citizen] -->|phone call| V[AI assistant:<br/>voice and WhatsApp]
  C -->|WhatsApp conversation| V
  V --> I[Approved and published<br/>scheme information]
  V --> R[Service-Readiness Case File<br/>PDF, with consent]
  R -->|WhatsApp attachment, or<br/>SMS link for voice-only| C
  A[Admin website<br/>Admin] --> I
  A --> R
  V -->|gives link to| O[Official government<br/>application portals]
```

The diagram shows intended relationships, not a technical architecture. Citizen information and scheme information are separate domains that meet only when the assistant compares a citizen's circumstances with approved scheme information (DEC-010).

## 8. End-to-End Voice Call Journey

A short summary of a whole call, from the welcome and notices to the closing next steps. Section 1 shows the same call in more detail.

**Source:** PROJECT_VISION.md Section 13.1.

```mermaid
flowchart TD
  A[Call] --> B[Welcome and notices]
  B --> C[Language]
  C --> D[Citizen explains need]
  D --> E[Intent and sector]
  E --> F[Relevant schemes]
  F --> G[Follow-up questions]
  G --> H[Eligibility, benefits,<br/>documents, procedure]
  H --> I[Official channel and sources]
  I --> J{Reliable answer<br/>available?}
  J -- no --> K[Limits explained,<br/>official source or channel given]
  J -- yes --> L[Assistance record<br/>with consent]
  K --> L
  L --> M[Clear next steps, call ends]
```

## 9. Product Rollout Roadmap

The first release covers Education and Scholarships in Rajasthan. Healthcare, social welfare, and identity and civil documentation are later directions. Their order and dates are not decided, and they are not first-release commitments.

**Source:** PROJECT_VISION.md Section 15.2.

```mermaid
flowchart LR
  R1["First release<br/>Education and Scholarships"] --> L["Later releases<br/>Healthcare · Social welfare ·<br/>Identity and civil documentation<br/>(order and dates not decided)"]
```

---

## 10. Cross-Workflow Rules

These rules apply to every workflow above. They summarise existing decisions and requirements and add nothing.

| Rule | What it means in the workflows | Basis |
|---|---|---|
| AI assistance versus Admin authority | AI may help find, collect, extract and organise scheme information, and may flag missing information and inconsistencies. Only the Admin verifies, approves, publishes and restores. One Admin does this without a second approver, with these safeguards: protected audit records, version history, before-and-after comparison, review checklist, publication preview, explicit confirmation, traceable Admin actions and controlled restoration | DEC-009, DEC-017, DEC-019; FR-PIPE-052, BR-030 |
| Approved scheme information only | The assistant uses only the current approved and published version. Unconfirmed information is never presented as verified. An unconfirmed detail is named as such, and no definitive eligibility claim rests on unverified information | DEC-017, DEC-018; FR-PIPE-050, FR-VERIFY-009, FR-DISC-010, BR-006, BR-048 |
| Separate approval and publication | Approval and publication are two Admin actions. Approval never publishes automatically. An approved but unpublished version does not replace the published one | DEC-016, DEC-020; FR-PIPE-047, FR-SCHEME-010 |
| Citizen-data handling | Citizen information and scheme information are separate domains. Citizen information never enters the scheme data pipeline. Assistance records and Case Files are kept only with consent | DEC-010; BR-052. Consent wording is open (OQ-006) |
| Application portals are link-only | The assistant explains eligibility, documents and steps and gives links to official portals, where citizens apply themselves. It does not submit applications, sign in to portals or retrieve an application status | DEC-011 |
| AI disclosure and outside processing | Citizens are told that they are talking to an automated AI assistant and not a person, that outside technology providers may process their speech, and that their information is processed to give the assistance they ask for. This applies to calls and, where relevant, to WhatsApp conversations | DEC-012; BR-051. The wording is open (OQ-021) |
| Case File delivery | On WhatsApp: the PDF as a document attachment. For voice-only citizens: an SMS with a secure, time-limited link to the PDF | DEC-014, DEC-015 |
| Two channels, two people, no human assistance | Voice and WhatsApp are both primary V1 channels; the phone service may start first. Citizens are served only by the AI assistant, now and in the long term | DEC-001, DEC-002, DEC-005, DEC-007, DEC-013; BR-050 |

## 11. Related Documents

| Document | Path | Relevant sections |
|---|---|---|
| Project Vision | [docs/PROJECT_VISION.md](PROJECT_VISION.md) | 9 Proposed Solution, 13 Product Interfaces and Channels, 15 Future Sector Expansion, 20 Government Information Trust and Accuracy |
| Functional Requirements (FRD) | [docs/FUNCTIONAL_REQUIREMENTS.md](FUNCTIONAL_REQUIREMENTS.md) | 8 Functional Workflows (WF-01 to WF-35), 10.5 Decision traceability, 13.1 Open questions register |
| Non-Functional Requirements (NFR) | [docs/NON_FUNCTIONAL_REQUIREMENTS.md](NON_FUNCTIONAL_REQUIREMENTS.md) | Quality requirements for the same workflows |
| User Journeys | [docs/USER_JOURNEYS.md](USER_JOURNEYS.md) | 7 Alternative and Exception Flows, 9 Journey Diagrams, 10 Requirement traceability |
| System Context Architecture | [docs/architecture/SYSTEM_CONTEXT.md](architecture/SYSTEM_CONTEXT.md) and [docs/architecture/system-context.drawio](architecture/system-context.drawio) | System boundary, actors and external systems |
| Decision register | [docs/PROJECT_VISION.md](PROJECT_VISION.md) Section 26.2 and [docs/FUNCTIONAL_REQUIREMENTS.md](FUNCTIONAL_REQUIREMENTS.md) Section 13.3 | DEC-001 to DEC-020 |

## 12. Open Items and Limitations

### 12.1 Changes compared with the source diagrams

| Section | Source | Change | Reason |
|---|---|---|---|
| 1 | USER_JOURNEYS.md 9.1 | "Approved scheme information" became "Approved and published scheme information" | Terminology aligned with DEC-020 and FR-PIPE-050 |
| 2 | USER_JOURNEYS.md 9.2 | "Search approved schemes" became "Search approved and published schemes" | Same |
| 3 | USER_JOURNEYS.md 9.3 | "Supported by approved information?" became "Supported by approved and published information?" | Same |
| 7 | PROJECT_VISION.md 9 | "Verified scheme information" became "Approved and published scheme information" | Same. Under DEC-018 published information may contain details marked as unconfirmed, so "verified" overstated it |

No syntax errors were found. No other step, label or connection was changed. At the project owner's request, the same four labels were also changed in USER_JOURNEYS.md (version 0.10) and PROJECT_VISION.md (version 1.10) on 19 December 2026.

### 12.2 Open items

| ID | Open item | Sections |
|---|---|---|
| OQ-019 | Order of notices, language choice and consent question | 1, 8 |
| OQ-006, OQ-021 | Consent wording; wording of the AI and outside-processing notice | 1, 6 |
| OQ-002, OQ-003, OQ-025 | Speech quality and Rajasthani varieties | 1, 8 |
| OQ-018, OQ-040, OQ-041 | Information about another person or a child; minors | 1, 2 |
| OQ-001 | First-release scheme catalogue | 2, 9 |
| OQ-022 | How an official link is given during a voice call | 7, 8 |
| OQ-004, OQ-052 | WhatsApp provider and details of WhatsApp conversations | 6, 7 |
| OQ-016, OQ-017 | Case File contents; relation between assistance record and Case File | 1, 6, 7 |
| OQ-053, OQ-054, OQ-055 | SMS provider; Case File link security; delivery in special cases, such as a caller who also uses WhatsApp | 1, 6, 7 |
| OQ-029, OQ-030 | Approval of the detailed Scheme Data Pipeline; official sources and automated access | 4, 5 |
| OQ-032 | Detailed publication rules: essential details, details that affect eligibility, overridable checks, contents of the review checklist. The product-level decision (DEC-018) stays confirmed | 4, 5 |
| OQ-011 | Source-conflict procedure | 4 |
| OQ-012, OQ-034 | Reverification interval; handling of possible source changes | 5 |
| OQ-035, OQ-048 | Citizens affected by incorrect guidance; meanings of suspended, inactive and withdrawn | 5 |
| — | Order and dates of later sectors (Vision Section 15) | 9 |

### 12.3 Limitations

- The diagrams show intended behaviour from the approved documents. They change only when those documents change.
- The diagrams show the main paths. Exceptions and failures are listed in USER_JOURNEYS.md Section 7 and in FRD Section 8.
- Section 8 is a summary and leaves out the Case File delivery shown in Section 1.
- No technology, provider or design is implied by any element.

