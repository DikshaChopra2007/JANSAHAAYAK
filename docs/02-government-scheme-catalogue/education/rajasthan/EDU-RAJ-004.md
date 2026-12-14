# EDU-RAJ-004 — Ambedkar DBT Voucher Yojana

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-RAJ-004` | — | — |
| Official Name (English) | Ambedkar DBT Voucher Yojana | SOURCED | SRC-0044 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | Ambedkar DBT Voucher | — | — |
| Other Known Names | `NOT FOUND` | — | — |
| Category | Scheme | SOURCED | SRC-0044 |
| Sub-type | Accommodation allowance (DBT) | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | State (Rajasthan) | — | — |
| Scheme Type (if Central) | `NOT APPLICABLE` | — | State scheme |
| Linked Central Record | None (State scheme) | — | — |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Order of 01-07-2021 (Budget 2021-22 announcement no. 108) | SOURCED | SRC-0044 |
| Current Status | Active | PARTIAL | SRC-0029 (listed with a live portal link) |
| Status Detail | Listed on the SJED 'About Schemes' page with a live portal (seen 2026-12-13); no 2026-27 notice was found | PARTIAL | SRC-0029 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Support for rural students in district government colleges | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Social Justice and Empowerment Department (SJED), Government of Rajasthan | SOURCED | SRC-0044 |
| Implementing Agency | Social Justice and Empowerment Department (SJED), Government of Rajasthan | SOURCED | SRC-0044 |
| Nature of Authority | State Department | — | — |
| Rajasthan Nodal Department | Social Justice and Empowerment Department (SJED), Government of Rajasthan | SOURCED | SRC-0039 |
| Field-level Authority | District officer of SJED (Joint/Deputy/Assistant Director or District Probation & Social Welfare Officer) | SOURCED | SRC-0039 |
| Approving / Sanctioning Authority | District officer of SJED (Joint/Deputy/Assistant Director or District Probation & Social Welfare Officer) | SOURCED | SRC-0039 |
| Grievance / Appeal Authority | Additional Director (Scholarship & Hostel), SJED | SOURCED | SRC-0039 |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Help for students from outside the city who study in a district-level government college and do not live in a government hostel [SRC-0039 item 9].

### 3.2 Plain-language summary
Rajasthan students from SC, ST, OBC, MBC or EWS groups (the Citizen Charter also lists minority) in a regular UG/PG academic course at a government college at district level, who do not live in that city, whose parents own no house there and who are not in a government hostel, get ₹2,000 a month for up to 10 months a year, for up to five years, by DBT. Income limits: ₹2.5 lakh (SC/ST/MBC), ₹1.5 lakh (OBC), ₹1 lakh (EWS).

### 3.3 Target beneficiaries
Rajasthan-domiciled SC/ST/OBC/MBC/minority/EWS students in district-level government colleges who live away from home and outside government hostels.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | Rajasthan (government colleges at district headquarters) | SOURCED | SRC-0039 |
| Funding pattern | State scheme | PARTIAL | SRC-0039 |
| Annual / application cycle | Academic session | PARTIAL | SRC-0039 |
| Scale (beneficiaries / budget) | FY 2021-22 target 5,000 students (SC 1,500; ST 1,500; OBC 750; MBC 750; EWS 500); later targets not found | SOURCED | SRC-0044 |

### 3.5 Relationship to other schemes
Students in SJED hostels (EDU-RAJ-005) cannot get this benefit [SRC-0039 item 9(8)].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | domicile_state | = | Rajasthan | — | Yes | A | SOURCED | SRC-0039 item 9(1) |
| E-02 | social_category | IN | SC; ST; OBC; MBC; EWS (2021 order); the Citizen Charter also lists minority | — | Yes | A | CONFLICT | SRC-0044; SRC-0039 item 9(2) (CF-01) |
| E-03 | annual_family_income (SC/ST/MBC; charter adds minority) | ≤ | 250000 | INR/year | Yes | A | SOURCED | SRC-0044; SRC-0039 item 9(3) |
| E-04 | annual_family_income (OBC) | ≤ | 150000 | INR/year | Yes | A | SOURCED | SRC-0044; SRC-0039 item 9(3) |
| E-05 | annual_family_income (EWS) | ≤ | 100000 | INR/year | Yes | A | SOURCED | SRC-0044; SRC-0039 item 9(3) |
| E-06 | current_course | = | Regular UG/PG academic course at a government college located at district level | — | Yes | A | SOURCED | SRC-0044; SRC-0039 item 9(4) |
| E-07 | residence | ≠ | Resident of the municipal body (corporation/council/municipality) where the college is | — | Yes | A | SOURCED | SRC-0039 item 9(5) |

**Combination logic:** All group A rules; the income rule that applies depends on the category (E-03 to E-05).

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | Rajasthan State scheme. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Parents/guardian own a house in the city/place of study | SOURCED | SRC-0039 item 9(6) |
| X-02 | Living in a government-run hostel | SOURCED | SRC-0039 item 9(8) |
| X-03 | Benefit beyond five years | SOURCED | SRC-0039 item 9(7) |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
None.

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Voucher amount (accommodation) | Cash | ₹2,000 per month, up to 10 months in an academic session | Paid monthly | DBT | SOURCED | SRC-0044; SRC-0039 item 9(9) |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | Rajasthan State scheme. | — | — |

### 5.2 Benefit conditions and limits
Maximum five years per student [SRC-0039 item 9(7)].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Domicile certificate | All | Yes | `NOT FOUND` | Revenue authority | — | SOURCED | SRC-0044 |
| D-02 | Caste / category certificate | All | Yes | `NOT FOUND` | Competent authority | — | SOURCED | SRC-0044 |
| D-03 | Self-declaration of income | All | Yes | `NOT FOUND` | Applicant | — | SOURCED | SRC-0044 |
| D-04 | Jan Aadhaar / Aadhaar | All | Yes | `NOT FOUND` | Government of Rajasthan / UIDAI | — | SOURCED | SRC-0044 |
| D-05 | Bank account details | All | Yes | `NOT FOUND` | Bank | — | SOURCED | SRC-0044 |
| D-06 | Certificate of regular study from the college | All | Yes | `NOT FOUND` | College | — | SOURCED | SRC-0044 |
| D-07 | Self-attested rent agreement / rent receipt | All | Yes | `NOT FOUND` | Applicant / landlord | — | SOURCED | SRC-0044 |
| D-08 | Mark sheet of the previous examination | All | Yes | `NOT FOUND` | Board / university | — | SOURCED | SRC-0044 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | Rajasthan State scheme. | — | — |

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
| Official online portal | Yes | https://sjmsnew.rajasthan.gov.in/cmanupratiCoaching/ (SSO login) | SOURCED | SRC-0029 |
| Mobile app | `UNKNOWN` |  | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` |  | — | — |
| Government office (in person) | `UNKNOWN` |  | — | — |
| Through an institution (school, college, hospital) | `UNKNOWN` |  | — | — |
| Automatic / no application needed | `UNKNOWN` |  | — | — |

### 8.2 Login / registration prerequisites
Rajasthan SSO ID (https://sso.rajasthan.gov.in) to log in to the SJED portal [SRC-0029 portal link; portal login page seen 2026-12-13].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Apply through e-Mitra or Rajasthan SSO with Jan Aadhaar on the SJED portal | Application | SOURCED | SRC-0044; SRC-0029 portal link |
| 2 | College | Verify and recommend to the departmental district officer | Recommendation | SOURCED | SRC-0044 |
| 3 | Deputy / Assistant Director, SJED (district) | Sanction; dispose within the same financial year | Sanction | SOURCED | SRC-0044; SRC-0039 item 9 |
| 4 | SJED | Pay monthly by DBT | Credit | SOURCED | SRC-0044 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | `NOT FOUND` | — | — |
| Officially published processing time | Within the same financial year after a complete application | SOURCED | SRC-0039 item 9 |
| Renewal cycle | Each academic session, up to five years | PARTIAL | SRC-0039 item 9 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Not stated in the sources reviewed. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
Rajasthan State scheme; see Section 8.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains Ambedkar DBT Voucher using the cited official sources and shows the official links | Official guideline / portal page |
| Check eligibility (preliminary) | Answers questions about class/course, marks, income, category and institution | Runs the Section 4 rules and gives a preliminary result with reasons | — |
| Prepare documents | Gathers the listed documents | Gives the Section 6 checklist; flags missing certificates | Certificate-issuing offices (not part of this record) |
| Apply | Applies on the SJED portal within the window | Gives step-by-step guidance only; does not submit | the SJED portal |
| Track | Checks status on the SJED portal / PFMS | Explains how to check the official status | the SJED portal / PFMS |
| After outcome | Renews each year if eligible | Renewal reminder and grievance guidance (official channels only) | the SJED portal / official grievance channel |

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
| Official portal URL | https://sjmsnew.rajasthan.gov.in/cmanupratiCoaching/ | SOURCED | SRC-0029 |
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
| SRC-0044 | Ambedkar DBT Voucher Yojana — order No. F7(2)(70)/रा.छा./सान्या.अवि./20-21/7328 dated 01-07-2021 (Budget 2021-22 announcement no. 108) | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/siteadmin/Uploads/202107061604065219.pdf | Guideline | 2021-07-01 | FY 2021-22 onward | 2026-12-13 | 1–8 |
| SRC-0039 | नागरिक अधिकार पत्र (Citizen Charter), Social Justice and Empowerment Department, Rajasthan | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/siteadmin/Uploads/202406271148090737.pdf | Citizen Charter | UNKNOWN (not printed; upload path suggests 2024) | UNKNOWN | 2026-12-13 | 1, 2, 4, 5 |
| SRC-0040 | Departmental Schemes/Activities (SJED Rajasthan website) | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/Default.aspx?PageID=2 | Official Portal | UNKNOWN | UNKNOWN | 2026-12-13 | 1, 12 |
| SRC-0029 | About Schemes — Information related to Departmental Schemes (SJED Rajasthan) | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/Default.aspx?PageID=3453 | Official Portal | 2026-12-08 (page 'Last Updated') | NOT APPLICABLE | 2026-12-13 | 1, 8 |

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
| 2. Responsible Authority | SOURCED |  |
| 3. Overview | PARTIAL | CF-01 open |
| 4. Eligibility | SOURCED | 2021 order |
| 5. Benefits | SOURCED |  |
| 6. Documents | SOURCED | 2021 order |
| 8. Application Process | SOURCED | 2021 order |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| CF-01 | Minority students as an eligible group | SRC-0039 (Citizen Charter, undated, c. 2024): minority listed, in the ₹2.5 lakh income group | SRC-0044 (order of 01-07-2021): SC, ST, OBC, MBC and EWS only; no minority category or target | Show the 2021 categories; flag minority | Open: the charter may reflect a later amendment that was not found |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 extension, Batch 4) | SRC-0044, SRC-0039, SRC-0040, SRC-0029 | Claude (researcher) |
| 2026-12-13 | Final gap research: 2021 order read visually; documents, process and targets added; CF-01 (minority category) added, open | SRC-0044 | Claude (researcher) |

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

- Facts are from the SJED Citizen Charter, a legacy-font (Krutidev) PDF converted to Unicode for this research; figures should be checked by a human against the PDF.
- The 2021 order (SRC-0044) is a Hindi image-only scan, read visually and transcribed by hand (no Hindi OCR available); human check recommended.
- Application dates for 2026-27 and later targets were not found.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Partial |  |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Partial | CF-01 |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Yes | 2021 order |
| Application process sourced from official sources | Yes |  |
| At least one current official guideline / notification in the Source Registry | Partial | 2021 order; currency unconfirmed |
| Rajasthan variation checked (or confirmed not applicable) | Yes | State scheme |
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
- Resolve CF-01 (minority) with a later SJED order.
- Find the 2026-27 application notice.
