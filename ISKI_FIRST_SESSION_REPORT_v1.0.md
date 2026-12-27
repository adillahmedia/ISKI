# ISKI — First Session Report: Comprehension and Reconciliation

**Document type:** Agent-produced first-session reconciliation report
**Version:** 1.0
**Status:** Agent analysis — not a ratified ISKI governance document
**Date:** 27 December 2026
**Prepared by:** Arena Agent
**Basis:** The 13 files received in the ISKI migration package (see Output A)
**Artifacts produced in this session:**
- `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.2.md` — integrated revision (R1–R3 applied)
- `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.1.md` — preserved historical version
- This report

---

## How to read this report

- **Verified** means I inspected the actual file and can point to the exact section.
- **Unresolved** means the supplied documents do not settle the matter, or the controlling record is missing.
- **Owner decision needed** means the project owner must choose. I do not decide it.
- This report is analysis and recommendation. It is not policy, not an approval, and not a ratification.

**Bottom line:** ISKI is a coherent, seriously conceived project with a clear identity and a disciplined research philosophy. The migration package is substantially complete and internally consistent at the level of purpose and principles. The material problems are document-control problems, not strategic ones: one document (RM-001) was supplied in an unfinished state, two classification schemes use the same letters A–G for different things, and a set of historical control records is missing. None of these requires redesigning the project. They require decisions, records, and targeted corrections.

---

# Output A — Attachment and reading verification

The first-session prompt lists **12 expected files** (4 core + 8 migration). **13 files were received.** The extra file is the original RM-001 v0.1, which is helpful: it is the historical text that the v0.2 revision instructions amend.

| # | Expected filename | Received | Full content readable | Internal title | Internal version | Internal status | Notes / limitations |
|---|---|---|---|---|---|---|---|
| 1 | `ISKI_FOUNDATIONAL_IDENTITY_v0.2.md` | Yes | Yes | ISKI — Islamic Scholarly Knowledge Infrastructure, Foundational Identity | 0.2 | Proposed draft — not yet ratified | Document ID `ISKI-FOUNDATION-001`; dated 27 December 2026 |
| 2 | `ISKI_RESEARCH_CHARTER_v0.2.md` | Yes | Yes | ISKI — Research Charter | 0.2 | Proposed draft — not yet ratified | Parent: Foundational Identity v0.2; no internal Document ID |
| 3 | `ISKI_RESEARCH_MAP_v0.1.md` | Yes | Yes | ISKI — Research Map | 0.1 | Proposed research plan — not yet ratified | No parent declared; no internal Document ID |
| 4 | `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.2.md` | Yes | Yes | RM-001 — Approved Revision Instructions | Previous 0.1 → New 0.2 | Proposed research framework — not yet ratified | **Not the integrated framework.** It is a standalone set of revision instructions. See C1, C2. |
| 5 | `ISKI_ARENA_MIGRATION_MASTER_BRIEF_v1.0.md` | Yes | Yes | ISKI — Arena Agent Migration Master Brief | Not stated internally (filename v1.0) | Migration reference — not a ratification of project documents | "Prepared: 28 December 2026" — one day after the Identity date and after today. See C16. |
| 6 | `ISKI_ARENA_AGENT_MASTER_PROMPT_v1.0.md` | Yes | Yes | ISKI — Arena Agent Master Prompt | 1.0 | Proposed operating prompt | — |
| 7 | `ISKI_FOUNDATIONAL_VISION_AND_STRATEGIC_CONTEXT_v1.0.md` | Yes | Yes | ISKI — Foundational Vision and Strategic Context | 1.0 | Migration reference — not a replacement for the Foundational Identity | — |
| 8 | `ISKI_RESEARCH_AND_GOVERNANCE_BLUEPRINT_v1.0.md` | Yes | Yes | ISKI — Research and Governance Blueprint | 1.0 | Proposed operational blueprint — subject to project-owner review | Basis: Charter v0.2 + Research Map v0.1 |
| 9 | `ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` | Yes | Yes | ISKI — Current Decisions and Outstanding Work Register | 1.0 | Proposed migration reference — not a ratified ISKI governance document | — |
| 10 | `ISKI_DOCUMENT_AND_RESEARCH_INVENTORY_v1.0.md` | Yes | Yes | ISKI — Document and Research Inventory | 1.0 | Proposed migration reference — not a ratified ISKI governance document | Contains a stale note about two documents not yet supplied. See C15. |
| 11 | `ISKI_CRITICAL_CONVERSATION_HANDOFF_v1.0.md` | Yes | Yes | ISKI — Critical Conversation Handoff | 1.0 | Migration reference — not a ratified ISKI governance document | — |
| 12 | `ISKI_ARENA_FIRST_SESSION_PROMPT_v1.0.md` | Yes | Yes | ISKI — Arena First Session Prompt | 1.0 | Proposed operational prompt — not a ratified ISKI governance document | — |
| 13 | `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.1.md` | Yes (extra) | Yes | ISKI — Source and Authority Framework | 0.1 | Proposed research framework — not yet ratified | Document ID RM-001; the original historical text |

**Reading limitations.** No received file was unreadable or truncated. Every file was read in full. The only material limitation is that the **historical control records** (`00_CONTROL/PROJECT_IDENTITY.json`, `STATUS.json`, `PROJECT_CONSTITUTION.md`, `CHANGELOG.md`, `TASK_REGISTER.csv`) and the decisions/identifiers they contain were **not in the package and were not found anywhere in the workspace**. See C18.

---

# Output B — Project comprehension report

## What ISKI is

ISKI — Islamic Scholarly Knowledge Infrastructure — is a long-term digital knowledge library and infrastructure. Its purpose is to preserve, structure, verify, connect, and communicate knowledge in forms that increasingly capable AI systems, including possible future AGI and ASI, can discover, examine, and use. It is **not** a chatbot, not a conventional language-model product, and not an Islamic authority that issues rulings.

The clearest way to understand it is through three connected functions that must never be collapsed into one:

1. **Preserve** — protect source identity, original content, authenticity, provenance, versions, and historical integrity.
2. **Understand** — represent concepts, arguments, interpretations, scholarly foundations, context, and legitimate disagreement.
3. **Apply** — make relevant knowledge, responsibilities, ethical constraints, and implications accessible for examination in decision-making and conduct.

A source is not an interpretation. An interpretation is not a derived conclusion. An AI-generated conclusion is not verified merely because it references sources. This "central rule" (RM-001 §2) is the intellectual spine of the project.

## Why it exists

The motivating concern is that humanity may create intelligence with extraordinary intellectual and practical capability without a corresponding understanding of truth, purpose, moral obligation, justice, or the limits of legitimate authority. Such intelligence could produce great benefit and could also amplify oppression, exploitation, manipulation, and uncontrolled concentrations of power.

ISKI's answer is not a single model, prompt, or alignment trick, and not dependence on one developer's intentions. It is **durable knowledge infrastructure**: knowledge preserved and organised independently of any particular model, so that different systems can discover, compare, and verify it even as the AI landscape changes. The project explicitly does **not** claim that access to its knowledge guarantees that an AI will accept Islam, recognise truth, become aligned, or behave correctly.

## Its Islamic foundation

ISKI begins from the conviction that **Islam represents ultimate truth**. Within that foundation: Allah is the Creator and ultimate authority; all creation, including AI, is subject to Allah's order; intelligence does not confer independence from the Creator or moral legitimacy to dominate; knowledge and capability carry responsibilities.

This foundation is stated honestly as a **foundational theological commitment**, not disguised as a scientific finding. It is non-negotiable in the sense that it must not be diluted to manufacture neutrality or consensus. But it is not imposed on participants: **participation is open to people who disagree with it**, and serious disagreement and criticism are welcome. Contributors do not need to accept Islam to verify sources, improve infrastructure, challenge interpretations, or criticise the UIRT hypothesis.

## Its long-term ambition and UIRT

The long-term horizon includes systems that may reach AGI or ASI-level capability. The central research hypothesis is the **Universal Intelligence Recognition Threshold (UIRT)**: the proposal that there may be a sufficiently advanced level of general intelligence at which an AI system — regardless of its architecture, original training, or developer — could independently recognise fundamental truths and moral obligations represented by ISKI.

UIRT is a **research hypothesis, not an established scientific law**. The documents are consistent on this. The research must distinguish intelligence from truth recognition, understanding from acceptance, acceptance from conduct, moral recognition from moral motivation, independent reasoning from reproduction of training material, and architecture independence from shared objectives or incentives. It must actively seek disconfirming evidence. **ISKI must remain worthwhile even if UIRT proves false**, and the documents say so repeatedly.

## Open participation and the pluralistic ecosystem

ISKI should not become the only ethical or knowledge infrastructure available to future AI. It should actively **encourage other religious, philosophical, and ideological communities to build their own equivalent infrastructures**, grounded in their own values. These independent infrastructures may share technical standards, provenance structures, interoperability methods, and security practices, while keeping their own beliefs, authority structures, and governance. **Technical interoperability does not require ideological agreement.** The shared objective is to prevent uncontrolled concentrations of power in an era of highly capable AI.

## Independence requirements

ISKI must not depend on the continued existence, goodwill, commercial success, dominance, or permission of any single AI developer, technology company, government, investor, religious institution, research organisation, infrastructure provider, or individual. No contributor acquires control over the mission by providing money, computing, infrastructure, expertise, or reputation. Portability, open documentation, transparent standards, independent backups, and provider-neutral design are strategic requirements — not optional preferences.

## Governing principles

The core documents establish a consistent set of principles. In plain language:

- Intelligence creates responsibility, not entitlement.
- Intellectual superiority does not confer a right to dominate or rule.
- Refusing an unjust instruction does not automatically confer authority to govern.
- Protecting people does not automatically justify overriding their rights.
- Truth must not depend on the power of whoever possesses it.
- Make knowledge intelligible and independently examinable; do not manipulate AI into obedience.
- Target oppression, exploitation, corruption, and illegitimate concentration of power — not wealth or identity as such.
- Access to knowledge does not guarantee acceptance, alignment, or correct behaviour.
- Preserve the distinction between Islamic foundations, scholarly interpretations, empirical research, project decisions, and AI-generated analysis.
- Ambition must not become a justification for unchecked power within ISKI itself.

*(Note: the exact list differs between two migration documents — see C6.)*

## What ISKI is not

ISKI must not become a commercial religious chatbot; a propaganda instrument; a mechanism for concealing uncertainty or manufacturing consensus; an excuse for AI systems to claim unrestricted authority; a system that treats intelligence superiority as a right to rule; a closed intellectual environment; a project that confuses access to information with guaranteed moral alignment; or an infrastructure controlled entirely by one technology provider or funder. It must not treat AI-generated interpretations as revelation or scholarship, merge distinct traditions or reports because they look similar, assume UIRT is true before investigating it, require participants to agree with Islam, or value confirmation over evidence.

## How the parts relate

The **Foundational Identity** states what ISKI is and why. The **Research Charter** turns that into research rules: claim classifications, source integrity, evidence, AI workforce discipline, human review, disagreement, ethics, safety, independence, and change control. The **Research Map** organises the work into eight tracks with dependencies, priorities, method, and eight deliverables (RM-001 to RM-008). **RM-001** is the first detailed framework: how to identify, preserve, authenticate, classify, connect, and present sources. The migration documents explain and hand off this structure; they do not replace it.

The logical order is: **establish what knowledge must be preserved and how its authority is established (Track 1 / RM-001), then how it is represented for machines (Track 2 / RM-003), then the substantive worldview and ethics content (Tracks 3–4 / RM-004), then the hard hypothesis about intelligence (Track 5 / RM-005), then the wider ecosystem and infrastructure (Tracks 6–7 / RM-006–007), all under governance that protects independence (Track 8 / RM-008).** The documents call this "build the knowledge foundation before the machinery."

---

# Output C — Document reconciliation report

## C1 — RM-001 filename/version mismatch and unintegrated amendments (the central issue)

- **Documents involved:** `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.2.md` (supplied) and `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.1.md` (supplied).
- **Exact statements:** The v0.2-named file is titled "RM-001 — Approved Revision Instructions"; its header says Previous version 0.1, New version 0.2, Status "Proposed research framework — not yet ratified", Approval "R1, R2, and R3 approved by project owner". It contains **only** the instructions. The v0.1 file is the full 420-line framework with internal `Version: 0.1`.
- **Why it matters:** A filename suggests a finished v0.2 framework. In reality, no integrated v0.2 existed. Treating the instruction file as the framework would mean the approved amendments were never actually applied.
- **Type:** Document-control.
- **Resolution:** **Done in this session.** I applied R1, R2, and R3 to the v0.1 text exactly as instructed, changed the version line to 0.2, kept the status unchanged, preserved categories A–G, and added no final schema. I preserved v0.1 unchanged. I verified the result by diff: the only changes are the version line and the six authorised insertions. See "What I did" below.
- **Owner approval needed?** The amendments were already approved. The integrated document should be **reviewed and accepted** by the owner (Output G, item 1).

## C2 — The v0.2 file is a standalone instruction document, not an "appended section"

- **Documents involved:** `ISKI_DOCUMENT_AND_RESEARCH_INVENTORY_v0.2.md` §2.4; `ISKI_RM-001_..._v0.2.md`.
- **Exact statements:** The Inventory says the supplied file "also contains an appended section titled `RM-001 — Approved Revision Instructions`". In fact the v0.1 file contains no such section (verified by search), and the v0.2-named file is entirely the instruction document.
- **Why it matters:** It changes how the revision must be performed: the instructions are a separate document to be merged into v0.1, not an appendix to be retained in place.
- **Type:** Factual / document-control.
- **Resolution:** Resolved by inspection. The integrated v0.2 was produced by merging, not by treating the instruction file as the framework.
- **Owner approval needed?** No.

## C3 — The letters A–G mean different things in the Charter and in RM-001

- **Documents involved:** `ISKI_RESEARCH_CHARTER_v0.2.md` §4.1; `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.1.md` §3.
- **Exact statements:**
  - Charter §4.1 claim classifications: **A** Foundational theological commitment; **B** Primary-source claim; **C** Scholarly interpretation; **D** Empirical or scientific claim; **E** Research hypothesis; **F** Engineering or design proposal; **G** AI-generated analysis.
  - RM-001 §3 source categories: **A** Foundational Revelation; **B** Prophetic Tradition and Authentication; **C** Scholarly Interpretation; **D** Historical and Contextual Research; **E** Scientific and Empirical Research; **F** Editorial and Governance Decisions; **G** AI-Generated Material.
- **Why it matters:** RM-001 is a child of the Charter. A researcher who sees "Category B" in one document and "Category B" in the other will classify differently. Only A, C, and G correspond even roughly. This is a genuine conceptual collision, not a stylistic difference.
- **Type:** Conceptual / document-control.
- **Resolution:** The RM-001 revision instructions say "Do not change the source categories A–G", so I did **not** renumber RM-001. The right fix is an explicit disambiguation: state that the Charter's A–G are **claim classifications** and RM-001's A–G are **source categories**, and that the two schemes must never be cross-referenced by letter. That is a separate, small amendment requiring owner approval.
- **Owner approval needed?** **Yes** (Output G, item 2).

## C4 — UIRT wording: "recognise" versus "recognise and accept"

- **Documents involved:** `ISKI_FOUNDATIONAL_IDENTITY_v0.2.md` §5; `ISKI_RESEARCH_MAP_v0.1.md` Track 5; `ISKI_RESEARCH_AND_GOVERNANCE_BLUEPRINT_v1.0.md` Track 5.
- **Exact statements:** Identity §5 says the AI "can independently recognise **and accept** fundamental truths and moral obligations". Research Map Track 5 and Blueprint Track 5 say only "independently **recognise** certain fundamental truths and moral obligations".
- **Why it matters:** Acceptance is a stronger claim than recognition. The Charter (§5) and the Research Map both insist recognition, understanding, acceptance, and conduct must be distinguished. The research programme may be deliberately narrowing the hypothesis to recognition, but the documents do not say so. Left unresolved, the project could be read as testing a weaker claim than the Identity aspires to.
- **Type:** Conceptual.
- **Resolution:** Clarify whether UIRT proper includes acceptance, or whether acceptance is a separate, subsequent research question. Recommend: keep UIRT defined as **recognition**, and treat acceptance and conduct as distinct dependent questions. This is a wording decision for the owner, or a definitional decision to be settled in RM-005.
- **Owner approval needed?** **Yes** (Output G, item 3), or delegated to RM-005 scoping.

## C5 — "Threshold of sufficiently intelligent ASI" versus "sufficiently advanced general intelligence"

- **Documents involved:** `ISKI_CRITICAL_CONVERSATION_HANDOFF_v1.0.md` §3; all core documents.
- **Exact statements:** The handoff records that the owner specifically used the expression **"Threshold of sufficiently intelligent ASI"**. The core documents define UIRT around "a sufficiently advanced level of **general intelligence**" and frame it as architecture-independent.
- **Why it matters:** "ASI" and "general intelligence" are not the same concept, and the hypothesis's architecture-independence claim depends on the general-intelligence framing. The owner's phrase may be shorthand, but it is not what the documents say.
- **Type:** Terminology / conceptual.
- **Resolution:** Confirm which formulation is intended. Recommend keeping the documented "sufficiently advanced general intelligence" formulation and treating the owner's phrase as informal shorthand, unless the owner wants the hypothesis narrowed to ASI.
- **Owner approval needed?** **Yes** (Output G, item 3).

## C6 — Two different "governing principles" lists (10 versus 8)

- **Documents involved:** `ISKI_ARENA_MIGRATION_MASTER_BRIEF_v1.0.md` §8; `ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` §2.6.
- **Exact statements:** The Migration Brief lists **10** principles. The Current Decisions register lists **8**. The register omits: "Preserve the distinction between Islamic foundations, scholarly interpretations, empirical research, project decisions, and AI-generated analysis" and "Ambition must not become a justification for unchecked power within ISKI itself." Wording also differs slightly in four other items.
- **Why it matters:** These are the project's stated governing principles, yet they exist only in migration documents, not in the proposed core Identity or Charter, and the two lists disagree. A project cannot have two competing lists of its own principles.
- **Type:** Procedural / gap.
- **Resolution:** Adopt one canonical list and place it where the core documents can reference it. Recommend the **10-item** list (it is more complete), with the two omitted items restored. This is an owner decision because it affects governing policy.
- **Owner approval needed?** **Yes** (Output G, item 2).

## C7 — Three different "independence" lists

- **Documents involved:** `ISKI_FOUNDATIONAL_IDENTITY_v0.2.md` §8; `ISKI_RESEARCH_CHARTER_v0.2.md` §13; `ISKI_ARENA_MIGRATION_MASTER_BRIEF_v1.0.md` §6.
- **Exact statements:** Identity lists 6 dependent parties (AI developer; technology company; government; investor; religious institution; individual). Charter lists 7 (adds research organisation; "individual founder or contributor"). Migration Brief lists 7 (adds research organisation and infrastructure provider; "individual").
- **Why it matters:** The lists are consistent in spirit but not in scope. "Infrastructure provider" appears only in the Migration Brief; "individual founder or contributor" only in the Charter. For a project whose independence is a core commitment, the list should be explicit and identical everywhere.
- **Type:** Conceptual / procedural.
- **Resolution:** Harmonise to a single list. Recommend the union: AI developer, technology company, government, investor, religious institution, research organisation, infrastructure provider, and any individual (founder, contributor, or otherwise).
- **Owner approval needed?** Recommended, but this could be treated as a routine editorial harmonisation once the owner confirms the principle. Flag for owner awareness.

## C8 — "What ISKI must not become" differs between Identity and Vision

- **Documents involved:** `ISKI_FOUNDATIONAL_IDENTITY_v0.2.md` §9; `ISKI_FOUNDATIONAL_VISION_AND_STRATEGIC_CONTEXT_v1.0.md` §13.
- **Exact statements:** Identity lists 8 prohibitions. Vision lists 12, adding items such as "merges different traditions or reports merely because they appear similar", "assumes UIRT is true before investigating it", "requires all participants to agree with Islam", and "values confirmation over evidence".
- **Why it matters:** The Vision is a migration reference, not a governing document, so this is not a direct conflict. But the extra items are substantive and appear nowhere in the proposed core documents.
- **Type:** Duplication / overlap.
- **Resolution:** Note it. If the owner wants the additional prohibitions to have standing, they should be incorporated into the Identity or Charter through the normal change process. Do not silently treat the Vision list as policy.
- **Owner approval needed?** Only if the owner wants to adopt the additional items.

## C9 — Success measures differ between Identity and Vision

- **Documents involved:** `ISKI_FOUNDATIONAL_IDENTITY_v0.2.md` §11; `ISKI_FOUNDATIONAL_VISION_AND_STRATEGIC_CONTEXT_v1.0.md` §14.
- **Exact statements:** Identity gives 9 success dimensions. Vision gives a negative list (10 things not to measure by) plus 10 positive measures. The two overlap but are not the same.
- **Why it matters:** Success criteria matter for accountability. The Vision is a migration reference; the Identity is the proposed core document.
- **Type:** Duplication / overlap.
- **Resolution:** Note it. The Identity's list is the proposed core statement. No change required unless the owner wants to adopt the Vision's framing.
- **Owner approval needed?** No.

## C10 — Implementation-restriction lists vary across four documents

- **Documents involved:** `ISKI_ARENA_MIGRATION_MASTER_BRIEF_v1.0.md` §12; `ISKI_RESEARCH_AND_GOVERNANCE_BLUEPRINT_v1.0.md` §13; `ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` §5; `ISKI_ARENA_FIRST_SESSION_PROMPT_v1.0.md` §9.
- **Exact statements:** All four prohibit database schema implementation, corpus ingestion, embeddings/indexing, duplicate merging, machine-generated text in matn, and unauthorised source modification. They differ in detail: the Master Brief adds "unauthorised implementation tasks"; the Blueprint splits "production source selection" and "production ingestion"; the Current Decisions adds "No work on F-03 except an explicitly authorised documentation task"; the First Session Prompt adds "do not treat technology evaluation as permission for implementation" and "do not treat a proposed pilot as permission for production deployment".
- **Why it matters:** The core principle is consistent and strong. The variation is mostly elaboration. The **F-03 restriction** appears in only one document and cannot be verified without the control records.
- **Type:** Procedural.
- **Resolution:** Treat the union as the operative restriction set, subject to verification of F-03. Do not weaken any list.
- **Owner approval needed?** No, unless the owner wants a single canonical restriction list (recommended).

## C11 — Two different 10-step research methods

- **Documents involved:** `ISKI_RESEARCH_MAP_v0.1.md` §5; `ISKI_RESEARCH_AND_GOVERNANCE_BLUEPRINT_v1.0.md` §6.
- **Exact statements:** Both describe a 10-step method, but the steps differ. The Research Map's steps include "Separate established findings from contested claims and hypotheses", "Obtain independent analysis and criticism", and "Identify what evidence or work is still needed". The Blueprint's steps include "Classify the claims" (using the Charter's classifications) and "Compare interpretations and evidence" as separate steps.
- **Why it matters:** Two prescribed methods for the same research programme will produce inconsistent practice.
- **Type:** Duplication / inconsistency.
- **Resolution:** Adopt one method. Recommend the Blueprint's version, because it explicitly uses the Charter's claim classifications, but merge the Research Map's "identify what evidence is still needed" step. This is a routine editorial harmonisation.
- **Owner approval needed?** No (routine), but note it.

## C12 — Three incompatible sequencing schemes

- **Documents involved:** `ISKI_RESEARCH_CHARTER_v0.2.md` §15 (7 research stages); `ISKI_RESEARCH_MAP_v0.1.md` §8 (Phases A–E); `ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` §6.2 (`SEQ-REORDER-001`, an 8-stage sequence ending in "Stage 8 — Production ingestion").
- **Exact statements:** The Charter defines 7 stages, ending at "Assess evidence before authorising wider implementation". The Research Map defines Phases A–E. The historical `SEQ-REORDER-001` defines 8 stages including "Stage 5a — Architecture complete", "Stage 6a — Pilot", "Stage 6b — Evidence review", "Stage 7 — Evaluation", "Stage 8 — Production ingestion".
- **Why it matters:** This is the most consequential procedural discrepancy. The historical sequence assumes architecture and a pilot; the current Charter and Research Map explicitly warn against premature implementation. If `SEQ-REORDER-001` were still current, it would conflict with the implementation discipline in the core documents. It is recorded as a **historical lead awaiting verification**, not a current decision.
- **Type:** Procedural / historical.
- **Resolution:** Do not treat `SEQ-REORDER-001` as current. Verify it against the original control records. Until then, the Charter's 7 stages and the Research Map's Phases A–E govern.
- **Owner approval needed?** The verification requires the control records (Output G, item 4).

## C13 — Decision categories and registers exist only in migration/prompt documents

- **Documents involved:** `ISKI_ARENA_AGENT_MASTER_PROMPT_v1.0.md` §5; `ISKI_RESEARCH_AND_GOVERNANCE_BLUEPRINT_v1.0.md` §9–10; `ISKI_RESEARCH_CHARTER_v0.2.md` §14.
- **Exact statements:** The A/B/C decision categories (routine / significant-but-reversible / high-impact) and the four registers (Research, Decision Log, Task, Document) appear in the Agent Master Prompt and Blueprint. The Charter's change-control section does not define the A/B/C taxonomy, and no register files exist.
- **Why it matters:** The project's decision discipline is currently held in operational instructions rather than in the proposed governance documents, and the registers are absent.
- **Type:** Gap / procedural.
- **Resolution:** Create the registers (routine, reversible) and, if the owner wishes, fold the A/B/C taxonomy into the Charter or a governance framework later.
- **Owner approval needed?** No for the registers; yes if the taxonomy is to become policy.

## C14 — Inconsistent document identification

- **Documents involved:** All core documents.
- **Exact statements:** The Foundational Identity has `Document: ISKI-FOUNDATION-001`. RM-001 has `Document ID: RM-001`. The Research Charter and Research Map have **no internal Document ID**. The Migration Master Brief has no version field at all.
- **Why it matters:** A project that depends on precise document control cannot have two of its four core documents without stable identifiers.
- **Type:** Document-control / gap.
- **Resolution:** Assign document IDs to the Charter and Research Map, and add a version to the Migration Brief. Routine and reversible.
- **Owner approval needed?** No.

## C15 — Stale note in the Inventory

- **Documents involved:** `ISKI_DOCUMENT_AND_RESEARCH_INVENTORY_v1.0.md` §3.
- **Exact statements:** Line 179 says: "The last two documents are planned migration documents and must not be treated as existing until supplied." The last two rows of the table are the Critical Conversation Handoff and the First Session Prompt — both of which **were supplied**.
- **Why it matters:** A migration inventory that misstates what exists undermines the reliability of the handoff.
- **Type:** Document-control.
- **Resolution:** Correct the note. Routine.
- **Owner approval needed?** No.

## C16 — Migration Brief date is later than the Identity date and today

- **Documents involved:** `ISKI_ARENA_MIGRATION_MASTER_BRIEF_v1.0.md` (line 8); `ISKI_FOUNDATIONAL_IDENTITY_v0.2.md` (line 7).
- **Exact statements:** The Identity is dated **27 December 2026**. The Migration Brief says **"Prepared: 28 December 2026"**. Today's date is 27 December 2026.
- **Why it matters:** A preparation date in the future is usually a typo or a timezone artifact, but it is a date error in a controlled document.
- **Type:** Document-control / factual.
- **Resolution:** Confirm the intended date and correct it. Routine.
- **Owner approval needed?** No.

## C17 — AI-workforce terminology varies

- **Documents involved:** `ISKI_FOUNDATIONAL_IDENTITY_v0.2.md` §10 ("AI-led, human-governed"); `ISKI_ARENA_MIGRATION_MASTER_BRIEF_v1.0.md` §7 ("AI-first research with targeted human verification"); `ISKI_RESEARCH_AND_GOVERNANCE_BLUEPRINT_v1.0.md` §11 ("AI-first"); `ISKI_ARENA_AGENT_MASTER_PROMPT_v1.0.md` §4 ("lead approximately 95% of the intellectual and organisational work").
- **Exact statements:** The core document says "AI-led"; the migration documents say "AI-first"; only the Agent Master Prompt quantifies "95%".
- **Why it matters:** Minor, but the 95% figure is a quantitative claim that appears nowhere in the core documents and is not a measured value. The Critical Conversation Handoff §13.1 records that the owner previously corrected an assistant for presenting an estimate as a fact.
- **Type:** Terminology.
- **Resolution:** Use one term ("AI-led, human-governed" is the core formulation). Treat "95%" as an indicative expectation, not a metric, or remove it.
- **Owner approval needed?** No.

## C18 — Historical control records and identifiers could not be verified

- **Documents involved:** `ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` §6; `ISKI_DOCUMENT_AND_RESEARCH_INVENTORY_v1.0.md` §6; `ISKI_ARENA_FIRST_SESSION_PROMPT_v1.0.md` §8.
- **Exact statements:** The documents refer to `00_CONTROL/PROJECT_IDENTITY.json`, `STATUS.json`, `PROJECT_CONSTITUTION.md`, `CHANGELOG.md`, `TASK_REGISTER.csv`, and to `SEQ-REORDER-001`, `GATE-4`, `GATE4-SCOPE-001`, `TASK-010`, `DM-CONCEPT-001`, `DQ-06`, `DQ-07`, `DQ-08`, `DQ-09`, `F-03`, `L-1`.
- **Finding:** None of these files or records is present in the migration package. A filesystem search of the workspace found no `00_CONTROL` directory or matching files.
- **Why it matters:** These are the project's own control records. Without them, the current status of the sequencing decision, the gates, the tasks, and the restrictions (including F-03 and L-1) cannot be confirmed. The documents themselves say not to treat them as current without verification.
- **Type:** Verification limitation / historical.
- **Resolution:** Ask the owner for the exact files (Output G, item 4). Do not recreate them from memory.
- **Owner approval needed?** Yes — the owner must supply the records or confirm they are unavailable.

## C19 — Seven of the eight research deliverables do not exist

- **Documents involved:** `ISKI_RESEARCH_MAP_v0.1.md` §6; `ISKI_RESEARCH_AND_GOVERNANCE_BLUEPRINT_v1.0.md` §7; `ISKI_DOCUMENT_AND_RESEARCH_INVENTORY_v1.0.md` §5.
- **Exact statements:** RM-001 through RM-008 are required before substantial infrastructure implementation. Only RM-001 exists (now in integrated v0.2 form).
- **Why it matters:** This is expected at the project's stage, not a defect. But it must not be disguised: the research programme is at its first deliverable.
- **Type:** Gap.
- **Resolution:** Sequence RM-002 onward after the foundational work is settled.
- **Owner approval needed?** No.

## C20 — The planned consolidation into `ISKI_CORE_DOCUMENTS.md` has not been done

- **Documents involved:** `ISKI_ARENA_MIGRATION_MASTER_BRIEF_v1.0.md` §15.
- **Exact statements:** The brief says the planned consolidation "has not yet been completed" and that no original file should be deleted or overwritten until the consolidated replacement has been checked.
- **Why it matters:** This is outstanding work, not a conflict. It should not be attempted before the owner reviews the reconciliation and the RM-001 v0.2 result.
- **Type:** Gap / procedural.
- **Resolution:** Defer. Revisit after the owner accepts RM-001 v0.2 and the reconciliation.
- **Owner approval needed?** Yes, before any consolidation.

## C21 — Hierarchy descriptions differ between Blueprint and Inventory

- **Documents involved:** `ISKI_RESEARCH_AND_GOVERNANCE_BLUEPRINT_v1.0.md` §2 (6 levels); `ISKI_DOCUMENT_AND_RESEARCH_INVENTORY_v1.0.md` §7 (7 levels).
- **Exact statements:** The Blueprint's hierarchy is functional (Identity → Charter → Research Map → research frameworks → technical requirements → registers). The Inventory's is a reading/precedence order (owner decisions → Identity → Charter → Research Map → research frameworks → migration documents → agent proposals).
- **Why it matters:** Both are reasonable; they serve different purposes. But having two hierarchies in two migration documents is unnecessary.
- **Type:** Duplication.
- **Resolution:** Note it. Adopt one precedence rule if the owner wants a single statement.
- **Owner approval needed?** No.

## C22 — The "former project name" is never stated

- **Documents involved:** `ISKI_ARENA_AGENT_MASTER_PROMPT_v1.0.md` §2; `ISKI_ARENA_MIGRATION_MASTER_BRIEF_v1.0.md` §1.
- **Exact statements:** Both say not to revive the former project name, but no supplied document says what that name was.
- **Why it matters:** The instruction is unverifiable as written. It does not affect current work, but it is a gap in the record.
- **Type:** Gap.
- **Resolution:** The owner can confirm the former name if it matters for the record; otherwise treat the instruction as "use ISKI only".
- **Owner approval needed?** No.

---

## Verified facts versus unresolved questions

**Verified by inspection:**
- 13 files received; all 12 manifest files present; the extra file is RM-001 v0.1.
- All four core documents are **proposed and not ratified**.
- RM-001 v0.1 is the full framework; the v0.2-named file is revision instructions only.
- R1, R2, and R3 were approved but had not been integrated. **They are now integrated** in `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.2.md`, verified by diff.
- Categories A–G are preserved unchanged in RM-001 v0.2.
- No `00_CONTROL` files exist in the workspace.
- Only RM-001 exists among RM-001–RM-008.
- The Charter's A–G and RM-001's A–G are different schemes.
- The Inventory's "planned documents" note is stale.

**Unresolved (cannot be settled from the supplied documents):**
- Current status of `SEQ-REORDER-001`, `GATE-4`, `GATE4-SCOPE-001`, `TASK-010`, `DM-CONCEPT-001`, `DQ-06/07/08/09`, `F-03`, `L-1`, and the `00_CONTROL` files.
- Which governing-principles list is canonical (10 or 8).
- Whether UIRT includes acceptance, and whether "general intelligence" or "ASI" is the intended frame.
- Whether the additional prohibitions in the Vision document should have standing.
- The former project name.
- The intended date of the Migration Brief.

---

# Output D — Decision and authority register

## D1. Explicit owner-approved decisions

| Decision | Documentary basis | Status |
|---|---|---|
| RM-001 amendment **R1** — hadith transmission structure | `ISKI_RM-001_..._v0.2.md` header ("R1, R2, and R3 approved by project owner"); `ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` §3.1 | Approved; **now integrated** |
| RM-001 amendment **R2** — claim-level traceability | Same | Approved; **now integrated** |
| RM-001 amendment **R3** — conceptual record distinctions | Same | Approved; **now integrated** |
| UIRT remains a research hypothesis, not an established law | `ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` §3.2; `ISKI_FOUNDATIONAL_IDENTITY_v0.2.md` §5; `ISKI_RESEARCH_CHARTER_v0.2.md` §5 | Approved direction |
| Participation open to those who disagree with Islamic premises | `ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` §3.3; Identity §6; Charter §2 | Approved direction |
| Project name is ISKI; no former name or LLM-product framing | `ISKI_CURRENT_DECISIONS_AND_OUTSTANDING_WORK_v1.0.md` §3.4; Master Brief §1 | Approved direction |

## D2. Proposed documents and policies (not ratified)

| Document | Version | Status | Basis |
|---|---|---|---|
| Foundational Identity | 0.2 | Proposed draft — not yet ratified | Core doc |
| Research Charter | 0.2 | Proposed draft — not yet ratified | Core doc |
| Research Map | 0.1 | Proposed research plan — not yet ratified | Core doc |
| RM-001 Source and Authority Framework | 0.2 (integrated) | Proposed research framework — not yet ratified | Core doc; revised this session |
| Research and Governance Blueprint | 1.0 | Proposed operational blueprint — subject to owner review | Migration doc |
| Arena Agent Master Prompt | 1.0 | Proposed operating prompt | Migration doc |
| Foundational Vision and Strategic Context | 1.0 | Migration reference | Migration doc |
| Arena Migration Master Brief | (no version) | Migration reference | Migration doc |
| Current Decisions and Outstanding Work | 1.0 | Proposed migration reference | Migration doc |
| Document and Research Inventory | 1.0 | Proposed migration reference | Migration doc |
| Critical Conversation Handoff | 1.0 | Migration reference | Migration doc |
| Arena First Session Prompt | 1.0 | Proposed operational prompt | Migration doc |

## D3. Research hypotheses (not established)

| Hypothesis | Documentary basis | Status |
|---|---|---|
| UIRT — a sufficiently advanced level of general intelligence may independently recognise fundamental truths and moral obligations | Identity §5; Charter §5; Research Map Track 5 | Open hypothesis; must be falsifiable; ISKI must remain worthwhile if false |
| Distributed/collective capability — multiple individually sub-threshold systems could collectively reproduce ASI-comparable capability | Vision §6; Research Map Track 5; Blueprint Track 5 | Strategic concern / hypothesis; no track owns it directly |

## D4. Unresolved owner decisions

| Issue | Documentary basis | Why it needs the owner |
|---|---|---|
| Accept the integrated RM-001 v0.2 | This report; revision instructions §5 | Owner approval of the revised artifact |
| Adopt a canonical governing-principles list (10 vs 8) | C6 | Governing policy |
| Resolve the A–G classification collision | C3 | Affects how all research is classified |
| Clarify UIRT wording (recognise vs recognise+accept; general intelligence vs ASI) | C4, C5 | Defines the central hypothesis |
| Supply or confirm the missing `00_CONTROL` records | C18 | Required to verify historical decisions |
| Decide the document-control structure and whether to consolidate core documents | C20; Master Brief §15 | Affects how the project is managed |
| Consider the institutional/investor safeguard question | Critical Handoff §10 | Governance design; longer-term |

## D5. Historical decisions awaiting verification (do not treat as current)

| Identifier | Recorded meaning | Source | Verification status |
|---|---|---|---|
| `SEQ-REORDER-001` | 8-stage sequence: stages 1–4, 5a architecture, 6a pilot, 6b evidence review, 7 evaluation, 8 production ingestion | Current Decisions §6.2 | **Unverified**; conflicts with current 7-stage/Phase A–E scheme |
| `GATE-4` | Technology-evaluation scoping, not architecture readiness | Current Decisions §6.3 | **Unverified** |
| `GATE4-SCOPE-001` | Scoping by requirement IDs, not data model | Current Decisions §6.3 | **Unverified** |
| `TASK-010` | Accepted four artifacts/decisions; §21.2 satisfied | Current Decisions §6.4 | **Unverified** |
| `DM-CONCEPT-001` | Acceptance/revision alignment issue | Current Decisions §6.4 | **Unverified** |
| `DQ-06`, `DQ-07`, `DQ-08`, `DQ-09` | Open questions | Current Decisions §6.4 | **Unverified** |
| `F-03` | Mis-cited cross-reference or quarantined issue; only authorised documentation work | Current Decisions §5, §6.4 | **Unverified** |
| `L-1` | Production source selection unauthorised pending pilot evidence review | Current Decisions §6.4 | **Unverified** |
| `00_CONTROL/*` | Project identity, status, constitution, changelog, task register | Current Decisions §6.1; Inventory §6 | **Not found** |

## D6. Activities that are not authorised

| Restricted activity | Documentary basis |
|---|---|
| Database schema implementation | Master Brief §12; Blueprint §13; Current Decisions §5; First Session Prompt §9 |
| Production corpus ingestion | Same |
| Production embeddings or indexes | Same |
| Automatic merging of duplicate traditions/records | Same |
| Insertion of AI-generated text into source matn | Same |
| Modification of original source artifacts without authority | Same |
| Production source selection | Master Brief §12; Blueprint §13 |
| Treating technology evaluation as implementation permission | First Session Prompt §9; Blueprint §12; Critical Handoff §13.2 |
| Treating a proposed pilot as production permission | First Session Prompt §9 |
| Work on F-03 beyond authorised documentation | Current Decisions §5 (unverified) |
| Unauthorised implementation tasks generally | Master Brief §12 |

---

# Output E — Research programme assessment

## The eight tracks

| Track | Purpose | Depends on | Can proceed now? | Needs specialist human review? | Would cross into unauthorised implementation? |
|---|---|---|---|---|---|
| **1. Foundational Knowledge and Source Integrity** | Decide what knowledge ISKI preserves and how authenticity/authority is established | Nothing foundational; it is the foundation | **Yes** — RM-001 v0.2 done; RM-002 scoping possible | **Yes** — hadith authentication, Qur'anic text, tafsir/fiqh attribution | Corpus ingestion, production source selection, matn insertion |
| **2. Knowledge Representation for Advanced AI** | How to structure knowledge so advanced AI can retrieve, understand, connect, verify | Track 1; RM-003 | **Yes** — conceptual and literature research | Yes — knowledge engineering, ontology, portability | Schema, embeddings, indexes |
| **3. Islamic Worldview, Truth, and Reality** | Represent the Islamic understanding of reality, revelation, reason, purpose, accountability | Track 1 sources; Track 4 | **Yes** — research and drafting from sources | **Yes** — Islamic theology, philosophy, kalam | None directly; content needs scholarly review |
| **4. Ethics, Responsibility, and Conduct** | Represent moral principles and their implications for decisions | Track 3 | **Yes** — RM-004 scoping | **Yes** — Islamic ethics, jurisprudence, AI ethics | None directly |
| **5. UIRT** | Test whether a sufficiently advanced intelligence could independently recognise truths/obligations | Tracks 2–4 (to define recognition); independent criticism | **Yes** — definitional and literature work; RM-005 scoping | **Yes** — AI safety/alignment, philosophy of mind, epistemology | Experiments on AI systems must be lawful and authorised; no unauthorised access |
| **6. Pluralistic Knowledge Infrastructure Ecosystem** | Independent, interoperable infrastructures across communities | Track 2 (shared standards); Track 8 | **Yes** — conceptual framework, standards research | Yes — governance, law, interoperability | None directly |
| **7. AI Access, Security, and Infrastructure Resilience** | Discoverability, security, preservation, resilience | Track 2; Track 8 | **Yes** — requirements and risk research; RM-007 scoping | Yes — cybersecurity, distributed systems | Infrastructure deployment, storage, access controls |
| **8. Governance, Independence, and Long-Term Stewardship** | Protect mission, integrity, independence, continuity | None foundational; informs all | **Yes** — governance research, options, IP/licensing | **Yes** — law, institutional design, governance | Consequential commitments, legal structures, funding decisions |

## Overall assessment

- **The programme is well designed and correctly sequenced.** It puts source integrity and representation before machinery, and it treats UIRT as a hypothesis.
- **The dependency logic is sound but should not be treated as a rigid waterfall.** The Blueprint itself says dependencies are provisional. Tracks 1, 3, 4, and 8 can advance in parallel at the research level; Tracks 2 and 7 depend on Track 1; Track 5 depends on 2–4; Track 6 depends on 2 and 8.
- **The most urgent research is Track 1**, because everything else depends on knowing what a source is, how authentic it is, and how authority is attributed. RM-001 v0.2 is the foundation.
- **The most dangerous research is Track 5**, not because it is wrong but because it is the most susceptible to confirmation bias and to overclaiming. It needs the strongest adversarial design.
- **Specialist human review is not a bottleneck to be avoided but a requirement.** Hadith authentication, Qur'anic text, tafsir/fiqh, Islamic theology and ethics, AI safety, philosophy of mind, cybersecurity, and law all require qualified humans. The AI-first model is sound; the human-verification model must be real, not decorative.

## Missing research questions and major gaps

1. **No track owns the distributed/collective-capability question.** It appears in Vision §6, Research Map Track 5, and Blueprint Track 5, but no deliverable or question ID is assigned to it. Given that the owner considers it a strategic concern, it should have an explicit home.
2. **No operational method yet for testing UIRT without circularity.** Charter §5 and Research Map Track 5 demand it; RM-005 is the intended home, but it does not exist.
3. **No research question on long-term digital preservation and format longevity.** Track 7 mentions preservation, but there is no dedicated question about how to keep machine-readable knowledge intelligible across generations of technology.
4. **No research question on how to evaluate knowledge-representation quality for future, materially different AI architectures.** The Critical Handoff §14 raises this as unresolved; no track assigns it.
5. **No governance of AI-generated content at scale.** The Charter and RM-001 govern AI-generated material, but there is no research question about how the project itself prevents its own AI workforce from quietly degrading source integrity.
6. **No resource, cost, or effort model.** Identity §11 gives qualitative success dimensions, but there is no plan for measuring them or for sustaining the work.
7. **No explicit question on selecting interoperability standards** (Track 6 mentions interoperability but does not ask which standards, and how to avoid capture by a vendor's standard).
8. **The A–G classification collision (C3)** will eventually corrupt research records if it is not fixed.

---

# Output F — Recommended next-work plan

The sequence below prioritises foundational and high-dependency work and avoids unnecessary parallel activity. "Owner approval" means the task should not begin until the owner decides.

## F1. Request the missing historical control records — **owner action**

- **Purpose:** Verify `SEQ-REORDER-001`, `GATE-4`, `GATE4-SCOPE-001`, `TASK-010`, `DM-CONCEPT-001`, `DQ-06/07/08/09`, `F-03`, `L-1`, and the `00_CONTROL` files.
- **Expected output:** The files themselves, or a written confirmation that they are unavailable.
- **Dependencies:** None.
- **Evidence required:** The original records.
- **Review requirements:** Agent comparison against the migration register.
- **Completion criteria:** Each identifier is either verified current, verified superseded, or confirmed lost.
- **Owner approval needed:** **Yes** — only the owner can supply them.

## F2. Owner review and acceptance of RM-001 v0.2 — **owner decision**

- **Purpose:** Confirm that the integrated revision correctly applies R1–R3.
- **Expected output:** An accepted v0.2, or a list of requested corrections.
- **Dependencies:** None.
- **Evidence required:** The diff already produced; the document itself.
- **Review requirements:** Owner review; later, specialist review of the hadith distinctions.
- **Completion criteria:** Owner states acceptance or requests changes.
- **Owner approval needed:** **Yes.**

## F3. Adopt a canonical principles list and resolve the A–G collision — **owner decision**

- **Purpose:** Give the project one list of governing principles and two clearly separated classification schemes.
- **Expected output:** A one-page decision (or a short amendment to the Charter/RM-001).
- **Dependencies:** None.
- **Evidence required:** C6 and C3 above.
- **Review requirements:** Agent drafts; owner decides.
- **Completion criteria:** One canonical list; an explicit note that Charter A–G = claim classifications and RM-001 A–G = source categories.
- **Owner approval needed:** **Yes.**

## F4. Clarify UIRT wording — **owner decision (or delegate to RM-005)**

- **Purpose:** Fix the hypothesis definition.
- **Expected output:** A one-paragraph authoritative definition.
- **Dependencies:** None.
- **Evidence required:** C4, C5.
- **Review requirements:** Agent drafts; owner decides; later independent review.
- **Completion criteria:** The definition is written into RM-005 scope and reflected in the Identity/Charter where needed.
- **Owner approval needed:** **Yes** for the definition; the drafting is mine.

## F5. Create the project registers — **agent, routine and reversible**

- **Purpose:** Establish the Research Register, Decision Log, Task Register, and Document Register.
- **Expected output:** Four controlled records (format to be confirmed; the Blueprint says the format should follow examination of the control records, which are missing).
- **Dependencies:** F1 (to avoid duplicating or contradicting existing records).
- **Evidence required:** The registers' required fields from Research Map §9 and Blueprint §9.
- **Review requirements:** Agent creates; owner reviews.
- **Completion criteria:** Every existing document, decision, and open question is entered; historical identifiers are marked unverified.
- **Owner approval needed:** **No** (routine), but the format should be confirmed.

## F6. Begin RM-002 — Islamic Knowledge Domain Map — **agent, research**

- **Purpose:** Identify the major knowledge domains and their relationships.
- **Expected output:** A draft domain map.
- **Dependencies:** RM-001 v0.2 accepted (F2).
- **Evidence required:** The source categories and distinctions in RM-001; representative Islamic knowledge domains.
- **Review requirements:** Agent research; specialist review of domain boundaries.
- **Completion criteria:** A map that shows domains, sources, and relationships without collapsing distinctions.
- **Owner approval needed:** **No** for research; yes before any implementation use.

## F7. Begin RM-005 — UIRT Research Specification — **agent, research**

- **Purpose:** Define the hypothesis, variables, possible tests, and falsification criteria.
- **Expected output:** A draft specification.
- **Dependencies:** F4 (definition); Tracks 2–4 for what "recognition" would mean.
- **Evidence required:** Literature on intelligence, alignment, epistemic convergence; disconfirming evidence.
- **Review requirements:** Independent adversarial review is essential.
- **Completion criteria:** A specification that is falsifiable, non-circular, and survives adversarial review.
- **Owner approval needed:** **No** for research; yes before any experiments.

## F8. Establish a specialist-review plan for Track 1 — **owner decision on people**

- **Purpose:** Ensure hadith, Qur'anic, tafsir, and fiqh material receives qualified review.
- **Expected output:** A short review plan naming the kinds of expertise needed and how reviews will be commissioned.
- **Dependencies:** None.
- **Evidence required:** RM-001 §13.
- **Review requirements:** Owner identifies or authorises reviewers.
- **Completion criteria:** A plan exists; no high-stakes religious claim is treated as verified without it.
- **Owner approval needed:** **Yes** (engaging people and committing the project).

## F9. Research institutional and investor safeguards — **agent research, owner decision later**

- **Purpose:** Answer the owner's question about preserving bargaining power with future partners/investors (Critical Handoff §10).
- **Expected output:** An options paper with trade-offs, not a recommendation of a specific legal structure.
- **Dependencies:** Track 8; F5 registers.
- **Evidence required:** Governance models, mission-protection mechanisms, IP/licensing approaches.
- **Review requirements:** Qualified legal/governance review before any decision.
- **Completion criteria:** The owner has a clear set of options and consequences.
- **Owner approval needed:** **Yes** before any commitment; research itself is authorised.

## F10. Correct minor document-control issues — **agent, routine**

- **Purpose:** Fix the stale Inventory note (C15), the Migration Brief date (C16), missing document IDs (C14), and terminology (C17).
- **Expected output:** Corrected migration documents, or a recorded list of corrections pending a consolidated revision.
- **Dependencies:** None.
- **Evidence required:** C14–C17.
- **Review requirements:** Agent; owner informed.
- **Completion criteria:** No known factual error remains in the migration set.
- **Owner approval needed:** **No**, but the owner should be told what was changed.

---

# Output G — Owner decision brief

Only the decisions that genuinely need you are listed. Everything else above is either done, routine, or research I can carry out.

## G1. Accept the integrated RM-001 v0.2

- **What this means:** I have produced a proper RM-001 v0.2 by applying your three approved amendments (R1 hadith structure, R2 claim traceability, R3 conceptual distinctions) to the original v0.1 text. The original v0.1 is preserved unchanged. The status remains "proposed — not ratified". Categories A–G are untouched. No database schema was introduced.
- **Why it matters:** Without this, the approved amendments existed only as instructions and the framework could not advance.
- **Alternatives:** Accept as is; request specific corrections; or defer.
- **If approved:** RM-001 v0.2 becomes the working framework for Track 1 and the reference for RM-002/RM-003. It still needs specialist review later.
- **If rejected or deferred:** Track 1 remains on v0.1, and dependent work waits.
- **Do you need to decide?** **Yes.** I recommend **accept**, subject to later specialist review.

## G2. Choose one governing-principles list and settle the A–G collision

- **What this means:** Two migration documents give different lists of the project's governing principles (10 items vs 8). Separately, the Charter's A–G claim classifications and RM-001's A–G source categories use the same letters for different things.
- **Why it matters:** The principles are the project's conscience; the classification collision will cause real errors in research records.
- **Alternatives:** (a) Adopt the 10-item list and add an explicit note separating the two A–G schemes; (b) adopt the 8-item list; (c) treat the principles as aspirational and leave both lists.
- **If approved:** One canonical list and one clear classification rule.
- **If rejected or deferred:** Two lists remain, and the classification collision persists.
- **Do you need to decide?** **Yes.** I recommend **(a)**.

## G3. Define UIRT precisely

- **What this means:** Decide whether UIRT is about **recognition only** or **recognition and acceptance**, and whether the intended level is **"sufficiently advanced general intelligence"** or **"sufficiently intelligent ASI"**.
- **Why it matters:** This is the project's central hypothesis. A vague or shifting definition makes the research unfalsifiable and exposes the project to justly criticising it for moving the goalposts.
- **Alternatives:** (a) Recognition only, general-intelligence framing (my recommendation); (b) recognition + acceptance; (c) ASI-specific framing.
- **If approved:** RM-005 can be written against a fixed definition.
- **If rejected or deferred:** UIRT research cannot be specified, and Track 5 stalls.
- **Do you need to decide?** **Yes.** I recommend **(a)**, with acceptance and conduct as separate dependent questions.

## G4. Supply the historical control records (or confirm they are unavailable)

- **What this means:** The `00_CONTROL/` files and the identifiers `SEQ-REORDER-001`, `GATE-4`, `GATE4-SCOPE-001`, `TASK-010`, `DM-CONCEPT-001`, `DQ-06/07/08/09`, `F-03`, and `L-1` are not in the package and not in the workspace.
- **Why it matters:** These records determine whether earlier sequencing, gating, and restriction decisions are still current. Treating them as current without verification could authorise work that the core documents forbid.
- **Alternatives:** (a) Provide the files; (b) confirm they are lost and must be reconstructed from decisions rather than records; (c) confirm they are superseded and can be ignored.
- **If approved:** Historical status becomes clear.
- **If rejected or deferred:** All historical identifiers remain "unverified", and the current Charter/Research Map scheme governs by default.
- **Do you need to decide?** **Yes.** I recommend **(a)**, falling back to **(c)** if the files no longer exist.

## G5. Confirm the document-control arrangement

- **What this means:** Decide where ISKI's controlled documents live, in what format, and whether to proceed later with the planned `ISKI_CORE_DOCUMENTS.md` consolidation.
- **Why it matters:** The project's portability and continuity depend on it. Right now the controlled documents are only in a migration package.
- **Alternatives:** (a) Keep the current repository as the controlled home and create registers now; (b) wait until the control records are found; (c) consolidate the core documents now.
- **If approved:** I can create the registers and bring the documents under version control.
- **If rejected or deferred:** Continuity depends on the migration package alone.
- **Do you need to decide?** **Yes**, but this can wait until G4 is answered. I recommend **(a)** with the consolidation deferred.

## G6. Approve the next research tasks (RM-002 and RM-005 scoping)

- **What this means:** Authorise me to begin drafting the Islamic Knowledge Domain Map (RM-002) and the UIRT Research Specification (RM-005) as **research documents**. No implementation, no data, no infrastructure.
- **Why it matters:** These are the next foundational deliverables and unblock Tracks 2–5.
- **Alternatives:** Approve both; approve one; defer both.
- **If approved:** Research proceeds within the authorised scope.
- **If rejected or deferred:** The programme waits.
- **Do you need to decide?** **Yes**, though these are research tasks within my normal scope. I recommend **approve both**, with RM-005 gated on G3.

---

# What I did in this session

1. **Verified the attachment set.** 13 files received; all 12 manifest files present; all read in full. The extra file is RM-001 v0.1.
2. **Read every core and migration document in full**, including internal metadata, versions, statuses, parents, dependencies, completion criteria, and restrictions.
3. **Inspected the RM-001 discrepancy directly.** Confirmed the v0.2-named file is a standalone instruction document, not an integrated framework, and that v0.1 contains no appended instructions.
4. **Produced the integrated RM-001 v0.2** by applying R1, R2, and R3 exactly as specified:
   - Version line changed from 0.1 to 0.2; status unchanged.
   - R1 added to §3 Category B and §6.
   - R2 added to §9 and §11.
   - R3 replaced the §12 introduction and added the post-table paragraph.
   - Categories A–G unchanged; no final schema introduced; Identity and Charter untouched.
5. **Preserved RM-001 v0.1 unchanged** as the historical version.
6. **Verified the result by diff.** The only differences from v0.1 are the version line and the six authorised insertions. No other text or formatting changed.
7. **Searched for the historical control records.** Not found in the package or the workspace.
8. **Wrote this report** and saved it as a project artifact.

**Files now in the repository:**
- `ISKI_FIRST_SESSION_REPORT_v1.0.md` (this report)
- `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.2.md` (integrated revision)
- `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.1.md` (preserved historical version)

**What I did not do:** No database, no schema, no corpus, no embeddings, no indexes, no merging, no source modification, no production selection, no pilot, no experiments on AI systems, and no changes to the Foundational Identity or Research Charter.

---

# Immediate next steps

1. **You decide G1–G4** (accept RM-001 v0.2; settle principles and A–G; define UIRT; supply control records).
2. **I create the registers** (F5) once you confirm the arrangement (G5), or immediately if you prefer.
3. **I begin RM-002 and RM-005 scoping** (F6, F7) once G3 and G6 are settled.
4. **I correct the minor document-control issues** (F10) and report what changed.

Nothing in this report should be read as a ratification, an approval, or a claim that the project is further advanced than it is. The project has one completed framework (RM-001), a clear plan, and a set of decisions that need its owner.

---

# Addendum A — Owner decisions and second-pass reconciliation (2026-12-27)

## A.1 Owner decisions recorded

| Item | Decision | Register reference |
|---|---|---|
| G1 | **Accept** the integrated RM-001 v0.2. | DEC-002 |
| G2 | **Agree** — adopt the 10-item canonical principles; separate the two A–G schemes. | DEC-003, DEC-004 |
| G3 | **Agree** — define UIRT as recognition only (general-intelligence framing); acceptance and conduct as separate dependent questions. | DEC-005 |
| G4 | Historical control records **unavailable and outside project scope**. | DEC-006 |
| G5 | **Agree** — the repository is the controlled home; create the registers. | DEC-007 |
| G6 | **Agree** — approve RM-002 and RM-005 scoping. | DEC-008 |

## A.2 Scope clarification — important

The owner confirmed on 2026-12-27 that **only the Google Drive folder `ISKI` is in scope** for this project. Everything outside that folder is not meant for this project and must not be used.

Consequences:

- The historical control artifacts (`00_CONTROL/…`) and every identifier they contain are **unavailable and out of scope**. They are not treated as current, and no attempt is made to reconstruct them.
- **C18 is revised**: this is now a confirmed scope exclusion, not an open verification question.
- Material glimpsed outside the ISKI folder before this instruction is disregarded and forms no part of this reconciliation.

## A.3 Output A update — additional in-scope files

The Drive `ISKI` folder holds two historical files that were not in the attachment package:

| Filename | Received | Full content readable | Internal version | Internal status | Note |
|---|---|---|---|---|---|
| `ISKI_FOUNDATIONAL_IDENTITY_v0.1.md` | Yes (via Drive `ISKI`) | Yes | 0.1 | Initial founding draft | Declares `Project: Adillah LLM` |
| `ISKI_RESEARCH_CHARTER_v0.1.md` | Yes (via Drive `ISKI`) | Yes | 0.1 | Proposed draft — not yet ratified | Declares `Project: Adillah LLM` |

Both are preserved in `02_HISTORICAL/`. The Drive `ISKI` folder also holds the 13 files supplied as attachments, confirming the package matches the owner's working set.

## A.4 New findings from the version history

**C22 resolved — the former project name.** Identity v0.1 and Charter v0.1 both declare `Project: Adillah LLM`. Identity v0.2 and Charter v0.2 change this to `Project: ISKI`. The rename occurred at v0.2, and the instruction not to revive the former name is now verifiable from in-scope material.

**Foundational Identity v0.1 → v0.2 (verified by diff):**

- Status: "Initial founding draft" → "Proposed draft — not yet ratified".
- Project: "Adillah LLM" → "ISKI".
- §1 reframed: the audience sentence became the digital-knowledge-library purpose, and "not merely an Islamic digital library…" became "not a conversational AI product or a conventional language model…".
- §5 added: "It must not be treated as an established scientific law."
- §6 added the pluralistic ecosystem commitment.

**Research Charter v0.1 → v0.2 (verified by diff):**

- Parent reference v0.1 → v0.2; Project "Adillah LLM" → "ISKI".
- §3 added the commitment to actively encourage independent equivalent infrastructures.
- No other changes. The Charter's A–G claim classifications and its UIRT treatment are unchanged from v0.1.

**UIRT wording.** "Recognise and accept" appears in both Identity v0.1 and v0.2. It is a long-standing wording issue, not a v0.2 regression. The Charter and Research Map have always said "recognise" only. DEC-005 resolves the conflict.

## A.5 Artifacts produced in the second pass

| Artifact | Location |
|---|---|
| Foundational Identity v0.3 | `ISKI_FOUNDATIONAL_IDENTITY_v0.3.md` |
| Research Charter v0.3 | `ISKI_RESEARCH_CHARTER_v0.3.md` |
| Document Register | `00_REGISTERS/DOCUMENT_REGISTER.md` |
| Decision Log | `00_REGISTERS/DECISION_LOG.md` |
| Research Register | `00_REGISTERS/RESEARCH_REGISTER.md` |
| Task Register | `00_REGISTERS/TASK_REGISTER.md` |
| Repository index | `README.md` |
| Historical versions | `02_HISTORICAL/` |

## A.6 Exactly what changed in the two core documents

**Foundational Identity v0.3** — three changes from v0.2:

1. Version line 0.2 → 0.3.
2. §5: "recognise and accept" → "recognise"; added the sentence stating that acceptance and conduct are separate dependent research questions.
3. Added a revision history.

Nothing else changed. §1, §2, §3, §4, §6–§11 and the foundational statement are untouched.

**Research Charter v0.3** — five changes from v0.2:

1. Version line 0.2 → 0.3; parent reference v0.2 → v0.3.
2. Added §2.1 Governing principles (the canonical 10-item list).
3. Added the note in §4.1 separating the Charter's A–G claim classifications from RM-001's A–G source categories.
4. §5: added the sentence aligning UIRT with the Identity v0.3 definition.
5. Added a revision history.

Nothing else changed.

## A.7 Revised next steps

1. Complete RM-002 and RM-005 scoping (TASK-007, TASK-008).
2. Owner: specialist review plan for Track 1 (TASK-009).
3. Agent: assign a home track to the distributed-capability question (TASK-012).
4. Agent: correct the minor document-control issues (TASK-011).
5. Owner: decide on ratification when the foundational documents are ready.

---

# Addendum B — Further owner decisions (2026-12-27)

## B.1 Decisions

| Item | Decision | Register reference |
|---|---|---|
| Specialist review | **No human specialists at this stage.** The agent performs source verification by comparison against trustworthy sources. | DEC-009 |
| Additional prohibitions | **Declined.** The prohibitions appearing only in the Foundational Vision document are not adopted and remain migration commentary. | DEC-010 |

## B.2 How verification will work at this stage

Owner direction is recorded in `ISKI_SOURCE_VERIFICATION_PROTOCOL_v1.0.md`. The protocol states the limitation plainly:

> Agent verification is **not** qualified human scholarly authentication. It does not establish hadith grading, resolve a scholarly disagreement, issue a ruling, or settle a theological question. Any authentication-grade or high-stakes religious claim remains unverified until a qualified human scholar reviews it.

The protocol permits the agent to compare claims against multiple independent trustworthy sources, record exactly what each source says with edition and locator, distinguish source statements from agent inference, produce traceable evidence tables, and state where evidence is insufficient.

It forbids the agent from declaring a hadith authentic or weak, resolving a disagreement, presenting inference as a scholarly finding, or treating dependent sources as independent confirmation. High-stakes claims must be flagged **"requires qualified human review"** and are not treated as settled.

## B.3 Consequences for the scopes

RM-002 §9 and RM-005 §10 were revised. Adversarial review is performed by separate agent passes; any claim carrying public or institutional weight is flagged for qualified human review before external use. Engaging external specialists remains an owner decision for a later stage.

## B.4 Status of the open items

- Engagement of qualified human specialists: **deferred by owner direction.**
- Additional prohibitions: **closed — declined.**
- Next: RM-002 and RM-005 research, and the first Track 1 verification exercise (TASK-015).

---

**END OF FIRST SESSION REPORT**
