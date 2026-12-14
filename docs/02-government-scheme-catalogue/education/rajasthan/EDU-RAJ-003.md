# EDU-RAJ-003 — Mukhyamantri Anuprati Coaching Yojana

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-RAJ-003` | — | — |
| Official Name (English) | Mukhyamantri Anuprati Coaching Yojana | SOURCED | SRC-0043 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | CM Anuprati Coaching | — | — |
| Other Known Names | Listed with the Ambedkar DBT Voucher Yojana on one SJED portal ('CM Anuprati Coaching & Ambedkar DBT Voucher Yojana') | SOURCED | SRC-0043 |
| Category | Scheme | SOURCED | SRC-0043 |
| Sub-type | Coaching assistance | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | State (Rajasthan) | — | — |
| Scheme Type (if Central) | `NOT APPLICABLE` | — | State scheme |
| Linked Central Record | None (State scheme) | — | — |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Guideline order of 30-06-2021 (from 2021-22) | SOURCED | SRC-0043 |
| Current Status | Active | PARTIAL | SRC-0029 (listed under About Schemes with a live portal link) |
| Status Detail | Listed on the SJED 'About Schemes' page with a live portal (seen 2026-12-13); no 2026-27 notice was found; whether the 2021 amounts still apply is not confirmed | PARTIAL | SRC-0029; SRC-0043 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Major Rajasthan coaching scheme for disadvantaged groups | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Social Justice and Empowerment Department (SJED), Government of Rajasthan | SOURCED | SRC-0043 |
| Implementing Agency | Social Justice and Empowerment Department (SJED), Government of Rajasthan | SOURCED | SRC-0043 |
| Nature of Authority | State Department | — | — |
| Rajasthan Nodal Department | Social Justice and Empowerment Department (SJED), Government of Rajasthan | SOURCED | SRC-0039 |
| Field-level Authority | District SJED officer; District Minority Officer; TAD (ST candidates) | SOURCED | SRC-0043; SRC-0039 |
| Approving / Sanctioning Authority | District officer of SJED (Joint/Deputy/Assistant Director or District Probation & Social Welfare Officer) | SOURCED | SRC-0039 |
| Grievance / Appeal Authority | Additional Director (Scholarship & Hostel), SJED | SOURCED | SRC-0039 |
| Official Helpline | support.sje@rajasthan.gov.in; 0141-2226638 (shown on the portal page) | PARTIAL | SRC-0029 portal page |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Coaching support for Rajasthan students from disadvantaged groups preparing for competitive examinations [SRC-0039 (scheme listed under educational upliftment)].

### 3.2 Plain-language summary
Rajasthan residents from SC, ST, OBC, MBC, minority or EWS groups whose family income is below ₹8 lakh (or whose parents are State employees up to pay level 11) can be selected once for free coaching for UPSC civil services, RAS, other RPSC/RSSB exams, REET, constable, engineering/medical entrance or CLAT. The State pays the coaching institute (₹10,000 to ₹75,000 depending on the exam and institute) and gives ₹40,000 a year for boarding to students who move to another city for a reputed institute. Amounts are from the 2021 guideline.

### 3.3 Target beneficiaries
Rajasthan-domiciled SC/ST/OBC/MBC/EWS/minority/disabled candidates preparing for competitive exams.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | Rajasthan | SOURCED | SRC-0039 |
| Funding pattern | State scheme | PARTIAL | SRC-0039 |
| Annual / application cycle | `NOT FOUND` | — | — |
| Scale (beneficiaries / budget) | `NOT FOUND` | — | — |

### 3.5 Relationship to other schemes
One scheme run by three departments: TAD for ST candidates, SJED for SC/OBC/MBC/EWS and Minority Affairs for minority candidates, with SJED as nodal department and one online portal [SRC-0043]. It replaced the earlier TAD NEET/IIT coaching scheme and the separate SJED and Minority Affairs 'Anuprati' schemes [SRC-0043 point 8]; the Minority Affairs website still shows the older minority-only Anuprati note [SRC-0054], so no separate record is created. Central equivalent: EDU-CENT-019.

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | domicile_state | = | Rajasthan | — | Yes | A | SOURCED | SRC-0039 item 8(1) |
| E-02 | social_category | IN | SC; ST; OBC; MBC; EWS; minority (2021 guideline); the Citizen Charter also lists persons with disability | — | Yes | A | CONFLICT | SRC-0043; SRC-0039 item 8(2) (CF-01) |
| E-03 | annual_family_income (parents/guardian, including candidate's own) | < | 800000 (or parents are State employees drawing pay up to Level 11) | INR/year | Yes | A | SOURCED | SRC-0039 item 8(3) |
| E-04 | other (benefit taken earlier under the Anuprati scheme) | = | No | — | Yes | A | SOURCED | SRC-0039 item 8(4) |
| E-05 | education_level | = | Exam-wise minimum qualification and marks (e.g. UPSC: graduate or final two years; engineering/medical: Classes 11–12 with 10th marks 60–70%; REET: B.Ed/STC with 12th 50%) | — | Yes | A | SOURCED | SRC-0043 exam table; SRC-0039 item 8(5) |

**Combination logic:** All group A rules; merit list by district, category and exam (CBSE marks × 0.9, RBSE marks as they are); at least 50% girls targeted [SRC-0043; SRC-0039 item 8 col. 5].

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | Rajasthan State scheme. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Previously benefited under the Anuprati scheme | SOURCED | SRC-0039 item 8(4) |

### 4.4 Conditions that cannot be turned into structured rules
None identified.

### 4.5 Eligibility notes
None.

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Coaching fee — UPSC civil services | Fee (to institute) | ₹75,000 (reputed institute) / ₹50,000 (other) | 1 year | Paid to the coaching institute | SOURCED | SRC-0043 |
| B-02 | Coaching fee — RAS / Subordinate services | Fee (to institute) | ₹50,000 / ₹40,000 | 1 year | Paid to the coaching institute | SOURCED | SRC-0043 |
| B-03 | Coaching fee — RPSC SI and pay level 10+ exams | Fee (to institute) | ₹20,000 | 6 months | Paid to the coaching institute | SOURCED | SRC-0043 |
| B-04 | Coaching fee — REET | Fee (to institute) | ₹15,000 | 4 months | Paid to the coaching institute | SOURCED | SRC-0043 |
| B-05 | Coaching fee — RSSB exams (Patwari, Junior Assistant etc.) and Constable | Fee (to institute) | ₹10,000 each | 4 months | Paid to the coaching institute | SOURCED | SRC-0043 |
| B-06 | Coaching fee — engineering / medical entrance | Fee (to institute) | ₹70,000 / ₹55,000 a year | 2 years (Classes 11–12) | Paid to the coaching institute | SOURCED | SRC-0043 |
| B-07 | Coaching fee — CLAT | Fee (to institute) | ₹40,000 / ₹25,000 | 1 year | Paid to the coaching institute | SOURCED | SRC-0043 |
| B-08 | Boarding and lodging for students who move to another city for a reputed institute | Cash | ₹40,000 a year | Course period | DBT (not if in a departmental hostel) | SOURCED | SRC-0043 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | Rajasthan State scheme. | — | — |

### 5.2 Benefit conditions and limits
Seats by exam: UPSC 200, RAS 500, SI 800, REET 1,500, RSSB 1,200, Constable 800, engineering/medical 4,000, CLAT 1,000, split by category. Fees go to the institute in two instalments: 60% after Aadhaar-based attendance, 40% after completion [SRC-0043]. Amounts are from 2021; current amounts not confirmed.

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Income certificate (employer certificate for salaried parents) | All | Yes | `NOT FOUND` | Head of department / office / employer, or competent authority | — | SOURCED | SRC-0039 item 8(3) |
| D-02 | Domicile certificate | All | Yes | `NOT FOUND` | Revenue authority | — | SOURCED | SRC-0043 |
| D-03 | Caste / category certificate | All | Yes | `NOT FOUND` | Competent authority | — | SOURCED | SRC-0043 |
| D-04 | Self-declaration of income | All | Yes | `NOT FOUND` | Applicant | — | SOURCED | SRC-0043 |
| D-05 | Jan Aadhaar / Aadhaar | All | Yes | `NOT FOUND` | Government of Rajasthan / UIDAI | — | SOURCED | SRC-0043 |
| D-06 | Bank account details | All | Yes | `NOT FOUND` | Bank | — | SOURCED | SRC-0043 |
| D-07 | Class 10 and 12 mark sheets and exam-wise qualification documents | All | Yes | `NOT FOUND` | Board / university | — | SOURCED | SRC-0043 |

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
| Official online portal | Yes | https://sjmsnew.rajasthan.gov.in/cmanupratiCoaching/ (SSO login) | SOURCED | SRC-0029 |
| Mobile app | `UNKNOWN` |  | — | — |
| Common Service Centre / e-Mitra kiosk | Yes | Apply through e-Mitra | SOURCED | SRC-0043 |
| Government office (in person) | `UNKNOWN` |  | — | — |
| Through an institution (school, college, hospital) | `UNKNOWN` |  | — | — |
| Automatic / no application needed | `UNKNOWN` |  | — | — |

### 8.2 Login / registration prerequisites
Rajasthan SSO ID (https://sso.rajasthan.gov.in) to log in to the SJED portal [SRC-0029 portal link; portal login page seen 2026-12-13].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Candidate | Apply online through e-Mitra or Rajasthan SSO on the SJED Anuprati portal | Application | SOURCED | SRC-0043; SRC-0029 portal link |
| 2 | District SJED officer / District Minority Officer | Check the complete application | Verified | SOURCED | SRC-0039 item 8 col. 4 |
| 3 | District officer | Approve within 15 days; merit list by district, category and exam | Selection | SOURCED | SRC-0043; SRC-0039 item 8 col. 5 |
| 4 | Department | Pay the coaching institute (60% / 40%) and boarding allowance by DBT | Payment | SOURCED | SRC-0043 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | `NOT FOUND` | — | — |
| Officially published processing time | Within the same financial year after a complete application and merit selection | SOURCED | SRC-0039 item 8 |
| Renewal cycle | `NOT APPLICABLE` | — | One-time benefit |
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
| Discover | Asks about scholarships for their course or class | Explains CM Anuprati Coaching using the cited official sources and shows the official links | Official guideline / portal page |
| Check eligibility (preliminary) | Answers questions about class/course, marks, income, category and institution | Runs the Section 4 rules and gives a preliminary result with reasons | — |
| Prepare documents | Gathers the listed documents | Gives the Section 6 checklist; flags missing certificates | Certificate-issuing offices (not part of this record) |
| Apply | Applies on the SJED Anuprati portal within the window | Gives step-by-step guidance only; does not submit | the SJED Anuprati portal |
| Track | Checks status on the SJED Anuprati portal / PFMS | Explains how to check the official status | the SJED Anuprati portal / PFMS |
| After outcome | Renews each year if eligible | Renewal reminder and grievance guidance (official channels only) | the SJED Anuprati portal / official grievance channel |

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
| Official portal URL | https://sjmsnew.rajasthan.gov.in/cmanupratiCoaching/ | SOURCED | SRC-0029 |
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
| SRC-0043 | Mukhyamantri Anuprati Coaching Yojana 2021 — guideline order No. F13()अनु./कोचिंग/सान्याअवि/2021/62 dated 30-06-2021, with Finance Department circular FD(Exp-2)05/TAD(B.A.107)2021-22 dated 05-06-2021 | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/siteadmin/Uploads/202107061215060698.pdf | Guideline | 2021-06-30 | From 2021-22 | 2026-12-13 | 1–8 |
| SRC-0039 | नागरिक अधिकार पत्र (Citizen Charter), Social Justice and Empowerment Department, Rajasthan | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/siteadmin/Uploads/202406271148090737.pdf | Citizen Charter | UNKNOWN (not printed; upload path suggests 2024) | UNKNOWN | 2026-12-13 | 1, 2, 4 |
| SRC-0040 | Departmental Schemes/Activities (SJED Rajasthan website) | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/Default.aspx?PageID=2 | Official Portal | UNKNOWN | UNKNOWN | 2026-12-13 | 1, 12 |
| SRC-0029 | About Schemes — Information related to Departmental Schemes (SJED Rajasthan) | Social Justice and Empowerment Department, Government of Rajasthan | https://sje.rajasthan.gov.in/Default.aspx?PageID=3453 | Official Portal | 2026-12-08 (page 'Last Updated') | NOT APPLICABLE | 2026-12-13 | 1, 8 |
| SRC-0054 | Anuprati — Department of Minority Affairs, Rajasthan (scheme page and scanned scheme note 'अनुप्रति योजना') | Department of Minority Affairs & Waqf, Government of Rajasthan | https://minority.rajasthan.gov.in/Directorate/Anupriti.aspx | Official Portal | UNKNOWN (scan undated; mentions online applications from 2017-18) | UNKNOWN | 2026-12-13 | 4 |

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
| 1. Basic Information | PARTIAL | No 2026-27 notice |
| 2. Responsible Authority | SOURCED |  |
| 3. Overview | PARTIAL | CF-01 open |
| 4. Eligibility | SOURCED | 2021 guideline |
| 5. Benefits | SOURCED | 2021 amounts |
| 6. Documents | SOURCED | 2021 guideline |
| 8. Application Process | SOURCED |  |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| CF-01 | Persons with disability as an eligible group | SRC-0039 (Citizen Charter, undated, c. 2024): lists persons with disability | SRC-0043 (guideline 2021): lists SC, ST, OBC, MBC, minority and EWS only | Show the 2021 categories; flag disability | Open: the charter may reflect a later amendment that was not found |
| CF-02 | Separate Minority Affairs 'Anuprati' | SRC-0054 (Minority Affairs page, undated scan): minority-only Anuprati, income ≤ ₹2 lakh, incentive on passing exams | SRC-0043 point 8 (2021): the earlier Minority Affairs Anuprati is replaced by this scheme | One record (this one) | Resolved (final gap research): the 2021 order expressly replaces the older scheme; the Minority Affairs page appears out of date |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 extension, Batch 4) | SRC-0043, SRC-0039, SRC-0040, SRC-0029, SRC-0054 | Claude (researcher) |
| 2026-12-13 | Final gap research: 2021 guideline read visually; exams, amounts, seats, documents and process added; CF-01 (disability) added, open; CF-02 (Minority Affairs Anuprati) resolved — one scheme | SRC-0043, SRC-0054 | Claude (researcher) |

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
- The 2021 guideline (SRC-0043) is a Hindi image-only scan; it was read visually and transcribed by hand (no Hindi OCR available); pages 3–4 (coaching-institute rules) were not read. Human check recommended.
- Amounts and seats are from 2021; no later amendment or 2026-27 notice was found.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Partial |  |
| Responsible authority confirmed from an official source | Yes | CF-02 resolved |
| Eligibility written as structured rules with sources | Partial | CF-01 |
| Benefits sourced from official sources | Yes | 2021 guideline |
| Document list sourced from official sources | Yes | 2021 guideline |
| Application process sourced from official sources | Yes |  |
| At least one current official guideline / notification in the Source Registry | Partial | 2021 guideline; currency unconfirmed |
| Rajasthan variation checked (or confirmed not applicable) | Yes | State scheme |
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
- Find the current (2026-27) amounts or an amendment to the 2021 guideline.
- Resolve CF-01 (disability).
- Human check of the hand-transcribed figures.
