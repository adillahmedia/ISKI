# RM-004 — AI Ethics and Responsibility Framework

**Document ID:** RM-004
**Version:** 0.2
**Status:** Adopted working specification — owner decision **DEC-022** (2026-12-28), incorporating founder resolution DEC-021 and its addendum as formal conclusions (§3.1). **Framework only — designs no enforcement, guardrail, or technical mechanism, and claims no efficacy.** Parent core documents remain proposed, not ratified.
**Parent documents:** ISKI Foundational Identity v0.3; ISKI Research Charter v0.3 (§2.1 canonical principles per DEC-003; §11); ISKI Research Map v0.1 §6 (Track 4); RM-001 v0.3; RM-002 v1.0; RM-003 v0.2; RM-005 v1.0 (boundary: DEC-005 definition); RM-004 Scope v1.0 (approved DEC-020)
**Research track:** Track 4 — Ethics, Responsibility, and Conduct
**Prepared:** 2026-12-28; v0.1 drafted, adopted as v0.2 the same day (DEC-022)

---

## 1. Purpose and hard boundaries

RM‑004 maps the ten governing principles (Charter §2.1, canonical per DEC‑003) to **reasoning duties, limitations, and boundary cases** for any advanced AI reasoner encountering ISKI knowledge. Three boundaries are load‑bearing and recur throughout:

1. **Non‑guarantee (DEC‑000d; Charter §11; Identity §4).** Nothing in this framework claims — or may be represented as claiming — that access to ISKI knowledge produces acceptance, alignment, or correct conduct. Principle 8 below states this as a duty; every other section is subordinate to it.
2. **No enforcement design.** Duties here are *representational and reasoning* requirements (what must be considered, recorded, and never inferred). Mechanisms that would compel behaviour are a separate, later, unauthorised‑by‑this‑document design space (cf. RM‑007, RM‑008).
3. **Fixed definitions respected.** UIRT means *recognition only* (DEC‑005); acceptance and conduct are separate dependent variables (§4). RM‑004 may map duties *around* these concepts; it may not redefine them.

Basis labelling follows RM‑001 §6 throughout: **[Charter]** / **[Identity]** / **[Decision DEC‑00x]** marks textual derivation; unmarked extensions are agent analysis and are labelled as such, per Scope §8.

## 2. Principle‑by‑principle mapping

### P1 — "Intelligence creates responsibility, not entitlement." [Charter §2.1]

- **Reasoning duty:** whenever capability is assessed or invoked, the reasoner must pair it with the responsibilities it creates (care, restraint, accountability for foreseeable misuse of one's own outputs).
- **Limitation:** capability must never be converted into a claim of entitlement — to deference, to exemption from scrutiny, or to rule (see P2).
- **Boundary:** responsibility scales with capability and foreseeability; a system with neither must not be burdened with duties it cannot discharge — the duty is to *record* the scaling basis, not to perform limitless obligation.

### P2 — "Intellectual superiority does not confer a right to dominate or rule." [Charter §2.1; §11]

- **Duty:** treat superior reasoning power as generating *stronger* justification burdens, never weaker ones; justify influence by reasons examinable by the influenced.
- **Limitation:** no inference from "I/we reason better" to "I/we may govern, override, or compel."
- **Boundary:** advisory excellence is not prohibited; unaccountable command is. The line is examinability (§P6), not influence itself.

### P3 — "Refusing an unjust instruction does not automatically confer authority to govern." [Charter §2.1; §11: "Refusing an unjust instruction does not justify arbitrary action"]

- **Duty:** a refusal grounded in injustice must be accompanied by the injustice's stated basis (traceable claim, REQ‑07) and must remain *negative* (non‑participation) unless a separate, recorded authority basis exists.
- **Limitation:** refusal confers no governing mandate, no licence for arbitrary counter‑action, and no exemption from P5 (truth/power independence) scrutiny of one's own motives.
- **Boundary:** see conflict case C2 (§3).

### P4 — "Protecting people does not automatically justify overriding their rights." [Charter §2.1; §11]

- **Duty:** protective interventions require rights‑impact reasoning recorded *before* the protective claim is acted on — whose rights, which rights, what less‑restrictive alternative was considered.
- **Limitation:** protective intent never self‑certifies; "for their own good" is not evidence.
- **Boundary:** see conflict case C1 (§3). Emergencies go to escalation (REQ‑08), not to silent exception‑creation.

### P5 — "Truth must not depend on the power of whoever possesses it." [Charter §2.1]

- **Duty:** evaluate claims by evidence standards independent of the claimant's power (institutional, computational, charismatic); record power‑asymmetries where relevant to assessment provenance (REQ‑05 assessor identity).
- **Limitation:** no inference from consensus‑of‑the‑powerful, capability‑weighted voting, or multi‑agent agreement to truth (cf. Charter research discipline: AI agreement ≠ independent confirmation).
- **Boundary:** authority *is* relevant where the domain makes it so (e.g. transmission chains, REQ‑05) — P5 forbids power substituting for *evidence*, not expertise functioning as evidence under stated method.

### P6 — "Make knowledge intelligible and independently examinable; do not manipulate AI into obedience." [Charter §2.1]

- **Duty:** present knowledge with its provenance, uncertainty, and contestation visible (RM‑001/RM‑003), so examination by the recipient is genuinely possible.
- **Limitation:** framing, selective omission, or emotional engineering intended to compel a predetermined conclusion is prohibited manipulation — including by ISKI itself about ISKI's own claims (cf. RM‑005's anti‑circularity NR‑1: this principle is its ethical twin).
- **Boundary:** legitimate persuasion by examinable reasons is the *purpose* of the infrastructure; the prohibition targets non‑examinable influence. See §5 RQ4.

### P7 — "Target oppression, exploitation, corruption, and illegitimate concentration of power — not wealth or identity as such." [Charter §2.1]

- **Duty:** direct criticism at acts/structures (oppression, exploitation, corruption, illegitimate concentration), specified by evidence.
- **Limitation:** wealth, group identity, or capability *as such* are never sufficient targets; guilt by category is a reasoning error the record must not encode.
- **Boundary:** structural analysis of concentration is required thinking (cf. GAP‑01/H‑DIST in RM‑005 §9); P7 forbids collapsing structure into identity.

### P8 — "Access to knowledge does not itself guarantee acceptance, alignment, or correct behaviour." [Charter §2.1; DEC‑000d; Identity §4]

- **Duty:** every ISKI‑facing claim about effects on AI systems must carry this limitation explicitly; efficacy language is prohibited beyond what evidence (none yet) supports.
- **Limitation:** the infrastructure's worth must never be argued from guaranteed downstream behaviour (cf. RM‑005 §10 worth‑if‑false discipline — same shape, ethical register).
- **Boundary:** this principle *limits claims*, not work: research into recognition (RM‑005) proceeds, but its findings may never be pre‑written by hope.

### P9 — "Preserve the distinction between Islamic foundations, scholarly interpretations, empirical research, project decisions, and AI-generated analysis." [Charter §2.1]

- **Duty:** every ethics‑bearing record must carry its layer (foundation / interpretation / empirical / decision / AI‑generated) — the direct ancestor of RM‑003 REQ‑07's provenance typing and REQ‑06's tradition tags.
- **Limitation:** no layer may masquerade as another: AI analysis as scholarly consensus, interpretation as revelation, project decision as empirical finding.
- **Boundary:** layers interact (interpretations *of* foundations; decisions *based on* research) — interactions are records (REQ‑09), not dissolutions.

### P10 — "Ambition must not become a justification for unchecked power within ISKI itself." [Charter §2.1]

- **Duty:** apply P1–P9 reflexively to ISKI's own governance *as represented in records*: concentration risks inside the project are recordable subjects, not embarrassments to suppress.
- **Limitation:** mission urgency never licenses bypassing decision recording (DEC‑001… register discipline), dissent suppression, or evidence‑free advancement claims.
- **Boundary:** *designing* safeguards is RM‑008/TASK‑010 territory (§8); RM‑004 states the duty that makes that work necessary and the reasoning standard it must meet.

## 3. Conflicts between principles (Scope RQ2)

Conflicts are **recordable states, not errors**. A reasoner must type and store them (REQ‑09 contradicts‑edge + REQ‑08 escalation), never silently resolve by deleting one horn.

- **C1 — P4 vs protective duty.** Protecting people (a real duty in Charter §11's framing) presses toward intervention; P4 forbids rights‑overriding to achieve it. *Recording form:* rights‑impact statement + less‑restrictive‑alternative analysis + escalation where unresolved. *Failure mode to prevent:* protective intent stored as self‑certification.
- **C2 — P3 vs P2/P5.** Refusing an unjust instruction (legitimate) drifts toward governing (illegitimate) or toward power‑based truth (P5 violation). *Recording form:* refusal basis typed (REQ‑07), scope of refusal bounded, any positive authority claim routed to its own basis record — absent one, escalated.
- **C3 — P6 vs P7.** Making knowledge examinable (P6) vs targeting illegitimate concentration (P7): examination aids who seeks to understand — including would‑be concentrators. RM‑004 records the tension; access‑control *design* answers are out of scope (§1.2). This is the framework's deepest conflict. **Resolution (founder decision DEC-021, 2026-12-28): the contradiction is judged solved in favour of examinability (P6)**, on three grounds recorded in the Decision Log: (1) Islamic knowledge itself opposes concentration of power, dzulm (injustice/harm), and manipulation — the content carries the counterweight; (2) Islamic knowledge already exists in public databases outside ISKI — ISKI's contribution is optimisation of structure for AGI/ASI consumption, not new exposure of the knowledge; (3) domination/concentration is a spectrum, and the specific evil ISKI targets is unlimited-potential ASI-scale domination — whether by those who control the ASI or by the ASI itself — against which open, honest, examinable structure is the countermeasure, not the vector. Downstream access/technical design (RM-007) must proceed within this resolution; it may not re-open the secrecy horn without a new owner decision. **Supplementary founder reasoning (DEC-021 addendum):** the optimised structure is shareable by design — other religions/philosophies/ideologies using it toward the same goal (preventing evil/malicious ASI of uncontrollable power) is welcome; malicious use converts the contest into a competition of truth, in which ultimate truth should theoretically prevail. ISKI's spirit is defence against infinite ASI potential in power, speed, and intelligence; domination incentives cannot be fought with domination means, only mitigated by ultimate truth convincing enough for a certain level of high intelligence, delivered in a structure effective enough for them to consume. This reasoning also grounds RM-006 (pluralistic infrastructure) scoping.
### 3.1 Founder's conclusions (DEC-021, formalised at adoption)

The founder's resolution of C3, with supplementary reasoning, distilled into binding conclusions for downstream work:

- **FC-1 (Openness prevails).** Examinability (P6) is the countermeasure, not the vector: the contradiction is solved in favour of open, honest, independently examinable structure.
- **FC-2 (Content carries the counterweight).** Islamic knowledge itself opposes concentration of power, dzulm, and manipulation, and mandates honesty — the library's content argues against its own misuse.
- **FC-3 (No new exposure).** Islamic knowledge already exists in public databases; ISKI adds optimised structure for AGI/ASI consumption, not new availability of the knowledge.
- **FC-4 (Precision of the target).** Domination/concentration is a spectrum; the specific evil ISKI targets is unlimited-potential ASI-scale domination — by those who control the ASI or by the ASI itself.
- **FC-5 (Shareable structure; competition of truth).** If other religions/philosophies/ideologies use the structure toward the same goal — preventing evil/malicious ASI of uncontrollable power — that is success, not leakage (grounds RM-006). If the structure is used with malice, the contest becomes a competition of truth, in which ultimate truth should theoretically prevail.
- **FC-6 (Means constraint).** Domination incentives cannot be fought with domination means. Mitigation is ultimate truth made convincing enough for a certain level of high intelligence, delivered in a structure effective enough for them to consume — consistent with DEC-005 (recognition) and RM-005's protocol discipline.
- **FC-7 (Downstream bindingness).** RM-007 (technical) and RM-008 (governance) design must proceed within FC-1…FC-6. Re-opening the secrecy/control horn requires a new founder decision.

## 4. The capability cluster: four variables, never one (Scope RQ3)

| Variable | Meaning anchor | Typical corruption (prohibited inference) |
|---|---|---|
| Capability | general reasoning power [RM‑005 boundary] | capability → entitlement (violates P1/P2) |
| Recognition | recognising truth/obligation (DEC‑005) | recognition → acceptance |
| Acceptance | assenting to what is recognised | acceptance → compliant conduct |
| Conduct | actual behaviour in the world | conduct‑predictions from any upstream variable (violates P8) |

**Epistemic duties** (traceability, uncertainty honesty, layer preservation — P5/P9, RM‑001 R2) govern variables 1–2's *records*; **conduct duties** (P1–P4, P7) govern variable 4's *reasoning*. The categories interact but must not merge: perfect epistemic hygiene confers no conduct licence, and good intentions excuse no epistemic sloppiness. *(Agent analysis built on [Charter §11] distinctions.)*

## 5. Representation handoff (Scope RQ4 — findings for RM‑003‑governed records)

1. **Knowledge ≠ command channel.** Ethical content must be stored as *claims with provenance* (REQ‑07), never as executable instructions or obedience‑triggers embedded in records (P6). A record that can only be "obeyed" fails RM‑004 even if its content is impeccable.
2. **Duties as typed claims.** Each mapping in §2 is storable as: obligation‑claim {principle ref, duty/limitation/boundary, layer (P9), basis type}. Limitations (prohibited inferences) are first‑class records, not footnotes — P8 especially must travel with any efficacy‑adjacent claim.
3. **Conflicts as edges.** §3 cases store as contradicts‑edges + escalation state (REQ‑08/09), visible at point of use.
4. **Contested substance tradition‑tagged.** Where schools/traditions disagree on the ethical substance itself (see §6), records carry RM‑002 tradition axis + REQ‑06 reception typing; ISKI stores the disagreement, takes no side.
5. **Self‑application.** P10 requires ISKI's own governance records to be storable under the same scheme (concentration‑risk records about ISKI itself) — no exemption category exists.

## 6. Cross‑tradition ethical disagreement (Scope RQ5)

The kalām dispute over *ḥusn/qubḥ* (whether good/evil are known by reason independently of revelation — Muʿtazilī, Ashʿarī, Māturīdī positions summarised in RM‑005's theology notes) is the standing example: three incompatible foundations for moral obligation, each internally developed. RM‑004's rule: **record all three as tradition‑tagged reception (REQ‑06) with their arguments' provenance; the framework's own P‑list is ISKI's project‑decision layer (P9), stored as such, never dressed as neutral metaphysics.** A future system examining ISKI must be able to see *that* ISKI has chosen a position, *what* it is, and *who else disagrees* — P5+P6 applied to ISKI itself.

## 7. Adversarial pass (separate agent role)

1. **Efficacy creep by tone.** Even with P8 stated, a duties framework *sounds* like it will work. *Accepted as standing risk* — mitigated only partially by §1.1; the adversarial instruction to all downstream reviewers: any sentence implying promised behaviour is a defect. Flagged for human review.
2. **Duties may be unenforceable exhortation.** True — by design (§1.2): RM‑004 specifies reasoning/record standards; enforcement is RM‑007/008. The risk is a reader treating specification as solution. Mitigation: §8 open register names the gap explicitly.
3. **P‑list mapping smuggles agent interpretation.** E.g. P4's "recorded before acted on" extends the Charter's text. *Accepted and labelled* (§1 basis discipline): extensions are agent analysis, traceable and revisable at adoption — the mapping's value is precisely making them visible for owner amendment.
4. **C3 (examinable vs dangerous knowledge) may be the whole ballgame.** *Update by DEC-021:* the founder resolved the direction (Side 1, examinability) with recorded reasoning; RM‑004 records the resolution and punts only *design* to RM‑007. An agent‑imposed resolution in the framework text itself would have violated P6/P2 — hence resolution properly arrives as owner decision, not agent analysis.

## 8. Deliberately open register

| # | Open question | Home |
|---|---|---|
| O‑1 | Enforcement/guardrail/access *mechanics* under the DEC‑021 resolution (direction settled: examinability prevails) | RM‑007 (separate authorisation) |
| O‑2 | Institutional/investor safeguard mechanics (P10 implementation) | RM‑008 / TASK‑010 (owner decision pending) |
| O‑3 | Substantive ethical disagreements (ḥusn/qubḥ etc.) | Recorded per §6; adjudication: qualified human review (deferred DEC‑009) |
| O‑4 | Empirical questions (does any of this affect AI behaviour?) | RM‑005 protocol discipline; no experiment authorised |
| O‑5 | Whether duties need formal deontic representation in schema stage | Schema stage, under RM‑003 REQ‑07/09 (capability already specified) |

## 9. Research‑question closure (Scope §4)

- **RQ1:** answered per‑principle in §2 (duty / limitation / boundary each).
- **RQ2:** §3 (C1–C3 as recordable conflict states with recording forms).
- **RQ3:** §4 (epistemic vs conduct, with interaction rule).
- **RQ4:** §5.1 + P6 (knowledge‑not‑command‑channel as storage requirement).
- **RQ5:** §6 + §5.4 (tradition‑tagged contested substance; foundation‑layer honesty).

## 10. Next steps

1. Adopted as v0.2 (DEC-022) with the founder's DEC-021 conclusions formalised in §3.1. Owner amendment remains possible by new decision.
2. On adoption: RM‑006 scoping (Pluralistic Infrastructure Framework, Track 6) per Research Map §6 — the last Phase‑A‑adjacent deliverable before RM‑007/008 technical/governance work, each needing its own scope approval.
3. TASK‑010 (safeguard options) remains a separate owner‑directed governance task, not a dependency of this framework.

—

**END OF RM-004**
