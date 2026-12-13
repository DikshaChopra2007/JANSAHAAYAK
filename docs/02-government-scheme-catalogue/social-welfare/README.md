# Social Welfare & Government Benefits — Domain Guide

> **Domain ID prefix:** `SW`
> **Research status:** Not Started (Phase 1 created this structure only)
> **Records:** 0

Part of the [Government Scheme & Service Catalogue](../README.md). Records use the [approved template](../../00-templates/SCHEME_SERVICE_TEMPLATE.md).

---

## 1. Domain scope

This domain covers policies, schemes and services from the **Central Government** and the **Government of Rajasthan** whose main purpose falls under Social Welfare & Government Benefits. No other state is in scope.

## 2. What belongs in this domain

Types of records that belong here (categories only; no specific schemes have been researched yet):

- Old-age, widow and disability pensions
- Financial assistance and cash-transfer programmes
- Welfare for women and children (non-medical)
- Food security, ration services and the public distribution system
- Social security programmes, including for unorganised workers
- Family welfare (non-medical)
- Housing-related assistance, where relevant
- Welfare for SC, ST, OBC, minority and EWS groups (other than scholarships)
- Rural and urban welfare programmes for individuals and households

## 3. What belongs outside this domain

| Topic | Correct domain |
|---|---|
| Scholarships and student assistance for any group | Education & Scholarships |
| Health insurance, treatment and maternal health care | Healthcare & Public Health |
| Certificates proving eligibility (income, caste, disability, domicile) and ration-card-style identity documents only where their main purpose is identification. Classify ration services by what the citizen receives; record the reasoning. | Identity & Civil Documentation |

If a record spans domains, give it one primary domain and list the others in template §1 "Secondary Domain(s)". See [methodology §2](../RESEARCH_METHODOLOGY.md#2-domain-classification-rules). Never create a duplicate record in a second domain.

## 4. Folders

| Folder | Purpose |
|---|---|
| [`central/`](central/) | One file per **Central Government** record (`SW-CENT-NNN.md`): central schemes and services, including centrally sponsored schemes, recorded with their national rules. Rajasthan differences go in the record's "Rajasthan variation" sections, or in a linked Rajasthan record. |
| [`rajasthan/`](rajasthan/) | One file per **Government of Rajasthan** record (`SW-RAJ-NNN.md`): Rajasthan-specific schemes and services, and Rajasthan implementations of central schemes that differ materially (linked to the central record). |
| [`reports/`](reports/) | Domain-level tracking: [`RESEARCH_REPORT.md`](reports/RESEARCH_REPORT.md) (research findings, limitations, gaps) and [`VERIFICATION_TRACKER.md`](reports/VERIFICATION_TRACKER.md) (independent verification and approval). |

Each empty folder holds a `.gitkeep`. Delete it once the folder has its first record.

## 5. Record naming

- File name = record ID + `.md`, nothing else: `SW-CENT-001.md`, `SW-RAJ-001.md`.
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
