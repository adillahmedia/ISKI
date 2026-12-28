# Technology Evaluation — Phase E (Desk Research)

**Document ID:** TECHEVAL
**Version:** 0.1
**Status:** Proposed research deliverable — **not yet ratified**; agent analysis under ISKI-VERIF-001. **Desk evaluation of substrate classes only — no trials, pilots, procurement, accounts, or product selection is authorised by this document.**
**Parent documents:** ISKI Research Map v0.1 §8 (Phase E); RM-007 v1.0 (TR-01…26, §3 adequacy, gates G-2…G-5); Schema Specification v1.0 (adopted DEC-033); RM-008 v1.0 (independence criteria); RM-006 v1.0 (I-6); ISKI_GATE_G2_EXPORT_REBUILD_EXERCISE_v1.0.md (TASK-040); ISKI_TECHNOLOGY_EVALUATION_SCOPE_v1.0.md (approved DEC-034)
**Prepared:** 2026-12-28 (owner-directed; Phase B complete DEC-033)

---

## 1. Mandate and bounds

This evaluation assesses **substrate classes** (patterns any implementation could follow) against RM‑007's requirements — criteria first, products second (Charter §15). It selects nothing, tries nothing, and buys nothing. Vendor‑specific claims rest only on sources retrieved for RM‑007/DEC‑032 (listed §8); where evidence is class‑level logic rather than measurement, it is labelled agent analysis.

## 2. Criteria (from RM‑007, clustered)

| Cluster | TRs | Essence |
|---|---|---|
| Identity & provenance | TR‑01…08 | Non‑merge, scheme‑bound locators, layered representations, tamper‑evident attributable history |
| Assessments & uncertainty | TR‑09…11, TR‑18/19 | Typed verdicts, reception records, machine‑detectable escalation; no recognition=acceptance conflation |
| Machine access & interop | TR‑12…17 | Typed cross‑references, travelling provenance, persistent IDs over open protocols, machine‑parseable records |
| Preservation & exit | TR‑20…23 | Full history, demonstrated export, plural copies, migration paths |
| Integrity & availability | TR‑24…26 | Verified‑or‑flagged ingestion, vendor/person independence, openly justified access rules |

## 3. Candidate patterns

- **A — Forge‑agnostic distributed git.** Corpus lives in git repositories (current: GitHub per DEC‑017); clones, bundles, and owner‑controlled mirrors provide exit and plurality. G‑2 demonstrated single‑file bundle reconstruction offline (303 KB, byte‑identical).
- **B — Self‑hosted forge.** Project operates its own forge instance. Maximum control; project bears operations, security patching, and availability alone.
- **C — Independent preservation layer.** OAIS‑style archiving alongside the working corpus: Software Heritage archiving of public git history with persistent SWIDs (retrieved RM‑007), plus fixity/audit practice (OAIS Preservation Planning).
- **D — Publication derivatives.** Generated static/PDF presentations produced *from* the corpus (discovery/access layer; e.g. print‑ready mushaf PDFs rendered from KFGQPC masters noted in DEC‑032). Derivatives only — never the record of truth.

Reference‑data note (DEC‑032): Qurʾānic texts are sourced content (KFGQPC via quran.ws/Wahy/pdf.quran.ws), independent of substrate choice.

## 4. Assessment by cluster

| Cluster | A: distributed git | B: self‑hosted forge | C: preservation layer | D: derivatives |
|---|---|---|---|---|
| Identity & provenance | **Strong** — hash‑chained history; signing supported (GPG/SSH/S‑MIME per GitHub Docs); practice undecided (G‑3) | Strong (same git substrate) | Partial — fixity/SWID persistence | Gap — presentation only |
| Assessments & uncertainty | Partial — schema‑conformant records not yet implemented by anyone; substrate can carry them | Partial (same) | Gap | Partial — can *display* caps/escalations if generated from typed records |
| Machine access & interop | Partial — clone/bundle APIs are open; TR‑16/17 need schema‑stage exports (D‑1 open) | Partial (same) | Partial — SWIDs persistent; no query layer assumed | Strong for human discovery; weak machine semantics |
| Preservation & exit | **Strong if mirrors kept** — G‑2 demonstrated; TR‑22 plurality needs G‑4 decision | Partial — single operator = single point unless mirrored | **Strong** — purpose‑built (SWH full‑history archiving) | Gap — derivatives reproducible, not preservation |
| Integrity & availability | Partial — vendor dependence mitigated by exit, not eliminated (RM‑007 R‑4) | Partial — control strong, capacity weak | Strong for integrity evidence | Partial — availability broad, integrity inherited |

## 5. Findings

1. **No single pattern satisfies the TR matrix.** A + C together cover preservation/exit/integrity best; D is an access supplement; B alone trades vendor risk for operator risk.
2. **TR‑17 (machine‑parseable records) is unmet by every pattern today** — the gap is the not‑yet‑implemented schema, not technology. No procurement fixes it; only the (separately authorised) implementation stage can.
3. **TR‑22 plurality is achievable near‑term without new systems:** bundle exports (demonstrated), Software Heritage archiving, and owner‑controlled copies — the substance of gate G‑4, awaiting owner decision on hosts/control.
4. **TR‑08 signing is substrate‑ready, practice‑pending** (gate G‑3): procedural adoption, not procurement.
5. **Vendor independence:** Pattern A satisfies it *conditionally* — mirrors/bundles must actually be maintained (G‑2 evidence is one‑off; cadence is a G‑4 decision). Pattern B maximises control but presumes operations capacity RM‑008 must first constitute.

## 6. Pilot‑proposal candidates (for later, separate authorisation — none authorised here)

- **P‑1 Preservation plurality routine:** scheduled bundle exports + SWH save requests + one owner‑controlled mirror. (Informs G‑4.)
- **P‑2 Signing practice adoption:** signing keys + verification checks on project commits. (Gate G‑3 itself.)
- **P‑3 Static derivative:** generated public reading view from current documents. (Discovery only; schema exports still future.)

## 7. Adversarial pass

1. **Incumbent capture:** Pattern A starts from today's GitHub operation — assessed forge‑agnostically (any git host/mirror qualifies; exit demonstrated). Residual risk accepted: convenience may entrench the incumbent; G‑4 plurality is the countermeasure.
2. **Product creep:** classes, not brands, were scored; the two named services (Software Heritage, KFGQPC access points) appear as *sourced instances* of classes C/reference‑data, not endorsements.
3. **Evidence limits:** capability claims trace to RM‑007 retrievals (GitHub Docs, Software Heritage FAQ, OAIS/FAIR/PROV standards, RFC 9162); performance/cost claims are deliberately absent — procurement‑grade costing is a later stage.
4. **Sequencing:** Phase B adoption (DEC‑033) satisfies this scope's gate; D‑1 (key syntax) remains open and caps TR‑16/17 scores honestly.

## 8. Sources

RM‑007 §9 source list (FAIR; Carlini et al.; Zhang et al.; W3C PROV‑O; ISO 14721 OAIS; RFC 9162; GitHub Docs commit‑signature verification; Software Heritage FAQ) plus DEC‑032 survey (quran.ws; Wahy; pdf.quran.ws; Tanzil). Internal evidence: G‑2 exercise (TASK‑040).

## 9. Deliberately open

Exact products, pricing, security audits (procurement stage) · D‑1 key syntax · D‑4 digest choice · operations capacity for Pattern B (RM‑008 constitution question) · pilot authorisations P‑1…P‑3.

## 10. Next steps

1. Owner review (adopt / amend / return).
2. Inform gates G‑3/G‑4 decisions; P‑1…P‑3 each need separate authorisation if pursued.
3. Implementation remains gated (RM‑007 §5) and separately authorised.

—

**END OF TECHNOLOGY EVALUATION**
