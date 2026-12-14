# EDU-CENT-018 — National Scholarship for Post Graduate Studies

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Research Completed · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-018` | — | — |
| Official Name (English) | National Scholarship for Post Graduate Studies | SOURCED | SRC-0031 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | UGC NSPG | — | — |
| Other Known Names | Umbrella scheme merging (i) PG Indira Gandhi Scholarship for Single Girl Child, (ii) PG Scholarship for University Rank Holders, (iii) PG Scholarship for SC/ST students in professional courses, (iv) PG Scholarship for GATE/GPAT (UGC) | SOURCED | SRC-0031 |
| Category | Scheme | SOURCED | SRC-0031 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector (UGC) | PARTIAL | SRC-0031 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Guidelines 2021; Special Note for AY 2026-27 | SOURCED | SRC-0031 |
| Current Status | Active | SOURCED | SRC-0001 |
| Status Detail | Listed on NSP among Central schemes for AY 2026-27 (as seen on 2026-12-13); scheme-specific dates not captured | SOURCED | SRC-0001 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Main merit scholarship for PG students with no income limit; open to Rajasthan students in eligible institutions | — | — |
| Research Status | Research Completed | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | University Grants Commission (UGC) — statutory body under the Ministry of Education | SOURCED | SRC-0031 |
| Implementing Agency | UGC (through NSP) | SOURCED | SRC-0031 |
| Nature of Authority | Statutory Authority | — | — |
| Rajasthan Nodal Department | `NOT APPLICABLE` | — | Central scheme; no Rajasthan department role found |
| Field-level Authority | Institution Nodal Officer (INO) | SOURCED | SRC-0031 |
| Approving / Sanctioning Authority | UGC | SOURCED | SRC-0031 |
| Grievance / Appeal Authority | UGC may take action on wrong information; no appeal route stated | PARTIAL | SRC-0031 Important Note |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Merit scholarships for students pursuing a first postgraduate degree in India [SRC-0031 Introduction].

### 3.2 Plain-language summary
UGC gives 10,000 scholarships a year of ₹15,000 a month (10 months a year, for 2 years) to students in the first year of a regular, full-time first PG degree who are under 30 at admission. There is no income limit. 30% of slots are for women, filled first by single/twin girl children; the rest are by UG merit, split 50:50 between arts-type and science-type streams.

### 3.3 Target beneficiaries
Students admitted to the first year of a first, regular/full-time PG degree in an eligible institution in India.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India | SOURCED | SRC-0031 |
| Funding pattern | Central (UGC) | PARTIAL | SRC-0031 |
| Annual / application cycle | Applications once a year on NSP; results normally November/December | SOURCED | SRC-0031 §2(v), §3(I) |
| Scale (beneficiaries / budget) | 10,000 scholarships a year | SOURCED | SRC-0031; SRC-0032 Q6 |

### 3.5 Relationship to other schemes
Replaces four earlier UGC PG schemes (see Other Known Names) [SRC-0032 Q1]. One scholarship at a time [SRC-0031 §2(iii)].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | current_course | = | First year of first PG degree programme (PG component only for integrated programmes) | — | Yes | A | SOURCED | SRC-0031 §2(i)1–3 |
| E-02 | prior_qualification | = | No PG degree already held | — | Yes | A | SOURCED | SRC-0031 §2(i)1 |
| E-03 | age (at admission to first semester/year of PG) | < | 30 | years | Yes | A | SOURCED | SRC-0031 §2(i)4 |
| E-04 | mode_of_study | = | Regular / full-time (not open, distance, correspondence, private or part-time) | — | Yes | A | SOURCED | SRC-0031 §2(i)5 |
| E-05 | course_recognition | = | PG degree as per UGC Specification of Degrees, 2014 | — | Yes | A | SOURCED | SRC-0031 §2(i)6 |
| E-06 | institution_type | IN | Sec 2(f) university/college; Sec 3 deemed university; fully government-funded degree-awarding institution; Institution of National Importance (NAAC condition not applied for AY 2026-27) | — | Yes | A | SOURCED | SRC-0031 §2(ii) and Special Note |
| E-07 | prior_qualification | = | Recognised UG degree from an institution under UGC Act s.2(f)/s.3/s.22(1) | — | Yes | A | SOURCED | SRC-0031 Introduction |
| E-08 | annual_family_income | = | No income ceiling | — | No | A | SOURCED | SRC-0032 Q11 |

**Combination logic:** All group A rules; selection on all-India UG merit within reservation and stream slots (single/twin girl children fill the women's slots first without merit).

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | No Rajasthan-specific rule. State-level (SNO) verification exists on NSP [SRC-0032 Q17]; the Rajasthan SNO was not identified. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Holding another scholarship/fellowship or a paid appointment (must give one up) | SOURCED | SRC-0031 §2(iii) |
| X-02 | Change of course or institution forfeits the scholarship | SOURCED | SRC-0031 §4(V) |
| X-03 | Not promoted to the next year | SOURCED | SRC-0031 §4(IV) |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
'Single girl child' means the only child in the family; twin or fraternal daughters also count; a daughter with one or more brothers does not [SRC-0031 Introduction note; SRC-0032 Q4]. The institution needs a valid AISHE code to be on NSP [SRC-0031 §2(ii) note].

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Scholarship | Cash | ₹15,000 per month for 10 months a year (₹1,50,000 per year) | Monthly rate, 2 years | DBT through PFMS | SOURCED | SRC-0031 Introduction, §5; SRC-0032 Q7 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | No Rajasthan-specific rule. State-level (SNO) verification exists on NSP [SRC-0032 Q17]; the Rajasthan SNO was not identified. | — | — |

### 5.2 Benefit conditions and limits
Renewed for the second year on successful completion of the first year, good conduct and attendance; a renewal application on NSP is required [SRC-0031 §4; SRC-0032 Q21].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Certificate of caste/category under which the student applied | Students applying under a reserved category | Conditional | `NOT FOUND` | Competent authority | Submitted to the institution, not uploaded on NSP | SOURCED | SRC-0031 §3(III), §3(VII) |
| D-02 | UG (and Class XII) mark sheets | All | Yes | `NOT FOUND` | University / Board | Institution verifies qualifications and marks; Class XII marks used for tie-breaks | SOURCED | SRC-0031 §2(v), §7(VI) |
| D-03 | Proof of admission to first year of PG (institution record) | All | Yes | `NOT FOUND` | Institution | Institution uploads a verification certificate in the prescribed format | SOURCED | SRC-0031 §3(IX), §6 |
| D-90 | Aadhaar and an Aadhaar-seeded bank account in the student's name (for DBT) | All | Yes | `NOT FOUND` | UIDAI / bank | — | SOURCED | SRC-0031 §2(iv), §3(IV) |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | No Rajasthan-specific rule. State-level (SNO) verification exists on NSP [SRC-0032 Q17]; the Rajasthan SNO was not identified. | — | — |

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
| C-07 | Age at PG admission | Age rule | E-03 | No | Yes |
| C-08 | Whether the student is a single/twin girl child | Women's slots | E-08 | No | No |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0031 |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0031 |
| Through an institution (school, college, hospital) | Partly | Institute Nodal Officer verifies and uploads the institution certificate | SOURCED | SRC-0031 |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0031 |

### 8.2 Login / registration prerequisites
NSP One-Time Registration (OTR): an active mobile number, Aadhaar number (or Aadhaar Enrolment ID) and a mobile number linked with Aadhaar, with e-KYC [SRC-0003, Q11–Q12 — stated in the PM-USP CSSS FAQ; assumed to apply across NSP, which needs checking for this scheme]. A savings bank account in the student's name, seeded with Aadhaar, for DBT [SRC-0031].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Apply online on NSP in the yearly window (no documents uploaded by the student) | Application | SOURCED | SRC-0031 §3(I), (III) |
| 2 | Student | Give the institution the documents it asks for | Documents with institution | SOURCED | SRC-0031 §3(III), (VII) |
| 3 | Institution (INO) | Verify eligibility and upload the signed verification certificate on NSP | Verified | SOURCED | SRC-0031 §3(IX) |
| 4 | State Nodal Officer | Second-level verification | Verified | SOURCED | SRC-0032 Q17 |
| 5 | UGC | Prepare merit list; publish results on NSP and UGC website | Result | SOURCED | SRC-0031 §2(v) |
| 6 | UGC | Pay by DBT through PFMS | Credit | SOURCED | SRC-0031 §5 |
| 7 | Student | Apply for renewal in the second year | Renewal | SOURCED | SRC-0031 §4(III) |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | Displayed on NSP each year | SOURCED | SRC-0032 Q19 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly (second year) | SOURCED | SRC-0031 §4 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Application status on NSP after logging in with the OTR / Application ID. Payment status on the PFMS 'Know Your Payment' page [SRC-0031]. Results are also posted at www.ugc.ac.in/notices [SRC-0031 §2(v)]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
No Rajasthan-specific rule. State-level (SNO) verification exists on NSP [SRC-0032 Q17]; the Rajasthan SNO was not identified.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains UGC NSPG using the cited official sources and shows the official links | Official guideline / portal page |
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
| SRC-0001 | NSP : National Scholarship Portal — Schemes On NSP (Central Sector Schemes / Centrally Sponsored Schemes / State Schemes listing) | National Scholarship Portal (site header: Government of India, Ministry of Electronics & Information Technology) | https://scholarships.gov.in/All-Scholarships | Official Portal | NOT APPLICABLE | NOT APPLICABLE | 2026-12-13 | 1, 8.4 |
| SRC-0031 | Guidelines for National Scholarship for Postgraduate Studies (2021), with Special Note for AY 2026-27 | University Grants Commission (UGC) | https://scholarships.gov.in/public/schemeGuidelines/Guidelines_NATIONAL_SCHOLARSHIP_FOR_POSTGRADUATE_STUDIES_UGC_2324.pdf | Guideline | 2021 | Guideline 2021; Special Note applies the 2025-26 HEI eligibility to AY 2026-27 | 2026-12-13 | 1–8 |
| SRC-0032 | FAQs for National Scholarship for Postgraduate Studies | University Grants Commission (UGC) | https://scholarships.gov.in/public/FAQ/FAQ_NSPG.pdf | FAQ | UNKNOWN | UNKNOWN | 2026-12-13 | 1, 4, 5, 8 |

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
| 6. Documents | SOURCED | Institution may ask for more |
| 8. Application Process | SOURCED |  |
| 11. Digital Integration | PARTIAL |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 extension, Batch 2–3) | SRC-0001, SRC-0031, SRC-0032 | Claude (researcher) |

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

- The guideline is dated 2021; the AY 2026-27 Special Note changes only the institution eligibility.
- Institutions may ask for further certificates or affidavits; the guideline does not list them [SRC-0031 §3(VII)].
- The four merged schemes still appear as separate entries on myScheme (discovery only); NSPG replaces them [SRC-0032 Q1].

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes | SRC-0001 |
| Responsible authority confirmed from an official source | Yes | Merged schemes recorded as superseded, no duplicates |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Yes |  |
| Application process sourced from official sources | Yes |  |
| At least one current official guideline / notification in the Source Registry | Yes | All sources registered |
| Rajasthan variation checked (or confirmed not applicable) | Yes | No Rajasthan variation |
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
