---
name: scientific-reporting
description: Turn a verified scientific notebook edition into a full report and a shorter digest while preserving evidence, layout and provenance.
---

# Scientific reporting

## Suggested editorial approach

A useful starting point is **reviewed notebooks → full report → digest**. The audience and the author’s preferences can change how much to carry forward.

- **Notebooks.** Consider keeping the analysis, definitions, figures and explanations together here. Improving an explanation at its source makes it easier to reuse.
- **Full report.** Try selecting the material a reader needs in notebook order. Code, navigation and exploratory controls can usually stay in the notebooks. A linked companion table can preserve the detail behind an interactive view.
- **Digest.** Start with the approved full report. Invite the author to choose pages, charts or individual passages. If a chart needs a definition, denominator or caveat from a different page, consider carrying it along. An extra page may serve readers better than smaller labels.

A shared renderer can keep typography, colours, tables and diagrams consistent. Consider saving the selection alongside the project in version control, using section names or figure labels so page numbers can change. Automation can reproduce those choices. When a shorter explanation, a new example or a different chart might help, a side-by-side preview gives the author a chance to weigh in.

## Evidence and review

For a first-time reader, it often helps to name the population and measured quantity before interpreting the results. Distinguish observations, estimates, possible explanations and open questions.

For reproducibility, consider recording the source edition, selection, renderer versions, file hashes and companion files. Comparing the rendered figures and measurements with their sources can catch drift. A visual pass can catch broken page boundaries, clipped diagrams and unreadable tables. Other useful checks include links, chapter destinations and whether the shorter version still supports its conclusions.

Keep approval status and missing results explicit. Never silently substitute an older result or a zero. Keep private identifiers, local paths and source data out of distribution unless explicitly in scope.

## Related guidance

Use [Notebook Guidelines](SKILL_NOTEBOOK_GUIDELINES.md), [Information Presentation](SKILL_INFORMATION_PRESENTATION.md), [Clarity and Concision](SKILL_CLARITY_AND_CONCISION.md) and [Run provenance](../ops_skills/SKILL_RUN_PROVENANCE.md).

For the plasma RNA example, see `biocontext-biochem/explore/transcriptomics/bulk/cfrna/REPORTING.md`. Study-specific selections live with the project.
