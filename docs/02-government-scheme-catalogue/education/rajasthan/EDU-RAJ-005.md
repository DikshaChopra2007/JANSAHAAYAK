# EDU-RAJ-005 — SJED Hostel Scheme (Chhatravas Sanchalan Yojana) — departmental hostels for students

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-RAJ-005` | — | — |
| Official Name (English) | SJED Hostel Scheme (Chhatravas Sanchalan Yojana) — departmental hostels for students | SOURCED | SRC-0039 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | SJED Hostels | — | — |
| Other Known Names | Hostel & RREIS Scheme (SJED 'About Schemes' link) | SOURCED | SRC-0039 |
| Category | Scheme | SOURCED | SRC-0039 |
| Sub-type | Hostel / residential facility | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | State (Rajasthan) | — | — |
| Scheme Type (if Central) | `NOT APPLICABLE` | — | State scheme |
| Linked Central Record | None (State scheme) | — | — |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | `NOT FOUND` | — | — |
| Current Status | Active | PARTIAL | SRC-0029 (listed with a live portal link) |
| Status Detail | Listed on the SJED 'About Schemes' page; admission dates for 2026-27 not found | PARTIAL | SRC-0029 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Free accommodation for disadvantaged school and college students | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Social Justice and Empowerment Department (SJED), Government of Rajasthan | SOURCED | SRC-0039 |
| Implementing Agency | Social Justice and Empowerment Department (SJED), Government of Rajasthan | SOURCED | SRC-0039 |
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
Free hostel accommodation for students of disadvantaged groups studying in schools and colleges [SRC-0039 item 8 (hostels)].

### 3.2 Plain-language summary
Students of Rajasthan from SC, ST, DNT, OBC, MBC, EWS and Mirasi/Bhishti communities can apply online for a place in SJED school-level hostels (Classes 6–12) or college-level hostels, if they scored at least 40% in the last class and family income is up to ₹8 lakh. Seats go first by category quota, then to orphans, widows' and disabled persons' children and BPL families, then by marks; vacant seats are filled first-come-first-served.

### 3.3 Target beneficiaries
Rajasthan-domiciled students of SC/ST/DNT/OBC/MBC/EWS/Mirasi-Bhishti communities in Classes 6–12 or college.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | Rajasthan (departmental hostels) | SOURCED | SRC-0039 |
| Funding pattern | State scheme | PARTIAL | SRC-0039 |
| Annual / application cycle | Online admission each session | SOURCED | SRC-0039 |
| Scale (beneficiaries / budget) | `NOT FOUND` | — | — |

### 3.5 Relationship to other schemes
Hostel residents cannot get the Ambedkar DBT Voucher (EDU-RAJ-004).

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | domicile_state | = | Rajasthan | — | Yes | A | SOURCED | SRC-0039 hostel item (3) |
| E-02 | social_category | IN | SC; ST; DNT; OBC; MBC; EWS; Mirasi and Bhishti communities | — | Yes | A | SOURCED | SRC-0039 hostel item (2) |
| E-03 | education_level | IN | Class 6–12 (school-level hostels); college (college-level hostels) | — | Yes | A | SOURCED | SRC-0039 hostel item (4) |
| E-04 | previous_exam_marks | ≥ | 40 | % | Yes | A | SOURCED | SRC-0039 hostel item (7) |
| E-05 | annual_family_income | ≤ | 800000 (or parents are State employees up to pay Level 11) | INR/year | Yes | A | SOURCED | SRC-0039 hostel item (8) |

**Combination logic:** All group A rules; admission by preference lists (category quota; then orphans/widows/disabled/BPL; then marks; then first-come-first-served).

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | Rajasthan State scheme. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| — | None stated | — | — |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
Vacant seats in girls' hostels may be given for one session to girls attending coaching for competitive exams (e.g. JEE, NEET, CLAT, RAS, IAS) with documentary proof [SRC-0039 hostel items (4)–(5); exam names read through font conversion].

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Hostel accommodation | In-kind | Place in a departmental hostel | Per session | — | SOURCED | SRC-0039 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | Rajasthan State scheme. | — | — |

### 5.2 Benefit conditions and limits
Selected students must join within seven days and deposit caution money with the hostel superintendent [SRC-0039 hostel item (13)].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Caution money | `NOT FOUND` | Deposited with the superintendent at admission | SOURCED | SRC-0039 hostel item (13) |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Character certificate certified by the head of the school | All | Yes | `NOT FOUND` | Head of school | — | SOURCED | SRC-0039 hostel item (6) |
| D-02 | Mark sheet of the last class | All | Yes | `NOT FOUND` | School / board | — | PARTIAL | SRC-0039 hostel item (7) (40% rule implies it) |
| D-03 | Income and category certificates | All | `REQUIRES VERIFICATION` | `NOT FOUND` | `NOT FOUND` | Not listed in the charter | UNVERIFIED | — |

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
| Official online portal | Yes | https://sjmsnew.rajasthan.gov.in/sjmshostel | SOURCED | SRC-0029; SRC-0039 |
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
| 1 | Student | Apply online on the SJED hostel portal | Application | SOURCED | SRC-0039 hostel item (1) |
| 2 | District SJED officer | Prepare preference lists and admit within one month after the last date | Admission list | SOURCED | SRC-0039 hostel item |
| 3 | Student | Join within seven days and deposit caution money | Admission | SOURCED | SRC-0039 hostel item (13) |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | `NOT FOUND` | — | — |
| Officially published processing time | Within one month after the last date for admission | SOURCED | SRC-0039 hostel item |
| Renewal cycle | `UNKNOWN` | — | — |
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
| Discover | Asks about scholarships for their course or class | Explains SJED Hostels using the cited official sources and shows the official links | Official guideline / portal page |
| Check eligibility (preliminary) | Answers questions about class/course, marks, income, category and institution | Runs the Section 4 rules and gives a preliminary result with reasons | — |
| Prepare documents | Gathers the listed documents | Gives the Section 6 checklist; flags missing certificates | Certificate-issuing offices (not part of this record) |
| Apply | Applies on the SJED hostel portal within the window | Gives step-by-step guidance only; does not submit | the SJED hostel portal |
| Track | Checks status on the SJED hostel portal / PFMS | Explains how to check the official status | the SJED hostel portal / PFMS |
| After outcome | Renews each year if eligible | Renewal reminder and grievance guidance (official channels only) | the SJED hostel portal / official grievance channel |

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
| Official portal URL | https://sjmsnew.rajasthan.gov.in/sjmshostel | SOURCED | SRC-0029 |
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
| SRC-0039 | नागरिक अधिकार पत्र (Citizen Charter), Social Justice and Empowerment Department, Rajasthan | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/siteadmin/Uploads/202406271148090737.pdf | Citizen Charter | UNKNOWN (not printed; upload path suggests 2024) | UNKNOWN | 2026-12-13 | 1–8 |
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
| 3. Overview | SOURCED |  |
| 4. Eligibility | SOURCED |  |
| 5. Benefits | SOURCED |  |
| 6. Documents | PARTIAL |  |
| 8. Application Process | SOURCED |  |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 extension, Batch 4) | SRC-0039, SRC-0029 | Claude (researcher) |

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
- The portal addresses in the charter were garbled by the font conversion; the hostel portal link was taken from the SJED 'About Schemes' page.
- The grant/aided hostel lists (2024 PDFs) were not read.
- Documents are not itemised in the charter.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Partial |  |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Partial |  |
| Application process sourced from official sources | Yes |  |
| At least one current official guideline / notification in the Source Registry | Partial | Charter undated |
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
- Find the hostel admission notice for 2026-27 with documents.
