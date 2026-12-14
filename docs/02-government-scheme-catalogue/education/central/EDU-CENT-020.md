# EDU-CENT-020 — Prime Minister's Scholarship Scheme for the wards of RPF/RPSF (Ministry of Railways)

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Research Completed · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-020` | — | — |
| Official Name (English) | Prime Minister's Scholarship Scheme for the wards of RPF/RPSF (Ministry of Railways) | SOURCED | SRC-0034 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | PMSS (RPF) | — | — |
| Other Known Names | `NOT FOUND` | — | — |
| Category | Scheme | SOURCED | SRC-0034 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central (National Defence Fund) | PARTIAL | SRC-0034 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | AY 2022-23 onwards | SOURCED | SRC-0034 |
| Current Status | Active | SOURCED | SRC-0001 |
| Status Detail | Listed on NSP among Central schemes for AY 2026-27 (as seen on 2026-12-13); scheme-specific dates not captured | SOURCED | SRC-0001 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P2 | — | — |
| Priority Reasoning | Narrow group (RPF/RPSF families), but North Western Railway (Jaipur) has a quota | — | — |
| Research Status | Research Completed | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Railways (Security Directorate, Railway Board) | SOURCED | SRC-0034 |
| Implementing Agency | Railway Board Security Directorate with Zonal Railways / RPSF | SOURCED | SRC-0034 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `NOT APPLICABLE` | — | Central scheme; no Rajasthan department role found |
| Field-level Authority | Institute Nodal Officer; Zonal Nodal Officer | SOURCED | SRC-0034 |
| Approving / Sanctioning Authority | DG/RPF (merit order) | SOURCED | SRC-0034 §5(b) |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
To encourage higher technical and professional education for the dependent wards and widows of ex/serving RPF and RPSF personnel below gazetted rank [SRC-0034 §1].

### 3.2 Plain-language summary
150 scholarships a year (75 for girls) for wards/widows of RPF/RPSF personnel below gazetted rank who join a first professional degree (BE/B.Tech, MBBS, BDS, B.Ed, BBA, BCA, MBA, MCA, B.Pharm, 5-year LLB etc.) with at least 60% in the qualifying exam. Girls get ₹3,000 and boys ₹2,500 a month for the length of the course.

### 3.3 Target beneficiaries
Dependent wards and widows of ex/serving RPF/RPSF personnel below the rank of Gazetted Officer.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India; quotas by Zonal Railway (NWR + Construction: 4) | SOURCED | SRC-0034 §2 |
| Funding pattern | National Defence Fund | SOURCED | SRC-0034 §1 |
| Annual / application cycle | Yearly on NSP | SOURCED | SRC-0034 §10 |
| Scale (beneficiaries / budget) | 150 fresh scholarships a year | SOURCED | SRC-0034 §2 |

### 3.5 Relationship to other schemes
Similar PMSS schemes exist for CAPF/Assam Rifles/State police wards (EDU-CENT-021).

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | parent_occupation | IN | Ex/serving RPF or RPSF personnel below Gazetted rank (ward or widow) | — | Yes | A | SOURCED | SRC-0034 §1 |
| E-02 | current_course | = | First professional degree course recognised by AICTE/MCI/UGC/NCTE etc. (Annexure-I); PG only MBA/MCA; one course only | — | Yes | A | SOURCED | SRC-0034 §3 |
| E-03 | admission_year | = | Regular admission in the current academic year (fresh) | — | Yes | A | SOURCED | SRC-0034 §4 |
| E-04 | qualifying_exam_marks (MEQ: XII / diploma / graduation) | ≥ | 60 | % | Yes | A | SOURCED | SRC-0034 §4, §9 |
| E-05 | other (wards of the same family receiving PMSS) | ≤ | 2 | — | Yes | A | SOURCED | SRC-0034 §4 |
| E-06 | institution_type | = | Institution with AISHE registration; studying in India; not distance learning | — | Yes | A | SOURCED | SRC-0034 §3–4 |

**Combination logic:** All group A rules; if applications exceed slots, preference order Category I (died on duty in encounter/election work) > II (died in service) > III (retired) > IV (serving), then merit, within zonal and gender quotas.

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | No Rajasthan-specific rule. North Western Railway (with Construction) has a quota of 4 fresh scholarships [SRC-0034 §2]. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Study abroad or distance learning | SOURCED | SRC-0034 §3 |
| X-02 | False information (forfeiture and refund) | SOURCED | SRC-0034 §11 |
| X-03 | Failing the current class or discontinuing (no renewal) | SOURCED | SRC-0034 §11 |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
Gender quotas are not interchangeable [SRC-0034 §2].

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Scholarship — female | Cash | ₹3,000 per month | Monthly rate, course duration (2–5 years) | DBT through PFMS | SOURCED | SRC-0034 §5, §7, §12 |
| B-02 | Scholarship — male | Cash | ₹2,500 per month | Monthly rate, course duration (2–5 years) | DBT through PFMS | SOURCED | SRC-0034 §5, §7, §12 |
| B-03 | Personal letter from the Prime Minister | In-kind | For new selections | One-time | — | SOURCED | SRC-0034 §6 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | No Rajasthan-specific rule. North Western Railway (with Construction) has a quota of 4 fresh scholarships [SRC-0034 §2]. | — | — |

### 5.2 Benefit conditions and limits
Renewal yearly on NSP with proof of passing the previous class; failing or discontinuing ends renewal [SRC-0034 §10.3, §11].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Service certificate (Annexure II) from the office of the serving parent | Category IV (serving) | Conditional | `NOT FOUND` | RPF/RPSF office | Upload on NSP | SOURCED | SRC-0034 §10.1 |
| D-02 | PPO / discharge certificate / book | Categories I–III | Conditional | `NOT FOUND` | Railways | Upload on NSP | SOURCED | SRC-0034 §10.1 |
| D-03 | Mark sheet / grade card of the qualifying exam (XII / diploma / graduation) | Fresh | Yes | `NOT FOUND` | Board / University | Scanned upload | SOURCED | SRC-0034 §10.1 |
| D-04 | Latest service certificate and previous-class mark sheet / promotion proof | Renewal | Yes | `NOT FOUND` | RPF office / institution | Scanned upload | SOURCED | SRC-0034 §10.1, §10.3 |
| D-90 | Aadhaar and an Aadhaar-seeded bank account in the student's name (for DBT) | All | Yes | `NOT FOUND` | UIDAI / bank | — | SOURCED | SRC-0034 §12 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | No Rajasthan-specific rule. North Western Railway (with Construction) has a quota of 4 fresh scholarships [SRC-0034 §2]. | — | — |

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
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0034 |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0034 |
| Through an institution (school, college, hospital) | Partly | Institute Nodal Officer (L1), then Zonal Nodal Officer (L2) | SOURCED | SRC-0034 |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0034 |

### 8.2 Login / registration prerequisites
Mobile number with OTP for NSP registration (max two registrations per mobile number); Aadhaar-seeded bank account [SRC-0034 §10, §12].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Register and apply on NSP; upload documents | Application ID | SOURCED | SRC-0034 §10, §14(i) |
| 2 | Institute Nodal Officer | First-level verification | Verified (L1) | SOURCED | SRC-0034 §10.2 |
| 3 | Zonal Nodal Officer (Zonal Railway / RPSF) | Second-level verification of service documents and category | Verified (L2) | SOURCED | SRC-0034 §10.2, §14(iii) |
| 4 | Security Directorate, Railway Board | Prepare merit list by zonal quota; DG/RPF approves | Selection | SOURCED | SRC-0034 §5(b), §14(iv) |
| 5 | Railway Board | Pay by DBT through PFMS | Credit | SOURCED | SRC-0034 §12 |
| 6 | Student | Apply for renewal yearly on NSP | Renewal | SOURCED | SRC-0034 §10.3 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | As notified on NSP each year | PARTIAL | SRC-0001 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly | SOURCED | SRC-0034 §10.3 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Status on NSP with the system-generated registration number and password [SRC-0034 §13(iv)]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
No Rajasthan-specific rule. North Western Railway (with Construction) has a quota of 4 fresh scholarships [SRC-0034 §2].

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains PMSS (RPF) using the cited official sources and shows the official links | Official guideline / portal page |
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
| SRC-0034 | Prime Minister's Scholarship Scheme for RPF (Ministry of Railways): Detailed Guidelines to Fill up On-line Applications (2022-23 and onwards) | Ministry of Railways (Security Directorate, Railway Board) | https://scholarships.gov.in/public/schemeGuidelines/MORB_GL.pdf | Guideline | UNKNOWN | AY 2022-23 onwards | 2026-12-13 | 1–8 |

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
| 1. Basic Information | SOURCED | Listed on NSP for AY 2026-27 |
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
| 2026-12-13 | Record created (Phase 2 extension, Batch 2–3) | SRC-0001, SRC-0034 | Claude (researcher) |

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

- The guideline is for AY 2022-23 onwards; the 2026-27 notification was not read.
- The Hindi part of the bilingual PDF was not read (non-Unicode font).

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
| At least one current official guideline / notification in the Source Registry | Yes |  |
| Rajasthan variation checked (or confirmed not applicable) | Yes | NWR quota noted |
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
