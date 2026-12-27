# RM-002 — Scope: Islamic Knowledge Domain Map

**Document ID:** RM-002-SCOPE
**Version:** 1.0
**Status:** Proposed scope — approved for research; this is **not** the completed RM-002 deliverable
**Parent documents:** ISKI Foundational Identity v0.3; ISKI Research Charter v0.3; ISKI Research Map v0.1
**Research track:** Track 1 — Foundational Knowledge and Source Integrity
**Approved by:** Owner decision DEC-008 (2026-12-27)
**Prepared:** 2026-12-27

---

## 1. Purpose

Define the major domains of Islamic knowledge that ISKI must be able to represent, and the relationships between them, so that later representation work has a stable intellectual map to build from.

RM-001 defines what a source is and how its authority is attributed. RM-002 defines the intellectual territory those sources belong to. Neither can substitute for the other.

## 2. Why this comes now

The Research Map places the domain map immediately after the source and authority framework, in Phase A. Everything downstream — machine-readable requirements, ontology and terminology work, worldview and ethics frameworks — depends on a defensible account of what the knowledge domains are.

## 3. Scope

**In scope:**

- The major domains of Islamic knowledge.
- The relationships between domains: dependence, overlap, and contestation.
- Which domains are foundational to ISKI's mission and which are supporting.
- Where domain boundaries are contested, and how to represent that contestation honestly.

**Out of scope:**

- Any database, schema, file format, or technical representation. That is RM-003.
- Any corpus selection, source acquisition, or ingestion.
- Any judgement that one school, position, or interpretation is correct.
- Any new religious ruling or fatwa.
- Any attempt to fix domain boundaries permanently. The map is a working tool, not a dogma.

## 4. Research questions

| ID | Question | Priority |
|---|---|---|
| RQ-02-01 | What are the major domains, and what is the defensible basis for drawing each boundary? | P0 |
| RQ-02-02 | Which domains are foundational to the Islamic worldview as ISKI represents it, and which are supporting? | P0 |
| RQ-02-03 | How do the domains relate — dependence, overlap, and contestation? | P1 |
| RQ-02-04 | Where are boundaries contested, and how should the map represent contestation without taking sides? | P0 |
| RQ-02-05 | How does the domain map relate to RM-001's source categories, without conflating a domain with a source category? | P0 |
| RQ-02-06 | What is the minimum map that is genuinely useful, and what would be over-engineering? | P1 |

## 5. Method

1. Literature review of how Islamic knowledge has been categorised, both classically and in modern scholarship.
2. Compare at least three established categorisation schemes and record where they agree and disagree.
3. For each proposed domain, state the basis for its boundary and its relation to neighbouring domains.
4. Mark every contested boundary explicitly, with the competing positions attributed.
5. Adversarial review: a designated reviewer argues that the map is arbitrary, incomplete, or biased toward a particular tradition.
6. Preserve disagreement rather than resolving it by selection.

## 6. Deliverable

**RM-002 — Islamic Knowledge Domain Map (v0.1)**, containing:

- The domain map itself.
- The stated basis for each domain and boundary.
- The contested boundaries and the positions held on each side.
- The relationship to RM-001's source categories.
- A statement of what the map deliberately leaves open.

## 7. Dependencies

- RM-001 v0.2 (accepted) — source categories and authority distinctions.
- Foundational Identity v0.3 and Research Charter v0.3 — foundational commitments and research rules.
- RM-005 scope — because the worldview domain boundaries depend on how UIRT is framed.

## 8. Evidence required

- Primary and secondary sources for each domain boundary.
- At least three independent categorisation schemes.
- Documented scholarly disagreement about boundaries.
- Explicit acknowledgement of any categorisation that the map rejects, and why.

## 9. Review requirements

Owner direction (2026-12-27): no human specialists are engaged at this stage. Verification is performed by the agent against trustworthy sources, following `ISKI_SOURCE_VERIFICATION_PROTOCOL_v1.0.md`.

- Independent adversarial review by a separate agent pass.
- Agent-performed comparison against primary and recognised scholarly sources, with a full evidence table per boundary.
- Any boundary with high-stakes theological or legal consequence is marked **"requires qualified human review"** and is not treated as settled.
- Engaging specialist reviewers remains an owner decision for a later stage.

## 10. Completion criteria

1. Every domain has a stated basis.
2. Every boundary is either justified or explicitly marked contested.
3. The map distinguishes a knowledge domain from a source category.
4. The map survives adversarial review.
5. No domain is included merely for the appearance of completeness.
6. The map states its own limits.

## 11. What this authorises

Research, analysis, and documentation only. No schema, no data, no ingestion, no implementation.

## 12. Risks

| Risk | Mitigation |
|---|---|
| Boundary disputes become endless and stall the programme | Mark the boundary contested and proceed; perfection is not required for a working map |
| Imposing a modern academic division onto a classical tradition | Give classical categorisations equal footing with modern ones |
| The map quietly becomes a theological statement | Require every normative claim to be attributed, and keep the map descriptive |
| Scope creep into representation design | Keep RM-003 as a separate deliverable with its own scope |

---

**END OF RM-002 SCOPE**
