# Technology Evaluation Scope — Phase E (Desk Research)

**Document ID:** TECHEVAL-SCOPE
**Version:** 1.0
**Status:** Approved scope (owner DEC-034, 2026-12-28) — Phase B complete (DEC-033); authorises desk evaluation only; **sequenced after Phase B completion per owner instruction 2026‑12‑28** ("Finish Phase B first before Phase C to E"). Drafting this scope now; the research itself begins only after Phase B completes and the owner approves this scope.
**Parent documents:** ISKI Research Map v0.1 §8 (Phase E: technology evaluation; controlled pilot proposals); RM-007 v1.0 (TR-01…26 criteria source, §3 GitHub adequacy, gates G-2…G-5); RM-006 v1.0 (I-6 exit); RM-008 v1.0 (independence criteria); Charter §15 (technology follows requirements)
**Prepared:** 2026‑12‑28 (owner‑directed)

---

## 1. Purpose

Research Map Phase E requires *technology evaluation* between requirements (RM‑007, done) and any controlled pilot proposals. This scope defines that desk evaluation: candidate substrate classes assessed against RM‑007's TR‑01…26 — criteria first, products second (Charter §15: technology choices must follow requirements rather than determine them).

## 2. Sequencing (binding note)

Per owner instruction 2026‑12‑28, Phase B (schema stage) completes **before** Phase C–E substantive work. This scope is therefore drafted now but **executed only after** (a) Phase B completion and (b) owner approval of this scope. Drafting ≠ researching.

## 3. Scope

**In scope (when executed):**

- Evaluation criteria matrix derived from TR‑01…26 + RM‑008 independence criteria (vendor independence, exit, preservation plurality).
- Desk assessment of substrate *classes* — git‑forge hosting (including the current GitHub operation, assessed in RM‑007 §3), independent preservation services/archives (e.g. Software Heritage pattern, OAIS‑conformant repositories), open format standards — against the criteria. Classes, not brand endorsements.
- Gap analysis: where no current class satisfies a TR, state so plainly (feeds later pilot/original‑build decisions).
- Preservation‑plurality options (RM‑007 TR‑22/G‑4) at desk level.

**Out of scope (explicitly):**

- Trials, pilots, prototypes, account creation, procurement (Phase E pilots are a later, separately authorised step).
- Any implementation; any recommendation dressed as a decision (recommendations are proposals to the owner).
- Research execution before Phase B completion (§2).

## 4. Research questions

1. Which substrate classes satisfy the TR matrix, partially, or not at all — criterion by criterion?
2. What does the current GitHub‑only operation (DEC‑017) permanently keep vs need supplementing (extends RM‑007 §3)?
3. What preservation‑plurality arrangements satisfy TR‑22 at desk‑assessable cost/complexity?
4. Which gaps, if any, imply future custom build — stated as findings for the owner, not designs?

## 5. Method

Lawful desk research (web) under scope approval; every platform claim sourced and basis‑labelled (RM‑007 §8 discipline). No installations, trials, or accounts.

## 6. Deliverable

`ISKI_TECHNOLOGY_EVALUATION_v0.1.md` — criteria matrix, class‑by‑class assessment, gap findings, pilot‑proposal *candidates* (for separate authorisation; none authorised here).

## 7. Dependencies

RM‑007 v1.0 (criteria); Phase B schema specification (sequencing §2 — evaluated *against* a schema‑stage design); RM‑008 v1.0 independence criteria; G‑2 evidence (TASK‑040).

## 8. Evidence required

Every assessment traces to TR IDs; vendor claims never adopted unexamined (REQ‑04 discipline). Unsourced capability claims are defects.

## 9. Review requirements

Adversarial pass hunting: (a) vendor capture (incumbent presumed winner), (b) criteria drift (evaluating against wishes instead of TRs), (c) trial creep (desk research sliding into pilots), (d) sequencing violation (executing before Phase B).

## 10. Completion criteria

- [ ] Owner has approved this scope (or amended it) **and** Phase B is complete.
- [ ] Criteria matrix + class assessments delivered with sources.
- [ ] Gaps stated plainly; no pilot authorised or implied.
- [ ] Adversarial pass completed and recorded.

## 11. What this authorises

Nothing until owner approval **and** Phase B completion. Then: desk research and writing only — no trials, procurement, accounts, or implementation.

## 12. Risks

- **Incumbent capture:** GitHub‑only becomes unquestioned default. Mitigation: §4 RQ2 + adversarial (a).
- **Sequencing pressure:** evaluating technology before schema exists inverts Charter §15. Mitigation: §2 binding note.
- **Marketing‑grade evidence:** vendor pages treated as facts. Mitigation: §8 sourcing discipline.

---

**END OF TECHNOLOGY EVALUATION SCOPE**
