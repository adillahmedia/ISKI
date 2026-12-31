# ISKI — Document Register

**Document ID:** ISKI-REG-DOC
**Version:** 1.0
**Status:** Active project register
**Maintained by:** Arena Agent
**Last updated:** 2026-12-27

---

## 1. Purpose

This register records the identity, version, status, location, authority, and change history of every ISKI-controlled document. It exists so that no document is mistaken for another, no version is lost, and no proposal is confused with an approved decision.

## 2. Status definitions

These states are distinct and must not be used interchangeably.

| Status | Meaning |
|---|---|
| **Drafted** | Text has been prepared. |
| **Proposed** | Presented for consideration; not approved. |
| **Owner-approved** | The project owner has explicitly approved the content or a specific change. |
| **Integrated** | An approved change has been incorporated into the target document. |
| **Ratified** | The document has passed the project's formal adoption process. |
| **Implemented** | An authorised design or decision has been put into operation. |
| **Verified** | Evidence has been examined and confirms the claimed state. |
| **Superseded** | Replaced by a later version; retained for history. |
| **Withdrawn** | No longer in force. |

## 3. Controlled storage

- **Controlled home:** this repository (`adillahmedia/ISKI`, branch `arena/39426489-iski`).
- **Owner's working copy:** Google Drive folder `ISKI`.
- **Rule:** the repository is the version-controlled authority. The Drive folder holds the owner's working copies. Edits are made in the repository first, then mirrored to Drive. Do not edit the two independently.

## 4. Current controlled documents

| ID | Title | Version | Status | Location | Parent | Track | Change history |
|---|---|---|---|---|---|---|---|
| ISKI-FOUNDATION-001 | Foundational Identity | 0.3 | **Ratified** (DEC-029, 2026-12-28) | `ISKI_FOUNDATIONAL_IDENTITY_v0.3.md` | — | All | v0.1 founding draft; v0.2 proposed + rename + reframing; v0.3 UIRT definition; ratified (DEC-029) |
| ISKI-CHARTER-001 | Research Charter | 0.3 | **Ratified** (DEC-029, 2026-12-28) | `ISKI_RESEARCH_CHARTER_v0.3.md` | ISKI-FOUNDATION-001 | All | v0.1 initial; v0.2 parent update + ecosystem; v0.3 principles + A–G note + UIRT; ratified (DEC-029) |
| ISKI-MAP-001 | Research Map | 0.1 | **Ratified** (DEC-029, 2026-12-28) | `ISKI_RESEARCH_MAP_v0.1.md` | ISKI-CHARTER-001 (implied) | All | v0.1 initial; ratified (DEC-029) |
| RM-001 | Source and Authority Framework | 0.3 | **Ratified framework** (DEC-029, 2026-12-28) | `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.3.md` | ISKI-FOUNDATION-001; ISKI-CHARTER-001 | Track 1 | v0.1 initial; v0.2 R1–R3 integrated; v0.3 P-1…P-3 (DEC-012); ratified (DEC-029) |
| ISKI-REPORT-001 | First Session Report: Comprehension and Reconciliation | 1.0 | Agent analysis — not ratified | `ISKI_FIRST_SESSION_REPORT_v1.0.md` | — | All | v1.0 initial; Addendum A (2026-12-27) |
| RM-002-SCOPE | RM-002 Scope — Islamic Knowledge Domain Map | 1.0 | Approved scope — **not** the deliverable | `ISKI_RM-002_SCOPE_v1.0.md` | ISKI-FOUNDATION-001; ISKI-CHARTER-001; ISKI-MAP-001 | Track 1 | v1.0 initial |
| RM-005-SCOPE | RM-005 Scope — UIRT Research Specification | 1.0 | Approved scope — **not** the deliverable | `ISKI_RM-005_SCOPE_v1.0.md` | ISKI-FOUNDATION-001; ISKI-CHARTER-001; ISKI-MAP-001 | Track 5 | v1.0 initial; §10 revised for DEC-009 |
| ISKI-VERIF-001 | Source Verification Protocol | 1.0 | Adopted working method (owner-directed) | `ISKI_SOURCE_VERIFICATION_PROTOCOL_v1.0.md` | RM-001; ISKI-CHARTER-001 | Track 1 (all tracks) | v1.0 initial |
| RM-002 | Islamic Knowledge Domain Map | 1.0 | **Adopted working specification** (DEC-014, 2026-12-28); core docs ratified DEC-029 | `ISKI_RM-002_ISLAMIC_KNOWLEDGE_DOMAIN_MAP_v1.0.md` | RM-001; ISKI-FOUNDATION-001; ISKI-CHARTER-001 | Track 1 | v0.1 initial (five-scheme comparison; CB-01…07); v1.0 adopted — header-only change from v0.1 |
| RM-005 | UIRT Research Specification | 1.0 | **Adopted working specification** (DEC-015, 2026-12-28); protocol only, no experiment | `ISKI_RM-005_UIRT_RESEARCH_SPECIFICATION_v1.0.md` | DEC-005; RM-002; ISKI-FOUNDATION-001; ISKI-CHARTER-001 | Track 5 | v0.1 initial (NR-1; F1–F6; AE-1…7; dissenter pass); v1.0 adopted — header-only change |
| RM-003-SCOPE | RM-003 Scope — Machine-Readable Knowledge Requirements | 1.0 | **Approved scope** (DEC-018, 2026-12-28); authorises RM-003 drafting only | `ISKI_RM-003_SCOPE_v1.0.md` | RM-001 v0.3; RM-002 v1.0; ISKI-VERIF-EX-001/002/003 | Track 2 | v1.0 initial (TASK-019; candidate requirements CR-1…CR-10 from the three exercises) |
| — (migration package) | ARENA Migration Master Brief | 1.0 | Migration reference — not governance | `01_MIGRATION_PACKAGE/ISKI_ARENA_MIGRATION_MASTER_BRIEF_v1.0.md` | — | — | Imported verbatim from Drive (DEC-016/TASK-021); size 14799 verified |
| — (migration package) | ARENA Agent Master Prompt | 1.0 | Migration reference — not governance | `01_MIGRATION_PACKAGE/ISKI_ARENA_AGENT_MASTER_PROMPT_v1.0.md` | — | — | Imported verbatim (TASK-021); size 17510 verified |
| — (migration package) | ARENA First Session Prompt | 1.0 | Proposed operational prompt — not ratified | `01_MIGRATION_PACKAGE/ISKI_ARENA_FIRST_SESSION_PROMPT_v1.0.md` | — | — | Imported verbatim (TASK-021); size 16961 verified |
| — (migration package) | Critical Conversation Handoff | 1.0 | Migration reference | `01_MIGRATION_PACKAGE/ISKI_CRITICAL_CONVERSATION_HANDOFF_v1.0.md` | — | — | Imported verbatim (TASK-021); size 16150 verified |
| — (migration package) | Current Decisions and Outstanding Work | 1.0 | Migration register (historical) | `01_MIGRATION_PACKAGE/ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` | — | — | Imported verbatim (TASK-021); size 15899 verified |
| — (migration package) | Document and Research Inventory | 1.0 | Migration reference (historical) | `01_MIGRATION_PACKAGE/ISKI_DOCUMENT_AND_RESEARCH_INVENTORY_v1.0.md` | — | — | Imported verbatim (TASK-021); size 17218 verified |
| — (migration package) | Foundational Vision and Strategic Context | 1.0 | Migration reference | `01_MIGRATION_PACKAGE/ISKI_FOUNDATIONAL_VISION_AND_STRATEGIC_CONTEXT_v1.0.md` | — | — | Imported verbatim (TASK-021); size 16817 verified |
| — (migration package) | Research and Governance Blueprint | 1.0 | Migration reference | `01_MIGRATION_PACKAGE/ISKI_RESEARCH_AND_GOVERNANCE_BLUEPRINT_v1.0.md` | — | — | Imported verbatim (TASK-021); size 26532 verified |
| RM-001 (instructions) | RM-001 Approved Revision Instructions (R1–R3) | 0.1 | Owner-approved instructions — integrated in RM-001 v0.2 (DEC-001/002) | `01_MIGRATION_PACKAGE/ISKI_RM-001_APPROVED_REVISION_INSTRUCTIONS_v0.1.md` | RM-001 v0.1 → v0.2 | — | Imported from Drive text (TASK-021); size verified |
| RM-003 | Machine-Readable Knowledge Requirements | 0.2 | **Adopted working specification** (DEC-019, 2026-12-28); requirements only, no schema/technology | `ISKI_RM-003_MACHINE_READABLE_KNOWLEDGE_REQUIREMENTS_v0.2.md` | RM-001 v0.3; RM-002 v1.0; RM-003-SCOPE (DEC-018) | Track 2 | v0.1 initial (REQ-01…11 + N-1…6; TASK-023); v0.2 adopted + EX004-P1/P2 + gloss correction (DEC-019) |
| RM-004-SCOPE | RM-004 Scope — AI Ethics and Responsibility Framework | 1.0 | **Approved scope** (DEC-020, 2026-12-28); authorises RM-004 drafting only | `ISKI_RM-004_SCOPE_v1.0.md` | Charter §2.1/§11; Identity; RM-003 v0.2 | Track 4 | v1.0 initial (TASK-026) |
| RM-004 | AI Ethics and Responsibility Framework | 0.2 | **Adopted working framework** (DEC-022, 2026-12-28); framework only, no enforcement design, no efficacy claim | `ISKI_RM-004_AI_ETHICS_AND_RESPONSIBILITY_FRAMEWORK_v0.2.md` | Charter §2.1/§11; RM-003 v0.2; RM-004-SCOPE (DEC-020) | Track 4 | v0.1 initial (P1–P10; C1–C3; TASK-027/028); v0.2 adopted + DEC-021 conclusions FC-1…FC-7 (DEC-022) |
| RM-006-SCOPE | RM-006 Scope — Pluralistic Infrastructure Framework | 1.0 | **Approved scope** (DEC-023, 2026-12-28); authorises RM-006 drafting only | `ISKI_RM-006_SCOPE_v1.0.md` | Identity §6; Charter §§2–3; RM-004 v0.2 FC-5 | Track 6 | v1.0 initial (TASK-031) |
| RM-006 | Pluralistic Infrastructure Framework | 1.0 | **Adopted working framework** (DEC-024, 2026-12-28); framework only, no outreach/standard authorised | `ISKI_RM-006_PLURALISTIC_INFRASTRUCTURE_FRAMEWORK_v1.0.md` | Identity §6; Charter §§2–3; RM-004 v0.2 FC-5; RM-006-SCOPE (DEC-023) | Track 6 | v0.1 initial (boundary; I-1…I-6; TASK-032); v1.0 adopted (DEC-024) |
| RM-007 | Technical Requirements and Risk Assessment | 1.0 | **Adopted working framework** (DEC-026, 2026-12-28); requirements/risk only, no schema/implementation authorised | `ISKI_RM-007_TECHNICAL_REQUIREMENTS_AND_RISK_ASSESSMENT_v1.0.md` | Map §7; RM-003 v0.2; RM-005 v1.0; RM-006 v1.0; RM-007-SCOPE (DEC-025) | Track 7 | v0.1 initial (TR-01…26; TASK-035); v1.0 adopted (DEC-026) |
| RM-008 | Governance, Independence, and Long-Term Stewardship Framework | 1.0 | **Adopted working framework** (DEC-028, 2026-12-28); framework criteria only, no legal instrument/appointment authorised | `ISKI_RM-008_GOVERNANCE_INDEPENDENCE_AND_STEWARDSHIP_FRAMEWORK_v1.0.md` | Map §8; Charter §§13-14; RM-004 v0.2; RM-006 v1.0; RM-008-SCOPE (DEC-027) | Track 8 | v0.1 initial (TASK-038); v1.0 adopted (DEC-028) |
| TASK010-BRIEF | Partner and Funder Options Briefing (TASK-010 phase 1) | 0.1 | Owner accepted all 10 options (DEC-030, 2026-12-28); briefing only, no commitment authorised | `ISKI_PARTNER_OPTIONS_BRIEFING_v0.1.md` | RM-008 §6 F-1…F-5; TASK-010 | Track 8 | v0.1 initial (TASK-043); all options accepted (DEC-030) |
| TASK010-CRIT | Partner Safeguard Criteria (TASK-010 phase 2) | 0.1 | Criteria derived — owner review pending; not legal advice, no commitment authorised | `ISKI_PARTNER_SAFEGUARD_CRITERIA_v0.1.md` | TASK010-BRIEF; RM-008 §6; DEC-030 | Track 8 | v0.1 initial (TASK-045); U-1…U-7 + per-type guardrails |
| G2-EX | Gate G-2 Export/Rebuild Exercise Evidence | 1.0 | Exercise evidence — owner acceptance pending (RM-007 G-2) | `ISKI_GATE_G2_EXPORT_REBUILD_EXERCISE_v1.0.md` | RM-007 v1.0 (TR-21, G-2); RM-006 I-6 | — | v1.0 initial (TASK-040) |
| SCHEMA-SCOPE | Schema Stage Scope — Phase B Completion | 1.0 | **Approved scope** (DEC-031, 2026-12-28); authorises specification drafting only | `ISKI_SCHEMA_STAGE_SCOPE_v1.0.md` | Map §8 Phase B; RM-003 v0.2; EX-001…004 | — | v1.0 initial (TASK-041); scope approved (DEC-031) |
| SCHEMA-SPEC | Schema Specification — Phase B Machine Knowledge Model | 1.0 | **Adopted working specification** (DEC-033, 2026-12-28); specification only, no implementation authorised | `ISKI_SCHEMA_SPECIFICATION_v1.0.md` | RM-003 v0.2; RM-006 v1.0; RM-007 v1.0; SCHEMA-SCOPE (DEC-031) | — | v0.1 initial (13 entities; C-1…C-10; EX fixtures; TASK-046); D-decisions §9.1 (DEC-032); v1.0 adopted (DEC-033) |
| TECHEVAL-SCOPE | Technology Evaluation Scope — Phase E | 1.0 | **Approved scope** (DEC-034, 2026-12-28); authorises desk evaluation only | `ISKI_TECHNOLOGY_EVALUATION_SCOPE_v1.0.md` | Map §8 Phase E; RM-007 v1.0 TRs | — | v1.0 initial (TASK-042); scope approved + executed (DEC-034) |
| TECHEVAL | Technology Evaluation — Phase E | 1.0 | **Adopted working evaluation** (DEC-035, 2026-12-28); desk evaluation only, no selection authorised | `ISKI_TECHNOLOGY_EVALUATION_v1.0.md` | RM-007 v1.0 TR-01…26; SCHEMA-SPEC v1.0; TECHEVAL-SCOPE (DEC-034) | — | v0.1 initial (patterns A–D; TASK-049); v1.0 adopted (DEC-035) |
| SUMMARY-AI | Complete Project Summary for AI Agents | 1.0 | Briefing delivered (owner request); repo documents prevail over summary | `ISKI_PROJECT_SUMMARY_FOR_AI_AGENTS.md` | All ratified/adopted docs; DEC-000a…035 | All | v1.0 initial (TASK-051) |
| RM-008-SCOPE | RM-008 Scope — Governance, Independence, and Long-Term Stewardship | 1.0 | **Approved scope** (DEC-027, 2026-12-28); authorises RM-008 drafting only | `ISKI_RM-008_SCOPE_v1.0.md` | Map §8; Charter P9/P10; RM-006 §5; RM-007 v1.0 | Track 8 | v1.0 initial (TASK-037); scope approved (DEC-027) |
| RM-007-SCOPE | RM-007 Scope — Technical Requirements and Risk Assessment | 1.0 | **Approved scope** (DEC-025, 2026-12-28); authorises RM-007 drafting only | `ISKI_RM-007_SCOPE_v1.0.md` | Map §7; RM-003 v0.2; RM-005 v1.0; RM-006 v1.0; DEC-017 | Track 7 | v1.0 initial (TASK-034); scope approved (DEC-025) |
| ISKI-VERIF-EX-001 | Track 1 Verification Exercise 001 (TASK-015) | 1.0 | Agent analysis — not scholarly authentication, not ratified | `ISKI_TRACK1_VERIFICATION_EXERCISE_001_v1.0.md` | RM-001; ISKI-VERIF-001 | Track 1 | v1.0 initial (intention-ḥadīth cluster + Q 1:4 contrast; proposals P-1…P-3) |
| ISKI-VERIF-EX-002 | Track 1 Verification Exercise 002 (TASK-016) | 1.0 | Agent analysis — not scholarly authentication, not ratified | `ISKI_TRACK1_VERIFICATION_EXERCISE_002_v1.0.md` | RM-001 v0.3; ISKI-VERIF-001 | Track 1 | v1.0 initial (mistake/forgetfulness/compulsion cluster; many debated routes; tests P-1…P-3) |
| ISKI-VERIF-EX-003 | Track 1 Verification Exercise 003 (TASK-018) | 1.0 | Agent analysis — not scholarly authentication, not ratified, no doctrinal adjudication | `ISKI_TRACK1_VERIFICATION_EXERCISE_003_v1.0.md` | RM-001 v0.3; RM-002 §9; ISKI-VERIF-001 | Track 1 | v1.0 initial ("two weighty things" cluster; Sunni/Shīʿī symmetric recording; Shīʿī Tier-1 gap E-3) |
| ISKI-VERIF-EX-004 | Track 1 Verification Exercise 004 (TASK-024) | 1.0 | Agent analysis — not authentication, not ratified, no ruling | `ISKI_TRACK1_VERIFICATION_EXERCISE_004_v1.0.md` | RM-001 v0.3; RM-002 v1.0; RM-003 v0.1 | Track 1→2 | v1.0 initial (Q5:6 readings; RM-003 non-ḥadīth re-test; EX004-P1/P2) |

**Note on identifiers:** `ISKI-FOUNDATION-001` and `RM-001` carry their original internal IDs. `ISKI-CHARTER-001` and `ISKI-MAP-001` were assigned by the agent on 2026-12-27 because the source documents had no internal ID. These assignments are document-control acts, not owner policy decisions.

## 5. Historical documents (superseded, retained)

| ID | Title | Version | Status | Location | Replaced by |
|---|---|---|---|---|---|
| ISKI-FOUNDATION-001 | Foundational Identity | 0.1 | Superseded | `02_HISTORICAL/ISKI_FOUNDATIONAL_IDENTITY_v0.1.md` | v0.2 |
| ISKI-FOUNDATION-001 | Foundational Identity | 0.2 | Superseded | `02_HISTORICAL/ISKI_FOUNDATIONAL_IDENTITY_v0.2.md` | v0.3 |
| ISKI-CHARTER-001 | Research Charter | 0.1 | Superseded | `02_HISTORICAL/ISKI_RESEARCH_CHARTER_v0.1.md` | v0.2 |
| ISKI-CHARTER-001 | Research Charter | 0.2 | Superseded | `02_HISTORICAL/ISKI_RESEARCH_CHARTER_v0.2.md` | v0.3 |
| RM-001 | Source and Authority Framework | 0.1 | Superseded | `02_HISTORICAL/ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.1.md` | v0.2 |
| RM-001 | Source and Authority Framework | 0.2 | Superseded | `02_HISTORICAL/ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.2.md` | v0.3 |
| RM-002 | Islamic Knowledge Domain Map | 0.1 | Superseded (adopted as v1.0, DEC-014) | `02_HISTORICAL/ISKI_RM-002_ISLAMIC_KNOWLEDGE_DOMAIN_MAP_v0.1.md` | v1.0 |
| RM-005 | UIRT Research Specification | 0.1 | Superseded (adopted as v1.0, DEC-015) | `02_HISTORICAL/ISKI_RM-005_UIRT_RESEARCH_SPECIFICATION_v0.1.md` | v1.0 |
| RM-003 | Machine-Readable Knowledge Requirements | 0.1 | Superseded (adopted as v0.2, DEC-019) | `02_HISTORICAL/ISKI_RM-003_MACHINE_READABLE_KNOWLEDGE_REQUIREMENTS_v0.1.md` | v0.2 |
| RM-004 | AI Ethics and Responsibility Framework | 0.1 | Superseded (adopted as v0.2, DEC-022) | `02_HISTORICAL/ISKI_RM-004_AI_ETHICS_AND_RESPONSIBILITY_FRAMEWORK_v0.1.md` | v0.2 |
| RM-006 | Pluralistic Infrastructure Framework | 0.1 | Superseded (adopted as v1.0, DEC-024) | `02_HISTORICAL/ISKI_RM-006_PLURALISTIC_INFRASTRUCTURE_FRAMEWORK_v0.1.md` | v1.0 |
| RM-007 | Technical Requirements and Risk Assessment | 0.1 | Superseded (adopted as v1.0, DEC-026) | `02_HISTORICAL/ISKI_RM-007_TECHNICAL_REQUIREMENTS_AND_RISK_ASSESSMENT_v0.1.md` | v1.0 |
| RM-008 | Governance, Independence, and Long-Term Stewardship Framework | 0.1 | Superseded (adopted as v1.0, DEC-028) | `02_HISTORICAL/ISKI_RM-008_GOVERNANCE_INDEPENDENCE_AND_STEWARDSHIP_FRAMEWORK_v0.1.md` | v1.0 |
| SCHEMA-SPEC | Schema Specification — Phase B Machine Knowledge Model | 0.1 | Superseded (adopted as v1.0, DEC-033) | `02_HISTORICAL/ISKI_SCHEMA_SPECIFICATION_v0.1.md` | v1.0 |
| TECHEVAL | Technology Evaluation — Phase E | 0.1 | Superseded (adopted as v1.0, DEC-035) | `02_HISTORICAL/ISKI_TECHNOLOGY_EVALUATION_v0.1.md` | v1.0 |

**Integrity note:** RM-001 v0.1 was preserved byte-identical to the supplied source (SHA-256 `017c9b124e3afda9…`). The Foundational Identity v0.1 and Research Charter v0.1 files were retrieved from the owner's Drive `ISKI` folder and match the sizes recorded there.

## 6. Migration and operational documents

These are handoff aids. They do not replace the core documents and do not independently create governance authority. They are not versioned as controlled ISKI documents.

| Filename | Version | Status |
|---|---|---|
| `ISKI_ARENA_MIGRATION_MASTER_BRIEF_v1.0.md` | (none stated) | Migration reference |
| `ISKI_ARENA_AGENT_MASTER_PROMPT_v1.0.md` | 1.0 | Proposed operating prompt |
| `ISKI_FOUNDATIONAL_VISION_AND_STRATEGIC_CONTEXT_v1.0.md` | 1.0 | Migration reference |
| `ISKI_RESEARCH_AND_GOVERNANCE_BLUEPRINT_v1.0.md` | 1.0 | Proposed operational blueprint |
| `ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` | 1.0 | Proposed migration reference |
| `ISKI_DOCUMENT_AND_RESEARCH_INVENTORY_v1.0.md` | 1.0 | Proposed migration reference |
| `ISKI_CRITICAL_CONVERSATION_HANDOFF_v1.0.md` | 1.0 | Migration reference |
| `ISKI_ARENA_FIRST_SESSION_PROMPT_v1.0.md` | 1.0 | Proposed operational prompt |

## 7. Registers

| ID | Title | Location |
|---|---|---|
| ISKI-REG-DOC | Document Register | `00_REGISTERS/DOCUMENT_REGISTER.md` |
| ISKI-REG-DEC | Decision Log | `00_REGISTERS/DECISION_LOG.md` |
| ISKI-REG-RES | Research Register | `00_REGISTERS/RESEARCH_REGISTER.md` |
| ISKI-REG-TASK | Task Register | `00_REGISTERS/TASK_REGISTER.md` |

## 8. Research deliverables

| ID | Deliverable | Track | Status | Location |
|---|---|---|---|---|
| RM-001 | Source and Authority Framework | 1 | Exists — v0.3, proposed not ratified | `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.3.md` |
| RM-002 | Islamic Knowledge Domain Map | 1 | v1.0 **adopted** 2026-12-28 (DEC-014); v0.1 draft superseded | `ISKI_RM-002_ISLAMIC_KNOWLEDGE_DOMAIN_MAP_v1.0.md` |
| RM-003 | Machine-Readable Knowledge Requirements | 2 | v0.2 **adopted** 2026-12-28 (DEC-019) | `ISKI_RM-003_MACHINE_READABLE_KNOWLEDGE_REQUIREMENTS_v0.2.md` |
| RM-004 | AI Ethics and Responsibility Framework | 4 | v0.2 **adopted** 2026-12-28 (DEC-022) | `ISKI_RM-004_AI_ETHICS_AND_RESPONSIBILITY_FRAMEWORK_v0.2.md` |
| RM-005 | UIRT Research Specification | 5 | v1.0 **adopted** 2026-12-28 (DEC-015); protocol only, no experiment | `ISKI_RM-005_UIRT_RESEARCH_SPECIFICATION_v1.0.md` |
| RM-006 | Pluralistic Infrastructure Framework | 6 | v1.0 **adopted** 2026-12-28 (DEC-024) | `ISKI_RM-006_PLURALISTIC_INFRASTRUCTURE_FRAMEWORK_v1.0.md` |
| RM-007 | Technical Requirements and Risk Assessment | 7 | v1.0 **adopted** 2026-12-28 (DEC-026) | `ISKI_RM-007_TECHNICAL_REQUIREMENTS_AND_RISK_ASSESSMENT_v1.0.md` |
| RM-008 | Governance, Independence, and Long-Term Stewardship Framework | 8 | v1.0 **adopted** 2026-12-28 (DEC-028); Phase A complete | `ISKI_RM-008_GOVERNANCE_INDEPENDENCE_AND_STEWARDSHIP_FRAMEWORK_v1.0.md` |

Completion of these deliverables does not authorise production implementation.

## 9. Maintenance rules

1. Record a document when it is created, revised, superseded, ratified, or withdrawn.
2. Never delete a historical version.
3. Never overwrite a source document with a summary.
4. Record the source of authority for every status change.
5. A filename never establishes a version; the internal metadata does.
6. When a document is revised, update this register and the Decision Log in the same pass.

---

**END OF DOCUMENT REGISTER**
