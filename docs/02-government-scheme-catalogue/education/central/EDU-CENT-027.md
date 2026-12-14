# EDU-CENT-027 — Pradhan Mantri Vidyalaxmi (PM-Vidyalaxmi) Scheme

> Catalogue record created from the approved template v1.0.0 (`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`).
> **Research Status:** Requires Further Research · **Independent Verification:** Pending · **Approval:** Draft · **Approved for Knowledge Base:** No
> Status tags (`SOURCED`, `PARTIAL`, `UNVERIFIED`, `CONFLICT`) record the researcher's source check only. They are **not** independent verification.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `EDU-CENT-027` | — | — |
| Official Name (English) | Pradhan Mantri Vidyalaxmi (PM-Vidyalaxmi) Scheme | SOURCED | SRC-0052 |
| Official Name (Hindi) | `NOT FOUND` | — | — |
| Common Name / Acronym | PM-Vidyalaxmi | — | — |
| Other Known Names | `NOT FOUND` | — | — |
| Category | Scheme | SOURCED | SRC-0052 |
| Sub-type | Education loan (interest subvention and credit guarantee) | — | — |
| Domain | Education & Scholarships | — | — |
| Secondary Domain(s) | None | — | — |
| Government Level | Central | — | — |
| Scheme Type (if Central) | Central Sector | PARTIAL | SRC-0052 |
| Linked Central Record | `NOT APPLICABLE` | — | Central record |
| Linked State Record(s) | None identified | — | — |
| Governing Policy / Act | `NOT FOUND` | — | — |
| Launch / Notification Date | `NOT FOUND` | — | — |
| Effective Date | Approved by the Union Cabinet on 6 November 2024 | SOURCED | SRC-0052 |
| Current Status | Active | PARTIAL | SRC-0038 (outlay 2024-25 to 2030-31) |
| Status Detail | Approved for 2024-25 to 2030-31 with an outlay of ₹3,600 crore [SRC-0038]; the portal dashboard showed data refreshed on 2026-12-13 (portal domain not confirmed by an official link) | PARTIAL | SRC-0038 |
| Superseded By / Merged Into | `NOT APPLICABLE` | — | — |
| Supersedes / Replaces | `NOT FOUND` | — | — |
| Priority | P1 | — | — |
| Priority Reasoning | Main Central education-loan support; listed QHEIs in Rajasthan | — | — |
| Research Status | Requires Further Research | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | Ministry of Education (Department of Higher Education) | SOURCED | SRC-0052 |
| Implementing Agency | Scheduled banks, RRBs and cooperative banks through the PM-Vidyalaxmi portal; credit guarantee through NCGTC | SOURCED | SRC-0052 |
| Nature of Authority | Central Ministry | — | — |
| Rajasthan Nodal Department | `NOT APPLICABLE` | — | Central scheme; no Rajasthan department role found |
| Field-level Authority | Institution (verification) | SOURCED | SRC-0052 |
| Approving / Sanctioning Authority | Lending bank (loan); Ministry of Education (subvention) | PARTIAL | SRC-0038 |
| Grievance / Appeal Authority | Online grievance redressal on the portal | UNVERIFIED | Portal FAQ (§12.1) |
| Official Helpline | Toll-free 1800 1031 (shown on the portal) | UNVERIFIED | Portal (§12.1) |
| Official Grievance Channel | `NOT FOUND` | — | — |

---

## 3. Scheme / Service Overview

### 3.1 Purpose
Financial support to meritorious students admitted to top-quality higher education institutions so that money does not stop them studying [SRC-0038].

### 3.2 Plain-language summary
Students admitted to listed Quality Higher Education Institutions can apply on one portal for collateral-free, guarantor-free education loans from up to three banks. Loans up to ₹7.5 lakh carry a 75% government credit guarantee. Students with family income up to ₹8 lakh can get 3% interest subvention during the moratorium on loans up to ₹10 lakh (up to 1 lakh students a year); those up to ₹4.5 lakh get full interest subvention.

### 3.3 Target beneficiaries
Students admitted to Quality Higher Education Institutions (QHEIs) on the PM-Vidyalaxmi list (based on NIRF).

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | All India (listed QHEIs) | SOURCED | SRC-0038 |
| Funding pattern | Central Sector | SOURCED | SRC-0038 |
| Annual / application cycle | Open all year on the portal | UNVERIFIED | Portal FAQ (§12.1) |
| Scale (beneficiaries / budget) | 3% subvention for 1 lakh students a year; outlay ₹3,600 crore (2024-25 to 2030-31); 860 QHEIs at start | SOURCED | SRC-0038 |

### 3.5 Relationship to other schemes
Full interest subvention for families up to ₹4.5 lakh is the existing PM-USP Central Sector Interest Subsidy scheme (CSIS; no record created) [SRC-0038]. This is a loan, not a scholarship.

---

## 4. Eligibility Criteria

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | institution_type | = | QHEI: top 100 in NIRF (overall, category or domain), State government HEIs ranked 101–200, and all Central government institutions; list updated yearly | — | Yes | A | SOURCED | SRC-0038 |
| E-02 | admission_route | = | Open competitive examination / merit-based admission (management or similar quota not eligible) | — | Yes | A | SOURCED | SRC-0052 §2.6 |
| E-03 | annual_family_income (for 3% interest subvention) | ≤ | 800000 | INR/year | Yes | B | SOURCED | SRC-0038 |
| E-04 | loan_amount (for subvention) | ≤ | 1000000 | INR | Yes | B | SOURCED | SRC-0038 |
| E-05 | other (KYC: Aadhaar, PAN and address proof — for interest subvention) | = | Yes | — | Yes | B | SOURCED | SRC-0052 §10.4.1 |
| E-06 | current_course | = | Any graduation/post-graduation degree or diploma course of a QHEI, in India | — | Yes | A | SOURCED | SRC-0052 §6.2, §12.1 |

**Combination logic:** Loan with credit guarantee: group A rules (bank decides sanction). Interest subvention: group A and group B rules, within the yearly cap and preference order.

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)

| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| — | No Rajasthan-specific rule. |  |  |  |  | — | — |

### 4.3 Exclusions / disqualifications

| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | Students availing any other Central/State scholarship, interest subvention or fee reimbursement (for PM-Vidyalaxmi benefits; Aadhaar de-duplication on PFMS) | SOURCED | SRC-0052 §5.6, §17.5; SRC-0038 |
| X-02 | Management quota admissions | SOURCED | SRC-0052 §2.6 |
| X-03 | Students who discontinue midstream (except on medical grounds) or are expelled; second benefit (only once for UG, PG or integrated) | SOURCED | SRC-0052 §5.5, §5.7 |
| X-04 | Study abroad, foreign institutions' Indian campuses and foreign campuses of Indian institutions | SOURCED | SRC-0052 §6.1.4 |

### 4.4 Conditions that cannot be turned into structured rules
Loan sanction is the bank's decision after its own due diligence [portal FAQ, §12.1, unconfirmed].

### 4.5 Eligibility notes
If more than 1 lakh students apply for the 3% subvention, slots are first shared among States by population (age 18–23), then preference goes in order to: government HEI admission; technical/professional course; Class XII from a government school; Class X from a government school; Class XII from a rural school; girl students [SRC-0052 §7]. Family means the student, parents and spouse [SRC-0052 §11.1].

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | Collateral-free, guarantor-free education loan | Loan | Bank's own terms and interest rate | — | Paid by the bank directly to the institution | SOURCED | SRC-0038 |
| B-02 | Credit guarantee | Guarantee (to bank) | 75% on loans up to ₹7.5 lakh, through NCGTC | — | — | SOURCED | SRC-0038 |
| B-03 | Interest subvention (family income ≤ ₹8 lakh) | Subsidy | 3% during the moratorium on loans up to ₹10 lakh | Moratorium period | Digital Rupee wallet | SOURCED | SRC-0038 (E-voucher and CBDC wallets) |
| B-04 | Full interest subvention (family income ≤ ₹4.5 lakh, technical/professional courses, under PM-USP CSIS) | Subsidy | Full interest during the moratorium on loans up to ₹10 lakh | Moratorium period | — | SOURCED | SRC-0052 §3.2, §5.1 |

### 5.1 Rajasthan variation (if applicable)

| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| — | No Rajasthan-specific rule. | — | — |

### 5.2 Benefit conditions and limits
Interest rate capped at the bank's EBLR + 0.5%; repayment up to 15 years after the moratorium (course + 1 year); the 3% is simple interest during the moratorium only, paid into the loan account and only if the student completes the course; release from the 2nd year depends on satisfactory academic performance (results via APAAR or self-attested upload) [SRC-0052 §2.8, §8, §9, §17.10]. Applicable to loans sanctioned after 6 November 2024 [SRC-0052 §16.1].

### 5.3 Fees payable by the citizen (for services)

| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| Application fee | `NOT FOUND` | No fee is mentioned in the sources reviewed | — | — |

---

## 6. Required Documents

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | KYC: Aadhaar, PAN and address proof | Interest subvention | Yes | `NOT FOUND` | UIDAI / Income Tax Dept | — | SOURCED | SRC-0052 §10.4.1 |
| D-02 | Self-attested mark sheets of the previous qualifying exam(s) | Interest subvention | Yes | `NOT FOUND` | Board / institution | Portal FAQ: PDF/JPEG, max 200 KB (unconfirmed) | SOURCED | SRC-0052 §10.4.2 |
| D-03 | Entrance exam result and offer letter with fee structure | Interest subvention | Yes | `NOT FOUND` | Exam body / institution | — | SOURCED | SRC-0052 §10.4.3–10.4.4 |
| D-04 | Schedule of expenses for the course | Loan | Yes | `NOT FOUND` | Institution | — | UNVERIFIED | Portal FAQ (§12.1) |
| D-05 | Income certificate from the designated State public authority (or QHEI certificate, Annexure 6, if already verified at admission) | Interest subvention | Yes | `NOT FOUND` | State public authority / QHEI | Verified by the lending bank | SOURCED | SRC-0052 §10.4.5–10.4.6, §13 |
| D-08 | Self-certificate of not receiving other scholarship/subvention (Annexure 7) | Interest subvention | Yes | `NOT FOUND` | Student | — | SOURCED | SRC-0052 §17.6 |
| D-06 | Photographs of applicant and parent (and co-obligant/guarantor if collateral is given) | All | Yes | `NOT FOUND` | — | — | UNVERIFIED | Portal FAQ (§12.1) |
| D-07 | Aadhaar | All | Yes | `NOT FOUND` | UIDAI | — | SOURCED | SRC-0052 §10.4.1 |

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

**Data not to be collected:** full Aadhaar number, bank account numbers, NSP/SSO passwords, OTPs, and copies of certificates (JANSAHAYAK only checks whether the citizen has them).

---

## 8. Application Process

### 8.1 Application channels

| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes | PM-Vidyalaxmi portal (DoHE; built by Canara Bank) [SRC-0052 §10, §15]; address pmvidyalaxmi.co.in not confirmed by an official link | UNVERIFIED | SRC-0052 (portal named; no address) |
| Mobile app | `UNKNOWN` |  | — | — |
| Common Service Centre / e-Mitra kiosk | `UNKNOWN` |  | — | — |
| Government office (in person) | No | Bank branch handles sanction; the portal is the channel | UNVERIFIED | Portal FAQ (§12.1) |
| Through an institution (school, college, hospital) | `UNKNOWN` |  | — | — |
| Automatic / no application needed | No | Students must apply | UNVERIFIED | Portal FAQ (§12.1) |

### 8.2 Login / registration prerequisites
Portal account (mobile number and email); Aadhaar is mandatory [portal FAQ, §12.1, unconfirmed].

### 8.3 Step-by-step official process

| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Student | Sign up on pmvidyalaxmi.co.in with mobile number and email | Account | UNVERIFIED | Portal FAQ (§12.1) |
| 2 | Student | Fill the two-page Common Education Loan Application Form and upload documents | Application | UNVERIFIED | Portal FAQ (§12.1) |
| 3 | Student | Choose up to three banks and submit (one active application at a time) | Submitted | UNVERIFIED | Portal FAQ (§12.1) |
| 4 | Bank | Verify, sanction and pay the institution; update status on the portal | Sanction / disbursement | UNVERIFIED | Portal FAQ (§12.1) |
| 5 | Student | Submit the intent/claim for interest subvention on the portal | Subvention claim | UNVERIFIED | Portal FAQ (§12.1) |

### 8.4 Timelines

| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | Open on the portal | UNVERIFIED | Portal FAQ (§12.1) |
| Officially published processing time | `NOT FOUND` | — | — |
| Renewal cycle | `NOT APPLICABLE` | — | — |
| Validity of output (certificate/card) | `NOT APPLICABLE` | — | — |

### 8.5 Tracking official application status
'Track Loan Application' tab on the portal (Submitted / In process / Sanctioned / Disbursed / Rejected etc.) [portal FAQ, §12.1, unconfirmed]. JANSAHAYAK's own case status is not the official application status.

### 8.6 Rajasthan variation (if applicable)
No Rajasthan-specific rule.

---

## 9. JANSAHAYAK Citizen Journey

_Product intent, not an official fact. JANSAHAYAK does not submit applications: no authorised integration exists (Section 11)._

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | Asks about scholarships for their course or class | Explains PM-Vidyalaxmi using the cited official sources and shows the official links | Official guideline / portal page |
| Check eligibility (preliminary) | Answers questions about class/course, marks, income, category and institution | Runs the Section 4 rules and gives a preliminary result with reasons | — |
| Prepare documents | Gathers the listed documents | Gives the Section 6 checklist; flags missing certificates | Certificate-issuing offices (not part of this record) |
| Apply | Applies on the PM-Vidyalaxmi portal within the window | Gives step-by-step guidance only; does not submit | the PM-Vidyalaxmi portal |
| Track | Checks status on the PM-Vidyalaxmi portal / PFMS | Explains how to check the official status | the PM-Vidyalaxmi portal / PFMS |
| After outcome | Renews each year if eligible | Renewal reminder and grievance guidance (official channels only) | the PM-Vidyalaxmi portal / official grievance channel |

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
| Official portal URL | https://pmvidyalaxmi.co.in (domain not confirmed by an official gov.in link; see §12.1) | UNVERIFIED | — |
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
| SRC-0052 | Pradhan Mantri Vidyalaxmi (PM-Vidyalaxmi) Scheme Guidelines (Applicable for Education Loans taken after 6th November 2024), Dept of Higher Education, 2024 | Ministry of Education, Department of Higher Education | https://www.dohe-education.gov.in/static/uploads/2025/10/18ce1793a6e249c2cdaccc7787739305.pdf | Guideline | 2024 (footer); uploaded 2025-10 | Loans sanctioned after 2024-11-06 | 2026-12-13 | 1–8, 10 |
| SRC-0038 | Cabinet approves PM-Vidyalaxmi scheme to provide financial support to meritorious students (Press release, Release ID 2071134) | Press Information Bureau — Ministry of Education | https://pib.gov.in/PressReleasePage.aspx?PRID=2071134 | Press Release | 2024-11-06 | 2024-25 to 2030-31 | 2026-12-13 | 1–5, 8 |

### 12.1 Unofficial sources used for discovery only

| Description | URL | Used for | Confirmed by an official source? |
|---|---|---|---|
| PM-Vidyalaxmi portal: About Scheme and FAQ pages (read 2026-12-13) | https://pmvidyalaxmi.co.in/PublicFaq.aspx | Steps, tracking, helpline | Partly — the DoHE guideline (SRC-0052) confirms a portal named PM-Vidyalaxmi built by Canara Bank, but gives no web address; no gov.in page opened links to this domain |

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
| 3. Overview | SOURCED | Guideline |
| 4. Eligibility | SOURCED | Guideline |
| 5. Benefits | SOURCED |  |
| 6. Documents | SOURCED | Guideline §10.4 |
| 8. Application Process | PARTIAL | Portal steps unconfirmed |
| 11. Digital Integration | PARTIAL | Portal only; no API evidence |

### 13.3 Conflicting official information

| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| — | None found | — | — | — | — |

### 13.4 Change log

| Date | Change | Source | Changed by |
|---|---|---|---|
| 2026-12-13 | Record created (Phase 2 extension, Batch 2–3) | SRC-0052, SRC-0038 | Claude (researcher) |
| 2026-12-13 | Final gap research: DoHE scheme guideline read; documents, exclusions, preference order and loan terms now sourced; portal domain still unconfirmed; portal channel tag corrected to UNVERIFIED | SRC-0052 | Claude (researcher) |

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

- The DoHE guideline (SRC-0052) was read (paras 1–17); its annexures (QHEI list, State slot table, certificate formats) were not read.
- The guideline names the PM-Vidyalaxmi portal and says Canara Bank builds it, but gives no web address; pmvidyalaxmi.co.in is still not confirmed by an official link, so the portal steps, tracking and helpline stay UNVERIFIED.

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | Partial | PIB 2024; guideline 2024; no 2026-27 status document |
| Responsible authority confirmed from an official source | Yes |  |
| Eligibility written as structured rules with sources | Yes | Guideline |
| Benefits sourced from official sources | Yes |  |
| Document list sourced from official sources | Yes | Guideline §10.4 |
| Application process sourced from official sources | Partial | Portal domain unconfirmed |
| At least one current official guideline / notification in the Source Registry | Yes | DoHE guideline |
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
- Confirm the portal domain from an official Ministry or Canara Bank page.
- Open the current QHEI list.
