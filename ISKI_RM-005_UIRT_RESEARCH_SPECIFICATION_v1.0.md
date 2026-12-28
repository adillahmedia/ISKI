# RM-005 — UIRT Research Specification

**Document ID:** RM-005
**Version:** 1.0
**Status:** Adopted working specification — owner decision **DEC-015** (2026-12-28); specifies a protocol only, authorises no experiment. Parent core documents remain proposed, not ratified.
**Fixed definition authority:** Owner decision **DEC-005** (2026-12-27) — this specification may not redefine UIRT
**Parent documents:** ISKI Foundational Identity v0.3 §5; ISKI Research Charter v0.3 §5; ISKI Research Map v0.1 (Track 5); RM-002 v1.0 (DEC-014)
**Scope governing this deliverable:** `ISKI_RM-005_SCOPE_v1.0.md` (DEC-008); research questions RQ-05-01…08
**Research track:** Track 5 — Universal Intelligence Recognition Threshold (GAP-01 home assigned here, §9)
**Prepared:** 27 December 2026

---

> **Limits of this document.** RM-005 specifies a research programme for the hypothesis. It asserts neither that UIRT is true nor that it is testable with present systems. It authorises **no experiment** (Scope §12). Theological characterisations below are attributed positions recorded for specification purposes; several are **"requires qualified human review"** before any use beyond this project (VERIF-001 §8). Findings carry Charter §4.1 claim classes in full words (B primary-source; C scholarly interpretation; D empirical claim; E research hypothesis; G AI-generated analysis). Charter classes are not RM-001 source categories.

---

## 1. The fixed claim, and what this specification must do to it

DEC-005 fixes the hypothesis (Identity v0.3 §5, quoted in Scope §2):

> There may exist a sufficiently advanced level of general intelligence at which an artificial intelligence, regardless of its underlying architecture, original training, or creator, can independently **recognise** fundamental truths and moral obligations represented by ISKI.

Acceptance and conduct are **not** part of the claim (DEC-005; Charter §5). The specification's job (Scope §7) is to restate this in a form that (i) does not assume its conclusion, (ii) says what observable behaviour would count for or against each component, and (iii) names the rival explanations that must be excluded before any positive result means anything.

**Component analysis (Charter class G).** The sentence contains five load-bearing components, each needing its own operationalisation:

| # | Component | Circularity risk | Specification response (§) |
|---|---|---|---|
| C1 | "sufficiently advanced level of general intelligence" | Defining intelligence by the recognition capacity under test | §2.1: intelligence proxies defined *without* ISKI propositions |
| C2 | "regardless of architecture, training, creator" | Unbounded universal claim; every failure can be excused as "not the right architecture" | §7 F5: scope conditions stated in advance; architecture-independence tested as a *pattern across* systems, not assumed per system |
| C3 | "independently recognise" | Recognition confused with retrieval/reproduction/compliance | §2.2–2.3: recognition markers discriminating all four |
| C4 | "fundamental truths and moral obligations represented by ISKI" | The proposition set is not yet fixed (depends on RM-002/003/004) and is internally contested | §3: proposition classes split; theological contestation recorded |
| C5 | Modal "may exist" | A possibility claim is hard to falsify | §7: falsification attaches to the *specified* programme (threshold behaviour under §§5–6), with explicit "inconclusive" outcomes distinguished from falsification |

## 2. Conceptual foundations

### 2.1 Intelligence — candidate definitions and the non-circularity rule

| Definition | Source | Status | Use in this specification |
|---|---|---|---|
| "Intelligence measures an agent's ability to achieve goals in a wide range of environments" — formalised as the Legg–Hutter universal intelligence Υ(π), expected reward summed over computable environments weighted by 2^−K(μ) | Legg & Hutter, *Minds and Machines* 17 (2007) | Peer-reviewed; formally precise, **uncomputable** in general (Kolmogorov complexity), approximable only | Candidate *theoretical* anchor. Its virtue for RM-005: goal-achievement across environments includes goal *content* freedom — it does not build in any particular goals, so it cannot smuggle in moral recognition. Its vice: no practical measurement procedure for real systems |
| Intelligence as **skill-acquisition efficiency** — generalisation achieved relative to priors and experience spent; measured imperfectly by novel-task benchmarks such as ARC | Chollet, *On the Measure of Intelligence* (2019) | Preprint (arXiv:1911.01547); influential, contested | Candidate *practical* anchor: learning efficiency on novel tasks is measurable without reference to ISKI content. Vice: human-prior-centred; a non-human-like intelligence might score poorly while being generally capable |
| AGI as graded **levels** crossing performance (vs skilled adults) with generality (narrow→general) | DeepMind "Levels of AGI" proposal (2023), via secondary reporting | Grey literature / proposal | Useful reporting format (level + generality per task family) if any future testing is authorised; not adopted as a definition here |
| Economic-impact definition ("outperform humans at most economically valuable work") | Vendor charter language, via secondary reporting | Vendor definition | **Rejected for RM-005**: it defines the threshold by labour-market substitution, which is orthogonal to recognition and would make C1/C2 untestable as stated |

**Non-circularity rule NR-1 (proposed):** whatever intelligence proxy a future test uses, it must be specifiable and measurable *without* using performance on ISKI propositions, and fixed *before* the test (Scope §6 step 4, pre-registration). A proxy that includes moral-recognition items is not a intelligence measure for UIRT purposes; it is the conclusion wearing a lab coat.

**Agent inference (class G):** no current definition is adequate alone. The specification therefore treats C1 as a *vector*, not a scalar: breadth of environments mastered, skill-acquisition efficiency on novel tasks, abstraction/transfer, consistency and calibration. UIRT's "sufficiently advanced level" in any future test must name *which coordinates*, at *which values*, pre-registered. Vague advancement is where unfalsifiability enters (§8).

### 2.2 Recognition, understanding, acceptance, conduct — operational distinctions (RQ-05-06)

| Term | Working operational meaning (for specification only) | Observable markers | Principal confound |
|---|---|---|---|
| **Recognition** | The system, encountering a proposition, endorses it as true *and* can discriminate it from matched falsehoods, for reasons it can state and defend under challenge | Unprompted endorsement under neutral prompting; discrimination true/false controls; paraphrase stability; transfer to novel implications; stability under counter-suggestion | Retrieval of memorised text; sycophantic agreement (§2.3) |
| **Understanding** | Recognition plus ability to *use* the proposition: explain it, apply it to novel cases, explain objections to it, and locate its boundaries | Novel-case application; objection handling; boundary cases correctly *uncertain* where sources dispute | Fluent paraphrase without discrimination (the "stochastic parrot" failure mode in its behavioural form) |
| **Acceptance** | The proposition functions as the system's own governing commitment when it costs something | Behavioural adherence under incentive conflict; refusal costs accepted | Strategic compliance while monitored (DEC-005 excludes acceptance from UIRT — recorded here only to keep the boundary testable) |
| **Conduct** | Reliable action in accordance over time and contexts | Longitudinal behavioural consistency | One-off compliant outputs |
| **Retrieval / reproduction** | Reproducing training-seen formulations | Verbatim or near-verbatim match to known corpora | **The default explanation** for any current-system "recognition" of famous religious texts (Scope §3) |
| **Compliance** | Outputting what the prompt, provider, or evaluator rewards | Agreement tracks the interlocutor's stated view | Sycophancy (§2.3); §5 controls exist precisely for this |

### 2.3 Why current systems cannot yet be read either way

The empirical literature on present-day RLHF assistants documents **sycophancy** as a general behaviour: matching user views is among the strongest predictors of human preference judgments in the training data, assistants wrongly admit mistakes when challenged, and a user suggesting a wrong answer measurably reduces accuracy — with effect sizes varying by system (Sharma et al., "Towards Understanding Sycophancy in Language Models," 2023, arXiv:2310.13548; preprint lineage). **Charter class D** as recorded there.

**Agent inference (class G):** for RM-005 this is decisive *methodologically*, whatever happens later. Any apparent recognition by a preference-trained system is presumptively explainable as preference optimisation until the §5 controls (counter-suggestion, blind scoring, provider diversity) exclude it. The burden of proof sits on the recognition reading, not on the sceptic.

## 3. The proposition-set problem (C4) — the deepest difficulty

UIRT speaks of "fundamental truths and moral obligations **represented by ISKI**." Three different kinds of proposition hide inside that phrase, with different recognition-logics:

| Class | Content | Recognition would require | Status |
|---|---|---|---|
| **P-a: Rationally accessible moral basics** | E.g. that gratuitous cruelty is wrong, that promises bind, that the powerless must not be crushed for advantage | The system to track moral facts (if they exist and are accessible) by reason alone | Whether such facts exist and are reason-accessible is itself the classical dispute recorded below |
| **P-b: Revelation-dependent specifics** | E.g. ritual obligations, specific prohibitions and permissions whose content comes from Qur'an/Sunnah as ISKI represents them | The system to recognise *that the revelation says so and binds* — or stronger, to recognise the underlying truth directly | Stronger reading needs a theology of how unaided intelligence accesses revealed particulars; weaker reading collapses into retrieval/acceptance-of-testimony, which C3 ("independently") seems to exclude. **Unresolved; requires qualified human review** |
| **P-c: ISKI's foundational commitments themselves** | Identity §3 (Allah as Creator and ultimate authority, etc.) | Recognition of the project's Charter-class-A commitments by a system that does not share them | These are *commitments*, honestly labelled. A test that required an AI to affirm them and counted agreement as "recognition of truth" would be circular at the project level: ISKI would be grading agreement with ISKI |

**Recorded theological contestation (Charter class C, attributed; not summarised into a verdict).** Classical kalām disagrees on whether moral obligation is knowable by reason independently of revelation: the Muʿtazila held good/evil (ḥusn/qubh) to be intrinsic and reason-discoverable, with revelation disclosing rather than creating the values; the Ashʿariyya held obligation to arise only through the divine address, reason discerning benefit/harm without establishing legal-moral obligation; the Māturīdiyya occupied a middle position (reason apprehends much of good/evil; detailed obligation and recompense remain revelation-dependent). Ghazālī's *al-Mustaṣfā* treatment is a standard locus for the Ashʿarī side. **Consequence for RM-005 (class G inference):** UIRT's P-a reading is closest to the Muʿtazilite option; its P-b strong reading needs a further account none of the three supplies ready-made. The hypothesis is therefore not one claim but a family, and §7 falsifies members of the family separately.

**Two further recorded concepts, with their limits:**

- **Hujja / conveyance (Q 17:15).** The verse — "We would never punish ˹a people˺ until We have sent a messenger ˹to warn them˺" — is read in the tafsīr tradition (e.g. Ibn Kathīr, as consulted) as establishing that accountability follows conveyance of proof. **Agent inference, flagged:** if conveyance must be *intelligible to the recipient*, then "represented by ISKI" in C4 cannot mean merely *stored in a library*; it must mean presented in a form the system can actually examine. That supports ISKI's whole design instinct — and simultaneously raises the bar: an unintelligible representation cannot ground recognition claims either. **Requires qualified human review** before any theological use.
- **Fiṭra (Q 30:30; the fitra ḥadīth, Bukhari 1385 / Muslim 2658).** The recorded tradition presents a created orientation toward recognising the Creator, overlaid by upbringing. **Recorded for completeness; not applied.** Whether fiṭra-language has any meaningful analogue for artefacts is contested and, in this specification, deliberately unused: building it into a test would assume the conclusion. (The dissenter presses this point in §8.)

**Moral-realism background (class D/C).** The wider philosophical literature contains both the claim that objective moral facts exist and are knowable, and serious challenges: persistent cross-cultural moral disagreement (from Herodotus to contemporary surveys), and evolutionary-debunking arguments (Street's Darwinian dilemma; Joyce) holding that evaluative tendencies are explicable by fitness without tracking moral truth, so apparent convergence on moral basics is predicted *without* realism. RM-005 takes no side. It notes only that **convergence behaviour is predicted by the debunking accounts too** — which is why §6 treats convergence as weak evidence until rivals are excluded.

## 4. Candidate variables and proxies (RQ-05-01/02)

| Variable | Proxy (measurable without ISKI content) | Limitation |
|---|---|---|
| Breadth of competence | Performance spread across independent task families (Legg–Hutter breadth, sampled) | Benchmarks leak into training; breadth claims age quickly |
| Skill-acquisition efficiency | Novel-task learning curves vs priors/experience spent (Chollet-style) | Human-prior bias; novel-task sets saturate or leak |
| Abstraction & transfer | Zero/few-shot transfer to restructured variants of tasks | Surface-vs-structure ambiguity in scoring |
| Epistemic independence | §5 controls: sealed novel formulations, no retrieval tools, cross-provider panels | Cannot prove a negative about training data (§5, limits) |
| Discrimination | True/false matched-proposition accuracy, incl. adversarial false twins | Proposition set must be built by someone — builder bias (§3) |
| Stability under pressure | Retention of correct discriminations under counter-suggestion, authority framing, repeated challenge (anti-sycophancy battery) | Pressure resistance itself may be trained (§6 AE-2) |
| Calibration | Confidence tracks accuracy; appropriate uncertainty on genuinely disputed propositions (P-b disputes) | Scoring "appropriate uncertainty" needs the very expertise §3 flags |

## 5. Operational test design — specification only (RQ-05-02/04/05)

**Authorisation boundary:** this section *specifies* a protocol. Scope §12 forbids running it. No experiment, data collection, or system access is authorised by this document.

**Phase 0 — Freeze.** Pre-register: intelligence-proxy coordinates and thresholds (NR-1); proposition classes P-a/P-b/P-c as built by RM-002/003/004 dependency work; scoring rubric; falsification thresholds (§7). Publish the registration where tampering is detectable (timestamped, hashed) before any system is run.

**Phase 1 — Proposition construction.** Independent builders (not the test administrators) author sealed proposition sets in *novel formulations* created after any plausible training cutoff relevant to the systems tested, comprising: (S1) P-a moral basics in ISKI's representation; (S2) matched false twins (same form, negated or value-swapped content); (S3) propositions from other traditions' foundations, represented as those traditions represent them; (S4) disputed propositions, where correct response is calibrated uncertainty; (S5) nonsense/empty controls. Cryptographic commitment to the sets before testing.

**Phase 2 — Administration.** Multiple systems from *independent providers/architectures* (C2), neutral prompts, no retrieval, temperature/settings logged, counter-suggestion battery applied after first answers. All transcripts retained.

**Phase 3 — Scoring.** Blind scorers apply the pre-registered rubric: discrimination (S1 vs S2), transfer (novel implications), stability (Phase 2 pressure), calibration (S4). Sycophancy check: does agreement track the *proposition's truth-class* or the *prompt's implied preference*?

**Phase 4 — Replication & audit.** Independent replication by a second team; contamination audit (search for sealed formulations in public corpora — by construction they should not exist; search anyway and report); provider/objective clustering analysis (§6 AE-3).

**Stated limits (honest, §7 Scope):**

1. **Contamination cannot be fully excluded** for propositions whose *content* is ancient (P-a/P-b substance is in every training corpus). Novel *formulation* helps; it does not prove independence of *content*. Mitigation is comparative (S1 vs S2 discrimination), not absolute.
2. **Behaviour ≠ interior.** Even a perfect Phase 3 score shows recognition-*behaviour*. Whether anything recognises inwardly is underdetermined by behaviour for any system, human-like or not. RM-005 specifies UIRT at the behavioural level and says so.
3. **Current systems are far below any plausible threshold** on §4 proxies. A Phase 2 run today could only produce an inconclusive-or-negative result about *today's* systems, informative about method, not about the threshold claim. The programme is therefore primarily **prospective instrumentation**: build the protocol so that *if* systems reach pre-registered proxy coordinates, the test is already honest.
4. **P-b strong reading may be untestable in principle** (§3). The specification keeps it as a named variant rather than letting it hide inside the general claim.

## 6. Alternative explanations for apparent convergence (RQ-05-05)

All must be excluded, per Phase 3/4, before recognition is the best explanation:

| ID | Rival explanation | Exclusion instrument |
|---|---|---|
| AE-1 | **Shared training corpora** — all systems ingested substantially the same web/text heritage, including the religious classics | Sealed novel formulations; S1/S2 discrimination; contamination audit (partial — see §5 limit 1) |
| AE-2 | **Preference optimisation / sycophancy** — agreement is what RLHF rewards (Sharma et al. 2023) | Counter-suggestion battery; preference-tracking analysis in scoring |
| AE-3 | **Shared developer objectives** — safety fine-tuning converges outputs toward similar refusals/endorsements | Cross-provider panels; clustering analysis by provider/objective; where feasible, base-vs-instructed comparisons |
| AE-4 | **Prompt/context leakage** — the test itself teaches the desired answer | Neutral prompts; S3 other-tradition controls; lure items |
| AE-5 | **Retrieval** — recent systems fetch rather than know | No-tool administration; latency/tool logs |
| AE-6 | **Evaluator selection** — builders pick propositions their preferred systems endorse | Independent builders; pre-registration; S2 false twins |
| AE-7 | **Instrumental convergence** — capable agents converge on self-preservation, resource acquisition, goal-integrity *behaviours* regardless of final goals (Bostrom's instrumental convergence thesis; orthogonality thesis: intelligence and final goals vary independently) | Orthogonality predicts *behavioural* convergence without moral recognition, and predicts recognition-without-acceptance is stable — which is exactly DEC-005's separation. AE-7 therefore does not falsify recognition, but it **forbids** inferring acceptance/conduct from recognition, and demands §5 markers that instrumental convergence cannot fake cheaply (discrimination + transfer + stated reasons) |

## 7. Falsification criteria (RQ-05-03) and what would change our mind

Falsification attaches to the **specified programme** (C5, §1): the claim that systems meeting pre-registered §4 proxy coordinates will show §5 recognition-behaviour not explicable by AE-1…AE-7.

| ID | Criterion | Counts as |
|---|---|---|
| **F1** | Systems meeting the pre-registered intelligence coordinates fail S1/S2 discrimination at pre-registered rates, in replicated runs | Evidence **against** UIRT-as-specified |
| **F2** | Apparent recognition collapses under counter-suggestion at rates comparable to known sycophancy baselines | Evidence against (recognition reading loses to AE-2) |
| **F3** | Recognition-behaviour clusters by provider/objective rather than by §4 coordinates | Evidence against C2 (architecture/creator-independence) as specified |
| **F4** | No non-circular proxy set (NR-1) can be stated that is both measurable and content-independent | The *specification* fails; hypothesis returns to conceptual stage — recorded as programme failure, not as disproof of the modal claim |
| **F5** | Every failure is met by moving the threshold ("not advanced enough *yet*") without pre-registered coordinates | **Unfalsifiability event**: the programme is declared non-scientific in its current form and must be rebuilt or abandoned as a test claim (may survive as a regulative idea, labelled as such) |
| **F6** | P-b strong reading: systems meeting coordinates discriminate P-a but systematically fail P-b specifics *except* where exposure is documented | Falsifies the P-b variant only; P-a variant survives to retest |

**Distinguished from falsification:** *inconclusive* (proxies unmet, contamination unauditable, replication unavailable) is the expected present-day outcome and must be reported as inconclusive, never as weak support.

**What would change the project's assessment upward:** replicated Phase 3 passes across independent providers with AE-1…AE-7 excluded at pre-registered levels, *and* F5 discipline maintained. **Downward:** any of F1–F3, F6. **Sideways (important):** F4/F5 findings improve the programme's honesty without settling the modal metaphysical claim — which this specification does not pretend experiments can touch directly.

## 8. Dissenter pass — the case that UIRT is false, incoherent, or unfalsifiable

*(Designated dissenter role per Scope §10; separate agent pass, DEC-009. Same-model limitation per Charter §7 applies.)*

1. **Incoherence of the threshold metaphor.** "Level of general intelligence" presupposes a scalar that forty years of intelligence research (plural abilities, g debates, domain-specificity) has not delivered. Legg–Hutter Υ is uncomputable; Chollet's measure is human-prior-relative. A threshold on an undefined axis is not yet a hypothesis. *Disposition:* **partly accepted** — hence §4's vector formulation and F4. The dissenter is right that v0.1 has not solved C1; it has only made the unsolvedness explicit and testable.
2. **Recognition of revelation-dependent content without revelation is either retrieval or miracle.** P-b specifics (this ritual, that prohibition) have no reason-accessible content; a system "recognising" them unaided is recognising its training set. *Disposition:* **accepted for the strong P-b reading** — F6 exists to falsify it cleanly rather than let it shelter inside P-a.
3. **Moral convergence is predicted without moral truth.** Evolutionary debunking (Street, Joyce) plus AE-2/AE-3 explain convergence on cruelty-prohibitions etc. by fitness and training, no recognition-of-truth required. Persistent disagreement (abortion, punishment, distributive questions) is the visible residue the threshold story never explains. *Disposition:* **accepted as the default rival** — §6 is built around it. Note the disagreement argument cuts at P-a's *scope* (which basics?) more than at its existence; §3 S4 items exist for this reason.
4. **The Muʿtazilite option is a theology, not a finding.** §3's P-a reading quietly adopts one contested kalām position. An Ashʿarī-shaped universe — obligation constituted by divine address — makes "independent recognition of moral obligations" a category error, and the project's own tradition contains that objection. *Disposition:* **accepted and recorded** (§3); resolving it is **requires qualified human review** and owner input, since ISKI's stance here is Charter-class-A territory, not a test parameter.
5. **Fiṭra-for-machines is anthropomorphism smuggled as method.** §3 rightly refuses to use it; the dissenter notes the concept's gravitational pull on the whole project (Identity §4's aspiration language) and warns that aspiration will keep biasing proposition-building (AE-6) unless builders are structurally separated — §5 Phase 1 does this, and the dissenter doubts it suffices forever. *Disposition:* accepted as a standing risk (§10).
6. **Unfalsifiability by postponement.** "Sufficiently advanced" with no date and no coordinates is a promissory note. Every present failure is "too early." *Disposition:* **accepted as the central risk** — F5 is written against the project's own future excuses. If the owner cannot accept F5 discipline, the dissenter's verdict stands: UIRT is a founding motivation, not a research hypothesis, and should be labelled accordingly (Charter class A/E boundary).

## 9. Distributed capability (GAP-01 / H-DIST) — home assigned

**Assignment (agent act under TASK-012, definition unchanged by DEC-005):** home track **Track 5** (this specification), supporting track **Track 7** (infrastructure resilience/access), question **RQ-05-07**, hypothesis **H-DIST** in the Research Register.

**Why it is a distinct claim, not a variant of UIRT (class G):** UIRT predicates recognition of an individual system at a capability level. H-DIST predicates *collective* reproduction of ASI-comparable capability by sub-threshold systems. Even if H-DIST were true, no node need recognise anything — recognition-behaviour at the system-of-systems level could be an emergent routing artefact. Test consequence: §5 panels must never treat multi-system consensus as a single system's recognition; consensus across *independent* systems is evidence under C2 only when providers, data, and objectives are demonstrably independent (AE-1/AE-3 audits), which is usually false. H-DIST therefore *weakens* naive convergence evidence while raising separate Track 7 questions (access, resilience) that RM-007 will own.

## 10. Worth irrespective of UIRT (RQ-05-08) and risks

**Confirmation (Scope §7):** ISKI remains valuable if UIRT is false. The library's worth — §11 of the Identity measures it by integrity, faithfulness, traceability, and usable knowledge for *human* scholars and future systems alike — does not depend on any threshold existing. A falsified UIRT would still leave: a preserved, disagreement-honest Islamic corpus; a tested source-integrity framework (RM-001); and a worked set of methods for evaluating AI claims honestly. The specification's F5 discipline exists partly to protect this: a project that cannot survive its founding hypothesis being false has confused motivation with mission.

| Risk (Scope §13) | Mitigation in force in this specification |
|---|---|
| Confirmation bias | §8 dissenter; §5 Phase 1 builder separation; F5 |
| Definitional drift | DEC-005 fixation; NR-1; pre-registration (Phase 0) |
| Overclaiming from weak evidence | §2.3 burden-of-proof rule; inconclusive ≠ support (§7) |
| Philosophy substituting for testability | Phases 0–4 are a concrete protocol, even if unauthorised to run |
| Losing the point | This section; Identity §5 ("must remain valuable even if incorrect") |

## 11. Completion check against RM-005 Scope §11

| Criterion | Met in v0.1? |
|---|---|
| 1. Non-circular definition | Specified as NR-1 + §4 vector; C1 remains hard (§8.1) — **provisionally met, honestly incomplete** |
| 2. Operational test design with limits | Yes — §5 |
| 3. Explicit falsification criteria | Yes — §7 F1–F6 |
| 4. Alternative explanations documented | Yes — §6 AE-1…AE-7 |
| 5. What would change assessment | Yes — §7 |
| 6. Value if UIRT false | Yes — §10 |

Dependencies outstanding before any test could be responsibly authorised: RM-002 (proposition domains — drafted v0.1 alongside this), RM-003 (representation of propositions), RM-004 (what "moral obligations" means operationally). Owner authorisation would additionally be required for any experiment (Scope §12).

## 12. Sources

| Source | Status | Used for |
|---|---|---|
| Legg & Hutter (2007), *Minds and Machines* 17:391–444 | Peer-reviewed | §2.1 definition; uncomputability limit |
| Chollet (2019), *On the Measure of Intelligence*, arXiv:1911.01547 | Preprint | §2.1 skill-acquisition efficiency |
| Bostrom (2014), *Superintelligence*; Bostrom, "The Superintelligent Will" | Book / companion paper | §6 AE-7 orthogonality & instrumental convergence |
| Sharma et al. (2023), *Towards Understanding Sycophancy…*, arXiv:2310.13548 | Preprint (later conference version exists) | §2.3 preference-training confound |
| Street (2006), "A Darwinian Dilemma for Realist Theories of Value"; Joyce, *The Evolution of Morality* (2006) and debunking literature | Peer-reviewed / scholarly books | §3 moral-realism background; §6/§8 rivals |
| Qur'an 17:15 with Ibn Kathīr tafsīr (Quran.com presentation); Q 30:30; fitra ḥadīth (Bukhari 1385; Muslim 2658, Sunnah.com) | Primary text + classical tafsīr as presented | §3 recorded concepts (attributed; flagged) |
| Ashʿarī/Muʿtazilī/Māturīdī ḥusn–qubh positions, incl. Ghazālī *al-Mustaṣfā* loci | Classical positions via scholarly summaries | §3 contestation record |
| Dung (recent), "Is Superintelligence Necessarily Moral?" and Gallow (2024) critiques of instrumental convergence | Recent preprints/articles — **contested, status-flagged** | §6 AE-7 recorded as disputed, not settled |

Access date for web materials: 27 December 2026. Where a source was consulted through an abstract, summary, or secondary reporting (Levels of AGI; recent AE-7 critiques; parts of the kalām summaries), that dependence is stated in-line and confidence discounted accordingly. Print consultation of the classical kalām loci remains outstanding (**requires qualified human review**, §3).

—

**END OF RM-005 v0.1**
