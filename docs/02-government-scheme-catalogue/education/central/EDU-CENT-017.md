# EDU-CENT-017 — Post-Matric Scholarship for OBC, EBC and DNT Students (PM YASASVI)

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Research Completed · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-017` | — | — |
| Official Name (English) | Post-Matric Scholarship for OBC, EBC and DNT Students (PM YASASVI) | SOURCED | SRC-0022 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | PM YASASVI Post-Matric (OBC/EBC/DNT) | — | — |
| Other Known Names | Component (ii) of PM YASASVI | SOURCED | SRC-0022 |
| Category | Scheme | SOURCED | SRC-0001 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Centrally Sponsored | SOURCED | SRC-0022 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | EDU-RAJ-001 (Rajasthan post-matric scholarship, SJED portal) | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Guidelines for 2021-22 to 2025-26 | SOURCED | SRC-0022 |
| Current Status | Active | PARTIAL | SRC-0001 |
| Status Detail | Listed on NSP under Centrally Sponsored Schemes for several States/UTs in AY 2026-27 (Rajasthan not among them); guideline period ended 2025-26 and no continuation order was found | PARTIAL | SRC-0001; SRC-0022 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P0 | — | — |
| Priority Reasoning | Main post-matric support for OBC/EBC/DNT students; large OBC population in Rajasthan | — | — |
| Research Status | Research Completed | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Social Justice & Empowerment (Department of Social Justice & Empowerment) | SOURCED | SRC-0022 |
| Implementing Agency | State Governments / UT Administrations | SOURCED | SRC-0022 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `REQUIRES VERIFICATION` | — | See EDU-RAJ-001 (post-matric) / not established (pre-matric) |
| Field-level Authority | School / institution (admission verification) | SOURCED | SRC-0022 |
| Approving / Sanctioning Authority | State/UT of domicile | SOURCED | SRC-0022 |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Financial assistance to OBC, EBC and DNT students at the post-matric or post-secondary stage so they can complete their education [SRC-0022 Part B §1].

### 3.2 Plain-language summary
OBC, EBC and DNT students who passed Class 10 and study a recognised post-matric course, from families earning up to ₹2.5 lakh a year, get tuition fees and a yearly academic allowance that depend on the course group. A Freeship Card lets eligible students take admission without paying fees first.

### 3.3 Target beneficiaries
OBC/EBC/DNT students in recognised post-matric courses.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India through States/UTs | SOURCED | SRC-0022 |
| Funding pattern | Centre:State 60:40; 90:10 for NE states, Uttarakhand and Himachal Pradesh | SOURCED | SRC-0022 Part B §15.1 |
| Annual / application cycle | Freeship registration open all year | SOURCED | SRC-0022 Part B §8.2 |
| Scale (beneficiaries / budget) | `NOT FOUND` | — | — |

### 3.5 Relationship to other schemes
Part of the PM YASASVI umbrella with EDU-CENT-007 (Top Class School) and EDU-CENT-008 (Top Class College) [SRC-0022 §2].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | social_category | IN | OBC; EBC; DNT as notified for the State of domicile | — | Yes | A | SOURCED | SRC-0022 Part B §5(i),(iii) |
| E-02 | education_level | ≥ | Passed matriculation or higher | — | Yes | A | SOURCED | SRC-0022 Part B §5(iii) |
| E-03 | current_course | = | Recognised post-matric course in a recognised institution (correspondence/online in Central/State universities allowed) | — | Yes | A | SOURCED | SRC-0022 Part B §5(ii),(ix) |
| E-04 | annual_family_income (parents/guardians; plus own income if employed) | ≤ | 250000 | INR/year | Yes | A | SOURCED | SRC-0022 Part B §5(xiv)–(xv) |
| E-05 | other (boys of same parents availing) | ≤ | 2 | — | Yes | A | SOURCED | SRC-0022 Part B §5(x) (no limit for girls) |

**Combination logic:** All group A rules.

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | Centrally Sponsored: the State/UT of domicile awards the scholarship through its own portal [SRC-0022]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Same-stage repeat in another subject (e.g. B.Sc. after B.A.) | SOURCED | SRC-0022 Part B §5(iv) |
| X-02 | Second professional line after completing one (e.g. LLB after B.Ed.) | SOURCED | SRC-0022 Part B §5(v) |
| X-03 | Class XI of higher secondary / XII of multipurpose school as a continuous school course | SOURCED | SRC-0022 Part B §5(vi) |
| X-04 | Holding another scholarship/stipend (choose one) | SOURCED | SRC-0022 Part B §5(xi) |
| X-05 | PG medical students allowed to practise during the course | SOURCED | SRC-0022 Part B §5(vii) |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes


---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Academic allowance + tuition fee, Group 1 (degree/PG professional courses) | Cash / fee | ₹10,000 + ₹10,000 = ₹20,000 per year | Annual | DBT | SOURCED | SRC-0022 Part B §7.1 |
| B-01a | Academic allowance + tuition fee, Group 2 (other professional courses: degree, diploma, certificate) | Cash / fee | ₹8,000 + ₹5,000 = ₹13,000 per year | Annual | DBT | SOURCED | SRC-0022 Part B §7.1 |
| B-01b | Academic allowance + tuition fee, Group 3 (graduate/PG courses not in Groups 1–2) | Cash / fee | ₹6,000 + ₹2,000 = ₹8,000 per year | Annual | DBT | SOURCED | SRC-0022 Part B §7.1 |
| B-01c | Academic allowance, Group 4 (post-Class X non-degree courses) | Cash | ₹5,000 per year (tuition fee component ₹0) | Annual | DBT | SOURCED | SRC-0022 Part B §7.1; correspondence/online students get tuition fee but no academic allowance (Note 1–2) |
| B-02 | Freeship Card (admission without pre-paying tuition and hostel fees) | Card | Digitally signed; valid one year for admission | One-time | State portal | SOURCED | SRC-0022 Part B §8 |
| B-03 | State top-up of academic allowance | Cash | At State's discretion | — | — | SOURCED | SRC-0022 Part B §7.2 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | Not established in Phase 2 research | — | — |

### 5.2 Benefit conditions and limits
Student undertakes to pay the institution within 7 working days of receiving the scholarship [SRC-0022 Part B §8.2].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Passport-size photograph | All | Yes | `NOT FOUND` | — | Scan and upload until database verification is in place | SOURCED | SRC-0022 Part B §8.3 |
| D-02 | Certificates of all examinations passed | All | Yes | `NOT FOUND` | Board/University | Scan and upload | SOURCED | SRC-0022 Part B §8.3 |
| D-03 | Caste certificate signed by authorised officer | All | Yes | `NOT FOUND` | State competent authority | Scan and upload | SOURCED | SRC-0022 Part B §8.3 |
| D-04 | Valid income certificate from the State-prescribed competent authority | All | Yes | `NOT FOUND` | State competent authority | Scan and upload; taken once per course | SOURCED | SRC-0022 Part B §8.3, §5 Note 1 |
| D-05 | Aadhaar number (for Freeship Card registration) | All | Yes | `NOT FOUND` | UIDAI | — | SOURCED | SRC-0022 Part B §8.2 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | Centrally Sponsored: the State/UT of domicile awards the scholarship through its own portal [SRC-0022]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2. | — | — |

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
| C-07 | Social category and domicile state | E-01 | E-01 | Yes | Yes |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | State scholarship portal (State IT portal sharing data with the Central portal) | SOURCED | SRC-0022 |
| Mobile app | `UNKNOWN` |  | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` |  | — | — |
| Government office (in person) | `UNKNOWN` |  | — | — |
| Through an institution (school, college, hospital) | Yes | School/institution ensures the student applies on the day of admission and verifies admission | SOURCED | SRC-0022 |
| Automatic / no application needed | Partly | Renewals are auto-renewed on attendance and promotion confirmation | SOURCED | SRC-0022 |

### 8.2 Login / registration prerequisites
Aadhaar is the identity document under Section 7 of the Aadhaar Act; alternative identity is allowed if authentication fails [SRC-0022]. Aadhaar-linked bank account encouraged.

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Register for a Freeship Card on the State portal before admission (open all year) | Registration | SOURCED | SRC-0022 Part B §8.2 |
| 2 | State | Verify within 30 days and issue the Freeship Card | Freeship Card | SOURCED | SRC-0022 Part B §8.4 |
| 3 | Institution | Ensure the student applies on the day of admission and verify admission | Application | SOURCED | SRC-0022 Part B §9.1–9.2 |
| 4 | State | Pay by DBT; student pays institution charges within 7 working days | Credit | SOURCED | SRC-0022 Part B §8.1–8.2 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | Set by each State; application on the day of admission | PARTIAL | SRC-0022 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly (auto-renewal on attendance/promotion) | SOURCED | SRC-0022 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Through the State scholarship portal (Rajasthan: see EDU-RAJ-001 for post-matric; not established for pre-matric). JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
Centrally Sponsored: the State/UT of domicile awards the scholarship through its own portal [SRC-0022]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains PM YASASVI Post-Matric (OBC/EBC/DNT) using the cited official sources and shows the official links | Official guideline / portal page |
| Check eligibility (preliminary) | Answers questions about class/course, marks, income, category and institution | Runs the Section 4 rules and gives a preliminary result with reasons | — |
| Prepare documents | Gathers the listed documents | Gives the Section 6 checklist; flags missing certificates | Certificate-issuing offices (not part of this record) |
| Apply | Applies on the State scholarship portal within the window | Gives step-by-step guidance only; does not submit | the State scholarship portal |
| Track | Checks status on the State scholarship portal / PFMS | Explains how to check the official status | the State scholarship portal / PFMS |
| After outcome | Renews each year if eligible | Renewal reminder and grievance guidance (official channels only) | the State scholarship portal / official grievance channel |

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
| Official portal URL | State portal (Rajasthan: see EDU-RAJ-001 for post-matric; not established for pre-matric) | `REQUIRES VERIFICATION` | — |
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
| SRC-0022 | PM Young Achievers Scholarship Award Scheme for Vibrant India for OBCs and Others (PM YASASVI) — umbrella guidelines (2021-22 to 2025-26) | Ministry of Social Justice & Empowerment, Department of Social Justice & Empowerment | https://scholarships.gov.in/public/schemeGuidelines/chandigarh/Pre_matric_OBC_ebc_dnt_202324.pdf | Guideline | UNKNOWN | 2021-22 | 2026-12-13 | 1–8 |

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
| 1. Basic Information | PARTIAL |  |
| 2. Responsible Authority | PARTIAL |  |
| 3. Overview | SOURCED |  |
| 4. Eligibility | SOURCED |  |
| 5. Benefits | SOURCED | Rate table read by raw-mode extraction |
| 6. Documents | SOURCED |  |
| 8. Application Process | PARTIAL |  |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 research) | SRC-0001, SRC-0022 | Claude (researcher) |
| 2026-12-13 | Phase 2 extension: §7.1 rate table read by raw-mode extraction; status set to Research Completed (readiness R1: application-process and current-guideline criteria Partial) | SRC-0022 | Claude (researcher) |

### 13.5 Research, independent verification and approval status

> **Claude must never fill in, change or tick the fields marked "Project owner only".** Claude may set Research Status, and may set Independent Verification Status = `Pending` and Approval Status = `Draft` or `Awaiting Approval` only. Keep these values identical to the domain's `reports/VERIFICATION_TRACKER.md` and the `MASTER_SERVICE_INDEX.md`.

| Field | Value | Allowed values | Set by |
|---|---|---|---|
| Research Status | Research Completed | Not Started / In Progress / Research Completed / Requires Further Research | Researcher (Claude) |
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

- The §7.1 rate table was read with raw-mode text extraction (layout mode was garbled); column order taken from the header as extracted.
- The guideline covers 2021-22 to 2025-26; Rajasthan SJED operates OBC post-matric for AY 2026-27 (EDU-RAJ-001).

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes | SRC-0001; EDU-RAJ-001 order for 2026-27 |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Yes |  |
| Application process sourced from official sources | Partial |  |
| At least one current official guideline / notification in the Source Registry | Partial |  |
| Rajasthan variation checked (or confirmed not applicable) | Yes | EDU-RAJ-001 |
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
- Owner independent verification pending.
- Owner may check the §7.1 rate table column order (Academic Allowance, Tuition Fee, Total) against the PDF.
