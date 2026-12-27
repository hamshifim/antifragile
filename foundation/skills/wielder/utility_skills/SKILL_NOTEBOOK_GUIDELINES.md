---
description: Create, reuse, execute and verify Jupyter notebooks, including study-specific copies of shared templates.
---

# Notebook Guidelines

Apply [Clarity and Concision](SKILL_CLARITY_AND_CONCISION.md) to the
opening question and the text above each result.

For dataset descriptions and interactive explanations, see [Dataset Explanation](SKILL_DATASET_EXPLANATION.md).

Read [Information Presentation](SKILL_INFORMATION_PRESENTATION.md) when creating
or revising reader-facing explanations, tables, plots, titles or interpretations.
Use its question-to-evidence order and check that the result makes sense without the chat.

[Read Strict FS Agnosticism](../data_skills/SKILL_STRICT_FS_AGNOSTICISM.md) when notebooks or companion scripts read, write, display, preview, or link bucket objects, table outputs, Spark artifacts, materializations, or provider URIs.

For shared notebooks, start with [Reusable templates](#reusable-templates).

## Notebook structure

- **Exploration.** Keep investigative notebooks in the repository’s `explore/` tree. Put reusable calculations in the owning library.
- **Topical Organization Guideline**: Within `explore/`, prefer grouping by topic or investigation surface such as `model_runtime/exploration/` or `data_preparation/search/` rather than by production app module. Treat this as a lightweight guideline for readability, not a rule that should slow down or block exploration.
- **Naming**: Do not include `wet` or `notebook` in notebook filenames. Notebooks in `explore/` are already allowed to be WET and the `.ipynb` extension already says notebook.
- **Reader-First Opening**: Open every notebook with a Markdown explanation cell before imports. Give the reader the title, dataset or subject, question, concise method, and important interpretation boundary before exposing implementation. Keep historical decision rationale in the experiment or study document unless it is necessary to interpret a displayed result.
- **Explain the idea before the label**. Assume intelligence and explain the domain knowledge. Before each output, show how an observation becomes a value. Give one concrete example when a count is estimated or shared. Name what each column counts, explain the cutoff and distinguish estimates from direct observations. A reader should be able to interpret one row without scrolling.
- **Acronyms in each block**. Assume the reader scrolled directly to this block. Expand each acronym on first use here, even if defined earlier or in the glossary. For a table or figure, include terms from its labels and legend in the immediately preceding explanation, e.g. “TPM (transcripts per million)”. Use the short form for the rest of this block. Check each block with the preceding content out of view.
- **Transcriptomics tables**. Wherever readers see a gene column, put a short description beside it. Prefer a shared, species-specific reference pinned in notebook provenance. Match by stable gene identifier, using an exact unambiguous symbol only when the identifier is absent. Mark unresolved entries explicitly. Enrich after ranking, preserve all rows and values, and distinguish a gene’s general role from its interpretation in this experiment. For human tables in BioContext, load `GeneDescriptions` once from `biocontext_biochem.apps.transcriptomics.gene_descriptions` and call `enrich` on the display rows.
- **Displaying DataFrames**: Always use a scrollable frame utility (e.g., `from wielder.visual.display import display_scrollable_dataframe`) instead of raw `.head()` or `.tail()`. This prevents IDE DOM thrashing.
- **DataFrame Nomenclature**: Name Spark DataFrames with an `_sdf` suffix and pandas DataFrames with an `_df` suffix. When previewing Spark results interactively, create the Spark DataFrame first, then materialize only the first configured `N` rows into pandas and display that bounded pandas DataFrame with the scrollable frame utility.
- **1 Display Per Cell**: A single code cell MUST NOT contain multiple visual output calls to avoid crashing the DOM.
- **Compute → Explain → Display**: Present every reader-facing table or visualization as three adjacent cells in this order: (1) a code cell that computes or prepares the result, (2) a Markdown cell that explains the result immediately below the computation and immediately above the output, and (3) a minimal code cell that only displays the table or renders the visualization. Treat the explanation and output as one visual unit: the reader must not need to scroll or remember distant prose to understand what is shown. Do not place loading, transformation, or other computation between the explanation and its output. Give every output a descriptive name and state, in plain language, what one row or point represents, what each axis measures, the relevant units, and what markers, colors, or boundaries denote.
- **Description Is Not Interpretation**: The Markdown cell directly above a table or figure MUST describe what the reader is about to see without drawing a conclusion from it. Do not mix observations such as source concentration, biological credibility, model success, or batch removal into table/figure instructions. In an analysis notebook, place evidence-backed conclusions and their limits in a separate final Markdown section titled `Interpretation`, after the relevant tables and visualizations. A human reader should be able to distinguish the measured evidence from the analyst's conclusion by cell boundary alone.
- **Observed results versus literature expectations**: State what the current samples show first. Compare with published findings separately, naming the specimen, assay and comparison; a different readout or comparator is not evidence of a reversal.
- **Minimal Output Cells**: Keep the code cell beneath a table or figure explanation to one short display or plotting call whenever practical. Move repeated plotting loops, layout mechanics, and formatting into honestly named helpers defined earlier in the notebook or companion script. Keep scientific calculations visible in the preparation cells; do not bury substantive analysis inside a presentation helper merely to shorten the output cell.
- **One Authoritative Notebook Source**: Direct `.ipynb` editing is supported; do not create a companion solely to satisfy a historical convention. The mandatory script-first workflow was a workaround for earlier agent/model editing limitations, not a scientific requirement. A companion can still be useful for CLI execution, text review, automation, or existing template generation. Choose one authoritative source. For script-first workflows, use `# %%` cell markers and the existing Wielder converter; do not independently edit both copies.
- **Existing Companion Migration**: Do not bulk-delete companions. Before removing one, check imports, CLI callers, CI, converters, template materializers, documentation links, and code not represented in the notebook. Migrate those dependencies and verify fresh-kernel execution before removing a redundant copy within an explicitly scoped change.
- **Centralized Notebook Configuration Block**: Exploration notebooks SHOULD expose their topographical modes and target selectors in one early configuration cell. Keep `ecosystem`, `stage_tier`, and adjacent mode toggles together so a reader can quickly retarget the notebook for data exploration without hunting through downstream cells.
- **Notebook User Selector Overrides**: When a companion script backs an interactive notebook, name explicit user-controlled target selectors with the `notebook_user_selected_*` prefix in the early configuration cell (for example `notebook_user_selected_input_index` or `notebook_user_selected_input_key`). These selectors MUST override configured legacy defaults or discovered convenience matches. Companion scripts may display configured values such as `source_filename`, but they MUST NOT silently replace a non-null notebook user selector with a config-derived choice downstream.
- **Data Notebook Links**: For ingestion, harmonization, materialization, or backfill notebooks, read and follow `../data_skills/SKILL_DATA_INGESTION_GUIDELINES.md`, `../data_skills/SKILL_HARMONIZATION_GUIDELINES.md`, and `../data_skills/SKILL_PYSPARK_GUIDELINES.md` in addition to this notebook skill.
- **Native Output Truth Boundary**: Exploration notebooks MUST distinguish input materialization, resolved config, sidecars, native model/tool outputs, harmonized tables, and serving materializations. Do not use fixture native files, fake preparation outputs, synthetic score tables, mock prediction rows, or generated success markers as a teaser for real model execution. If native output is absent, show the absence explicitly before any visualization or downstream table preview.
- **BioContext Biochem Canonical Structure View Extension**: In BioContext Biochem molecular-topology notebooks, **Canonical Structure View** is the structure view surface for harmonized `ComplexStructureSet` outputs. Put one Canonical Structure View picker, embed, or handoff cell as high as possible in each relevant notebook, preferably immediately after the title/import/config selector area. If a notebook has multiple possible visualizations, choose one Canonical Structure View route near the top and leave secondary views lower in the notebook. If a notebook is input-focused or table-heavy and cannot honestly render a structure yet, include a short high-up handoff to `explore/molecular_topology/topological_prediction/complex_structure_cif_mmcif_viewer.ipynb` instead of inventing a weaker inline preview.
- **Make sample identity explicit**: When artifacts use different identifiers, name the unit represented by each plotted point, the join keys, and the mapping that connects them. Check the expected join cardinality before plotting; for a one-to-one roster, report duplicates and unmatched IDs rather than silently dropping them.
- **Bucket/Key Display Discipline**: Data notebooks should display bucket plus relative keys, base keys, artifact subkeys, table keys, hydrator kind, and hydrator version. Do not hardcode local bucket roots or duplicate path joins in notebook cells. Use configured accessors/helpers to expand a key only at the read boundary.
- **Strict FS-Agnostic Notebook Outputs**: Notebook companions and converted scripts MUST treat Bucketeer/Spark/catalog URIs as opaque. Do not convert an output URI into `Path(uri)`, derive a parent directory, or print a local HTTP `serve_command` from a generic notebook/test surface. Display `bucket`, `object_key` or table id, and `object_uri` separately. A local preview command is allowed only in a clearly local-only companion cell or selector whose name and config make that limitation explicit.
- **Spark Lookup Preview**: When a notebook explores a scalable table product, include a bounded Spark-backed lookup or projection before pandas inspection. Name the Spark DataFrame with `_sdf`, materialize only a configured or small limit into a `_df`, and display that preview with `display_scrollable_dataframe`.
- **Anti-Pattern: Defensive Execution Skips**: Interactive notebook blocks MUST NOT rely on protective Python constructs (`if`, `try`, `assert`) to artificially bypass empty states (e.g., `if not df.empty:`). If target payloads are missing, the physical execution block MUST crash organically and distinctly dump a python `std-out` stacktrace. Defensive error-handling suppresses immediate visibility inside Jupyter shells.
- **Notebook Validation, Regardless of Editing Method**: Preserve cell IDs, metadata, and unrelated user edits. Validate the notebook format, execute changed analysis in order from a fresh kernel against the actual selected artifacts, and inspect the resulting figures and tables. Do not present stale outputs as results of changed code. If execution is blocked, identify which outputs are unverified. Notebook-native editing and execution tools are supported; conversion is optional.

- **Notebook Import Hierarchy**: All Python imports MUST be strictly hoisted to the first code cell after the reader-first Markdown opening (no inline/scattered imports). They must be categorized in the following exact descending order:
  1. Standard lib (`os`, `sys`, `json`, `datetime`)
  2. Common data/ML packages (`numpy`, `pandas`)
  3. Scientific packages (`MDAnalysis`, `py3Dmol`, `rdkit`)
  4. Other external dependencies
  5. `wielder` ecosystem
  6. `workspace` ecosystem

## Reusable templates

| Owner | Keep here |
|---|---|
| Codebase | Reusable calculations in the library and a notebook template in `explore/` |
| [External project](../architecture_skills/SKILL_EXTERNAL_PROJECTS.md) | Study inputs, assumptions, settings and interpretation |
| Dataset | Executed notebook, resolved explanations, results and provenance under the experiment key |

For example, a new way to calculate coverage belongs in the library.
The template explains the calculation. The project selects the cutoff.
The dataset records which genes met it.

### Update and verify

1. Check nearby templates, renderers and executed copies. Reuse one when
   the question, units and evidence match. Preserve a separate variant
   when they differ. Keep selection, preparation, scoring and permutations upstream.
2. Select the versioned project configuration (HOCON) by bucket key.
   Capture its revision in the resolved configuration. Put shared fixes
   in the template and study-specific interpretation in the project.
3. Regenerate the dataset copy with the template’s cell structure.
   Record the selectors, template and pipeline revisions, evidence keys
   and original resolved configuration. Preserve earlier receipts.
4. Check the evidence as described in
   [Information Presentation](SKILL_INFORMATION_PRESENTATION.md#check-the-evidence-behind-the-explanation).
   For multistage work, show the actual branches in a compact Mermaid
   diagram. Keep definitions available in an expandable glossary.
5. Execute in a fresh kernel against the selected evidence. Check rendered
   values, units, links and provenance before replacing an earlier copy.
   If evidence is unavailable, state what remains unverified.
   For Windows handoffs, see [VS Code on WSL](#vs-code-on-wsl).

### When a report groups observations

With no grouping selected, pool all observations. Otherwise report only
requested combinations, such as one age range and one study (a bin).
Group the measurements themselves. Splitting a donor summary by age
cannot recover age-specific distances from pooled cell measurements.

Keep one report per selected bin. For larger families use `centroid_displacement/bins/bins_0001/`, `bins_0002/` and so on. Record dimensions, values, continuous boundaries, missingness, donor and cell support, representation, centroid definition and evidence lineage in `bins.md` beside them.

Use the domain skill for scientific rules and
[Antifragile Evolution](../architecture_skills/SKILL_ANTIFRAGILE_EVOLUTION.md)
for recurring architectural failures.

## VS Code on WSL

For a local Windows handoff, link directly to each requested executed notebook.
Label templates separately. Verify the distro and absolute Linux file path.
When the user asks for a link, reply with just the clickable Markdown link.
For siblings, use one link per file with its exact filename as the label.
Include a separate path or command only when requested or troubleshooting.
Render this example without the surrounding backticks.

`[Open review.ipynb in VS Code](vscode://vscode-remote/wsl+Ubuntu/home/user/path/review.ipynb:1)`

Encode path segments, preserve the slashes and keep the final `:1`. VS Code
can otherwise interpret the path as a folder. Avoid UNC and `file://` links.
If chat blocks the protocol, provide the equivalent Windows command with
the actual target and no line suffix.

```powershell
code --reuse-window --file-uri 'vscode-remote://wsl+Ubuntu/home/user/path/review.ipynb'
```

Keep workstation links in the handoff. Use portable relative links inside
the dataset and retain the configured bucket and key for provenance.
When testing, verify the notebook title and WSL workspace before claiming
it opened. Leave VS Code security prompts enabled.
