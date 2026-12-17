# IM Research Radar

A monthly literature-monitoring project for research on Informational Monism and related topics.

**Status:** project description and initial scope; the bot is not implemented yet.

## Goal

On the 15th of each month, identify newly published or online-first articles in a curated set of 10–15 scholarly journals and map them to 15 research themes. The search window should begin after the previous successful run, with duplicate records reconciled by DOI where possible.

The radar is a discovery and review aid, not a substitute for reading papers or evaluating their scientific merit.

## Candidate journals

This is a starting list to review, not a final ranking:

- *British Journal for the Philosophy of Science*
- *Philosophy of Science*
- *Studies in History and Philosophy of Science*
- *Foundations of Physics*
- *Synthese*
- *Nature Physics*
- *Physical Review Letters*
- *Physical Review D*
- *Journal of Cosmology and Astroparticle Physics*
- *npj Quantum Information*
- *Neuroscience of Consciousness*
- *Bioinformatics*
- *PLOS Computational Biology*
- *Nature Machine Intelligence*
- *Nature*

## Research themes

1. Information ontology
2. Informational Monism and neutral monism
3. Philosophy of physics and scientific realism
4. Quantum foundations and measurement
5. Quantum Gravity
6. Quantum Geometry and Fields
7. Quantum Information and Entanglement
8. Cosmology
9. Black holes and the information paradox
10. Philosophy of Mind
11. Memory and cognition
12. Agency
13. Systems biology and biological information
14. AI/AGI and ethics
15. Philosophy of Time

Search should use English keywords and relevant synonyms, not only exact theme labels. The topic vocabulary is intended to be reviewed and refined by the author.

## Planned monthly report

Each result should include, where available:

- title, authors, journal, article type, and online/publication date;
- DOI and a stable source link;
- abstract or a clearly labelled summary based on the abstract;
- matched research themes and a short explanation grounded in the title/abstract;
- retrieval source and date, plus a note when metadata or abstract information is missing.

The report may be published as Markdown, with a CSV or BibTeX bibliography for reuse. Ambiguous topic matches should be marked for human review rather than presented as certain conclusions.

## Sources and limitations

Prefer publisher feeds and public scholarly metadata services (for example Crossref, OpenAlex, and PubMed where applicable). Record coverage gaps when a journal does not expose a usable feed or sufficient metadata. Do not bypass access controls or imply that a paper's full text was reviewed when only its abstract was available.

## Initial milestones

1. Confirm the journal list, search vocabulary, and article types to include.
2. Test retrieval and deduplication on a small recent date range.
3. Generate a first reviewable monthly digest and exportable bibliography.
4. Schedule the recurring run for the 15th after coverage and output quality are reviewed.
