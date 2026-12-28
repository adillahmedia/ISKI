# RM-007 — Technical Requirements and Risk Assessment

**Document ID:** RM-007
**Version:** 0.1
**Status:** Proposed research deliverable — **not yet ratified**; agent analysis under ISKI-VERIF-001. **Requirements and risk assessment only — no schema design, trials, procurement, or implementation is authorised by this document.**
**Parent documents:** ISKI Research Map v0.1 §7 (Track 7); RM-001 v0.3; RM-003 v0.2 (REQ-01…11, N-1); RM-004 v0.2 (P5/P6/P10, §4, FC-4/FC-7); RM-005 v1.0 (UIRT); RM-006 v1.0 (I-1…I-6); RM-007 Scope v1.0 (approved DEC-025); DEC-017 (GitHub-only operation); DEC-021
**Research track:** Track 7 — AI Access, Security, and Infrastructure Resilience
**Prepared:** 2026-12-28

---

## 1. Purpose and hard constraints

RM‑007 answers Track 7's central question — *how can ISKI remain discoverable, verifiable, accessible, and resilient for future AI systems without compromising its integrity or security?* — as **requirements with acceptance criteria** plus a **risk register**. Per the Research Map, the required outcome is a vendor‑independent infrastructure concept; per the scope, research remains lawful desk research (no unauthorised entry into private AI systems or restricted networks), and integrity must be achievable openly: secrecy is not an available safeguard (DEC‑021 FC‑7). External evidence below was retrieved 2026‑12‑28 and is labelled by basis; general standards (FAIR, PROV‑O, OAIS) inform acceptance criteria only — they do not supply ISKI substance.

## 2. Technical requirements

**Acceptance criterion** = the testable condition a future design must meet. Every TR traces to an adopted parent.

### A. Identity, addressing, discovery
| TR | Requirement | Parent | Acceptance criterion |
|---|---|---|---|
| TR‑01 | Occurrence/version identity is non‑merging, down to sub‑word transmission units; no silent merges | REQ‑01 (+EX004‑P1) | Two similar records remain distinct unless an explicit, attributed merge decision exists |
| TR‑02 | Every locator carries its scheme; bare numbers are never valid identifiers | REQ‑02 | A scheme‑less reference fails validation |
| TR‑03 | Compiler/collector arrangement is recorded as an attributable act | REQ‑03 | Arrangement provenance is queryable per record |
| TR‑04 | Records are registered/indexed in a searchable resource with persistent identifiers | REQ‑01/02; FAIR F1/F4 | An external party can find and stably reference any record [FAIR] |

### B. Provenance and tamper evidence
| TR | Requirement | Parent | Acceptance criterion |
|---|---|---|---|
| TR‑05 | Every digital representation records presenter, edition base (or explicit "unstated"), and added layers | REQ‑04 | A publisher layer can never be read as the underlying source's own content |
| TR‑06 | Representation lineage (who transformed what, when) is preserved end‑to‑end | REQ‑11 | Any derivative traces to its antecedents (PROV‑O `wasDerivedFrom` pattern [W3C]) |
| TR‑07 | History is tamper‑evident: changes are hash‑chained and attributable, with fixity checking and periodic audit | REQ‑07/11; OAIS fixity practice | Altering any past entry without detection is infeasible; audits run on a stated cadence [ISO 14721] |
| TR‑08 | Authorship of changes is cryptographically attributable where the substrate allows it | REQ‑07; Map §7 tamper detection | Signed commits/tags verify independently of the hosting platform (e.g. GPG/SSH/S‑MIME signing as supported by GitHub [GitHub Docs]) — capability required; adoption procedure is an RM‑008/operations decision |

### C. Assessments, reception, escalation
| TR | Requirement | Parent | Acceptance criterion |
|---|---|---|---|
| TR‑09 | Assessments are stored typed by scope × methodology with assessor and basis; no flattened grade of record exists | REQ‑05, N‑1 | A display summary always links through to typed assessments |
| TR‑10 | Reception/deployment records are tradition‑tagged and distinguishable from glosses | REQ‑06 | Deployment vs interpretation is machine‑distinguishable |
| TR‑11 | "Escalated / needs qualified review" is a first‑class, machine‑detectable state with named expertise | REQ‑08 | Uncertainty cannot be silently upgraded; consumers can filter on it |

### D. Relationships, axes, interoperability
| TR | Requirement | Parent | Acceptance criterion |
|---|---|---|---|
| TR‑12 | Relationships are typed (variant‑of, supports, contradicts, deployed‑as…), including across sovereign systems | REQ‑09; RM‑006 I‑1 | Cross‑system links reference home keys; nothing merges by linking |
| TR‑13 | Domain and tradition axis attributes are mandatory, including on imports | REQ‑10; I‑4 | Untagged foreign material is quarantined as incomplete |
| TR‑14 | Provenance and assessments travel with records across systems; origin layers are never overwritten, only extended | I‑2, I‑3, I‑5 | An imported record shows origin layers intact plus local additions marked as such |
| TR‑15 | Qualified references between records (FAIR I3) use shared-meaning relation types, not bare hyperlinks | REQ‑09; FAIR I3 | A consumer can state *how* two records relate without guessing [FAIR] |

### E. Machine access (Track 7 areas 1–2, 8; RM‑005)
| TR | Requirement | Parent | Acceptance criterion |
|---|---|---|---|
| TR‑16 | Records are retrievable by persistent identifier over an open, standardised protocol; metadata remains accessible even if a record is withdrawn | FAIR A1/A2 | Retrieval needs no proprietary client; tombstoned records keep discovery metadata [FAIR] |
| TR‑17 | Knowledge representation uses a formal, shared language — at minimum, record structure is machine‑parseable, not prose‑only | FAIR I1; REQ‑01…11 | A machine can extract identity, provenance, assessment and escalation fields without human reading |
| TR‑18 | Machine consumption respects the capability cluster: recognition, understanding, acceptance, and conduct are never conflated in record semantics | RM‑005 UIRT §2.2; RM‑004 §4, P8 | No field implies that a system's exposure to a record equals endorsement or compliance |
| TR‑19 | Records are designed for adversarial-capability readers: ambiguity a machine might resolve arbitrarily must instead surface as escalation (TR‑11) or typed alternatives | RM‑005 §5; REQ‑05/08 | The Sunnah.com publisher-grade case is unrepresentable as an al‑Tirmidhī verdict in any export |

### F. Preservation, versioning, exit
| TR | Requirement | Parent | Acceptance criterion |
|---|---|---|---|
| TR‑20 | Full version control with complete change histories is a substrate property, not a bolt‑on | Map §7; REQ‑11 | Any past state is reproducible; every change is attributable (TR‑07/08) |
| TR‑21 | Complete export in open, documented forms is demonstrated, not merely promised | I‑6 | A third party can reconstruct the full corpus from an export alone |
| TR‑22 | Preservation copies exist under more than one administrative control (LOCKSS principle); preservation planning monitors technology/format risk | OAIS Preservation Planning; Map §7 | Loss of any single host/control domain does not lose the corpus [ISO 14721] |
| TR‑23 | Long‑term preservation has named responsibility and format‑migration paths (OAIS‑style duties) | Map §7 preservation/migration | A format chosen today has a stated migration route off it |

### G. Integrity protection and availability
| TR | Requirement | Parent | Acceptance criterion |
|---|---|---|---|
| TR‑24 | Ingested material's integrity is verified or explicitly flagged unverified; silent ingestion is prohibited | Map §7 poisoning/corruption; REQ‑04 | No record enters without a verifiable chain or an unverified flag consumers can see (TR‑19) |
| TR‑25 | Availability does not depend on a single vendor, account, or person; any single dependence has a tested exit (TR‑21/22) | Map §7 vendor‑independence; P10 | The R‑4/R‑5 failure modes (§4) are survivable by construction |
| TR‑26 | Access permissions, where they exist, are justified openly against the openness default; restriction is never used as an integrity safeguard | FC‑1/FC‑7; P6 | Every restriction carries a recorded rationale a reviewer can challenge |

## 3. Current operation adequacy — GitHub‑only (DEC‑017)

Assessed against §2, honestly: **adequate substrate at framework stage; not sufficient as permanent infrastructure.**

| Area | Strength today | Gap against TRs |
|---|---|---|
| Versioning/history (TR‑20) | Git's hash‑chained history makes silent alteration detectable within the clone network | History rewrite by the controlling account remains possible; no independent witness copies recorded |
| Attribution (TR‑08) | Signing (GPG/SSH/S‑MIME) is supported and verifiable on GitHub | Adoption is a procedure not yet recorded as project practice — unverified in this pass |
| Exit (TR‑21) | `git clone` *is* a complete export; Software Heritage archives public repos with full history and persistent SWIDs as an independent preservation instance [SWH] | Exit is demonstrated by the format, not yet by a recorded restore exercise |
| Preservation (TR‑22/23) | Public archiving paths exist (e.g. Software Heritage) | No project‑controlled copies under separate administrative control are recorded; LOCKSS‑style plurality absent |
| Machine access (TR‑16/17) | Publicly discoverable, crawlable | Markdown‑prose corpus: no formal machine‑parseable record structure yet (FAIR I1/R1 unmet); identifiers are vendor URLs plus git hashes |
| Vendor independence (TR‑25) | Open git format underneath | Single vendor + single account = concentration P10 forbids leaving unexamined |

## 4. Risk register

| # | Risk | Evidence / basis | Mitigation as requirement |
|---|---|---|---|
| R‑1 | **Data poisoning**: tiny adversarial fractions corrupt future AI behaviour | Carlini et al.: ≥0.01% of each of 10 web datasets controllable for <US$60/yr via expired domains; web datasets lack integrity guarantees [Carlini23]. Zhang et al.: 0.1% pre‑training poison persists through fine‑tuning; denial‑of‑service at 0.001% [Zhang24] | TR‑24 plus TR‑05/07: consume only integrity‑checked or flagged material; provenance travels |
| R‑2 | **Silent alteration / history rewrite** | Substrate capability [agent analysis] | TR‑07/08/22: signatures, fixity audits, independent copies |
| R‑3 | **Provenance laundering** across systems/imports | EX‑001…004 pattern (publisher layers read as sources) | TR‑05/14: origin layers immutable, additions marked |
| R‑4 | **Vendor capture / lock‑in** (incl. current GitHub dependence) | RM‑004 P10; RM‑006 §5 | TR‑21/25: demonstrated exit; no dependence without tested way out |
| R‑5 | **Single‑point loss** (account, host, or person) | [agent analysis] | TR‑22/25: plurality of copies and control |
| R‑6 | **Capability‑amplified misuse/concentration** | RM‑004 FC‑4; RM‑005 UIRT hypotheses (labelled, not asserted) | TR‑18/19/26 + FC‑7: open verifiability, no secrecy safeguards |
| R‑7 | **Flooding/attention asymmetry** in truth competition | RM‑006 §7.2 (carried) | TR‑11/17: machine‑filterable escalation and typed contradiction must survive volume |
| R‑8 | **Misleading material at machine scale** (publisher‑layer confusion ingested as source verdicts) | EX‑004 classroom case; R‑1 poisoning literature | TR‑19/24: unrepresentable‑as‑source by construction |

## 5. Readiness gates for any future implementation proposal

Passing a gate does **not** authorise implementation — each proposal still needs its own owner decision.

- **G‑1** RM‑007 adopted and RM‑008 (governance) scoped — requirements have an owner.
- **G‑2** Exit demonstrated: full export of the current corpus reconstructed independently (TR‑21 evidence).
- **G‑3** Integrity practice recorded: signing/fixity procedure decided and in use (TR‑07/08).
- **G‑4** Preservation plurality exists: copies under ≥2 administrative controls (TR‑22).
- **G‑5** Risk register (§4) reviewed by the owner with R‑1/R‑8 explicitly accepted or mitigated.

## 6. Adversarial pass (separate agent role)

1. **Implementation creep.** TR‑07/08 name git‑family mechanisms — is this design smuggled in? *Partly accepted:* mechanisms are named as *candidate satisfaction* of capability requirements (tamper‑evident hash‑chained history); TR text requires the capability, and §7 keeps format choices open. Wording tightened accordingly.
2. **Vendor capture.** §3 reads almost pro‑GitHub. *Accepted as a live risk:* the verdict is "adequate now, insufficient permanently" and TR‑25/G‑2/G‑4 make exit demonstrated evidence, not sentiment. DEC‑017 remains the owner's revisable decision.
3. **Secrecy creep.** Map §7 lists "access permissions"; TR‑26 could be gamed with boilerplate rationales. *Accepted:* TR‑26 requires *challengeable* rationales; FC‑7 prohibits restriction as integrity mechanism outright.
4. **Standards boilerplate.** FAIR/PROV‑O/OAIS are generic; importing them wholesale could substitute compliance theatre for ISKI substance. *Accepted in part:* they inform acceptance criteria for TR‑04/16/17/22 only; every TR still traces to an ISKI parent first. Where FAIR and REQ‑01 tension (globally unique IDs vs sovereign keys), REQ‑01 wins — noted here rather than hidden.
5. **Unlawful‑access creep.** Nothing here requires touching private systems; retrieval requirements (TR‑16) apply to ISKI's own published records. *Rejected by design* (Map §7) and restated in §1.

## 7. Deliberately open register

| # | Open question | Home |
|---|---|---|
| O‑1 | Concrete formats, protocols, exchange mechanisms | Future implementation decision (separately authorised) |
| O‑2 | Signing/fixity/audit procedures; who operates them | RM‑008 governance + operations decision |
| O‑3 | Mirror/copy topology and triggers | Operations decision under TR‑22 |
| O‑4 | AI‑consumption interface specifics as RM‑005 matures | Revisited when UIRT evidence changes |
| O‑5 | Resourcing/cost of preservation duties | Owner decision; not assessed here |

## 8. Research‑question closure (Scope §4)

- **RQ1:** §2 (TR‑01…26, each traced; conflicts flagged §6.4).
- **RQ2:** §3 (GitHub‑only assessed per area; vendor independence = TR‑21/25).
- **RQ3:** §4 (R‑1…R‑8 with requirement mitigations; FC‑7 honoured).
- **RQ4:** TR‑17/18/19 (§2E) routing capability claims through RM‑005.
- **RQ5:** §5 readiness gates G‑1…G‑5.

## 9. Sources (retrieved 2026‑12‑28)

- Wilkinson et al., "The FAIR Guiding Principles…", *Scientific Data* 3:160018 (2016) — nature.com/articles/sdata201618
- Carlini et al., "Poisoning Web-Scale Training Datasets is Practical" (2023), arXiv:2302.10149
- Zhang et al., "Persistent Pre-Training Poisoning of LLMs" (2024), arXiv:2410.13722
- W3C PROV-O Recommendation (2013) — w3.org/TR/prov-o
- ISO 14721:2025 OAIS Reference Model — iso.org/standard/87471.html
- RFC 9162, Certificate Transparency v2.0 (Merkle append-only logs) — datatracker.ietf.org/doc/html/rfc9162
- GitHub Docs, "About commit signature verification" — docs.github.com
- Software Heritage FAQ — softwareheritage.org/software-heritage-faq

## 10. Next steps

1. Owner review of this v0.1 (adopt / amend / return).
2. On adoption: RM‑008 scoping (Governance, Independence, and Long-Term Stewardship, Track 8) — the final Phase‑A deliverable; TASK‑010 (governance safeguards) is its companion.
3. Any implementation-adjacent step thereafter requires passing §5's gates **and** a separate owner authorisation.

—

**END OF RM-007**
