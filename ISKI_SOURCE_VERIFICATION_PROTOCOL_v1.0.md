# ISKI — Source Verification Protocol

**Document ID:** ISKI-VERIF-001
**Version:** 1.0
**Status:** Adopted working method — owner-directed 2026-12-27
**Parent documents:** RM-001 v0.2; ISKI Research Charter v0.3
**Research track:** Track 1 (applies across all tracks)
**Prepared:** 2026-12-27

---

## 1. Purpose

This protocol establishes how the agent verifies source material and scholarly claims at the current stage, given that no human specialists are engaged. It governs **method**, not **authority**.

## 2. The standing limitation — read this first

Agent verification is **not** qualified human scholarly authentication.

It does not establish hadith grading, resolve a scholarly disagreement, issue a ruling, or settle a theological question. Any authentication-grade or high-stakes religious claim remains **unverified** until a qualified human scholar reviews it, even when the available sources appear clear.

The owner directed on 2026-12-27 that no human specialists are engaged at this stage and that the agent should perform the work by comparison against trustworthy sources. That direction expands what the agent may attempt. It does **not** upgrade the agent's output to scholarly authority. The distinction is recorded here so it cannot quietly disappear.

## 3. What the agent may do

- Compare a claim against multiple independent, trustworthy sources.
- Record exactly what each source says, with edition and locator.
- Distinguish what a source states from what the agent infers.
- Mark uncertainty, disagreement, and absence of evidence.
- Produce a traceable evidence table for every material claim.
- State clearly where evidence is insufficient for a conclusion.

## 4. What the agent must not do

- Declare a hadith authentic, weak, or fabricated.
- Resolve a scholarly or legal disagreement.
- Present an AI inference as a scholarly finding or as a direct source statement.
- Fill a provenance gap by guessing.
- Treat agreement between sources as confirmation when they share an underlying source.
- Describe agent verification as "authentication", "verification by a scholar", or equivalent.

## 5. Source hierarchy (working)

| Tier | Kind | Use |
|---|---|---|
| 1 | Primary sources: Qur'anic text in a named edition and reading; hadith collections in established editions | Basis for claims about what a source says |
| 2 | Recognised scholarly reference works, classical and modern | Basis for claims about scholarly positions |
| 3 | Reputable institutional or academic publications | Basis for historical, scientific, and technical claims |
| 4 | General reference and secondary summaries | Leads only; never the sole basis for a claim |

No tier is automatically trustworthy. Each claim is judged on its own evidence, and its tier must be recorded.

## 6. Independence test

Before treating two sources as independent confirmation, ask: **do they derive from the same underlying source, transmission chain, dataset, or summary?** If yes, they are one source, not two. Record the shared dependency.

## 7. Recording format

Every material verification produces an evidence table with these columns:

| Column | Content |
|---|---|
| Claim | The proposition being examined |
| Source | Author, title, edition, publisher, date |
| Locator | Page, verse, hadith number, chapter |
| What the source states | Verbatim or closely paraphrased, with quotation marks where exact |
| Relationship | Supports / Contradicts / Qualifies / Contextualises / Derived from |
| Agent inference | The agent's reasoning, if any, labelled as inference |
| Competing evidence | Contradicting or qualifying material, and where it comes from |
| Confidence | Low / Medium / High, with the reason |
| Gap | What is still missing |

## 8. Escalation rule

Where a claim is high-stakes — a religious ruling, an authentication claim, a public statement about ISKI, or anything irreversible — the agent must:

1. Mark it **"requires qualified human review"**.
2. Not treat it as settled.
3. Record what kind of expertise is required.

This rule cannot be overridden by confidence in the sources.

## 9. Relationship to RM-001

This protocol applies RM-001's distinctions in practice:

- A source, its authenticity, its authority, its interpretation, and a derived conclusion remain separate.
- Similarity of wording, shared narrators, or common subject matter does not establish that two records are identical.
- Relationship labels describe how evidence relates to a claim; they do not prove the claim.

## 10. Review

This is a working method, not a governance document. Review it when the project engages qualified human specialists, enters a new research stage, or when experience shows it is impractical or incomplete.

---

**END OF SOURCE VERIFICATION PROTOCOL**
