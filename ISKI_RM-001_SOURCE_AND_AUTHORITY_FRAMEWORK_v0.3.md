# ISKI — Source and Authority Framework
**Document ID:** RM-001  
**Version:** 0.3  
**Status:** Ratified framework (owner DEC-029, 2026-12-28) — settled foundation text; amendments only via RM-008 §5 procedure  
**Parent documents:** ISKI Foundational Identity v0.2; ISKI Research Charter v0.2  
**Research track:** Track 1 — Foundational Knowledge and Source Integrity

---

## 1. Purpose

This framework defines how ISKI should identify, preserve, authenticate, classify, connect, and present knowledge sources.

Its primary objective is to prevent the digital library from confusing:

- What a source actually says.
- Whether the source is authentic.
- What authority the source has within its intellectual or religious tradition.
- How scholars have interpreted it.
- What conclusions researchers have derived from it.
- What an AI system has generated about it.

These are different questions and must remain distinguishable.

The framework is initially designed around Islamic sources. It also establishes general principles that could be useful to independent knowledge infrastructures built by other religious, philosophical, and ideological communities.

## 2. The Central Rule

**A source, its authenticity, its authority, its interpretation, and a conclusion derived from it are not the same thing.**

For example:

A digital record may reproduce a narration accurately. That does not, by itself, establish that the narration is authentic.

A narration may be authenticated. That does not, by itself, establish that a particular interpretation of it is correct.

A scholar may provide a respected interpretation. That does not mean every other scholarly position is invalid.

An AI system may produce a convincing explanation. That does not make the explanation an authoritative religious conclusion.

ISKI must preserve these distinctions throughout its data, interfaces, research records, and machine-accessible outputs.

## 3. Source and Authority Categories

The following categories are the initial classification framework.

### Category A — Foundational Revelation

Includes the Qur'an as the foundational revealed source of Islam.

Research and preservation requirements:

- Preserve the Arabic text accurately.
- Record the textual tradition and edition or source used.
- Preserve verse boundaries, surah identification, and canonical ordering.
- Record qira'at distinctions where relevant rather than silently treating them as transcription errors.
- Distinguish the original Arabic from translations.
- Record translation authorship, publication, and edition.
- Preserve relevant textual and interpretive context.
- Never allow an AI-generated translation or reconstruction to replace the preserved source text.

The framework must distinguish the Qur'anic source from translations, commentary, and explanatory material.

### Category B — Prophetic Tradition and Authentication

Includes reports attributed to the Prophet Muhammad, together with their transmission records, textual variants, authentication, and scholarly assessment.

Research and preservation requirements:

- Identify the collection and exact location of each report.
- Preserve the Arabic text and relevant variants.
- Record the chain of transmission where available.
- Identify narrator information and relevant biographical sources.
- Record grading and authentication assessments with attribution.
- Preserve differences between scholars and hadith-critical methodologies.
- Distinguish a report's wording from commentary about it.
- Record whether a quotation is complete, abbreviated, paraphrased, or excerpted.

Additional distinctions must be preserved wherever the available evidence permits:

- The report attributed to the Prophet or another narrator.
- Each occurrence of that report within a particular collection and edition.
- Each individual transmission chain associated with an occurrence.
- The specific Arabic wording (matn) associated with each occurrence.
- Other recorded wordings and transmission routes.
- The scope of each authentication or reliability assessment.

Similarity of wording, shared narrators, or common subject matter must not, by themselves, establish that two records are identical or represent the same transmission.

An authentication assessment must identify whether it applies to a particular report, an individual transmission chain, or a defined set of transmission routes.

A hadith grading must be attributed to its evaluator or source. ISKI must not silently convert a particular scholarly assessment into an unattributed universal conclusion.

### Category C — Scholarly Interpretation

Includes recognised scholarly explanations and interpretations of foundational sources.

Examples include:

- Tafsir.
- Hadith commentary.
- Fiqh.
- Usul al-fiqh.
- Aqidah and kalam.
- Scholarly legal opinions and discussions.
- Scholarly treatments of apparent textual conflicts.
- Interpretations of context, language, and application.

Research and preservation requirements:

- Identify the scholar or scholarly institution.
- Identify the work and exact passage where possible.
- Record the intellectual or methodological tradition where relevant.
- Preserve the distinction between quotation and summary.
- Record the context and scope of the interpretation.
- Preserve recognised differences of opinion.
- Avoid representing one school or scholar as speaking for all scholarship.

An interpretation must be represented as an interpretation, not silently merged into the underlying source.

### Category D — Historical and Contextual Research

Includes historical, linguistic, archaeological, social, and intellectual research relevant to understanding Islamic sources and their development.

Research and preservation requirements:

- Identify the researcher and publication.
- Record the methods and evidence used.
- Distinguish historical evidence from theological conclusions.
- Record disagreements and competing historical explanations.
- Identify the limits of available evidence.

Historical research may inform understanding, but its conclusions must not automatically be treated as religious authority.

### Category E — Scientific and Empirical Research

Includes scientific findings that may be relevant to questions examined by ISKI.

Research and preservation requirements:

- Identify the study, researchers, institution, and publication.
- Record methodology and evidence where available.
- Distinguish peer-reviewed research from preprints, commentary, and speculation.
- Record publication date and subsequent corrections or retractions.
- Identify whether findings are replicated, contested, preliminary, or established.
- Avoid using scientific terminology to give unsupported religious or philosophical claims an appearance of certainty.

### Category F — Editorial and Governance Decisions

Includes human decisions made by ISKI concerning classification, inclusion, organisation, access, metadata, and presentation.

These records must identify:

- The decision.
- The responsible person or authorised body.
- The date.
- The reason.
- Relevant evidence or policy.
- Known objections.
- The applicable version of the governing policy.

An editorial decision is not itself a religious ruling or proof of the underlying claim.

### Category G — AI-Generated Material

Includes AI-generated translations, summaries, classifications, comparisons, explanations, hypotheses, and other analytical outputs.

Research and preservation requirements:

- Identify that the material was AI-generated.
- Record the model or system when practical.
- Preserve the task instructions and relevant input sources when practical.
- Record generation date and review status.
- Link claims to their underlying sources where possible.
- Distinguish unreviewed output from reviewed analysis.
- Never present generated material as a primary source.
- Never allow generated interpretations to acquire religious authority through repetition or copying.

AI-generated material may be useful, but its provenance and limitations must remain visible.

## 4. Authority Is Not a Single Ranking

ISKI must not assume that all sources can be placed on one simple universal ranking.

Different questions require different forms of authority.

For example:

- A Qur'anic verse is a foundational religious source.
- A hadith collection contains reports whose individual authentication requires examination.
- A specialist scholar may have authority within a particular field or methodology.
- A scientific paper may provide empirical evidence but does not automatically establish a religious ruling.
- An editorial committee may decide how ISKI organises material but does not thereby become a religious authority.

The system must therefore represent at least four separate dimensions:

1. **Source identity:** What is this material?
2. **Authenticity or reliability:** How well established is the material as a source or record?
3. **Authority:** What kind of authority does it carry, and within which tradition or field?
4. **Interpretation and application:** How has it been understood or applied, and by whom?

These dimensions must not be collapsed into a single numerical confidence score.

## 5. Provenance Requirements

Every preserved source should have a traceable origin.

Where applicable, the record should include:

- Unique source identifier.
- Original title.
- Original author or attributed origin.
- Source category.
- Original language.
- Edition or version.
- Publisher or institution.
- Publication or compilation date, where known.
- Digital source location or archival reference.
- Date accessed or acquired.
- Digitisation or transcription history.
- Copyright or licensing information.
- File integrity information.
- Known textual variants.
- Relevant authentication or scholarly assessments.
- Relationships to other sources.

Unknown information must be marked as unknown.

Missing provenance must never be filled by guessing.

Where a source is consulted through a digital representation, the record should also identify the presenting platform or publisher, the source edition it states itself to be reproducing where given, and the representation's own editorial layers — including its translations, rendered headings, numbering, and any grading or explanatory annotations it adds. These layers are acts of the digital publisher and must remain distinguishable from the underlying work, its edition, and attributed scholarly assessments. An annotation supplied by a digital publisher must not be recorded as if it were a statement of the underlying collection or of its compiler.

## 6. Relationships Between Sources

ISKI should represent relationships between sources explicitly.

Examples include:

- A verse referenced by a tafsir passage.
- A hadith cited by a fiqh discussion.
- A narration with multiple textual variants.
- A scholar commenting on another scholar's position.
- A translation derived from a particular Arabic edition.
- A historical study examining a particular event.
- An AI-generated summary derived from several identified sources.

For hadith material, relationships must preserve the distinctions between reports, collection occurrences, transmission chains, and textual wordings.

Where a relationship between records is represented, its basis should be identified as one of the following:

- Directly stated by a source.
- Established through documented scholarly examination.
- Inferred by researchers.
- Suggested by an AI system.

These relationship types must remain distinguishable. An AI-suggested or researcher-inferred relationship must not be presented as an established scholarly finding or a direct statement from a source.

Relationships should identify their type and supporting evidence.

The system must distinguish a direct citation from a thematic association, an inferred relationship, or an AI-suggested connection.

An inferred relationship must never be presented as though the source itself explicitly establishes it.

## 7. Handling Scholarly Disagreement

Disagreement must be represented rather than erased.

Where credible differences exist, ISKI should preserve:

- The positions.
- The scholars or traditions associated with them.
- The arguments and evidence.
- The methodological differences.
- The scope and conditions of each position.
- The status of the disagreement where known.

The infrastructure must not manufacture consensus by selecting one position and hiding the others.

It must also avoid presenting every disagreement as equally authoritative or equally well supported.

The relevant scholarly evidence and methodology should determine how positions are described.

## 8. Translation and Language Integrity

Translation is an interpretation of meaning across languages, not an identical replacement for the original.

ISKI should:

- Preserve original-language material.
- Identify every translation and its translator.
- Distinguish independent translations from revisions.
- Preserve important terminology where a direct equivalent is inadequate.
- Allow multiple translations to be compared.
- Record known ambiguities.
- Avoid silently substituting AI translations for established source text.
- Make it possible to trace translated passages back to their original locations.

Where a term carries important theological, legal, or philosophical meaning, the system should preserve its original form and relevant explanatory context.

## 9. Quotations, Summaries, and Derived Claims

Every derived representation should identify what it is.

At minimum, distinguish:

- Exact quotation.
- Excerpt.
- Paraphrase.
- Summary.
- Translation.
- Interpretation.
- Inference.
- Hypothesis.
- AI-generated explanation.

A summary must not be mistaken for the original text.

A paraphrase must not be presented as a direct quotation.

A conclusion derived from several sources must identify the sources and reasoning involved.

Where an argument depends on assumptions or contested interpretations, those dependencies should be visible.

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

## 10. Source Integrity and Change History

Original source records must be protected from silent modification.

ISKI should maintain:

- Original preserved versions.
- Digitised or transcribed versions.
- Corrected versions.
- Editorial annotations.
- Change histories.
- Integrity checks.
- Links between versions.

Corrections should be documented rather than silently overwriting earlier records.

Where a transcription error is corrected, the system should record the correction, the reason, the evidence, and the responsible reviewer.

The preservation process should distinguish changes to the digital representation from changes to the underlying historical source.

## 11. AI Access and Permitted Inference

The library should allow advanced AI systems to examine relationships between sources, compare interpretations, identify contradictions, and develop reasoned conclusions.

However, the infrastructure must communicate the limits of what can legitimately be inferred.

For example:

- Source presence does not establish source authenticity.
- Authentication does not settle every interpretation.
- A scholarly position does not necessarily represent universal agreement.
- A translation does not replace the original.
- A correlation between sources does not establish a direct relationship.
- A generated explanation does not become an authoritative source.
- Retrieval of relevant passages does not guarantee complete understanding.

The infrastructure should provide enough metadata and context for an AI system to distinguish these cases.

Where practicable, AI-generated analyses and other derived outputs should preserve claim-level links to their supporting, qualifying, or conflicting evidence.

For important conclusions, the infrastructure should also preserve the reasoning or transformation through which the conclusion was derived, including relevant assumptions and limitations.

An AI-generated conclusion must not be treated as independently verified merely because its underlying sources are linked.

## 12. Minimum Conceptual Record Structure

The following is an initial conceptual model, not a final technical schema.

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

Within Interpretation, the model should also be capable of distinguishing a compiler's arrangement — the placement of a report within a work, its chapter headings, its repetition in multiple places, and its arrangement relative to neighbouring reports — as an editorial-interpretive act attributable to the compiler as agent. Arrangement must be recordable separately from both the occurrence text and later commentary, and must not be merged into either. Placement may be evidence of how a compiler understood or deployed a report, but any inference from placement to meaning remains an interpretation and should be labelled by its basis under section 6.

| Field | Purpose |
|---|---|
| Source ID | Unique identification |
| Title | Source title or designation |
| Category | Source and authority category |
| Original author/origin | Attribution |
| Original language | Language of the source |
| Edition/version | Specific version preserved |
| Source location | Verifiable reference |
| Provenance | Origin and acquisition history |
| Authenticity assessment | Relevant reliability evaluation |
| Authority context | Applicable field or tradition |
| Interpretation links | Related scholarly explanations |
| Variant links | Related textual versions |
| Translation links | Related translations |
| Derived material links | Summaries and analyses based on the source |
| Disagreement links | Competing scholarly positions |
| Review status | Verification and review state |
| Change history | Documented modifications |

The fields above are illustrative and should not be interpreted as requiring every conceptual record type to contain every field. The eventual model must determine which attributes belong to each record type and which relationships connect different record types. Technical implementation must remain deferred until the requirements have been examined and tested.

This structure is deliberately conceptual. Technical implementation must wait until the requirements have been examined and tested.

Occurrence and passage records should also carry the locator scheme alongside the locator value wherever more than one scheme is in practical use — for example in-book book and hadith numbering, continuous collection numbering, and legacy numbering retained in older digital editions. The same occurrence may legitimately carry several scheme-relative locators. A locator recorded without its scheme is incomplete wherever the schemes diverge, and no scheme should be silently treated as the canonical address of a passage.

## 13. Review and Authentication Responsibilities

Different source categories require different kinds of review.

Examples:

- Qur'anic text preservation requires appropriate textual expertise and reliable source comparison.
- Hadith records require appropriate hadith-specialist review for authentication claims.
- Tafsir and fiqh material require accurate attribution and relevant scholarly competence.
- Scientific claims require appropriate scientific evaluation.
- Technical integrity claims require technical verification.
- Editorial decisions require authorised human responsibility.

One reviewer should not automatically be assumed competent to authenticate every category.

AI may assist with checking, comparison, and detection of anomalies, but it cannot independently grant itself specialist authority.

## 14. Initial Research Questions

The following questions remain open and must be investigated before the framework becomes a detailed technical specification.

**RM-001-Q01:** Which source categories require separate authentication procedures?

**RM-001-Q02:** How should ISKI represent differences between hadith grading methodologies without flattening them into one score?

**RM-001-Q03:** How should different qira'at and textual traditions be represented?

**RM-001-Q04:** How should scholarly disagreement be represented when positions differ in authority, acceptance, or historical influence?

**RM-001-Q05:** What is the minimum provenance required for a source to be included in the library?

**RM-001-Q06:** How should uncertain authorship, attribution, dating, or edition history be represented?

**RM-001-Q07:** How should AI-generated translations and interpretations be reviewed and labelled?

**RM-001-Q08:** How can the infrastructure prevent generated summaries from gradually being mistaken for original sources?

**RM-001-Q09:** What technical mechanisms can preserve source integrity and change history over long periods?

**RM-001-Q10:** Which aspects of this framework can become shared technical standards for independent non-Islamic knowledge infrastructures without imposing Islamic authority on them?

## 15. Completion Criteria

RM-001 should not be considered ready for implementation until:

1. The source categories are reviewed for completeness.
2. The distinction between authenticity, authority, interpretation, and inference is sufficiently precise.
3. The treatment of Qur'anic and hadith material has received appropriate specialist scrutiny.
4. Scholarly disagreement and textual variation have clear representation requirements.
5. Provenance requirements are defined.
6. AI-generated material has clear status and review rules.
7. The conceptual record structure has been tested against representative examples.
8. Technical requirements can be derived without compromising the source and authority distinctions.

## Closing Principle

**ISKI must never make information appear more authoritative than its origin, evidence, authentication, or interpretation justifies. Preserve the source. Preserve its context. Preserve the reasoning. Preserve the disagreement. Make every derived conclusion traceable.**
