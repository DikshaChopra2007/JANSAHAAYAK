# EDU-CENT-002 — National Means-cum-Merit Scholarship Scheme (NMMSS)

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-002` | — | — |
| Official Name (English) | Central Sector National Means-cum-Merit Scholarship Scheme | SOURCED | SRC-0004 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | NMMSS (also 'NMMS') | SOURCED | SRC-0004 |
| Other Known Names | `NOT FOUND` | — | — |
| Category | Scheme | SOURCED | SRC-0001 |
| Sub-type | Means-cum-merit scholarship (school, Classes IX–XII) | SOURCED | SRC-0004 |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector | SOURCED | SRC-0004 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | Implemented since 2008 | SOURCED | SRC-0004 letter para 1 |
| Effective Date | Revised guidelines effective from FY 2022-23 | SOURCED | SRC-0004 letter para 2 |
| Current Status | Active | SOURCED | SRC-0001; SRC-0030 |
| Status Detail | Operated for AY 2026-27: NSP open from 01-06-2026; PIB release of 01-10-2026 extended the last date to 31-10-2026 (L1 verification 15-11-2026, L2 30-11-2026) [SRC-0030]; NSP showed student application till 31-12-2026 when seen on 2026-12-13 [SRC-0001]. The 2022 guidelines approve the scheme for 2021-22 to 2025-26 only; no document approving continuation beyond 2025-26 was found, although NSP still lists it | PARTIAL | SRC-0001; SRC-0004 para 2, §7.0 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Large national scheme (1,00,000 awards a year) for government-school students; selection exam is run by each state, including Rajasthan | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Education, Department of School Education & Literacy | SOURCED | SRC-0004 |
| Implementing Agency | State Governments/UT Administrations conduct the selection test; disbursal through SBI by DBT | SOURCED | SRC-0004 §1.4, §4.3 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | State Government conducts the selection exam; the Rajasthan conducting agency was not identified in this phase | `REQUIRES VERIFICATION` | SRC-0004 §1.4 |
| Field-level Authority | Institute/School Nodal Officer (INO) of the school | SOURCED | SRC-0004 §14.0 |
| Approving / Sanctioning Authority | Ministry sanctions funds for students verified on NSP by State/UT | SOURCED | SRC-0004 §4.3 |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
To award scholarships to meritorious students of economically weaker sections to arrest their drop-out at Class VIII and encourage them to continue studying at the secondary stage [SRC-0004 letter para 1].

### 3.2 Plain-language summary
Students in government, government-aided or local-body schools who pass a state selection test in Class VIII, and whose parents earn up to ₹3.5 lakh a year, can get ₹12,000 a year from Class IX to Class XII if they keep meeting the marks rules.

### 3.3 Target beneficiaries
Meritorious Class VIII students in government, government-aided and local-body schools from families with parental income up to ₹3.5 lakh a year.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India; fixed state/UT quotas | SOURCED | SRC-0004 Annexure-I |
| Funding pattern | Central Sector | SOURCED | SRC-0004 |
| Annual / application cycle | State selection test in November each year (Class VIII); application and renewal on NSP | SOURCED | SRC-0004 §7.0, §4.3 |
| Scale (beneficiaries / budget) | 1,00,000 fresh scholarships per year. Rajasthan quota: OCR text unclear (5471 or 2210) | PARTIAL | SRC-0004 Annexure-I |

### 3.5 Relationship to other schemes
A student can avail only one scholarship under any Central Government scholarship scheme [SRC-0004 §4.1].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | institution_type | IN | Government, Government-aided, local body school (regular student) | — | Yes | A | SOURCED | SRC-0004 §1.2, §2.2 |
| E-02 | annual_family_income (parental, all sources) | ≤ | 350000 | INR/year | Yes | A | SOURCED | SRC-0004 §1.1 |
| E-03 | marks_percentage (Class VII, to sit the test) | ≥ | 55 (50 for SC/ST) | % | Yes | A | SOURCED | SRC-0004 §2.2 |
| E-04 | marks_percentage (Class VIII, at selection) | ≥ | 55 (50 for SC/ST) | % | Yes | A | SOURCED | SRC-0004 §3.2 |
| E-05 | other (MAT + SAT aggregate) | ≥ | 40 (32 for SC/ST) | % | Yes | A | SOURCED | SRC-0004 §3.1 |
| E-06 | other (promotion Class VIII → IX) | = | Clear promotion | — | Yes | A | SOURCED | SRC-0004 §6.1 |
| E-07 | marks_percentage (Class X, to continue in XI–XII) | ≥ | 60 (55 for SC/ST) | % | Yes (renewal) | R | SOURCED | SRC-0004 §4.4, §6.5 |
| E-08 | other (promotion IX→X and XI→XII, first attempt) | = | Clear promotion | — | Yes (renewal) | R | SOURCED | SRC-0004 §6.4 |

**Combination logic:** Group A for selection; group R to continue. Award is limited to the state quota and to state reservation norms [SRC-0004 §1.1].

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | Reservation follows each state's own norms [SRC-0004 §1.1]; Rajasthan's norms for NMMSS, the exam-conducting agency and the exact Rajasthan quota were not confirmed (`REQUIRES VERIFICATION`). |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Students of Kendriya Vidyalayas and Jawahar Navodaya Vidyalayas | SOURCED | SRC-0004 §1.2 |
| X-02 | Students of residential schools run by Centre/State institutions providing boarding, lodging and education | SOURCED | SRC-0004 §1.2 |
| X-03 | Students of private schools | SOURCED | SRC-0004 §1.2 |
| X-04 | Diploma/certificate courses; study abroad | SOURCED | SRC-0004 §5.2, §6.3 |
| X-05 | Gap of one academic session (scholarship deemed discontinued; cannot be revived) | SOURCED | SRC-0004 §5.7–5.8 |

### 4.4 Conditions that cannot be turned into structured rules
Good conduct certified by the head of the institution [SRC-0004 §5.1(ii)].

### 4.5 Eligibility notes
The guideline's reservation is 'as per the state/UT norms', so it varies by state [SRC-0004 §1.1].

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Scholarship | Cash | ₹12,000 per year (₹1,000 per month) | Annual | DBT through SBI into the student's bank account | SOURCED | SRC-0004 §1.3, §4.3 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | None found | — | — |

### 5.2 Benefit conditions and limits
Maximum of four years (Classes IX–XII), for study in India only [SRC-0004 §1.2, §6.2]. No arrears claims after 12 months [SRC-0004 §5.3].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Documents for the NSP application | All applicants | `REQUIRES VERIFICATION` | `NOT FOUND` | `NOT FOUND` | The guideline (SRC-0004) lists no documents, and the NSP FAQ (SRC-0005) is a scanned image that could not be read | `REQUIRES VERIFICATION` | SRC-0004; SRC-0005 |
| D-02 | Bank account (preferably SBI, any public sector or scheduled bank with core banking) | Payment | Yes | `NOT FOUND` | Bank | — | SOURCED | SRC-0004 §4.2 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | Reservation follows each state's own norms [SRC-0004 §1.1]; Rajasthan's norms for NMMSS, the exam-conducting agency and the exact Rajasthan quota were not confirmed (`REQUIRES VERIFICATION`). | — | — |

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
| C-07 | Class VII and VIII marks; NMMSS test result | E-03 to E-05 | E-03–E-05 | No | Yes |
| C-08 | Social category (SC/ST relaxation only) | Relaxation | E-03–E-05 | Yes | No |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0004 §4.3 |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0004 §4.3 |
| Through an institution (school, college, hospital) | Partly | School Nodal Officer verifies on NSP | SOURCED | SRC-0004 §14.0 |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0004 §4.3 |

### 8.2 Login / registration prerequisites
NSP One-Time Registration (OTR): an active mobile number, Aadhaar number (or Aadhaar Enrolment ID) and a mobile number linked with Aadhaar, with e-KYC [SRC-0003, Q11–Q12 — stated in the PM-USP CSSS FAQ; assumed to apply across NSP, which needs checking for this scheme]. A savings bank account in the student's name, seeded with Aadhaar, for DBT [SRC-0004 §4.2]. The student must first be selected through the state's NMMSS test [SRC-0004 §2.1].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | State Government | Conduct the MAT and SAT selection test for Class VIII students (November) | Merit list | SOURCED | SRC-0004 §2.1, §7.0 |
| 2 | Selected student | Apply on NSP | Application ID | SOURCED | SRC-0004 §4.3 |
| 3 | School / State | Verify on NSP | Verified application | SOURCED | SRC-0004 §4.3 |
| 4 | Ministry | Sanction funds; SBI pays by DBT | Credit to bank account | SOURCED | SRC-0004 §4.3 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | AY 2026-27: open from 01-06-2026; student application till 31-12-2026 | SOURCED | SRC-0001 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly renewal on NSP within the stipulated time; otherwise discontinued | SOURCED | SRC-0004 §4.3 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Application status on NSP. Payment status: PFMS 'Know Your Payment' is described for other NSP schemes; not stated for NMMSS in SRC-0004 (`REQUIRES VERIFICATION`). JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
The selection test is conducted by the State Government [SRC-0004 §1.4]. Rajasthan's exam notification, conducting agency and dates were not researched in this batch (`REQUIRES VERIFICATION`).

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains NMMSS using the cited official sources and shows the official links | Official guideline / portal page |
| Check eligibility (preliminary) | Answers questions about class/course, marks, income, category and institution | Runs the Section 4 rules and gives a preliminary result with reasons | — |
| Prepare documents | Gathers the listed documents | Gives the Section 6 checklist; flags missing certificates | Certificate-issuing offices (not part of this record) |
| Apply | Applies on NSP within the window | Gives step-by-step guidance only; does not submit | NSP |
| Track | Checks status on NSP / PFMS | Explains how to check the official status | NSP / PFMS |
| After outcome | Renews each year if eligible | Renewal reminder and grievance guidance (official channels only) | NSP / official grievance channel |

**Journey dependencies:** Rajasthan NMMSS selection test (not yet catalogued; it may need a Rajasthan record if a distinct state procedure is confirmed).  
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
| Official portal URL | https://scholarships.gov.in | SOURCED | SRC-0004 §4.3 |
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
| SRC-0004 | Revised guidelines of Central Sector National Means-cum-Merit Scholarship (NMMSS) of the Department of School Education and Literacy (letter F. No. 1-6/2020-SS with Annexure-I state quota and Annexure-II revised guidelines) | Ministry of Education, Department of School Education & Literacy | https://scholarships.gov.in/public/schemeGuidelines/NMMSSGuidelines.pdf | Guideline | 2022-03 (day unreadable in scan) | FY 2022-23 | 2026-12-13 | 1–8 |
| SRC-0005 | NMMSS FAQ (file NMSSS_FAQ.pdf linked from NSP) | Ministry of Education, Department of School Education & Literacy (as linked from NSP) | https://scholarships.gov.in/public/FAQ/NMSSS_FAQ.pdf | FAQ | UNKNOWN | UNKNOWN | 2026-12-13 | 6 (unreadable) |
| SRC-0030 | NMMSS Scholarship Application Deadline Extended to October 31, 2026 (Press release, Release ID 2317657) | Press Information Bureau — Ministry of Education | https://pib.gov.in/PressReleasePage.aspx?PRID=2317657 | Press Release | 2026-10-01 | AY 2026-27 | 2026-12-13 | 1, 4, 8 |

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
| 1. Basic Information | SOURCED | Operation in 2026-27 confirmed by SRC-0030 |
| 2. Responsible Authority | PARTIAL | Rajasthan agency not identified |
| 3. Overview | SOURCED |  |
| 4. Eligibility | SOURCED |  |
| 5. Benefits | SOURCED |  |
| 6. Documents | UNKNOWN | No readable document list |
| 8. Application Process | PARTIAL |  |
| 11. Digital Integration | PARTIAL |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| CF-01 | Scheme period | SRC-0004: approved for 2021-22 to 2025-26 | SRC-0001, SRC-0030: listed and operated for AY 2026-27 | Status: Active, supported by the Ministry of Education release for AY 2026-27 | Resolved for status (Phase 2 extension): SRC-0030 (01-10-2026) is later and confirms operation in AY 2026-27; a formal continuation approval document was still not found (noted in §14) |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 research) | SRC-0001, SRC-0004, SRC-0005, SRC-0030 | Claude (researcher) |
| 2026-12-13 | Phase 2 extension: status conflict CF-01 resolved with the PIB release for AY 2026-27; schedule added | SRC-0030 | Claude (researcher) |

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

- Document list not found; the FAQ is an image-only PDF.
- The Rajasthan quota figure is unclear because of OCR errors.
- The Rajasthan selection-test process has not been researched.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes | SRC-0030 |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | No | Not found |
| Application process sourced from official sources | Partial |  |
| At least one current official guideline / notification in the Source Registry | Partial | 2022 guidelines |
| Rajasthan variation checked (or confirmed not applicable) | No | State exam process not researched |
| No open conflicts that affect eligibility or documents | No | CF-01 open |
| Last source-checked within the review period | Yes |  |

**Readiness level** (describes research and documentation readiness only):

- `R0 — Catalogued` — name, authority and official portal identified only.
- `R1 — Researched` — most sections filled in; important gaps remain.
- `R2 — Research-complete` — all criteria above met except integration.
- `R3 — Journey-ready` — R2 plus the citizen journey and outputs reviewed.

No readiness level means independent verification or approval. Before a record at any level is used in the production knowledge base, §13.5 must show Independent Verification Status = `Verified`, Approval Status = `Approved` and Approved for Knowledge Base = `Yes`, all set by the project owner.

**Current readiness level:** `R1`

**Blocking issues:**
- Find the document list (readable FAQ or NSP scheme page).
- Find the continuation approval beyond 2025-26.
- Research the Rajasthan NMMSS exam (conducting agency, notification).
