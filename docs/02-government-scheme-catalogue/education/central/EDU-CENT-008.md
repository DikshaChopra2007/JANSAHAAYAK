# EDU-CENT-008 — PM YASASVI Central Sector Scheme of Top Class Education in College for OBC, EBC and DNT Students

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Research Completed · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-008` | — | — |
| Official Name (English) | PM YASASVI Central Sector Scheme of Top Class Education in College for OBC, EBC and DNT Students | SOURCED | SRC-0001 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | PM YASASVI – Top Class College Education | — | — |
| Other Known Names | Central Sector Scheme of Top Class Education in College for OBC, EBC and DNT Students | SOURCED | SRC-0011 |
| Category | Scheme | SOURCED | SRC-0001 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector (100% funded by MoSJE) | SOURCED | SRC-0011 §5(ii) |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | Component of PM YASASVI (name as shown on NSP) | SOURCED | SRC-0001 |
| Launch / Notification Date | Operates in notified institutions for every financial year from 2021-22 | SOURCED | SRC-0011 §2(i) |
| Effective Date | As amended from 2023-24 | SOURCED | SRC-0011 |
| Current Status | Active | SOURCED | SRC-0001 |
| Status Detail | AY 2026-27: open 01-06-2026; student application closed 11-12-2026 | SOURCED | SRC-0001 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Full support for OBC/EBC/DNT students admitted to notified top institutions; large OBC population | — | — |
| Research Status | Research Completed | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Social Justice and Empowerment (Backward Classes Division) | SOURCED | SRC-0011 §7 |
| Implementing Agency | MoSJE through notified institutions and NSP | SOURCED | SRC-0011 §6(ii) |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `NOT APPLICABLE` | — | Institutes verify directly |
| Field-level Authority | Institute (selects and verifies on NSP) | SOURCED | SRC-0011 §6(ii)–(iii) |
| Approving / Sanctioning Authority | MoSJE | SOURCED | SRC-0011 §6(iii) |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
To recognise and promote quality education among OBC, EBC and DNT students by giving full financial support for studies beyond Class XII [SRC-0011 §1].

### 3.2 Plain-language summary
OBC, EBC and DNT students whose family earns up to ₹2.5 lakh a year and who join a notified top institution (IITs, IIMs, AIIMS, NITs and others) can get tuition (up to ₹2 lakh a year at private institutions), ₹3,000 a month for living expenses, ₹5,000 a year for books and a one-time ₹45,000 for a laptop.

### 3.3 Target beneficiaries
OBC, EBC and DNT students admitted to institutions notified under the scheme.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India (notified institutions) | SOURCED | SRC-0011 §2(i) |
| Funding pattern | 100% MoSJE | SOURCED | SRC-0011 §5(ii) |
| Annual / application cycle | Annual NSP window; students must apply every year, including for renewal; institute verification by 31 October or as decided by DBT Mission | SOURCED | SRC-0011 §2(ii), §6(ii) |
| Scale (beneficiaries / budget) | Fresh scholarships capped by the year's budget | SOURCED | SRC-0011 §4(iii) |

### 3.5 Relationship to other schemes
Students admitted beyond the slots may apply for the post-matric scholarship for OBC/EBC/DNT run through the states (not yet catalogued) [SRC-0011 §3(ii)]. The school-level counterpart is EDU-CENT-007.

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | social_category | IN | OBC, EBC, DNT (preference to OBC) | — | Yes | A | SOURCED | SRC-0011 §3(i), (viii) |
| E-02 | annual_family_income (all sources) | ≤ | 250000 | INR/year | Yes | A | SOURCED | SRC-0011 §3(i) |
| E-03 | institution_type | = | Institution notified under the scheme | — | Yes | A | SOURCED | SRC-0011 §3(i), §4 |
| E-04 | current_course | = | Full-time prescribed course (beyond Class XII) | — | Yes | A | SOURCED | SRC-0011 §3(i) |
| E-05 | other (rank within institution slots) | within | Inter-se merit list based on admission criteria | — | Yes | A | SOURCED | SRC-0011 §3(ii) |

**Combination logic:** All group A rules. 30% of slots are for girls [SRC-0011 §3(iv)–(v)]. Unfilled first-year slots may go to students in later years, giving priority to those with more years left [SRC-0011 §3(iii)]. In a tie for the last slot, the lower income wins [SRC-0011 §3(ii)].

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | No Rajasthan-specific rule. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Third or later sibling (maximum 2 siblings; affidavit) | SOURCED | SRC-0011 §3(vi) |
| X-02 | Not promoted to the next semester/class (scholarship terminated) | SOURCED | SRC-0011 §3(vii) |

### 4.4 Conditions that cannot be turned into structured rules
Institution-level merit ranking and slot allocation.

### 4.5 Eligibility notes
Fund 'majorly earmarked for OBC', so OBC students get preference [SRC-0011 §3(viii)].

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Full tuition fee and non-refundable charges | Fee waiver | Full; ceiling ₹2.00 lakh/year at private institutions; ₹3.72 lakh/year at private flying clubs (commercial pilot / type rating) | Annual | DBT to student | SOURCED | SRC-0011 §5(i) |
| B-02 | Living expenses | Cash | ₹3,000 per month | Monthly rate | DBT | SOURCED | SRC-0011 §5(i) |
| B-03 | Books and stationery | Cash | ₹5,000 per year | Annual | DBT | SOURCED | SRC-0011 §5(i) |
| B-04 | Computer/laptop with accessories | Cash | Up to ₹45,000, one time during the course | One-time | DBT | SOURCED | SRC-0011 §5(i) |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | None found | — | — |

### 5.2 Benefit conditions and limits
Payable once the student is admitted and attending classes; the student must pay the fee to the institute within a month [SRC-0011 §5(iii)–(v)].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Income certificate | All | Yes | `NOT FOUND` | `NOT FOUND` | Upload on NSP | SOURCED | SRC-0011 §6(iii) |
| D-02 | Caste certificate (OBC/EBC/DNT) | All | Yes | `NOT FOUND` | `NOT FOUND` | Upload on NSP | SOURCED | SRC-0011 §6(iii) |
| D-03 | Bank account details | All | Yes | `NOT FOUND` | Bank | — | SOURCED | SRC-0011 §6(iii) |
| D-04 | Admission rank and fee details | All | Yes | `NOT FOUND` | Institution | — | SOURCED | SRC-0011 §6(iii) |
| D-05 | Affidavit: not the third sibling | All | Yes | `NOT FOUND` | Self | Submit to institution | SOURCED | SRC-0011 §3(vi) |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | No Rajasthan-specific rule. | — | — |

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
| C-08 | Siblings already availing the scheme | X-01 | X-01 | Yes | Yes |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0011 §6(ii) |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0011 §6(ii) |
| Through an institution (school, college, hospital) | Partly | Institute verifies on NSP within its slots | SOURCED | SRC-0011 §6(ii) |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0011 §6(ii) |

### 8.2 Login / registration prerequisites
NSP One-Time Registration (OTR): an active mobile number, Aadhaar number (or Aadhaar Enrolment ID) and a mobile number linked with Aadhaar, with e-KYC [SRC-0003, Q11–Q12 — stated in the PM-USP CSSS FAQ; assumed to apply across NSP, which needs checking for this scheme]. A savings bank account in the student's name, seeded with Aadhaar, for DBT [SRC-0011 §6(iii)].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Apply on NSP; upload income and caste certificates, bank details, admission rank and fee details | Application | SOURCED | SRC-0011 §6(iii) |
| 2 | Institute | Select by merit within slots and verify (by 31 October or the DBT Mission date) | Forwarded | SOURCED | SRC-0011 §6(ii)–(iii) |
| 3 | MoSJE | Pay by DBT | Credit | SOURCED | SRC-0011 §5(iv) |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | AY 2026-27: open 01-06-2026; student application closed 11-12-2026 | SOURCED | SRC-0001 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Apply every year; verification confirms promotion | SOURCED | SRC-0011 §2(ii), §6(iv) |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Application status on NSP. Payment tracking was not described in SRC-0011 (`REQUIRES VERIFICATION`). JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
None; the process runs through the institution and NSP.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains PM YASASVI Top Class College Education using the cited official sources and shows the official links | Official guideline / portal page |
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
| Official portal URL | https://scholarships.gov.in | SOURCED | SRC-0011 §6(ii) |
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
| SRC-0011 | Central Sector Scheme of Top Class Education in College for OBC, EBC and DNT Students (As amended from 2023-2024) | Ministry of Social Justice and Empowerment (Backward Classes Division) (as linked from NSP) | https://scholarships.gov.in/public/schemeGuidelines/ApprovedmodifieddraftofTopClassCollege.pdf | Guideline | UNKNOWN | 2023-24 | 2026-12-13 | 1–8 |
| SRC-0022 | PM Young Achievers Scholarship Award Scheme for Vibrant India for OBCs and Others (PM YASASVI) — umbrella guidelines (2021-22 to 2025-26) | Ministry of Social Justice & Empowerment, Department of Social Justice & Empowerment | https://scholarships.gov.in/public/schemeGuidelines/chandigarh/Pre_matric_OBC_ebc_dnt_202324.pdf | Guideline | UNKNOWN | 2021-22 | 2026-12-13 | 4, 5 |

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
| 2. Responsible Authority | SOURCED |  |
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
| 2026-12-13 | Record created (Phase 2 research) | SRC-0001, SRC-0011, SRC-0022 | Claude (researcher) |
| 2026-12-13 | Phase 2 extension: guideline content matched against PM YASASVI Part D; readiness R2 | SRC-0022 | Claude (researcher) |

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

- The source file name contains 'Approved modified draft'; the document says 'As amended from 2023-2024'. Its eligibility, slot and benefit rules match the PM YASASVI umbrella guideline (SRC-0022 Part D, 2021-26), so the content is treated as current; the owner may still confirm the file status.
- NSP publishes no FAQ for this scheme.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes |  |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Yes |  |
| Application process sourced from official sources | Yes |  |
| At least one current official guideline / notification in the Source Registry | Yes | Matches SRC-0022 Part D |
| Rajasthan variation checked (or confirmed not applicable) | Yes | Not applicable |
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
