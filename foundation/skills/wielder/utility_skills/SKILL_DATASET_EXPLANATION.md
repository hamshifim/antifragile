---
description: Strongly recommended when describing a domain, dataset, plot or interactive scene for people or agents. Use to plan a concise opening and progressively reveal sources, methods and interpretation.
---

# Dataset explanation

The data owns its explanation. Put the meaning, purpose and evidence with the
dataset so a new reader can understand it after the original software has gone.

Use [Clarity and Concision](SKILL_CLARITY_AND_CONCISION.md) for wording
and [Information Presentation](SKILL_INFORMATION_PRESENTATION.md) for evidence.
Make the comparison and unit visible before a reader opens a tooltip.

## Introduce a domain in two layers

Start with the enduring question that connects the datasets. Name the phenomena
and the scales at which people study them. A newcomer should be able to tell
what belongs in this domain even as the catalog changes.

Follow with the current emphasis. Name the populations, observations and methods
a visitor can explore today. Draw this from the catalog as a whole and revisit
it as coverage changes. Give the domain its own introduction so switching the
default dataset leaves the scope intact.

Use a few expandable questions to connect the motivation to specific available
comparisons. Distinguish direct measurements from mechanisms the observations
might suggest. For instance, gene expression can be studied in cells, tissues
and whole organisms even when today's catalog focuses on blood immune cells.

Check both layers against the map preview, information panel and agent response.
Can readers tell what the domain covers and what they can actually open?

For follow-up questions, pair the direct answer with a small visual when
it explains the result. Use the [question and evidence pattern](SKILL_INFORMATION_PRESENTATION.md#answer-a-follow-up-with-the-evidence-in-view)
to separate observations, interpretations and requests for missing information.

## Seven questions for the author

Use these as prompts for judgment. Choose the order, emphasis and depth that
serve this audience. A single sentence can answer several. There is no required
section count, field list or publication gate.

1. **What am I looking at?** Name the dataset and the unit behind a point,
   row or edge. Explain consequential axes, encodings and units.
2. **Why was this created?** Recover the original question and intended use.
   Distinguish that intent from a later analyst's question.
3. **Where did it come from?** Identify source data, populations, acquisition
   and selection. Make it easy to inspect an original source.
4. **How was it produced?** Trace the transformations that change meaning.
   Explain the choice of algorithm, its inputs and what it retains or loses.
5. **What does it reveal?** Describe what a reader can observe or measure.
6. **What does it mean?** Attribute the interpretation. Place uncertainty and
   plausible alternatives beside the conclusion they qualify.
7. **What else is related?** Offer a useful comparison, next view or evidence
   trail. Say what connects them and what makes the comparison meaningful.

## Give the reader a way in

Lead with the datasets and a concrete reason to look. Keep the opening small
enough to remember while inspecting the view. Introduce a caveat when it changes
how someone reads a claim. Preserve critical qualifications even in a short view.
If the original intent is unknown, leave it open rather than reconstructing it
from the result.

Make important terms, sources and transformations clickable where possible.
Offer a short definition, then the role in this dataset, then deeper evidence.
Let people expand one idea without losing their place. A text-only reader can
follow the same named references. Keep observations separate from interpretation.

Prefer existing dataset-owned information blocks. Use HOCON references for
shared concepts and local blocks for experiment-specific decisions. Publish
the resolved explanation with the data, retaining identifiers and provenance.
A notebook or viewer can render the same information without owning the prose.
Check that links resolve, that the first view stands alone, and that a reader
can trace an interpretation back to its evidence.

## Use the title to orient both newcomers and experts

A useful starting pattern is **Subject · Scientific intent with Method**.
Choose the shortest wording that tells a newcomer what is being investigated
and lets an expert recognize the experiment. Use the method when it helps
distinguish related views. A familiar acronym can earn its place there if
the adjacent subtitle spells it out in parentheses. In each independently
readable explanation, repeat the expansion on first use. Reserve clickable
definitions for deeper context. Name the aim of an exploratory analysis without
implying it succeeded.

For example, use **Healthy Blood · Cross-Study Alignment with Seurat CCA**
alongside **Healthy Blood · Cross-Study Comparison Before Alignment**.
Keep the shared subject stable. In the alignment subtitle, let readers open
**Seurat CCA** to learn what canonical correlation analysis does here and
**k = 5** to learn how many neighbors were searched for each anchor.
Keep the parameter visible so readers can distinguish runs sharing a title.

Review sibling scenes together. Can someone tell what changed between them
from the title and subtitle alone? Check that the words still fit when the
projection, color or unit changes. A simple subject or a direct question may
work better when the method adds little.

## Name the active view

Keep the scientific question in the title. Let the subtitle identify what is
represented, the unit being counted or summarized, and the active comparison.
Use the legend to explain how to read color, area and brightness. Keep the
measurement definition, weighting, evidence and interpretation in Information.

For example, **Cell density · Composition by study** can become
**Cell density · Composition by cell type**. Explain whether density counts
cells per box or averages each donor’s percentage. If brightness also encodes
density, show that choice beside the scale. Give each composition its dimension
so readers can distinguish views even when the legend is closed.

Prefer one dataset-owned vocabulary for the visible choices, subtitle,
information, saved views and agent responses. Check a dimension change, a
change of representation and a return visit. Remove terms that no longer
apply and preserve the scientific context.

## Examples

- **Transcriptomics.** “Each point is a healthy blood cell. Do cells of the
  same type group together across studies?” Expand a study for inclusion
  criteria, scGPT for the model and its use here, or PCA for the projection.
  A visible separation by study invites investigation of cohort and assay effects.
- **Astronomy.** “Which stars appear close together in this patch of sky?”
  Expand the catalog for selection criteria and the projection for angular
  coordinates. At the point of interpreting proximity, offer distance estimates
  and uncertainty to assess physical association.


## Keep reuse local and shallow

For a domain with several datasets, prefer one domain-owned `concepts.conf`
and a small `datasets/<id>.conf` per dataset. Each child can start with
`include required(file("../concepts.conf"))`. Use HOCON substitutions for
common definitions and explain the specific choice or interpretation locally.
Avoid sibling includes, chains of concept libraries and dependencies on another
domain. Repeating a definition across domains can be simpler and more durable.

Resolve the references during authoring or publication. Verify the resolved
text, links and nested concepts in the stored output. The published explanation
should travel with the data even where HOCON sources are unavailable. A single
file can still be the clearest form for a small dataset.
