---
description: Separate deterministic computations, integration and ecosystem execution policy in a Wielder pipeline.
---

# Stage execution

Start with one operation and the result it must preserve. A machine change should
usually require a configuration change. A change in the scientific question
belongs in the computation and its versioned inputs.

## Decide who owns each decision

- **Computation.** Accept records, references and explicit domain settings.
  Return evidence or a partial result. Keep machine detection, scheduling,
  checkpoint paths and provider choices outside this function.
- **Aggregation.** Define the unit counted, the grouping key, ordering and tie
  rules. Test this separately. Independent trimming can split anywhere. Exact
  deduplication must combine identical keys across partitions of the same
  library. Preserve the first observation when it determines the identifier.
- **Integration.** Read and verify inputs, form valid partitions, invoke the
  selected executor, merge in the required order and publish verified outputs.
  Keep native tool flags and file conversion at the adapter boundary.
- **Ecosystem.** Select the backend and capacity per stage through the resolved
  [wrapper and surface](../config_skills/SKILL_ECOSYSTEM_GUIDELINES.md).
  Keep machine-specific overrides out of the scientific study definition.
  Validate the [typed contract](../config_skills/SKILL_EPIGENETIC_CONFIG_CONTRACTS.md)
  before starting work.

## Choose and verify execution

Use the simplest mechanism supported by the unit of work. Wielder’s
`wielder.util.stage_execution.StageExecution` supports ordered local groups
with serial, thread and process backends. Native tools receive a thread
budget via their adapter. Only schedule independent units together. Bound
outstanding work, including native threads and memory for worker-local indexes.
An ordered merge can remain serial. Concurrent DAG branches would need an
explicit shared admission policy.

For a new surface start conservatively. Compare repeated runs on the same
inputs with equivalent starting load and temperature. Measure completed work
per elapsed second, memory, storage and cooling pauses. A configured maximum
does not establish an optimum.

Preserve [run provenance](../ops_skills/SKILL_RUN_PROVENANCE.md), including
resolved settings, producer, code and checksums. Distinguish execution choices
from settings that can change a result. Prove equivalence before reusing
checkpoints across worker counts or implementations. Keep a live run's
settings stable and report whether a change takes effect now or next launch.

Test one batch, cross-partition duplicates, out-of-order completion, failure,
pause and resume with a different worker count. Compare actual outputs with
the serial baseline through the same Wielder entry point. A timing trial must
never satisfy a production dependency.
