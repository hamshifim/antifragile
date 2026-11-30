---
name: external-projects
description: Place external project job definitions, context selectors, and reusable execution logic with their respective owners.
---

# External projects

An external project supplies a job for an existing app. It owns the inputs and choices for that job; the versioned module owns what those choices mean.

1. **Define the job in project-owned HOCON in the configured bucket.** Use the owning app's existing contracts for the jobs the project needs. Let existing config includes and overrides expose those definitions. A bucket key is not necessarily a local path: use the configured storage binding, not a hardcoded root, directory scan or new remote HOCON loader.
2. **Select the job by key in context conf.** Point to its definition rather than copying its payload. An unselected optional include may be absent; a selected job must resolve.
3. **Execute through the owning app.** The module validates the selected, resolved configuration against its typed contract and runs it. Do not add a parallel project schema or resolver.

Lead a run request with the question, comparison and checks that would invalidate it. Follow [Strict FS Agnosticism](../data_skills/SKILL_STRICT_FS_AGNOSTICISM.md) by default: name each distinct configured binding and base key once, then use relative keys. Restate the binding only when it changes or a key would be ambiguous.

If configuration expresses the job, no project script is needed. When one is necessary, limit it to project-specific glue, such as mapping a project's sample labels to existing inputs. An algorithm or validation rule that other projects should use belongs in the owning versioned module, not in copies of that script.
