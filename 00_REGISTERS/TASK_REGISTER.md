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
| TASK-009 | Adopt the agent source-verification protocol (replaces the earlier specialist-review-plan task). | `ISKI_SOURCE_VERIFICATION_PROTOCOL_v1.0.md` | DEC-009; escalation rule in force | 2026-12-27 |
| TASK-012 | Assign a home track to the distributed-capability question (GAP-01). | Research Register updated; RM-005 §9 | Home Track 5, supporting Track 7; question RQ-05-07; H-DIST retained | 2026-12-27 |
| TASK-015 | First Track 1 verification exercise — apply RM-001's distinctions to a worked example. | `ISKI_TRACK1_VERIFICATION_EXERCISE_001_v1.0.md` | Evidence tables per ISKI-VERIF-001 §7; no authentication claim made; proposals P-1…P-3 recorded for owner | 2026-12-27 |
| TASK-016 | Second Track 1 verification exercise — "mistake, forgetfulness, and compulsion" cluster (candidate delegated to agent, DEC-013). | `ISKI_TRACK1_VERIFICATION_EXERCISE_002_v1.0.md` | Evidence tables per ISKI-VERIF-001 §7; route-scoped assessments unflattened; no authentication or ruling made; RM-001 v0.3 P-1…P-3 tested load-bearing; escalations E-1…E-4 recorded | 2026-12-27 |
| TASK-017 | Incorporate RM-001 amendments P-1…P-3 into v0.3 (owner agreed, DEC-012). | `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.3.md` | Diff v0.2→v0.3 confined to version line + three insertions; v0.2 preserved unmodified in `02_HISTORICAL/`; categories A–G intact | 2026-12-27 |
| TASK-018 | Third Track 1 verification exercise — "two weighty things" (Thaqalayn) cluster across Sunni and Shīʿī collections (cross-tradition test, EX-002 §9). | `ISKI_TRACK1_VERIFICATION_EXERCISE_003_v1.0.md` | Symmetric recording of occurrences/assessments/readings; no authentication or adjudication; RM-002 §9 tradition axis tested; escalations E-1…E-4 (incl. Shīʿī Tier-1 retrieval gap) | 2026-12-27 |
| TASK-019 | Draft RM-003 scope (Machine-Readable Knowledge Requirements), absorbing candidate requirements CR-1…CR-10 from Verification Exercises 001–003. | `ISKI_RM-003_SCOPE_v1.0.md` | Scope structured per house format; each candidate traced to exercise evidence; explicit requirements/schema/implementation boundary; no research authorised until owner approves scope | 2026-12-28 |
| TASK-020 | Execute owner adoption of RM-002 and RM-005 drafts as v1.0 (DEC-014/015). | `ISKI_RM-002_ISLAMIC_KNOWLEDGE_DOMAIN_MAP_v1.0.md`, `ISKI_RM-005_UIRT_RESEARCH_SPECIFICATION_v1.0.md` | Diffs v0.1→v1.0 confined to header metadata; v0.1 drafts preserved byte-identical in `02_HISTORICAL/`; registers/README updated | 2026-12-28 |
| TASK-021 | Migration Phase 1 (DEC-016): reconcile Drive `ISKI` folder against the repository and import Drive-only source documents into the repo. | `01_MIGRATION_PACKAGE/` (9 files) | Drive listing (36 files) vs repo inventory: 9 Drive-only files identified; 8 copied byte-identical from original uploads (sizes match Drive); revision-instructions file written from Drive text (size verified); registers/README updated | 2026-12-28 |
| TASK-022 | Migration Phase 2 (DEC-017): end Drive mirroring; trash superseded Drive duplicates; rename/archive the Drive folder. | Drive operations + this record | 3 superseded files trashed (recoverable); folder renamed to archived snapshot with explanatory description; repo-only policy recorded in DEC-017 and README; no Drive mirror updates from this commit onward | 2026-12-28 |
| TASK-023 | Draft RM-003 Machine-Readable Knowledge Requirements v0.1 under approved scope (DEC-018). | `ISKI_RM-003_MACHINE_READABLE_KNOWLEDGE_REQUIREMENTS_v0.1.md` | CR-1…CR-10 tested as REQ-01…10 (none dropped); REQ-11 + negative requirements added; every requirement has statement/test/evidence trace; adversarial pass recorded (§15); no schema or technology decided | 2026-12-28 |
| TASK-024 | Fourth Track 1 verification exercise — Q5:6 feet-in-ablution cluster: re-tests RM-003 requirements against non-ḥadīth (Qurʾānic-legal) material (RM-003 §15.3). | `ISKI_TRACK1_VERIFICATION_EXERCISE_004_v1.0.md` | Rasm-identical vowel-variant readings recorded unmerged; qiraʾāt criteria typed as REQ-05 methodology; khuffayn trap refused; EX004-P1/P2 amendments proposed for RM-003 v0.2; no ruling made | 2026-12-28 |
| TASK-025 | Execute owner adoption of RM-003 with EX-004 amendments (DEC-019). | `ISKI_RM-003_MACHINE_READABLE_KNOWLEDGE_REQUIREMENTS_v0.2.md` | Diff v0.1→v0.2 confined to header + EX004-P1 + EX004-P2 + RM-004-gloss correction; v0.1 preserved byte-identical in `02_HISTORICAL/`; registers/README updated | 2026-12-28 |
| TASK-026 | Draft RM-004 scope (AI Ethics and Responsibility Framework, Track 4) — next step directed by owner with RM-003 adoption. | `ISKI_RM-004_SCOPE_v1.0.md` | House scope format; DEC-000d/DEC-003/DEC-005 boundaries stated; no research authorised until owner approves scope | 2026-12-28 |
| TASK-027 | Draft RM-004 AI Ethics and Responsibility Framework v0.1 under approved scope (DEC-020). | `ISKI_RM-004_AI_ETHICS_AND_RESPONSIBILITY_FRAMEWORK_v0.1.md` | All ten Charter §2.1 principles mapped (duty/limitation/boundary) with parent traces; conflicts C1–C3 typed as recordable states; DEC-000d non-guarantee honoured throughout; adversarial pass recorded (§7); no enforcement designed | 2026-12-28 |
| TASK-028 | Record founder decision DEC-021 (C3 resolved in favour of examinability) and amend RM-004 §§3/7/8 accordingly. | Decision Log DEC-021; RM-004 v0.1 amended | Owner's three-point reasoning recorded faithfully; original conflict analysis retained with resolution appended; RM-007 constraint stated | 2026-12-28 |
| TASK-029 | Record founder's supplementary reasoning as DEC-021 addendum (shareable structure; competition of truth; domination incentives cannot be fought with domination means). | Decision Log DEC-021 (supplemented); RM-004 §3 C3 addendum | Verbatim-faithful paraphrase of founder's later same-day message; linked forward to RM-006 scoping rationale | 2026-12-28 |
| TASK-030 | Execute owner adoption of RM-004 with DEC-021 conclusions formalised (DEC-022). | `ISKI_RM-004_AI_ETHICS_AND_RESPONSIBILITY_FRAMEWORK_v0.2.md` | Diff v0.1→v0.2 confined to header + §3.1 FC-1…FC-7 + §10.1; v0.1 preserved in `02_HISTORICAL/`; registers/README updated | 2026-12-28 |
| TASK-031 | Draft RM-006 scope (Pluralistic Infrastructure Framework, Track 6) — next step directed by owner with RM-004 adoption. | `ISKI_RM-006_SCOPE_v1.0.md` | House scope format; DEC-000c/DEC-021 FC-5 grounding; common/independent boundary as core question; no outreach or research authorised until owner approves scope | 2026-12-28 |
| TASK-032 | Draft RM-006 Pluralistic Infrastructure Framework v0.1 under approved scope (DEC-023). | `ISKI_RM-006_PLURALISTIC_INFRASTRUCTURE_FRAMEWORK_v0.1.md` | Common/independent boundary mapped with RM-003 traces; interoperability I-1…I-6 stated as framework requirements; competition-of-truth posture + anti-capture safeguards (§§4–5); adversarial pass recorded; no outreach/standard authorised | 2026-12-28 |
| TASK-033 | Execute owner adoption of RM-006 as v1.0 (DEC-024). | `ISKI_RM-006_PLURALISTIC_INFRASTRUCTURE_FRAMEWORK_v1.0.md` | Diff v0.1→v1.0 = version/status lines only; v0.1 preserved in `02_HISTORICAL/`; registers/README updated | 2026-12-28 |
| TASK-034 | Draft RM-007 scope (Technical Requirements and Risk Assessment, Track 7). | `ISKI_RM-007_SCOPE_v1.0.md` | House scope format; Map §7 charter grounded (vendor-independent outcome, lawful-access constraint); DEC-017 assessed not presumed; no schema/implementation authorised until owner approves scope | 2026-12-28 |
| TASK-035 | Draft RM-007 Technical Requirements and Risk Assessment v0.1 under approved scope (DEC-025), with web desk research. | `ISKI_RM-007_TECHNICAL_REQUIREMENTS_AND_RISK_ASSESSMENT_v0.1.md` | TR-01…26 traced to REQ/I/UIRT parents with acceptance criteria; GitHub-only adequacy assessed (§3); risk register R-1…R-8 incl. poisoning evidence; readiness gates G-1…G-5; adversarial pass recorded; no schema/implementation authorised | 2026-12-28 |
| TASK-036 | Execute owner adoption of RM-007 as v1.0 (DEC-026). | `ISKI_RM-007_TECHNICAL_REQUIREMENTS_AND_RISK_ASSESSMENT_v1.0.md` | Diff v0.1→v1.0 = version/status lines only; v0.1 preserved in `02_HISTORICAL/`; registers/README updated | 2026-12-28 |
| TASK-037 | Draft RM-008 scope (Governance, Independence, and Long-Term Stewardship, Track 8) — final Phase-A deliverable. | `ISKI_RM-008_SCOPE_v1.0.md` | House scope format; Map §8 charter grounded (12 areas; founder-as-steward premise); TASK-010 kept as separate companion (interface only); no legal instrument/appointment/implementation authorised until owner approves scope | 2026-12-28 |
| TASK-038 | Draft RM-008 Governance, Independence, and Long-Term Stewardship Framework v0.1 under approved scope (DEC-027). | `ISKI_RM-008_GOVERNANCE_INDEPENDENCE_AND_STEWARDSHIP_FRAMEWORK_v0.1.md` | Decision rights by P9 layer (§2); independence/capture criteria from Charter §13 (§3); stewardship duties + succession minima (§4); amendment procedure from Charter §14 (§5); funding/IP criteria F-1…F-5 with TASK-010 interface (§6); registry governance (§7); comparative notes labelled; adversarial pass recorded; no legal instrument/appointment authorised | 2026-12-28 |
| TASK-039 | Execute owner adoption of RM-008 as v1.0 (DEC-028); Phase A complete. | `ISKI_RM-008_GOVERNANCE_INDEPENDENCE_AND_STEWARDSHIP_FRAMEWORK_v1.0.md` | Diff v0.1→v1.0 = version/status lines only; v0.1 preserved in `02_HISTORICAL/`; registers/README updated; RM-007 G-1 satisfied | 2026-12-28 |
| TASK-040 | Execute RM-007 gate G-2: export-and-independent-rebuild demonstration (owner-directed). | `ISKI_GATE_G2_EXPORT_REBUILD_EXERCISE_v1.0.md` | Single-file git bundle (303 KB) rebuilt offline; HEAD identical (f5c7381…), fsck clean, 51-file sha256 manifest byte-identical; G-2 evidence produced, owner acceptance pending | 2026-12-28 |
| TASK-041 | Draft Phase B schema-stage scope (owner: "Finish Phase B first before Phase C to E"). | `ISKI_SCHEMA_STAGE_SCOPE_v1.0.md` | REQ-01…11/N-1 → specification; EX-001…004 as acceptance fixtures; decision-list discipline; no implementation authorised until owner approves scope | 2026-12-28 |
| TASK-042 | Draft technology-evaluation scope (Phase E), sequenced after Phase B per owner instruction. | `ISKI_TECHNOLOGY_EVALUATION_SCOPE_v1.0.md` | TR-01…26 criteria matrix; desk-only; execution gated on Phase B completion + owner scope approval; no trials authorised | 2026-12-28 |
| TASK-043 | TASK-010 phase 1: record owner vision inputs (V-1…V-4) and deliver partner/funder options briefing. | `ISKI_PARTNER_OPTIONS_BRIEFING_v0.1.md` | Vision recorded 2026-12-28; 10 partner types briefed against RM-008 F-criteria + V-1/V-2; owner accept/conditional/avoid marks pending; no commitment authorised | 2026-12-28 |
| TASK-044 | Execute owner ratification of core documents (DEC-029). | Identity v0.3; Charter v0.3; RM-001 v0.3; Research Map v0.1 | Status lines updated in all four; version-history ratification rows added (Identity, Charter); texts otherwise unchanged; registers/README updated | 2026-12-28 |
| TASK-045 | TASK-010 phase 2: derive partner safeguard criteria from owner acceptance of all options (DEC-030). | `ISKI_PARTNER_SAFEGUARD_CRITERIA_v0.1.md` | Universal safeguards U-1…U-7 (V-1…V-4 × RM-008 F-1…F-5); per-type guardrails for all 10 types; acceptance ≠ deal approval stated; no commitment authorised; briefing marks updated | 2026-12-28 |
| TASK-046 | Draft Phase B schema specification under approved scope (DEC-031). | `ISKI_SCHEMA_SPECIFICATION_v0.1.md` | 13-entity logical schema traced to REQ-01…11/N-1…N-6; constraints C-1…C-10; EX-001…004 fixture acceptance tests; owner decision list D-1…D-9; adversarial pass recorded; no implementation authorised | 2026-12-28 |
| TASK-047 | Record owner D-item decisions (DEC-032) in schema specification §9.1; execute D-7 trustworthy Qurʾān-source survey. | `ISKI_SCHEMA_SPECIFICATION_v0.1.md` §9.1 | D-2/3/5/6 agreed; D-9 source-based resolution (tarīkh/rijāl kitāb); D-7 survey: KFGQPC texts via quran.ws (SHA-256 provenance), Wahy, pdf.quran.ws; Tanzil secondary; D-1/D-4/D-8 deferred | 2026-12-28 |
| TASK-048 | Execute owner adoption of schema specification as v1.0 (DEC-033); Phase B complete. | `ISKI_SCHEMA_SPECIFICATION_v1.0.md` | Diff v0.1→v1.0 = version/status lines only; v0.1 preserved in `02_HISTORICAL/`; registers/README updated | 2026-12-28 |
| TASK-049 | Execute Phase E technology evaluation (desk research) under approved scope (DEC-034). | `ISKI_TECHNOLOGY_EVALUATION_v0.1.md` | Four substrate patterns scored against TR clusters; no single pattern sufficient (A+C recommended concept); TR-17 gap is schema-implementation, not technology; pilot candidates P-1…P-3 recorded unauthorised; adversarial pass recorded | 2026-12-28 |
| TASK-050 | Execute owner adoption of technology evaluation as v1.0 (DEC-035). | `ISKI_TECHNOLOGY_EVALUATION_v1.0.md` | Diff v0.1→v1.0 = version/status lines only; v0.1 preserved in `02_HISTORICAL/`; registers/README updated | 2026-12-28 |
| TASK-051 | Write complete project summary for AI agents (owner request): vision, character, decisions, state, agent conduct rules. | `ISKI_PROJECT_SUMMARY_FOR_AI_AGENTS.md` | Self-contained briefing covering identity/principles, DEC-021 stance, pluralism/TASK-010 vision, RM-001…008 + schema + tech-eval state, governance, repo map, agent rules, open threads | 2026-12-28 |

## 4. Authorised work in progress

| ID | Task | Purpose | Expected output | Dependencies | Review | Completion criteria | Owner approval |
|---|---|---|---|---|---|---|---|
| TASK-007 | RM-002 — Islamic Knowledge Domain Map | Identify the major knowledge domains and their relationships. Scope approved (DEC-008); v0.1 drafted 2026-12-27; **adopted as v1.0 (DEC-014, 2026-12-28)**. | `ISKI_RM-002_ISLAMIC_KNOWLEDGE_DOMAIN_MAP_v1.0.md` | RM-001 v0.3; DEC-008; DEC-009; DEC-014 | Agent adversarial pass completed; qualified human review outstanding on CB items | Owner reviewed and adopted | Approved (DEC-008); adopted (DEC-014) |
| TASK-008 | RM-005 — UIRT Research Specification | Define the hypothesis, variables, possible tests, and falsification criteria. Scope approved (DEC-008); v0.1 drafted 2026-12-27; **adopted as v1.0 (DEC-015, 2026-12-28)**. | `ISKI_RM-005_UIRT_RESEARCH_SPECIFICATION_v1.0.md` | DEC-005 (definition); RM-002 v1.0; DEC-011 (F5); DEC-015 | Designated dissenter pass completed; human review outstanding (§3 theology) | Owner reviewed and adopted; **no experiment authorised** | Approved (DEC-008); adopted (DEC-015) |

## 5. Open work

| ID | Task | Purpose | Expected output | Dependencies | Review | Completion criteria | Owner approval |
|---|---|---|---|---|---|---|---|
| TASK-010 | Institutional and investor safeguard options | Answer how the owner preserves mission control with future partners/investors. | Options paper with trade-offs, not a legal recommendation | Governance research | Qualified legal/governance review before any decision; owner vision V-1…V-4 recorded 2026-12-28 (TASK-043) | Owner has clear options and consequences | **Yes before any commitment** |
| TASK-011 | Correct minor document-control issues | Fix the stale Inventory note, the Migration Brief date, missing document IDs, and terminology drift. | Corrected migration documents or a recorded correction list | None | Agent; owner informed | No known factual error remains in the migration set | No |
| TASK-013 | Decide whether to adopt the additional prohibitions listed only in the Foundational Vision document | Determine whether those prohibitions have standing. | Owner declined (DEC-010) | None | Owner | Decision logged | Closed — declined 2026-12-27 |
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
