# EDU-CENT-021 — Prime Minister's Scholarship Scheme for wards/widows of CAPFs & Assam Rifles personnel and wards of State/UT Police personnel martyred in terror/Naxal attacks

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-021` | — | — |
| Official Name (English) | Prime Minister's Scholarship Scheme for wards/widows of CAPFs & Assam Rifles personnel and wards of State/UT Police personnel martyred in terror/Naxal attacks | SOURCED | SRC-0041 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | PMSS (MHA) | — | — |
| Other Known Names | myScheme lists two entries: PMSS for wards of CAPFs & Assam Rifles, and PMSS for wards of States/UTs Police personnel (discovery only) | SOURCED | SRC-0041 |
| Category | Scheme | SOURCED | SRC-0041 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central (National Defence Fund) | PARTIAL | SRC-0041 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | `NOT FOUND` | — | — |
| Current Status | Active | SOURCED | SRC-0001 |
| Status Detail | Listed on NSP among Central schemes for AY 2026-27 (as seen on 2026-12-13); scheme-specific dates not captured | SOURCED | SRC-0001 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P2 | — | — |
| Priority Reasoning | Families of police martyrs and CAPF personnel in Rajasthan; narrow group | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Home Affairs | SOURCED | SRC-0041 |
| Implementing Agency | Ministry of Home Affairs (through NSP) | SOURCED | SRC-0041 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `NOT APPLICABLE` | — | Central scheme; no Rajasthan department role found |
| Field-level Authority | Institution (verification) | SOURCED | SRC-0041 |
| Approving / Sanctioning Authority | `NOT FOUND` | — | — |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
To encourage technical and professional education for wards and widows of CAPF and Assam Rifles personnel and wards of State/UT police personnel martyred in terror/Naxal attacks [SRC-0035 Q1].

### 3.2 Plain-language summary
Each year 2,000 fresh scholarships go to wards/widows of CAPF and Assam Rifles personnel and 500 to wards of State/UT police martyred in terror or Naxal attacks, split equally between boys and girls. Students in a first professional degree with at least 60% in the qualifying exam get ₹3,000 (girls) or ₹2,500 (boys) a month for up to 5 years.

### 3.3 Target beneficiaries
Group A: wards/widows of CAPF & Assam Rifles personnel (killed, disabled, gallantry awardees, retired or serving PBOR). Group B: wards of State/UT police personnel martyred in terror/Naxal attacks.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India | SOURCED | SRC-0035 |
| Funding pattern | National Defence Fund | SOURCED | SRC-0035 Q1 |
| Annual / application cycle | Yearly on NSP | SOURCED | SRC-0035 Q8 |
| Scale (beneficiaries / budget) | 2,000 (CAPF & AR) + 500 (State/UT police) fresh scholarships a year | SOURCED | SRC-0035 Q5 |

### 3.5 Relationship to other schemes
Similar to the Railways PMSS (EDU-CENT-020). The AY 2026-27 guideline classes PMSS as a merit-based scholarship: a student may hold one merit-based and one welfare-based scholarship [SRC-0041]; the older FAQ says no other scholarship may be held [SRC-0035 Q14] (see §14 CF-01).

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | parent_occupation | IN | CAPF / Assam Rifles personnel: killed in action or died of service causes; disabled; gallantry awardee; retired or serving PBOR | — | Yes | A | SOURCED | SRC-0035 Q2 |
| E-02 | parent_occupation | = | State/UT police personnel martyred in terror/Naxal attack | — | Yes | B | SOURCED | SRC-0035 Q2 |
| E-03 | current_course | = | First professional degree (Engineering, Medicine, Dental, Veterinary, BBA, BCA, B.Pharma, B.Sc Nursing/Agriculture, MBA, MCA, B.Ed etc.) in an institution approved by the relevant regulator | — | Yes | A,B | SOURCED | SRC-0041; SRC-0035 Q6 |
| E-04 | qualifying_exam_marks (MEQ) | ≥ | 60 | % | Yes | A,B | SOURCED | SRC-0035 Q3 |
| E-05 | other (children of the family receiving PMSS) | ≤ | 2 | — | Yes | A,B | SOURCED | SRC-0035 Q17 |
| E-06 | admission_year | = | First year (or 2nd year by lateral entry) | — | Yes | A,B | SOURCED | SRC-0035 Q16, Q20 |

**Combination logic:** (All group A rules) OR (all group B rules) with E-03 to E-06 shared; selection by category preference, MEQ %, age (older first) and parent's rank (lower first).

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | No Rajasthan-specific rule in the FAQ. For Group B the martyrdom certificate is issued by the State Government [SRC-0035 Q10]; the Rajasthan issuing office was not identified. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Study abroad or in unrecognised institutions | SOURCED | SRC-0035 Q13 |
| X-02 | Holding scholarships beyond one merit-based and one welfare-based (guideline AY 2026-27); FAQ says any other scholarship | CONFLICT | SRC-0041; SRC-0035 Q14 (CF-01) |
| X-05 | Distance-learning courses; diploma or master's courses other than MBA/MCA; BA+B.Ed; integrated ME/M.Tech beyond the initial 3/4 years; wards of civilian employees; already availed PMSS | SOURCED | SRC-0041 |
| X-03 | Change of course/college after selection (cancelled) | SOURCED | SRC-0035 Q19 |
| X-04 | Renewal needs ≥ 50% marks each year | SOURCED | SRC-0035 Q3 |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
None.

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Scholarship — girls | Cash | ₹3,000 per month (paid annually) | Up to 5 years | DBT through PFMS | SOURCED | SRC-0035 Q4, Q11 |
| B-02 | Scholarship — boys | Cash | ₹2,500 per month (paid annually) | Up to 5 years | DBT through PFMS | SOURCED | SRC-0035 Q4, Q11 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | No Rajasthan-specific rule in the FAQ. For Group B the martyrdom certificate is issued by the State Government [SRC-0035 Q10]; the Rajasthan issuing office was not identified. | — | — |

### 5.2 Benefit conditions and limits
Renewal requires passing each year with at least 50%; one year's grace for a late renewal [SRC-0035 Q3, Q20].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Service certificate (Annexure-A) | Wards of serving personnel | Conditional | `NOT FOUND` | Force/unit office | — | SOURCED | SRC-0035 Q10 |
| D-02 | PPO / discharge / death / disability / gallantry award certificate | As applicable | Conditional | `NOT FOUND` | Force / Government | — | SOURCED | SRC-0035 Q10 |
| D-03 | Certificate of martyrdom in terror/Naxal attack | Group B (State/UT police) | Conditional | `NOT FOUND` | State Government | — | SOURCED | SRC-0035 Q10 |
| D-04 | Bonafide certificate from the institution | All | Yes | `NOT FOUND` | Institution | — | SOURCED | SRC-0035 Q10 |
| D-05 | Self-attested MEQ mark sheet | All | Yes | `NOT FOUND` | Board / University | — | SOURCED | SRC-0035 Q10 |
| D-06 | Aadhaar or Aadhaar Enrolment ID (parent's for minors) | All | Yes | `NOT FOUND` | UIDAI | — | SOURCED | SRC-0035 Q9 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | No Rajasthan-specific rule in the FAQ. For Group B the martyrdom certificate is issued by the State Government [SRC-0035 Q10]; the Rajasthan issuing office was not identified. | — | — |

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
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0035 |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0035 |
| Through an institution (school, college, hospital) | Partly | Institute Nodal Officer verifies the application online | SOURCED | SRC-0035 |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0035 |

### 8.2 Login / registration prerequisites
NSP One-Time Registration (OTR): an active mobile number, Aadhaar number (or Aadhaar Enrolment ID) and a mobile number linked with Aadhaar, with e-KYC [SRC-0003, Q11–Q12 — stated in the PM-USP CSSS FAQ; assumed to apply across NSP, which needs checking for this scheme]. A savings bank account in the student's name, seeded with Aadhaar, for DBT [SRC-0035].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Complete NSP One-Time Registration and apply online on NSP (withdrawal allowed until Force/State verification) | Application | SOURCED | SRC-0041; SRC-0035 Q8 |
| 2 | Institute | Verify the application on NSP | Institute verification | SOURCED | SRC-0041 |
| 3 | CAPF / Assam Rifles / State police nodal officer | Verify service details | Force/State verification | SOURCED | SRC-0041 |
| 4 | WARB (MHA) | Prepare the merit list on category preference, MEQ %, age and parent's rank | Selection | SOURCED | SRC-0041; SRC-0035 Q12 |
| 5 | MHA | Pay by DBT through NPCI/PFMS to the Aadhaar-seeded account | Credit | SOURCED | SRC-0041; SRC-0035 Q11 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | AY 2026-27: applications 01-06-2026 to 31-10-2026; institute verification by 15-11-2026; CAPF/AR/State verification by 30-11-2026 | SOURCED | SRC-0041 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly | SOURCED | SRC-0035 Q3 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Application status on NSP after logging in with the OTR / Application ID. Payment status on the PFMS 'Know Your Payment' page [SRC-0035]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
No Rajasthan-specific rule in the FAQ. For Group B the martyrdom certificate is issued by the State Government [SRC-0035 Q10]; the Rajasthan issuing office was not identified.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains PMSS (MHA) using the cited official sources and shows the official links | Official guideline / portal page |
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
| SRC-0035 | Frequently Asked Questions (FAQs) — Prime Minister's Scholarship Scheme (PMSS) for wards of CAPFs, Assam Rifles and State/UT Police | Ministry of Home Affairs | https://scholarships.gov.in/public/FAQ/FAQonPMSSS.pdf | FAQ | UNKNOWN | UNKNOWN | 2026-12-13 | 1–8 |
| SRC-0041 | Prime Minister's Scholarship Scheme (PMSS) for wards/widows of CAPFs & Assam Rifles and wards of State/UT Police personnel martyred in terror/Naxal attacks — Revised Guidelines (Academic Year 2026-2027) | Ministry of Home Affairs (Welfare and Rehabilitation Board) | https://scholarships.gov.in/public/schemeGuidelines/warb/PMSS_Guidelines_1197_3001-2023-24.pdf | Guideline | UNKNOWN (cover names AY 2026-27) | AY 2026-27 | 2026-12-13 | 1–10 |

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
| 1. Basic Information | SOURCED | Listed on NSP; AY 2026-27 guideline |
| 2. Responsible Authority | SOURCED | Guideline |
| 3. Overview | SOURCED | Guideline |
| 4. Eligibility | SOURCED | Guideline; CF-01 resolved |
| 5. Benefits | SOURCED | Guideline |
| 6. Documents | SOURCED | Guideline |
| 8. Application Process | SOURCED | Institute → Force/State → WARB → MHA |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| CF-01 | Holding other scholarships | SRC-0035 Q14 (FAQ, undated): cannot be held with any other scholarship/stipend | SRC-0041 (guideline for AY 2026-27): PMSS is merit-based; one merit-based and one welfare-based scholarship may be held | Follow the AY 2026-27 guideline | Resolved (final gap research): SRC-0041 is the scheme guideline for the current year and the primary document; the FAQ wording is older |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 extension, Batch 2–3) | SRC-0001, SRC-0035, SRC-0041 | Claude (researcher) |
| 2026-12-13 | Final gap research: AY 2026-27 guideline read (OCR + visual, pages 1–10); verification steps and 2026-27 dates added; CF-01 (other scholarships) added and resolved in favour of the guideline | SRC-0041 | Claude (researcher) |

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

- The AY 2026-27 guideline (SRC-0041) is an image-only scan: pages 1–6 were read by English OCR and pages 4 and 7–10 visually; pages 11–18 (rest of the schedule, annexures, Appendix-I course list) were not read. Manual reading — human check recommended.
- The FAQ (SRC-0035) is undated and older than the guideline on other scholarships (CF-01).

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes | SRC-0001; SRC-0041 |
| Responsible authority confirmed from an official source | Yes | Two myScheme entries treated as one scheme with two groups |
| Eligibility written as structured rules with sources | Yes | Guideline |
| Benefits sourced from official sources | Partial | Guideline pages 11–18 unread |
| Document list sourced from official sources | Yes |  |
| Application process sourced from official sources | Yes | CF-01 resolved |
| At least one current official guideline / notification in the Source Registry | Yes | AY 2026-27 guideline |
| Rajasthan variation checked (or confirmed not applicable) | Partial | Rajasthan martyrdom-certificate office not identified |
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
- Read guideline pages 11–18 (Appendix-I course list, Annexure-A service-certificate format, rest of the schedule).
- Human check of the visually read guideline pages.
