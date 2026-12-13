# EDU-CENT-011 — AICTE – Swanath Scholarship Scheme

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Research Completed · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-011` | — | — |
| Official Name (English) | AICTE – Swanath Scholarship Scheme | SOURCED | SRC-0001 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | AICTE Swanath | — | — |
| Other Known Names | Listed on NSP as separate Degree and Diploma entries | SOURCED | SRC-0001 |
| Category | Scheme | SOURCED | SRC-0001 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector (implemented by AICTE) | PARTIAL | SRC-0015 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Guideline dated May 2025 | SOURCED | SRC-0015 |
| Current Status | Active | SOURCED | SRC-0001 |
| Status Detail | AY 2026-27: Degree and Diploma both open 01-06-2026; student application till 31-12-2026 | SOURCED | SRC-0001 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P2 | — | — |
| Priority Reasoning | Small, targeted hardship scheme | — | — |
| Research Status | Research Completed | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | All India Council for Technical Education (AICTE) — statutory body under the Ministry of Education | PARTIAL | SRC-0015 (AICTE named; ministry link not stated in the source) |
| Implementing Agency | AICTE | SOURCED | SRC-0015 |
| Nature of Authority | Statutory Authority | PARTIAL | — |
| Rajasthan Nodal Department | Department of Technical Education (DTE) of the State does second-level verification; the Rajasthan DTE office was not confirmed | PARTIAL | SRC-0015 |
| Field-level Authority | Host institution (first-level verification) | SOURCED | SRC-0015 |
| Approving / Sanctioning Authority | AICTE (state-wise merit list) | SOURCED | SRC-0015 |
| Grievance / Appeal Authority | AICTE: merit-list queries within one month of publication; payment queries within six months | SOURCED | SRC-0015 |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Support for orphans, wards of parents who died due to Covid-19, and wards of Armed Forces and Central Paramilitary Forces personnel martyred in action, to pursue education in AICTE-approved institutions [SRC-0015 §1.0].

### 3.2 Plain-language summary
Students in AICTE-approved degree or diploma courses who are orphans, lost a parent to Covid-19, are wards of martyred armed/paramilitary personnel, or whose parent has a critical illness or severe disability, can get ₹50,000 a year if family income is up to ₹8 lakh and they hold no other scholarship.

### 3.3 Target beneficiaries
Orphans and other students in specified hardship categories studying in AICTE-approved courses.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India (AICTE-approved institutions) | SOURCED | SRC-0015 |
| Funding pattern | `UNKNOWN` | — | — |
| Annual / application cycle | Once a year on NSP | SOURCED | SRC-0015 |
| Scale (beneficiaries / budget) | Up to 2,000 per year (1,000 degree, 1,000 diploma) | SOURCED | SRC-0015 |

### 3.5 Relationship to other schemes
Cannot be held together with any other Central/State/AICTE scholarship, stipend or salary [SRC-0015].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | other (category) | IN | Orphan; parent(s) died due to Covid-19; ward of Armed Forces/CAPF martyr; parent with critical life-threatening disease or died/severely disabled (>80%) in accident | — | Yes | A | SOURCED | SRC-0015 §2.0(1) |
| E-02 | annual_family_income (all sources) | ≤ | 800000 | INR/year | Yes | A | SOURCED | SRC-0015 §2.0(2) |
| E-03 | current_course | = | AICTE-approved degree/diploma, regular mode, any year (1st–4th) | — | Yes | A | SOURCED | SRC-0015 §2.0(3) |
| E-04 | other (other Central/State/AICTE scholarship) | = | None | — | Yes | A | SOURCED | SRC-0015 §2.0(4) |

**Combination logic:** All group A rules; selection by state/UT merit list where slots apply.

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | No Rajasthan-specific eligibility rule. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Recipient of any Central/State/AICTE scholarship or other financial assistance | SOURCED | SRC-0015 §2.0(4), §11.0(5) |
| X-02 | Failure, drop-out or late renewal | SOURCED | SRC-0015 §8.0(2), §11.0(4) |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
CGPA is converted to a percentage as CGPA × 9.5 [SRC-0015].

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Scholarship (lump sum) | Cash | ₹50,000 per year; degree up to 4 years, diploma up to 3 years, reduced for students already in later years | Annual | DBT | SOURCED | SRC-0015 §4.0 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | No Rajasthan-specific eligibility rule. | — | — |

### 5.2 Benefit conditions and limits
Lump sum each year; no other grant for hostel or medical charges. Renewal needs a promotion certificate or mark sheet uploaded on NSP; a student who is not promoted, fails or drops out loses the scholarship [SRC-0015].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Orphan: death certificates of both parents OR certificate from Tehsildar/SDM (Annexure-I format) | Orphans | Conditional | Tehsildar/SDM certificate | Registrar / Tehsildar / SDM | Upload on NSP | SOURCED | SRC-0015 §10.0 A |
| D-02 | Death certificate stating death due to Covid-19 | Covid-19 category | Conditional | `NOT FOUND` | `NOT FOUND` | Upload on NSP | SOURCED | SRC-0015 §10.0 B |
| D-03 | Death certificate and Shaheed certificate from Armed Forces/CAPF | Martyr category | Conditional | `NOT FOUND` | Armed Forces / CAPF | Upload on NSP | SOURCED | SRC-0015 §10.0 C |
| D-04 | Current-year income certificate stating family income below ₹8 lakh | Covid-19 (one parent alive) and martyr categories | Conditional | `NOT FOUND` | Competent authority | Upload on NSP | SOURCED | SRC-0015 §10.0 B–C |
| D-05 | Bonafide certificate from the institution | All | Yes | `NOT FOUND` | Institution | Upload on NSP | SOURCED | SRC-0015 §10.0 |
| D-06 | Class 10+2 and Class 10 mark sheets (degree) / Class 10 mark sheet (diploma) | All | Yes | `NOT FOUND` | Board | Upload on NSP | SOURCED | SRC-0015 §10.0 |
| D-07 | Category certificate (SC/ST/OBC-NCL) | Reserved categories | Conditional | `NOT FOUND` | `NOT FOUND` | Upload on NSP | SOURCED | SRC-0015 §10.0 |
| D-08 | Aadhaar number | All | Yes | `NOT FOUND` | UIDAI | Mandatory | SOURCED | SRC-0015 §11.0(3) |
| D-09 | Documents for the 'critical disease / accident' category | That category | `REQUIRES VERIFICATION` | `NOT FOUND` | `NOT FOUND` | Not listed in §10.0 | UNKNOWN | SRC-0015 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | No Rajasthan-specific eligibility rule. | — | — |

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
| C-07 | Year of admission and whether by lateral entry | Course rule | E-01 | No | Yes |
| C-08 | Whether the institution is AICTE-approved | Institution rule | E-02 | No | Yes |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0015 |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0015 |
| Through an institution (school, college, hospital) | Partly | Host institution verifies (1st level); State DTE verifies (2nd level) | SOURCED | SRC-0015 |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0015 |

### 8.2 Login / registration prerequisites
NSP One-Time Registration (OTR): an active mobile number, Aadhaar number (or Aadhaar Enrolment ID) and a mobile number linked with Aadhaar, with e-KYC [SRC-0003, Q11–Q12 — stated in the PM-USP CSSS FAQ; assumed to apply across NSP, which needs checking for this scheme]. A savings bank account in the student's name, seeded with Aadhaar, for DBT [SRC-0015]. Aadhaar is mandatory for applying [SRC-0015].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Apply online on NSP once the application window opens | Application | SOURCED | SRC-0015 |
| 2 | Host institution | Verify the application (1st level) | Forwarded | SOURCED | SRC-0015 |
| 3 | State DTE | Verify (2nd level) | Verified | SOURCED | SRC-0015 |
| 4 | AICTE | Select on merit; publish provisional list on AICTE portal | Merit list | SOURCED | SRC-0015 |
| 5 | AICTE | Pay by DBT annually | Credit | SOURCED | SRC-0015 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | AY 2026-27: Degree and Diploma both open 01-06-2026; student application till 31-12-2026 | SOURCED | SRC-0001 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly through NSP | SOURCED | SRC-0015 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Application status on NSP; the provisional merit list is published on the AICTE web portal [SRC-0015]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
Second-level verification by the State Department of Technical Education [SRC-0015]; the Rajasthan office and contact were not identified.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains AICTE Swanath using the cited official sources and shows the official links | Official guideline / portal page |
| Check eligibility (preliminary) | Answers questions about class/course, marks, income, category and institution | Runs the Section 4 rules and gives a preliminary result with reasons | — |
| Prepare documents | Gathers the listed documents | Gives the Section 6 checklist; flags missing certificates | Certificate-issuing offices (not part of this record) |
| Apply | Applies on NSP within the window | Gives step-by-step guidance only; does not submit | NSP |
| Track | Checks status on NSP / PFMS | Explains how to check the official status | NSP / PFMS |
| After outcome | Renews each year if eligible | Renewal reminder and grievance guidance (official channels only) | NSP / official grievance channel |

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
| Official portal URL | https://scholarships.gov.in | SOURCED | SRC-0015 |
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
| SRC-0001 | NSP : National Scholarship Portal — Schemes On NSP (Central Sector Schemes / Centrally Sponsored Schemes / State Schemes listing) | National Scholarship Portal (site header: Government of India, Ministry of Electronics & Information Technology) | https://scholarships.gov.in/All-Scholarships | Official Portal | NOT APPLICABLE | NOT APPLICABLE | 2026-12-13 | 1, 8.4 |
| SRC-0015 | Guidelines for AICTE – Swanath Scholarship Scheme for Students | All India Council for Technical Education (AICTE), Student Development Cell | https://scholarships.gov.in/public/schemeGuidelines/AICTE/AICTE_3039_G.pdf | Guideline | 2025-05 | UNKNOWN | 2026-12-13 | 1–8 |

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
| 1. Basic Information | SOURCED |  |
| 2. Responsible Authority | PARTIAL | Rajasthan DTE office not confirmed |
| 3. Overview | SOURCED |  |
| 4. Eligibility | SOURCED |  |
| 5. Benefits | SOURCED |  |
| 6. Documents | SOURCED |  |
| 8. Application Process | SOURCED |  |
| 11. Digital Integration | PARTIAL |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 research) | SRC-0001, SRC-0015 | Claude (researcher) |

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

- No document list is given for the 'parent with critical disease / accident' category.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes | SRC-0001 |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Yes |  |
| Application process sourced from official sources | Yes |  |
| At least one current official guideline / notification in the Source Registry | Yes | Guideline date: Guideline dated May 2025 |
| Rajasthan variation checked (or confirmed not applicable) | Yes |  |
| No open conflicts that affect eligibility or documents | Yes |  |
| Last source-checked within the review period | Yes |  |

**Readiness level** (describes research and documentation readiness only):

- `R0 — Catalogued` — name, authority and official portal identified only.
- `R1 — Researched` — most sections filled in; important gaps remain.
- `R2 — Research-complete` — all criteria above met except integration.
- `R3 — Journey-ready` — R2 plus the citizen journey and outputs reviewed.

No readiness level means independent verification or approval. Before a record at any level is used in the production knowledge base, §13.5 must show Independent Verification Status = `Verified`, Approval Status = `Approved` and Approved for Knowledge Base = `Yes`, all set by the project owner.

**Current readiness level:** `R2`

**Blocking issues:**
- Owner independent verification pending.
