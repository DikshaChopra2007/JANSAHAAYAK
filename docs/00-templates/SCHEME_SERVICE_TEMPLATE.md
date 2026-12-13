# SCHEME / SERVICE DOCUMENTATION TEMPLATE

> **Template status:** APPROVED — the documentation template for all catalogue records
> **Template version:** 1.0.0
> **Drafted:** 2026-12-13
> **Approved by:** Project owner
> **Approval date:** 2026-12-13
> **Changes since 0.1.0:** T-1 to T-6 (see `docs/02-government-scheme-catalogue/RESEARCH_METHODOLOGY.md` §17)
>
> Any further change to this template needs the project owner's approval and a new version number.

---

## How to use this template

1. Copy this file to `docs/02-government-scheme-catalogue/<domain>/<central|rajasthan>/<ID>.md`, for example
   `docs/02-government-scheme-catalogue/education/central/EDU-CENT-001.md` (Central) or
   `docs/02-government-scheme-catalogue/education/rajasthan/EDU-RAJ-001.md` (Rajasthan).
   The domain folders are `education`, `healthcare`, `social-welfare` and `identity-civil-documentation`. The file name is the record ID only.
2. Delete this "How to use" block and the `<!-- guidance -->` comments from the copy.
3. Fill in all 15 sections. Keep every heading, even if the section has no sourced content.
4. **Never guess.** If a value has no evidence, use one of these markers:

| Marker | Meaning |
|---|---|
| `UNKNOWN` | Not yet researched. |
| `NOT FOUND` | Researched, but no official source publishes it. |
| `REQUIRES VERIFICATION` | Information exists, but only from an unofficial source, an outdated official source, or conflicting official sources. |
| `NOT APPLICABLE` | The field does not apply to this record (give a reason). |

5. **Cite every fact.** Put the Source ID from `SOURCE_REGISTRY.md` in square brackets after the fact, e.g. `Annual family income ≤ ₹2,50,000 [SRC-0012, p.4]`. Add a page, section or clause number whenever possible.
6. **Keep Central and Rajasthan rules separate.** If a central scheme has a distinct Rajasthan implementation, record the Rajasthan differences in the "Rajasthan variation" fields. Do not merge them into the central rules.
7. Any conflict between official sources is recorded in Section 13.3. Do not silently pick one.

### Three separate stages

A record goes through three stages, and finishing one does not imply the next:

1. **Research** — done by Claude or a research contributor. Recorded as Research Status (§1 and §13.5) and as the fact-status tags below.
2. **Independent verification** — done **only by the project owner**, who checks the record against official government websites and documents (§13.5).
3. **Approval for the JANSAHAYAK knowledge base** — given **only by the project owner** (§13.5).

A record is **not** independently verified just because Claude found and cited an official government source. Claude never fills in the owner-only fields in §13.5.

### Fact-status tags

Use these tags in the **Status** column of any table. They describe the researcher's source check only. They are **not** independent verification.

- `SOURCED` — supported by a current official source, which the researcher opened and cited. This is **not** independent verification by the project owner.
- `PARTIAL` — partly confirmed; the gap is explained in Notes.
- `UNVERIFIED` — from an unofficial or outdated source; must not be shown to citizens as fact.
- `CONFLICT` — official sources disagree; see Section 13.3.

---

## 1. Basic Information

| Field | Value | Status | Source |
|---|---|---|---|
| Scheme/Service ID | `<DOMAIN>-<LEVEL>-<NNN>` e.g. `HLT-RAJ-004` | — | — |
| Official Name (English) | | | |
| Official Name (Hindi) | | | |
| Common Name / Acronym | | | |
| Other Known Names | _(older names, regional names)_ | | |
| Category | Policy / Scheme / Service | | |
| Sub-type | _(e.g. scholarship, pension, insurance, certificate, registration)_ | | |
| Domain | Education & Scholarships / Healthcare & Public Health / Social Welfare & Government Benefits / Identity & Civil Documentation | | |
| Secondary Domain(s) | _(if it also belongs to another domain; the record lives in one domain only)_ | | |
| Government Level | Central / Rajasthan | | |
| Scheme Type (if Central) | Central Sector / Centrally Sponsored / Not Applicable | | |
| Linked Central Record | _(ID of the central record, for a Rajasthan implementation of a central scheme)_ | | |
| Linked State Record(s) | _(IDs of Rajasthan records that implement or top up this scheme)_ | | |
| Governing Policy / Act | _(the policy, Act or rule it comes under, with its ID if catalogued)_ | | |
| Launch / Notification Date | | | |
| Effective Date | | | |
| Current Status | Active / Discontinued / Merged / Superseded / Under Review / Unknown | | |
| Status Detail | _(e.g. "Merged into X from 2025-26", "Applications open each year July–October")_ | | |
| Superseded By / Merged Into | _(ID or name, if applicable)_ | | |
| Supersedes / Replaces | _(ID or name, if applicable)_ | | |
| Priority | P0 / P1 / P2 / P3 | — | — |
| Priority Reasoning | | — | — |
| Research Status | Not Started / In Progress / Research Completed / Requires Further Research _(same value as §13.5; verification and approval are recorded separately in §13.5)_ | — | — |

---

## 2. Responsible Authority

| Field | Value | Status | Source |
|---|---|---|---|
| Ministry / Department (owner) | | | |
| Implementing Agency | _(the body that actually runs it, if different)_ | | |
| Nature of Authority | Central Ministry / State Department / Statutory Authority / Local Body / Other | | |
| Rajasthan Nodal Department | _(for central schemes implemented in Rajasthan)_ | | |
| Field-level Authority | _(e.g. Tehsildar, Block Development Officer, Registrar of Births & Deaths, school principal)_ | | |
| Approving / Sanctioning Authority | _(who decides the application)_ | | |
| Grievance / Appeal Authority | | | |
| Official Helpline | | | |
| Official Grievance Channel | _(official portal or office only)_ | | |

<!-- guidance: For identity documents run by independent statutory authorities (e.g. UIDAI for Aadhaar), name that authority. Do not name a state department as the issuing authority unless it is. -->

---

## 3. Scheme / Service Overview

### 3.1 Purpose
_What the scheme or service is for, in 2–4 sentences, based on official wording. Cite the source._

### 3.2 Plain-language summary
_A short explanation a citizen with no background could understand (≤ 80 words). It must not add facts that are not cited elsewhere in this file._

### 3.3 Target beneficiaries
_Who the scheme is meant for (summary only; detailed rules go in Section 4)._

### 3.4 Coverage
| Field | Value | Status | Source |
|---|---|---|---|
| Geographic coverage | _(All India / All of Rajasthan / specific districts / rural only / urban only)_ | | |
| Funding pattern | _(e.g. Centre:State share; 100% state-funded)_ | | |
| Annual / application cycle | _(Year-round / fixed window / one-time)_ | | |
| Scale (beneficiaries / budget) | _(only if officially published; give the year)_ | | |

### 3.5 Relationship to other schemes
_Overlaps, conflicts, "cannot be combined with" rules, and schemes the citizen should consider instead. Cite the sources._

---

## 4. Eligibility Criteria

<!-- guidance: Write each condition as one row so it can later become a rule in the eligibility engine. Use one condition per row. If a condition is unclear, record it as REQUIRES VERIFICATION. Do not reword it to make it clearer. -->

### 4.1 Structured eligibility conditions — Central (or the only level)

| Rule ID | Parameter | Operator | Value | Unit | Mandatory? | Logic Group | Status | Source |
|---|---|---|---|---|---|---|---|---|
| E-01 | _e.g. age_ | _e.g. ≥_ | _e.g. 60_ | years | Yes | A | | |
| E-02 | _e.g. annual_family_income_ | ≤ | _e.g. 250000_ | INR/year | Yes | A | | |
| E-03 | _e.g. social_category_ | IN | _e.g. SC, ST_ | — | Yes | A | | |

**Combination logic:** _e.g. "All rules in group A must be met" or "A AND (B OR C)"._

**Allowed parameters (suggested vocabulary):** age, gender, residence_state, residence_district, rural_urban, social_category (SC/ST/OBC/EWS/General), minority_status, annual_family_income, income_certificate_held, bpl_status, ration_card_type, nfsa_beneficiary, disability_status, disability_percentage, marital_status, widow_status, occupation, unorganised_worker, education_level, current_course, institution_type, marks_percentage, attendance, family_size, land_holding, pregnancy_status, number_of_children, other (describe).

### 4.2 Rajasthan variation (if applicable)
| Rule ID | Parameter | Operator | Value | Unit | Replaces / Adds to | Status | Source |
|---|---|---|---|---|---|---|---|
| ER-01 | | | | | _(e.g. Replaces E-02)_ | | |

### 4.3 Exclusions / disqualifications
| Rule ID | Exclusion | Status | Source |
|---|---|---|---|
| X-01 | _e.g. Income-tax payer in the family_ | | |

### 4.4 Conditions that cannot be turned into structured rules
_Conditions that need human judgement or a field check (e.g. "destitute", "selected by the Gram Sabha"). JANSAHAYAK must describe these to the citizen, not assess them._

### 4.5 Eligibility notes
_Ambiguous wording, conflicting sources, or year-to-year changes._

---

## 5. Benefits and Entitlements

| Benefit ID | Benefit | Type | Amount / Extent | Frequency | Paid / Delivered How | Status | Source |
|---|---|---|---|---|---|---|---|
| B-01 | | Cash / In-kind / Service / Insurance cover / Certificate / Fee waiver / Loan / Subsidy | | One-time / Monthly / Annual / Per event | DBT / Cashless / In person / Digital document | | |

### 5.1 Rajasthan variation (if applicable)
| Benefit ID | Rajasthan difference | Status | Source |
|---|---|---|---|
| BR-01 | _(e.g. State top-up amount)_ | | |

### 5.2 Benefit conditions and limits
_Caps, instalment conditions, renewal conditions, what is not covered (exclusions for health coverage)._

### 5.3 Fees payable by the citizen (for services)
| Fee item | Amount | Conditions | Status | Source |
|---|---|---|---|---|
| | | _(e.g. normal vs late registration)_ | | |

---

## 6. Required Documents

<!-- guidance: These rows become the citizen's document checklist. Record only documents named in an official source. -->

| Doc ID | Document | Required For | Mandatory? | Accepted Alternatives | Issued By | Format Notes | Status | Source |
|---|---|---|---|---|---|---|---|---|
| D-01 | | All applicants / Specific case (describe) | Yes / No / Conditional | | | _(self-attested copy, original, scan size, etc.)_ | | |

### 6.1 Rajasthan variation (if applicable)
| Doc ID | Document | Difference | Status | Source |
|---|---|---|---|---|
| DR-01 | | | | |

### 6.2 Documents that are themselves catalogued services
_List any required documents that JANSAHAYAK also helps citizens obtain, with their IDs (e.g. Income Certificate → `ICD-RAJ-00X`). This creates dependency chains for citizen journeys._

---

## 7. Information JANSAHAYAK Must Collect

<!-- guidance: The smallest set of data needed for eligibility checks and journey guidance. Collect only what is needed. Mark sensitive fields. -->

| Field ID | Data Point | Why It Is Needed | Linked Rule / Doc | Sensitive? | Required? |
|---|---|---|---|---|---|
| C-01 | _e.g. Age_ | _Eligibility rule E-01_ | E-01 | No | Yes |
| C-02 | _e.g. Caste category_ | _Eligibility rule E-03_ | E-03 | Yes | Yes |

**Data not to be collected:** _(e.g. full Aadhaar number, bank passwords, OTPs)._

---

## 8. Application Process

### 8.1 Application channels
| Channel | Available? | Details / URL | Status | Source |
|---|---|---|---|---|
| Official online portal | Yes / No / UNKNOWN | | | |
| Mobile app | | | | |
| Common Service Centre / e-Mitra kiosk | | | | |
| Government office (in person) | | | | |
| Through an institution (school, college, hospital) | | | | |
| Automatic / no application needed | | | | |

### 8.2 Login / registration prerequisites
_e.g. Rajasthan SSO ID, Jan Aadhaar, OTR on the National Scholarship Portal, mobile number linked to Aadhaar. Cite the sources._

### 8.3 Step-by-step official process
| Step | Actor | Action | Output | Status | Source |
|---|---|---|---|---|---|
| 1 | Citizen | | | | |
| 2 | Verifying officer | | | | |

### 8.4 Timelines
| Item | Value | Status | Source |
|---|---|---|---|
| Application window / deadline | | | |
| Officially published processing time | _(e.g. Public Services Guarantee timelines)_ | | |
| Renewal cycle | | | |
| Validity of output (certificate/card) | | | |

### 8.5 Tracking official application status
_How a citizen checks the official status (portal, SMS, office). JANSAHAYAK's own case status is not the official status._

### 8.6 Rajasthan variation (if applicable)
_Differences in the Rajasthan process, channels or timelines._

---

## 9. JANSAHAYAK Citizen Journey

<!-- guidance: Describe what JANSAHAYAK will do. This is product intent, not an official fact. Do not claim that JANSAHAYAK submits applications unless an authorised integration exists (Section 11). -->

| Stage | What the citizen does | What JANSAHAYAK does | Hand-off point to official channel |
|---|---|---|---|
| Discover | | | |
| Check eligibility (preliminary) | | | |
| Prepare documents | | | |
| Apply | | _(guide only, unless integrated)_ | |
| Track | | | |
| After outcome | | _(e.g. renewal reminder, grievance guidance)_ | |

**Journey dependencies:** _(other catalogued services needed first, by ID)_
**Supported languages / channels:** _UNKNOWN until the product phase decides._

---

## 10. JANSAHAYAK Output

| Output | Description | Required wording / disclaimer |
|---|---|---|
| Preliminary eligibility result | Likely eligible / Likely not eligible / Cannot determine, with reasons | "This is a preliminary check, not a government decision." |
| Document checklist | From Section 6 | |
| Step guide | From Section 8 | |
| Official links | From Section 12 | |
| Other | | |

---

## 11. Digital Integration

| Field | Value | Status | Source |
|---|---|---|---|
| Official portal URL | | | |
| Public API available? | Yes / No / UNKNOWN | | |
| API documentation URL | | | |
| Access conditions | _(e.g. MoU, government partner only, API Setu onboarding)_ | | |
| DigiLocker issued document? | Yes / No / UNKNOWN | | |
| Open data available? | _(e.g. data.gov.in dataset)_ | | |
| Authorised submission possible by JANSAHAYAK? | No (default) / Yes — with authorisation reference | | |
| Integration feasibility | None / Link-out only / Read-only data / Status lookup / Full integration | — | — |
| Integration notes | | | |

> An official portal does not mean an API exists. Mark API fields `UNKNOWN` until there is official evidence.

---

## 12. Official Sources and References

<!-- guidance: Every source listed here must also be in SOURCE_REGISTRY.md with the same Source ID. -->

| Source ID | Official Title | Publishing Authority | URL | Document Type | Publication Date | Effective Date | Last Checked | Sections Supported |
|---|---|---|---|---|---|---|---|---|
| SRC-0000 | | | | Guideline / Notification / Gazette / Circular / Manual / FAQ / Portal page / Act / Rules / Annual report | YYYY-MM-DD or UNKNOWN | | YYYY-MM-DD | _e.g. 4, 5, 6_ |

### 12.1 Unofficial sources used for discovery only
| Description | URL | Used for | Confirmed by an official source? |
|---|---|---|---|
| | | Discovery only | Yes (SRC-xxxx) / No |

---

## 13. Verification and Maintenance

### 13.1 Research and review record
| Field | Value |
|---|---|
| Researched by | |
| First documented | YYYY-MM-DD |
| Last source-checked (research) | YYYY-MM-DD |
| Next review due | YYYY-MM-DD _(suggested: ≤ 6 months; ≤ 3 months for annual-cycle schemes)_ |
| Review trigger events | _(e.g. new academic year, state budget, new guidelines)_ |

### 13.2 Section-level source check (research)
| Section | Status (SOURCED / PARTIAL / UNVERIFIED / UNKNOWN) | Notes |
|---|---|---|
| 1. Basic Information | | |
| 2. Responsible Authority | | |
| 3. Overview | | |
| 4. Eligibility | | |
| 5. Benefits | | |
| 6. Documents | | |
| 8. Application Process | | |
| 11. Digital Integration | | |

### 13.3 Conflicting official information
| Conflict ID | Topic | Source A says | Source B says | Current handling | Resolution status |
|---|---|---|---|---|---|
| CF-01 | | [SRC-xxxx] | [SRC-yyyy] | _(e.g. show both; tell citizen to confirm with office)_ | Open / Resolved (how, date) |

### 13.4 Change log
| Date | Change | Source | Changed by |
|---|---|---|---|
| YYYY-MM-DD | Record created | | |

### 13.5 Research, independent verification and approval status

> **Claude must never fill in, change or tick the fields marked "Project owner only".** Claude may set Research Status, and may set Independent Verification Status = `Pending` and Approval Status = `Draft` or `Awaiting Approval` only. Keep these values identical to the domain's `reports/VERIFICATION_TRACKER.md` and the `MASTER_SERVICE_INDEX.md`.

| Field | Value | Allowed values | Set by |
|---|---|---|---|
| Research Status | | Not Started / In Progress / Research Completed / Requires Further Research | Researcher (Claude) |
| Independent Verification Status | Pending | Pending / In Progress / Verified / Rejected / Requires Re-verification | `Pending`: researcher. All other values: **Project owner only** |
| Verified By | | Name | **Project owner only** |
| Verification Date | | YYYY-MM-DD | **Project owner only** |
| Discrepancies Found | | Differences from official sources, with Source IDs; or `None` | **Project owner only** (the researcher may add correction notes below the table) |
| Approval Status | Draft | Draft / Awaiting Approval / Approved / Rejected | `Draft` / `Awaiting Approval`: researcher. `Approved` / `Rejected`: **Project owner only** |
| Approved By | | Name | **Project owner only** |
| Approval Date | | YYYY-MM-DD | **Project owner only** |
| Approved for Knowledge Base | No | Yes / No. `Yes` only when Independent Verification Status = `Verified` **and** Approval Status = `Approved` | **Project owner only** |

---

## 14. Limitations and Important Notes

- _Known gaps in research._
- _Cases JANSAHAYAK cannot assess (from Section 4.4)._
- _Risks of misleading a citizen (e.g. deadlines that change every year)._
- _Anything citizens must confirm at an official office._

---

## 15. JANSAHAYAK Implementation Readiness

| Criterion | Met? (Yes / Partial / No) | Notes |
|---|---|---|
| Current status confirmed as Active from an official source | | |
| Responsible authority confirmed from an official source | | |
| Eligibility written as structured rules with sources | | |
| Benefits sourced from official sources | | |
| Document list sourced from official sources | | |
| Application process sourced from official sources | | |
| At least one current official guideline / notification in the Source Registry | | |
| Rajasthan variation checked (or confirmed not applicable) | | |
| No open conflicts that affect eligibility or documents | | |
| Last source-checked within the review period | | |

**Readiness level** (describes research and documentation readiness only):

- `R0 — Catalogued` — name, authority and official portal identified only.
- `R1 — Researched` — most sections filled in; important gaps remain.
- `R2 — Research-complete` — all criteria above met except integration.
- `R3 — Journey-ready` — R2 plus the citizen journey and outputs reviewed.

No readiness level means independent verification or approval. Before a record at any level is used in the production knowledge base, §13.5 must show Independent Verification Status = `Verified`, Approval Status = `Approved` and Approved for Knowledge Base = `Yes`, all set by the project owner.

**Current readiness level:** `R0` _(change only when the criteria are met; a name and a portal alone never go above R0)_

**Blocking issues:**
- _List what must be resolved before the next level._
