---
name: information-presentation
description: Present scientific evidence clearly in notebooks and Pattern Walker titles, explanations, tables, legends and navigation. Use when readers need to understand a result without reconstructing the agent's context.
---

# Information Presentation

Use [Clarity and Concision](SKILL_CLARITY_AND_CONCISION.md) for the opening.
Keep the measured result separate from its interpretation.

When a tool estimates something indirectly, give a concrete example of how
an observation becomes a number. Explain what a threshold selects and what
conclusion the evidence warrants. Check whether a newcomer could explain
one row in their own words.

For dataset descriptions and interactive explanations, see [Dataset Explanation](SKILL_DATASET_EXPLANATION.md).

Introduce the observation before asking what might explain it. Name both quantities and the direction of change so a reader can follow the question without earlier conversation. Size alone establishes neither statistical significance nor a departure from typical variation.

## Answer a follow-up with the evidence in view

For a review of an earlier analysis, introduce the study material, the original
measurement, who asked the follow-up and what decision it could inform. Say
what the available evidence can answer and what context is still missing.

Use numbered questions when readers will discuss answers individually. Keep
each answer together in this order:

1. Ask the question in the reader’s terms and give the direct finding.
2. When a pattern matters, place a small legible plot beside the answer. Name
   the unit, denominator, comparison and how to read the marks. Use text alone
   for untested questions. Keep exact tables and methods in supporting evidence.
3. Explain what the observation means for the decision and what it cannot
   establish. For a trade-off, show how the outcome changes with the resource,
   highlight a concrete choice and label estimates. Distinguish usage from
   financial cost unless an applicable price is known.

Follow the answers with specific requests for missing records, measurements
or decisions. Connect each request to the uncertainty it would resolve.
Check the compact view at reading size and reconcile it to the detailed data.

## Reuse before redesign

Inspect existing views, evaluation notebooks, shared renderers and source artifacts
before creating another presentation. When the operator mentions an existing
notebook family, locate and read it. Reuse compatible components; explain any
scientific-contract mismatch. Do not replace a requested view with a nearby,
easier computation or silently narrow the population, dimensions or history.

## Explain from the question down

- Include only context that changes how to read the result in the opening.
  Keep supporting details available below. Relevant context can include biological material,
  measured versus inferred representation, model and its training populations
  (or explicitly no model), preprocessing/harmonization, cohorts and their roles,
  and consequential sampling or feature restrictions. Distinguish populations
  used for fitting, normalization/reference, testing and display-only context.
  A cohort appearing in a plot does not explain its role in the analysis.
- Extract this context from the actual artifact lineage and computation, not
  from the investigation's name or remembered history. Reusing a preparation
  does not imply reusing its model or representation. Explain inherited labels
  such as “reference” or “held-out” when they no longer describe the current task.
- Surface consequential changes of model, representation or population before
  execution, not only in the final notebook. On revisiting, put the few facts
  needed to regain orientation first; keep hashes and detailed lineage below.
- Give a short reading route when an investigation has several parts:
  question → comparison → measurement → finding → interpretation →
  next test. This is a reasoning order, not a mandatory set of headings.
  State the biological material and scope before discussing its implications.
- State the question, what was measured, and how to read the view, in that order.
- Introduce an experiment before referring to its results: what population and
  inputs it used, what it tried to predict or compare, how it was evaluated, and
  why it belongs here. “The previous prediction” or “as discussed” is not context
  for a new reader. Links provide depth; they do not replace this local introduction.
- Make a compressed heading readable with its table. Replace “Half at ≥5”
  with “How many genes have at least half their exon bases covered?” and
  label the row “At least 5 fragments per base”. The number in each sample
  column counts genes. Introduce the technical terms beside their meanings
  when useful — fragments covering one base (depth) and the fraction of
  bases reaching that depth (breadth).
- Define a short term once, then use it consistently in titles, axes and prose.
  For example, define **Healthy Center** as the mean expression vector of the
  training healthy reference in the stated sex/cell-type group. Say whether cells
  or donors receive equal weight. Explain that distance to this center is a
  heuristic; it is not the only possible description of health.
- Always answer “distance from what?”, “fraction of whom?”, “in which space?”
  and “which groups were used to fit versus evaluate?” when those apply.
- Define split and fold locally: a split assigns donors to training/validation/
  evaluation; a fold repeats an explicitly described assignment. Folds are not
  cell types unless the method actually defines them that way.
- For every share, percentage or ratio, name the denominator and its scope. When comparing two percentages, explain what each total counts.
- Expand acronyms in parentheses immediately after their first use in each
  independently readable block. Explain what the term means in context.
  For example, “TPM (transcripts per million) adjusts for transcript length
  and expresses abundance relative to the whole library.” Keep equations
  and implementation detail available below the essential explanation.
- Disambiguate terms that invite a wrong mental model: a baseline predictor is
  not a healthy reference; a gene present in the matrix is not necessarily
  detected in cells; an expression signature is not direct pathway activity.
  Define only distinctions relevant to this investigation, not a textbook glossary.
- Explain metrics operationally: what is compared, how the score is constructed,
  its units, which direction is better, and a useful anchor. For example, an
  average category error of 1 means one category away; AUC 0.5 means chance
  ranking, not 50% diagnostic accuracy. Identify what uncertainty bars vary over.
- A cumulative donor fraction counts donors at or below the horizontal value;
  it does not add distances. State this beside a cumulative plot.

## Overview, then detail

Show the whole available scope before a selected example or close-up: all epochs
before a late window, all relevant cohorts/folds before a representative donor.
If history is incomplete, show coverage and the missing interval prominently.
Never interpolate missing evidence or call a retained tail the complete run.

Prefer a readable plot or small human-labelled table before raw metric dumps.
Use meaningful rounding and units; put IDs, hashes, machine column names and
fine-grained diagnostics in secondary detail. Preserve access to that detail.
Choose side-by-side views when comparison is the reader's task. Do not imply
that an average or distance magnitude retains full-vector direction or shape.

Before a prediction result, make the label meanings, independent donor counts
and missing labels visible. Compare the baseline and added features on matched
evaluation evidence; a strong combined score alone does not show added value.
Label existing results, proposed features and uncomputed views distinctly so a
candidate table cannot be mistaken for measured evidence.

Do not avoid an informative unfamiliar visualization because it needs explanation.
Introduce what one mark means and walk through one reading operation, then let
the figure carry the detail. Keep the explanation adjacent and reuse its short
terms in the title and axes. Simplicity should reduce reading effort, not erase
distributional information or change the scientific question.

## Check the evidence behind the explanation

For parallel analyses, trace each branch to its input and reconcile its
own totals. Subtracting one branch’s output from another can invent losses.
Count distinct observations when records repeat. Separate exclusions,
ambiguous matches and unexplained gaps. State any rules applied to an
external reference. Distinguish model estimates from evidence that
identifies a particular candidate.

Summarize each sample before comparing samples. A claim that a value is
unusual needs an appropriate reference population. Tie an open question
to the observation that prompted it and the evidence that could resolve it.

## Describe separately from interpreting

Beside each view explain its unit (cell, donor, voxel), axes, reference, colors,
aggregation, and scope. Then give a direct evidence-backed interpretation in the
medium's interpretation section. Lead with what is observed, followed by the
specific limitation that affects that conclusion. Avoid repetitive apologetic
prefaces and lists of claims nobody made. A negative finding is still a result;
missing evidence is not a negative finding.

## Medium-specific use

**Notebooks:** follow the notebook skill's compute → explain → display structure.
Hand off executed outputs when feasible; say exactly what could not be executed.
Inspect the rendered figures and tables, not only successful cell execution.
Do not create companion scripts just to edit notebooks; reusable calculations
belong in the owning library and presentation can remain notebook-native.

**Pattern Walker:** titles identify the phenomenon; subtitles identify the
cohorts/studies and representation. Info entries explain the method and reference.
Keep density, cohort composition, brightness and opacity meanings distinct and
explain each active channel in its legend. A 3-PC projection is not full-space
occupancy: expose retained variance and voxel resolution where relevant. Make
collection hierarchy, current location and scene identity visible so readers
can find the view again. Labels come from domain metadata, not generic-client
hardcoding. Preserve navigation state while changing independent controls.

## Durable handoff

Store result-specific interpretation, artifact selectors and notebook lineage
beside the investigation. Keep reusable presentation principles here, linked
from notebook and Pattern Walker skills. Do not rely on conversation summaries
or copy transient results into this skill. An entry review should link to deeper
methods and precedents, explaining what transfers and what differs rather than
forcing the reader to reconstruct the history. End with what is known and the
next discriminating test, not a recap of the conversation.

Before handing off, ask: could a reader returning after a month explain the
question, what one mark means, the comparison/reference, the observed finding
and what remains uncomputed, and find the source without reopening the chat?
