---
description: Build, review, and revive Pattern Walker reverse API servers that expose domain data through generic validated metadata and binary traversal streams.
---

# Pattern Walker Server

Use this skill when designing, implementing, or reviewing a server that presents
domain data through the Pattern Walker protocol.

For dataset descriptions and interactive explanations, see [Dataset Explanation](../wielder/utility_skills/SKILL_DATASET_EXPLANATION.md).

## Inherit First

Load the relevant upstream Antifragile skills before applying this one:

- Epigenetic config contracts for HOCON as the source of truth and Pydantic as
  the executable contract.
- Configuration guidelines for file layout, local overrides, and server-owned
  paths.
- Wielder scripts for thin, repeatable operational entrypoints.
- Test guidelines for in-process and live API validation.
- Workflow validation guidelines for Wielder `-t/--test` scenario overlays.
- Notebook guidelines for visible API/data inspection surfaces.
- Git versioning when recording completed server changes.

This skill adds Pattern Walker shape. It should not duplicate those rules.

## Server Shape

A Pattern Walker server is a reverse API provider. It adapts one domain's
storage into generic Pattern Walker records and streams while leaving
domain-specific ownership in that domain repo and its HOCON config.

The normal endpoint family is:

- `/metadata`
- `/domain/items`
- `/domain/systems`
- `/topology/{entity_id}?granularity={lod}`
- `/trajectory/{entity_id}?granularity={lod}&frame={n}`
- `/visuals/{entity_id}?granularity={lod}`
- `/layer/{entity_id}/{layer_name}?granularity={lod}`
- Optional `/functions/{behavior_id}` for explicitly advertised behavior.

Servers should validate metadata with the `pattern-walker-lib` protocol models,
serve stream payloads in documented binary formats, and keep topology,
trajectory, visuals, and layers as separate concerns.

## Serving datasets through shared capabilities

**The dataset declares capabilities. The server implements them.** Aim for
new datasets to work with the shared server through data and configuration
alone. Treat this as a design direction. Check which contracts and handlers
exist before promising support.

Keep scientific preparation in the domain. Publish self-contained serving
artifacts with their metadata, provenance and inputs for interactive operations.
For example, a density scene needs coordinates, category memberships and
aggregation rules so the server can recompute filtered boxes, expand them and
inspect their contents. A snapshot of the initial boxes covers only that view.

Prefer a thin executable around reusable handlers in `pattern-walker-lib`.
When adding a dataset, work through these options in order.

1. **Declare** an existing capability and supply the data its contract requires.
2. **Compose** existing capabilities through configuration, such as filtering,
   density and sparse composition over the same observations.
3. **Extend** only for a genuinely new operation. Isolate it in an optional
   plugin selected by the server operator. Datasets reference advertised IDs
   and never supply executable code. Promote broadly useful operations into
   the shared library once their semantics are clear.

Prefer independent capability versions where behavior evolves separately.
Use compatible additions within a version and introduce a new version for
breaking changes. Validate required capabilities before serving a dataset.
Identify unsupported requirements by dataset, capability and version.
Advertise only available optional operations. Preserve working datasets
when an unrelated capability changes.

For public releases, test the exported artifacts with the shared runtime in
a clean environment without private domain packages. Exercise the advertised
interactions and replay an older compatible dataset alongside the new one.

## Wieldering Way

Prefer a versioned HOCON contract consumed by `pattern-walker-lib` Pydantic
models over domain code hand-building descriptors. The caller owns config
correctness. The library owns validation and functionality. If the contract
breaks, fail clearly at the boundary instead of hiding it behind defensive
fallbacks.

Domain repos may provide resolved paths, catalogs, and materialization outputs
from their own config, but generic descriptor parsing and protocol semantics
belong in `pattern-walker-lib` once they are shared by more than one domain.

Dockerfiles, deployment manifests, hosted runtime launchers, and
ecosystem-specific image wiring do not belong in the server package. Route them
to the wielding module for the ecosystem, for example `culture-wielding`, and
keep the server as a local, testable protocol surface.

## Test Data Mode

A Pattern Walker server should not be revived against an empty world unless the
task is explicitly about empty-state behavior. Use Wielder test mode to automate
the smallest honest data chain that gives the server something visible to
serve:

- fetch or synthesize a named source fixture;
- ingest it through the domain app's normal entry script;
- harmonize it through the domain harmonization path, preserving raw/native
  records and key lineage;
- materialize Pattern Walker ledgers and streams;
- start the local reverse API; and
- validate with API integration tests and notebook companion views.

`-t/--test` selects the fixture overlay. It does not select the action. The same
entrypoint should support ordinary Wielder actions such as `-w plan`,
`-w apply`, and `-w delete` with the test scenario active. Scenario identity,
fixture size, expected source ids, output roots, cleanup policy, and validation
toggles belong in HOCON, not in pytest-only flags or ad hoc Python branches.

## Serving Materialization

Pattern Walker ready data is a serving materialization: a reproducible physical
projection of domain-owned native and harmonized data into Pattern Walker
metadata, discovery pages, manifests, visual buffers, trajectory buffers, and
layer streams. It is not the canonical harmonization itself.

Domain repos should provide a Wielder entrypoint for this product with:

- `-w plan` to show source tables and planned output keys;
- `-w apply` to materialize or rematerialize the serving bundle;
- `-w plan-delete` to show the exact serving bundle root that would be removed;
- `-w delete` to remove only Pattern Walker serving output.

Rematerialization is the correct operation when the Pattern Walker protocol
contract changes, such as adding a building-block scale from existing
ComplexStructureSet tables. Rerun ingestion or harmonization only when the
source tables required by the new materialization do not exist or are stale.

## Implementation Rules

- Back discovery endpoints with a small metadata ledger or index; avoid O(N)
  directory walks on request paths.
- Keep source data, generated chunks, and presentation streams distinct.
- Treat metadata as the UI/control contract: terminology, layers, scales,
  styles, temporal controls, and available functions should be advertised there.
- Serve binary streams as stable protocol payloads, not ad hoc JSON expansions
  of large arrays.
- Gate optional function payloads by metadata/config ids; never serve arbitrary
  filesystem paths.
- Keep ports, hosts, artifact roots, and client config deposit paths in HOCON or
  derived local overrides.
- Keep test fixture outputs in ignored sandbox roots or configured local bucket
  paths. Do not commit generated Arrow, Parquet, screenshots, or notebook output
  data.
- Maintain a small `tests/TESTS.md` or equivalent index for live Pattern Walker
  surfaces when the server owns data-seeding entry scripts.

## Sparse categorical data

- Measure how many categories occur per group across representative scenes
  and filters. Prefer sparse encoding when it reduces total cost. Dense
  buffers can be more efficient for small or frequently populated palettes.
- Define what omission means. Preserve measured zeros, unknown observations
  and any distinction between missing data and a confirmed absence.
- Where practical, aggregate observed pairs directly and share one dictionary
  of IDs, labels and colors. Send each measure once. Derive percentages only
  when the weighting and denominator are known.
- Preserve compatibility through optional encoding negotiation and separate
  cache keys. Compare counts, weighted shares and identities across formats
  for filtered, expanded and empty results. Measure computation, peak memory,
  cached bytes and transfer size on identical requests. Check storage and read
  costs when the representation is persisted.

## Antipatterns

- Domain repos synthesizing generic Pattern Walker descriptors in script code.
- Hardcoded domain labels, ports, hosts, or storage roots in server handlers.
- Treating `config.yaml` or generated client files as the durable source of
  truth when HOCON owns the contract.
- Scanning full artifact trees from API calls.
- Merging server, client, and data-materialization responsibilities into one
  handler because it works for one sample.
- Adding small package-local Dockerfiles or deployment scripts to "just run" the
  server outside the local loop.
- Writing bespoke sample-data scripts that bypass the Wielder entrypoint,
  test-mode HOCON, or the domain ingestion/harmonization path.
- Treating a pytest fixture as the only owner of required source identities or
  generated stream locations.

## Validation Ladder

1. Resolve HOCON config and construct the Pydantic contract.
2. Run the Wielder entrypoint in test mode with `-w plan -t` to show source,
   ingest, harmonization, materialization, cleanup, and validation targets.
3. Run the smallest safe `-w apply -t` path that creates representative visible
   data.
4. Exercise the ASGI app with an in-process test client.
5. Probe live HTTP metadata, discovery, and representative stream endpoints.
6. Audit binary payloads with `pattern_walker_lib.auditor` or equivalent typed
   readers.
7. Verify notebooks can display the seeded raw, harmonized, and Pattern Walker
   stream evidence.
8. Verify a real client can discover terminology, layers, and streams without
   domain-specific edits.

## Dataset roots

For independently updatable explanations, offer one stable bucket key per
dataset. Publish referenced content first and the bounded root last. The root
identifies the node, its outbound edges and the scientific source it describes.
A lazy check reads this root alone. Validate collection identity and source
compatibility before returning a replacement explanation. Keep domain HOCON
includes on the authoring side, with resolved content available to any reader.
