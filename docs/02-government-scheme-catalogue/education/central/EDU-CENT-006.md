# EDU-CENT-006 — Central Sector Scholarship of Top Class Education for SC Students

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Research Completed · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-006` | — | — |
| Official Name (English) | Central Sector Scholarship of Top Class Education for SC Students (guideline title: 'Scheme of Top Class Scholarship for SC Students') | SOURCED | SRC-0001; SRC-0008 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | Top Class Education Scheme for SC Students | SOURCED | SRC-0009 |
| Other Known Names | Component of SHREYAS (guideline para 10 refers to 'the scheme of SHREYAS') | PARTIAL | SRC-0008 §10 |
| Category | Scheme | SOURCED | SRC-0001 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector | SOURCED | SRC-0001 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Guidelines applicable from 2025-26 | SOURCED | SRC-0008 |
| Current Status | Active | SOURCED | SRC-0001 |
| Status Detail | AY 2026-27: open 01-06-2026; student application closed on 11-12-2026 (as seen 2026-12-13). Guideline covers FY 2024-25 to 2025-26 for notified institutions | SOURCED | SRC-0001; SRC-0008 §1(b) |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Large benefit for SC students admitted to notified top institutions; several notified institutions are in Rajasthan [SRC-0008 Annexure] | — | — |
| Research Status | Research Completed | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Social Justice and Empowerment, Department of Social Justice and Empowerment | SOURCED | SRC-0008 |
| Implementing Agency | Ministry of Social Justice and Empowerment, through notified institutions and NSP | SOURCED | SRC-0008 §4–5 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `NOT APPLICABLE` | — | Institutes verify directly; no state verification step is described |
| Field-level Authority | Institute (selects and verifies on NSP) | SOURCED | SRC-0008 §5(c) |
| Approving / Sanctioning Authority | Ministry of Social Justice and Empowerment | SOURCED | SRC-0008 §4(d) |
| Grievance / Appeal Authority | Institute Nodal Officer first; NSP helpdesk for technical issues | SOURCED | SRC-0009 Q24 |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | NSP helpdesk (technical issues) | SOURCED | SRC-0009 Q24 |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Recognising and promoting quality education among SC students by providing financial support for studies beyond Class XII in notified institutions [SRC-0008 §1(a)].

### 3.2 Plain-language summary
If you are an SC student whose family earns up to ₹8 lakh a year and you got into a first-year course at a notified top institution (IITs, NITs, IIMs, AIIMS, NLUs and others), you can get full tuition (up to ₹2 lakh a year at private institutions) plus an academic allowance, within the institution's slots.

### 3.3 Target beneficiaries
SC students admitted to the first year of a full-time course in an institution notified under the scheme.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India (notified institutions) | SOURCED | SRC-0008 §1(b) |
| Funding pattern | Funded by the Ministry of Social Justice and Empowerment | SOURCED | SRC-0008 §4(b) |
| Annual / application cycle | Annual NSP window; institute verification by 31 October or as decided by DBT Mission | SOURCED | SRC-0008 §5(c) |
| Scale (beneficiaries / budget) | Overall cap 21,500 for 2021-22 to 2025-26 (4,500 for 2025-26; 1,900 fresh for 2025-26) | SOURCED | SRC-0008 §3(b) |

### 3.5 Relationship to other schemes
Students not covered within slots may apply for the Post-Matric Scholarship for SC (not yet catalogued) [SRC-0008 §2(b)]. Cannot be combined with similar Centre or State scholarships [SRC-0008 §9].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | social_category | = | SC | — | Yes | A | SOURCED | SRC-0008 §2(a) |
| E-02 | annual_family_income (all sources) | ≤ | 800000 | INR/year | Yes | A | SOURCED | SRC-0008 §2(a) |
| E-03 | institution_type | = | Institution notified under the scheme (Annexure-2) | — | Yes | A | SOURCED | SRC-0008 §2(a), §3(c) |
| E-04 | current_course | = | Full-time prescribed course; 1st year for fresh award | — | Yes | A | SOURCED | SRC-0008 §2(a), (c) |
| E-05 | other (rank within institution slots) | within | Top of inter-se merit list up to the slots allotted to the institution | — | Yes | A | SOURCED | SRC-0008 §2(b) |

**Combination logic:** All group A rules. 30% of slots are reserved for SC girls (girls selected on overall merit are not counted in the 30%) [SRC-0008 §2(d)–(e)]. In a tie for the last slot, the lower family income wins [SRC-0008 §2(b)].

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | No Rajasthan-specific rule; the scheme is run by the institution and the Ministry directly. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Third or later sibling in a family (maximum 2 siblings; affidavit required) | SOURCED | SRC-0008 §2(f) |
| X-02 | Students in 2nd/3rd/4th year applying as fresh | SOURCED | SRC-0008 §2(c) |
| X-03 | Availing any similar Centre/State scholarship | SOURCED | SRC-0008 §9 |
| X-04 | Changing institute (scholarship discontinued) | SOURCED | SRC-0009 Q20 |

### 4.4 Conditions that cannot be turned into structured rules
Merit ranking within each institution follows the admission criteria for the course; JANSAHAYAK cannot predict slot allocation.

### 4.5 Eligibility notes
If not promoted, the scholarship is terminated or withheld, and released again once the student is promoted [SRC-0008 §2(g); SRC-0009 Q19].

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Full tuition fee and non-refundable charges | Fee waiver | Full; ceiling ₹2.00 lakh per year for private institutions | Annual | DBT to student (student pays the institute within a month) | SOURCED | SRC-0008 §4(a), (d) |
| B-02 | Academic allowance (living expenses, books, computer etc.) | Cash | ₹86,000 in year 1; ₹41,000 each later year | Annual | DBT | SOURCED | SRC-0008 §4(a), §5(e) |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | None found | — | — |

### 5.2 Benefit conditions and limits
Continues until the course is completed, subject to satisfactory performance [SRC-0008 §1(c)]. The academic allowance is a lump sum, with no vouchers needed [SRC-0008 §5(e)].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Valid SC certificate | All | Yes | `NOT FOUND` | `NOT FOUND` | Upload on NSP | SOURCED | SRC-0008 §5(c); SRC-0009 Q9 |
| D-02 | Income certificate | All | Yes | Salaried parents: employer certificate plus Revenue Officer certificate for other income | Revenue officer not below Tehsildar (self-employed) | Upload on NSP | SOURCED | SRC-0008 §2(a); SRC-0009 Q10 |
| D-03 | Aadhaar and Aadhaar-seeded bank account details | All | Yes | `NOT FOUND` | UIDAI / Bank | — | SOURCED | SRC-0009 Q9, Q13 |
| D-04 | Admission details, admission rank and fee details | All | Yes | `NOT FOUND` | Institution | As prescribed on NSP | SOURCED | SRC-0008 §5(c); SRC-0009 Q9 |
| D-05 | Affidavit: not the third sibling availing the scheme | All | Yes | `NOT FOUND` | Self | Submit to institution | SOURCED | SRC-0008 §2(f) |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | No Rajasthan-specific rule; the scheme is run by the institution and the Ministry directly. | — | — |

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
| C-07 | Social category (SC) | E-01 | E-01 | Yes | Yes |
| C-08 | Number of siblings already availing the scheme | X-01 | X-01 | Yes | Yes |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0008 §5(c); SRC-0009 Q14 |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0008 §5(c); SRC-0009 Q14 |
| Through an institution (school, college, hospital) | Partly | Institute selects eligible students and verifies on NSP | SOURCED | SRC-0008 §5(c) |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0008 §5(c); SRC-0009 Q14 |

### 8.2 Login / registration prerequisites
NSP One-Time Registration (OTR): an active mobile number, Aadhaar number (or Aadhaar Enrolment ID) and a mobile number linked with Aadhaar, with e-KYC [SRC-0003, Q11–Q12 — stated in the PM-USP CSSS FAQ; assumed to apply across NSP, which needs checking for this scheme]. A savings bank account in the student's name, seeded with Aadhaar, for DBT [SRC-0009 Q13].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Citizen | Apply on NSP; upload income and caste certificates, bank details, admission rank and fee details | Application | SOURCED | SRC-0008 §5(c) |
| 2 | Institute | Select eligible students by merit within slots (30% girls) and verify | Forwarded to Ministry | SOURCED | SRC-0008 §5(c) |
| 3 | Ministry | Pay tuition and allowance by DBT | Credit | SOURCED | SRC-0008 §4(d) |
| 4 | Student | Pay the fee to the institute within a month of receiving it | Fee paid | SOURCED | SRC-0008 §4(d) |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | AY 2026-27: open 01-06-2026; student application closed 11-12-2026. Institute verification: by 31 October or as decided by DBT Mission | SOURCED | SRC-0001; SRC-0008 §5(c) |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Each year; verification by the institute confirms promotion | SOURCED | SRC-0008 §5(d) |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Application status on NSP after logging in with the OTR / Application ID. Payment status on the PFMS 'Know Your Payment' page [SRC-0009 Q12]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
None; the process runs through the institution and NSP.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains the Top Class Education Scheme for SC students using the cited official sources and shows the official links | Official guideline / portal page |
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
| Official portal URL | https://scholarships.gov.in | SOURCED | SRC-0009 Q14 |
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
| SRC-0008 | Scheme Guidelines of Scheme of Top Class Scholarship for SC Students (Applicable from 2025-26) | Ministry of Social Justice and Empowerment, Department of Social Justice and Empowerment | https://scholarships.gov.in/public/schemeGuidelines/Top_Class_Education_Scheme_2018.pdf | Guideline | UNKNOWN | AY 2025-26 | 2026-12-13 | 1–8 |
| SRC-0009 | Frequently Asked Questions (FAQs) — Top Class Education Scheme for SC Students | Ministry of Social Justice and Empowerment (as linked from NSP) | https://scholarships.gov.in/public/schemeGuidelines/Top_Class_Education_Scheme_2018_FAQ.pdf | FAQ | UNKNOWN | UNKNOWN | 2026-12-13 | 2, 4, 6, 8 |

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
| CF-01 | Inconsistent conditions in FAQ vs guideline | SRC-0008 §2(g): scholarship 'terminated' on failure, then released once promoted | SRC-0009 Q19: 'withheld until promotion' | No material conflict: both mean no payment while the student has failed, and payment resumes on promotion | Resolved (Phase 2 extension): wording difference only; guideline ('Applicable from 2025-26') wording kept in §5 |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 research) | SRC-0001, SRC-0008, SRC-0009 | Claude (researcher) |
| 2026-12-13 | Phase 2 extension: CF-01 resolved (wording only, no practical difference) | SRC-0008, SRC-0009 | Claude (researcher) |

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

- The guideline names notified institutions for FY 2024-25 to 2025-26; the 2026-27 institution list was not found.
- Rajasthan institutions appear in the annexure, but the list was not extracted in full.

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
| At least one current official guideline / notification in the Source Registry | Yes | Applicable from 2025-26 |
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
- Confirm the institution list for 2026-27.
