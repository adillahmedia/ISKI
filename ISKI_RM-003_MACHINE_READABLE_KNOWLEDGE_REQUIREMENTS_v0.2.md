# RM-003 — Machine-Readable Knowledge Requirements

**Document ID:** RM-003
**Version:** 0.2
**Status:** Adopted working specification — owner decision **DEC-019** (2026-12-28), incorporating amendments EX004-P1/P2 (Verification Exercise 004). **Requirements only — this document designs no schema and selects no technology.** Parent core documents remain proposed, not ratified.
**Parent documents:** ISKI Foundational Identity v0.3; ISKI Research Charter v0.3; ISKI Research Map v0.1 (Track 2); RM-001 v0.3; RM-002 v1.0; RM-003 Scope v1.0 (approved DEC-018)
**Research track:** Track 2 — Knowledge Representation
**Prepared:** 2026-12-28; v0.1 drafted, adopted as v0.2 the same day (DEC-019)

---

## 1. Purpose and boundary

This document states what any future ISKI knowledge record **must be able to express**, as numbered, testable requirements. It is the bridge between RM-001's conceptual framework (v0.3) / RM-002's domain map (adopted v1.0) and any future schema work. Three boundaries govern everything here:

1. **Requirements ≠ schema.** No field names, types, tables, or serialisations are decided here. Where wording below sounds structural ("a record must carry…"), it states a *capability requirement*, satisfiable by many designs.
2. **Requirements ≠ implementation.** Nothing here authorises building, ingesting, embedding, indexing, or merging anything (DEC-017 status quo; Charter §15).
3. **Requirements ≠ adjudication.** Every requirement below was derived from *recorded disagreements* (ISKI-VERIF-EX-001/002/003). The requirements preserve those disagreements losslessly; they endorse no grading, doctrine, or reading.

Each requirement carries: **Statement**, **Rationale**, **Test** (a concrete check a reviewer can perform, using exercise cases as fixtures), **Evidence trace**, and **Open conflicts**.

## 2. Fitness of the candidate list (Scope RQ1 verdicts)

| Candidate | Verdict |
|---|---|
| CR-1 non-merging identity | **Adopted** as REQ-01, strengthened with an explicit merge-prohibition test |
| CR-2 locator + scheme (P-1) | **Adopted** as REQ-02 (DEC-012 already in RM-001 v0.3 §12) |
| CR-3 compiler arrangement (P-2) | **Adopted** as REQ-03 |
| CR-4 digital-publisher provenance (P-3) | **Adopted** as REQ-04, extended with representation *lineage* (REQ-11) |
| CR-5 assessment typing | **Adopted** as REQ-05, split into scope × methodology axes; a derived-display rule added (§5 conflict) |
| CR-6 reception records | **Adopted** as REQ-06; boundary vs Interpretation clarified (§6) |
| CR-7 claim provenance | **Adopted** as REQ-07 |
| CR-8 escalation state | **Adopted** as REQ-08, extended: escalation must name the expertise required |
| CR-9 typed relationships | **Adopted** as REQ-09 |
| CR-10 axis attributes | **Adopted** as REQ-10 (domain, tradition) |
| *(new)* CR-11 representation lineage | **Added** as REQ-11 from RM-001 Work/Edition/Digital-representation distinctions, exercised in all three exercises |
| *(new)* negative requirements | **Added** as §12 (expressness prohibitions are requirements too, and the cheapest to test) |

## 3. REQ-01 — Non-merging identity for occurrences and versions

**Statement.** The model must distinguish Work, Edition/Manifestation, Digital representation, Passage, Report occurrence, Transmission route, and Textual version as separately identifiable records, and must be capable of holding two occurrences or versions side by side **without merging them**, even when wording, narrators, or subject matter overlap. Similarity must never by itself create identity. Version identity must be keyable **below the word level** (e.g. vowel/iʿrāb-only differences under an identical consonantal skeleton) and at **transmission-unit level** (e.g. qirāʾa → riwaya → ṭarīq), not only at whole-wording level *(EX004-P1, from EX-004 §4.1: the ʿĀṣim Ḥafṣ/Abū Bakr split)*.

**Rationale.** Every exercise produced a near-merge that a naive model would have committed: Bukhari 1 vs 54 (EX-001); Ibn Majah 2044 interleaved between 2043/2045 (EX-002); two matn families under one popular name "Thaqalayn" (EX-003).

**Test.** Import fixtures: (a) Bukhari 1 and Bukhari 54 must remain two occurrence records with different matns (*bi'l-niyyāt/innamā* absent vs present) and different chains; (b) Ibn Majah 2044 must not absorb or be absorbed by 2043/2045 despite adjacency and a shared closing clause; (c) the ʿitra and sunnah wordings must coexist as distinct versions. A model that auto-deduplicates any pair fails.

**Evidence trace.** RM-001 v0.3 §12 (DEC-001 R1/R3); EX-001 §§4–6; EX-002 §4.3; EX-003 §4.4.

**Open conflicts.** None known. Storage cost is accepted as the price of correctness.

## 4. REQ-02 — Locator with scheme (P-1)

**Statement.** Every occurrence/passage reference must store the locator value **together with its scheme** (e.g. in-book book/hadith numbering, continuous collection numbering, legacy USC-MSA numbering, edition page). Multiple scheme-relative locators for one passage must be co-recordable. No scheme may be silently treated as canonical.

**Test.** Muslim 2408a must simultaneously carry: continuous 2408a; in-book Book 44 H.55; USC-MSA Book 31 H.5920 — each tagged. A record storing bare "2408" or "5920" without scheme fails.

**Evidence trace.** RM-001 v0.3 §12 (DEC-012, P-1); EX-002 §6; EX-003 §4.1.

**Open conflicts.** Scheme registries must be governed somewhere; left to schema design (§13).

## 5. REQ-03 — Compiler arrangement as an attributable act (P-2)

**Statement.** The model must record a compiler's arrangement — placement in a work, chapter headings, repetition across places, adjacency to neighbouring reports — as a distinct record type attributable to the compiler as agent, separate from occurrence text and from later commentary.

**Test.** (a) Ibn Majah's placement of the general-pardon matns in the divorce-of-the-compelled chapter must be recordable without becoming part of any matn and without ISKI deriving a ruling from it. (b) Muslim's placement of the Khumm sermon under "Virtues of ʿAlī" must coexist with Tirmidhī's "People of the House" chapter placement of different wordings.

**Evidence trace.** RM-001 v0.3 §12 (DEC-012, P-2); EX-002 §§4.1, 6; EX-003 §4.1.

**Open conflicts.** Inference from placement to meaning must itself be recorded as Interpretation (REQ-06/07), never auto-derived — see §12.

## 6. REQ-04 — Digital representation provenance (P-3)

**Statement.** Where a source is consulted through a digital representation, the record must identify the presenting platform/publisher, the edition that representation states itself to reproduce (where given), and its editorial layers — translation, rendered headings, numbering, grade/annotation lines — each distinguishable from the underlying work and edition. A publisher annotation must never be storable as a statement of the underlying collection or compiler.

**Test.** Sunnah.com's "Grade: Sahih (Darussalam)" on Tirmidhī 3786/3788 must be storable *only* as a publisher-layer assessment (REQ-05 methodology = publisher annotation), physically incapable of being read as al-Tirmidhī's verdict — especially where the same page reproduces al-Tirmidhī's own "ḥasan gharīb."

**Evidence trace.** RM-001 v0.3 §5 (DEC-012, P-3); EX-002 §4.1; EX-003 §4.1.

**Open conflicts.** Many websites do not state their edition base; REQ-04 must tolerate "edition unstated" as an explicit value, not a blank (cf. REQ-08 honesty rules).

## 7. REQ-05 — Assessments typed by scope × methodology

**Statement.** Every authenticity/reliability assessment must be recordable with **both**:
- **Scope:** link, chain, route-set, occurrence, version, or work (RM-001 v0.3 §3), and
- **Methodology:** chain-critical judgement; aggregate-by-witnesses/li-ghayrihi; compiler's own comment; publisher annotation; collection-inclusion (a compiler act, REQ-03, *not* a critic's grade); modern-editor synthesis; or "other (described)."

Assessments must name their assessor (agent) and link to their stated basis where available. The model must not require, and must not silently manufacture, a single flattened grade. A *derived display summary* (e.g. "most-cited view: …") is permitted only if it links back to the underlying typed assessments and displays disagreement counts — it may never *replace* them (Scope RQ3 resolution).

The methodology vocabulary is an **extensible, versioned registry with a governed addition procedure**, not a closed enum. It is seeded with: chain-critical judgement; aggregate-by-witnesses/li-ghayrihi; compiler's own comment; publisher annotation; collection-inclusion; modern-editor synthesis; and **qiraʾāt criteria** (grammar / Uthmanic-rasm conformity / sound chain), in which contested parameters — e.g. whether mass-transmission (tawātur) is required, disputed between Ibn al-Jazari's own position and later usage (EX-004 §4.2) — must be flagged as disputed *within* the method, not resolved by the registry *(EX004-P2)*.

**Test.** The fixture set: (a) al-Būṣīrī faulting Ibn Majah 2043's chain *and* the Dārussalām "Sahih" line on the same occurrence → two records, different scope/methodology, no contradiction error; (b) al-Albānī/al-Arnaʾūṭ "sahih by its witnesses" on Aḥmad's Zayd b. Thābit route, with al-Qāsim b. Ḥassān noted unknown-status → aggregate record coexisting with chain-level weakness notes; (c) Abū Mūsā al-Iṣfahānī's version-scoped rejection (EX-001, incl. its print-verification downgrade) → scope must be able to say "this wording-version," not just "this hadith."

**Evidence trace.** RM-001 v0.3 §§3, 5–6; EX-001 §7–8; EX-002 §4.2; EX-003 §4.2 (five kinds on one page). Open question RM-001-Q02 is *answered operationally* by this requirement at framework level.

**Open conflicts.** Methodology vocabulary will evolve; "other (described)" + free-text basis is the escape hatch, reviewed in adversarial pass §11.

## 8. REQ-06 — Reception/deployment records (tradition-tagged interpretations)

**Statement.** Attributed interpretations — including a tradition's doctrinal deployment of a report — must be recordable as first-class records attached to the occurrences/versions they interpret, tagged with tradition (RM-002 axis), agent, and basis, and must never merge into occurrence text.

**Boundary vs RM-001 "Interpretation":** Interpretation remains the general category; REQ-06 requires that *reception* (how a community/tradition actually deployed the text) be distinguishable within it, because EX-003 showed deployments, not glosses, are what differ across traditions.

**Test.** Both readings of Muslim 2408a (Shīʿī: ʿitra as ḥujja; Sunni: reminder/rights of the household) must attach to occurrence 2408a with opposed content and correct tradition tags, with neither flagged as the record's meaning. A model forcing one "interpretation" field per passage fails.

**Evidence trace.** EX-003 §§4.3, 6; RM-002 v1.0 §9.

**Open conflicts.** Granularity (doctrine-level deployments vs sentence-level glosses) — left to schema design with REQ-06's capability intact either way.

## 9. REQ-07 — Claim-level provenance chains

**Statement.** Every substantive stored claim (including AI-generated analyses) must be traceable to: supporting/challenging sources, edition/representation consulted, exact locator (REQ-02), evidence–claim relationship type (supports / contradicts / qualifies / contextualises / derived-from, per RM-001 R2), uncertainty, and the reasoning/transformation that produced it. An AI-suggested relationship must be typed as such and never presentable as an established scholarly finding.

**Test.** Take any EX-003 Table 2 row (e.g. "chains via ʿAṭiyya faulted"): the record must resolve to Tier, named critics via reproductions, and its Medium confidence cap — a record whose chain dead-ends at "sources say" fails.

**Evidence trace.** RM-001 v0.3 §§6, 9, 11 (DEC-001 R2); all exercise evidence tables.

**Open conflicts.** None structural; depth of chain is a completeness (REQ-08) matter, not a capability gap.

## 10. REQ-08 — Escalation as a first-class state

**Statement.** Records and claims must be able to carry an explicit escalation state — "requires qualified human review" — naming the expertise needed, and the basis (missing print access, contested methodology, doctrinal consequence…). Escalation must be *visible in place*, not buried in prose; an escalated claim must never be silently upgraded by repetition, ageing, or majority agreement among AI agents.

**Test.** EX-003's E-3 (Shīʿī Tier-1 retrieval gap) must be attachable to §4.3's reception records such that any later reader/summary sees the cap before the content. A model where confidence can only be expressed as a note field fails.

**Evidence trace.** ISKI-VERIF-001 §2; escalation registers EX-001 E-1…E-6, EX-002 E-1…E-4, EX-003 E-1…E-4.

**Open conflicts.** Who may *clear* an escalation is a governance question (owner/human specialists), deliberately not answered here.

## 11. REQ-09 — Typed relationships

**Statement.** Relationships between records must be typed and basis-labelled (directly stated / scholarly-established / researcher-inferred / AI-suggested — RM-001 §6), covering at least: variant-of, witness-for, supports, contradicts, placed-under (REQ-03), deployed-as (REQ-06). Distinctness and mutual support must be co-expressible (a report can be distinct *and* a witness for another).

**Test.** (a) Ibn Majah 2044 as witness for 2043 (al-Būṣīrī's usage) while remaining a distinct report (EX-002 §7.4). (b) Muslim 2408b's compiler-adjacency to 2408a as placed-under/same-chapter without textual identity. (c) The Sharīk *khalīfatayn* counter-claim as a contradicts-edge on the version record. Any model forcing binary same/different fails (a).

**Evidence trace.** RM-001 v0.3 §6; EX-002 §7.4; EX-003 §§4.2, 4.4.

**Open conflicts.** Relationship-type vocabulary governance → schema stage.

## 12. REQ-10 — Axis attributes (domain, tradition)

**Statement.** Every knowledge-bearing record must be able to carry RM-002 v1.0's domain axis (D1–D10) and tradition axis as *attributes*, independent of source category (RM-001 A–G) and of each other; multiple values must be co-recordable where a record genuinely spans domains/traditions. No tradition's boundary or content may be the schema's default value.

**Test.** Tirmidhī 3786 (chain via Jaʿfar al-Ṣādiq) must be recordable as: category B (RM-001), domain D2/D3 (RM-002), inside a Sunni collection, cited within Shīʿī reception (REQ-06) — four independent facts, none overwriting another.

**Evidence trace.** RM-002 v1.0 §§5–9 (DEC-014); EX-003 §6.

**Open conflicts.** CB-01…07 contested boundaries remain contested *data* (RM-002), not schema decisions; REQ-10 only requires room for them.

## 13. REQ-11 — Representation lineage

**Statement.** The model must express derivation lineage among Work → Edition → Digital representation (which edition a scan/transcription derives from; which platform re-presents which edition), including "unstated/unknown" as explicit values. Confidence in occurrence identity must be capped by the weakest link in the consulted lineage.

**Test.** "Sunnah.com text of Ibn Majah 2045, edition unstated" must yield occurrence-identity confidence ≤ representation-level (EX-002's standing Medium cap), and must upgrade automatically if/when print triangulation identifies the edition.

**Evidence trace.** RM-001 v0.3 §5 (Work/Edition/Digital representation); all exercises' standing print gap (EX-003 E-2).

## 14. Negative requirements (prohibitions the model must make impossible or loudly visible)

- **N-1.** No single flattened grade field may exist as the assessment of record (REQ-05 display summaries must link through).
- **N-2.** No silent merge: deduplication/identity decisions must be explicit, attributed, reversible records (REQ-01/09).
- **N-3.** No unattributed inference: AI-suggested relationships/claims must remain typed as such (REQ-07/09).
- **N-4.** No publisher annotation masquerading as compiler/critic voice (REQ-04/05).
- **N-5.** No placement-derived doctrine: arrangement (REQ-03) must not auto-generate interpretation records.
- **N-6.** No default tradition/domain: absence of axis values must be explicit "unassigned," never inherited silently (REQ-10).

## 15. Adversarial pass (separate agent role)

1. **REQ-05's methodology list will ossify.** New assessment kinds (computational/isnād-network analyses, AI-assisted takhrij) won't fit the enum. *Partially accepted* — hence "other (described)" + mandatory free-text basis; but the risk stands that "other" becomes a dumping ground. Mitigation carried to schema stage: methodology vocabulary must be versioned and extensible, with periodic review. Recorded as an open conflict, not solved.
2. **REQ-06's reception/interpretation boundary is fuzzy.** Where does a gloss end and a deployment begin? *Accepted as a spectrum* — the requirement demands distinguishability *capability*, and fixtures (EX-003) show the poles; mid-spectrum tagging judgement is governed by REQ-07 basis-labelling. Forcing a binary here would fail EX-003's own evidence.
3. **Requirements may be ḥadīth-overfitted.** All fixtures are hadith reports; Qurʾān, fiqh, kalām records may need different shapes (e.g. qiraʾāt variants were only lightly tested in EX-001). *Accepted* — provenance of every requirement is traced to hadith-heavy evidence (§9 of Scope); RM-003 v0.2 should re-test against non-hadith categories before any schema work. Flagged, not fatal: REQ-01…11 are framed category-neutrally.
4. **REQ-08 escalation could become permanent wallpaper** — everything escalated, nothing usable. *Response:* escalation is scoped (per claim/record, with expertise named), and REQ-05's display rule lets users see the landscape with caps visible. Usability-with-honesty beats false smoothness; but the display layer must be designed so caps inform rather than block. Left to schema/UX stage explicitly.
5. **"Testable" claims are only as good as fixtures.** Tests use exercise cases — the same evidence that generated the requirements (circularity risk). *Accepted in part* — mitigated by fixture diversity (three exercises, three shapes) and by stating tests as model-capability checks, not truth checks. Independent fixtures (new categories) remain future work (§13 next steps).

## 16. Deliberately left to schema design (Scope §7 closing section)

Field/record-type granularity; identifier schemes; locator-scheme registry governance; methodology & relationship vocabularies (versioned/extensible per §15.1); storage, serialisation, query, and display design; multi-value axis cardinality rules; versioning of records themselves. None of these is decided or pre-decided here beyond the capability requirements above.

## 17. Research-question closure (Scope §5)

- **RQ1:** CR-1…CR-10 all survive as requirements (REQ-01…10), CR-3/4/5 refined; CR-11 + negative requirements added. None dropped.
- **RQ2:** Representation lineage (REQ-11) and prohibitions (§14) were the missed areas; qiraʾāt/verse-level identity needs future exercise coverage (EX-001 touched Q1:4 only).
- **RQ3:** Lossless-vs-display conflict resolved by REQ-05's link-through display rule.
- **RQ4:** No candidate proved dispensable; the smallest honest set is REQ-01…11 + N-1…N-6. SQ-01 (smallest valuable capability) remains open at programme level.

## 18. Next steps

1. Owner review of this v0.1 (adopt / amend / return) — adoption is an owner decision, not assumed.
2. Before any schema work: exercise the requirements against non-ḥadīth categories (Qurʾān/qiraʾāt, fiqh, kalām) per §15.3; retrieve Shīʿī Tier-1 texts and print editions when access exists (EX-003 E-2/E-3).
3. RM-004 (AI Ethics and Responsibility Framework, Track 4) scoping follows adoption, per Research Map §6 ordering. *(Correction in v0.2: v0.1 mislabelled RM-004 as terminology/ontology; no such deliverable is defined in the Research Map — any terminology/ontology work would need its own scoping.)*

—

**END OF RM-003**
