# Schema Stage Scope — Phase B Completion (Machine Knowledge Model)

**Document ID:** SCHEMA-SCOPE
**Version:** 1.0
**Status:** Approved scope (owner DEC-031, 2026-12-28) — authorises drafting the schema specification only; this is **not** a schema and authorises no implementation
**Parent documents:** ISKI Research Map v0.1 §8 (Phase B); RM-003 v0.2 (REQ-01…11, N-1, §14 deferred items); RM-002 v1.0 (CB-01…07 contested boundaries); RM-006 v1.0 (I-1…I‑6); RM-007 v1.0 (TR-01…26); EX-001…004 (acceptance fixtures); Charter §15 (implementation discipline)
**Sequencing:** owner instruction 2026‑12‑28 — **Phase B completes before Phase C–E substantive work**
**Prepared:** 2026‑12‑28

---

## 1. Purpose

Research Map Phase B (*establish the machine knowledge model*) is requirement‑complete (RM‑003) but design‑incomplete: RM‑003 explicitly deferred schema decisions ("Left to schema/UX stage"). This scope authorises — once approved — the **schema specification**: a precise, implementable‑later data‑model specification derived traceably from RM‑003's requirements, tested against the four verification exercises as acceptance fixtures. A specification is a design document: **no code, no corpus, no tooling is built under this scope.**

## 2. Why now

All upstream frameworks are adopted (RM‑001…RM‑008; DEC‑028, Phase A complete). The schema stage is the last research‑stage item of Phase B and the owner's directed next priority. RM‑007 gates G‑3/G‑4 and any technology evaluation (Phase E) presuppose a schema to evaluate against.

## 3. Scope

**In scope:**

- Entity/field/constraint specification satisfying REQ‑01…11 + N‑1, each element traced to its requirement; gaps where REQs underdetermine design collected as an explicit **owner decision list** (agent proposes options, never silently invents requirements).
- **Fixture acceptance tests:** EX‑001 (occurrence/version identity), EX‑002 (assessment scoping), EX‑003 (compiler arrangement + cross‑tradition reception), EX‑004 (sub‑word identity, publisher‑layer trap) encoded in the schema — lossless or the schema fails.
- Cross‑sovereign reference encoding (RM‑006 I‑1: reference, never merge; no global keys imposed).
- Display‑layer rules discharging RM‑003 §14 items (escalation visibility, capped‑grade display) as specification constraints.
- Terminology/ontology consolidation note: RM‑002 contested boundaries (CB‑01…07) remain *recorded data*, not schema‑forced categories.

**Out of scope (explicitly):**

- Writing code, selecting software/stack, populating any corpus, embeddings/indexing, interface build.
- New requirements: anything not traceable to RM‑003/RM‑006/RM‑007 parents goes to the decision list, not into the schema.
- Settling contested scholarly boundaries by schema fiat.

## 4. Research questions

1. What minimal entity/field set satisfies REQ‑01…11 + N‑1 with full traceability — and what must be left as explicit owner decisions?
2. Do EX‑001…004 encode losslessly, including sub‑word units (Q5:6), publisher‑layer assessments, and tradition‑tagged reception?
3. Can cross‑sovereign references (I‑1) be encoded without imposing global identity or merging?
4. Do display rules keep escalation/assessment caps visible without making the corpus unusable (RM‑003 §14.4)?

## 5. Method

Desk design against adopted parents; fixtures as pass/fail tests; agent‑authored with adversarial pass per ISKI‑VERIF‑001. No implementation, no external consultation required.

## 6. Deliverable

`ISKI_SCHEMA_SPECIFICATION_v0.1.md` — specification tables (entities, fields, constraints, trace column), fixture encodings appendix (EX‑001…004), owner decision list, adversarial pass.

## 7. Dependencies

RM‑003 v0.2; RM‑002 v1.0; RM‑006 v1.0; RM‑007 v1.0; EX‑001…004; Map §8 Phase B. Downstream (not dependencies): technology evaluation, any implementation proposal.

## 8. Evidence required

Every schema element traces to a parent requirement or appears in the decision list. Fixture encodings must be complete enough to check losslessness mechanically (field‑by‑field correspondence to exercise records).

## 9. Review requirements

Adversarial pass hunting: (a) smuggled requirements, (b) flattening (any N‑1 violation), (c) implementation creep (stack prescription), (d) contested‑boundary closure by fiat, (e) tradition‑category universalisation (REQ‑10).

## 10. Completion criteria

- [ ] Owner has approved this scope (or amended it).
- [ ] Specification delivered with trace column complete.
- [ ] All four fixtures encode losslessly, or failures are reported as findings (not papered over).
- [ ] Decision list delivered; nothing silently invented.
- [ ] Adversarial pass completed and recorded.

## 11. What this authorises

Nothing beyond drafting this scope until the owner approves it. Scope approval (when given) authorises writing the schema **specification** only — no implementation, corpus, or tooling.

## 12. Risks

- **Premature concreteness:** schema hardening before Phase C criticism lands. Mitigation: specification is versioned/revisable under RM‑008 §5; fixtures anchor honesty.
- **Requirement invention:** gaps filled by agent preference. Mitigation: §3 decision‑list discipline + adversarial (a).
- **Over‑engineering:** generality beyond REQ needs. Mitigation: minimality is RQ1's explicit target.

---

**END OF SCHEMA STAGE SCOPE**
