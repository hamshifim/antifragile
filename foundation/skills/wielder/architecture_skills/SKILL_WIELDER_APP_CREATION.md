---
name: wielder-app-creation
description: Use when adding a Wielder app, child service, workflow or execution placement, adapting an existing app as a slate, or checking a proposed implementation for configuration reuse and lifecycle parity.
---

# Wielder App Creation

Use a working app as the slate. Borrow its structure, follow the configuration
it inherits, and implement the smallest difference that expresses the new
functionality. A useful measure of success is how little the operator must
change to run the same app in a different ecosystem.

## Choose the reference

Start with [Wielder App Form](SKILL_WIELDER_APP_FORM.md). Name the requested
outcome, its owner, and the evidence a consumer would accept. Check whether
an existing app already owns it. A new placement can often be expressed by
adding an ecosystem binding to that app.

Choose by responsibility and lifecycle. A service with the same start, probe
and stop behavior is usually a better guide than one with a similar name.
These are starting points in the Culture checkout. Check the current caller,
configuration and tests before borrowing a pattern.

| Form | Where to start | What to follow |
| --- | --- | --- |
| Domain app | [MMseqs2 service](../../../../../biocontext-biochem/src/biocontext_biochem/apps/mmseq2_sequence_alignment/service.py) and [tests](../../../../../biocontext-biochem/tests/unit/test_mmseq2_sequence_alignment.py) | Trace a configured search through its typed request and expected artifacts. |
| Domain DAG | [IHC ingestion](../../../../../biocontext-biochem/src/biocontext_biochem/apps/ihc/analysis/ingestion.py) and [pipeline test](../../../../../biocontext-biochem/tests/03_ihc_ingestion/test_tt1_ingestion_pipeline.py) | Follow the tiling and focus stages. Identify which outputs become inputs to the next stage. |
| Wielding app | [Proteins child](../../../../../culture-wielder/src/culture_wielder/deploy/apps/pattern_walker/proteins_server/wield/proteins_wielder.py) and [server config](../../../../../culture-wielder/conf/apps/pattern_walker/proteins_server/app.conf) | Follow placement through the local process manager or the [shared deployment](../../../../../culture-wielder/src/culture_wielder/deploy/apps/pattern_walker/server/server.py). Check which parent owns readiness. |
| Wielding DAG | [Pattern Walker parent](../../../../../culture-wielder/src/culture_wielder/deploy/apps/pattern_walker/wield/pattern_walker_wielder.py) and [step profiles](../../../../../culture-wielder/conf/apps/pattern_walker/pattern_walker_wielder/steps.conf) | Trace child modes, ordering, prerequisites, independent delete switches and the [resource workflow](../../../../../biocontext-wielder/src/biocontext_wielder/deploy/apps/resource_workflow/wield/resource_workflow.py). |

Use each reference for the behavior you verified. If a path moved, search
for its app identity and follow the active caller. When a reference has a
workaround, trace that concern to its proper owner before reproducing it.

## Adapt the slate

1. **Capture the baseline.** Record the operator's exact command and the
   existing behavior to preserve. Resolve it through the project's accessor.
   Trace the selected profile, child overrides, HOCON includes and resulting
   plan. Compare with live evidence where available. Mark untested assumptions.
2. **Map the changes.** For each reference file or subtree, decide whether
   to reuse it directly, inherit it with overrides, adapt its structure, or
   omit it. Identify the new input, result or lifecycle behavior that justifies
   each addition. Keep this working list short.
3. **Reuse the shared implementation first.** For example, the Proteins
   [deploy entrypoint](../../../../../culture-wielder/src/culture_wielder/deploy/apps/pattern_walker/proteins_server/wield/proteins_server_deploy.py)
   supplies an app identity to a common deployer. Its config includes the
   shared server defaults. A sibling that fits the contract needs only its
   own bindings. For a different protocol, isolate the specific listener,
   mount or probe while retaining the common machinery that still applies.
4. **Rename deliberately.** Carry the new identity through app accessors,
   includes, module paths, service selectors, image references, resource
   names, storage keys, logs, tests and operator commands. Search for
   surviving reference names and confirm each intentional shared reference.
   Leave generated YAML, plans, secrets, local state and historical outputs
   out of the copy.
5. **Connect the lifecycle.** Keep the child independently callable. Wire
   the parent through its existing steps and mode propagation. Preserve
   other profiles and explicit ownership of shared resources. Use
   [scripting](../script_skills/SKILL_WIELDER_SCRIPTS.md) and
   [service deployment](../script_skills/SKILL_SERVICE_DEPLOYMENT_GUIDELINES.md)
   for the concrete entrypoint and image contracts.

## Keep each Kubernetes resource easy to find

Follow the [Pattern Walker client](../../../../../culture-wielder/src/culture_wielder/deploy/apps/pattern_walker/client/conf/wield.conf)
layout when creating or extending a Kubernetes service. A developer or agent
should be able to open the resource they want to change directly.

- Keep `conf/wield.conf` as an index of HOCON includes. Include the variables
  file first, then the resource files in deployment order.
- Put `ordered_kube_resources` and shared template variables in
  `<service>-vars.conf`. Reuse settings already supplied by the app and ecosystem.
- Give each resource its own file, such as `<service>-configmap.conf` or
  `<service>-deploy.conf`. Use a purpose qualifier when two resources have
  the same kind, as in `<service>-runtime-configmap.conf`. Include only the
  resources the service uses.
- For a layout-only change, render the same plan before and after. Verify
  that resource order and generated manifests are unchanged.

## Keep the context difference small

Follow [configuration resolution](../config_skills/SKILL_CONFIGURATION_GUIDELINES.md)
and [epigenetic contracts](../config_skills/SKILL_EPIGENETIC_CONFIG_CONTRACTS.md).
Keep the functional contract in the app, reusable meaning in the domain,
physical capabilities on the surface, and their composition in the wrapper.
Let the context select the intended difference. Reuse HOCON includes and
substitutions. Render manifests from the resolved contract.

For a local versus Kind service, compare the two resolved plans side by side.
Trace each dependent decision back to the placement selection.

| Check | Local | Kind |
| --- | --- | --- |
| Runtime | Managed source process, PID and logs | Named workload, image and rollout |
| Prerequisites | Local inputs and permissions | Configured provisioner, cluster, image distribution and mounts |
| Access | Bound port and advertised address | Workload listener, service or bridge and advertised address |
| Ownership | Stop only the selected process | Remove owned resources, preserve shared infrastructure according to policy |

Use the requested operator command in both cases. If Kubernetes is inherited,
commenting out one local override should restore the **whole** Kubernetes
path. Verify the resolved plans before claiming this works. An independent
build flag or provisioning switch can silently prevent it.

For Pattern Walker MCP, a successful pod on a manually prepared cluster proves
the pod can run. The clean-start test still needs to show that the parent
routes provisioning through Wielder, that the configured context is visible
to the operator, and that switching placement preserves the client endpoint.
A second hand-maintained context pack or a private kubeconfig introduced just
for this switch is a sign to revisit the composition.

## Prove the result

- Exercise the smallest real input and inspect the consumed result. For a
  service, test the advertised operation from its caller as well as readiness.
- For each supported placement, check plan, clean apply, repeated apply,
  probe and scoped teardown where applicable and authorized. Use a disposable
  target for destructive checks. Inspect the delete plan before executing it.
- Switch in both directions. Verify which instance receives requests, what
  remains running and whether unrelated ecosystems retain their resources.
  Select the resolved Kubernetes context explicitly. Check concurrent
  operation with another context without changing its active selection.
- Repeat the original command and check existing consumers. Record what was
  resolved, rendered, executed and observed separately. Report remaining
  manual prerequisites and gaps in the [handoff](../script_skills/SKILL_WIELDER_HANDOFF.md).

If the existing shape cannot express a requirement, show the smallest failing
case, the duplicated decisions and the expected plan. Propose a focused change
with compatibility and rollback checks before changing shared architecture.
When a better example is proven, update the reference here so future agents
follow the maintained implementation.
