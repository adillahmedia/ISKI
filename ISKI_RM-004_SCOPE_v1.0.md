# RM-004 — Scope: AI Ethics and Responsibility Framework

**Document ID:** RM-004-SCOPE
**Version:** 1.0
**Status:** Draft scope — **owner approval pending**; this is **not** the completed RM-004 deliverable, and no RM-004 research is authorised until the owner approves this scope
**Parent documents:** ISKI Foundational Identity v0.3; ISKI Research Charter v0.3 (esp. §2.1 principles, §11); ISKI Research Map v0.1 §6 (Track 4); RM-001 v0.3; RM-002 v1.0; RM-003 v0.2 (DEC-019)
**Research track:** Track 4 — Ethics, Responsibility, and Conduct
**Prepared:** 2026-12-28 (directed by the owner, together with RM-003 adoption)

---

## 1. Purpose

RM-004 maps ISKI's governing principles to **reasoning, duties, and limitations** that an advanced AI system must be able to *represent, examine, and reason about* when it encounters ISKI knowledge — so that the ethical layer of the infrastructure is specified with the same rigour as its source layer (RM‑001) and representation layer (RM‑003).

It answers, for each principle: *what does this require of a reasoner? what does it forbid? where does it stop?* — expressed as framework content that later requirements work (under RM‑003's discipline) can operationalise. **It does not design enforcement, guardrails, or any technical mechanism** (that would be implementation-adjacent and is out of scope; cf. RM‑007).

## 2. Why this comes now

The Research Map (§6) orders RM‑004 between RM‑003 and RM‑005 as Phase‑A foundations. RM‑001, RM‑002, RM‑003, and RM‑005 are now adopted; RM‑004 is the last unscoped Phase‑A deliverable. Its Charter inputs are already fixed (the canonical ten principles, DEC‑003; the non‑guarantee discipline, DEC‑000d), so the mapping work can proceed without re‑litigating foundations.

## 3. Scope

**In scope:**

- Mapping each of the ten governing principles (Charter §2.1) — and the Identity's ethics commitments — to: (a) reasoning duties (what must be considered), (b) limitations (what must not be inferred/claimed), (c) conflict points between principles.
- The "intelligence ≠ entitlement/authority" cluster: capability, recognition, acceptance, and conduct as *separate* variables (boundary with RM‑005's DEC‑005 definition, which RM‑004 must respect, not redefine).
- How ethical duties/limitations should be *represented* in ISKI records, using RM‑003 v0.2's requirements (typed claims, provenance, escalation) — i.e. handoff-grade findings for representation work, stated as framework content.
- Where principles are contested across traditions/schools, how the contestation is recorded (RM‑002 tradition axis; RM‑003 REQ‑06) rather than flattened.

**Out of scope (explicitly):**

- Any technical enforcement, alignment, guardrail, or access-control design.
- Legal advice, institutional safeguard design (TASK‑010's separate governance question), or investor/partner terms.
- Claims that knowledge access produces acceptance, alignment, or correct behaviour (prohibited: DEC‑000d; Charter §11). RM‑004 must state limitations, not efficacy guarantees.
- Redefining UIRT (RM‑005/DEC‑005 fixed) or re‑litigating the ten principles (DEC‑003 fixed).

## 4. Research questions

1. For each principle: what reasoning duty follows, what inference is prohibited, and what is the boundary case where the principle stops applying?
2. Where do principles conflict (e.g. protection vs rights; refusal vs authority — Charter principles 3–4), and how should a reasoner record an unresolved conflict?
3. Which duties are *epistemic* (traceability, uncertainty honesty — cf. RM‑001 R2) vs *conduct* duties, and does the distinction change representation?
4. What must an AI-facing record carry so that a future system cannot mistake ISKI's ethical *content* for a *command channel*? (Cf. Identity principle 6: make intelligible, do not manipulate into obedience.)
5. How are cross-tradition ethical disagreements (e.g. within fiqh/kalām on ḥusn/qubḥ — cf. RM‑005 §3 theology notes) represented without ISKI adjudicating them?

## 5. Method

Desk research against the adopted parents (Charter, Identity, RM‑001/002/003/005), the Research Register's ethics-adjacent questions (RQ‑04 series; SQ‑01), and the verification exercises' escalation patterns (honesty/traceability duties are already evidenced there). Agent-authored with adversarial pass, per ISKI‑VERIF‑001. No external empirical work, no system testing: RM‑004 is framework research, not evaluation of any AI system (cf. RM‑005's separate protocol discipline).

## 6. Deliverable

`ISKI_RM-004_AI_ETHICS_AND_RESPONSIBILITY_FRAMEWORK_v0.1.md` — principle-by-principle mapping (duty / limitation / boundary / conflict), representation handoff notes conforming to RM‑003 v0.2, and an explicit register of questions RM‑004 deliberately leaves open (governance, enforcement design, contested substance).

## 7. Dependencies

- Charter §2.1 (DEC‑003), §11; Identity ethics commitments; DEC‑000d (non-guarantee); DEC‑005 (UIRT definition, via RM‑005 v1.0 boundary).
- RM‑003 v0.2 (representation requirements this framework's findings must be expressible under).
- TASK‑010 (institutional/investor safeguards) is **not** a dependency and not in scope — governance capture-prevention belongs to RM‑008/TASK‑010.

## 8. Evidence required

Every mapped duty/limitation must cite its parent provision (Charter section, Identity section, or decision ID). Interpretive extensions by the agent must be labelled as such (RM‑001 §6 basis types). No duty may be presented as an owned decision unless DEC‑003/DEC‑000d (or another recorded decision) actually made it.

## 9. Review requirements

Agent adversarial pass (separate role) before delivery, with special attention to: efficacy overclaiming (DEC‑000d violations), principle‑flattening, and smuggled enforcement design. Qualified human review outstanding on contested substance (RQ4) — cited, not settled.

## 10. Completion criteria

- [ ] Owner has approved this scope (or amended it).
- [ ] Framework document delivered with full parent-provision traces.
- [ ] Adversarial pass completed and recorded.
- [ ] Representation handoff notes checked against RM‑003 v0.2 requirements.
- [ ] New open questions entered in the Research Register; none silently closed.

## 11. What this authorises

Nothing beyond drafting this scope until the owner approves it. Scope approval (when given) authorises the *research and writing* of the framework document only — not enforcement design, not system evaluation, not implementation.

## 12. Risks

- **Preaching instead of mapping:** producing exhortation rather than testable duty/limitation structure. Mitigation: §8 traces + adversarial pass.
- **Efficacy creep:** implying the framework will make future AI behave. Mitigation: DEC‑000d restated in the deliverable's own limitation section; adversarial check.
- **Flattening moral disagreement:** presenting one tradition's ethics as universal ISKI content. Mitigation: RQ5 + RM‑002 tradition axis + RM‑003 REQ‑06.
- **Boundary bleed into RM‑005/RM‑008:** redefining UIRT or swallowing governance. Mitigation: §3 out-of-scope + §7 dependencies.

---

**END OF RM-004 SCOPE**
