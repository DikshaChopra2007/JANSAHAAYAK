# Research Methodology

> **Applies to:** every research phase of the JANSAHAYAK Government Scheme & Service Catalogue.
> **Version:** 1.1 (2026-12-13: template alignment T-1 to T-6 recorded)
> **Changes to this methodology need the project owner's approval.** Record each change in §18.

---

## Core principles

1. **Official government sources are the primary factual authority.**
2. **Third-party websites** (blogs, coaching sites, news, commercial scheme aggregators) may be used to *discover* candidate schemes. They are **never** final evidence for eligibility, benefits, documents, fees, deadlines or procedures.
3. **Every important factual claim has a traceable source:** a Source ID from the [Source Registry](SOURCE_REGISTRY.md), with a page, section or clause number where possible.
4. **Unknown information is marked explicitly** as `UNKNOWN`, `NOT FOUND` or `REQUIRES VERIFICATION`, and never filled in by inference.
5. **Nothing is invented:** no eligibility requirements, benefits, documents, fees, timelines, URLs or application procedures.
6. **A portal does not prove that an API exists.** Integration fields stay `UNKNOWN` until there is official API documentation or an official access policy.
7. **A scheme listed online is not proof that it is currently active.** Status needs current evidence (§7).
8. **Research completion is not independent verification, and neither is approval.** These are three separate stages ([README §8](README.md#8-workflow-research--verification--approval)).

---

## 1. Research objectives

For each domain and government level in scope, the research must:

- find the policies, schemes and services that citizens in Rajasthan can use, from the Central Government and the Government of Rajasthan;
- record each one as a single, correctly classified record using the [approved template](../00-templates/SCHEME_SERVICE_TEMPLATE.md);
- tie every material fact to an official source;
- make gaps, conflicts and uncertainty visible instead of hiding them;
- produce records that the project owner can verify independently.

Research is done **one domain at a time**, and only after the owner approves that domain's phase.

## 2. Domain classification rules

Each record has **one primary domain**:

| Domain | Belongs here when the record's main purpose is… |
|---|---|
| Education & Scholarships | learning, enrolment, scholarships, fee support, student welfare, skills or vocational training, education certificates |
| Healthcare & Public Health | medical care, health insurance or cashless treatment, maternal and child health, immunisation, disease programmes, health registrations or cards |
| Social Welfare & Government Benefits | income support, pensions, food security and PDS, social security, housing, welfare for women and children, SC/ST/OBC/minority/EWS groups, unorganised workers |
| Identity & Civil Documentation | proving identity or civil status: birth/death/marriage registration, caste/income/domicile/disability certificates, identity documents, corrections and renewals |

**Tie-break rules:**

1. Classify by **what the citizen receives**, not by which department runs it. For example, a disability *certificate* is Identity & Civil Documentation, while a disability *pension* is Social Welfare.
2. Scholarships for any group (including SC/ST/OBC/minority students) go under Education.
3. Health benefits for a welfare group go under Healthcare if the benefit is medical care or coverage.
4. If a record really spans two domains, pick one primary domain and list the other in template §1 "Secondary Domain(s)". **Never create a second record in the other domain.**
5. If the classification is uncertain, record the reasoning in the domain research report and flag it for the owner.

## 3. Central vs Rajasthan classification

| Situation | Classification |
|---|---|
| Designed and owned by a central ministry, department or statutory authority (Central Sector or Centrally Sponsored) | `CENT` record |
| Designed and owned by a Government of Rajasthan department | `RAJ` record |
| Central scheme implemented in Rajasthan with **materially different** eligibility, benefits, documents, procedure, portal or authority (e.g. a state top-up, a different income limit, applications through a state portal) | `CENT` record **plus** a linked `RAJ` record that documents only the differences and Rajasthan procedure |
| Central scheme implemented in Rajasthan **with no material difference** | `CENT` record only; template "Rajasthan variation" sections say "No material variation found" with a source |
| Rajasthan scheme that merges or co-brands a central scheme (combined name, shared beneficiary base) | Separate `CENT` and `RAJ` records, linked, with the relationship explained in template §3.5 |
| Service delivered in Rajasthan under a central Act but administered by the state (e.g. registrations under central law, issued by state officials) | Classify by the **administering authority** that the citizen deals with, and record the governing Act in template §1 "Governing Policy / Act" |

Rules:

- Never merge central and Rajasthan eligibility rules into one list. Use template §4.1 for central (or single-level) rules and §4.2 for Rajasthan variations.
- Never assume that a central scheme's rules apply unchanged in Rajasthan. Look for Rajasthan implementation guidelines. If none are found, record that in the research report.
- **No other state is researched** in this phase.

## 4. Scheme vs service vs policy classification

| Type | Definition | Example of what to look for (illustrative, not research) |
|---|---|---|
| **Policy** | A government framework, rule, Act or policy direction. It does not, on its own, give a citizen a benefit or a process to follow. | A national education policy; a state policy setting reservation rules |
| **Scheme** | A programme giving benefits, assistance, entitlements or interventions to eligible beneficiaries. | A scholarship, pension, insurance or cash-transfer programme |
| **Service** | A citizen-facing administrative process: obtaining a certificate, registering an event, updating records, or applying for a government service. | Issuing a certificate, registering a birth, correcting a record |

Rules:

- **One programme, one record.** A scheme's application process is part of the scheme record, not a separate service record.
- Create a separate **Service** record only for a standalone administrative process that citizens use for many purposes (e.g. obtaining an income certificate, which many schemes need). Scheme records link to it in template §6.2.
- **Policies** are catalogued only where they govern citizen-facing schemes or services. They are contextual knowledge; template §9 states "No direct citizen journey" and their readiness is judged on that basis.
- If one policy creates several schemes, each scheme is its own record and all of them link to the policy record.

## 5. Official source identification

Sources are used in this order of priority:

1. Official Central Government ministry and department websites.
2. Official Government of Rajasthan department websites.
3. Official scheme portals.
4. Gazette notifications and official government notifications.
5. Official scheme guidelines and operational manuals.
6. Official application portals.
7. Official government reports and annual reports.

A source is "official" when it is published by the responsible government body on a government-controlled domain, or is an official document (gazette, notification, guideline) published by that body. Websites of statutory authorities and of government bodies acting on their behalf count as official for their own services. When it is unclear whether a domain belongs to the government, register the source with a Reliability Note and treat it as `REQUIRES VERIFICATION`.

## 6. Government notification and guideline research

For each record, the researcher looks for, in order:

1. the latest operational guidelines or scheme document;
2. the notification, order or gazette that created or last changed the scheme;
3. the official FAQs and application instructions;
4. circulars that change eligibility, benefits, amounts, documents or deadlines;
5. for Rajasthan: state implementation guidelines, department orders, and Public Services Guarantee / timeline notifications where published.

Each document found is registered in the Source Registry with its publication and effective dates. If a document mentioned elsewhere cannot be found or opened, record it as a gap (§13).

## 7. Active / discontinued status identification

A record's **Current Status** must be supported by current evidence:

| Status | Evidence needed |
|---|---|
| Active | An official source dated within the current or previous financial year showing that the scheme is operating (e.g. current guidelines, an application window open now, current-year budget or allocation, a current notification) |
| Discontinued | An official order or notification ending the scheme, or an official statement that it has closed |
| Merged | An official source naming the scheme it was merged into |
| Superseded | An official source naming the replacing scheme |
| Under Review | An official source saying that the scheme is suspended, paused or under revision |
| Unknown | Nothing above was found |

- If a portal exists but there is no current-year evidence, the status is `Unknown`, not `Active`.
- Record the evidence and its date in template §1 "Status Detail".
- **Discontinued, merged and superseded records are kept** for history. They are not deleted, and they link to their successors.

## 8. Duplicate detection

Before allocating an ID, the researcher checks:

1. the [Master Service Index](MASTER_SERVICE_INDEX.md), including retired IDs, for the same official name, common name, acronym or earlier names;
2. other domains, for the same programme under a different primary domain;
3. the other government level, for a central/Rajasthan counterpart.

It is the same record (no new ID) when the official name, owning authority and benefit are the same, even if the record is described on several websites or in several languages.

It is a new, linked record only under the rules in §3 (material Rajasthan variation) or §4 (standalone service).

Renamed schemes stay as one record; the old names go in template §1 "Other Known Names". A scheme replaced by a new scheme with different rules gets a new record, and the old record is marked `Superseded`.

## 9. Scheme ID allocation

- Format: `<DOMAIN>-<LEVEL>-<NNN>` ([README §6](README.md#6-id-convention)).
- Take the next free ID from the [ID allocation register](MASTER_SERVICE_INDEX.md#3-id-allocation-register), then increase the register **in the same change**.
- An ID is allocated only once the duplicate check (§8) has passed.
- IDs are permanent and never reused. Retired IDs are listed in the index §4.
- An ID does not encode priority, status or record type. Those are fields.

## 10. Individual Markdown file creation

1. Copy [`SCHEME_SERVICE_TEMPLATE.md`](../00-templates/SCHEME_SERVICE_TEMPLATE.md) to `<domain>/<central|rajasthan>/<ID>.md`.
2. Remove the template's "How to use" block and `<!-- guidance -->` comments from the copy. Keep all 15 numbered section headings in order.
3. Fill each field only from cited sources. Fill empty fields with the uncertainty markers (§13–§14).
4. Add the record to the Master Index, the domain's Verification Tracker and the domain's Research Report.
5. If this is the folder's first record, delete the folder's `.gitkeep`.

## 11. Source traceability

- Every material fact cites a Source ID in square brackets, e.g. `[SRC-0042, §3.2]`.
- Every Source ID cited in a record appears in that record's template §12 table **and** in the central [Source Registry](SOURCE_REGISTRY.md).
- Discovery-only (unofficial) sources go in template §12.1 and are never cited as evidence.
- Material facts are: eligibility, exclusions, benefits and amounts, documents, fees, timelines and deadlines, procedure steps, authority, status, and URLs of official portals.
- A fact without a citation is treated as `UNVERIFIED`.

## 12. Recording conflicting information

When official sources disagree (e.g. a portal FAQ and the scheme guidelines give different income limits):

1. Record both positions with citations in template §13.3, mark the affected rows `CONFLICT`, and do not pick one silently.
2. Note which source is newer and which one has higher authority (gazette or notification > guideline > FAQ > portal page). This is context, not a resolution.
3. List the conflict in the domain research report and in [COVERAGE_AND_GAP_ANALYSIS.md](COVERAGE_AND_GAP_ANALYSIS.md#6-conflicting-official-information).
4. A conflict is resolved only by newer official evidence, or by the owner's decision during verification. Record how it was resolved and the date.
5. While a conflict about eligibility or documents is open, the record cannot reach `Research Completed`.

## 13. Handling unavailable information

| Situation | Marker | Also do |
|---|---|---|
| Not researched yet | `UNKNOWN` | — |
| Searched official sources; nothing published | `NOT FOUND` | Record where you searched in the domain research report |
| Official source exists but can't be opened (broken link, login wall, scanned-only PDF that can't be read) | `REQUIRES VERIFICATION` | Register the source with a Reliability Note; log it under "Outdated or inaccessible sources" in the gap analysis |
| Field does not apply | `NOT APPLICABLE` | Give the reason |

## 14. Recording uncertain or outdated information

- Information that is only from an unofficial source: tag `UNVERIFIED` and mark `REQUIRES VERIFICATION`. Never present it as fact.
- An official source older than the current scheme cycle, or likely to have been replaced (e.g. previous-year amounts or deadlines): cite it, record its date, tag `PARTIAL`, and note in the record that it may be out of date.
- Values that change every cycle (deadlines, application windows, amounts revised each year): always record the cycle or year they apply to.
- Hindi and English versions that disagree: treat as a conflict (§12).

## 15. Research completion criteria

A record may be set to **Research Completed** only when:

1. all 15 template sections are present, and each field is filled with cited information or an explicit marker;
2. classification (domain, level, record type) and the duplicate check are done;
3. Current Status is backed by evidence (§7);
4. responsible authority, eligibility (§4), benefits (§5), documents (§6) and the application process (§8) are each either cited from an official source or explicitly marked, with the gap logged;
5. Rajasthan variation has been checked (for central records) or the link to the central record is in place (for Rajasthan records);
6. no conflict about eligibility or documents is open;
7. every cited Source ID exists in the Source Registry;
8. the Master Index, Verification Tracker and Research Report have been updated.

If the criteria can't be met after a reasonable search, set **Requires Further Research** and list what is missing.

Research Completed does **not** mean verified or approved. When setting it, the researcher sets Approval Status to `Awaiting Approval` and leaves Independent Verification at `Pending`.

## 16. Independent verification requirements

- **Independent verification is the project owner's responsibility.** Claude can check sources during research, but that is research, not independent verification.
- **Claude must never:**
  - set Independent Verification to `In Progress`, `Verified`, `Rejected` or `Requires Re-verification`;
  - set Approval Status to `Approved` or `Rejected`;
  - fill in the Verified By, Verification Date, Discrepancies Found, Approved By, Approval Date or Approved for Knowledge Base fields (template §13.5);
  - describe a record as verified or approved in any report.
- The owner checks each record against official websites and documents, then records the outcome and any discrepancies in the domain `VERIFICATION_TRACKER.md`.
- If there are discrepancies, the record goes back to research. After correction, Research Status is set again and the owner sets `Requires Re-verification`.
- Only records with Independent Verification = `Verified`, Approval Status = `Approved` and Approved for Knowledge Base = `Yes` (all set by the owner) may enter the production knowledge base.
- A material change to an approved record (eligibility, benefits, documents, fees, procedure or status) needs re-verification. The researcher flags it in the tracker's discrepancy notes, and the owner changes the status.

## 17. Template alignment (T-1 to T-6) — resolved

The draft template (v0.1.0, committed in `f479114`) differed from the catalogue rules in six ways. On 2026-12-13 the owner approved fixing them, and they were resolved in **template v1.0.0** ([`docs/00-templates/SCHEME_SERVICE_TEMPLATE.md`](../00-templates/SCHEME_SERVICE_TEMPLATE.md)). All 15 sections and their order are unchanged.

| # | Was (v0.1.0) | Now (v1.0.0) |
|---|---|---|
| T-1 | Header "DRAFT — PENDING APPROVAL" | Header "APPROVED", version 1.0.0, approved by the project owner on 2026-12-13 |
| T-2 | Example path `.../education/services/EDU-CENT-001_<short-slug>.md` | `<domain>/<central\|rajasthan>/<ID>.md`, e.g. `education/central/EDU-CENT-001.md`, `education/rajasthan/EDU-RAJ-001.md` |
| T-3 | §1 Research Status "Discovered / Partially Verified / Verified" | Not Started / In Progress / Research Completed / Requires Further Research; verification and approval are kept separate (§13.5) |
| T-4 | No independent-verification or approval fields | New §13.5 with Research Status, Independent Verification Status, Verified By, Verification Date, Discrepancies Found, Approval Status, Approved By, Approval Date and Approved for Knowledge Base. Owner-only fields are marked, and Claude never fills them in |
| T-5 | Readiness `R2 — Verified` | `R2 — Research-complete` (same meaning). The template now says that no readiness level implies verification or approval |
| T-6 | Fact tag `VERIFIED` | Fact tag `SOURCED`, defined as "supported by a current official source opened and cited by the researcher; not independent verification" |

To match T-6, the template's other research-stage wording was also changed so that "verified" is not used for research:

- §13.1 "Verification record" → "Research and review record"; "Last verified" → "Last source-checked (research)".
- §13.2 "Section-level verification" → "Section-level source check (research)".
- §12 column "Last Verified" → "Last Checked" (matches the Source Registry).
- §12.1 "Verified by official source?" → "Confirmed by an official source?".
- §15 criteria "verified" → "confirmed" / "sourced".
- "How to use" step 3 "verified content" → "sourced content".

**Field mapping between the record, tracker and index:**

| Template §13.5 | Domain verification tracker | Master Service Index |
|---|---|---|
| Research Status | Research Status | Research Status |
| Independent Verification Status | Verification Status | Independent Verification |
| Verified By / Verification Date | Verified By / Verification Date | — |
| Discrepancies Found | Discrepancies | — |
| Approval Status | Approval Status | Approval Status |
| Approved By / Approval Date / Approved for Knowledge Base | — (kept in the record) | — |

## 18. Methodology change log

| Date | Version | Change | Approved by |
|---|---|---|---|
| 2026-12-13 | 1.0 | Initial methodology (Phase 1) | _Pending owner approval_ |
| 2026-12-13 | 1.1 | §17 rewritten: template differences T-1 to T-6 resolved in template v1.0.0; §16 now names the §13.5 owner-only fields | _Pending owner approval_ |
