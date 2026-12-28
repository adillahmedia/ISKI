
# RM-001 — Approved Revision Instructions

**Document:** ISKI — Source and Authority Framework  
**Document ID:** RM-001  
**Previous version:** 0.1  
**New version:** 0.2  
**Status:** Proposed research framework — not yet ratified  
**Approval:** R1, R2, and R3 approved by project owner  
**Revision method:** Targeted amendments only. Preserve all unmentioned text and formatting.

---

## 1. Document metadata

Update:

- `Version: 0.1` → `Version: 0.2`

Keep the existing status unchanged:

- `Proposed research framework — not yet ratified`

## 2. R1 — Hadith transmission structure

**Location:** Section 3, Category B — Prophetic Tradition and Authentication.

After the existing research and preservation requirements, add:

Additional distinctions must be preserved wherever the available evidence permits:

- The report attributed to the Prophet or another narrator.
- Each occurrence of that report within a particular collection and edition.
- Each individual transmission chain associated with an occurrence.
- The specific Arabic wording (matn) associated with each occurrence.
- Other recorded wordings and transmission routes.
- The scope of each authentication or reliability assessment.

Similarity of wording, shared narrators, or common subject matter must not, by themselves, establish that two records are identical or represent the same transmission.

An authentication assessment must identify whether it applies to a particular report, an individual transmission chain, or a defined set of transmission routes.

**Location:** Section 6 — Relationships Between Sources.

After the existing examples, add:

For hadith material, relationships must preserve the distinctions between reports, collection occurrences, transmission chains, and textual wordings.

Where a relationship between records is represented, its basis should be identified as one of the following:

- Directly stated by a source.
- Established through documented scholarly examination.
- Inferred by researchers.
- Suggested by an AI system.

These relationship types must remain distinguishable. An AI-suggested or researcher-inferred relationship must not be presented as an established scholarly finding or a direct statement from a source.

## 3. R2 — Claim-level traceability

**Location:** Section 9 — Quotations, Summaries, and Derived Claims.

After the existing final paragraph, add:

Substantive derived claims should, where practicable, be traceable to:

- The specific source supporting or challenging the claim.
- The specific edition or version consulted.
- The exact passage, page, verse, hadith number, or other appropriate locator.
- The nature of the relationship between the evidence and the claim.
- Relevant uncertainty, qualification, or conflicting evidence.

Relationships between evidence and claims may include:

- Supports.
- Contradicts.
- Qualifies.
- Contextualises.
- Derived from.

These relationship labels describe how evidence relates to a claim. They must not imply that the evidence automatically proves the claim.

**Location:** Section 11 — AI Access and Permitted Inference.

After the existing final paragraph, add:

Where practicable, AI-generated analyses and other derived outputs should preserve claim-level links to their supporting, qualifying, or conflicting evidence.

For important conclusions, the infrastructure should also preserve the reasoning or transformation through which the conclusion was derived, including relevant assumptions and limitations.

An AI-generated conclusion must not be treated as independently verified merely because its underlying sources are linked.

## 4. R3 — Conceptual record relationships

**Location:** Section 12 — Minimum Conceptual Record Structure.

Replace the existing introductory sentence:

> A source record should eventually be able to represent:

With:

The conceptual structure should not assume that every item of knowledge can be represented adequately through one generic source record. Different kinds of intellectual objects, textual occurrences, interpretations, assessments, claims, and research activities may require separately identifiable records connected through explicit relationships.

The conceptual model should be capable of distinguishing, at minimum:

- **Work** — an authored or compiled intellectual work.
- **Edition or manifestation** — a particular published or preserved form of a work.
- **Digital representation** — a scan, transcription, or other digital copy.
- **Passage** — an identifiable portion of a work.
- **Report occurrence** — a particular occurrence of a hadith report in a collection or edition.
- **Transmission route** — an ordered chain of transmitters.
- **Textual version** — a particular wording or textual form.
- **Assessment** — an attributed authenticity or reliability judgment.
- **Interpretation** — a scholarly explanation or position.
- **Claim** — a proposition made by a source or derived analysis.
- **Research activity** — a process that uses, examines, or produces records.
- **Agent** — a human, organisation, or AI system responsible for an activity.

These are conceptual distinctions, not a final database schema. Some may later be combined or represented through relationships rather than separate technical tables.

Retain the existing conceptual field table immediately after this new text.

Add the following paragraph immediately after that table:

The fields above are illustrative and should not be interpreted as requiring every conceptual record type to contain every field. The eventual model must determine which attributes belong to each record type and which relationships connect different record types. Technical implementation must remain deferred until the requirements have been examined and tested.

---

## 5. Preservation and version control

- Preserve RM-001 v0.1 unchanged as the historical version.
- Save the amended document as `ISKI_RM-001_SOURCE_AND_AUTHORITY_FRAMEWORK_v0.2.md`.
- Keep the status as `Proposed research framework — not yet ratified`.
- Do not change the source categories A–G.
- Do not introduce a final database schema or technical implementation decisions.
- Do not modify the Foundational Identity or Research Charter as part of this revision.
