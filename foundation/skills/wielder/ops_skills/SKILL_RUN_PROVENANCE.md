---
description: Preserve the resolved Wielder configuration, code and evidence behind every execution, including standalone steps, retries and reused outputs.
---

# Run provenance

A reader starting from an output must be able to recover the exact settings, code and inputs that produced it. Apply this rule to every execution path, including early returns, standalone steps, delegated apps, notebook publication and report builds.

## Capture once at the execution boundary

1. Use the [canonical resolved configuration](../../../docs/configuration/RESOLVED_CONFIG.md) passed to the entrypoint after overlays, CLI values and injections. Preserve the entire resolved tree, including Wielder metadata and code version. A hand-picked app model loses context. Record separately any effective settings added by the runtime.
2. Reuse the host's resolved HOCON publisher. Preserve all keys and nonsecret values in access-controlled storage. Retain secret references and versions in place of credentials, including interpolated credentials. Never emit secrets into receipts, notebooks, Git or logs. If a value cannot be safely represented, record the gap and withhold a complete provenance claim.
3. Before work starts, bind a unique invocation ID to the immutable versioned bucket key and full configuration digest. Verify read-back. A latest pointer is only for discovery. Identical snapshots may be shared. A read-only plan or probe must stay read-only.
4. Keep the resolved Git revision and verify it against the executing code. Record relevant submodule revisions, local changes, package or image identities and tool versions. An uncommitted source tree needs a protected source snapshot or an explicit reproducibility gap. See [Git versioning](SKILL_GIT_VERSIONING.md).

## Automatic run numbering and development

Allocate the next integer atomically for each configured app and study at execution time. Each retry and reuse gets a fresh number. Keep failed numbers and bind the invocation to its snapshot. Plans and probes consume no numbers. Concurrent launches must never overwrite an earlier record.

For stage tier `dev`, uncommitted code is allowed. Log one warning per invocation and put the same warning and affected repositories in the saved resolved configuration. Preserve the base commits and identify changes where possible. A dirty tree alone must never prevent execution, reuse or validation. Agents may mention it once in passing. Do not prompt for a commit, repeat reminders or auto-commit. Other tiers keep their existing policies.

## Preserve measurements before applying policy

For analyses with adjustable decisions, record the population, search bounds, method, units, denominators, uncertainty and tool version. Preserve enough evidence for every evaluated candidate to replay the intended policy changes, including rejected candidates and ties. Distinguish untested candidates from measured failures. Document any irreversible exclusions at the producer.

Give the measurements and the decision policy separate identities. Bind decisions to both, with acceptance or rejection reasons. Changing only a threshold must reuse compatible measurements. Prove it with two policies while raw input and the measurement engine are unavailable. If evidence is insufficient, identify the missing data and the earliest step that must run again. Verify compressed representations preserve the decisions and underlying measurements.

## Trace execution and reuse

- Record parent and step IDs, attempt, action, start, finish, outcome, input and reference identities, checksums, seeds where applicable, output keys and validation. Preserve failed and interrupted attempts. A retry creates a new record linked to its predecessor.
- Each child with different resolved settings captures its own snapshot. A reused result keeps its producer's receipt. Link the consuming invocation to that receipt and record why reuse was valid. Use only dependencies affecting the result for the reuse decision.
- Link each published dataset, notebook and report to its producing invocation. Keep private settings behind access controls. An unavailable snapshot or failed verification must be visible and block publication as verified. For legacy results, identify missing evidence explicitly. Never substitute today's configuration.

## Acceptance check

Run the same fixture independently and through its parent. Trace both outputs back to their settings. Change an override and verify that the old snapshot still resolves by key and digest. Check retry, reuse and failure paths, and test that a sentinel credential never appears in persisted or displayed values.
