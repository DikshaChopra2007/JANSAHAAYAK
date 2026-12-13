# EDU-CENT-012 — Pre-Matric Scholarship for Scheduled Tribe Students (Classes IX & X)

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-012` | — | — |
| Official Name (English) | Pre-Matric Scholarship for Scheduled Tribe Students studying in Classes IX & X | SOURCED | SRC-0017 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | Pre-Matric Scholarship (ST) | — | — |
| Other Known Names | Umbrella Scheme for Education of ST Students – Pre Matric Scholarship (name on NSP for some states) | SOURCED | SRC-0001 |
| Category | Scheme | SOURCED | SRC-0001 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Centrally Sponsored | SOURCED | SRC-0017 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None created; Rajasthan pre-matric route not researched in Phase 2 | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Guidelines for 2021-22 to 2025-26 | SOURCED | SRC-0017 |
| Current Status | Active | PARTIAL | SRC-0016; SRC-0001 |
| Status Detail | Described on the Ministry page and listed on NSP for several states for AY 2026-27; guideline period ended 2025-26 and no continuation order was found | PARTIAL | SRC-0016; SRC-0001; SRC-0017 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Rajasthan has a large ST population; covers all ST students in Classes IX–X within the income limit | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Tribal Affairs | SOURCED | SRC-0017 |
| Implementing Agency | State Governments/UT Administrations | SOURCED | SRC-0017 §3.1; SRC-0016 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `REQUIRES VERIFICATION` | — | See EDU-RAJ-001 (post-matric) / not established (pre-matric) |
| Field-level Authority | Institute Nodal Officer (1st level); District/State Nodal Officer (2nd/3rd level) | SOURCED | SRC-0017 §4.1–4.2 |
| Approving / Sanctioning Authority | State/UT of domicile | SOURCED | SRC-0017 §3.1 |
| Grievance / Appeal Authority | State/UT helpdesk / grievance mechanism | SOURCED | SRC-0017 §5.1 |
| Official Helpline | `NOT FOUND` | — | — |
| Official Grievance Channel | State/UT helpdesk | SOURCED | SRC-0017 §5.1 |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
To support ST children in Classes IX and X so that drop-out, especially in the move from elementary to secondary stage, is minimised [SRC-0017 §2].

### 3.2 Plain-language summary
ST students in Classes 9 and 10 in government or recognised schools, from families earning up to ₹2.5 lakh a year, get a monthly scholarship for 10 months plus a books grant, with extra support for students with disabilities. The scholarship is given by their home state.

### 3.3 Target beneficiaries
ST students in Classes IX–X.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India, through States/UTs | SOURCED | SRC-0017 |
| Funding pattern | Centre:State 75:25 (90:10 for NE and special category states/UTs; 100% for UTs without legislature) | SOURCED | SRC-0016 |
| Annual / application cycle | Suggested: registration 1 April – 31 July; institute verification by 31 August | SOURCED | SRC-0017 §6 |
| Scale (beneficiaries / budget) | 492,227 beneficiaries; ₹163.69 crore released (till 31 Mar 2025) | SOURCED | SRC-0016 |

### 3.5 Relationship to other schemes
Cannot be held together with any other scholarship [SRC-0017 §3.2(V)]. Continues to the Post-Matric Scholarship for ST (EDU-CENT-013).

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | social_category | = | ST of the domicile state | — | Yes | A | SOURCED | SRC-0017 §3.2(I) |
| E-02 | education_level | IN | Class IX, Class X | — | Yes | A | SOURCED | SRC-0017 §1 |
| E-03 | institution_type | = | Government school or school recognised by Govt. / Central or State Board | — | Yes | A | SOURCED | SRC-0017 §3.2(II) |
| E-04 | annual_family_income (parents, all sources) | ≤ | 250000 | INR/year | Yes | A | SOURCED | SRC-0017 §3.3 |
| E-05 | other (bank account in scheduled bank, linked with Aadhaar and mobile) | = | Held | — | Yes | A | SOURCED | SRC-0017 §3.2(IV) |

**Combination logic:** All group A rules. For an orphan supported by a guardian, the income criterion does not apply [SRC-0017 §3.3(IV)].

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | Centrally Sponsored: the State/UT to which the student belongs awards the scholarship through its own online platform or NSP [SRC-0017 §3.1, §4(I); SRC-0016]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Receiving another scholarship | SOURCED | SRC-0017 §3.2(V) |
| X-02 | Repeating a class (no second award for the same class) | SOURCED | SRC-0017 §3.2(VI) |

### 4.4 Conditions that cannot be turned into structured rules
The ST list is state-specific (domicile state) [SRC-0017 §3.2(I)].

### 4.5 Eligibility notes
Income counts both parents only; other earning family members are excluded; gross income without tax deductions [SRC-0017 §3.3].

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Scholarship (10 months) | Cash | Day scholar ₹225/month (₹2,250/yr); hosteller ₹525/month (₹5,250/yr) | Annual | DBT | SOURCED | SRC-0017 §3.4; SRC-0016 |
| B-02 | Books and ad hoc grant | Cash | ₹750 (day scholar); ₹1,000 (hosteller) | Annual | DBT | SOURCED | SRC-0017 §3.4 |
| B-03 | Additional disability allowance | Cash | ₹800/month (hosteller); ₹600/month (day scholar), 12 months | Annual | DBT | SOURCED | SRC-0017 §3.4 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | Not established in Phase 2 research | — | — |

### 5.2 Benefit conditions and limits
Paid for 10 months; disability allowance for 12 months; renewed for Class X on passing Class IX [SRC-0017 §3.5].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Aadhaar number | All | Yes | `NOT FOUND` | UIDAI | — | SOURCED | SRC-0017 §5 |
| D-02 | Domicile certificate | All | Yes | `NOT FOUND` | State | — | SOURCED | SRC-0017 §5 |
| D-03 | ST certificate from the State's competent authority | All | Yes | `NOT FOUND` | State competent authority | — | SOURCED | SRC-0017 §5 |
| D-04 | Family income certificate (self-declarations/affidavits NOT accepted) | All | Yes | `NOT FOUND` | State-notified authority | Needed once, at Class IX admission | SOURCED | SRC-0017 §3.3 Note 2, §5 Note 1 |
| D-05 | Disability certificate | Students with disabilities | Conditional | `NOT FOUND` | State competent medical authority | — | SOURCED | SRC-0017 §3.4, §5 |
| D-06 | Passport-size photograph (scan) | All | Yes | `NOT FOUND` | — | — | SOURCED | SRC-0017 §5 |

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
| C-07 | Social category (ST) and domicile state | E-01 | E-01 | Yes | Yes |
| C-08 | Hosteller or day scholar | Benefit rate | B-01 | No | Yes |

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | State/UT online platform or NSP | SOURCED | SRC-0017 §4(I) |
| Mobile app | `UNKNOWN` |  | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` |  | — | — |
| Government office (in person) | `UNKNOWN` |  | — | — |
| Through an institution (school, college, hospital) | Partly | Institute Nodal Officer verifies | SOURCED | SRC-0017 §4.1 |
| Automatic / no application needed | No |  | SOURCED | SRC-0017 §4 |

### 8.2 Login / registration prerequisites
Bank account in a scheduled bank linked with Aadhaar and mobile [SRC-0017 §3.2(IV)]. Registration on the State portal or NSP [SRC-0017 §4].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Register and apply on the domicile State's portal (or NSP) with documents | Application | SOURCED | SRC-0017 §4 |
| 2 | Institute Nodal Officer | 1st-level verification | Verified/defective/rejected | SOURCED | SRC-0017 §4.1 |
| 3 | District/State Nodal Officer | 2nd/3rd-level verification | Verified | SOURCED | SRC-0017 §4.2 |
| 4 | State | Pay by DBT | Credit | SOURCED | SRC-0017 §3.1 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | Suggested national timeline: registration 1 April – 31 July; states set actual dates | SOURCED | SRC-0017 §6 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly (Class X) | SOURCED | SRC-0017 §3.5 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Through the State portal / NSP SMS and application status [SRC-0017 §4(III)(e)]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
Centrally Sponsored: the State/UT to which the student belongs awards the scholarship through its own online platform or NSP [SRC-0017 §3.1, §4(I); SRC-0016]. Rajasthan does not appear in NSP's state-scheme list [SRC-0001]; for post-matric schemes Rajasthan uses the SJED scholarship portal (EDU-RAJ-001); for pre-matric schemes the Rajasthan route was not established in Phase 2.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains the Pre-Matric Scholarship for ST students using the cited official sources and shows the official links | Official guideline / portal page |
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
| DigiLocker issued document? | States may link certificates through DigiLocker | SOURCED | SRC-0017 §5 |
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
| SRC-0016 | Scholarship & DBT — Ministry of Tribal Affairs | Ministry of Tribal Affairs | https://tribal.nic.in/Scholarship.aspx | Official Portal | NOT APPLICABLE | NOT APPLICABLE | 2026-12-13 | 1, 3 |
| SRC-0017 | Guidelines — Pre-Matric Scholarship for Scheduled Tribe Students studying in Classes IX & X [Centrally Sponsored Scheme] 2021-22 to 2025-26 | Ministry of Tribal Affairs | https://scholarships.gov.in/public/schemeGuidelines/Goa/guidelines-Pre-matric-17-Oct-2022.pdf | Guideline | 2022-10-17 (from file name; not confirmed in text) | 2021-22 | 2026-12-13 | 1–8 |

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
| 6. Documents | SOURCED |  |
| 8. Application Process | PARTIAL | Rajasthan process pending |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 research) | SRC-0001, SRC-0016, SRC-0017 | Claude (researcher) |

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
- A Ministry circular on an income-ceiling revision is linked on tribal.nic.in but could not be fetched (TLS error).

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Partial |  |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes |  |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Yes |  |
| Application process sourced from official sources | Partial | Rajasthan route pending |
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
- Read the income-revision circular on tribal.nic.in.
