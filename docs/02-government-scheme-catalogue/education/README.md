# Education & Scholarships — Domain Guide

> **Domain ID prefix:** `EDU`
> **Research status:** Requires Further Research (Phase 2, Phase 2 extension and final gap research, 2026-12-13). Comprehensive research based on the official sources investigated; residual coverage limitations documented. See the [research report](reports/RESEARCH_REPORT.md).
> **Records:** 39 (29 Central, 10 Rajasthan; 11 Research Completed; final gap research 2026-12-13). All Pending independent verification and Draft; none approved for the knowledge base.

Part of the [Government Scheme & Service Catalogue](../README.md). Records use the [approved template](../../00-templates/SCHEME_SERVICE_TEMPLATE.md).

---

## 1. Domain scope

This domain covers policies, schemes and services from the **Central Government** and the **Government of Rajasthan** whose main purpose falls under Education & Scholarships. No other state is in scope.

## 2. What belongs in this domain

Types of records that belong here (categories only; no specific schemes have been researched yet):

- School education schemes (enrolment, retention, learning support)
- Higher education schemes
- Pre-matric, post-matric, merit-based and means-based scholarships, including those for SC/ST/OBC/EWS/minority students
- Initiatives for girls' education
- Student financial assistance, fee reimbursement and fee waivers
- Education loans and interest subsidies
- Hostel assistance for students
- Vocational education and skill-development programmes
- Educational assistance linked to disability (e.g. scholarships or aids for students with disabilities)
- Admission-related government services
- Education certificates and student welfare services

## 3. What belongs outside this domain

| Topic | Correct domain |
|---|---|
| Health check-ups or nutrition programmes delivered in schools, where the main benefit is health | Healthcare & Public Health |
| General income support or pensions for families, even if they have student members | Social Welfare & Government Benefits |
| Caste, income, domicile or disability certificates that students need for scholarships (the scholarship record links to them) | Identity & Civil Documentation |

If a record spans domains, give it one primary domain and list the others in template §1 "Secondary Domain(s)". See [methodology §2](../RESEARCH_METHODOLOGY.md#2-domain-classification-rules). Never create a duplicate record in a second domain.

## 4. Folders

| Folder | Purpose |
|---|---|
| [`central/`](central/) | One file per **Central Government** record (`EDU-CENT-NNN.md`): central schemes and services, including centrally sponsored schemes, recorded with their national rules. Rajasthan differences go in the record's "Rajasthan variation" sections, or in a linked Rajasthan record. |
| [`rajasthan/`](rajasthan/) | One file per **Government of Rajasthan** record (`EDU-RAJ-NNN.md`): Rajasthan-specific schemes and services, and Rajasthan implementations of central schemes that differ materially (linked to the central record). |
| [`reports/`](reports/) | Domain-level tracking: [`RESEARCH_REPORT.md`](reports/RESEARCH_REPORT.md) (research findings, limitations, gaps) and [`VERIFICATION_TRACKER.md`](reports/VERIFICATION_TRACKER.md) (independent verification and approval). |

Each empty folder holds a `.gitkeep`. Delete it once the folder has its first record.

## 5. Record naming

- File name = record ID + `.md`, nothing else: `EDU-CENT-001.md`, `EDU-RAJ-001.md`.
- Central records go only in `central/`, and Rajasthan records only in `rajasthan/`.
- One distinct scheme, service or policy per file. Never combine records.
- IDs come from the [ID allocation register](../MASTER_SERVICE_INDEX.md#3-id-allocation-register) and are never reused.

## 6. How to add a newly researched record

1. Check that the domain's research phase has the owner's approval.
2. Run the duplicate check ([methodology §8](../RESEARCH_METHODOLOGY.md#8-duplicate-detection)) and classify the record ([§3](../RESEARCH_METHODOLOGY.md#3-central-vs-rajasthan-classification), [§4](../RESEARCH_METHODOLOGY.md#4-scheme-vs-service-vs-policy-classification)).
3. Allocate the next ID and update the allocation register.
4. Copy the [template](../../00-templates/SCHEME_SERVICE_TEMPLATE.md) to `central/<ID>.md` or `rajasthan/<ID>.md`, keep all 15 sections, and fill fields only from cited official sources.
5. Register every cited source in the [Source Registry](../SOURCE_REGISTRY.md).
6. Add a row to the [Master Service Index](../MASTER_SERVICE_INDEX.md) and to the [Verification Tracker](reports/VERIFICATION_TRACKER.md) (Independent Verification `Pending`, Approval `Draft`).
7. Update the [Research Report](reports/RESEARCH_REPORT.md) and the [Coverage and Gap Analysis](../COVERAGE_AND_GAP_ANALYSIS.md).

## 7. How to update the domain research report

- At the start of a research phase, fill in §1–§3 of the report (scope, date, status).
- During research, add authorities examined, records discovered and created, status findings, limitations, missing information, conflicts and sources to investigate in the matching sections.
- At the end of the phase, complete §14 (completion assessment) and add an entry to the report's phase history. Only counts taken from real records may appear.

## 8. How to update the verification tracker

- **The researcher (Claude)** adds a row for each new record and keeps **Research Status** up to date. When a record meets the [completion criteria](../RESEARCH_METHODOLOGY.md#15-research-completion-criteria), the researcher sets Approval Status to `Awaiting Approval`.
- **Only the project owner** sets Verification Status (other than `Pending`), Verified By, Verification Date and Approval Status `Approved`/`Rejected`, and records Discrepancies.
- Keep the tracker in step with the [Master Service Index](../MASTER_SERVICE_INDEX.md).
