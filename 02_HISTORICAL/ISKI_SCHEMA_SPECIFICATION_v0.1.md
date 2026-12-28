# Schema Specification — Phase B Machine Knowledge Model

**Document ID:** SCHEMA-SPEC
**Version:** 0.1
**Status:** Proposed design specification — **not yet ratified**; agent analysis under ISKI-VERIF-001. **Specification only — no implementation, corpus population, tooling, or technology selection is authorised by this document.**
**Parent documents:** ISKI_RM-003_MACHINE_READABLE_KNOWLEDGE_REQUIREMENTS_v0.2.md (REQ-01…11, N-1…N-6); RM-002 v1.0 (CB-01…07); RM-006 v1.0 (I-1…I-6); RM-007 v1.0 (TR-01…26); EX-001…004 (acceptance fixtures); ISKI_SCHEMA_STAGE_SCOPE_v1.0.md (approved DEC-031); Charter §15
**Prepared:** 2026-12-28

---

## 1. Purpose and reading guide

This specification translates RM‑003's requirements into a **logical schema**: entities, fields, constraints, and controlled vocabularies — without choosing any storage technology, file format, or software. An implementation in any medium that satisfies §5's constraints conforms; one that violates them does not, whatever it is built on.

Conventions: **M** = mandatory field (explicit unknown markers allowed where stated, never silent absence); **O** = optional; keys are *logical* composite tuples (§9 D‑1 leaves syntax open). "Record" = one instance of an entity. Every record carries the §3.0 meta‑pattern.

## 2. Design principles (traceable, not invented)

1. Identity is non‑merging and may be sub‑word (REQ‑01, EX004‑P1).
2. Locators are meaningless without schemes (REQ‑02); arrangement is an act, not a property of texts (REQ‑03).
3. Representations are layered objects with lineages, never transparent windows (REQ‑04, REQ‑11).
4. Verdicts are typed events by assessors under methodologies — never fields on sources (REQ‑05, N‑1, N‑4).
5. Uncertainty is data: escalations and explicit unknowns are first‑class (REQ‑08, N‑6).
6. Contested scholarly boundaries stay contested *data* (RM‑002 CB‑01…07; REQ‑10).

## 3. Entity catalog

### 3.0 Common meta‑pattern (every record)

| Field | M/O | Logical form | Notes |
|---|---|---|---|
| record_key | M | composite tuple, entity‑specific (§4) | Immutable once issued |
| recorded_by | M | Agent ref | Basis‑typed where inferred (N‑3) |
| recorded_context | M | text/date or explicit "unstated" | No silent blanks (REQ‑11) |
| status | M | active / superseded / tombstoned | Tombstones keep discovery metadata (RM‑007 TR‑16) |
| supersedes / superseded_by | O | record refs | Versioning is relational, never destructive |

### 3.1 Entities

| Entity | Purpose | Parents | Key identity (logical tuple) |
|---|---|---|---|
| SourceOccurrence | A specific transmitted occurrence of content in a witness/collection | REQ‑01/02/03 | (locator_scheme, locator_value, witness_ref) |
| TextUnitVariant | A variant realisation of an addressable unit (word/segment) within an occurrence | REQ‑01 (EX004‑P1), REQ‑09 | (occurrence_key, unit_ref, variant_label) |
| CompilerArrangement | The attributable act of arranging occurrences into a collection/order | REQ‑03, N‑5 | (compiler_agent, arrangement_label, scope_ref) |
| EditionWitness | A concrete edition/object consulted | REQ‑04/11 | (custodian_or_publisher, edition_label) or explicit "unstated" |
| DigitalRepresentation | A digital presentation derived from a witness via lineage steps | REQ‑04/11 | (presenter_agent, source_ref, layer_set) |
| Agent | Person, organisation, or software bearing responsibility | REQ‑03/04/05/07 | (agent_label, agent_kind) |
| Claim | An asserted proposition with provenance chain | REQ‑07 | (asserting_agent, proposition_ref) |
| ProvenanceStep | One derivation/attestation step feeding claims or records | REQ‑07/11 | (input_refs, output_ref, activity_label) |
| Assessment | A scoped, methodology‑typed verdict event | REQ‑05, N‑1/N‑4 | (target_ref, assessor_ref, methodology_ref, scope_ref) |
| Methodology | Registry entry defining a verdict method | REQ‑05 (EX004‑P2) | (registry_namespace, methodology_key, version) |
| ReceptionRecord | Tradition‑tagged deployment of a target (gloss vs deployment poles preserved) | REQ‑06 | (target_ref, community_ref) |
| Relationship | Typed edge between records (incl. cross‑sovereign) | REQ‑09, I‑1 | (source_ref, type_key, target_ref, asserting_agent) |
| AxisAssignment | Domain/tradition assignment event; multiple contested values allowed | REQ‑10, N‑6 | (target_ref, axis_kind, value_key, assigner_ref) |
| EscalationRecord | First‑class "needs qualified review" state | REQ‑08 | (target_ref, reason_key, expertise_needed) |

## 4. Field specifications (essentials)

**SourceOccurrence:** locator_scheme M (registry of schemes; scheme *versions* distinguished); locator_value M; witness_ref M (EditionWitness or "unstated"); arrangement_refs O (via Relationship); unit_index O (addressable sub‑units). *Uniqueness holds only within (scheme, scheme‑version, witness).*

**TextUnitVariant:** occurrence_ref M; unit_ref M (e.g. verse‑word address); realisation_label M (e.g. vocalisation/reading name); transmission_refs O (riwāya paths as ProvenanceSteps); rasm_ref O (shared consonantal skeleton reference where applicable — EX‑004 nasb/jarr case).

**CompilerArrangement:** compiler_agent M; arranged_refs M (ordered list is an *event property*, not identity); stated_principle O or explicit "unstated"; basis M. *Constraint:* arrangement never auto‑generates interpretation/reception records (N‑5).

**EditionWitness:** custodian/publisher M; edition_label M or explicit "unstated"; derivation_refs O. **DigitalRepresentation:** presenter_agent M; derived_from_ref M (EditionWitness or prior representation); layer_set M — enumerated additions (transcription choices, annotation layer, translation layer) each as separate layer entries with own agent; platform_locator O; integrity_digest O (algorithm‑tagged; algorithm choice deferred, §9 D‑4); edition_base M or explicit "unstated" (REQ‑11 test: unstated caps identity confidence, §5 C‑7).

**Agent:** label M; kind M (person/organisation/software/collective); tradition_affiliation O via AxisAssignment (never intrinsic single‑valued).

**Claim:** proposition M (text or structured statement ref); asserted_by M; provenance_steps M (may be a single explicit "unknown origin" step — never empty); scope_ref M (what exactly is claimed about which occasion/scope). **ProvenanceStep:** inputs M; activity_label M; agent M; basis_type M (RM‑001 §6 vocabulary); context O.

**Assessment:** target_ref M (**scope‑explicit**: occurrence, variant, route, aggregate, or family — never bare "the hadith"); assessor_agent M; methodology_ref M; verdict_value M (methodology‑local vocabulary, §6); basis_refs M; tradition_of_method O via AxisAssignment. *There is no grade field on any source entity* (N‑1, C‑3).

**Methodology:** label M; defining criteria summary M (free text in specification stage); community/tradition tags O; version M; status M (current/superseded). Registry is versioned and extensible (EX004‑P2); "other (described)" requires mandatory free‑text basis (RM‑003 §15.1 mitigation).

**ReceptionRecord:** target_ref M; community_ref M; deployment_description M; nature_marker O ∈ {deployment, gloss, spectrum‑mid} — spectrum preserved per RM‑003 §15.2, binary never forced; evidence_refs M.

**Relationship:** type_key M (§6 registry); source/target refs M (cross‑sovereign targets use foreign scheme + local mirror‑reference record, I‑1); asserted_by M; basis_type M; scope_ref O. *Derived‑from relationships among occurrence→edition→representation must form an acyclic lineage* (C‑6); supports/contradicts may cycle (scholarly debate is real).

**AxisAssignment:** axis_kind M ∈ {domain, tradition}; value_key M (open registry); assigner M; basis M; explicit "unassigned" is a value, never inheritance (N‑6).

**EscalationRecord:** target_ref M; reason_key M (§6 proposed set); expertise_needed M (named kind, e.g. "qiraʾāt specialist", "isnād critic", "Shīʿī rijāl expertise"); opened_by M; state M ∈ {open, resolved, withdrawn}; resolution_refs O.

## 5. Constraints (conformance core)

- **C‑1 Non‑merge (N‑2):** occurrence/variant identities are immutable; merging is an explicit, attributed, reversible Relationship + decision record — never a key reuse.
- **C‑2 Scheme‑bound uniqueness (REQ‑02):** locator uniqueness asserted only within scheme + version + witness.
- **C‑3 No flattened verdict (N‑1, N‑4):** assessments exist only as §3.1 Assessment records; any display summary is a presentation artefact linking through to typed assessments. Publisher‑annotation methodology can never attach as compiler/critic voice.
- **C‑4 Arrangement ≠ meaning (REQ‑03, N‑5):** CompilerArrangement records placement only; interpretation requires its own Claim/Reception records.
- **C‑5 Complete provenance or explicit unknown (REQ‑07, N‑3):** inferences are basis‑typed (incl. researcher‑inferred, AI‑suggested); empty provenance is a schema violation.
- **C‑6 Lineage acyclicity + confidence cap (REQ‑11):** derivation graphs are acyclic; occurrence‑identity confidence ≤ weakest consulted lineage link; triangulation events upgrade caps automatically via new ProvenanceSteps.
- **C‑7 Explicit unknowns (REQ‑04/10/11, N‑6):** edition, axes, and origin may be "unstated/unassigned" only as explicit values triggering EscalationRecord where material.
- **C‑8 Sovereignty of references (I‑1…I‑5):** foreign records referenced, never merged or overwritten; origin layers immutable, local additions marked; mappings are attributed Relationships (I‑5).
- **C‑9 Reception spectrum preserved (REQ‑06):** deployment/gloss distinguishability is a capability; mid‑spectrum records are legal values, not errors.
- **C‑10 Machine‑detectable uncertainty (REQ‑08):** escalation state is a queryable field‑level property, not prose.

## 6. Vocabularies and registries (initial seeds; all versioned/extensible)

- **Methodology seed classes** (from EX‑003 verdict + EX‑004 P2): chain‑analysis; aggregate‑by‑witnesses; compiler‑comment; publisher‑annotation; collection‑inclusion; qiraʾāt criteria set (transmission soundness, rasm compatibility, grammatical analysis — recorded as *attributed criteria*, exact formulations are scholarly content for Phase C expertise, §9 D‑7); other‑described (free text mandatory).
- **Relationship types (seed):** variant‑of; derived‑from; represented‑by; arranged‑in; assessed‑by; asserted‑by; supports; contradicts; deployed‑as; reception‑of; same‑family‑asserted (explicit claim, never identity); cross‑references (foreign scheme).
- **Escalation reasons (proposed):** identity‑ambiguous; provenance‑missing; assessments‑conflict; edition‑unstated‑material; expertise‑tradition‑missing; representation‑unverified.
- **Axis values:** open (RM‑002 domains/traditions as seed, contested CB values coexistent).

## 7. Fixture acceptance tests (EX‑001…004 encoded)

- **EX‑001 (intention hadith):** Bukhārī 1 and Bukhārī 54 are distinct SourceOccurrences (distinct locators) linked same‑family‑asserted, *not* merged; Muslim 1907a/b likewise distinct; Yaḥyā b. Saʿīd appears as ProvenanceStep node (convergence ≠ multiplicity); Abū Mūsā's dissent is an Assessment scoped to the non‑`innamā` version in narrator‑route scope — representable only because C‑3 forbids report‑level grade fields. **Pass condition:** no record asserts Bukhārī‑1 ≡ Bukhārī‑54; dissent survives losslessly.
- **EX‑002 (compelled/forgetful cluster):** Ibn Mājah 2045, 2043, 2044 are three SourceOccurrences; route‑level weaknesses are ProvenanceSteps (incl. dropped‑link events for 2043); aggregate vs publisher‑grade verdicts are separate Assessments (different methodology_ref/scope); Sunnah.com "edition unstated" ⇒ C‑6 caps identity confidence at representation level pending triangulation. **Pass:** three identities intact; two assessment kinds unmergeable.
- **EX‑003 (thaqalayn):** Muslim 2408a/b occurrences; Tirmidhī 3786/3788 occurrences inside a CompilerArrangement whose compiler‑comment ("ḥasan gharīb") is an Assessment with methodology=compiler‑comment; Sunnah.com/Darussalam grade is Assessment methodology=publisher‑annotation targeting the DigitalRepresentation — C‑3 makes the masquerade (N‑4) unrepresentable; "wa‑sunnatī"/"khalīfatayn" families are TextUnitVariants/Claims with criticisms as further Assessments; Sunni/Shīʿī deployments are ReceptionRecords (tradition‑tagged, nature=deployment); missing Shīʿī Tier‑1 evidence ⇒ EscalationRecord (expertise‑tradition‑missing). **Pass:** every trap the exercise refused stays refused structurally.
- **EX‑004 (Q5:6):** one occurrence, unit‑range on the contested word; nasb and jarr are TextUnitVariants sharing a rasm_ref, each with transmission ProvenanceSteps (ʿĀṣim split Ḥafṣ/Abū Bakr encodable without contradiction); ḍamma variant recorded with attributed/shādhdh status as Assessment; qiraʾāt verdicts are Assessments under qiraʾāt‑criteria methodologies (registry, EX004‑P2); Quran.com's nasb‑only display + translation is a DigitalRepresentation (single‑reading presentation visible as layer choice); Abū Dāwūd 162 (khuffayn) is a distinct occurrence — wipe‑ruling conflation unrepresentable; wash/wipe deployments are ReceptionRecords, unadjudicated. **Pass:** canonical plurality preserved; translation ≠ text; no ruling derived from encoding.

## 8. Traceability (summary)

REQ‑01→SourceOccurrence/TextUnitVariant+C‑1 · REQ‑02→locator fields+C‑2 · REQ‑03→CompilerArrangement+C‑4 · REQ‑04→EditionWitness/DigitalRepresentation+C‑3/C‑7 · REQ‑05→Assessment/Methodology+C‑3 · REQ‑06→ReceptionRecord+C‑9 · REQ‑07→Claim/ProvenanceStep+C‑5 · REQ‑08→EscalationRecord+C‑10 · REQ‑09→Relationship+C‑1/C‑8 · REQ‑10→AxisAssignment+C‑7 · REQ‑11→lineage+C‑6 · N‑1…N‑6→C‑3/C‑1/C‑5/C‑3/C‑4/C‑7 · I‑1…I‑6→C‑8 + §4 cross‑refs · TR‑07/16/19→integrity_digest field, tombstone status, C‑10/EX‑004 pass conditions.

## 9. Owner decision list (agent does not invent)

- **D‑1** Logical‑key *syntax* (internal identifiers) — deferred; tuples defined, syntax open.
- **D‑2** Whether a first‑class Work entity is needed, or work‑family Relationships suffice.
- **D‑3** Date/context precision conventions (incl. traditional dating).
- **D‑4** Integrity‑digest algorithm/format — technology evaluation (Phase E).
- **D‑5** Methodology‑registry seed stewardship & review cadence (RM‑008 roles).
- **D‑6** Relationship/methodology label language(s) for registries.
- **D‑7** Qiraʾāt criteria formulations and rasm authority references — Phase C scholarly expertise required; schema holds the slots, does not fill the doctrine.
- **D‑8** Display‑summary presentation rules beyond link‑through (UX stage).
- **D‑9** Agent‑record privacy minima for living persons.

## 9.1 Owner decisions on D-items (DEC-032, 2026-12-28)

- **D-2: Agreed** — no first-class Work entity; work-family Relationships only.
- **D-3: Agreed** — date ranges and explicit "unknown" allowed; original wording preserved; no faked precision.
- **D-5: Agreed** — founder-steward maintains the methodology registry initially; reviewed each adoption cycle; additions open to proposal.
- **D-6: Agreed** — Arabic + English labels over stable language-neutral codes.
- **D-9: Resolved source-based** — biographical/agent detail is sourced, never invented: historical transmitters from rijāl/tarīkh kitāb (e.g. al-Tārīkh al-Kabīr, al-Awsaṭ, al-Ṣaghīr of al-Bukhārī and cognate works), cited as provenance; living persons limited to attribution-essential data.
- **D-7: Starting sources directed and surveyed** — owner directed search for trustworthy complete Qurʾān websites with qirāʾāt, revisitable by scholars involved in the project. Survey (2026-12-28) found the King Fahd Glorious Qurʾān Printing Complex (KFGQPC) mushaf texts the authoritative common source: structured multi-riwayah data with per-file source + SHA-256 provenance (quran.ws); page-faithful complete mushafs — Ḥafṣ prints (1441/1422/1405 AH), Warsh (1428 AH) — via Wahy (Tafsir Center); complete print-ready PDFs per riwayah (Ḥafṣ, Warsh, Qalun, al-Douri, Shuʿbah) rendered from KFGQPC masters (pdf.quran.ws). Tanzil Uthmani text v1.1 (Ḥafṣ ʿan ʿĀṣim, Madina order, verbatim-use terms) noted as secondary. **Starting reference for schema-stage purposes: KFGQPC texts as accessed via quran.ws (data) with Wahy / pdf.quran.ws for page verification; licence terms verified at any use; formulations revisitable by involved scholars per owner instruction.**
- **D-1 / D-4 / D-8: remain deferred as proposed** (key syntax → Phase E; digest algorithm → Phase E; display rules → UX stage).

## 10. Adversarial pass (separate agent role)

1. **Ḥadīth‑overfit (RM‑003 §15.3).** Entities are category‑neutral and EX‑004 (Qurʾānic) passes; fiqh/kalām shapes remain untested — recorded as future‑fixture work, not solved here.
2. **Fixture circularity (§15.5).** Tests prove representability, not truth; independent‑category fixtures remain future work.
3. **Methodology ossification (§15.1).** Registry versioned/extensible + other‑described with mandatory basis; residual "dumping‑ground" risk accepted and monitored via D‑5 cadence.
4. **Escalation wallpaper (§15.4).** Escalations are per‑record with named expertise (C‑10); display rules D‑8. Risk accepted, mitigated structurally.
5. **Reification.** Encodings in §7 are *representations of exercise findings*, not claims settled by schema. Any reader treating schema‑conformant as scholarly‑settled commits a layer error (P9).
6. **Technology creep.** No format/stack chosen; D‑1/D‑4 defer syntax/algorithm to their proper stages.

## 11. Completion check (Scope §10)

- [x] Specification with trace column (§8) and field‑level traceability (§§3–4).
- [x] Four fixtures encoded as acceptance tests with pass conditions (§7) — *encoding performance is demonstrated at specification level; mechanical encoding awaits any future implementation proposal.*
- [x] Decision list delivered (§9); nothing silently invented.
- [x] Adversarial pass recorded (§10).

## 12. Next steps

1. Owner review of this v0.1 (adopt / amend / return).
2. On adoption, Phase B completes; the Phase E technology‑evaluation scope (TASK‑042) becomes executable on owner word.
3. Implementation remains separately authorised and gated (RM‑007 G‑3…G‑5); this specification is its input, not its permission.

—

**END OF SCHEMA SPECIFICATION**
