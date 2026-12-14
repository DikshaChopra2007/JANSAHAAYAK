# EDU-CENT-019 — Scheme of Free Coaching for SCs, OBCs and beneficiaries of PM CARES Children Scheme

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-019` | — | — |
| Official Name (English) | Scheme of Free Coaching for SCs, OBCs and beneficiaries of PM CARES Children Scheme | SOURCED | SRC-0033 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | Free Coaching (SC/OBC/PM CARES) | — | — |
| Other Known Names | Dr. Ambedkar Centre of Excellence (DACE) coaching; earlier 'Coaching and Allied Assistance for Weaker Sections' | SOURCED | SRC-0033 |
| Category | Scheme | SOURCED | SRC-0033 |
| Sub-type | Coaching assistance | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector | PARTIAL | SRC-0033 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | From 2024-25 | SOURCED | SRC-0033 |
| Current Status | Active | SOURCED | SRC-0001 |
| Status Detail | Listed on NSP among Central schemes for AY 2026-27 (as seen on 2026-12-13); scheme-specific dates not captured | SOURCED | SRC-0001 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Coaching support for SC/OBC youth; Rajasthan also runs its own Anuprati coaching scheme | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Social Justice & Empowerment (Department of Social Justice & Empowerment) | SOURCED | SRC-0033 |
| Implementing Agency | Dr. Ambedkar Foundation (DAF) through empanelled Central Universities (Dr. Ambedkar Centres of Excellence) | SOURCED | SRC-0033 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `NOT APPLICABLE` | — | Central scheme; no Rajasthan department role found |
| Field-level Authority | Empanelled Central University | SOURCED | SRC-0033 |
| Approving / Sanctioning Authority | Dr. Ambedkar Foundation | SOURCED | SRC-0033 |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Good-quality coaching for economically disadvantaged SC and OBC candidates and PM CARES children for competitive examinations for jobs and for admission to professional institutions [SRC-0033 §2].

### 3.2 Plain-language summary
Empanelled Central Universities give free coaching for UPSC/SSC/RRB, State PSC, bank/PSU officer exams, JEE/NEET/CAT/CLAT, SAT/GRE/GMAT/IELTS/TOEFL and defence/CPL entrance exams. SC and OBC students with family income up to ₹8 lakh, and all PM CARES children, can join. Students get the course fee, a ₹4,000 monthly stipend and ₹15,000 for interview coaching after clearing civil-services mains.

### 3.3 Target beneficiaries
SC and OBC candidates (family income ≤ ₹8 lakh) and beneficiaries of the PM CARES for Children Scheme.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India, at empanelled Central Universities | SOURCED | SRC-0033 §7 |
| Funding pattern | Central (through DAF) | SOURCED | SRC-0033 §7 |
| Annual / application cycle | Each Central University advertises | SOURCED | SRC-0033 §7(g) |
| Scale (beneficiaries / budget) | 3,500 students a year | SOURCED | SRC-0033 §4 |

### 3.5 Relationship to other schemes
Cannot be combined with any other Central/State coaching scheme; benefit at most twice [SRC-0033 §6(d)–(e)]. SC/OBC minority candidates may use Ministry of Minority Affairs or State schemes [SRC-0033 §5A(b)].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | social_category | IN | SC; OBC | — | Yes | A | SOURCED | SRC-0033 §5A |
| E-02 | annual_family_income (all sources) | ≤ | 800000 | INR/year | Yes | A | SOURCED | SRC-0033 §5A(a) |
| E-03 | other (PM CARES for Children beneficiary with Central certificate and beneficiary ID) | = | Yes (no income or caste condition) | — | Yes | B | SOURCED | SRC-0033 §5B |
| E-04 | education_level (exams needing Class XII) | IN | Passed or studying in Class XII; Class X marks ≥ 50% | — | Yes | A,B | SOURCED | SRC-0033 §6(b) |
| E-05 | education_level (exams needing a degree) | IN | Graduate or final-year UG; Class XII marks ≥ 50% | — | Yes | A,B | SOURCED | SRC-0033 §6(c) |
| E-06 | other (times benefited under this or similar scheme) | < | 2 | — | Yes | A,B | SOURCED | SRC-0033 §6(d) |
| E-07 | other (Aadhaar and Aadhaar-seeded bank account) | = | Yes (EID accepted at application; payment only after Aadhaar) | — | Yes | A,B | SOURCED | SRC-0033 §6(a) |

**Combination logic:** (All group A rules) OR (all group B rules); E-04/E-05 apply by type of exam. SC/OBC selection is by the university's merit list; PM CARES beneficiaries are admitted without selection.

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | No Rajasthan-specific rule. Whether a Central University in Rajasthan is empanelled was not found. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Availing another Central/State coaching scheme at the same time | SOURCED | SRC-0033 §6(e) |
| X-02 | SC/OBC minority candidates are pointed to Ministry of Minority Affairs/State schemes | PARTIAL | SRC-0033 §5A(b) ('may apply') |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
Seats per university: up to 100 SC/OBC students, SC:OBC 70:30 (SC not below 50% even if relaxed), 30% for women in each category; PM CARES beneficiaries are extra [SRC-0033 §7(e)].

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Course fee | Fee | As per Annexure-A of the guideline (not read in this research) | Per course | DBT to student, who pays the university within 15 days | PARTIAL | SRC-0033 §7(k)–(l) |
| B-02 | Stipend | Cash | ₹4,000 per month, up to 12 months | Monthly (two 50% instalments) | DBT | SOURCED | SRC-0033 §7(k)–(l) |
| B-03 | Interview coaching incentive (after clearing Central/State civil services mains) | Cash | ₹15,000 | One-time | DBT | SOURCED | SRC-0033 §7(k) |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | No Rajasthan-specific rule. Whether a Central University in Rajasthan is empanelled was not found. | — | — |

### 5.2 Benefit conditions and limits
Fee and stipend are paid in two instalments of 50%: at the start and after more than 75% of the course; Aadhaar-based biometric attendance is recorded monthly [SRC-0033 §7(j), §7(l)].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Income certificate (Tehsildar or above for self-employed parents; employer certificate plus consolidated revenue certificate for employed parents) | SC/OBC | Yes | `NOT FOUND` | Revenue officer / employer | — | SOURCED | SRC-0033 §5A(c) |
| D-02 | Caste certificate (SC/OBC) | SC/OBC | Yes | `NOT FOUND` | Competent authority | University checks originals | PARTIAL | SRC-0033 (university verifies caste; certificate not named as such) |
| D-03 | PM CARES beneficiary certificate with beneficiary ID | PM CARES | Yes | `NOT FOUND` | Central Government | — | SOURCED | SRC-0033 §5B |
| D-04 | Class X / XII mark sheets | All | Yes | `NOT FOUND` | Board | Marks declared in the application | SOURCED | SRC-0033 §6(b)–(c) |
| D-05 | Declaration of not having availed benefit more than twice and no other coaching scheme | All | Yes | `NOT FOUND` | Self | — | SOURCED | SRC-0033 §6(d)–(e) |
| D-90 | Aadhaar and an Aadhaar-seeded bank account in the student's name (for DBT) | All | Yes | `NOT FOUND` | UIDAI / bank | — | SOURCED | SRC-0033 §6(a) |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | No Rajasthan-specific rule. Whether a Central University in Rajasthan is empanelled was not found. | — | — |

### 6.2 Documents that are themselves catalogued services
Income, caste and disability certificates are Identity & Civil Documentation services. They have not been catalogued yet (that domain is not yet researched), so no IDs can be linked.

---

## 7. Information JANSAHAYAK Must Collect

| Field ID | Data Point | Why It Is Needed | Linked Rule / Doc | Sensitive? | Required? |
|---|---|---|---|---|---|
| C-01 | Current class / course and year of study | Course and level rules | Section 4 | No | Yes |
| C-02 | Type of institution (and whether it is on the notified list, where relevant) | Institution rules | Section 4 | No | Yes |
| C-03 | Annual family income (range is enough) | Income ceiling | Section 4 | Yes | Yes |
| C-04 | Whether the student already receives another scholarship | Exclusion rules | Section 4.3 | No | Yes |
| C-05 | Whether the student has a bank account seeded with Aadhaar (yes/no only) | Payment prerequisite | Section 8.2 | No | Yes |
| C-06 | State of domicile | Correct state verification route | Section 8 | No | Yes |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Partly | Online application to the empanelled Central University; NSP also lists the scheme for AY 2026-27 — the role of NSP was not confirmed | PARTIAL | SRC-0033 §7(g); SRC-0001 |
| Mobile app | `UNKNOWN` |  | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` |  | — | — |
| Government office (in person) | No | Offline applications are not entertained | SOURCED | SRC-0033 §7(g) |
| Through an institution (school, college, hospital) | Yes | Empanelled Central University | SOURCED | SRC-0033 §7 |
| Automatic / no application needed | `UNKNOWN` |  | — | — |

### 8.2 Login / registration prerequisites
Aadhaar (or EID at application) and an Aadhaar-seeded bank account [SRC-0033 §6(a)].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Central University | Advertise and invite online applications | Advertisement | SOURCED | SRC-0033 §7(g) |
| 2 | Student | Apply online to the university (offline applications not accepted) | Application | SOURCED | SRC-0033 §7(g) |
| 3 | Central University | Shortlist SC/OBC by its merit procedure; admit PM CARES beneficiaries directly | Selection | SOURCED | SRC-0033 §7(g)–(h) |
| 4 | DAF | Pay fee and stipend by DBT in two instalments | Credit | SOURCED | SRC-0033 §7(l) |
| 5 | Student | Pay the university fee within 15 days | Fee paid | SOURCED | SRC-0033 §7(l) |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | Set by each Central University | SOURCED | SRC-0033 §7(g) |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | `NOT APPLICABLE` | — | — |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Not stated in the guideline. Beneficiary lists are put on the Ministry website by DAF [SRC-0033 §6(e)]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
No Rajasthan-specific rule. Whether a Central University in Rajasthan is empanelled was not found.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains Free Coaching (SC/OBC/PM CARES) using the cited official sources and shows the official links | Official guideline / portal page |
| Check eligibility (preliminary) | Answers questions about class/course, marks, income, category and institution | Runs the Section 4 rules and gives a preliminary result with reasons | — |
| Prepare documents | Gathers the listed documents | Gives the Section 6 checklist; flags missing certificates | Certificate-issuing offices (not part of this record) |
| Apply | Applies on the empanelled Central University's application within the window | Gives step-by-step guidance only; does not submit | the empanelled Central University's application |
| Track | Checks status on the empanelled Central University's application / PFMS | Explains how to check the official status | the empanelled Central University's application / PFMS |
| After outcome | Renews each year if eligible | Renewal reminder and grievance guidance (official channels only) | the empanelled Central University's application / official grievance channel |

**Journey dependencies:** Income / caste / disability certificates where applicable (Identity & Civil Documentation records not yet created).  
**Supported languages / channels:** `UNKNOWN` until the product phase decides.

---

## 10. JANSAHAYAK Output

| Output | Description | Required wording / disclaimer |
|---|---|---|
| Preliminary eligibility result | Likely eligible / Likely not eligible / Cannot determine, using the rules in Section 4 | "This is a preliminary check, not a government decision." |
| Document checklist | From Section 6 | "Confirm the final list on the official portal before applying." |
| Step guide | From Section 8 | "Dates and steps can change each year; check the official portal." |
| Official links | From Section 12 | Official sources only |
| Other | Renewal reminder (where the scheme has renewals) | — |

---

## 11. Digital Integration

| Field | Value | Status | Source |
|---|---|---|---|
| Official portal URL | `NOT FOUND` | — | — |
| Public API available? | `UNKNOWN` | — | No official API documentation found |
| API documentation URL | `NOT FOUND` | — | — |
| Access conditions | `UNKNOWN` | — | — |
| DigiLocker issued document? | `UNKNOWN` | — | — |
| Open data available? | `UNKNOWN` | — | — |
| Authorised submission possible by JANSAHAYAK? | No | — | No authorisation exists |
| Integration feasibility | Link-out only | — | — |
| Integration notes | `UNKNOWN` | — | — |

> An official portal does not mean an API exists. Mark API fields `UNKNOWN` until there is official evidence.

---

## 12. Official Sources and References

| Source ID | Official Title | Publishing Authority | URL | Document Type | Publication Date | Effective Date | Last Checked | Sections Supported |
|---|---|---|---|---|---|---|---|---|
| SRC-0001 | NSP : National Scholarship Portal — Schemes On NSP (Central Sector Schemes / Centrally Sponsored Schemes / State Schemes listing) | National Scholarship Portal (site header: Government of India, Ministry of Electronics & Information Technology) | https://scholarships.gov.in/All-Scholarships | Official Portal | NOT APPLICABLE | NOT APPLICABLE | 2026-12-13 | 1 |
| SRC-0033 | Guidelines for the Scheme of Free Coaching for SCs, OBCs and beneficiaries of PM CARES Children Scheme (applicable from 2024-25) | Ministry of Social Justice & Empowerment (Dr. Ambedkar Foundation) | https://scholarships.gov.in/public/schemeGuidelines/guid_3108.pdf | Guideline | UNKNOWN | From 2024-25 | 2026-12-13 | 1–8 |

### 12.1 Unofficial sources used for discovery only

| Description | URL | Used for | Confirmed by an official source? |
|---|---|---|---|
| None used | — | — | — |

---

## 13. Verification and Maintenance

### 13.1 Research and review record

| Field | Value |
|---|---|
| Researched by | Claude (AI research assistant), Phase 2 |
| First documented | 2026-12-13 |
| Last source-checked (research) | 2026-12-13 |
| Next review due | 2027-06-13 |
| Review trigger events | New academic year / NSP cycle; revised guidelines |

### 13.2 Section-level source check (research)

| Section | Status (SOURCED / PARTIAL / UNVERIFIED / UNKNOWN) | Notes |
|---|---|---|
| 1. Basic Information | SOURCED | Listed on NSP |
| 2. Responsible Authority | SOURCED |  |
| 3. Overview | SOURCED |  |
| 4. Eligibility | SOURCED |  |
| 5. Benefits | PARTIAL | Fee annexure not read |
| 6. Documents | PARTIAL | Caste certificate inferred |
| 8. Application Process | PARTIAL | Application route for 2026-27 |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 extension, Batch 2–3) | SRC-0001, SRC-0033 | Claude (researcher) |

### 13.5 Research, independent verification and approval status

> **Claude must never fill in, change or tick the fields marked "Project owner only".** Claude may set Research Status, and may set Independent Verification Status = `Pending` and Approval Status = `Draft` or `Awaiting Approval` only. Keep these values identical to the domain's `reports/VERIFICATION_TRACKER.md` and the `MASTER_SERVICE_INDEX.md`.

| Field | Value | Allowed values | Set by |
|---|---|---|---|
| Research Status | Requires Further Research | Not Started / In Progress / Research Completed / Requires Further Research | Researcher (Claude) |
| Independent Verification Status | Pending | Pending / In Progress / Verified / Rejected / Requires Re-verification | `Pending`: researcher. All other values: **Project owner only** |
| Verified By |  | Name | **Project owner only** |
| Verification Date |  | YYYY-MM-DD | **Project owner only** |
| Discrepancies Found |  | Differences from official sources, with Source IDs; or `None` | **Project owner only** (the researcher may add correction notes below the table) |
| Approval Status | Draft | Draft / Awaiting Approval / Approved / Rejected | `Draft` / `Awaiting Approval`: researcher. `Approved` / `Rejected`: **Project owner only** |
| Approved By |  | Name | **Project owner only** |
| Approval Date |  | YYYY-MM-DD | **Project owner only** |
| Approved for Knowledge Base | No | Yes / No. `Yes` only when Independent Verification Status = `Verified` **and** Approval Status = `Approved` | **Project owner only** |

---

## 14. Limitations and Important Notes

- Annexure-A (course fees and durations) was not read in this research.
- The NSP FAQ link returned HTTP 404.
- The list of empanelled Central Universities for 2026-27 was not found; the Ministry website returned HTTP 503.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes | SRC-0001 |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Partial | Fee annexure |
| Document list sourced from official sources | Partial |  |
| Application process sourced from official sources | Partial |  |
| At least one current official guideline / notification in the Source Registry | Yes |  |
| Rajasthan variation checked (or confirmed not applicable) | Partial | Rajasthan university not known |
| No open conflicts that affect eligibility or documents | Yes |  |
| Last source-checked within the review period | Yes |  |

**Readiness level** (describes research and documentation readiness only):

- `R0 — Catalogued` — name, authority and official portal identified only.
- `R1 — Researched` — most sections filled in; important gaps remain.
- `R2 — Research-complete` — all criteria above met except integration.
- `R3 — Journey-ready` — R2 plus the citizen journey and outputs reviewed.

No readiness level means independent verification or approval. Before a record at any level is used in the production knowledge base, §13.5 must show Independent Verification Status = `Verified`, Approval Status = `Approved` and Approved for Knowledge Base = `Yes`, all set by the project owner.

**Current readiness level:** `R1`

**Blocking issues:**
- Confirm how students apply in 2026-27 (university portals or NSP) and the list of empanelled universities.
- Read Annexure-A for course fees.
