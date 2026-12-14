# EDU-CENT-022 — Financial Assistance for Education to the Wards of Beedi / Cine / IOMC / LSDM Workers (Pre- and Post-Matric)

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-022` | — | — |
| Official Name (English) | Financial Assistance for Education to the Wards of Beedi / Cine / IOMC / LSDM Workers (Pre- and Post-Matric) | SOURCED | SRC-0042 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | Labour Welfare Scheme (Education) | — | — |
| Other Known Names | Labour Welfare Scheme (Education) on NSP | SOURCED | SRC-0042 |
| Category | Scheme | SOURCED | SRC-0042 |
| Sub-type | Scholarship | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector | PARTIAL | SRC-0042 |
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
| Priority Reasoning | Rajasthan has many mine workers (limestone, dolomite); Welfare Commissioner at Ajmer | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Labour & Employment | SOURCED | SRC-0042 |
| Implementing Agency | Labour Welfare Organisation (Welfare Commissioners) | SOURCED | SRC-0042 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `NOT APPLICABLE` | — | Central scheme; no Rajasthan department role found |
| Field-level Authority | Institution (verification) | SOURCED | SRC-0042 |
| Approving / Sanctioning Authority | `NOT FOUND` | — | — |
| Grievance / Appeal Authority | `NOT FOUND` | — | — |
| Official Helpline | Welfare Commissioner Ajmer, 0145-2429237 | SOURCED | SRC-0036 Q14 |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Education assistance for children of beedi, iron/manganese/chrome ore, limestone and dolomite mine, and cine workers [SRC-0036 Q1–Q2].

### 3.2 Plain-language summary
Children of beedi, mine (iron ore, manganese, chrome, limestone, dolomite) and cine workers with at least six months' service get a yearly scholarship from ₹1,000 (Classes 1–4) to ₹25,000 (professional courses), if family income is within the limit and they passed the last exam at the first attempt.

### 3.3 Target beneficiaries
Wards of beedi, IOMC (iron/manganese/chrome ore mines), LSDM (limestone/dolomite mines) and cine workers, from Class I to professional courses.

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India; Rajasthan handled by the Welfare Commissioner, Ajmer | SOURCED | SRC-0036 Q14 |
| Funding pattern | `UNKNOWN` | — | — |
| Annual / application cycle | Yearly on NSP | SOURCED | SRC-0036 Q1 |
| Scale (beneficiaries / budget) | `NOT FOUND` | — | — |

### 3.5 Relationship to other schemes
Classified as a welfare-based scholarship (Cabinet Secretariat OM of 12-11-2025): a student who holds or applies for one merit-based and one or more welfare-based scholarships may also get it [SRC-0042; SRC-0036 Q3].

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | parent_occupation | IN | Beedi; iron ore, manganese ore, chrome ore mine; limestone, dolomite mine; cine worker (including contract / home-based); ≥ 6 months' service | — | Yes | A | SOURCED | SRC-0036 Q2 |
| E-02 | family_monthly_income (beedi workers) — FAQ | ≤ | 10000 | INR/month | Yes | A | CONFLICT | SRC-0036 Q2 (CF-02) |
| E-03 | family_monthly_income (mine workers) — FAQ | = | Any wage for manual, unskilled, highly skilled and clerical; ≤ ₹10,000/month for supervisory/managerial | — | Yes | A | CONFLICT | SRC-0036 Q2 (CF-02) |
| E-04 | family_monthly_income (cine workers) — FAQ | ≤ | 8000 per month (or ₹1,00,000 if paid lump sum / instalments) | INR | Yes | A | CONFLICT | SRC-0036 Q2 (CF-02) |
| E-07 | family_income (all covered worker groups) — guideline | ≤ | 21000 per month or 252000 per year | INR | Yes | A | CONFLICT | SRC-0042 (CF-02) |
| E-05 | previous_exam | = | Passed at first attempt (or promoted) | — | Yes | A | SOURCED | SRC-0036 Q2, Q7 note |
| E-06 | mode_of_study | = | Regular admission in a recognised institution (not correspondence) | — | Yes | A | SOURCED | SRC-0036 Q2 |

**Combination logic:** All group A rules. The income ceiling is in conflict (CF-02): the guideline gives one ceiling (E-07) for all worker groups, the FAQ gives occupation-wise ceilings (E-02/E-03/E-04).

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | Rajasthan State Nodal Officer: Welfare Commissioner, Ajmer (contact listed in the FAQ) [SRC-0036 Q14]. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Correspondence courses | SOURCED | SRC-0036 Q2; SRC-0042 |
| X-02 | False information; discontinuing or changing course/institution without the Welfare Commissioner's approval; parent ceasing to be a covered worker (cancellation) | SOURCED | SRC-0036 Q11–Q12; SRC-0042 |
| X-03 | Same stage of study in another subject; a second professional line after completing one; scholarship for the same class twice | SOURCED | SRC-0042 |

### 4.4 Conditions that cannot be turned into structured rules
Other scholarships: the FAQ Q2 says students 'must not receive any other scholarship', but Q3 and the guideline (SRC-0042) allow it under the merit/welfare rule; resolved in favour of the guideline (CF-01).

### 4.5 Eligibility notes
None.

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Classes I–IV (books/dress) | Cash | ₹1,000 per year | Annual | DBT (Aadhaar Payment Bridge) | SOURCED | SRC-0036 Q7 |
| B-02 | Classes V–VIII | Cash | ₹1,500 per year | Annual | DBT | SOURCED | SRC-0036 Q7 |
| B-03 | Classes IX–X | Cash | ₹2,000 per year | Annual | DBT | SOURCED | SRC-0036 Q7 |
| B-04 | Classes XI–XII | Cash | ₹3,000 per year | Annual | DBT | SOURCED | SRC-0036 Q7 |
| B-05 | ITI / Polytechnic / degree (incl. B.Sc Agriculture) | Cash | ₹6,000 per year | Annual | DBT | SOURCED | SRC-0036 Q7 |
| B-06 | Professional courses (entrance-exam based, e.g. JEE, NEET, CAT, CLAT; DGLW decides) | Cash | ₹25,000 per year | Annual | DBT | SOURCED | SRC-0036 Q7; SRC-0042 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | Rajasthan State Nodal Officer: Welfare Commissioner, Ajmer (contact listed in the FAQ) [SRC-0036 Q14]. | — | — |

### 5.2 Benefit conditions and limits
Paid through the Aadhaar Payment Bridge; the Aadhaar must be linked to only one bank account [SRC-0036 Q13]. Rates are per year; the guideline lists Class IX and Class X separately at ₹2,000 each and ITI, Polytechnic and UG/PG degree at ₹6,000 each; disbursal is subject to budget [SRC-0042].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | Identity card of the worker (Form B register number for mine workers) | All | Yes | `NOT FOUND` | Employer / Welfare Organisation | Upload | SOURCED | SRC-0036 Q4 |
| D-02 | Income certificate | All | Yes | `NOT FOUND` | Revenue authority | Upload | SOURCED | SRC-0036 Q4 |
| D-03 | Aadhaar linked to one bank account (APB) | All | Yes | `NOT FOUND` | UIDAI / bank | — | SOURCED | SRC-0036 Q13 |

### 6.1 Rajasthan variation (if applicable)

| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| — | — | Rajasthan State Nodal Officer: Welfare Commissioner, Ajmer (contact listed in the FAQ) [SRC-0036 Q14]. | — | — |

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
| Official online portal | Yes | National Scholarship Portal (NSP), https://scholarships.gov.in | SOURCED | SRC-0036 |
| Mobile app | `UNKNOWN` | Not checked in this phase | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` | Not stated in the sources reviewed | — | — |
| Government office (in person) | No | Applications are online only on NSP | SOURCED | SRC-0036 |
| Through an institution (school, college, hospital) | Partly | Institute Nodal Officer verifies the application online | SOURCED | SRC-0036 |
| Automatic / no application needed | No | Students must apply (fresh and renewal) | SOURCED | SRC-0036 |

### 8.2 Login / registration prerequisites
NSP One-Time Registration (OTR) with Aadhaar e-KYC [SRC-0036 Q1, Q5].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Do NSP One-Time Registration (OTR) and get an OTR ID | OTR ID | SOURCED | SRC-0036 Q1 |
| 2 | Student | Fill the application on NSP and upload documents | Application | SOURCED | SRC-0036 Q1, Q4 |
| 3 | Nodal Officer | Approve the application | Approved | PARTIAL | SRC-0036 Q6 (mentions Nodal Officer approval) |
| 4 | Ministry | Pay by DBT | Credit | SOURCED | SRC-0036 Q7 |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | As notified on NSP | PARTIAL | SRC-0001 |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | Yearly; link renewal application to OTR profile | SOURCED | SRC-0036 Q10 |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
Application status on NSP after logging in with the OTR / Application ID. Payment status on the PFMS 'Know Your Payment' page [SRC-0036]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
Rajasthan State Nodal Officer: Welfare Commissioner, Ajmer (contact listed in the FAQ) [SRC-0036 Q14].

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains Labour Welfare Scheme (Education) using the cited official sources and shows the official links | Official guideline / portal page |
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
| SRC-0036 | Frequently Asked Questions (FAQs) for Labour Welfare Scheme (Education) — NSP Portal | Ministry of Labour & Employment (Labour Welfare Organisation) | https://scholarships.gov.in/public/FAQ/MinistryofLabour_FAQ.pdf | FAQ | UNKNOWN | Refers to AY 2026-27 | 2026-12-13 | 1–8 |
| SRC-0042 | Financial Assistance for Education to the Wards of Beedi/Cine/IOMC/LSDM Workers — Pre & Post-Matric (Ministry guideline on NSP) | Ministry of Labour & Employment (signed by the Deputy Welfare Commissioner) | https://scholarships.gov.in/public/schemeGuidelines/Labour_Ministry_Guidelines_of_scholarhsips%20schemes.pdf | Guideline | UNKNOWN (cites a Cabinet Secretariat OM of 12-11-2025) | UNKNOWN | 2026-12-13 | 1–8 |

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
| 1. Basic Information | SOURCED | Listed on NSP |
| 2. Responsible Authority | SOURCED |  |
| 3. Overview | PARTIAL | Income ceiling CF-02 open |
| 4. Eligibility | SOURCED | Guideline |
| 5. Benefits | SOURCED | Guideline |
| 6. Documents | SOURCED |  |
| 8. Application Process | PARTIAL | Verification levels |
| 11. Digital Integration | UNKNOWN |  |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| CF-01 | Holding other scholarships | SRC-0036 Q2: must not receive any other scholarship | SRC-0036 Q3 and SRC-0042: welfare-based; may be held with one merit-based and other welfare-based scholarships | Follow the guideline | Resolved (final gap research): the Ministry guideline (SRC-0042) agrees with Q3 |
| CF-02 | Family income ceiling | SRC-0036 Q2 (FAQ, undated): beedi ≤ ₹10,000/month; cine ≤ ₹8,000/month (₹1 lakh lump sum); mine workers by job class | SRC-0042 (guideline, undated, after 12-11-2025): ≤ ₹21,000/month or ₹2,52,000/year for beedi, cine, IOMC, LSDM and mica workers | Show both; do not decide eligibility on income until resolved | Open: neither document is dated, so which is later cannot be shown |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 extension, Batch 2–3) | SRC-0001, SRC-0036, SRC-0042 | Claude (researcher) |
| 2026-12-13 | Final gap research: Ministry guideline English pages read; CF-01 (other scholarships) resolved; CF-02 (income ceiling) added, open | SRC-0042 | Claude (researcher) |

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

- The guideline (SRC-0042) is undated (it cites an OM of 12-11-2025); its English pages were read by English OCR with the rate table checked visually; the Hindi pages (legacy font) were not read.
- Verification levels are not described in the FAQ or the English pages.
- Income ceiling conflict CF-02 is open.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Yes | SRC-0001 |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Partial | CF-02 |
| Benefits sourced from official sources | Yes | Guideline English pages |
| Document list sourced from official sources | Yes |  |
| Application process sourced from official sources | Partial | Guideline undated |
| At least one current official guideline / notification in the Source Registry | Yes |  |
| Rajasthan variation checked (or confirmed not applicable) | Yes | Ajmer WC |
| No open conflicts that affect eligibility or documents | No | CF-02 open |
| Last source-checked within the review period | Yes |  |

**Readiness level** (describes research and documentation readiness only):

- `R0 — Catalogued` — name, authority and official portal identified only.
- `R1 — Researched` — most sections filled in; important gaps remain.
- `R2 — Research-complete` — all criteria above met except integration.
- `R3 — Journey-ready` — R2 plus the citizen journey and outputs reviewed.

No readiness level means independent verification or approval. Before a record at any level is used in the production knowledge base, §13.5 must show Independent Verification Status = `Verified`, Approval Status = `Approved` and Approved for Knowledge Base = `Yes`, all set by the project owner.

**Current readiness level:** `R1`

**Blocking issues:**
- Resolve CF-02 (income ceiling) with a dated Ministry order.
- Find the verification levels (Hindi pages or a Ministry order).
