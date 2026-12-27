# ISKI — Task Register

**Document ID:** ISKI-REG-TASK
**Version:** 1.0
**Status:** Active project register
**Maintained by:** Arena Agent
**Last updated:** 2026-12-27

---

## 1. Purpose

This register tracks assigned work: its purpose, expected output, dependencies, evidence required, review requirements, completion criteria, and whether it needs owner approval.

## 2. Status values

`Open` · `In progress` · `Blocked` · `Awaiting owner decision` · `Completed` · `Deferred` · `Withdrawn`

## 3. Completed work

| ID | Task | Output | Evidence | Completed |
|---|---|---|---|---|
| TASK-001 | Integrate the owner-approved RM-001 amendments R1–R3 into a proper v0.2. | `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.2.md` | Diff against v0.1 shows only the version line and the six authorised insertions; v0.1 preserved byte-identical | 2026-12-27 |
| TASK-002 | Produce the first-session comprehension and reconciliation report (Outputs A–G). | `ISKI_FIRST_SESSION_REPORT_v1.0.md` | All 13 received files read in full; RM-001 discrepancy inspected directly | 2026-12-27 |
| TASK-003 | Retrieve the historical v0.1 versions of the Foundational Identity and Research Charter from the owner's Drive `ISKI` folder. | `02_HISTORICAL/ISKI_FOUNDATIONAL_IDENTITY_v0.1.md`, `02_HISTORICAL/ISKI_RESEARCH_CHARTER_v0.1.md` | Sizes match Drive records; diffs against v0.2 confirm the version history | 2026-12-27 |
| TASK-004 | Establish the controlled document structure and the four project registers. | `00_REGISTERS/` (4 files) and the repository layout | Registers created; historical versions preserved | 2026-12-27 |
| TASK-005 | Amend the Foundational Identity to v0.3 (UIRT definition). | `ISKI_FOUNDATIONAL_IDENTITY_v0.3.md` | Owner decision DEC-005; diff confined to version line, §5, and the revision history | 2026-12-27 |
| TASK-006 | Amend the Research Charter to v0.3 (canonical principles, A–G separation, UIRT alignment). | `ISKI_RESEARCH_CHARTER_v0.3.md` | Owner decisions DEC-003, DEC-004, DEC-005 | 2026-12-27 |

## 4. Authorised work in progress

| ID | Task | Purpose | Expected output | Dependencies | Review | Completion criteria | Owner approval |
|---|---|---|---|---|---|---|---|
| TASK-007 | RM-002 scoping — Islamic Knowledge Domain Map | Identify the major knowledge domains and their relationships. | RM-002 scope document | RM-001 v0.2 accepted; DEC-008 | Agent research; specialist review of domain boundaries | A scope that fixes domains, sources, relationships, and boundaries without collapsing distinctions | Approved (DEC-008) |
| TASK-008 | RM-005 scoping — UIRT Research Specification | Define the hypothesis, variables, possible tests, and falsification criteria. | RM-005 scope document | DEC-005 (definition); Tracks 2–4 for what recognition would mean | Independent adversarial review essential | A specification that is falsifiable, non-circular, and survives adversarial review | Approved (DEC-008) |

## 5. Open work

| ID | Task | Purpose | Expected output | Dependencies | Review | Completion criteria | Owner approval |
|---|---|---|---|---|---|---|---|
| TASK-009 | Specialist review plan for Track 1 | Ensure hadith, Qur'anic, tafsir, and fiqh material receives qualified review. | Short review plan naming required expertise and how reviews are commissioned | None | Owner identifies or authorises reviewers | Plan exists; no high-stakes religious claim treated as verified without it | **Yes — engaging people** |
| TASK-010 | Institutional and investor safeguard options | Answer how the owner preserves mission control with future partners/investors. | Options paper with trade-offs, not a legal recommendation | Governance research | Qualified legal/governance review before any decision | Owner has clear options and consequences | **Yes before any commitment** |
| TASK-011 | Correct minor document-control issues | Fix the stale Inventory note, the Migration Brief date, missing document IDs, and terminology drift. | Corrected migration documents or a recorded correction list | None | Agent; owner informed | No known factual error remains in the migration set | No |
| TASK-012 | Assign a home track to the distributed-capability question (GAP-01) | Give the collective-capability hypothesis an owner and a question ID. | Updated Research Register | DEC-008 | Agent | Question has a track, ID, and priority | No |
| TASK-013 | Decide whether to adopt the additional prohibitions listed only in the Foundational Vision document | Determine whether those prohibitions have standing. | Owner decision recorded | None | Owner | Decision logged | **Yes** |
| TASK-014 | Consider the `ISKI_CORE_DOCUMENTS.md` consolidation | Reduce physical file count while preserving separate logical documents. | Consolidation plan | RM-001 v0.2 and this reconciliation accepted | Owner | No original deleted before the consolidated replacement is checked | **Yes** |

## 6. Restricted work — not authorised

No task in this register may authorise the following without a specific, documented owner authorisation:

- Database schema implementation
- Production corpus ingestion
- Production embeddings or indexes
- Automatic merging of duplicate traditions or records
- Insertion of AI-generated text into source matn
- Modification of original source artifacts
- Production source selection
- Treating technology evaluation as implementation permission
- Treating a proposed pilot as production permission

If an activity's authorisation is ambiguous, stop before the consequential step and record the ambiguity.

## 7. Maintenance rules

1. Record a task when it is proposed, authorised, started, blocked, or completed.
2. Never mark a task complete without evidence.
3. Record the evidence, not just the completion claim.
4. Keep owner-approval requirements explicit.
5. A completed research task is not permanently settled.

---

**END OF TASK REGISTER**
