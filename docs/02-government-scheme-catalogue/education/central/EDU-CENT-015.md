# EDU-CENT-015 — Pre-Matric Scholarship Scheme for SC Students & Others

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-015` | — | — |
| Official Name (English) | Pre-Matric Scholarship Scheme for SC Students & Others | SOURCED | SRC-0021 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | Pre-Matric Scholarship (SC & Others) | — | — |
| Other Known Names | Merged w.e.f. 2021-22 from (i) Pre-Matric Scholarship for SC Students and (ii) Pre-Matric Scholarship for children of parents engaged in unclean and hazardous occupations | SOURCED | SRC-0021 |
| Category | Scheme | SOURCED | SRC-0001 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Centrally Sponsored | SOURCED | SRC-0021 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None created; Rajasthan pre-matric route not researched in Phase 2 | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Guidelines for 2021-22 to 2025-26 | SOURCED | SRC-0021 |
| Current Status | Active | PARTIAL | SRC-0001 |
| Status Detail | Listed on NSP under Centrally Sponsored Schemes for several States/UTs in AY 2026-27 (Rajasthan not among them); guideline period ended 2025-26 and no continuation order was found | PARTIAL | SRC-0001; SRC-0021 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Covers SC students in Classes IX–X and children of sanitation and hazardous-occupation workers | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Social Justice & Empowerment (Department of Social Justice & Empowerment) | SOURCED | SRC-0021 |
| Implementing Agency | State Governments / UT Administrations | SOURCED | SRC-0021 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `REQUIRES VERIFICATION` | — | See EDU-RAJ-001 (post-matric) / not established (pre-matric) |
| Field-level Authority | School / institution (admission verification) | SOURCED | SRC-0021 |
| Approving / Sanctioning Authority | State/UT of domicile | SOURCED | SRC-0021 |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
To support parents of SC and other disadvantaged children studying at the pre-matric stage, so that participation improves and drop-out is minimised [SRC-0021 §2.1].

### 3.2 Plain-language summary
Two parts. Component 1: SC students in Classes 9–10 from families earning up to ₹2.5 lakh a year. Component 2: children in Classes 1–10, of any caste or religion, whose parents are manual scavengers, tanners and flayers, waste pickers or do hazardous cleaning (no income limit). Students get a yearly allowance (₹3,500 for day scholars; ₹7,000–₹8,000 for hostellers).

### 3.3 Target beneficiaries
SC students in Classes IX–X; children of parents in unclean/hazardous occupations in Classes I–X.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India through States/UTs | SOURCED | SRC-0021 |
| Funding pattern | Centre:State 60:40; 90:10 for NE states, Uttarakhand and Himachal Pradesh; 100% for UTs without legislature | SOURCED | SRC-0021 §8.1 |
| Annual / application cycle | States run an identification campaign each March/April | SOURCED | SRC-0021 §5.2 |
| Scale (beneficiaries / budget) | Scholarships pegged at the highest of the past 3 years | SOURCED | SRC-0021 §8.2 |

### 3.5 Relationship to other schemes
Continues to the Post-Matric Scholarship for SC (EDU-CENT-026).

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | social_category | = | Scheduled Caste (Component 1) | — | Yes | A | SOURCED | SRC-0021 §4.2.1 |
| E-02 | education_level | IN | Class IX, Class X, full-time (Component 1) | — | Yes | A | SOURCED | SRC-0021 §4.2.1 |
| E-03 | annual_family_income (parent/guardian) | ≤ | 250000 | INR/year | Yes | A | SOURCED | SRC-0021 §4.2.1 |
| E-04 | occupation (parent/guardian) | IN | Manual scavenger; tanner & flayer; waste picker; hazardous cleaning (Component 2; any caste/religion; no income ceiling) | — | Yes | B | SOURCED | SRC-0021 §4.2.2 |
| E-05 | education_level | IN | Class I–X, full-time (Component 2) | — | Yes | B | SOURCED | SRC-0021 §4.2.2 |
| E-06 | institution_type | = | Government school or recognised private school with valid UDISE code | — | Yes | A,B | SOURCED | SRC-0021 §3.2 |
| E-07 | nationality | = | Indian | — | Yes | A,B | SOURCED | SRC-0021 §4.1 |

**Combination logic:** Eligible if all group A rules are met (Component 1) OR all group B rules are met (Component 2).

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | Centrally Sponsored: the State/UT of domicile awards the scholarship through its own portal [SRC-0021]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Holding another educational scholarship for Classes I–X (student must choose one) | SOURCED | SRC-0021 §4.3 |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes


---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Consolidated academic allowance — day scholar | Cash | ₹3,500 per year | Annual | DBT | SOURCED | SRC-0021 §6.1 |
| B-02 | Consolidated academic allowance — hosteller | Cash | ₹7,000 per year (Component 1); ₹8,000 per year (Component 2, Classes III–X) | Annual | DBT | SOURCED | SRC-0021 §6.1 |
| B-03 | Extra allowance for students with disabilities | Cash | 10% extra | Annual | DBT | SOURCED | SRC-0021 §6.1(i) |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | Not established in Phase 2 research | — | — |

### 5.2 Benefit conditions and limits
Renewal is automatic on attendance and promotion confirmed by the institution [SRC-0021 §7.3].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Certificate of parent's occupation (Component 2) | Component 2 | Conditional | `NOT FOUND` | District Social Welfare Officer / identified local body officer / State-designated authority | — | SOURCED | SRC-0021 §4.2.2 |
| D-02 | Aadhaar (alternative identity allowed if authentication fails) | All | Yes | Other identity proof | UIDAI | — | SOURCED | SRC-0021 §4.4 |
| D-03 | Disability certificate | Students with disabilities | Conditional | `NOT FOUND` | Government-designated certifying authority | — | SOURCED | SRC-0021 §6.1(i) |
| D-04 | Caste and income certificates | Component 1 | `REQUIRES VERIFICATION` | `NOT FOUND` | `NOT FOUND` | Guideline says verification should be from databases with no document upload; the State's actual practice is unknown | PARTIAL | SRC-0021 (para on portal features) |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | Centrally Sponsored: the State/UT of domicile awards the scholarship through its own portal [SRC-0021]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2. | — | — |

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
| Official online portal | Yes | State scholarship portal (State IT portal sharing data with the Central portal) | SOURCED | SRC-0021 |
| Mobile app | `UNKNOWN` |  | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` |  | — | — |
| Government office (in person) | `UNKNOWN` |  | — | — |
| Through an institution (school, college, hospital) | Yes | School/institution ensures the student applies on the day of admission and verifies admission | SOURCED | SRC-0021 |
| Automatic / no application needed | Partly | Renewals are auto-renewed on attendance and promotion confirmation | SOURCED | SRC-0021 |

### 8.2 Login / registration prerequisites
Aadhaar is the identity document under Section 7 of the Aadhaar Act; alternative identity is allowed if authentication fails [SRC-0021]. Aadhaar-linked bank account encouraged.

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | School | Make the student apply on the State portal on the day of admission | Application | SOURCED | SRC-0021 §7.1 |
| 2 | School | Verify admission on the portal the same day | Verified | SOURCED | SRC-0021 §7.2 |
| 3 | State | Sanction and pay by DBT | Credit | PARTIAL | SRC-0021 |
| 4 | School | Confirm promotion/attendance for auto-renewal | Renewed | SOURCED | SRC-0021 §7.3 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | Set by each State; application on the day of admission | PARTIAL | SRC-0021 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly (auto-renewal on attendance/promotion) | SOURCED | SRC-0021 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Through the State scholarship portal (Rajasthan: see EDU-RAJ-001 for post-matric; not established for pre-matric). JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
Centrally Sponsored: the State/UT of domicile awards the scholarship through its own portal [SRC-0021]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains Pre-Matric Scholarship (SC & Others) using the cited official sources and shows the official links | Official guideline / portal page |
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
| SRC-0021 | Guidelines — Pre-Matric Scholarships Scheme for Scheduled Castes & Others (2021-22 to 2025-26), March 2022 | Ministry of Social Justice & Empowerment, Department of Social Justice & Empowerment | https://scholarships.gov.in/public/schemeGuidelines/Goa/PMS_for_SCs_Scheme_Guidelines.pdf | Guideline | 2022-03 | 2021-22 (rates from 2022-23) | 2026-12-13 | 1–8 |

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
| 1. Basic Information | PARTIAL | Continuation beyond 2025-26 |
| 2. Responsible Authority | PARTIAL |  |
| 3. Overview | SOURCED |  |
| 4. Eligibility | SOURCED |  |
| 5. Benefits | SOURCED |  |
| 6. Documents | PARTIAL |  |
| 8. Application Process | PARTIAL | Rajasthan process pending |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 research) | SRC-0001, SRC-0021 | Claude (researcher) |
| 2026-12-13 | Phase 2 extension: cross-link to EDU-CENT-026 added | — | Claude (researcher) |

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

- The guideline covers 2021-22 to 2025-26; a continuation order was not found.
- The ministry website returned HTTP 503; an NSP-hosted copy was used.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Partial |  |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Partial |  |
| Application process sourced from official sources | Partial |  |
| At least one current official guideline / notification in the Source Registry | Partial | 2021-26 guideline |
| Rajasthan variation checked (or confirmed not applicable) | No | Rajasthan route not fully established |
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
- Rajasthan implementation route not fully established.
- Confirm continuation for 2026-27.
