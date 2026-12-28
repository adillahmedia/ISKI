# ISKI — Research Register

**Document ID:** ISKI-REG-RES
**Version:** 1.0
**Status:** Active project register
**Maintained by:** Arena Agent
**Last updated:** 2026-12-27

---

## 1. Purpose

This register tracks every substantial research question: its track, priority, status, assumptions, evidence, competing arguments, responsible agent, required reviewer, dependencies, conclusion, confidence, and next action.

A research question is never marked complete merely because it has been discussed. A completed task is not permanently settled; it can be reopened by new evidence.

## 2. Status values

`Not yet investigated` · `Under investigation` · `Evidence gathered` · `Under independent review` · `Provisionally concluded` · `Accepted for the current project purpose` · `Reopened due to new evidence`

## 3. Priority values

**P0** foundational blocker · **P1** critical · **P2** important · **P3** exploratory. Priority records dependency and urgency, not intellectual interest.

## 4. Track 1 — Foundational Knowledge and Source Integrity

Source of questions: RM-001 §14.

| ID | Question | Priority | Status | Dependencies | Required reviewer | Next action |
|---|---|---|---|---|---|---|
| RM-001-Q01 | Which source categories require separate authentication procedures? | P0 | Partially advanced — VERIF-EX-001/002/003 (cross-tradition); P-1…P-3 in RM-001 v0.3 (DEC-012); operationalised as RM-003 REQ-05/REQ-06 (v0.1, TASK-023); non-ḥadīth re-test EX-004 (TASK-024) → EX004-P1/P2 incorporated; **RM-003 adopted v0.2 (DEC-019)** | RM-001 v0.3 | Hadith and Qur'anic specialist | Scope within RM-002/RM-004 |
| RM-001-Q02 | How should differences between hadith grading methodologies be represented without flattening them into one score? | P0 | Evidence gathered (one worked example: ISKI-VERIF-EX-001 §4.3–4.4) | RM-001 v0.2 §3 Category B | Hadith specialist (outstanding; DEC-009) | Second exercise on contested material; assessment-scope requirement drafted |
| RM-001-Q03 | How should different qira'at and textual traditions be represented? | P1 | Not yet investigated | RM-001 v0.2 | Qur'anic textual specialist | Literature review |
| RM-001-Q04 | How should scholarly disagreement be represented when positions differ in authority, acceptance, or historical influence? | P0 | Evidence gathered (VERIF-EX-001 interpretation disagreement; RM-002 CB register) | RM-001 v0.2 §7 | Islamic legal/theological scholar (outstanding; DEC-009) | Requirements for RM-003; tradition-axis symmetry test (RM-002 §9) |
| RM-001-Q05 | What is the minimum provenance required for a source to be included in the library? | P0 | Not yet investigated | RM-001 v0.2 §5 | Editorial/governance + specialist | Draft requirements |
| RM-001-Q06 | How should uncertain authorship, attribution, dating, or edition history be represented? | P1 | Not yet investigated | RM-001 v0.2 §5 | Specialist in the relevant tradition | Literature review |
| RM-001-Q07 | How should AI-generated translations and interpretations be reviewed and labelled? | P1 | Not yet investigated | RM-001 v0.2 §8, §11 | Editorial + AI reviewer | Draft labelling rules |
| RM-001-Q08 | How can the infrastructure prevent generated summaries from gradually being mistaken for original sources? | P1 | Not yet investigated | RM-001 v0.2 §9–§11 | Independent critic | Design requirement |
| RM-001-Q09 | What technical mechanisms can preserve source integrity and change history over long periods? | P1 | Not yet investigated | RM-001 v0.2 §10 | Digital preservation specialist | Literature review |
| RM-001-Q10 | Which aspects of this framework can become shared technical standards for independent non-Islamic infrastructures without imposing Islamic authority on them? | P2 | Not yet investigated | RM-001 v0.2 | Governance + interoperability reviewer | Defer to RM-006 |

## 5. Cross-track and strategic questions

Source of questions: `ISKI_CRITICAL_CONVERSATION_HANDOFF_v1.0.md` §14, plus gaps identified in the first-session report.

| ID | Question | Track | Priority | Status | Next action |
|---|---|---|---|---|---|
| SQ-01 | What is the smallest initial ISKI capability that would demonstrate genuine value? | All | P0 | Not yet investigated | Owner discussion; informs RM-002 scope |
| SQ-02 | What evidence would justify expanding from foundational research into technical implementation? | All | P0 | Not yet investigated | Define in RM-003/RM-007 scope |
| SQ-03 | How should ISKI evaluate the quality of knowledge representations for future AI systems fundamentally different from today's models? | 2 | P1 | Not yet investigated | Literature review |
| SQ-04 | What would constitute a meaningful test of UIRT? | 5 | P0 | Under investigation — RM-005 v1.0 (adopted DEC-015) specifies protocol (no experiment authorised) | Owner review of RM-005 v1.0; RM-003/RM-004 dependencies |
| SQ-05 | How should independent knowledge infrastructures interoperate without surrendering their foundational identities? | 6 | P2 | Not yet investigated | RM-006 scope |
| SQ-06 | What institutional structure could protect ISKI's mission while allowing partners, contributors, and investors? | 8 | P1 | Not yet investigated | Options paper |
| SQ-07 | How should ISKI balance openness, source integrity, security, and controlled access? | 7 | P1 | Not yet investigated | RM-007 scope |
| SQ-08 | Which responsibilities must remain with qualified human scholars or other accountable experts? | All | P0 | Not yet investigated | Specialist review plan |
| SQ-09 | What would make ISKI resilient if its original founder, primary AI provider, or initial funding source became unavailable? | 8 | P1 | Not yet investigated | Governance research |
| GAP-01 | Distributed/collective-capability question (multiple sub-threshold systems reproducing ASI-comparable capability). | 5 (home), 7 (supporting) | P1 | **Assigned 2026-12-27 (TASK-012)** — question RQ-05-07 in RM-005 §9 | RM-005 owner review; RM-007 downstream |
| GAP-02 | Operational method for testing UIRT without circularity. | 5 | P0 | **Under investigation** — RM-005 v1.0 (DEC-015) proposes NR-1 + Phases 0–4; owner review pending | Owner review; F4/F5 discipline decision |
| GAP-03 | No dedicated question on long-term digital preservation and format longevity. | 7 | P1 | **Gap** | Add to RM-007 scope |
| GAP-04 | No research question on how to evaluate representation quality for materially different future architectures. | 2 | P1 | **Gap** | Add to RM-003 scope |
| GAP-05 | No research question on governing AI-generated content produced at scale by ISKI's own workforce. | 1/2 | P1 | **Gap** | Add to RM-003/RM-004 scope |
| GAP-06 | No resource, cost, or effort model for the programme. | 8 | P2 | **Gap** | Add to governance research |
| GAP-07 | No explicit question on selecting interoperability standards without vendor capture. | 6 | P2 | **Gap** | Add to RM-006 scope |
| GAP-08 | The A–G classification collision risk (now mitigated by Charter §4.1 note). | All | — | **Resolved 2026-12-27** | — |

## 6. Research hypotheses

| ID | Hypothesis | Track | Status | Falsification requirement |
|---|---|---|---|---|
| H-UIRT | A sufficiently advanced level of general intelligence may independently recognise fundamental truths and moral obligations represented by ISKI. | 5 | Open hypothesis — not established; specification v0.1 drafted | Falsification criteria F1–F6 in RM-005 §7. ISKI must remain worthwhile if false (RM-005 §10). |
| H-DIST | Multiple individually sub-threshold systems could collectively reproduce capabilities comparable to those associated with ASI. | 5 (home), 7 (supporting) | Strategic concern — **home assigned 2026-12-27 (TASK-012)**; scoped as RQ-05-07 in RM-005 §9 | Needs definitions of collective capability and attribution rules; RM-007 downstream |

## 7. Evidence discipline

Every entry that reaches a conclusion must record:

1. Directly documented facts.
2. Findings supported by multiple independent sources.
3. Scholarly or expert interpretations.
4. Researcher inferences.
5. AI-generated hypotheses or suggestions.
6. Unresolved questions.

AI agreement is not independent confirmation. Repeated claims are not independent evidence. Inference must be distinguished from direct evidence. Confidence must never exceed the evidence.

## 8. Maintenance rules

1. Update this register whenever a question is formulated, advanced, concluded, or reopened.
2. Record the evidence, not just the conclusion.
3. A conclusion must never be stronger than its evidence.
4. Preserve competing arguments and scholarly disagreement.
5. A research finding does not automatically become policy or an implementation authorisation.

---

**END OF RESEARCH REGISTER**
