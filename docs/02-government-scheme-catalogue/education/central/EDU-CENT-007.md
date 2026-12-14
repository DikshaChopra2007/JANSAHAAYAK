# EDU-CENT-007 — PM YASASVI Central Sector Scheme of Top Class Education in Schools for OBC, EBC and DNT Students

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-007` | — | — |
| Official Name (English) | PM YASASVI Central Sector Scheme of Top Class Education in Schools for OBC, EBC and DNT Students | SOURCED | SRC-0001 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | PM YASASVI – Top Class School Education | — | — |
| Other Known Names | Central Sector Scheme of Top Class Education in Schools for OBC, EBC and DNT Students | SOURCED | SRC-0010 |
| Category | Scheme | SOURCED | SRC-0001 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector (described as 'a central sector component under Centrally Sponsored scheme') | PARTIAL | SRC-0010 §4 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | Component of PM YASASVI (name as shown on NSP) | SOURCED | SRC-0001 |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | `NOT FOUND` | — | Guideline undated |
| Current Status | Active | SOURCED | SRC-0001 |
| Status Detail | AY 2026-27: open 22-10-2026; student application open till 31-12-2026 | SOURCED | SRC-0001 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P2 | — | — |
| Priority Reasoning | Only students already in schools selected as 'Top Class Schools' | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Social Justice and Empowerment (Backward Classes) | SOURCED | SRC-0010 §4; SRC-0001 |
| Implementing Agency | Ministry of Social Justice and Empowerment with State Governments and NSP | SOURCED | SRC-0010 §4 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | State Government confirms applications online; the Rajasthan department was not identified | PARTIAL | SRC-0010 §3(f) |
| Field-level Authority | School Nodal Officer | SOURCED | SRC-0010 §3(f) |
| Approving / Sanctioning Authority | Automatic allocation from state-wise merit list | SOURCED | SRC-0010 §3(g) |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
To provide premium education to meritorious OBC, EBC and DNT students by funding their education from Class 9 until they complete Class 12 [SRC-0010 §1].

### 3.2 Plain-language summary
OBC, EBC and DNT students in Classes 9–12 at schools selected as 'Top Class Schools', from households earning under ₹2.5 lakh a year, can apply on NSP. Selected students get school fees and hostel fees paid, up to a yearly cap.

### 3.3 Target beneficiaries
OBC/EBC/DNT students already studying in Top Class Schools.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India; state slots based on OBC population data | SOURCED | SRC-0010 §2 |
| Funding pattern | `UNKNOWN` | — | — |
| Annual / application cycle | Slots announced in April each year; payment in one instalment before 15 August | SOURCED | SRC-0010 §3(c), §5(ii) |
| Scale (beneficiaries / budget) | `NOT FOUND` | — | — |

### 3.5 Relationship to other schemes
Cannot be combined with other government schemes for the same items [SRC-0010 §7(iii)]. The college-level counterpart is EDU-CENT-008.

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | social_category | IN | OBC, EBC, DNT | — | Yes | A | SOURCED | SRC-0010 §2 |
| E-02 | annual_family_income (household) | < | 250000 | INR/year | Yes | A | SOURCED | SRC-0010 §2 |
| E-03 | institution_type | = | School identified as a 'Top Class School' (100% pass in Classes 10 and 12; public, aided or private) | — | Yes | A | SOURCED | SRC-0010 §3(a)–(b) |
| E-04 | education_level | IN | Class 9 to Class 12 | — | Yes | A | SOURCED | SRC-0010 §1 |

**Combination logic:** All group A rules; selection on a state-wise merit list per class, boys and girls separately, on previous-class marks; at least 30% for girls [SRC-0010 §3(d), (g)].

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | State Government confirms applications [SRC-0010 §3(f)]; no Rajasthan-specific rule found. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Assistance under another government scheme for the same items | SOURCED | SRC-0010 §7(iii) |

### 4.4 Conditions that cannot be turned into structured rules
Whether the school is a 'Top Class School' depends on a selection committee [SRC-0010 §3(a)]; the list was not found.

### 4.5 Eligibility notes
The scanned guideline (SRC-0010) has poor OCR, but the same text appears in the readable PM YASASVI umbrella guideline (SRC-0022 Part C), which confirms the income limit, slots, 30% girls' reservation and benefit caps.

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Tuition fee, hostel fee and other charges required by the school | Fee waiver | Up to ₹75,000/year (Classes 9–10); up to ₹1,25,000/year (Classes 11–12)  | Annual (one instalment before 15 August) | DBT | SOURCED | SRC-0022 Part C §5–6; SRC-0010 §6(ii) |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | None found | — | — |

### 5.2 Benefit conditions and limits
None stated beyond Section 5.

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Marks of the final exam of the previous class | All | Yes | `NOT FOUND` | School | Entered with the NSP application | SOURCED | SRC-0010 §3(e) |
| D-02 | Bank account details | All | Yes | `NOT FOUND` | Bank | — | SOURCED | SRC-0010 §7(i) |
| D-03 | Other documents (income, caste) | All | `REQUIRES VERIFICATION` | `NOT FOUND` | `NOT FOUND` | Not listed in the guideline; NSP shows no FAQ for this scheme ('not_available.pdf') | UNKNOWN | SRC-0001 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | State Government confirms applications [SRC-0010 §3(f)]; no Rajasthan-specific rule found. | — | — |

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
| C-07 | Social category (OBC/EBC/DNT) | E-01 | E-01 | Yes | Yes |
| C-08 | Name of school (to check the Top Class School list) | E-03 | E-03 | No | Yes |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0010 §3(e) |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0010 §3(e) |
| Through an institution (school, college, hospital) | Partly | School Nodal Officer verifies; State Government confirms | SOURCED | SRC-0010 §3(f) |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0010 §3(e) |

### 8.2 Login / registration prerequisites
NSP One-Time Registration (OTR): an active mobile number, Aadhaar number (or Aadhaar Enrolment ID) and a mobile number linked with Aadhaar, with e-KYC [SRC-0003, Q11–Q12 — stated in the PM-USP CSSS FAQ; assumed to apply across NSP, which needs checking for this scheme]. A savings bank account in the student's name, seeded with Aadhaar, for DBT [SRC-0010 §7(i)].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Ministry | Announce state- and class-wise slots in April | Slots | SOURCED | SRC-0010 §3(c) |
| 2 | Student | Apply on NSP with previous-class marks | Application | SOURCED | SRC-0010 §3(e) |
| 3 | School / State | Verify (school nodal officer) and confirm (State Government) online | Verified | SOURCED | SRC-0010 §3(f) |
| 4 | NSP | Allocate automatically by state-wise merit | Selection | SOURCED | SRC-0010 §3(g) |
| 5 | Ministry | Pay by DBT in one instalment before 15 August | Credit | SOURCED | SRC-0010 §5 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | AY 2026-27: open 22-10-2026; student application till 31-12-2026 | SOURCED | SRC-0001 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | `UNKNOWN` | — | — |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Application status on NSP. Payment tracking was not described in SRC-0010. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
State Government confirms applications [SRC-0010 §3(f)]; no Rajasthan-specific rule found.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains PM YASASVI Top Class School Education using the cited official sources and shows the official links | Official guideline / portal page |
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
| Official portal URL | https://scholarships.gov.in | SOURCED | SRC-0010 §3(e) |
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
| SRC-0001 | NSP : National Scholarship Portal — Schemes On NSP (Central Sector Schemes / Centrally Sponsored Schemes / State Schemes listing) | National Scholarship Portal (site header: Government of India, Ministry of Electronics & Information Technology) | https://scholarships.gov.in/All-Scholarships | Official Portal | NOT APPLICABLE | NOT APPLICABLE | 2026-12-13 | 1, 6, 8.4 |
| SRC-0010 | Central Sector Scheme of Top Class Education in Schools for OBC, EBC and DNT Students (scheme guidelines) | Ministry of Social Justice and Empowerment (Backward Classes Division) (as linked from NSP) | https://scholarships.gov.in/public/schemeGuidelines/3061_G.pdf | Guideline | UNKNOWN | UNKNOWN | 2026-12-13 | 1–8 |
| SRC-0022 | PM Young Achievers Scholarship Award Scheme for Vibrant India for OBCs and Others (PM YASASVI) — umbrella guidelines (2021-22 to 2025-26) | Ministry of Social Justice & Empowerment, Department of Social Justice & Empowerment | https://scholarships.gov.in/public/schemeGuidelines/chandigarh/Pre_matric_OBC_ebc_dnt_202324.pdf | Guideline | UNKNOWN | 2021-22 | 2026-12-13 | 1, 3, 4, 5, 8 |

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
| 2. Responsible Authority | PARTIAL |  |
| 3. Overview | SOURCED |  |
| 4. Eligibility | SOURCED | Confirmed by SRC-0022 |
| 5. Benefits | SOURCED | Confirmed by SRC-0022 |
| 6. Documents | UNKNOWN | No document list |
| 8. Application Process | SOURCED |  |
| 11. Digital Integration | PARTIAL |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 research) | SRC-0001, SRC-0010, SRC-0022 | Claude (researcher) |
| 2026-12-13 | Phase 2 extension: benefit corroborated by the PM YASASVI umbrella guideline (Part C) | SRC-0022 | Claude (researcher) |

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

- The guideline is undated and scanned; check the figures against the original document.
- The Top Class School list (including Rajasthan schools) was not found.
- No FAQ is published on NSP.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes |  |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Yes | SRC-0022 |
| Document list sourced from official sources | No | No document list |
| Application process sourced from official sources | Partial |  |
| At least one current official guideline / notification in the Source Registry | Yes | SRC-0022 (2021-26) |
| Rajasthan variation checked (or confirmed not applicable) | Partial |  |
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
- Find the document list (no FAQ on NSP; guideline silent).
- Find the Top Class School list for Rajasthan.
