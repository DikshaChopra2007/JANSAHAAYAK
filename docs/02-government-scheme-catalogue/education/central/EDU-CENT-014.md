# EDU-CENT-014 — National Fellowship and Scholarship for Higher Education of ST Students — Scholarship (formerly Top Class Education for ST Students)

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Research Completed · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-014` | — | — |
| Official Name (English) | National Fellowship and Scholarship for Higher Education of ST Students – Scholarship (Formally Top Class Education for Schedule Tribe Students) | SOURCED | SRC-0001 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | National Scholarship (Top Class) for ST students | SOURCED | SRC-0016 |
| Other Known Names | Top Class Scholarship Scheme (ST) | SOURCED | SRC-0020 |
| Category | Scheme | SOURCED | SRC-0001 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector (fully funded by Ministry of Tribal Affairs) | SOURCED | SRC-0019 Part-B §2 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Guidelines for 2021-22 to 2025-26 | SOURCED | SRC-0019 |
| Current Status | Active | SOURCED | SRC-0001 |
| Status Detail | AY 2026-27: open 01-06-2026; student application till 31-12-2026 | SOURCED | SRC-0001 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P2 | — | — |
| Priority Reasoning | Targets ST students admitted to notified premier institutes | — | — |
| Research Status | Research Completed | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Tribal Affairs | SOURCED | SRC-0019 |
| Implementing Agency | Ministry of Tribal Affairs through NSP | SOURCED | SRC-0019 Part-B §3.1 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `NOT APPLICABLE` | — | Institute and Ministry verify |
| Field-level Authority | Institute | SOURCED | SRC-0019 Part-B §2.4 |
| Approving / Sanctioning Authority | Ministry of Tribal Affairs | SOURCED | SRC-0019 Part-B §2.4 |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
To encourage meritorious ST students to pursue graduate and post-graduate courses in premier institutes identified by the Ministry [SRC-0019 Part-B §1].

### 3.2 Plain-language summary
ST students admitted on merit to a premier institute notified by the Ministry of Tribal Affairs, from families earning up to ₹6 lakh a year, get full fees (up to ₹2.5 lakh a year at private institutes), ₹3,000 a month, ₹5,000 a year for books and ₹45,000 once for a computer. There is no slot limit.

### 3.3 Target beneficiaries
ST students at graduate/post-graduate level in notified premier institutes.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India (notified institutions) | SOURCED | SRC-0019 Part-B §2.3 |
| Funding pattern | 100% Ministry of Tribal Affairs | SOURCED | SRC-0019 Part-B §2 |
| Annual / application cycle | Annual NSP window decided by DBT Mission | SOURCED | SRC-0019 Part-B §3.1; SRC-0020 Q6 |
| Scale (beneficiaries / budget) | No institute/state/stream-wise slot ceiling | SOURCED | SRC-0019 Part-B §2.4 |

### 3.5 Relationship to other schemes
Students in notified institutes cannot apply for PMS-ST (EDU-CENT-013) [SRC-0019 Part-B §2.3]; not combinable with any other Centre/State scholarship for the same study [SRC-0019 Part-B §2.1 Note 1].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | social_category | = | ST | — | Yes | A | SOURCED | SRC-0019 Part-B §2.1 |
| E-02 | institution_type | = | Institution notified by Ministry of Tribal Affairs (265 institutes from 2023-24, superseding the 252 in the guideline annexure) | — | Yes | A | SOURCED | SRC-0016; SRC-0019 Part-B §2.3 |
| E-03 | current_course | IN | Graduate or post-graduate course approved by the Ministry | — | Yes | A | SOURCED | SRC-0019 Part-B §2.1 |
| E-04 | annual_family_income (all sources) | ≤ | 600000 | INR/year | Yes | A | SOURCED | SRC-0019 Part-B §2.2; SRC-0016 |
| E-05 | other (admission quota) | ≠ | Management quota in a private institute | — | Yes | A | SOURCED | SRC-0019 Part-B §2.4 |

**Combination logic:** All group A rules. For an orphan supported by a guardian, the income criterion does not apply; for married candidates, the spouse's income is added [SRC-0019 Part-B §2.2].

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | No Rajasthan-specific rule. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Any other Centre/State scholarship for the same study | SOURCED | SRC-0019 Part-B §2.1 |
| X-02 | Management-quota admission in a private institute | SOURCED | SRC-0019 Part-B §2.4 |

### 4.4 Conditions that cannot be turned into structured rules
Satisfactory performance as certified by the institute, for continuation.

### 4.5 Eligibility notes
The list of notified institutions has changed over time (252 in the guideline; 265 on the Ministry page, from 2023-24). A July 2023 amendment to para 4.1 of Part-B could not be read.

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Tuition, admission and other non-refundable fees | Fee waiver | Full; ceiling ₹2.50 lakh per year for private institutes | Annual | DBT | SOURCED | SRC-0019 Part-B §2.5 |
| B-02 | Books and stationery | Cash | ₹5,000 per year (no bills) | Annual | DBT | SOURCED | SRC-0019 Part-B §2.5 |
| B-03 | Stipend | Cash | ₹3,000 per month | Monthly rate | DBT | SOURCED | SRC-0019 Part-B §2.5 |
| B-04 | Computer and accessories | Cash | ₹45,000 one time (no bills) | One-time | DBT | SOURCED | SRC-0019 Part-B §2.5 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | None found | — | — |

### 5.2 Benefit conditions and limits
Continues until the course is completed, subject to satisfactory performance [SRC-0019 Part-B §2].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | ST certificate / PVTG certificate (signed and stamped by competent authority) | Fresh | Yes | `NOT FOUND` | Competent authority | Upload on NSP | SOURCED | SRC-0019 Part-B §3.3 |
| D-02 | Income certificate for the financial year before selection | Fresh | Yes | Form-16 for salaried employees | State/UT designated authority | Upload | SOURCED | SRC-0019 Part-B §2.2 Note 2, §3.3 |
| D-03 | Fee receipt | Fresh and renewal | Yes | `NOT FOUND` | Institution | Upload | SOURCED | SRC-0019 Part-B §3.3 |
| D-04 | Scanned bank passbook (name must match the application) | Fresh and renewal | Yes | `NOT FOUND` | Bank | Upload | SOURCED | SRC-0019 Part-B §3.3 |
| D-05 | Mark sheet / certificate of qualifying examination (Class XII for graduate courses) | Fresh and renewal | Yes | `NOT FOUND` | Board/University | Upload | SOURCED | SRC-0019 Part-B §3.3 |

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
| C-07 | Social category (ST) | E-01 | E-01 | Yes | Yes |
| C-08 | Admission quota (management quota or not) | E-05 | E-05 | No | Yes |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0019 Part-B §3.1 |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0019 Part-B §3.1 |
| Through an institution (school, college, hospital) | Partly | Institute verifies | SOURCED | SRC-0019 Part-B §2.4 |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0019 Part-B §3.1 |

### 8.2 Login / registration prerequisites
Registration on NSP before applying [SRC-0019 Part-B §3.2]; fill in the domicile state, not the state of study [SRC-0020].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Register and apply on NSP after admission, upload documents | Application | SOURCED | SRC-0019 Part-B §3.1–3.3 |
| 2 | Institute | Verify | Forwarded | SOURCED | SRC-0019 Part-B §2.4 |
| 3 | Ministry | Verify and pay by DBT | Credit | PARTIAL | SRC-0019 Part-B §2.4 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | AY 2026-27: open 01-06-2026; student application till 31-12-2026 | SOURCED | SRC-0001 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly renewal on NSP | PARTIAL | SRC-0019 Part-B §3.3 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Track the application status on NSP regularly [SRC-0020]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
None.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains the ST National (Top Class) Scholarship using the cited official sources and shows the official links | Official guideline / portal page |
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
| Official portal URL | https://scholarships.gov.in | SOURCED | SRC-0019 Part-B §3.1 |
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
| SRC-0016 | Scholarship & DBT — Ministry of Tribal Affairs | Ministry of Tribal Affairs | https://tribal.nic.in/Scholarship.aspx | Official Portal | NOT APPLICABLE | NOT APPLICABLE | 2026-12-13 | 3, 4 |
| SRC-0019 | Guidelines — National Fellowship & Scholarship for Higher Education of Scheduled Tribe Students [Central Sector Scheme] 2021-22 to 2025-26 | Ministry of Tribal Affairs | https://scholarships.gov.in/public/schemeGuidelines/tribalfellowshipguideline.pdf | Guideline | UNKNOWN | 2021-22 | 2026-12-13 | 1–8 |
| SRC-0020 | FAQs for Students for NSP A.Y-2025-26 — National Fellowship and Scholarship for Higher Education of ST Students (earlier known as Top Class Scholarship Scheme) | Ministry of Tribal Affairs (as linked from NSP) | https://scholarships.gov.in/public/schemeGuidelines/tribalfellowshipfaq.pdf | FAQ | UNKNOWN | AY 2025-26 | 2026-12-13 | 8 |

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
| 4. Eligibility | SOURCED | Institution count resolved (265) |
| 5. Benefits | SOURCED |  |
| 6. Documents | SOURCED |  |
| 8. Application Process | SOURCED |  |
| 11. Digital Integration | PARTIAL |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| CF-01 | Number of notified institutions | SRC-0019: 252 institutions (Annexure-I) | SRC-0016: 265 premier institutes (revised list from 2023-24) | Use the 265-institute list | Resolved (Phase 2 extension): SRC-0016 links an official 'Revised List of 265 Institutes … for 2023-24 onward' and an amendment of 7 July 2023, both later than the 2021-22 guideline's 252-institute annexure; the later list supersedes it |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 research) | SRC-0001, SRC-0016, SRC-0019, SRC-0020 | Claude (researcher) |
| 2026-12-13 | Phase 2 extension: CF-01 resolved in favour of the 265-institute list (2023-24 onward) | SRC-0016 | Claude (researcher) |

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

- The July 2023 amendment to Part-B para 4.1 could not be read (TLS error).
- The guideline period ended 2025-26, although NSP lists the scheme for 2026-27.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes |  |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes | CF-01 resolved |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Yes |  |
| Application process sourced from official sources | Yes |  |
| At least one current official guideline / notification in the Source Registry | Partial | 2021-26 guideline; scheme open on NSP for 2026-27 |
| Rajasthan variation checked (or confirmed not applicable) | Yes |  |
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
- Owner independent verification pending.
- Read the 2023 amendment and the current institution list.
