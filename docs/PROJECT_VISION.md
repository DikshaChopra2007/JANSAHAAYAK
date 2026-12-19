# JANSAHAAYAK — Project Vision

## 1. Document Information

| Field | Value |
|---|---|
| Document Name | Project Vision |
| Project Name | JANSAHAAYAK |
| Document Version | Version 1.10 – Approved |
| Author | Project Owner / Individual Project |
| Document Status | APPROVED |
| Approved by / date | Project Owner, 19 December 2026 |
| Document Location | docs/PROJECT_VISION.md |

### 1.1 Purpose of this document

This is the first foundational planning document for JANSAHAAYAK. It explains what JANSAHAAYAK is, why it is needed, whom it is intended to serve, what its first release is intended to include and how it may evolve. Later planning documents (requirements, user journeys, architecture and implementation plans) are expected to build on it.

This document describes **intended** product direction. **Nothing described here is claimed to be implemented.**

### 1.2 Decision labels used in this document

| Label | Meaning |
|---|---|
| **Confirmed** | An explicitly approved project decision. |
| **Proposed** | A recommended product decision that has not yet received explicit approval. |
| **Assumption** | A temporary planning assumption that must be validated. |
| **Requires Validation** | A matter that needs external testing, provider confirmation, research or legal review. |
| **Unresolved** | A decision that remains open and must be addressed later. |
| **Withdrawn** | An earlier item that is no longer part of the project. Its number is kept for traceability and is not reused. |

Proposed items are never to be read as confirmed commitments or operational facts.

---

## 2. Executive Summary

JANSAHAAYAK is an individual public-service technology project, developed as a resume project, with the objective of addressing real difficulties citizens face in finding, understanding and acting on government schemes and services. **(Confirmed)**

In the long term, JANSAHAAYAK aims to become a comprehensive digital public-service assistance platform that connects citizens with relevant government schemes, services, departments and authorized application systems. Its confirmed citizen assistance model is AI-operated, without human operators now or later (DEC-001, DEC-013). **(Confirmed direction)**

The first release is intended to be focused:

| Dimension | First-release direction | Status |
|---|---|---|
| Geography | Rajasthan, India: Rajasthan State Government schemes, and Central Government schemes applicable to eligible citizens in Rajasthan | Confirmed |
| Sector | Education and Scholarships only | Confirmed |
| Languages | Hindi, English and Rajasthani (with Rajasthani varieties to be evaluated) | Confirmed scope; quality Requires Validation |
| Citizen channels | Two primary channels: voice calling and WhatsApp conversations, both with the AI assistant (DEC-007) | Confirmed; WhatsApp provider access Requires Validation |
| Admin interface | Centralized admin website, operated by one Admin (the project owner) | Confirmed |
| Citizen assistance model | AI-operated helpline. The AI assistant handles every citizen conversation, by phone and by WhatsApp; there is no human operator, callback or handoff (DEC-001) | Confirmed |

A citizen would call JANSAHAAYAK or write to it on WhatsApp, describe their need in their preferred language, and receive understandable, source-grounded guidance on relevant schemes, eligibility conditions, benefits, required documents and official application procedures. Each assistance journey may be summarised in a **Service-Readiness Case File**, a JANSAHAAYAK assistance record that is not a government document. It is delivered as a PDF: by WhatsApp, or through a link sent by SMS for citizens who use voice only (DEC-014, DEC-015). When the assistant cannot answer reliably, it says so and directs the citizen to the appropriate official government source or channel.

JANSAHAAYAK is intended to **complement** government departments and official portals, not replace them. It is not government-operated, government-authorized or government-endorsed. It does not approve benefits, guarantee eligibility or submit applications. In V1 it gives links to official portals, where citizens apply themselves (DEC-011).

---

## 3. Project Overview

| Item | Description |
|---|---|
| What it is | A voice-first, multilingual, AI-operated citizen assistance service, planned as an individual public-service technology project |
| Project identity | Individual resume project with a social-impact objective (Confirmed). Not a registered startup, NGO, government initiative, government-operated service, government-authorized platform or established public-sector organization |
| Who it is for | Citizens in Rajasthan, starting with students and families seeking education and scholarship assistance |
| What it does (intended) | Helps citizens discover relevant schemes, understand eligibility, benefits, documents and procedures, and reach official application channels |
| How citizens access it (intended) | By phone call or WhatsApp conversation, in Hindi, English or Rajasthani |
| How it is managed (intended) | Through a centralized admin website used by the Admin, who manages information, data and the system but does not handle citizen calls or queries |
| Current status | Planning stage. No capability described in this document is implemented |

The initial product direction is an AI-powered government assistance platform. It is intended to help citizens:

- Discover relevant government schemes and services.
- Understand eligibility criteria.
- Understand available benefits.
- Learn about required documents.
- Understand application procedures.
- Receive personalized informational guidance.
- Access relevant official application channels.
- Know honestly when the assistant cannot answer, and which official source or channel to use instead.

---

## 4. Vision Statement

> **A future in which every citizen can understand and act on the government services meant for them — in a language they are comfortable with, through a simple conversation that is honest about what it does not know.**

---

## 5. Mission Statement

> **To help citizens in Rajasthan find, understand and prepare for relevant government schemes, starting with education and scholarships, through a voice-first, multilingual assistant that relies on verified official information, is open about uncertainty, and directs them to official sources when it cannot answer.**

The mission describes what JANSAHAAYAK is working towards. It does not describe existing capabilities.

"Voice-first" in this document means that a citizen can get the complete guidance by voice alone, without reading or using the internet. It does not rank the two channels (DEC-007).

---

## 6. Project Background

Government schemes and services in India are created and administered by many authorities: Central Government ministries, State Government departments and their implementing agencies. Information about them is published through notifications, departmental websites, scheme portals, guidelines and other official publications.

For a citizen, using a scheme typically involves several steps: learning that the scheme exists, working out whether it applies to them, understanding what they would receive, collecting the right documents, and completing an application through the correct official channel within the applicable time frame. Each step may involve different sources, terminology and procedures.

JANSAHAAYAK starts from the observation that **publishing information is not the same as making it usable**. Many citizens may benefit from a way to describe their situation in their own words and language, and to receive a clear explanation of what may be relevant to them and what to do next, together with references to the official sources behind that explanation.

The project begins in Rajasthan and in one sector, education and scholarships, so that information can be gathered, verified and tested carefully before any expansion.

---

## 7. Problem Definition

The eight problem areas below describe difficulties citizens **may** face. They are not claims that every portal, helpline or department is ineffective, and no statistics are asserted.

### 7.1 Fragmented government information

| Aspect | Description |
|---|---|
| What it is | Information about a single need can be spread across several authorities, websites, portals and documents. |
| Why it occurs | Schemes are created by different Central and State bodies, each publishing through its own channels and formats, and updates are issued at different times. |
| How citizens experience it | A student may find one scheme on a department website, another on a scholarship portal and an amendment in a separate notification, without knowing whether they have found everything relevant. |
| Difficulties created | Time spent searching, uncertainty about completeness, reliance on outdated or partial information, and missed opportunities. |
| Why existing channels may not suffice for everyone | Official channels are usually organised by department or scheme rather than by a citizen's situation; a citizen must already know where to look. |
| How JANSAHAAYAK intends to address it | Bring relevant verified scheme information for the supported sector and geography together in one place, organised around the citizen's need, with references to each official source. |

### 7.2 Lack of awareness of government schemes and benefits

| Aspect | Description |
|---|---|
| What it is | Citizens may not know that a scheme relevant to them exists, or what it provides. |
| Why it occurs | Information may not reach every community; scheme names can be unfamiliar; awareness may depend on personal networks or local intermediaries. |
| How citizens experience it | A family may learn about a scholarship only after its application period has closed, or never learn about it. |
| Difficulties created | Eligible citizens may not apply for benefits intended for them. |
| Why existing channels may not suffice for everyone | Discovery through websites usually requires the citizen to search for something they do not yet know exists. |
| How JANSAHAAYAK intends to address it | Allow citizens to describe their situation ("I am in Class 11 and my family income is low") and suggest schemes that may be relevant, instead of requiring a scheme name. |

### 7.3 Confusion about eligibility criteria

| Aspect | Description |
|---|---|
| What it is | Eligibility conditions can be detailed, conditional and expressed in formal language. |
| Why it occurs | Criteria may combine income, category, residence, course, institution, marks, age and other conditions, sometimes with exceptions or amendments. |
| How citizens experience it | A citizen may be unsure whether a condition applies to them or what a term means. |
| Difficulties created | Citizens may not apply when they could, or may spend effort applying when they clearly do not meet a condition. |
| Why existing channels may not suffice for everyone | Published criteria are general; applying them to one person's circumstances requires interpretation. |
| How JANSAHAAYAK intends to address it | Ask relevant follow-up questions and explain, in plain language, which documented conditions appear satisfied, which do not, and what information is still missing — as guidance only, never as a guarantee or decision. |

### 7.4 Language barriers

| Aspect | Description |
|---|---|
| What it is | Information may not be available, or easily understood, in the language a citizen is most comfortable using. |
| Why it occurs | Official documents may be issued in limited languages and use formal or technical vocabulary; regional languages and spoken varieties may not be covered. |
| How citizens experience it | A citizen who speaks Rajasthani at home may find formal Hindi or English documents hard to follow. |
| Difficulties created | Misunderstanding, dependence on others for interpretation, and reluctance to seek help. |
| Why existing channels may not suffice for everyone | Written content in formal language does not adapt to the reader's preferred language or speaking style. |
| How JANSAHAAYAK intends to address it | Support conversations in Hindi, English and Rajasthani, with Rajasthani varieties evaluated progressively, and explain official terms in simple language. |

### 7.5 Complex application procedures

| Aspect | Description |
|---|---|
| What it is | Applying can involve registrations, forms, document uploads, verification steps, institutional involvement and deadlines. |
| Why it occurs | Procedures reflect administrative and verification requirements that differ between schemes and authorities. |
| How citizens experience it | A student may not know the order of steps, where to apply, or which document is needed at which step. |
| Difficulties created | Incomplete applications, missed deadlines and repeated visits or attempts. |
| Why existing channels may not suffice for everyone | Procedure descriptions may be long, scattered or written for readers already familiar with the process. |
| How JANSAHAAYAK intends to address it | Explain the documented procedure step by step, list the required documents, and direct the citizen to the official application channel. |

### 7.6 Digital literacy barriers

| Aspect | Description |
|---|---|
| What it is | Some citizens have limited experience using websites, portals or online forms, or limited access to devices and internet connectivity. |
| Why it occurs | Differences in education, age, access to technology and familiarity with digital services. |
| How citizens experience it | A citizen may own a basic phone but find it difficult to navigate a portal or read a PDF guideline. |
| Difficulties created | Dependence on intermediaries, possible costs, and exclusion from information that is only easy to access online. |
| Why existing channels may not suffice for everyone | Many information channels assume the citizen can search, read and navigate online content. |
| How JANSAHAAYAK intends to address it | Offer an ordinary phone call as a primary channel, which requires speaking rather than reading or navigating a website. Citizens who prefer to write can use WhatsApp. |

### 7.7 Lack of personalized assistance

| Aspect | Description |
|---|---|
| What it is | General information does not answer "what applies to me, and what should I do next?" |
| Why it occurs | Personal guidance requires time and knowledge, and is not always available at the moment a citizen needs it. |
| How citizens experience it | A citizen reads general information but remains unsure about their own case. |
| Difficulties created | Uncertainty, delay and incorrect assumptions. |
| Why existing channels may not suffice for everyone | Static content cannot ask questions about the citizen's circumstances. |
| How JANSAHAAYAK intends to address it | Use a conversation to understand the citizen's situation and give informational guidance tailored to it, recorded where the citizen consents in a Service-Readiness Case File. |

### 7.8 Difficulty getting an explanation when confused

| Aspect | Description |
|---|---|
| What it is | When a citizen is confused, they may not easily find someone or something that can explain their situation. |
| Why it occurs | Existing help is limited by availability, working hours and capacity, and it is not always clear whom to contact. |
| How citizens experience it | A citizen with a complex or unclear situation may not know where to turn. |
| Difficulties created | Unresolved questions and abandoned applications. |
| Why existing channels may not suffice for everyone | Helplines and offices may be busy, hard to reach or limited to specific matters. |
| How JANSAHAAYAK intends to address it | Let the citizen ask the AI assistant directly, by voice or WhatsApp, with clarifying questions and simple explanations. Where the assistant cannot answer reliably, it says so and names the appropriate official source or channel. JANSAHAAYAK itself provides no human support. |

---

## 8. Why JANSAHAAYAK Is Needed

### 8.1 Information availability is not information accessibility

A scheme can be fully published online and still be out of reach in practice. A citizen may still struggle to:

| Step | Possible difficulty |
|---|---|
| Discover | Not knowing the scheme exists or what it is called |
| Assess applicability | Not knowing whether it applies to their state, category or situation |
| Interpret eligibility | Finding the criteria hard to apply to their own circumstances |
| Prepare documents | Not knowing which documents are needed or in what form |
| Navigate the procedure | Not knowing where and how to apply, or in what order |
| Understand terminology | Finding official language unfamiliar |
| Find support | Not knowing whom to ask when confused |

JANSAHAAYAK intends to address this gap between **availability** and **accessibility**.

### 8.2 Why these approaches

| Approach | Why it may help |
|---|---|
| Conversational interface | Citizens can describe needs in their own words rather than searching for scheme names or navigating menus. |
| Voice access | Speaking may be easier than reading for citizens with limited literacy or digital experience, and works on basic phones. |
| Multilingual support | Citizens may understand and express themselves better in their preferred language. |
| Verified, referenced information | Citizens and reviewers can trace guidance back to official sources, which is essential when the subject is government benefits. |
| Honest limits | Some situations need judgment or an official decision that the assistant should not attempt. It says so and directs the citizen to the responsible official channel. |
| Complementing official systems | Official departments and portals remain the authority. JANSAHAAYAK aims to help citizens reach them prepared. |

These are reasons the approach **may** help. Whether it does must be evaluated through testing and feedback, not assumed.

---

## 9. Proposed Solution

JANSAHAAYAK is intended to consist of the following parts:

| Part | Role | Status |
|---|---|---|
| Voice phone assistant | Citizen-facing conversation in Hindi, English or Rajasthani | Confirmed (first release) |
| Centralized admin website | Management of scheme information, sources, verification, assistance records, Case Files and operations | Confirmed (first release) |
| Verified scheme information | Scheme and service information grounded in official sources, collected by the Admin and with AI assistance, and approved by the Admin (DEC-009) | Confirmed principle |
| Service-Readiness Case File | Structured record of a citizen's assistance journey | Confirmed concept; contents Proposed |
| WhatsApp assistant | Citizen-facing conversation with the same AI assistant in writing; also delivers written information and the Case File PDF | Confirmed (first release; DEC-004, DEC-006, DEC-007, DEC-014); integration Requires Validation |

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

The diagram shows intended relationships, not a technical architecture.

**Two separate information domains (DEC-010).** They meet only when the assistant compares a citizen's circumstances with approved scheme information.

| Domain | Content | Workflow |
|---|---|---|
| Scheme information | Information about government schemes, from official sources | Research, AI-assisted collection and extraction, structuring, checks, Admin review and approval, guidance |
| Citizen information | Information that citizens provide by voice or WhatsApp, such as education, location or family income | Understanding the need, finding relevant schemes, eligibility guidance and, where agreed, the Case File |

Citizen information is never part of the scheme data pipeline. How it is stored, for how long and where is decided later.

---

## 10. Long-Term Product Vision

In the long term, JANSAHAAYAK aims to become a comprehensive digital public-service assistance platform connecting citizens with relevant government schemes, services, departments and authorized application systems. Its confirmed citizen assistance model is AI-operated, without human operators now or later (DEC-001, DEC-013). **(Confirmed direction)**

Long-term possibilities include:

- Expansion to additional sectors (healthcare, social welfare, identity and civil documentation).
- Possible geographical expansion beyond Rajasthan (no states or dates committed).
- Additional administrative roles as the platform grows.
- Integration with authorized application systems, **only** where authorized APIs or officially supported workflows exist and access has been legitimately obtained. This is outside the V1 commitment (DEC-011).

Any connection with government departments or systems would depend on future authorization that does not exist today.

**Human assistance is excluded from this long-term vision (DEC-013).** JANSAHAAYAK plans no human support operators, call transfers, human assistance workflows or human-assisted service model at any stage. Version 1.0 had named human assistance as a long-term direction; DEC-001 removed it, and DEC-013 closes the question that was left open (U15). The Admin manages the platform and scheme information and is not a support operator for citizens.

---

## 11. Geographical Scope

### 11.1 Initial geography — Confirmed

**Rajasthan, India.** JANSAHAAYAK will cover:

1. Rajasthan State Government schemes applicable in Rajasthan.
2. Central Government schemes applicable to eligible citizens in Rajasthan.

### 11.2 Applicability principles

A Central Government scheme is **not** assumed to be relevant to every citizen in Rajasthan. For each scheme, JANSAHAAYAK must consider:

| Consideration | Why it matters |
|---|---|
| Geographical applicability | Whether the scheme is available in Rajasthan |
| Eligibility conditions | Whether the individual may qualify |
| State-specific requirements | Some Central schemes are implemented through state portals or processes |
| Scheme availability | Whether the scheme is currently open, suspended or closed |
| Official source information | Whether applicability is supported by an official source |
| Responsible authority | Which department or authority administers it |

### 11.3 Future expansion

Geographical expansion may be considered in the future. No other states, nationwide coverage or launch dates are committed. The first release will not claim operational coverage outside Rajasthan.

---

## 12. Language Scope

### 12.1 Supported languages — Confirmed

| Language | Status |
|---|---|
| Hindi | Confirmed scope |
| English | Confirmed scope |
| Rajasthani | Confirmed scope; varieties to be evaluated |

Multilingual access matters because citizens may understand explanations better, and describe their situations more accurately, in the language they are most comfortable with.

### 12.2 Rajasthani varieties to evaluate — Requires Validation

| Variety | Status |
|---|---|
| Marwari | To be evaluated |
| Mewari | To be evaluated |
| Dhundhari (Jaipuri) | To be evaluated |
| Hadoti | To be evaluated |
| Shekhawati | To be evaluated |

These are evaluation targets. **No variety is claimed to be supported.** Each will be evaluated progressively for:

- Speech recognition.
- Speech generation.
- Regional pronunciation.
- Accent variation.
- Code-switching (for example, mixing Rajasthani, Hindi and English).
- Government terminology.
- Translation accuracy.

Speech-provider compatibility and accuracy must be validated through testing with native speakers. Quality is not assumed to be equal across languages or varieties.

### 12.3 Language principles

The product should aim to support:

- Language selection.
- Language identification, where supported.
- Language switching during a conversation.
- Speech-based communication.
- Understandable explanations of official terms.
- Consistent government information across supported languages.

Language quality must be measured, not assumed.

---

## 13. Product Interfaces and Channels

### 13.1 Citizen interface — Voice phone assistant (Confirmed, first release)

Voice calling is one of the two primary citizen channels (DEC-007). The other is WhatsApp (Section 13.3).

Citizens are intended to be able to call JANSAHAAYAK and explain their requirements through speech. The intended experience (planned, not implemented):

| Step | Intended experience |
|---|---|
| 1 | Citizen calls the service |
| 2 | The assistant welcomes the citizen, says that it is an automated AI assistant and that outside providers may process speech (DEC-012), and gives the notices described in Section 19.2 |
| 3 | The citizen selects or identifies a preferred language |
| 4 | The citizen explains their requirement |
| 5 | The assistant identifies the citizen's intent |
| 6 | The assistant identifies the relevant sector |
| 7 | The assistant discovers relevant schemes |
| 8 | The assistant asks necessary follow-up questions |
| 9 | The assistant explains relevant eligibility conditions |
| 10 | The assistant explains benefits |
| 11 | The assistant explains required documents |
| 12 | The assistant explains application procedures |
| 13 | The assistant names the official source and portal. Links are sent through supported channels |
| 14 | The assistant creates or updates an assistance record and Case File, where appropriate and consented. A voice-only citizen receives an SMS with a secure, time-limited link to the Case File PDF (DEC-015) |
| 15 | If the assistant cannot answer reliably, it says so and directs the citizen to the appropriate official source or channel |
| 16 | The call ends with clear next steps |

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

### 13.2 Admin interface — Centralized admin website (Confirmed, first release)

The admin website is intended to provide an operational interface for managing JANSAHAAYAK. Intended responsibilities:

- Managing government schemes.
- Managing service information.
- Managing government source references.
- Reviewing and verifying scheme information.
- Managing citizen assistance records.
- Managing Service-Readiness Case Files.
- Viewing permitted call details and summaries.
- Monitoring operational information.
- Managing administrative activity.
- Managing authorized user access.

**Initial administrative access (Confirmed):** one **Admin — the project owner**, who manages the operation of JANSAHAAYAK. No additional administrative users are assumed to exist. The Admin does not answer citizen calls, make callbacks or handle citizen queries (DEC-001). "Admin" is the only name used for this person and role (DEC-008).

**Potential future roles (Proposed, not first-release accounts):** these are not actors of the first release, where the Admin carries out all of this work (DEC-002). Adding one would need a new decision.

| Role | Intended responsibility |
|---|---|
| Data Manager | Maintain scheme and source information |
| Scheme Reviewer | Verify scheme information |
| Auditor | Review administrative activity |

Detailed roles and permissions will be defined in later requirements planning.

### 13.3 WhatsApp — primary channel (Confirmed, first release)

WhatsApp is the second primary citizen channel. Citizens hold two-way conversations with the AI assistant there, as they do by phone (DEC-006, DEC-007).

| Item | Status |
|---|---|
| WhatsApp as a primary V1 channel | **Confirmed** (DEC-007) |
| Two-way AI conversations | **Confirmed** (DEC-006, DEC-007). Text messages are the confirmed form. Details are open in FRD OQ-052 |
| Written information listed below | **Confirmed** for the first release (DEC-004) |
| Case File PDF as a document attachment | **Confirmed** for the first release (DEC-014) |
| Other message types from citizens, such as voice notes, images and documents | Not confirmed. Depends on provider and platform validation and on a decision (OQ-052) |
| Application submission by WhatsApp | Not included (DEC-011) |
| Provider or integration method | **Unresolved.** None is selected |
| WhatsApp Business access, business verification, message templates, permissions, document delivery, integration readiness | **Requires Validation** |
| Start order | The phone service may start first (DEC-005). This does not make WhatsApp optional: V1 is complete only with both channels |

Conversations follow the same rules as calls: the AI disclosure, verified information only, guidance and not decisions, and honest limits. Written information that can be sent:

- Assistance summaries.
- Relevant scheme information.
- Official government links.
- Document checklists.
- Application procedure guidance.
- An assistance reference number.
- Follow-up information, with appropriate consent.
- The Case File PDF (DEC-014).

No WhatsApp integration is active.

### 13.4 Phone number and accessibility — Proposed

| Item | Direction | Status |
|---|---|---|
| Preferred number type | Indian toll-free 1800 number, if commercially and technically feasible | Proposed |
| Rationale | Reduce the financial barrier to calling; easier to communicate; a dedicated public-service contact point | Proposed |
| Fallback | An appropriate Indian business or virtual number, with any call charges clearly disclosed | Proposed |
| Number availability, provider requirements, costs, telecommunications obligations, call routing | To be checked before launch | Requires Validation |

No phone number has been obtained or published. Calling will not be described as free until the number and charging arrangement are verified.

---

## 14. First-Release Scope

### 14.1 Summary

| Area | In the first release | Status |
|---|---|---|
| Voice phone assistant, primary channel | Yes | Confirmed |
| Centralized admin website (one Admin) | Yes | Confirmed |
| Education and Scholarships sector | Yes — the only sector | Confirmed |
| Rajasthan State schemes and applicable Central schemes | Yes | Confirmed |
| Hindi, English, Rajasthani | Yes, in scope; quality per language and variety to be validated | Confirmed scope / Requires Validation |
| Service-Readiness Case File | Yes, as a PDF sent by WhatsApp, or by an SMS link for voice-only citizens (DEC-014, DEC-015); contents to be defined | Confirmed concept and delivery; contents Proposed |
| AI-operated citizen assistance | Yes — the AI assistant handles every citizen conversation, by phone and by WhatsApp | Confirmed |
| Human operator, callback, escalation or handoff for citizens | **No** — outside the product, also in the long term (DEC-001, DEC-013) | Confirmed |
| WhatsApp, primary channel | Yes: AI conversations, written information and the Case File PDF (DEC-004, DEC-006, DEC-007, DEC-014) | Confirmed scope / integration Requires Validation |
| Healthcare, social welfare, identity and civil documentation | **No** — later releases | Confirmed |
| Application submission, portal sign-in or status retrieval | **No** — link-only: official links and guidance (DEC-011) | Confirmed boundary |

### 14.2 First-release sector — Education and Scholarships (Confirmed)

Intended assistance areas:

- Government scholarships.
- Student financial assistance.
- Educational support schemes.
- Eligibility information.
- Benefits.
- Required documents.
- Application procedures.
- Applicable Rajasthan State Government schemes.
- Applicable Central Government schemes.

### 14.3 Scheme selection principles — Proposed process

First-release schemes are to be selected through an **official-source-first** process, considering:

1. Relevance to students in Rajasthan.
2. State or Central Government applicability.
3. Availability of official government documentation.
4. Clearly documented eligibility criteria.
5. Clearly documented benefits.
6. Documented application procedures.
7. Required-document information.
8. Current operational status.
9. Ability to verify and maintain the information.

The final scheme catalogue is **not** defined in this document. It must be established through a separate research and verification exercise. Only schemes whose applicability and official information can be established will be included.

### 14.4 Measuring first-release success — Proposed

JANSAHAAYAK should measure the quality and usefulness of assistance, not only the number of calls.

| Category | Suggested measure |
|---|---|
| Information accuracy | Percentage of sampled answers supported by correct official sources |
| Eligibility guidance | Correctness of explanations against verified eligibility criteria |
| Scheme discovery | Percentage of relevant requests where a suitable scheme is identified |
| Assistance completion | Percentage of journeys reaching a recorded outcome |
| Document readiness | Whether citizens understand the required documents |
| Language quality | Speech and response quality by language and variety |
| Call experience | Successful call completion and abandonment |
| Honest limits | Whether unanswerable requests receive a clear statement of limits and the correct official direction |
| Information freshness | Percentage of active schemes verified within the required interval |
| Citizen experience | Satisfaction and usefulness feedback |
| Safety | Incidents of incorrect or unsupported guidance |

No numerical targets are set. Targets will be established after initial baseline testing (**Unresolved**).

---

## 15. Future Sector Expansion

### 15.1 Later-release sectors — Confirmed

| Sector | Purpose (long-term) | Types of assistance citizens may need |
|---|---|---|
| Healthcare | Help citizens understand government health-related schemes and services | Scheme discovery, eligibility, benefits, documents, where to apply or seek service |
| Social welfare | Help families and individuals understand welfare benefits | Scheme discovery, eligibility, documents, application procedures |
| Identity and civil documentation | Help citizens understand procedures for identity and civil documents | Required documents, procedures, official offices and channels |

These sectors are **not** first-release commitments. No release dates are set.

### 15.2 Sector-by-sector expansion

```mermaid
flowchart LR
  R1["First release<br/>Education and Scholarships"] --> L["Later releases<br/>Healthcare · Social welfare ·<br/>Identity and civil documentation<br/>(order and dates not decided)"]
```

| Benefit of expanding one sector at a time | Explanation |
|---|---|
| Focused initial development | Effort concentrates on one well-defined area |
| Better data verification | Fewer schemes can be verified more thoroughly |
| Easier testing | Test sets and expected answers are manageable |
| Better quality control | Errors are easier to detect and correct |
| Reduced initial complexity | Fewer sources, authorities and procedures to handle |
| More manageable expansion | Lessons from one sector inform the next |

---

## 16. Target Users and Stakeholders

### 16.1 Citizens (first release)

| Group | Possible needs |
|---|---|
| Students seeking scholarships | Discovering scholarships, eligibility, documents, deadlines and procedures |
| Families seeking educational assistance | Understanding support available for children's education |
| Citizens facing language barriers | Explanations in Hindi, English or Rajasthani |
| Citizens with limited digital literacy | Access by phone without navigating websites, or by WhatsApp if they already use it |
| Citizens needing help with government procedures | Step-by-step guidance and directions to official channels |

Citizens seeking healthcare, social welfare or identity and civil documentation assistance are part of the long-term audience, served in later releases.

### 16.2 Project and operational stakeholders

| Stakeholder | Role | Status |
|---|---|---|
| Project owner | Owns and builds the project; Admin, responsible for administration and system and data management only | Confirmed |
| Administrative users | Operate the admin website — initially only the project owner | Confirmed (one user) |
| Government information managers and reviewers | Maintain and verify scheme information, where applicable | Performed by the project owner as Admin (Confirmed, DEC-002); not separate actors. Dedicated roles are only a later possibility (Proposed) |
| Government departments and official service providers | External stakeholders whose information and channels JANSAHAAYAK refers to | External; **no participation or agreement assumed** |
| Third-party service providers (telephony, WhatsApp, SMS, AI and speech) | Provide services JANSAHAAYAK may depend on | None selected; chosen in later architecture stages |

Detailed personas, responsibilities and permissions will be defined in separate planning work.

---

## 17. Citizen Assistance Model

This section replaces the earlier Human Assistance Model. Section numbers are kept so that references remain valid.

### 17.1 AI-operated service — Confirmed

JANSAHAAYAK is an AI-operated citizen assistance helpline. Citizens call the JANSAHAAYAK number and speak with the AI assistant, or hold a conversation with it on WhatsApp (DEC-007). The assistant handles the conversation within its supported capabilities, under the same rules on both channels.

> **DEC-001:** No human operator or human handoff is included in JANSAHAAYAK's citizen assistance workflow. Citizen queries are handled directly by the AI voice assistant. The Super Admin is responsible only for administration and system/data management.

> **DEC-002:** JANSAHAAYAK has exactly two human actors: the Citizen and the Admin (the Super Admin). The Admin researches, collects, reviews, verifies and approves scheme information; researcher and reviewer are not separate actors. The Admin does not answer or join citizen calls. The AI assistant is an internal system capability and not an actor.

> **DEC-006:** Citizens can also hold an AI conversation with JANSAHAAYAK by WhatsApp text message in V1. The same rules apply as on the phone: verified information only, guidance and not decisions, honest limits and no human operator. The phone helpline remains the primary channel. This does not include voice notes, file uploads or application submission, and does not settle the details in OQ-052.

> **DEC-007:** JANSAHAAYAK V1 has two primary citizen channels: voice calling and WhatsApp. Both are confirmed V1 features, and WhatsApp carries two-way conversations with the AI assistant. The exact WhatsApp capabilities, such as message types, still need provider and platform validation.

> **DEC-012:** Citizens are told that they are interacting with an automated AI assistant and not a human, that their speech may be processed by external technology providers, and that their information may be processed to provide the assistance they ask for. This applies to calls and, where relevant, to WhatsApp conversations. The wording, consent mechanism and provider details are decided later. Disclosure alone does not settle privacy or consent duties.

> **DEC-013:** Human assistance is excluded from the long-term product vision: no human support operators, call transfers, human assistance workflows or future human-assisted service. The Admin manages the platform and scheme information and is not a citizen support operator.

DEC-007 replaces the sentence in DEC-006 that calls the phone helpline the primary channel. All decisions are listed in Section 26.2.

| Role | Responsibility |
|---|---|
| Citizen (human actor) | Calls or writes on WhatsApp, explains the need and decides what to do with the guidance |
| AI assistant (system capability, not an actor) | All citizen conversations: questions, guidance, clarification and honest limits |
| Admin (human actor; project owner) | Scheme research, scheme catalogue, official sources, review and approval of scheme information, data pipeline monitoring, administrative configuration and system operations |

### 17.2 When the assistant cannot answer reliably — Confirmed

This applies when:

- The request remains unclear.
- Information is incomplete or not verified.
- Official sources conflict.
- No answer is supported by verified information.
- The matter requires judgment or an official decision.

In these situations the assistant:

- States its limits honestly and does not guess.
- May ask the citizen to clarify the question.
- May explain that verified information is unavailable.
- May direct the citizen to the appropriate official government source or channel.
- Does not promise a human callback and does not transfer the conversation to a person.

If a citizen asks to speak to a person, the assistant explains that JANSAHAAYAK has no human operator, offers to continue, and names the official channel where one is recorded.

### 17.3 Callback-based model — Withdrawn

The callback model proposed in version 1.0 is withdrawn by DEC-001. No callback, escalation to a person or call transfer is part of JANSAHAAYAK.

### 17.4 Limitations

JANSAHAAYAK does **not** promise:

- 24/7 availability.
- An answer to every question.
- Human support of any kind.
- Availability of government officers.
- External helpline partnerships.

The availability of the AI voice service, and any service hours, are to be established before a public pilot (**Unresolved**).

---

## 18. Service-Readiness Case File

### 18.1 Concept — Confirmed

The **Service-Readiness Case File** is a named JANSAHAAYAK product concept. It is a structured record of a citizen's assistance journey and of their readiness for a relevant government scheme or service.

### 18.2 Potential contents — Proposed

The following are conceptual contents, not a finalized structure:

| Potential content | Purpose |
|---|---|
| Citizen's stated requirement | What the citizen asked for |
| Relevant scheme or service | What was identified |
| Eligibility information discussed | What conditions were explained |
| Conditions appearing satisfied | Based on what the citizen said, as guidance only |
| Missing eligibility information | What is still unknown |
| Required documents | What the citizen should prepare |
| Application guidance | Where and how to apply officially |
| Official source references | Which sources the guidance relied on |
| Pending actions | What the citizen still needs to do |
| Assistance outcome | How the interaction ended |

Exact fields, lifecycle and access permissions will be specified in later requirements planning.

### 18.3 Delivery to the citizen — Confirmed

The Case File is generated as a PDF in V1. How it is delivered depends on the channel the citizen uses:

| Citizen | Delivery | Status |
|---|---|---|
| Uses WhatsApp | The PDF as a WhatsApp document attachment (DEC-014) | Confirmed; provider capability Requires Validation |
| Uses voice calling and not WhatsApp | An SMS with a secure, time-limited link to the PDF (DEC-015) | Confirmed; SMS provider not selected |

Workflow:

1. Create or update the Case File, with consent.
2. Generate a unique reference number, if approved.
3. Explain the assistance outcome.
4. Say what the Case File contains and how it will be delivered, and obtain the citizen's agreement.
5. Generate the PDF and deliver it.
6. Report delivery only when the delivery status confirms it.

Still open: the link design, access check, validity period and failure handling (OQ-054); the SMS provider (OQ-053); and citizens who use both channels or cannot open a link (OQ-055). Guidance given by voice stays available to a citizen who cannot open the PDF.

### 18.4 What the Case File is and is not

| The Case File IS | The Case File is NOT |
|---|---|
| A JANSAHAAYAK assistance record | An official government case record |
| A structured summary of the assistance journey | An eligibility certificate |
| A way to communicate preparedness and next steps | A government approval, or proof of a scholarship or benefit |
| | An official government application, or confirmation that one was accepted |
| | A government-issued document |

---

## 19. Citizen Records and Privacy Principles

JANSAHAAYAK intends to maintain citizen assistance records, subject to appropriate consent and privacy safeguards (**Confirmed**). Records support continuity of assistance, agreed written follow-up, operational monitoring and service improvement.

### 19.1 Privacy principles

1. Collect only the information necessary for the assistance purpose.
2. Obtain appropriate consent.
3. Explain the purpose of collection.
4. Protect personally identifiable information.
5. Restrict access to authorized users.
6. Apply retention and deletion policies.
7. Avoid unnecessary exposure of citizen information in administrative interfaces.
8. Maintain appropriate records of administrative activity.

These principles express intent. They are not a claim of legal compliance.

### 19.2 Disclosure and consent — Disclosure Confirmed; consent approach Proposed

**Disclosure (Confirmed, DEC-012).** At the start of a call or WhatsApp conversation, citizens are told that they are interacting with an automated AI assistant and not a human, that external technology providers may process their speech, and that their information may be processed to provide the help they ask for. Disclosure does not replace consent.

**Consent (Proposed).** Explicit consent, supported by a clear notice by voice or, on WhatsApp, in writing. Before collecting and retaining relevant information, the citizen should be told:

- What information is collected.
- Why it is collected.
- How it will be used.
- Whether follow-up communication will occur.
- Whether a summary will be sent.
- How the citizen can seek clarification about their information.

The consent outcome and relevant evidence should be recorded where appropriate. Final consent wording and mechanism are **Unresolved** and require legal review. Where feasible, a citizen who declines optional record retention should still be able to receive basic information.

### 19.3 Caller recognition — Proposed

Optional recognition across calls:

1. Ask whether the citizen wants to continue an earlier assistance journey.
2. Locate a relevant record using an appropriate reference.
3. Verify the citizen before revealing any personal information.
4. Obtain permission before linking the new interaction to an earlier record.

A phone number may help locate an earlier record, but **caller ID alone is not treated as verified identity**. Account creation is not mandatory for basic assistance. The exact verification procedure is **Unresolved**.

### 19.4 Retention

| Record category | Direction | Status |
|---|---|---|
| Full call audio | No routine retention | Confirmed intention |
| Call details and summaries | Retained; 12 months suggested as a starting point | Retention intended (Confirmed); 12-month period Proposed |
| Citizen assistance records | Only as long as necessary for their stated purpose | Proposed |
| Consent and administrative audit records | Separate retention rules to be defined | Unresolved |

All retention periods remain subject to privacy and legal review.

### 19.5 Legal, privacy and governance review — Requires Validation

JANSAHAAYAK must undergo appropriate legal and privacy review **before handling real citizens' personal information in a public pilot**. This section lists areas to review; it is not legal advice, and no compliance is claimed.

| Area | Why it may apply | What needs review | Legal interpretation needed? |
|---|---|---|---|
| Digital Personal Data Protection Act, 2023 | JANSAHAAYAK intends to process citizens' personal data | Applicability, obligations of the person determining purposes of processing, notice and consent, rights of individuals | Yes |
| Rules and commencement provisions under that Act | Obligations may depend on rules and when provisions take effect | Which provisions are in force and what the rules require | Yes |
| Information technology and cybersecurity obligations | The platform handles data electronically | Reasonable security practices, incident reporting expectations | Yes |
| Telecommunications requirements | The service uses a phone number and calls | Number allocation, provider obligations, any rules on calling and messaging | Yes |
| Consent and transparency obligations | Records and follow-ups depend on consent | Wording, recording of consent, withdrawal | Yes |
| Data retention and deletion | Records are intended to be kept for a period | Lawful retention periods, deletion process | Yes |
| Third-party AI provider terms | Citizen speech or text may be processed by AI providers | Data use, storage location, retention, training use | Yes |
| Telephony provider terms | Calls pass through a telephony provider | Recording defaults, data handling, location | Yes |
| WhatsApp messaging and privacy requirements | Citizens describe their situation by WhatsApp, and messages and the Case File PDF are sent by it | Business policies, opt-in, templates, document delivery, data handling | Yes |
| SMS and Case File links | An SMS link leads to a document with personal information | Messaging rules, link security, access by other people who use the phone | Yes |
| Accessibility obligations | The service is intended for diverse citizens | Applicable accessibility expectations for a voice and web service | Yes |
| Data security and incident handling | Personal data must be protected | Security controls, breach response | Yes |

---

## 20. Government Information Trust and Accuracy

JANSAHAAYAK must be designed around trustworthy government information. **(Confirmed principle)**

### 20.1 Principles

- Use identifiable and reliable official government sources.
- Maintain references to source information.
- Record publication and update dates where available.
- Record verification status.
- Distinguish verified from unverified information.
- Communicate uncertainty.
- Handle conflicting official information transparently.
- Avoid presenting outdated information as current.
- Distinguish government facts from AI-generated explanations.
- Never represent AI guidance as an official government decision.
- Never represent eligibility guidance as guaranteed eligibility or approval.
- Do not submit applications. In V1, give official links and guidance only (DEC-011).
- Direct citizens to the appropriate official channels when required.
- When the assistant cannot answer reliably, say so and do not guess.

### 20.2 Source hierarchy — Proposed

1. Latest official government notification or order.
2. Relevant department's official website.
3. Official government scheme portal.
4. Other official government publications.

This hierarchy guides review. It does not replace examining the authority and applicability of each specific source.

**Collection (Confirmed, DEC-009).** The Admin collects scheme information by research, and AI assistance may help to find, collect, extract and organise it. Possible sources are Central and Rajasthan Government websites, department websites, notifications, circulars and official documents. The exact sources, access methods and automated-collection permissions are not decided. No public API, government database access or permission for automated access is assumed. Nothing becomes citizen-facing information without Admin review and approval, which is mandatory (DEC-016). Approval and publication are two separate Admin steps (DEC-020). A scheme may be published with some details unconfirmed only under controlled conditions (DEC-018). A single Admin approves without a second approver, protected by compensating safeguards (DEC-019).

### 20.3 Conflicting sources — Proposed procedure

1. Identify the conflict.
2. Record the affected information.
3. Preserve references to all conflicting sources.
4. Mark the information as requiring review.
5. Do not silently choose an answer.
6. Refer the conflict to the Admin for verification where necessary.
7. Update the information once the conflict is resolved.

### 20.4 Reverification — Proposed

| Trigger | Action |
|---|---|
| Every 30 days for active scheme information | Scheduled review (Proposed operational target) |
| A new government notification is identified | Immediate review |
| An application deadline changes | Immediate review |
| Scheme benefits change | Immediate review |
| Eligibility conditions change | Immediate review |
| A scheme is suspended, withdrawn or closed | Immediate review |

The 30-day interval is a target, not a guarantee that information is always current.

### 20.5 Government authority

JANSAHAAYAK is not a government department and does not claim government endorsement, partnership or authorization. It complements official departments and portals and directs citizens to them.

---

## 21. Product Differentiation

The comparison below describes **intended** differentiation. It is not based on comparative market research, and no characteristic is claimed to be unique or proven.

| Compared with | What it typically offers | How JANSAHAAYAK intends to differ |
|---|---|---|
| Traditional government helplines | Human or menu-based support, often for a specific department or scheme | Conversational, multi-scheme guidance organised around the citizen's situation, with a structured Case File. Operated by an AI assistant without human operators |
| Government websites and portals | Authoritative information and application systems | A spoken, multilingual entry point that helps citizens reach those portals prepared; it does not replace them |
| Scheme discovery platforms | Searchable listings, often web-based and text-driven | Voice-first conversation, follow-up questions and eligibility explanation instead of filters and search |
| General-purpose AI chatbots | Broad conversational answers, not necessarily tied to verified government sources | Answers limited to verified official sources, with references, uncertainty and clear boundaries |
| Other digital assistance services | Varies (for example assisted service centres or volunteer help) | AI-operated self-service by phone and WhatsApp; complementary rather than competing |

### 21.1 Intended characteristics

| Characteristic | Intended contribution |
|---|---|
| Voice-first access | Fully usable by phone without reading or navigating websites |
| Hindi, English and Rajasthani | Communication in the citizen's preferred language (quality to be validated) |
| Conversational scheme discovery | Citizens describe needs instead of searching for scheme names |
| Personalized informational guidance | Guidance tailored to the citizen's stated situation |
| Eligibility explanation | Plain-language explanation of documented criteria, never a guarantee |
| Document and application guidance | Clear preparation and next steps |
| WhatsApp as a primary channel | Two-way AI conversations, written information and the Case File PDF (DEC-004, DEC-006, DEC-007, DEC-014; integration Requires Validation) |
| Service-Readiness Case Files | A structured record of the journey and readiness |
| Centralized administrative management | One place to maintain sources, verification and records |
| Honest limits | A clear statement when the assistant cannot answer, with the official source or channel |
| Grounding in official sources | Traceable, verifiable information |

---

## 22. Core Value Proposition

### 22.1 For citizens

> Call JANSAHAAYAK or write to it on WhatsApp, explain your situation in Hindi, English or Rajasthani, and learn which education and scholarship schemes may be relevant to you, what their documented eligibility conditions are, which documents to prepare and where to apply officially — with references to official sources and an honest answer when the assistant cannot help. (With consent: a Case File as a PDF, by WhatsApp or through an SMS link.)

### 22.2 For the project owner and future administrators

> One admin website to maintain verified scheme information and sources, track verification and freshness, and manage assistance records and Case Files — so that the guidance citizens receive stays traceable and reviewable.

### 22.3 For official channels (external stakeholders)

> Citizens directed to official portals and offices with a clearer understanding of the scheme, its conditions and required documents. This is an intended benefit only; no relationship with any department exists or is assumed.

### 22.4 Long-term impact statement

> Over time, JANSAHAAYAK aims to reduce the effort citizens spend finding and understanding government services, so that more eligible citizens reach the correct official channel better prepared. Whether it achieves this must be measured, not assumed.

---

## 23. Product Principles

| Principle | Meaning |
|---|---|
| Citizen first | Design around the citizen's situation and language, not around departments |
| Official sources first | Guidance comes from identifiable official sources and keeps references |
| Honest about uncertainty | Say when information is missing, unverified, conflicting or outside scope |
| Guidance, not decisions | Never present guidance as approval, entitlement or an official decision |
| Complement, never replace | Direct citizens to official channels; never impersonate government |
| Links, not submission | In V1, citizens apply themselves on official portals. JANSAHAAYAK gives links and guidance (DEC-011) |
| Privacy by default | Collect minimally, ask for consent, retain only as needed |
| No false promise of human help | Never promise or imply human help. None exists or is planned (DEC-013) |
| Accessible by design | Voice, simple language and multilingual support |
| Focused, verified growth | Expand sector by sector only after information can be verified and tested |
| Measure, don't assume | Judge success by accuracy and usefulness, not call volume |

---

## 24. Product Boundaries

| JANSAHAAYAK IS | JANSAHAAYAK IS NOT |
|---|---|
| A public-service assistance platform | A government department |
| A conversational scheme and service discovery system | A government approval authority |
| A source-grounded informational guidance platform | A replacement for official portals |
| A structured citizen assistance record system | A guarantee of scheme eligibility |
| An AI-operated citizen assistance helpline | A guarantee of application acceptance |
| An individual public-service technology project | An unauthorized government application submission system |
| | A human-staffed helpline or callback service |
| | A substitute for official legal, medical or government decisions |
| | A government-operated, government-authorized or government-endorsed service |

In V1, application channels are link-only (DEC-011). JANSAHAAYAK has no authorized access to any application system, and citizens apply on the official portal themselves.

---

## 25. Assumptions and Constraints

### 25.1 Assumptions

| # | Assumption | Status |
|---|---|---|
| A1 | Official information for a useful set of education and scholarship schemes applicable in Rajasthan can be found and verified | Assumption — Requires Validation |
| A2 | Speech services can handle Hindi and English phone conversations at a usable quality | Assumption — Requires Validation |
| A3 | Some Rajasthani varieties can be supported to a usable degree | Assumption — Requires Validation with native speakers |
| A4 | Withdrawn: the assumption about callback capacity no longer applies (DEC-001) | Withdrawn |
| A5 | A suitable Indian phone number can be obtained | Assumption — Requires Validation |
| A6 | WhatsApp Business messaging can be obtained for conversations and supporting features | Assumption — Requires Validation |
| A7 | Citizens will be willing to give consent for record retention and summaries | Assumption — Requires Validation |

### 25.2 Constraints

| # | Constraint |
|---|---|
| C1 | Individual project: limited time, budget and administrative capacity |
| C2 | No government partnership, authorization or API access |
| C3 | First release limited to Rajasthan and to Education and Scholarships |
| C4 | Dependence on third-party providers for telephony, AI, speech, WhatsApp and SMS; none is selected |
| C5 | Legal and privacy review required before handling real citizens' personal data in a public pilot |
| C6 | Government information changes and must be reverified |

### 25.3 Glossary

| Term | Meaning in this document |
|---|---|
| Assistance record | A JANSAHAAYAK record of an interaction and its outcome, kept with consent |
| Eligibility guidance | An explanation of documented eligibility conditions against what the citizen said; never a decision or guarantee |
| Official channel | A government portal, office, helpline or authority responsible for a scheme |
| Service-Readiness Case File | A JANSAHAAYAK record summarising a citizen's assistance journey and readiness; not a government document |
| Admin | The single administrative user, the project owner. Responsible for administration and system and data management, not for citizen calls or queries. Earlier versions also said "Super Admin" (DEC-008) |
| Citizen information | Information that a citizen provides by voice or WhatsApp; separate from scheme information (DEC-010) |
| Scheme information | Information about government schemes from official sources |
| Verified information | Scheme information checked against an identified official source, with its verification status recorded |

---

## 26. Unresolved Decisions

| # | Decision | Label |
|---|---|---|
| U1 | Final speech-provider compatibility and accuracy for each Rajasthani variety | Requires Validation |
| U2 | WhatsApp Business provider or integration method, access and exact capabilities. The channel itself is confirmed (DEC-007) | Requires Validation |
| U3 | Final first-release scheme catalogue | Unresolved |
| U4 | Closed by DEC-001: human-support hours and callback capacity no longer apply | Withdrawn |
| U5 | Final disclosure and consent wording, and a legally appropriate consent mechanism | Unresolved / Requires Validation |
| U6 | Final retention periods for each record category | Unresolved / Requires Validation |
| U7 | Exact caller verification and recognition procedure | Unresolved |
| U8 | Detailed administrative roles and permission structure for future expansion | Unresolved |
| U9 | Final phone-number provider, number type and caller charges | Unresolved / Requires Validation |
| U10 | Decided by DEC-014 and DEC-015: Case File as a PDF by WhatsApp, or by an SMS link for voice-only citizens | Confirmed |
| U11 | Source conflict-resolution procedure and reverification policy | Unresolved |
| U12 | Numerical success targets and baseline measurement methodology | Unresolved |
| U13 | Legal and privacy review, including applicable Indian data protection and telecommunications obligations | Requires Validation |
| U14 | Secure recovery of the Admin's access, as there is only one administrative account | Unresolved |
| U15 | Decided by DEC-013: human assistance is excluded from the long-term vision | Confirmed |
| U16 | Providers for AI, speech-to-text, text-to-speech and SMS | Unresolved |
| U17 | Design of the Case File link: access check, validity period and failure handling | Unresolved |
| U18 | Official sources that may be used, and where automated access is permitted | Unresolved |
| U19 | Where citizen information may be stored and processed | Unresolved |

### 26.1 Proposed decisions awaiting approval

| # | Proposal | Section |
|---|---|---|
| P1 | Withdrawn by DEC-001: callback model | 17.3 |
| P2 | Withdrawn by DEC-001: callback capacity | 17.4 |
| P3 | Decided by DEC-003 and DEC-004: WhatsApp and all its supporting features belong to the first release | 13.3 |
| P4 | Optional caller recognition across interactions | 19.3 |
| P5 | Provisional 12-month retention for call details and summaries | 19.4 |
| P6 | 30-day reverification interval for active schemes | 20.4 |
| P7 | Indian toll-free 1800 number as the preferred option | 13.4 |
| P8 | Decided by DEC-014 and DEC-015: Case File delivery | 18.3 |
| P9 | Future administrative roles beyond the one Admin | 13.2 |

### 26.2 Decision record

| ID | Decision | Status | Decided by | Date | Replaces |
|---|---|---|---|---|---|
| DEC-001 | No human operator or human handoff is included in JANSAHAAYAK's citizen assistance workflow. Citizen queries are handled directly by the AI voice assistant. The Super Admin is responsible only for administration and system/data management. | Confirmed | Project Owner | 16 December 2026 | Version 1.0: Section 17 (provider and callback model), U4, P1, P2 and A4 |
| DEC-002 | JANSAHAAYAK has exactly two human actors: the Citizen and the Admin (the Super Admin). The Admin researches, collects, reviews, verifies and approves scheme information; researcher and reviewer are not separate actors. The Admin does not answer or join citizen calls. The AI assistant is an internal system capability and not an actor. | Confirmed | Project Owner | 16 December 2026 | Nothing; it states the actor model that follows from DEC-001 |
| DEC-003 | WhatsApp is part of V1 as a supporting channel for written information. The phone helpline remains the primary channel, and there is no conversational WhatsApp assistant. This does not decide which supporting features are included or that provider access is available. | Superseded in part: WhatsApp in V1 stays confirmed. The exclusion of a conversational assistant is replaced by DEC-006, and the ranking of the channels by DEC-007 | Project Owner | 16 December 2026 | The Proposed status of WhatsApp in the first release (13.3, 14.1) |
| DEC-004 | All supporting WhatsApp features listed in Vision Section 13.3 belong to V1: assistance summaries, scheme information, official links, document checklists, application procedure guidance, the assistance reference number, and follow-up information with consent. Consent, message limits and failure handling apply to each. Delivery still depends on provider access and on the open consent, retention and Case File decisions. | Confirmed | Project Owner | 16 December 2026 | P3 |
| DEC-005 | The phone service may start before WhatsApp is ready. WhatsApp stays part of V1 and is added once provider access is validated. This does not set a launch date or remove any other condition for launch. | Confirmed; reaffirmed on 17 December 2026 after DEC-007 | Project Owner | 16 December 2026 | — |
| DEC-006 | Citizens can also hold an AI conversation with JANSAHAAYAK by WhatsApp text message in V1. The same rules apply as on the phone: verified information only, guidance and not decisions, honest limits and no human operator. The phone helpline remains the primary channel. This does not include voice notes, file uploads or application submission, and does not settle the details in OQ-052. | Confirmed; the sentence on the primary channel is replaced by DEC-007 | Project Owner | 17 December 2026 | The part of DEC-003 that excluded a conversational WhatsApp assistant |
| DEC-007 | JANSAHAAYAK V1 has two primary citizen channels: voice calling and WhatsApp. Both are confirmed V1 features, and WhatsApp carries two-way conversations with the AI assistant. The exact WhatsApp capabilities, such as message types, still need provider and platform validation. | Confirmed | Project Owner | 17 December 2026 | The ranking of the phone as the only primary channel, and of WhatsApp as a supporting channel, in DEC-003 and DEC-006 |
| DEC-008 | The one administrative person and role is called "Admin" in all documents. "Super Admin" was another name for the same person and is no longer used. | Confirmed | Project Owner | 17 December 2026 | The use of both names after DEC-002 |
| DEC-009 | Scheme information is collected in two ways: by the Admin and with AI assistance. AI may help to discover, collect, extract and organise information from official sources. Nothing collected this way is approved automatically; Admin review and approval still apply. The official sources, the permitted access methods and the collection permissions are not decided. | Confirmed | Project Owner | 17 December 2026 | The open question whether collection is done by the Admin, automatically or both |
| DEC-010 | Citizen information and scheme information are separate domains with separate workflows. Information that citizens provide is never part of the scheme data pipeline. Storage, retention, encryption, access control and data location are decided later. | Confirmed | Project Owner | 17 December 2026 | Nothing; it states a boundary that was only implied |
| DEC-011 | In V1 application channels are link-only. JANSAHAAYAK explains eligibility, documents and steps and gives links to official portals, where citizens apply themselves. It does not submit applications, sign in to portals for citizens or retrieve an application status. Any later integration is outside the V1 commitment. | Confirmed | Project Owner | 17 December 2026 | The V1 wording that allowed submission through authorized APIs or officially supported workflows |
| DEC-012 | Citizens are told that they are interacting with an automated AI assistant and not a human, that their speech may be processed by external technology providers, and that their information may be processed to provide the assistance they ask for. This applies to calls and, where relevant, to WhatsApp conversations. The wording, consent mechanism and provider details are decided later. Disclosure alone does not settle privacy or consent duties. | Confirmed | Project Owner | 17 December 2026 | The open question whether citizens are told this |
| DEC-013 | Human assistance is excluded from the long-term product vision: no human support operators, call transfers, human assistance workflows or future human-assisted service. The Admin manages the platform and scheme information and is not a citizen support operator. | Confirmed | Project Owner | 17 December 2026 | The open question U15 |
| DEC-014 | For citizens who use WhatsApp, the Case File is generated as a PDF and sent as a WhatsApp document attachment, subject to the provider's capabilities and platform rules. A link alone does not replace the attachment. | Confirmed | Project Owner | 17 December 2026 | For WhatsApp: U10 and P8 |
| DEC-015 | For citizens who use voice calling and not WhatsApp, the Case File is generated as a PDF, and an SMS with a secure, time-limited link to it is sent. The SMS provider, link design, access check, expiry and failure handling are decided later. Delivery is never claimed unless the delivery status confirms it. | Confirmed | Project Owner | 17 December 2026 | For voice-only citizens: U10 and P8 |
| DEC-016 | Admin approval is mandatory before any scheme information is published. Only a draft approved by the Admin may be published, approval is refused while a required condition is not met, and only a scheme released by the Admin is available to the assistant. Whether a scheme may be published with some details unconfirmed (OQ-032), and whether approval and release are one action or two (OQ-051), stay open. | Confirmed | Project Owner | 17 December 2026 | The Proposed status of the approval controls in the FRD |
| DEC-017 | Citizens receive only the current approved version of scheme information (FR-PIPE-050), and no automated function, including an AI-based one, may verify, approve, publish or restore scheme information (FR-PIPE-052). Both are Must Have for V1. | Confirmed | Project Owner | 17 December 2026 | The Proposed status of FR-PIPE-050 and FR-PIPE-052 in the FRD |
| DEC-018 | Controlled partial publication is permitted in V1. A scheme may be published with some details unconfirmed only if: (1) the source is identifiable and traceable; (2) the Admin has manually reviewed and verified all information presented as confirmed; (3) essential scheme information is verified; (4) unverified eligibility-critical information is not presented as confirmed; (5) missing, unavailable or unconfirmed details are clearly identified; (6) no definitive eligibility claim is made from unverified information; (7) scheme version and source provenance are kept; (8) the Admin explicitly approves and publishes. AI may identify missing information and flag inconsistencies, but cannot verify or authorize publication. Detailed validation rules may be elaborated in the requirements. | Confirmed | Project Owner | 19 December 2026 | Resolves OQ-032 at product-decision level |
| DEC-019 | A second human approver is not mandatory in V1. The single Admin researches, collects, reviews, verifies, approves and publishes. V1 includes compensating safeguards instead: immutable audit records, scheme version history, before-and-after comparisons, a review checklist, a publication preview, explicit confirmation before publication, traceability of Admin actions and controlled restoration of earlier versions by the Admin. Automated validation may flag errors or inconsistencies but must not verify, approve, publish or restore scheme information. Further safeguards remain subject to the detailed security and requirements design. | Confirmed | Project Owner | 19 December 2026 | Resolves OQ-033 for V1 |
| DEC-020 | Approval and publication are two separate Admin-controlled steps in V1. Step 1: the Admin reviews and approves a specific scheme version. Step 2: the Admin explicitly publishes that approved version, which makes it the current citizen-facing version. The same Admin may do both, but approval never triggers publication automatically. An approved but unpublished version does not replace the current published version. The assistant uses only the current approved and published version (FR-PIPE-050). | Confirmed | Project Owner | 19 December 2026 | Resolves OQ-051 for V1 |

### 26.3 Where the project owner's decisions of 17 December 2026 are recorded

The project owner's instructions used their own numbers. The numbers DEC-001 to DEC-006 were already taken here, so each instruction has the record below.

| Instruction | Topic | Recorded as |
|---|---|---|
| DEC-01, DEC-02 | Two primary channels; conversational WhatsApp | DEC-007, together with DEC-006 |
| DEC-03 | Exactly two human actors | DEC-002 (unchanged) |
| DEC-04 | Admin and Super Admin are the same person | DEC-008 |
| DEC-05 | Vision, FRD, NFR and User Journeys are not approved | Status line of each document |
| DEC-06, DEC-07 | Collection by the Admin and with AI assistance; sources not final | DEC-009, U18 |
| DEC-08 | No provider selected | U2, U9, U16 |
| DEC-09 | Citizen and scheme information are separate | DEC-010 |
| DEC-10 | Link-only applications in V1 | DEC-011 |
| DEC-11 | Disclosure to citizens | DEC-012 |
| DEC-12 | No human assistance in the long-term vision | DEC-013 |
| DEC-13 | Case File by WhatsApp | DEC-014 |
| DEC-14 | Case File by SMS link | DEC-015 |
| DEC-15 | What the Case File is not | Section 18.4 |

---

## 27. Approval and Change History

### 27.1 Approval

| Item | Value |
|---|---|
| Approval status | APPROVED (Version 1.10) |
| Approver | Project Owner |
| Approval date | 19 December 2026 |

### 27.2 Change history

| Version | Date | Description | Author |
|---|---|---|---|
| 1.0 – Draft | 14 December 2026 | Initial Project Vision draft | Project Owner / Individual Project |
| 1.1 – Draft | 16 December 2026 | Recorded DEC-001. JANSAHAAYAK is described as an AI-operated service; human assistance, callbacks, escalation and the future Support Agent role removed; Section 17 rewritten; U4, P1, P2 and A4 withdrawn. Super Admin role kept | Project Owner / Individual Project |
| 1.2 – Draft | 16 December 2026 | Recorded DEC-002 (exactly two human actors). Made the removal of human assistance from the long-term direction visible and raised it as U15. Added U14 on recovery of the Super Admin's access. Future roles marked as not being first-release actors. No scope change | Project Owner / Individual Project |
| 1.3 – Draft | 16 December 2026 | Recorded DEC-003: WhatsApp confirmed as a first-release supporting channel. Features and integration keep their status | Project Owner / Individual Project |
| 1.4 – Draft | 16 December 2026 | Recorded DEC-004: all supporting WhatsApp features belong to the first release. Integration still requires validation. Delivery of the Case File itself (P8) stays Proposed | Project Owner / Individual Project |
| 1.5 – Draft | 16 December 2026 | Recorded DEC-005: the phone service may start before WhatsApp is ready | Project Owner / Individual Project |
| 1.6 – Draft | 17 December 2026 | Recorded DEC-006: AI conversations by WhatsApp text message belong to the first release. Replaces one part of DEC-003; the phone helpline stays the primary channel | Project Owner / Individual Project |
| 1.7 – Draft | 17 December 2026 | Recorded DEC-007 to DEC-015: two primary channels, the name Admin, AI-assisted collection, separate information domains, link-only applications, disclosure to citizens, no human assistance in the long term, and Case File delivery. Sections 2, 9, 10, 13, 14, 17 to 20 and 26 updated; U10, U15 and P8 decided; U16 to U19 and Section 26.3 added. DEC-005 reaffirmed: the phone service may start first | Project Owner / Individual Project |
| 1.8 – Draft | 17 December 2026 | Recorded DEC-016: Admin approval is mandatory before scheme information is published. Section 20.2 updated | Project Owner / Individual Project |
| 1.9 – Draft | 17 December 2026 | Recorded DEC-017: Only approved scheme information reaches the assistant, and no automated function can approve or publish it | Project Owner / Individual Project |
| 1.10 – Draft | 19 December 2026 | Recorded DEC-018 to DEC-020: controlled partial publication, compensating safeguards for the single Admin, approval and publication as two steps. Section 20.2 updated. The Section 9 diagram now says "approved and published scheme information" (DEC-018, DEC-020), as in docs/OVERALL_WORKFLOW.md | Project Owner / Individual Project |
| 1.10 – Approved | 19 December 2026 | Version 1.10 approved by the project owner. Status and approval records updated. No requirement, priority, decision, diagram or ID changed | Project Owner / Individual Project |
