---
description: Reuse and improve notebook templates, then publish readable experiment copies alongside frozen evidence.
---

# Antifragile Notebook Template Evolution

## Choose the owner

- **Codebase.** Inventory nearby templates, renderers, scripts and experiment copies. Reuse the closest match in question, units, representation and evidence. Promote reusable improvements into the template or shared code. Keep a distinct variant when the evidence or question differs, and preserve useful earlier views.
- **[External project](../architecture_skills/SKILL_EXTERNAL_PROJECTS.md).** Keep job choices, inputs and research assumptions in versioned project HOCON in the configured bucket. Select by key in context and capture the project revision in resolved configuration.
- **Dataset.** Materialize a copy under the experiment key with selectors, labels, findings and resolved explanations. Keep cell structure aligned. Record the template revision, evidence keys, pipeline revision and original resolved configuration. Preserve historical receipts when reviewing older results.

## Explain the evidence

Apply [Dataset Explanation](SKILL_DATASET_EXPLANATION.md). Open with the subject, question, sources, scale and unit of observation. For multi-stage work, show a compact Mermaid DAG of the actual run, including branches, and a plain-language reading path. Offer reusable definitions through an expandable glossary.

Compute, explain, display. Expand acronyms in parentheses on first use in every block, including terms in the output it introduces. Immediately before a table or figure, explain its units, categories, denominator and encodings. Distinguish rejected observations, ambiguous evidence and eligibility for a particular estimate. Reconcile mutually exclusive outcomes against their input. Check whether records can repeat an observation before combining counts.

For parallel analyses, start each branch at its shared input. Reconcile its own eligibility rules, exclusions and totals before showing estimates. Never subtract sibling outputs to infer losses. Verify warnings against distinct observations, label unexplained gaps, and separate model allocations from evidence that distinguishes candidates. Identify any local rules applied to external references.

Summarize each sample in plain language. When useful, follow with **Observed differences**. Name the measurements, direction and denominator. Reserve claims about unusual values for an adequate, comparable reference population. Introduce each open question with the observation that motivates it. Distinguish hypotheses from findings and name the evidence needed to test them.

Keep observations separate from interpretation. Identify cohort roles, support thresholds, exclusions and uncertainty. Preserve missing evidence. Keep scientific selection, preparation, scoring and permutations upstream.

## Verify the copy

Rematerialize after template changes. Follow [Notebook Guidelines](SKILL_NOTEBOOK_GUIDELINES.md) for form and conversion, including existing script-first workflows. Execute from a fresh kernel against real evidence when available. Inspect the rendered outputs, links, units and lineage before replacing a prior copy.

For local Windows delivery, use [VS Code on WSL](SKILL_NOTEBOOK_GUIDELINES.md#vs-code-on-wsl) to open the executed dataset copy.

## Parameterized views

Zero dimensions mean pooled evidence. Otherwise each selected bin is one explicit conjunction. Avoid implicit Cartesian products. Match stratification to the measurement itself. A stratified donor summary cannot turn pooled cell distances into bin-specific distances.

Keep one report per selected bin. For larger families use `centroid_displacement/bins/bins_0001/`, `bins_0002/` and so on. Record dimensions, values, continuous boundaries, missingness, donor and cell support, representation, centroid definition and evidence lineage in `bins.md` beside them.

Domain skills own the scientific contract. Consult `SKILL_ANTIFRAGILE_EVOLUTION.md` for recurring architectural failures.
