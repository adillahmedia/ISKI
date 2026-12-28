# RM-007 — Scope: Technical Requirements and Risk Assessment

**Document ID:** RM-007-SCOPE
**Version:** 1.0
**Status:** Draft scope — **owner approval pending**; this is **not** the completed RM-007 deliverable, and no RM-007 research is authorised until the owner approves this scope
**Parent documents:** ISKI Research Map v0.1 §7 (Track 7); RM-001 v0.3; RM-003 v0.2 (REQ-01…11); RM-004 v0.2 (esp. §§7–8, FC-4/FC-7); RM-005 v1.0 (UIRT); RM-006 v1.0 (I-1…I-6); DEC-017 (GitHub-only operation)
**Research track:** Track 7 — AI Access, Security, and Infrastructure Resilience
**Prepared:** 2026-12-28 (directed by the owner, together with RM-006 adoption)

---

## 1. Purpose

Per Research Map §7, RM‑007 establishes the **feasibility, security, access, and resilience requirements** that any future ISKI infrastructure must satisfy, answering Track 7's central question: *how can ISKI remain discoverable, verifiable, accessible, and resilient for future AI systems without compromising its integrity or security?* Its required outcome is a **vendor‑independent infrastructure concept with clear security, access, preservation, and resilience requirements** — requirements and risk assessment only. **No schema is designed, no technology is adopted as built, and nothing is implemented under this scope.**

## 2. Why this comes now

RM‑001…RM‑006 are adopted: the source framework, domain map, representation requirements (RM‑003), ethics framework (RM‑004), intelligence requirements (RM‑005), and pluralistic boundary (RM‑006) now exist as technical‑design inputs. RM‑007 is the first deliverable that translates them into assessable technical requirements — and the first that must explicitly operate under DEC‑017 (GitHub is the only live home) and DEC‑021's FC‑7 (design is bound by the founder's conclusions; secrecy is not an available safeguard).

## 3. Scope

**In scope:**

- Translation of RM‑003 REQ‑01…11 and RM‑006 I‑1…I‑6 into technical requirement statements, each traceable to its parent requirement, with acceptance criteria a future design could be checked against.
- Assessment of the **current GitHub‑only operation** (DEC‑017) against Track 7 needs — version control and change histories (a genuine strength), discoverability/machine‑accessibility, tamper evidence, preservation and exit — treated as a *fact to be assessed*, not presumed the permanent answer. Vendor independence (Map §7 outcome) is a requirement, not a loyalty.
- The Track 7 research areas as requirements/risk topics: machine‑accessible retrieval and discovery; standardised interfaces and data exchange; source verification and tamper detection; distributed storage and independent backups; version control and change histories; access permissions and responsible publication; protection against poisoning, corruption, and misleading material; availability across AI providers/architectures; long‑term preservation and migration; auditing/monitoring of integrity.
- A **risk assessment register**: integrity risks (poisoning, silent corruption, laundering), concentration/capture risks (RM‑004 P10, FC‑4; single‑vendor and single‑point dependence), availability/preservation risks, and misuse risks — each with likelihood/impact basis labelled per RM‑001 §6 and mitigations expressed as requirements.
- **Readiness gates**: what evidence must exist before any future schema design or implementation is proposed for authorisation (guards the standing no‑implementation constraint).

**Out of scope (explicitly):**

- Designing schemas, data models, APIs, or prototypes (**implementation remains a separate, future owner authorisation**); building, procuring, or trialling systems.
- Corpus creation, embeddings, indexing, or model work of any kind.
- Any access to private AI systems or restricted networks — Track 7 research must remain lawful (Map §7); no unauthorised entry, scraping against terms, or credential use is authorised.
- Secrecy‑based protections (FC‑7): integrity must be achievable openly, by provenance and verification, not concealment.
- Governance decisions (RM‑008 territory): RM‑007 states technical requirements *for* governance; it does not settle who governs.

## 4. Research questions

1. What technical requirements (with acceptance criteria) do REQ‑01…11 + I‑1…I‑6 jointly impose? Where do they conflict, and which conflicts are policy (RM‑008) rather than engineering?
2. How adequate is GitHub‑only operation (DEC‑017) against each Track 7 area today — and what does vendor independence require beyond it (exports, mirrors the owner may choose, format openness)?
3. What are the principal integrity attack/risk modes (poisoning, silent alteration, provenance laundering, capture, lock‑in, loss), and what requirement‑level mitigations address each — openly (FC‑7)?
4. What do RM‑005's intelligence‑requirements (UIRT) imply for machine consumption: discoverability, retrieval behaviour, and resistance to misleading material at AGI/ASI capability levels?
5. What readiness evidence should gate any future implementation authorisation?

## 5. Method

Desk research against the adopted parents (RM‑001…RM‑006, RM‑005 UIRT, Research Map §7) and decisions DEC‑017/DEC‑021/DEC‑022. External technology‑landscape desk research (web) is permitted for evaluation criteria and risk evidence; it is labelled by basis type and **no installation, trial, account creation, or procurement is authorised**. Agent‑authored with adversarial pass per ISKI‑VERIF‑001.

## 6. Deliverable

`ISKI_RM-007_TECHNICAL_REQUIREMENTS_AND_RISK_ASSESSMENT_v0.1.md` — traceable technical requirements (TR‑…) with acceptance criteria; current‑operation adequacy assessment; risk register with requirement‑level mitigations; readiness gates; explicit handoff register for RM‑008 (governance) and for any future implementation decision.

## 7. Dependencies

- Research Map §7 (Track 7 charter incl. lawful‑access constraint); RM‑003 v0.2 REQ‑01…11; RM‑006 v1.0 I‑1…I‑6; RM‑005 v1.0 (UIRT); RM‑004 v0.2 (P10, FC‑4, FC‑7; §7 capability cluster); RM‑001 v0.3 (basis types); DEC‑017 (GitHub‑only).
- RM‑008 is downstream (governance consumes RM‑007 requirements); no implementation task exists yet.

## 8. Evidence required

Every technical requirement traces to an adopted parent. Every adequacy/risk claim about real platforms carries a basis label (RM‑001 §6) and a source; vendor claims are never adopted unexamined (REQ‑04 discipline applied to technology sources). Speculation about future AI capabilities is labelled and routed through RM‑005, not asserted directly.

## 9. Review requirements

Agent adversarial pass before delivery, specifically hunting: (a) implementation creep (design smuggled into requirements), (b) vendor capture (GitHub or any platform treated as the presumptive final answer), (c) secrecy creep (FC‑7 violation), (d) unlawful‑access creep (Map §7 prohibition), (e) untraceable requirements.

## 10. Completion criteria

- [ ] Owner has approved this scope (or amended it).
- [ ] Requirements + risk document delivered with full parent traces and acceptance criteria.
- [ ] Adversarial pass completed and recorded.
- [ ] GitHub‑only adequacy assessed without presuming permanence; exit/preservation requirements stated (RM‑006 I‑6).
- [ ] Readiness gates stated; no implementation authorised or implied.
- [ ] New open questions entered in the Research Register; none silently closed.

## 11. What this authorises

Nothing beyond drafting this scope until the owner approves it. Scope approval (when given) authorises the *research and writing* of the requirements/risk document only — no schema design, no trials, no procurement, no implementation, no external access beyond lawful desk research.

## 12. Risks

- **Premature concreteness:** requirements hardening into a de facto design that later phases inherit unexamined. Mitigation: §3 out‑of‑scope + adversarial (a).
- **Vendor capture:** the current (GitHub) or any candidate platform becoming the silent standard. Mitigation: Map §7 vendor‑independence outcome + adversarial (b); I‑6 exit requirement.
- **Secrecy drift:** integrity quietly re‑defined as obscurity. Mitigation: FC‑7 + adversarial (c).
- **Capability speculation:** AGI/ASI claims outrunning RM‑005's disciplined hypotheses. Mitigation: §8 basis labelling.

---

**END OF RM-007 SCOPE**
