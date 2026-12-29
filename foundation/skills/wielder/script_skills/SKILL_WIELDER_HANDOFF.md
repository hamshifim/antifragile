---
description: Wielder-style operator handoffs with config-owned intent, root-safe absolute commands, plan/apply reporting, and clear separation between agent-internal validation and human-run commands.
---

[Use Wield Documentation](SKILL_WIELD_DOCUMENTATION.md) when creating or updating
project `wield_docs/` operator pages from handoffs.
[Use Agent Uvenv Accessibility](../utility_skills/SKILL_AGENT_UVENV_ACCESSIBILITY.md)
when an agent needs uvenv access for internal checks without leaking interpreter
paths into operator handoffs.

# Wielder Handoff & Operator Command Reporting

Use this skill when preparing a handoff, context-recovery note, operator command,
or final report for Wielder-managed work.

## Core Rule

A Wielder handoff is a reproducible continuation surface. It should carry the
minimum concrete context needed for the operator or next agent to continue
through canonical entrypoints, with operator intent owned by resolved config.

Do not hand off a loose shell ritual. Hand off:

- the app or workflow identity
- the config owner for transient intent
- the exact plan/apply/test commands
- the dirty or committed repo state that changes the next decision
- the validation already performed and the remaining risk

## Operator Command Shape

Commands shown to the operator must be root-safe and current-directory agnostic.

Distinguish **the executable** from **the data it uses**. The checkout-rooted
command below locates a script; it is not a convention for locating bucket
objects. Describe inputs and outputs using the configured bucket binding and
relative key, as specified in [Strict FS Agnosticism](../data_skills/SKILL_STRICT_FS_AGNOSTICISM.md).

- Use absolute script paths rooted at the shared checkout, for example:
  ```bash
  <workspace>/workflow-wielder/src/workspace_wielder/deploy/apps/wgit_toolbox/wield/wgit_toolbox_branch_all_around.py -es wgit_toolbox -st dev -w plan
  ```
- For contextual operator-home paths, use `$HOME` in commands. Do not hand off
  machine-specific literal home paths such as `/home/gideon/...`; write
  `$HOME/dev/culture/...`, `$HOME/.uvenvs/culture/bin/python`, or a configured
  `<workspace>` placeholder instead. Use `~` only in explanatory prose where it
  improves readability, not in pasteable commands.
- Do not require a preceding `cd`.
- Do not prefix Wielder script handoffs with `python`, `python -m`, `uv run`,
  virtualenv activation, shell aliases, or environment-variable incantations.
- Assume the operator's uvenv/shell is already active unless the task is
  explicitly about workstation bootstrap. In Culture-style workstations this
  means the human operator is expected to be in the uvenv-aware zsh environment;
  do not add `source`, `$HOME/.uvenvs/.../bin/python`, or prompt-repair steps to
  ordinary handoff commands.
- Do not restate default Wielder mode values unless the operator explicitly asks
  for a fully expanded command or the value is needed to disambiguate intent.
  Include only selectors and actions that change meaning, such as an ecosystem,
  non-default stage tier, test mode, named context pack, or plan/apply action.
- For directory-sensitive non-Wielder tools, use the tool's root/workdir option
  instead of `cd`. Examples include `npm --prefix <absolute-client-dir> run dev`
  and `pytest <absolute-test-path> -q`.
- If a script cannot be run directly, fix the script boundary with a shebang and
  executable bit according to `SKILL_WIELDER_SCRIPTS.md`; do not normalize the
  bad boundary by handing off `python path/to/script.py`.

## Command Transcript Hygiene

Raw terminal captures are scratch evidence, not task artifacts.

- Do not write command transcripts, `tee` output, or `.log` captures into
  `Tasks/`. `Tasks/` is for plans, prompts, handoffs, and concise reports.
- If a temporary transcript is explicitly useful, use the active context's
  `operator_command_transcripts` contract when present. It should default to
  `enabled = false` with a local scratch root such as
  `/tmp/culture-command-transcripts`.
- Do not include transcript capture in normal handoff commands. If capture is
  needed, present it as an optional diagnostic action and keep it outside
  durable task directories.
- If a transcript becomes durable evidence, summarize the important facts in
  versioned docs or a concise report and link the canonical command that
  reproduces them. Do not promote whole raw logs by dragging them into `Tasks/`.

### Installed Operator CLI Tools

Some Wielder surfaces are deliberately installed as operator CLI tools rather
than handed off as source paths. For these, the CLI name is the canonical
operator entrypoint.

- Use the installed CLI command for tools such as `pan` and `uvenv`.
- Do not replace an installed CLI tool with its Python source file, import path,
  generated zsh function body, or package-internal script path.
- Do not pad CLI handoffs with default Wielder mode values. Include only the
  selector or action arguments needed to disambiguate the operator intent; let
  the CLI and resolved config supply defaults such as stage tier, security,
  deletion, canary, and context. This is the same default-minimal rule that
  applies to direct Wielder script handoffs.
- Keep the command current-directory agnostic by relying on the tool's resolved
  config and Wielder modes, not on `cd`.
- If a CLI tool is unavailable, hand off the bootstrap or shell-install command
  that creates the CLI surface; do not work around the missing installation by
  exposing internals.
- If a CLI command delegates to another app or project lifecycle layer, name that
  relationship in prose, but still hand off the user-facing command when that is
  the designed surface.

Examples:

```bash
pan -es pan_aws plan
pan -es pan_aws init
uvenv doctor
```

For tests, use `pytest` directly:

```bash
pytest <workspace>/Wielder/wielder/test/test_wgit_branch_all_around.py -q
```

Do not hand off `python -m pytest ...` unless the operator explicitly asks for
that form.

## Config-Owned Intent

Operator choices that need to be repeatable belong in resolved HOCON, usually
the active `context_conf/<name>/developer.conf` for transient local intent.

Examples:

- desired branch: `wgit.desired_branch`
- selected workflow batch payload: generated or included context payload
- reusable app identity: app or ecosystem config, not a CLI side channel
- session or auth timeout: owning app/ecosystem config, not an env var

If a required config leaf is missing, the entrypoint should fail closed with a
message that names the missing key and the expected context-pack location.

## VS Code on WSL

Verify the distro and absolute Linux file path. For a link-only request, return one
clickable Markdown link per file, labeled with its filename. Distinguish executed
notebooks from templates. Encode path segments, preserving `wsl+`, slashes and `:1`.

`[analysis notes.md](vscode://vscode-remote/wsl+Ubuntu/home/user/analysis%20notes.md:1)`

Only on request or link failure, give the Windows fallback without `:1`.

`code --reuse-window --file-uri 'vscode-remote://wsl+Ubuntu/home/user/analysis%20notes.md'`

Keep dataset links relative and include the bucket and key in full handoffs.
Leave security prompts enabled. Verify the editor title and WSL workspace before
claiming the file opened.

## Plan, Apply, And Delete Handoffs

Prefer `-w plan` as the handoff verification surface. It should inspect and
report state without mutating.

For plan:

- report dirty repos, missing config, missing remote branches, or unresolved
  cloud/Kubernetes context before proposing mutation
- include the exact next `-w apply` command only when the plan shape is clear
- do not hide plan failures behind code patches or speculative commands

For apply:

- fail closed before mutation when preconditions are not met
- use the same canonical script path and Wielder modes as the plan
- for long-running applies, hand the command to the operator unless they
  explicitly ask the agent to run and wait

For delete:

- state exactly which resources are owned by the delete action and which are
  intentionally preserved by config
- do not imply durable infrastructure is protected unless the owning config or
  provider resource enforces that protection

## Runtime Boundary Handoffs

When a change crosses a runtime boundary, the handoff must include the matching
operator action. Do not report the source diff as if it were enough for the
operator to validate live behavior.

For Kubernetes-hosted code:

- If Python, frontend, image context, Dockerfile, dependency, or runtime config
  changes affect code that runs inside a Kubernetes pod, hand off the relevant
  image build command and the deploy/apply command.
- If only Terraform/Kubernetes manifest wiring changes, hand off the deploy/apply
  command and name whether an image rebuild is intentionally unnecessary.
- If a pod restart or rollout is required but no image rebuild is required,
  hand off the canonical Wielder deploy/apply command rather than a raw
  `kubectl rollout restart`, unless the task is explicitly a Kubernetes
  emergency workaround.

For Spark or EMR-running code:

- If Spark job code, artifact packaging, Spark dependency config, or table schema
  changes affect a job executed on Spark/EMR, hand off the artifact/build step
  and the exact Spark job Wielder apply/run command needed to exercise it.
- If the change only affects a local consumer of already-materialized Spark
  outputs, say that no Spark artifact rebuild is needed.
- Always state whether the operator should expect a long-running EMR job and
  whether credentials may expire during monitoring.

For local server/client loops:

- If local API server code or server config changes, hand off the stop/start
  command for that local server entrypoint.
- If local client code, Vite config, package scripts, or frontend state handling
  changes, hand off the local client restart command, or the combined local
  launcher command if one entrypoint starts both server and client.
- If both server and client are started by one configured Wielder entrypoint,
  prefer handing off that single entrypoint over separate `npm` and API commands.

For Wielder-wrapped model, workflow, or service apps:

- Default operator runs go through the Wielder lifecycle entrypoint, not the
  native local app/package entrypoint.
- Use matching context packs when needed: the domain app context owns the
  experiment or payload contract, while the Wielder context owns lifecycle,
  wrapper ecosystem, selected steps, cleanup/delete scope, and child-app
  handoff.
- Native local app entrypoints are diagnostic/internal surfaces unless the
  operator explicitly asks to isolate the app outside Wielder lifecycle.
- When reporting internal native-app validation, translate the operator command
  back to the Wielder entrypoint if a Wielder wrapper exists.

For mixed local/AWS hybrid ecosystems:

- Keep local restart handoffs separate from AWS runtime build/apply handoffs.
  A local launcher restart validates workstation code; an image build/apply
  validates hosted Kubernetes code.
- When a local hybrid launcher targets AWS Kafka, EKS, S3, or EMR, include the
  bridge or monitor command only if the operator must start or verify that
  bridge for the next step.

## Inner Agent Usage

Agents may use internal validation commands while working, including direct
Python compilation, focused shell probes, git inspection, and other local checks.
Those internal commands are not automatically the operator handoff commands.
If a non-interactive agent shell needs the workspace uvenv, use the agent-only
uvenv accessibility skill and translate the result back into clean operator
command shape before reporting.

When reporting internal validation:

- summarize the result in prose
- include the command only if it helps reproduce the verification
- if it is a test, rewrite it in operator form using `pytest`
- if it is a Wielder script, rewrite it as an absolute executable script path
- if it is a one-off diagnostic command, label it as diagnostic rather than an
  operator runbook step

The operator-facing command block should stay clean enough to paste from any
directory.

## Reporting Shape

The operator does not see tool output. A handoff report must relay the important
facts from commands that were run.

Include:

- **Scope:** what this handoff is and is not trying to continue
- **Repo State:** branch, dirty state, relevant commits, and uncommitted files
- **Config Ownership:** which config pack or app/ecosystem config owns the next
  intent
- **Commands:** exact plan/apply/test commands in operator command shape
- **Validation:** checks already run, pass/fail status, and important output
- **Next Action:** one concrete continuation step
- **Caution:** only risks that change what the operator should do next

Keep it concise. Prefer one command block per action over prose that requires
the operator to reconstruct a command.

## Anti-Patterns

- Prepending `cd`, `source .venv/bin/activate`, `python`, `python -m`, or
  `uv run` to normal Wielder entrypoints in handoff commands.
- Hardcoding contextual operator-home paths such as `/home/gideon/...` in
  pasteable handoff commands instead of using `$HOME/...` or a configured
  workspace placeholder.
- Restating default mode selectors such as security, canary, deletion, context,
  or stage tier when they are not needed to distinguish the operator intent.
- Handing off directory-dependent tools by changing directories first instead
  of using root-safe command-native options such as `--prefix`, `--cwd`,
  `--project`, or absolute file paths.
- Creating bespoke CLI flags or env vars instead of adding config-owned intent.
- Writing raw command logs, `tee` captures, or terminal transcripts into
  `Tasks/` instead of leaving optional scratch captures under the configured
  `/tmp` transcript root.
- Reporting "tests passed" without naming the tests or materially summarizing
  failures.
- Treating plan output as decorative instead of as the first forensic report.
- Handing off a command that only works from the agent's current working
  directory.
