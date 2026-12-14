# EDU-CENT-028 — ICAR National Talent Scholarship (NTS-UG and NTS-PG)

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-028` | — | — |
| Official Name (English) | ICAR National Talent Scholarship (NTS-UG and NTS-PG) | SOURCED | SRC-0048 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | ICAR NTS | — | — |
| Other Known Names | Listed on NSP as two schemes: 'ICAR National Talent Scholarship (NTS-UG)' and '(NTS-PG)' (merit-based) | SOURCED | SRC-0048 |
| Category | Scheme | SOURCED | SRC-0048 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector | PARTIAL | SRC-0048 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Guideline of 2016 | SOURCED | SRC-0048 |
| Current Status | Active | SOURCED | SRC-0001 |
| Status Detail | Open on NSP for AY 2026-27 from 01-06-2026 (seen 2026-12-13) for both NTS-UG and NTS-PG | SOURCED | SRC-0001 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P2 | — | — |
| Priority Reasoning | Rajasthan students going to agricultural universities in other States, and vice versa; narrow group | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Indian Council of Agricultural Research (ICAR), Department of Agricultural Research and Education (DARE) | SOURCED | SRC-0048 |
| Implementing Agency | Agricultural Universities under the ICAR-AU system (Head of the University/College disburses) | SOURCED | SRC-0048 |
| Nature of Authority | Central autonomous body (under DARE, Ministry of Agriculture & Farmers Welfare) | — | — |
| Rajasthan Nodal Department | `NOT APPLICABLE` | — | Central scheme |
| Field-level Authority | Institution (verification) | SOURCED | SRC-0048 |
| Approving / Sanctioning Authority | `NOT FOUND` | — | — |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
To support students who take an agricultural degree in a State other than their own through the ICAR all-India quota [SRC-0046 §1; SRC-0048 Q2].

### 3.2 Plain-language summary
Students admitted through the ICAR all-India quota to an agricultural university outside their home State get a monthly scholarship for the whole degree: ₹3,000 a month for a Bachelor's (admitted through CUET (ICAR-UG)) and ₹5,000 a month for a Master's (admitted through the ICAR AIEE), per the NSP FAQs. They must keep an OGPA of at least 7.00/10 (6.50 for SC/ST). No separate application is needed. The 2016 guideline gives lower amounts (see conflict CF-01).

### 3.3 Target beneficiaries
Students admitted to Bachelor's (group A) or Master's (group B) programmes in agriculture and allied subjects through ICAR all-India quota seats, in a State other than their State of domicile.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India (ICAR-AU system) | SOURCED | SRC-0048 |
| Funding pattern | ICAR (Central) | PARTIAL | SRC-0046 §1 |
| Annual / application cycle | Yearly on NSP | SOURCED | SRC-0001 |
| Scale (beneficiaries / budget) | All students who meet the non-domicile condition | SOURCED | SRC-0048 Q6; SRC-0049 Q6 |

### 3.5 Relationship to other schemes
Separate from ICAR fellowships for post-graduate studies (EDU-CENT-029). The 2016 guideline bars any other scholarship during UG study [SRC-0046 §3].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | admission_route | = | CUET (ICAR-UG) under ICAR All India Quota seats | — | Yes | A | SOURCED | SRC-0048 Q2, Q5 |
| E-02 | current_course | = | Bachelor's degree programme at an Agricultural University in the ICAR-AU system | — | Yes | A | SOURCED | SRC-0048 Q2 |
| E-03 | admission_route | = | ICAR All India Entrance Examination (AIEE) under ICAR All India Quota seats | — | Yes | B | SOURCED | SRC-0049 Q2, Q5 |
| E-04 | current_course | = | Master's degree programme at an Agricultural University in the ICAR-AU system | — | Yes | B | SOURCED | SRC-0049 Q2 |
| E-05 | institution_state | ≠ | State of domicile | — | Yes | A,B | SOURCED | SRC-0048 Q1; SRC-0049 Q1; SRC-0046 §3 |
| E-06 | academic_performance (to continue) | ≥ | OGPA/CGPA 7.00/10 (6.50/10 for SC/ST) | — | Yes | A,B | SOURCED | SRC-0048 Q4; SRC-0049 Q4; SRC-0046 §5 |

**Combination logic:** (All group A rules) OR (all group B rules), each with E-05 and E-06.

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | No Rajasthan-specific rule. A Rajasthan-domiciled student qualifies only when studying outside Rajasthan. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Admission through a State agricultural university's own entrance test | SOURCED | SRC-0048 Q5; SRC-0049 Q5 |
| X-02 | Holding another scholarship; part-time job; absence without permission or taking part in strikes; changing the allotted subject; leaving within a month of admission | SOURCED | SRC-0046 §3 |
| X-03 | Failing any paper, missing the regular examination, or OGPA below the minimum at the end of the first year (no relaxation) | SOURCED | SRC-0046 §5 |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
None.

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | NTS-UG | Cash | ₹3,000 per month (FAQ); ₹2,000 per month in the 2016 guideline | Whole degree programme | DBT through the university | CONFLICT | SRC-0048 Q3; SRC-0046 §1 (CF-01) |
| B-02 | NTS-PG | Cash | ₹5,000 per month (FAQ); ₹3,000 per month in the 2016 guideline | Whole degree programme | DBT through the university | CONFLICT | SRC-0049 Q3; SRC-0046 §1 (CF-01) |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | No Rajasthan-specific rule. A Rajasthan-domiciled student qualifies only when studying outside Rajasthan. | — | — |

### 5.2 Benefit conditions and limits
ICAR pays the college/university 12 months in advance; the student is paid monthly through the university by DBT, not directly by ICAR [SRC-0046 §4–5].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | ICAR award letter | All | May be required | `NOT FOUND` | ICAR | Upload on NSP | SOURCED | SRC-0048 Q8; SRC-0049 Q8 |
| D-90 | Aadhaar and an Aadhaar-seeded bank account in the student's name (for DBT) | All | Yes | `NOT FOUND` | UIDAI / bank | — | SOURCED | SRC-0046 §4 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | No Rajasthan-specific rule. A Rajasthan-domiciled student qualifies only when studying outside Rajasthan. | — | — |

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
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0001 |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0001 |
| Through an institution (school, college, hospital) | Partly | Institute Nodal Officer verifies the application online | SOURCED | SRC-0001 |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0001 |

### 8.2 Login / registration prerequisites
NSP One-Time Registration (OTR): an active mobile number, Aadhaar number (or Aadhaar Enrolment ID) and a mobile number linked with Aadhaar, with e-KYC [SRC-0003, Q11–Q12 — stated in the PM-USP CSSS FAQ; assumed to apply across NSP, which needs checking for this scheme]. A savings bank account in the student's name, seeded with Aadhaar, for DBT [SRC-0001].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Get admission through CUET (ICAR-UG) or ICAR AIEE under all-India quota in a non-domicile State (no separate application) | Admission | SOURCED | SRC-0048 Q7; SRC-0049 Q7 |
| 2 | Student | Complete NSP formalities if asked (award letter) | NSP record | PARTIAL | SRC-0001; SRC-0048 Q8 |
| 3 | Institute | Verify on NSP | Institute verification | SOURCED | SRC-0001 (institute verification window listed) |
| 4 | University | Pay monthly by DBT after verifying documents | Credit | SOURCED | SRC-0046 §4 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | NSP AY 2026-27: open from 01-06-2026; institute verification till 15-01-2027; DNO/SNO/MNO verification till 31-01-2027 (as listed for NTS-UG) | SOURCED | SRC-0001 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly, subject to OGPA | SOURCED | SRC-0046 §2 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Application status on NSP after logging in with the OTR / Application ID. Payment status on the PFMS 'Know Your Payment' page [SRC-0001]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
No Rajasthan-specific rule. A Rajasthan-domiciled student qualifies only when studying outside Rajasthan.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains ICAR NTS using the cited official sources and shows the official links | Official guideline / portal page |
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
| Official portal URL | https://scholarships.gov.in | SOURCED | SRC-0001 |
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
| SRC-0046 | Guidelines for National Talent Scholarship (2016) — ICAR | Indian Council of Agricultural Research (Agricultural Education Division), DARE | https://scholarships.gov.in/public/schemeGuidelines/GuidelinesforICAR_NTS_Scholarship_3103_3104.pdf | Guideline | 2016 | 2016 | 2026-12-13 | 1–5 |
| SRC-0048 | Frequently Asked Questions on ICAR NTS-UG Scholarship | Indian Council of Agricultural Research | https://scholarships.gov.in/public/FAQ/FAQsforICAR_NTS-UG_3103.pdf | FAQ | UNKNOWN | UNKNOWN | 2026-12-13 | 1–6 |
| SRC-0049 | Frequently Asked Questions on ICAR NTS-PG Scholarship | Indian Council of Agricultural Research | https://scholarships.gov.in/public/FAQ/FAQsforICAR_NTS-PG_3104.pdf | FAQ | UNKNOWN | UNKNOWN | 2026-12-13 | 1–6 |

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
| 1. Basic Information | SOURCED | Open on NSP 2026-27 |
| 2. Responsible Authority | SOURCED |  |
| 3. Overview | SOURCED |  |
| 4. Eligibility | PARTIAL | Amount CF-01 |
| 5. Benefits | PARTIAL | Award letter only |
| 6. Documents | SOURCED |  |
| 8. Application Process | PARTIAL | NSP steps partly inferred from listing |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| CF-01 | Scholarship amount | SRC-0046 (guideline 2016): ₹2,000/month (UG), ₹3,000/month (PG) | SRC-0048, SRC-0049 (NSP FAQs, undated): ₹3,000/month (UG), ₹5,000/month (PG) | Show the FAQ amounts with the 2016 figures | Open: the FAQs are probably later but are undated; no revision order was found |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 extension, final gap research) | SRC-0001, SRC-0046, SRC-0048, SRC-0049 | Claude (researcher) |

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

- The 2016 guideline is a scan with a noisy text layer.
- The FAQs are undated; the amount conflict CF-01 is open.
- Number of awards is not capped (all eligible students), per the FAQs.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes | SRC-0001 |
| Responsible authority confirmed from an official source | Yes | UG and PG in one record (same guideline and rules) |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Partial | CF-01 |
| Document list sourced from official sources | Partial |  |
| Application process sourced from official sources | Partial |  |
| At least one current official guideline / notification in the Source Registry | Partial | 2016 guideline; undated FAQs |
| Rajasthan variation checked (or confirmed not applicable) | Yes | Not applicable |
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
- Find the ICAR order revising NTS amounts (to resolve CF-01).
