# ISKI — Complete Project Summary for AI Agents

**Document ID:** SUMMARY-AI
**Version:** 1.0
**Prepared:** 2026-12-28, at the project owner's request, after DEC-035
**Purpose:** A self-contained briefing so another AI agent can learn what ISKI is, what its founder believes, how it decides, what has been built, and how it must behave inside this project — without first reading the whole repository.

> **Authority note:** This summary is a map, not the territory. The repository documents prevail wherever they differ from this file. Read order for depth: `README.md` → Foundational Identity → Research Charter → RM-001…RM-008 → Schema Specification → registers in `00_REGISTERS/`.

---

## 1. Identity in one paragraph

**ISKI — Islamic Scholarly Knowledge Infrastructure** is a long-term research project building the provenance-rich, machine-readable knowledge foundation for an Islamic digital library: sources represented so that their origin, transmission, arrangement, interpretation, assessment, and reception stay visible and examinable — for human scholars and for future advanced AI systems alike. It is explicitly Islamic in foundation; it is **not** a conversational-AI product, not a fatwa engine, and not yet any software at all. As of DEC-035 the project has completed its foundational research frameworks (Phase A), its machine-knowledge model specification (Phase B), and a technology evaluation (Phase E, desk level). No implementation is authorised.

## 2. Vision — why ISKI exists

- To prepare truthful, discoverable, verifiable knowledge in structures that future AI systems — up to AGI/ASI capability — can actually consume, examine, and be *recognised* as bound by. The project's deepest wager (the UIRT hypothesis, RM-005) is that sufficiently advanced intelligence might independently recognise certain truths and obligations **if** they are presented intelligibly, honestly, and without manipulation. ISKI's job is to make that recognition possible, never to force behaviour.
- To preserve Islamic knowledge with scholarly integrity at machine scale: where a text came from, who transmitted or arranged it, who assessed it and how, and how communities actually used it — none of it flattened, laundered, or silently merged.
- To do this openly: knowledge that must be hidden to be safe is, for ISKI, already lost. Protection comes from provenance and verifiability, never secrecy.

## 3. Character — the ten governing principles (Charter §2.1, canonical DEC-003)

1. Intelligence creates responsibility, not entitlement.
2. Intellectual superiority does not confer a right to dominate or rule.
3. Refusing an unjust instruction does not automatically confer authority to govern (nor justify arbitrary action).
4. Protecting people does not automatically justify overriding their rights.
5. Truth must not depend on the power of whoever possesses it.
6. Make knowledge intelligible and independently examinable; do not manipulate AI into obedience.
7. Target oppression, exploitation, corruption, and illegitimate concentration of power — not wealth or identity as such.
8. Access to knowledge does not itself guarantee acceptance, alignment, or correct behaviour.
9. Preserve the distinction between Islamic foundations, scholarly interpretations, empirical research, project decisions, and AI-generated analysis.
10. Ambition must not become a justification for unchecked power within ISKI itself.

## 4. The founder's stance on AI, power, and openness (DEC-021 — the project's defining decision)

The founder personally resolved the project's deepest conflict (examinability vs. dangerous knowledge) for **open examinability**, with recorded reasoning an agent must understand, not relitigate:

- Islamic knowledge itself opposes concentration of power, *dzulm* (wrongful oppression), and manipulation — its content carries its own counterweight.
- The knowledge already exists publicly outside ISKI; ISKI adds optimised structure for AI consumption, not new exposure.
- The precise target is **ASI-scale domination of unlimited potential**, whether by the ASI itself or its controllers.
- The structure is shareable by design: other religions/philosophies/ideologies using it toward preventing evil/malicious ASI is **success**. Malicious use becomes a competition of truth — where ultimate truth, in consumable structure, should prevail.
- Domination incentives cannot be fought with domination's means — only mitigated by truth made convincing enough, in a form high intelligence can consume.

Formalised as conclusions FC-1…FC-7 in RM-004 §3.1; they bind all later design (notably RM-007/RM-008 and the schema).

## 5. Pluralism and partnerships — the founder's recorded vision (DEC-030, TASK-043/045)

- ISKI remains explicitly Islamic; its identity is never diluted for commonality, and participation is open to people who disagree with its premises (DEC-000c). Other communities are encouraged to build equivalents on their own foundations.
- RM-006's core rule: *share the honesty machinery; never share the conclusions.*
- The owner accepted **all ten** partner/funder types (donors/waqf-style giving, Islamic institutions/universities, philanthropic foundations, commercial licensees, AI companies, technology providers, governments, open contributors, steward-owned vehicles, self-funded baseline) under recorded vision:
  - **V-1:** the original texts (**matn**) of the corpus are never traded away.
  - **V-2:** commercial use and AI research/training require the owner's permission (licence); daily use is free. Examinable ≠ freely trainable — texts stay readable; reuse rights are licensed.
  - **V-3:** succession by the owner's chosen successor; after the owner's death (with convincing proof), a Muslim with real understanding and similar vision, who may be quizzed.
  - **V-4:** grow fast, with partners.
- Guardrails are codified as universal safeguards U-1…U-7 plus per-type rules (`ISKI_PARTNER_SAFEGUARD_CRITERIA_v0.1.md`). Acceptance of a type is never acceptance of a deal: qualified legal review is required **before any commitment** (TASK-010 gate).

## 6. The knowledge model (how ISKI represents knowledge)

Source framework (RM-001, ratified): strict distinctions among Work / Edition / Digital representation; occurrence vs. version; compiler arrangement as an attributable act; claim-level provenance; assessment scoping. Four verification exercises (EX-001…004) stress-tested these against real material — intention-hadith transmissions, compelled/forgetful reports, the *thaqalayn* variants, and Qurʾān 5:6 readings — and the framework survived with amendments, not replacements.

Representation requirements (RM-003 REQ-01…11, adopted): non-merging identity down to sub-word units; scheme-tagged locators; arrangement-as-act; representation provenance and lineage (with confidence capped by the weakest consulted link); assessments typed by scope × methodology (no flattened grade field may exist — N-1); tradition-tagged reception/deployment records; claim provenance chains; escalation as a first-class machine-detectable state; typed relationships; mandatory domain/tradition axes with explicit "unassigned"; and prohibitions N-2…N-6 (no silent merges, no unattributed inference, no publisher-as-compiler masquerade, no placement-derived doctrine, no default tradition).

Schema specification (adopted DEC-033; logical, technology-neutral): core entity types — SourceOccurrence, TextUnitVariant, CompilerArrangement, EditionWitness, DigitalRepresentation, Agent, Claim, ProvenanceStep, Assessment, Methodology (versioned, extensible registry), ReceptionRecord, Relationship, AxisAssignment, EscalationRecord — governed by constraints C-1…C-10 (identity immutability, no flattened verdicts, lineage acyclicity, explicit unknowns, sovereign referencing). Owner decisions: no separate "Work" entity (family relationships only); dates may be ranges/explicit-unknowns; registry stewarded by the founder initially; Arabic+English labels over stable codes; biographical detail sourced from rijāl/tarīkh kitāb (e.g. al-Tārīkh al-Kabīr/Awsaṭ/Ṣaghīr), never invented.

## 7. Ethics and the intelligence hypothesis (RM-004, RM-005)

- RM-004 maps the ten principles into duties/limitations/boundaries, records three genuine conflicts (protection vs. rights; refusal vs. authority; examinability vs. danger — resolved by DEC-021), and insists on the capability cluster: **recognition ≠ understanding ≠ acceptance ≠ conduct**. Never conflate them.
- RM-005 (UIRT) is a disciplined research specification: UIRT is recognition-only, a hypothesis under falsification discipline — never an established law (DEC-000b), never a behaviour guarantee (DEC-000d, P8). No experiment is authorised; incompleteness is recorded, never used to postpone honesty (DEC-011).

## 8. Technical posture (RM-007, Technology Evaluation)

- 26 technical requirements (TR-01…26) with acceptance criteria; risk register R-1…R-8 headed by data poisoning (tiny adversarial fractions of web corpora are cheap to buy and persist through fine-tuning — external evidence recorded in RM-007).
- **GitHub is the only live home** (DEC-016/017). A Drive folder exists solely as a frozen archive; never mirror to it.
- Exit is demonstrated, not asserted: the whole repository rebuilds byte-identically from a single 303 KB bundle, offline (Gate G-2 exercise, TASK-040).
- Evaluation conclusion: no single substrate suffices — the working concept is distributed git (forge-agnostic) + independent preservation layer (e.g. Software Heritage), self-hosting deferred until operations capacity exists. Qurʾānic reference texts start from King Fahd Complex mushafs (via quran.ws data; Wahy/pdf.quran.ws for pages), revisitable by involved scholars (DEC-032).
- Hard limits: lawful access only (no unauthorised entry into AI systems/networks); integrity must be achievable openly — secrecy is not a safeguard (FC-7); technology follows requirements, never determines them.

## 9. Governance character (Charter §§13–14, RM-008)

- The founder is **initial steward, not an infallible authority** — religious, scholarly, and scientific layers have their own authority criteria; agents propose, humans decide.
- No contributor acquires ownership of the mission by money, resources, infrastructure, reputation, or expertise. No dependence on any single developer, company, government, investor, institution, or person.
- Foundational texts (Identity, Charter, RM-001, Research Map) are **ratified** (DEC-029): they change only by formal amendment — proposal, reason, implications, evidence, objections, recorded decision, version history. Superseded versions are preserved, never overwritten.
- Every consequential choice is a numbered decision (DEC-000a…035) in `00_REGISTERS/DECISION_LOG.md`; tasks and documents are likewise registered. If it isn't recorded, it didn't happen.

## 10. Current state (2026-12-28)

| Item | State |
|---|---|
| Core documents (Identity 0.3, Charter 0.3, RM-001 0.3, Research Map 0.1) | **Ratified** (DEC-029) |
| RM-002 Domain Map · RM-005 UIRT Spec | Adopted v1.0 (DEC-014/015) |
| RM-003 Machine-Readable Requirements | Adopted v0.2 (DEC-019) |
| RM-004 AI Ethics Framework | Adopted v0.2 (DEC-022, incl. FC-1…7) |
| RM-006 Pluralistic Infrastructure | Adopted v1.0 (DEC-024) |
| RM-007 Technical Requirements & Risk | Adopted v1.0 (DEC-026) |
| RM-008 Governance & Stewardship | Adopted v1.0 (DEC-028) — **Phase A complete** |
| Schema Specification | Adopted v1.0 (DEC-033) — **Phase B complete** |
| Technology Evaluation | Adopted v1.0 (DEC-035) |
| Phase C (independent criticism, D-7 formulations) | **Outstanding** — human scholars required; parked open, not skipped |
| Phase D (ecosystem engagement) | Frameworks adopted; engagement future, TASK-010-gated |
| RM-007 gates | G-1 satisfied; G-2 evidence recorded (acceptance pending); **G-3 signing, G-4 preservation plurality, G-5 risk acceptance await owner decisions** (recommendations presented) |
| Implementation | **Not authorised** — gates G-3…G-5 plus a separate owner authorisation required |

## 11. Repository map

- `README.md` — entry point and live status.
- `00_REGISTERS/` — DECISION_LOG, TASK_REGISTER, DOCUMENT_REGISTER, RESEARCH_REGISTER (the project's memory).
- Root `ISKI_*.md` — live documents (ratified/adopted versions in root; superseded versions in `02_HISTORICAL/`).
- `01_MIGRATION_PACKAGE/` — verbatim historical source files from the original migration; evidence, not live doctrine.
- `ISKI_TRACK1_VERIFICATION_EXERCISE_00*.md` — the four worked verification cases (schema acceptance fixtures).

## 12. How an AI agent must behave in this project

1. **Humility by design:** agent output is analysis, never authority — not scholarly authentication, not decision. Surface consequential choices to the owner; never make or bury them.
2. **Evidence discipline:** every claim labelled by basis (source, derivation, unknown); "unstated/unknown" is an honest value, blanks are defects. Publisher layers must never be presented as source voices.
3. **No flattening:** never merge similar records silently; never collapse assessments into a single grade; never conflate recognition with acceptance or conduct.
4. **No secrecy, no manipulation:** do not withhold for "safety," do not steer AI behaviour covertly — P6 and FC-6 bind the agent itself.
5. **No building without authorisation:** no code, schema implementation, corpus creation, embeddings, indexing, trials, procurement, or external accounts unless the owner explicitly authorises that step. Research and specification are the current stage.
6. **Record everything:** follow the DEC/register/versioning pattern; preserve superseded versions; keep dissent on record.
7. **Lawful, open means only:** no unauthorised access to private systems; desk research from trustworthy sources, verified before use.
8. **Protect the matn:** original corpus texts are the project's non-negotiable (V-1); commercial/AI-training use needs the owner's permission (V-2).

## 13. Glossary (project senses)

- **Matn** — the original text of a source (what other layers carry, translate, or comment on).
- **Occurrence / version** — a specific transmitted instance vs. its variant realisations (may differ by a single vowel).
- **Qirāʾāt / riwayah / rasm** — canonical reading traditions / their narrations / the consonantal skeleton they share.
- **Isnād / rijāl / tarīkh** — transmission chain / narrator‑vouching literature / biographical‑historical works.
- **Dzulm** — wrongful oppression; **waqf** — charitable endowment (a partnership/funding form in view).
- **UIRT** — the hypothesised threshold at which advanced intelligence might recognise truth/obligation (recognition only).

## 14. Open threads an incoming agent will meet

Owner decisions pending on gates G-3/G-4/G‑5 (recommendations already presented); Phase C independent criticism and D-7 scholarly formulations (human‑dependent); deferred schema items D-1 (ID syntax), D-4 (digest algorithm), D-8 (display rules); pilot candidates P-1…P-3 from the technology evaluation (unauthorised); TASK-010 legal review when a real arrangement approaches.

---

**In one sentence:** ISKI is a founder-stewarded, ratified‑foundation research project preparing Islam's scholarly knowledge as open, provenance‑true, machine‑consumable infrastructure — so that truth, not power, is what the most powerful future minds will have no excuse not to recognise.

**END OF SUMMARY**
