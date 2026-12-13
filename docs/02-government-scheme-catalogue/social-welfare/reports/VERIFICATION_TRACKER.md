# Social Welfare & Government Benefits — Independent Verification Tracker

> **Domain prefix:** `SW`
> **Records tracked:** 0 (Phase 1, 2026-12-13: empty tracker created)

---

## ⚠ Verification and approval responsibility

**Independent verification and approval are done by the project owner only.**

- Claude (or any research contributor) may check sources **during research**. Those checks are part of research and are recorded inside the record file. They are **not** independent verification.
- **Claude must never** set Verification Status to anything other than `Pending`, fill in **Verified By** or **Verification Date**, or set Approval Status to `Approved` or `Rejected`.
- A record enters the approved JANSAHAYAK knowledge catalogue only when the owner has set Verification Status = `Verified` **and** Approval Status = `Approved`.

---

## 1. Tracker

Keep rows sorted by Scheme ID. Central records first, then Rajasthan.

| Scheme ID | Official Name | Research Status | Verification Status | Verified By | Verification Date | Discrepancies | Approval Status |
|---|---|---|---|---|---|---|---|
| _No records yet_ | | | | | | | |

---

## 2. Status values

| Field | Values | Who sets it |
|---|---|---|
| Research Status | Not Started · In Progress · Research Completed · Requires Further Research | Researcher |
| Verification Status | Pending · In Progress · Verified · Rejected · Requires Re-verification | `Pending`: researcher, when adding the row. **All other values: project owner only** |
| Verified By | Name of the person who verified | **Project owner only** |
| Verification Date | `YYYY-MM-DD` | **Project owner only** |
| Discrepancies | What the owner found that differs from official sources, with Source IDs; or `None` | **Project owner** (the researcher may add "Correction made YYYY-MM-DD: …" notes in reply) |
| Approval Status | Draft · Awaiting Approval · Approved · Rejected | `Draft` / `Awaiting Approval`: researcher. **`Approved` / `Rejected`: project owner only** |

## 3. Workflow

1. **New record:** the researcher adds a row with Research Status `In Progress`, Verification `Pending`, Approval `Draft`.
2. **Research done:** when the [completion criteria](../../RESEARCH_METHODOLOGY.md#15-research-completion-criteria) are met, the researcher sets Research Status `Research Completed` and Approval `Awaiting Approval`.
3. **Owner verifies:** the owner sets Verification `In Progress`, checks the record against official websites and documents, and records the outcome, Verified By, Verification Date and Discrepancies.
4. **Discrepancies found:** the owner sets `Rejected` or leaves `In Progress`. The researcher corrects the record, sets Research Status `Requires Further Research` → `Research Completed`, and the owner sets `Requires Re-verification`.
5. **Approval:** the owner sets Approval `Approved` (or `Rejected`).
6. **After approval:** any material change (eligibility, benefits, documents, fees, procedure, status) sends the record back for owner re-verification. The researcher notes the change under Discrepancies, and the owner sets `Requires Re-verification`.

Keep this tracker in step with the [Master Service Index](../../MASTER_SERVICE_INDEX.md) and the [Coverage and Gap Analysis](../../COVERAGE_AND_GAP_ANALYSIS.md).
