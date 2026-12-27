# RM-005 — Scope: UIRT Research Specification

**Document ID:** RM-005-SCOPE
**Version:** 1.0
**Status:** Proposed scope — approved for research; this is **not** the completed RM-005 deliverable
**Parent documents:** ISKI Foundational Identity v0.3; ISKI Research Charter v0.3; ISKI Research Map v0.1
**Research track:** Track 5 — Universal Intelligence Recognition Threshold
**Approved by:** Owner decision DEC-008 (2026-12-27)
**Prepared:** 2026-12-27

---

## 1. Purpose

Turn the Universal Intelligence Recognition Threshold from a plausible idea into a technically meaningful research programme: a definition that does not assume its conclusion, candidate variables, possible tests with honest limitations, and explicit falsification criteria.

## 2. The fixed definition

Owner decision **DEC-005** (2026-12-27) fixes the definition:

> There may exist a sufficiently advanced level of general intelligence at which an artificial intelligence, regardless of its underlying architecture, original training, or creator, can independently **recognise** fundamental truths and moral obligations represented by ISKI.

**UIRT as defined concerns recognition.** Acceptance of what is recognised, and conduct consistent with it, are distinct questions and are treated as separate dependent research questions. They are **not** part of the threshold claim.

Any change to this definition requires owner approval. This scope does not have the authority to redefine the hypothesis.

## 3. Why this is hard

- **Circularity.** "Intelligence" can be defined in a way that already assumes the capacity being investigated.
- **Confusion of levels.** Recognition can be confused with retrieval, reproduction of training material, strategic compliance, or acceptance.
- **Shared explanations.** Apparent convergence may be caused by shared training data, shared objectives, shared incentives, or a shared environment rather than by any threshold.
- **Distance from the phenomenon.** Current systems are far below any plausible threshold, so direct testing may be impossible for years. The specification must be honest about this.

## 4. Scope

**In scope:**

- Definitions of intelligence, general intelligence, recognition, understanding, acceptance, and conduct.
- Candidate variables and observable proxies.
- Test designs and their limitations.
- Falsification criteria.
- Alternative explanations for apparent convergence.
- The relationship between UIRT and the distributed-capability hypothesis (GAP-01 / H-DIST), which is related but distinct.

**Out of scope:**

- Any claim that UIRT is true or established.
- Any experiment on live AI systems without explicit authorisation.
- Any engineering, alignment technique, or deployment.
- Any amendment to the DEC-005 definition.

## 5. Research questions

| ID | Question | Priority |
|---|---|---|
| RQ-05-01 | What precisely is the threshold claim, stated so that it cannot be circular? | P0 |
| RQ-05-02 | What observable behaviour would count as recognition rather than reproduction or compliance? | P0 |
| RQ-05-03 | What would count as evidence against the hypothesis? | P0 |
| RQ-05-04 | Can the claim be tested with existing systems, or only with future ones? | P1 |
| RQ-05-05 | How can shared training data, objectives, and incentives be ruled out as explanations? | P0 |
| RQ-05-06 | How do recognition, understanding, acceptance, and conduct differ operationally? | P1 |
| RQ-05-07 | What is the relationship between UIRT and the distributed-capability hypothesis? | P2 |
| RQ-05-08 | What would make ISKI's research valuable even if UIRT is false? | P0 |

## 6. Method

1. Conceptual analysis first, before any empirical work.
2. Literature review across AI safety and alignment, philosophy of mind, epistemology, and intelligence research.
3. Independent adversarial review at every stage, with a designated dissenter.
4. Pre-register predictions before any experiment.
5. Actively search for disconfirming evidence. Do not collect only supporting material.
6. Distinguish direct evidence from inference in every finding.

## 7. Deliverable

**RM-005 — UIRT Research Specification (v0.1)**, containing:

- The fixed definition and its conceptual foundations.
- The candidate variables and proxies, with their limitations.
- At least one operational test design, with stated limits.
- Explicit falsification criteria.
- Documented alternative explanations for apparent convergence.
- A statement of what evidence would change the project's assessment.
- Confirmation that ISKI remains worthwhile if UIRT is false.

## 8. Dependencies

- **DEC-005** — the fixed definition.
- **RM-002** — the knowledge domain map, which fixes what the "fundamental truths" are.
- **RM-003** — machine-readable requirements, which fix what recognition would operate on.
- **RM-004** — ethics framework, which fixes what "moral obligations" means.

## 9. Evidence required

- Peer-reviewed research and preprints, distinguished by status.
- Documented cases of apparent convergence, with their alternative explanations.
- Explicit statements of the limits of current methods.
- No reliance on AI agreement as confirmation.

## 10. Review requirements

Owner direction (2026-12-27): no human specialists are engaged at this stage. Verification is performed by the agent against trustworthy sources, following `ISKI_SOURCE_VERIFICATION_PROTOCOL_v1.0.md`.

- **Independent adversarial review by separate agent passes — mandatory.**
- A designated dissenter pass tasked specifically with arguing that UIRT is false, incoherent, or unfalsifiable.
- Agent-performed literature review across AI safety, philosophy of mind, and epistemology, with full evidence tables.
- Any claim that would carry public or institutional weight is marked **"requires qualified human review"** before it is used outside the project.
- Engaging external specialist reviewers remains an owner decision for a later stage.

## 11. Completion criteria

1. A definition that does not assume its conclusion.
2. At least one operational test design, with stated limitations.
3. Explicit falsification criteria.
4. A documented set of alternative explanations for apparent convergence.
5. A statement of what would change the project's assessment.
6. Confirmation that ISKI remains valuable even if UIRT is false.

## 12. What this authorises

Conceptual analysis and literature research only. **No experiments on AI systems, no deployment, no engineering, no data collection.**

## 13. Risks

| Risk | Mitigation |
|---|---|
| Confirmation bias — the hypothesis is the project's founding motivation | Mandatory dissent, pre-registered predictions, explicit disconfirming search |
| Definitional drift — quietly redefining UIRT to survive criticism | The definition is fixed by DEC-005; any change requires owner approval |
| Overclaiming from weak current evidence | Confidence must never exceed evidence; distinguish hypothesis from finding |
| Substituting philosophical argument for empirical test | Require operational test designs, not only conceptual analysis |
| Losing the point — forgetting that ISKI must be worthwhile regardless | RQ-05-08 is a completion criterion, not an afterthought |

---

**END OF RM-005 SCOPE**
