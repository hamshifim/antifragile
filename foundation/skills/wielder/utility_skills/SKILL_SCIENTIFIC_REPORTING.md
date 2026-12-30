---
name: scientific-reporting
description: Turn a verified scientific notebook edition into a full report and a shorter digest while preserving evidence, layout and provenance.
---

# Scientific reporting

Start with the approved reader guide, executed notebooks and their evidence receipt. Recover the most recent accepted full report and digest as visual references. Propose changes to the agreed terminology, layout, chart type or scope before applying them. Use [Notebook Guidelines](SKILL_NOTEBOOK_GUIDELINES.md), [Information Presentation](SKILL_INFORMATION_PRESENTATION.md), [Clarity and Concision](SKILL_CLARITY_AND_CONCISION.md) and [Run provenance](../ops_skills/SKILL_RUN_PROVENANCE.md).

## One evidence edition

- Keep the rendering contract in version control. Use the study's report specification for chapter order, inclusion of figures and tables, printable alternatives to interactive controls, and the sources for each digest page. Record outstanding decisions separately. Never promote an unreviewed draft to an approved report.
- Bind both outputs to the same saved edition. Verify source hashes, notebook order, execution and references before rendering. A display change should not rerun analysis. If a result is missing, identify the omission. Never silently substitute an older result or a zero.
- Use the full report as the evidence record. Keep the reader's order, titles, definitions, methods, plots, tables, uncertainty, supporting links and limitations. Remove input code and navigation that only works inside a notebook. Render Mermaid diagrams in place. Preserve the complete values behind interactive tables in verified printable or companion files.
- Derive the digest from that same evidence. Keep the approved visual selection, counts with units and denominators, and the limitations needed to interpret them. Use the original data behind a plot instead of extracting values from PDF text.
- Name the population and measured quantity before interpretation. Define each unfamiliar term where it first matters. Distinguish measurements, estimates, proposed explanations and unresolved questions. Avoid repeating the numbers already visible in a table.

## Delivery checks

Write to a fresh directory. Record the source receipt, specification, renderer versions, output hashes and companion files. Check rendered text, row and figure counts, chapter destinations, citations, page boundaries and clipping. Inspect every page visually, including diagram labels and large tables. Verify any compressed or interactive alternatives against their source. Report omissions and which checks ran. Keep source data, local paths and private identifiers out of distribution unless explicitly in scope.

Apply the project reporting guide for domain-specific decisions. In Culture, bulk plasma RNA uses `biocontext-biochem/explore/transcriptomics/bulk/cfrna/REPORTING.md`.
