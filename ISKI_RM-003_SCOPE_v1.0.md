# RM-003 — Scope: Machine-Readable Knowledge Requirements

**Document ID:** RM-003-SCOPE
**Version:** 1.0
**Status:** Draft scope — **owner approval pending**; this is **not** the completed RM-003 deliverable, and no RM-003 research is authorised until the owner approves this scope
**Parent documents:** ISKI Foundational Identity v0.3; ISKI Research Charter v0.3; ISKI Research Map v0.1; RM-001 v0.3; RM-002 v1.0 (DEC-014)
**Research track:** Track 2 — Knowledge Representation
**Prepared:** 2026-12-28 (next step directed by the owner, together with the adoption of RM-002/RM-005)

---

## 1. Purpose

RM-003 defines **what any future ISKI knowledge record must be able to express** — stated as testable requirements — so that later schema and technology work is governed by evidenced intellectual needs rather than vendor shapes or intuitions.

RM-001 (adopted framework, v0.3) defines what a source is and how authority is attributed. RM-002 v1.0 maps the knowledge domains sources belong to. RM-003 sits between them and everything downstream: it converts RM-001's conceptual distinctions into **requirements** (not a schema), each traceable to worked evidence.

## 2. Why this comes now

Three verification exercises (ISKI-VERIF-EX-001/002/003, TASK-015/016/018) have now stress-tested RM-001's distinctions against real material — a consensus-famous report, a many-route debated report, and a cross-tradition contested cluster. Each produced candidate requirements that survived adversarial review. The Research Map places machine-readable requirements in Phase A, immediately after the domain map. Writing the requirements now — while the evidence is fresh and before any schema temptation — is the cheapest point to capture them.

## 3. Scope

**In scope:**

- A numbered set of requirements for what ISKI records must express, covering at minimum the candidate areas in §4.
- For each requirement: its statement, its test (how a reviewer would check a record/build against it), and its evidence trace (which exercise, section, and occurrence motivated it).
- Explicit treatment of disagreement: requirements must accommodate attributed, conflicting assessments without flattening (RM-001-Q02/Q04).
- Explicit treatment of tradition: records must carry RM-002's tradition axis without any tradition's boundary/content treated as default (RM-002 v1.0 §9; EX-003).
- The boundary between *requirements*, *schema*, and *implementation*, stated so later stages cannot silently collapse them.

**Out of scope (explicitly):**

- Database schema design, data modelling in any technical notation, or selection of technology/formats. (Technology evaluation, if ever authorised, is a separate decision; evaluation ≠ implementation permission.)
- Corpus construction, ingestion, embeddings, indexing, or merging of records.
- Any adjudication of the gradings, doctrines, or interpretations recorded in the exercises. RM-003 consumes their *structure*, not their truth.

## 4. Candidate requirement areas (from the three exercises — to be confirmed, refined, or rejected during RM-003 research)

| # | Candidate area | Evidence |
|---|---|---|
| CR-1 | Occurrence / passage / textual-version records that never merge distinct occurrences or versions | EX-001 (Bukhari 1 ≠ 54 ≠ Muslim 1907); EX-002 (2043 ≠ 2044 ≠ 2045); EX-003 §4.4 (one name ≠ one report) |
| CR-2 | Locator value **plus locator scheme** on every occurrence/passage record (P-1, adopted DEC-012) | EX-002 §6; EX-003 §4.1 (three schemes, one occurrence) |
| CR-3 | Compiler arrangement (placement, chapter headings, repetition, adjacency) as a distinct attributable act (P-2, DEC-012) | EX-002 §4.1 (divorce-chapter placement); EX-003 §4.1 (virtues placement) |
| CR-4 | Digital-publisher provenance: platform, stated edition, translation/heading/numbering/annotation layers kept distinct from the underlying work (P-3, DEC-012) | EX-002 §4.1 ("Sahih (Darussalam)" line); EX-003 §4.1 (publisher stamp vs compiler comment) |
| CR-5 | Assessment records typed by **scope** (link / chain / route-set / occurrence / work) **and methodology** (chain-critical / aggregate-by-witnesses / compiler comment / publisher annotation / collection inclusion) | EX-001 §7 (Abū Mūsā lesson); EX-002 §4.2/§7; EX-003 §4.2 (five kinds on one page) |
| CR-6 | Reception/deployment records: attributed interpretations attached to occurrences, tradition-tagged, never merged into occurrence text | EX-003 §§4.3–4.4 (both traditions' readings of the same occurrences) |
| CR-7 | Claim-level provenance chain: every stored claim traceable to source layer, agent, and basis (RM-001 R2) | RM-001 v0.3 §5; all three exercises' evidence tables |
| CR-8 | Escalation as a first-class record state ("requires qualified human review"), carrying expertise needed, never silently resolved | ISKI-VERIF-001 §2; escalation registers EX-001/002/003 |
| CR-9 | Typed relationships between records (variant-of, witness-for, supports, contradicts, placed-under) expressing disagreement without resolution by the system | EX-002 §4.3 (witness relations); EX-003 §4.3 (difference-points as data) |
| CR-10 | Tradition axis and domain axis (RM-002 v1.0) as record-level attributes, independent of category/source classification | RM-002 v1.0 §§5–9; EX-003 §6 |

## 5. Research questions

1. Which of CR-1…CR-10 survive scrutiny as *requirements* (testable, necessary), which belong in schema design instead, and which need reformulation?
2. What additional requirement areas do the exercises imply that CR-1…CR-10 miss? (Candidate hunting ground: RM-001-Q02, RM-001-Q04, SQ-01 smallest-capability constraints.)
3. How should requirement conflicts be recorded (e.g. CR-5's lossless assessment records vs any future need for simple display grades)?
4. What is the smallest requirement set that demonstrates genuine value (SQ-01) without foreclosing later schema options?

## 6. Method

Desk research against the adopted framework (RM-001 v0.3, RM-002 v1.0), the three exercise documents as evidence base, and the Research Register's open questions. Agent-authored, adversarially reviewed, per ISKI-VERIF-001 discipline. No external data collection, no tooling trials: technology *evaluation* is a separate, later, owner-authorised activity and is not smuggled into this deliverable.

## 7. Deliverable

`ISKI_RM-003_MACHINE_READABLE_KNOWLEDGE_REQUIREMENTS_v0.1.md` — a numbered requirements document: each requirement with statement, rationale, test, evidence trace, and open-conflict notes; plus a closing section listing requirements questions the document deliberately leaves to schema design.

## 8. Dependencies

- RM-001 v0.3 (framework); RM-002 v1.0 (adopted DEC-014; domain/tradition axes); ISKI-VERIF-EX-001/002/003 (evidence); Research Map Phase A ordering.
- RM-005 v1.0 (adopted DEC-015) is *not* a dependency: RM-003 is Track 2 representation work and must not be shaped by the UIRT hypothesis.

## 9. Evidence required

Every numbered requirement must trace to at least one of: an RM-001 v0.3 provision, an RM-002 v1.0 provision, or a specific exercise finding (document + section). Requirements resting on intuition alone must be marked as such or dropped.

## 10. Review requirements

Agent adversarial pass (separate role) before delivery. Qualified human review flagged as outstanding on items escalated from the exercises (E‑1…E‑4 registers) if RM-003 touches them — it should cite, not settle, them.

## 11. Completion criteria

- [ ] Owner has approved this scope (or amended it).
- [ ] Requirements document delivered with full evidence traces.
- [ ] Adversarial pass completed and recorded.
- [ ] New open questions entered in the Research Register; none silently closed.

## 12. What this authorises

Nothing beyond drafting this scope until the owner approves it. Scope approval (when given) authorises the *research and writing* of the requirements document only — not schema design, not technology selection, not any implementation.

## 13. Risks

- **Premature formalisation:** freezing requirement wording before ordinary cases (non-ḥadīth sources) are exercised. Mitigation: mark ḥadīth-derived requirements' provenance; keep tests concrete.
- **Requirement-list accretion:** CR list grows without pruning. Mitigation: RQ1 forces a survive/reformulate/drop verdict per candidate.
- **Collapsing requirements into schema:** the commonest failure mode. Mitigation: §3 boundary + §7 closing section naming what is deliberately left open.

---

**END OF RM-003 SCOPE**
