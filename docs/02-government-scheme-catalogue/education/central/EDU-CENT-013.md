# EDU-CENT-013 — Post Matric Scholarship for Scheduled Tribe Students

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-013` | — | — |
| Official Name (English) | Post Matric Scholarship (PMS) for ST students | SOURCED | SRC-0018; SRC-0016 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | PMS-ST | — | — |
| Other Known Names | Umbrella Scheme for Education of ST Children – Post Matric Scholarship (name on NSP for some states) | SOURCED | SRC-0001 |
| Category | Scheme | SOURCED | SRC-0001 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Centrally Sponsored | SOURCED | SRC-0018 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | EDU-RAJ-001 (Rajasthan post-matric scholarship, SJED portal) | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | Introduced 1944-45 | SOURCED | SRC-0018 |
| Effective Date | Last revision w.e.f. 01.04.2013 per the NSP-hosted summary; newer guideline exists but could not be fetched | PARTIAL | SRC-0018; SRC-0016 |
| Current Status | Active | SOURCED | SRC-0016 |
| Status Detail | Described on the Ministry page; listed on NSP for several states in AY 2026-27 | SOURCED | SRC-0016; SRC-0001 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P0 | — | — |
| Priority Reasoning | Main post-matric support for ST students; large Rajasthan ST population | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Tribal Affairs | SOURCED | SRC-0016 |
| Implementing Agency | State Governments and UT Administrations | SOURCED | SRC-0018 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `REQUIRES VERIFICATION` | — | See EDU-RAJ-001 (post-matric) / not established (pre-matric) |
| Field-level Authority | `UNKNOWN` | — | — |
| Approving / Sanctioning Authority | State/UT to which the applicant belongs | SOURCED | SRC-0018 |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Financial assistance to ST students at the post-matriculation or post-secondary stage [SRC-0018].

### 3.2 Plain-language summary
ST students who have passed Class 10 and study any recognised post-matric course (including by correspondence), from families earning up to ₹2.5 lakh a year, get their compulsory fees paid plus a monthly maintenance allowance that depends on the course group. The home state gives the award.

### 3.3 Target beneficiaries
ST students in recognised post-matric courses.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India, through States/UTs | SOURCED | SRC-0018 |
| Funding pattern | 100% central assistance over and above the states' committed liability (per the 2013 summary) | PARTIAL | SRC-0018 |
| Annual / application cycle | `UNKNOWN` | — | — |
| Scale (beneficiaries / budget) | `NOT FOUND` | — | — |

### 3.5 Relationship to other schemes
Students admitted to institutions notified under the ST National Scholarship (EDU-CENT-014) are not eligible for PMS-ST [SRC-0019 Part-B §2.3]. No other scholarship or stipend can be held [SRC-0018].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | social_category | = | ST | — | Yes | A | SOURCED | SRC-0018 |
| E-02 | education_level | ≥ | Passed matriculation (Class X) or higher | — | Yes | A | SOURCED | SRC-0018 |
| E-03 | current_course | = | Recognised post-matric / post-secondary course in a recognised institution (correspondence allowed) | — | Yes | A | SOURCED | SRC-0018 |
| E-04 | annual_family_income (parents/guardians, all sources) | ≤ | 250000 | INR/year | Yes | A | PARTIAL | SRC-0018 (2013-era summary) |

**Combination logic:** All group A rules. All children of the same parents are eligible [SRC-0018].

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | Centrally Sponsored: the State/UT to which the student belongs awards the scholarship through its own online platform or NSP [SRC-0017 §3.1, §4(I); SRC-0016]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Certain training courses (aircraft maintenance engineer, private pilot licence, etc.) | SOURCED | SRC-0018 |
| X-02 | Holding any other scholarship/stipend | SOURCED | SRC-0018 |
| X-03 | Received government-funded coaching at a pre-examination training centre | SOURCED | SRC-0018 |
| X-04 | Admitted to an institution notified under the ST National Scholarship | SOURCED | SRC-0019 Part-B §2.3 |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
The full current guideline (tribal.nic.in, file dated 13-05-2023 by its name) could not be fetched; the rules here come from an older summary and may be out of date.

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Compulsory non-refundable fees (enrolment, tuition, games, union, library, magazine, medical exam etc.) | Fee waiver | As charged, subject to limits fixed by the State | Annual | `UNKNOWN` | PARTIAL | SRC-0018; SRC-0016 |
| B-02 | Maintenance allowance (Group I–IV) | Cash | ₹230–₹1,200 per month depending on course group and hosteller/day scholar | Monthly | `UNKNOWN` | PARTIAL | SRC-0016; SRC-0018 |
| B-03 | Study tour, thesis typing and printing charges | Cash | Up to ₹1,600 per year each | Annual | `UNKNOWN` | PARTIAL | SRC-0018 |
| B-04 | Books allowance for correspondence students | Cash | ₹1,200 per year | Annual | `UNKNOWN` | PARTIAL | SRC-0018 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | Not established in Phase 2 research | — | — |

### 5.2 Benefit conditions and limits
Studies in India only [SRC-0018].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Documents for application | All | `REQUIRES VERIFICATION` | `NOT FOUND` | `NOT FOUND` | Not listed in the summary; set by the State | UNKNOWN | SRC-0018 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | Centrally Sponsored: the State/UT to which the student belongs awards the scholarship through its own online platform or NSP [SRC-0017 §3.1, §4(I); SRC-0016]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2. | — | — |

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
| C-07 | Social category (ST) | E-01 | E-01 | Yes | Yes |
| C-08 | Course group and hosteller/day scholar | Benefit rate | B-02 | No | Yes |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | State/UT portal or NSP | SOURCED | SRC-0016 |
| Mobile app | `UNKNOWN` |  | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` |  | — | — |
| Government office (in person) | `UNKNOWN` |  | — | — |
| Through an institution (school, college, hospital) | `UNKNOWN` |  | — | — |
| Automatic / no application needed | No |  | PARTIAL | SRC-0016 |

### 8.2 Login / registration prerequisites
Set by the State/UT portal (Rajasthan: see EDU-RAJ-001 for post-matric; not established for pre-matric).

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Apply on the domicile State's portal (or NSP where the State uses NSP) | Application | SOURCED | SRC-0016 |
| 2 | State | Verify eligibility and pay by DBT | Credit | SOURCED | SRC-0016 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | Set by each State | PARTIAL | SRC-0016 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | `UNKNOWN` | — | — |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Through the State portal (Rajasthan: see EDU-RAJ-001 for post-matric; not established for pre-matric). JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
Centrally Sponsored: the State/UT to which the student belongs awards the scholarship through its own online platform or NSP [SRC-0017 §3.1, §4(I); SRC-0016]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains the Post-Matric Scholarship for ST students using the cited official sources and shows the official links | Official guideline / portal page |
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
| Official portal URL | State portal (Rajasthan: see EDU-RAJ-001 for post-matric; not established for pre-matric); Ministry DBT portal https://dbttribal.gov.in/ is linked from the Ministry page | PARTIAL | SRC-0016 |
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
| SRC-0016 | Scholarship & DBT — Ministry of Tribal Affairs | Ministry of Tribal Affairs | https://tribal.nic.in/Scholarship.aspx | Official Portal | NOT APPLICABLE | NOT APPLICABLE | 2026-12-13 | 1, 3, 5, 8 |
| SRC-0018 | Post Matric Scholarship (PMS) for ST students (scheme summary) | Ministry of Tribal Affairs (as hosted on NSP) | https://scholarships.gov.in/public/schemeGuidelines/EDUPostMatricScholarshipPMSforSTstudents.pdf | Other | UNKNOWN | 2013-04-01 (last revision stated) | 2026-12-13 | 1–5 |
| SRC-0019 | Guidelines — National Fellowship & Scholarship for Higher Education of Scheduled Tribe Students [Central Sector Scheme] 2021-22 to 2025-26 | Ministry of Tribal Affairs | https://scholarships.gov.in/public/schemeGuidelines/tribalfellowshipguideline.pdf | Guideline | UNKNOWN | 2021-22 | 2026-12-13 | 3.5, 4.3 |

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
| 4. Eligibility | PARTIAL | 2013 summary |
| 5. Benefits | PARTIAL |  |
| 6. Documents | UNKNOWN |  |
| 8. Application Process | PARTIAL |  |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 research) | SRC-0001, SRC-0016, SRC-0018, SRC-0019 | Claude (researcher) |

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

- The current guideline could not be fetched (TLS error on tribal.nic.in); the 2013-era summary is the main source.
- Document list, timelines and Rajasthan process are pending.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes |  |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Partial |  |
| Benefits sourced from official sources | Partial |  |
| Document list sourced from official sources | No |  |
| Application process sourced from official sources | Partial |  |
| At least one current official guideline / notification in the Source Registry | No | Only a 2013 summary |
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
- Get the current guideline from tribal.nic.in (owner may download it in a browser).
- Rajasthan scheme-specific rules not confirmed (see EDU-RAJ-001).
