# JANSAHAYAK — Government Scheme & Service Catalogue

> **Catalogue phase:** Phase 2 — Education & Scholarships research (with extension), awaiting owner review
> **Records in catalogue:** 39, all in Education & Scholarships (Phase 2, extension and final gap research, 2026-12-13). All Pending independent verification and Draft. Other domains not yet researched.
> **Created:** 2026-12-13

---

## 1. Purpose

This catalogue is JANSAHAYAK's research and review record of the government policies, schemes and services the platform will help citizens with. Each record captures, from official sources:

- what the scheme or service is, and who runs it;
- who is eligible, and what they receive;
- which documents are needed;
- how a citizen applies, and how they track the result;
- which official sources support each fact;
- how far the record has been researched, independently verified and approved.

## 2. Relationship with JANSAHAYAK

JANSAHAYAK is a multilingual, AI-powered citizen assistance platform. This catalogue will be the foundation for:

- scheme and service discovery;
- preliminary eligibility checks (never a government decision);
- document requirements and personalised checklists;
- Service-Readiness Case Files;
- a future RAG (retrieval-augmented generation) knowledge base;
- future structured eligibility rules and service workflows.

**Important boundaries:**

- The Markdown record is **our research and review record**. It is not the evidence itself.
- **Official government documents remain the primary evidence.** Every important fact in a record points to one of them through the [Source Registry](SOURCE_REGISTRY.md).
- Only records that the project owner has **independently verified and approved** may enter the production knowledge base.
- The design of structured data extraction and RAG ingestion is out of scope here. It will be done in a separate, later phase.

## 3. Initial scope

### 3.1 Domains

| Domain | Folder | ID prefix |
|---|---|---|
| Education & Scholarships | [`education/`](education/README.md) | `EDU` |
| Healthcare & Public Health | [`healthcare/`](healthcare/README.md) | `HLT` |
| Social Welfare & Government Benefits | [`social-welfare/`](social-welfare/README.md) | `SW` |
| Identity & Civil Documentation | [`identity-civil-documentation/`](identity-civil-documentation/README.md) | `ICD` |

### 3.2 Government levels

| Level | Code | Covers |
|---|---|---|
| Central Government | `CENT` | Central schemes and services for eligible Indian citizens; national programmes; services run by central ministries, departments and agencies, including independent statutory authorities. |
| Government of Rajasthan | `RAJ` | Rajasthan-specific schemes and services; Rajasthan implementations of central programmes **where they differ materially**; state benefits, eligibility variations, procedures and implementing authorities. |

**Rajasthan is the first and only state in this phase.** No other state is researched. Central rules and Rajasthan rules are always recorded separately. We never assume that a central scheme works the same way in Rajasthan.

## 4. Directory structure

```
docs/
├── 00-templates/
│   └── SCHEME_SERVICE_TEMPLATE.md      ← approved 15-section record template (do not edit here)
└── 02-government-scheme-catalogue/
    ├── README.md                       ← this guide
    ├── MASTER_SERVICE_INDEX.md         ← one row per record, across all domains
    ├── RESEARCH_METHODOLOGY.md         ← rules every research phase must follow
    ├── SOURCE_REGISTRY.md              ← one row per official source
    ├── COVERAGE_AND_GAP_ANALYSIS.md    ← coverage matrix and open gaps
    └── <domain>/                       ← education, healthcare, social-welfare, identity-civil-documentation
        ├── README.md                   ← domain scope and contributor instructions
        ├── central/                    ← one .md file per Central record
        ├── rajasthan/                  ← one .md file per Rajasthan record
        └── reports/
            ├── RESEARCH_REPORT.md      ← findings of each research phase for the domain
            └── VERIFICATION_TRACKER.md ← independent verification and approval tracking
```

Empty `central/` and `rajasthan/` folders hold a `.gitkeep` file so that git keeps them. Once a folder has its first real record, delete the `.gitkeep`.

The structure is flat on purpose: one folder per domain and government level. It can hold hundreds of records without more nesting, because IDs give a stable sort order and the Master Index is the main way to navigate.

## 5. Individual record convention

**Every distinct scheme, service or policy has exactly one Markdown file.**

| Rule | Detail |
|---|---|
| File name | `<ID>.md`, e.g. `EDU-CENT-001.md`, `ICD-RAJ-014.md`. Nothing else in the name. |
| Location | `<domain>/central/` for Central records; `<domain>/rajasthan/` for Rajasthan records. |
| Content | A copy of the [approved template](../00-templates/SCHEME_SERVICE_TEMPLATE.md) with all 15 sections kept. |
| One record per file | Never combine multiple schemes in one file. Never split one scheme across multiple files. |
| No duplicates | A scheme mentioned on several websites is still one record. The extra websites become extra sources. |
| Rajasthan implementations | A separate `RAJ` record is created **only** when Rajasthan has materially different eligibility, benefits, documents, procedure or authority. The two records link to each other (template §1 "Linked Central Record" / "Linked State Record(s)"). Otherwise, Rajasthan details go in the "Rajasthan variation" sections of the central record. |
| No padding | Records are never created to increase the count. |

## 6. ID convention

```
<DOMAIN>-<LEVEL>-<NNN>
```

- `DOMAIN`: `EDU`, `HLT`, `SW` or `ICD`.
- `LEVEL`: `CENT` or `RAJ`.
- `NNN`: a three-digit number, starting at `001`, allocated in order **within each domain–level pair**. If there are ever more than 999 records in one pair, the number grows to four digits (`1000`). Existing IDs are not renumbered.
- **IDs are never reused or reassigned**, even if a record is withdrawn, rejected, merged or found to be a duplicate. Such records stay in the index with their status recorded.
- The next free ID for each pair is tracked in the [Master Service Index](MASTER_SERVICE_INDEX.md#3-id-allocation-register).

Source IDs follow a separate scheme (`SRC-NNNN`), described in the [Source Registry](SOURCE_REGISTRY.md).

## 7. Approved template

All records use [`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`](../00-templates/SCHEME_SERVICE_TEMPLATE.md). Its 15 sections must not be removed, renamed or reordered in a record. Changes to the template itself need the project owner's approval and a new template version.

The template is **APPROVED, version 1.0.0** (2026-12-13). Version 1.0.0 resolved the six differences T-1 to T-6 between the draft template and this catalogue (see [RESEARCH_METHODOLOGY.md §17](RESEARCH_METHODOLOGY.md#17-template-alignment-t-1-to-t-6--resolved)). Each record carries its research, independent verification and approval status in template §13.5. Those values must match the Master Index and the domain verification tracker.

## 8. Workflow: research → verification → approval

These three stages are separate. Finishing one stage does not imply the next.

| Stage | Who | Status field | Values |
|---|---|---|---|
| 1. Research | Claude / research contributor | Research Status | Not Started · In Progress · Research Completed · Requires Further Research |
| 2. Independent verification | **Project owner only** | Independent Verification | Pending · In Progress · Verified · Rejected · Requires Re-verification |
| 3. Approval | **Project owner only** | Approval Status | Draft · Awaiting Approval · Approved · Rejected |

### 8.1 Research workflow (per domain phase)

1. The project owner approves the research phase for a domain.
2. The researcher identifies official Central and Rajasthan authorities for the domain and registers sources in the [Source Registry](SOURCE_REGISTRY.md).
3. The researcher discovers candidate records, classifies them (Policy / Scheme / Service), checks for duplicates and allocates IDs ([methodology](RESEARCH_METHODOLOGY.md)).
4. The researcher creates one file per record from the template and fills each field only from cited official sources. Anything else is marked `UNKNOWN`, `NOT FOUND` or `REQUIRES VERIFICATION`.
5. The researcher updates the [Master Service Index](MASTER_SERVICE_INDEX.md), the domain's `reports/RESEARCH_REPORT.md` and `reports/VERIFICATION_TRACKER.md`, and the [Coverage and Gap Analysis](COVERAGE_AND_GAP_ANALYSIS.md).
6. When the record meets the [research completion criteria](RESEARCH_METHODOLOGY.md#15-research-completion-criteria), the researcher sets Research Status to `Research Completed` and Approval Status to `Awaiting Approval`. Independent Verification stays at `Pending`.

### 8.2 Independent verification workflow

1. The project owner checks each record against official government websites and documents.
2. The project owner records the result, verifier, date and any discrepancies in the domain's `VERIFICATION_TRACKER.md`.
3. If there are discrepancies, the record goes back to research (`Requires Further Research`). After it is corrected, verification is set to `Requires Re-verification`.

### 8.3 Approval requirements

- **Claude never marks a record as independently verified or approved**, and never sets Verified By, Verification Date or Approval Status = Approved / Rejected for the owner.
- Claude's own source checks during research are part of research. They are recorded as fact-status tags inside the record (template "Fact-status tags") and are **not** independent verification.
- A record is part of the approved JANSAHAYAK knowledge catalogue only when Independent Verification = `Verified` **and** Approval Status = `Approved`, both set by the project owner.
- Each research phase ends at an approval gate. The next phase starts only after the owner's explicit approval.

## 9. Support for structured data and RAG (future)

The catalogue is designed so that later phases can extract:

- **Structured data** from fixed template fields and tables: ID, official name, domain, level, authority, eligibility rules (template §4, one condition per row), benefits (§5), documents (§6), application steps (§8), fees (§5.3), processing time (§8.4), status, source references (§12), and verification and approval status (from the trackers).
- **Unstructured knowledge** from the official documents listed in the [Source Registry](SOURCE_REGISTRY.md): guidelines, notifications, circulars, PDFs, FAQs and application instructions. The Registry records each document's publisher, dates and related records so that it can be ingested and kept up to date.

To keep this possible, contributors must keep the template's table columns as they are, use the controlled status values, and cite Source IDs instead of loose URLs.

## 10. How to navigate and maintain this catalogue

| I want to… | Go to |
|---|---|
| See every record and its status | [MASTER_SERVICE_INDEX.md](MASTER_SERVICE_INDEX.md) |
| Learn the research rules | [RESEARCH_METHODOLOGY.md](RESEARCH_METHODOLOGY.md) |
| Find or add an official source | [SOURCE_REGISTRY.md](SOURCE_REGISTRY.md) |
| See what is missing | [COVERAGE_AND_GAP_ANALYSIS.md](COVERAGE_AND_GAP_ANALYSIS.md) |
| Work on one domain | The domain's `README.md` (table in §3.1) |
| Verify or approve records | The domain's `reports/VERIFICATION_TRACKER.md` |

**Maintenance rules:**

- Update the index, the tracker, the domain report and the coverage analysis **in the same change** as any record change.
- Never delete a record, source or ID. Change its status instead.
- Review records by the "Next review due" date in template §13.1.
- Do not edit the template from inside this catalogue.
