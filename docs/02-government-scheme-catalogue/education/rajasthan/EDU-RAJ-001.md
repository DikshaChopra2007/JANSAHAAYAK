# EDU-RAJ-001 — Post-Matric Scholarship Schemes for SC/ST/MBC/EBC/OBC/DNT and Mirasi-Bhishti students — Rajasthan implementation (SJED Scholarship Portal)

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-RAJ-001` | — | — |
| Official Name (English) | Post-Matric Scholarship Schemes (SC / ST / MBC / EBC / OBC / DNT / Mirasi & Bhishti community) — as named in the SJED AY 2026-27 order (translated from Hindi) | PARTIAL | SRC-0025 |
| Official Name (Hindi) | उत्तर मैट्रिक छात्रवृत्ति योजनाएं (transliterated from the legacy-font order) | PARTIAL | SRC-0025 |
| Common Name / Acronym | Rajasthan Post-Matric Scholarship (SJE Scholarship) | — | — |
| Other Known Names | Scholarship Scheme (SJED 'About Schemes' list) | SOURCED | SRC-0029 |
| Category | Scheme | SOURCED | SRC-0029 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | State (Rajasthan) | — | — |
| Scheme Type (if Central) | `UNKNOWN` | — | — |
| Linked Central Record | EDU-CENT-013 (PMS-ST); EDU-CENT-017 (PMS OBC/EBC/DNT); central PMS-SC has no record yet | PARTIAL | Linkage inferred from scheme names; the order does not cite central schemes |
| Linked State Record(s) | EDU-RAJ-002 (same portal and order) | — | — |
| Governing Policy / Act | `UNKNOWN` | — | — |
| Launch / Notification Date | `UNKNOWN` | — | — |
| Effective Date | AY 2026-27 order dated 31-07-2026 | SOURCED | SRC-0025 |
| Current Status | Active | SOURCED | SRC-0025; SRC-0026 |
| Status Detail | AY 2026-27 applications open; last date 31-12-2026 | SOURCED | SRC-0026 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P0 | — | — |
| Priority Reasoning | Main post-matric scholarship route for reserved-category students domiciled in Rajasthan | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Social Justice and Empowerment Department (SJED), Government of Rajasthan | SOURCED | SRC-0025 |
| Implementing Agency | SJED, Rajasthan (Director) | SOURCED | SRC-0025 |
| Nature of Authority | State Department | — | — |
| Rajasthan Nodal Department | SJED, Rajasthan | SOURCED | SRC-0025 |
| Field-level Authority | District Office of SJED where the institution is located (Jaipur split into Jaipur City / Jaipur Rural offices) | SOURCED | SRC-0025 para 12 |
| Approving / Sanctioning Authority | District Office of SJED | SOURCED | SRC-0025 para 12 |
| Grievance / Appeal Authority | Concerned District Office of SJED | SOURCED | SRC-0024 |
| Official Helpline | Toll-free 1800-180-6127 | SOURCED | SRC-0024 |
| Official Grievance Channel | helpdesk.scholarship@rajasthan.gov.in | SOURCED | SRC-0024 |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Paperless online post-matric scholarship for Rajasthan-domiciled students of SC, ST, MBC, EBC, OBC, DNT and Mirasi & Bhishti communities studying in recognised institutions in Rajasthan or national-level institutions outside the State (other than Classes 11–12) [SRC-0025].

### 3.2 Plain-language summary
Rajasthan students from SC, ST, MBC, EBC, OBC, DNT or Mirasi-Bhishti communities whose family income is up to ₹2.5 lakh a year apply once a year, paperless, on the SJED scholarship portal after NSP One Time Registration. Documents come from Jan Aadhaar, DigiLocker and Raj e-Vault. Fees shown by the institution in 8 heads are reimbursed with the scholarship.

### 3.3 Target beneficiaries
Rajasthan-domiciled post-matric students of SC/ST/MBC/EBC/OBC/DNT/Mirasi-Bhishti communities.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | Rajasthan domiciles; institutions in Rajasthan, and national-level institutions outside the State | SOURCED | SRC-0025 |
| Funding pattern | FAQ refers to a 60% Aadhaar-based payment and 40% remainder (likely central/state shares; not confirmed) | PARTIAL | SRC-0027 Q4 |
| Annual / application cycle | Annual (order per academic session) | SOURCED | SRC-0025 |
| Scale (beneficiaries / budget) | `NOT FOUND` | — | — |

### 3.5 Relationship to other schemes
Rajasthan delivery route for the centrally sponsored post-matric schemes (EDU-CENT-013, EDU-CENT-017) [linkage PARTIAL]. Same portal as EDU-RAJ-002.

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | social_category | IN | SC; ST; MBC; EBC; OBC; DNT; Mirasi & Bhishti community | — | Yes | A | SOURCED | SRC-0025 para 1(a) |
| E-02 | domicile_state | = | Rajasthan | — | Yes | A | SOURCED | SRC-0025 |
| E-03 | annual_family_income | ≤ | 250000 | INR/year | Yes | A | SOURCED | SRC-0025 para 1(a) |
| E-04 | current_course | = | Post-matric course in a recognised Govt./private institution in Rajasthan, or national/government-level institution outside Rajasthan; excluding Classes 11 and 12 | — | Yes | A | SOURCED | SRC-0025 |
| E-05 | other (institution registered on portal for the session) | = | Yes | — | Yes | A | SOURCED | SRC-0025 para 11 |

**Combination logic:** All group A rules.

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | This is the Rajasthan record. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | No Jan Aadhaar ID or Aadhaar number | SOURCED | SRC-0025 para 6 |
| X-02 | Wrong institution/course/scheme selected (application rejected permanently) | SOURCED | SRC-0025 para 9 |
| X-03 | Missing biometric attendance | SOURCED | SRC-0025 para 10 |
| X-04 | Students of Classes 11–12 | SOURCED | SRC-0025 |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
Other conditions (e.g. two-children limits, course exclusions) follow the central guidelines and were not stated in the Rajasthan order.

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Reimbursement of fees in 8 heads shown by the institution (registration, enrolment, tuition, games, union, library, magazine, examination) | Fee reimbursement | As shown in the fee structure; if not given in full, only the allowance is payable | Annual | DBT | SOURCED | SRC-0025 para 8 |
| B-02 | Maintenance / academic allowance | Cash | `REQUIRES VERIFICATION` | Annual | DBT | PARTIAL | SRC-0025 para 8 (named, rates not given) |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | This is the Rajasthan record. | — | — |

### 5.2 Benefit conditions and limits
Fees not shown in full on the portal cannot be reimbursed later [SRC-0025 para 8].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Aadhaar card | All | Yes | `NOT FOUND` | UIDAI | Fetched from Jan Aadhaar | SOURCED | SRC-0028 item 1 |
| D-02 | Jan Aadhaar card (number entered by student) | All | Yes | `NOT FOUND` | Government of Rajasthan (Jan Aadhaar) | Without Jan Aadhaar ID and Aadhaar the scholarship cannot be sanctioned | SOURCED | SRC-0028 item 2; SRC-0025 para 6 |
| D-03 | Domicile (mool niwas) certificate | All | Yes | `NOT FOUND` | Rajasthan competent authority | Fetched from Jan Aadhaar | SOURCED | SRC-0028 item 3 |
| D-04 | Income certificate | All | Yes | `NOT FOUND` | Rajasthan competent authority | Fetched from Jan Aadhaar | SOURCED | SRC-0028 item 4 |
| D-05 | Caste certificate | Reserved categories | Conditional | `NOT FOUND` | Rajasthan competent authority | Fetched from Jan Aadhaar | SOURCED | SRC-0028 item 5 |
| D-06 | Class 10 mark sheet | All | Yes | `NOT FOUND` | Board | Fetched from DigiLocker or Raj e-Vault | SOURCED | SRC-0028 item 6 |
| D-07 | Mark sheet of last examination passed | All | Yes | `NOT FOUND` | Board/University | Uploaded by student | SOURCED | SRC-0028 item 7 |
| D-08 | Fee receipt | All | Yes | `NOT FOUND` | Institution | Uploaded by student | SOURCED | SRC-0028 item 8 |
| D-09 | Bank account details (Aadhaar-seeded, DBT-enabled, KYC complete, not a minor account) | All | Yes | `NOT FOUND` | Bank | Fetched from Jan Aadhaar | SOURCED | SRC-0028 item 9; SRC-0025 para 7 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | This is the Rajasthan record. | — | — |

### 6.2 Documents that are themselves catalogued services
Income, domicile and caste data come from Jan Aadhaar; mismatches with academic records must be corrected in Jan Aadhaar first [SRC-0025 para 5].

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
| C-07 | Jan Aadhaar ID | Application | D-02 | Yes | Yes |
| C-08 | Social category | E-01 | E-01 | Yes | Yes |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | SJED scholarship portal https://sjmsnew.rajasthan.gov.in/scholarship/ or through Rajasthan SSO | SOURCED | SRC-0025; SRC-0024 |
| Mobile app | Yes | Scholarship app linked from the SJED website (Google Play id com.sjescholarship) | PARTIAL | SRC-0024 (link only; app not examined) |
| Common Service Centre / e-Mitra kiosk | Yes | e-Mitra or cyber café with biometric or face authentication | SOURCED | SRC-0025 para 2 |
| Government office (in person) | No | Help through the District Office of SJED | PARTIAL | SRC-0024 |
| Through an institution (school, college, hospital) | Partly | Institution forwards the application and records biometric attendance | SOURCED | SRC-0025 paras 10–11 |
| Automatic / no application needed | No |  | SOURCED | SRC-0025 |

### 8.2 Login / registration prerequisites
One Time Registration (OTR) on the National Scholarship Portal (https://scholarships.gov.in/otrapplication/#/login-page) or the NSP OTR app is mandatory before applying; e-KYC and face authentication through the NSP OTR and AadhaarFaceRD apps [SRC-0025 para 2]. Rajasthan SSO ID; Jan Aadhaar with up-to-date family income data; Aadhaar-seeded, DBT-enabled bank account [SRC-0025 paras 5–7]. The institution must be registered on the portal with a valid AISHE/regulator code for the session [SRC-0025 para 11].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Complete NSP OTR with e-KYC and face authentication | OTR number | SOURCED | SRC-0025 para 2 |
| 2 | Student | Apply paperless on the SJED portal via SSO / e-Mitra / app; documents are pulled from Jan Aadhaar, Raj e-Vault and DigiLocker; select institution and course carefully | Application | SOURCED | SRC-0025 paras 2, 4, 9 |
| 3 | Institution | Forward the application; student gives Aadhaar-based biometric attendance until disposal | Forwarded | SOURCED | SRC-0025 para 10 |
| 4 | District Office of SJED (district where the institution is) | Examine and sanction | Sanction | SOURCED | SRC-0025 para 12 |
| 5 | SJED | Pay by DBT to the Aadhaar-seeded account | Credit | PARTIAL | SRC-0025 para 7; SRC-0027 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | AY 2026-27: portal opened August 2026 (exact start dates ambiguous in the order); last date for institutes and students extended from 31 Oct 2026 to 31 Dec 2026 | PARTIAL | SRC-0025; SRC-0026 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly | PARTIAL | SRC-0025 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Scholarship Application Status on the SJED website / portal [SRC-0024]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
This is the Rajasthan record.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains the Rajasthan scholarship using the cited official sources and shows the official links | Official guideline / portal page |
| Check eligibility (preliminary) | Answers questions about class/course, marks, income, category and institution | Runs the Section 4 rules and gives a preliminary result with reasons | — |
| Prepare documents | Gathers the listed documents | Gives the Section 6 checklist; flags missing certificates | Certificate-issuing offices (not part of this record) |
| Apply | Applies on the SJED scholarship portal within the window | Gives step-by-step guidance only; does not submit | the SJED scholarship portal |
| Track | Checks status on the SJED scholarship portal / PFMS | Explains how to check the official status | the SJED scholarship portal / PFMS |
| After outcome | Renews each year if eligible | Renewal reminder and grievance guidance (official channels only) | the SJED scholarship portal / official grievance channel |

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
| Official portal URL | https://sjmsnew.rajasthan.gov.in/scholarship/ | SOURCED | SRC-0025 |
| Public API available? | `UNKNOWN` | — | No official API documentation found |
| API documentation URL | `NOT FOUND` | — | — |
| Access conditions | `UNKNOWN` | — | — |
| DigiLocker issued document? | Documents are fetched from Jan Aadhaar, Raj e-Vault and DigiLocker | SOURCED | SRC-0025 para 4; SRC-0028 |
| Open data available? | `UNKNOWN` | — | — |
| Authorised submission possible by JANSAHAYAK? | No | — | No authorisation exists |
| Integration feasibility | Link-out only | — | — |
| Integration notes | `UNKNOWN` | — | — |

> An official portal does not mean an API exists. Mark API fields `UNKNOWN` until there is official evidence.

---

## 12. Official Sources and References

| Source ID | Official Title | Publishing Authority | URL | Document Type | Publication Date | Effective Date | Last Checked | Sections Supported |
|---|---|---|---|---|---|---|---|---|
| SRC-0024 | Scholarship Portal — Social Justice and Empowerment Department, Government of Rajasthan (orders list and helpdesk) | Social Justice and Empowerment Department (SJED), Government of Rajasthan | https://sje.rajasthan.gov.in/Scholarship_Portal.aspx | Official Portal | 2026-12-08 (page 'Last Updated') | NOT APPLICABLE | 2026-12-13 | 2, 8, 11 |
| SRC-0025 | Order: Scholarship portal opening, Academic Session 2026-27 (No. F9(4)Sch/AY 2026-27(2)/04969-9928645; RajKaj Ref 23066445) | Director, Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/siteadmin/Uploads/202608031618291309.pdf | Government Order | 2026-07-31 (digital signature date) | AY 2026-27 | 2026-12-13 | 1, 4, 6–9 |
| SRC-0026 | Order: Extension of last date for institute registration and student applications, AY 2026-27 (listed as Order No. 25169870) | Additional Director (Scholarship), Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/siteadmin/Uploads/202610281148279158.pdf | Government Order | 2026-10-27 (date in portal list) | AY 2026-27 | 2026-12-13 | 8 |
| SRC-0027 | Scholarship Portal — Frequently Asked Questions (FAQs) | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/siteadmin/Uploads/202611051543290110.pdf | FAQ | 2026-07-13 (date in portal list) | UNKNOWN | 2026-12-13 | 8 |
| SRC-0028 | List of documents required to apply under the Scholarship Scheme on the departmental website | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/siteadmin/Uploads/202402061153162134.pdf | Other | 2024-02 (from upload file name; not stated in text) | UNKNOWN | 2026-12-13 | 6 |
| SRC-0029 | About Schemes — Information related to Departmental Schemes (SJED Rajasthan) | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/Default.aspx?PageID=3453 | Official Portal | 2026-12-08 (page 'Last Updated') | NOT APPLICABLE | 2026-12-13 | 1, 11 |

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
| Next review due | Each academic year when the SJED opening order is issued. |
| Review trigger events | ['New SJED order for the session', 'Change in central PMS guidelines'] |

### 13.2 Section-level source check (research)

| Section | Status (SOURCED / PARTIAL / UNVERIFIED / UNKNOWN) | Notes |
|---|---|---|
| 1. Basic Information | PARTIAL | Name translated |
| 2. Responsible Authority | SOURCED |  |
| 3. Overview | SOURCED |  |
| 4. Eligibility | SOURCED |  |
| 5. Benefits | PARTIAL | Rates missing |
| 6. Documents | SOURCED |  |
| 8. Application Process | SOURCED |  |
| 11. Digital Integration | SOURCED |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 research) | SRC-0024, SRC-0025, SRC-0026, SRC-0027, SRC-0028, SRC-0029 | Claude (researcher) |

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

- Orders are in legacy-font Hindi and were transliterated by the researcher; owner should check against the PDF.
- Allowance rates by course group are not stated in the order.
- Separate scheme-wise rules for SC/ST/OBC etc. were not found on the State site.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes |  |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Partial |  |
| Application process sourced from official sources | Yes |  |
| At least one current official guideline / notification in the Source Registry | Yes | AY 2026-27 order |
| Rajasthan variation checked (or confirmed not applicable) | Yes |  |
| No open conflicts that affect eligibility or documents | Yes |  |
| Last source-checked within the review period | Partial | Hindi transliteration |

**Readiness level** (describes research and documentation readiness only):

- `R0 — Catalogued` — name, authority and official portal identified only.
- `R1 — Researched` — most sections filled in; important gaps remain.
- `R2 — Research-complete` — all criteria above met except integration.
- `R3 — Journey-ready` — R2 plus the citizen journey and outputs reviewed.

No readiness level means independent verification or approval. Before a record at any level is used in the production knowledge base, §13.5 must show Independent Verification Status = `Verified`, Approval Status = `Approved` and Approved for Knowledge Base = `Yes`, all set by the project owner.

**Current readiness level:** `R1`

**Blocking issues:**
- Owner independent verification of the Hindi orders.
- Allowance rates.
