# Master Skills Index

Use this catalogue to select guidance for the task at hand. Read the host safety
contract and [Foundations](../../../FOUNDATIONS.md), then the skills governing
the surfaces being changed. This is an index, not a checklist to execute in full.
Distinguish architectural principles, implementation conventions and temporary
mitigations as described in Foundations.

## Defined Engineering Skills

- **[Scientific Reporting](../../skills/wielder/utility_skills/SKILL_SCIENTIFIC_REPORTING.md)**
  Full reports and scientific digests from the same verified notebooks, with visual and numerical checks.

- **[Dataset Explanation](../../skills/wielder/utility_skills/SKILL_DATASET_EXPLANATION.md)**
  Strongly recommended for dataset introductions, expandable concepts and interpretation of plots.

- **[Information Presentation](../../skills/wielder/utility_skills/SKILL_INFORMATION_PRESENTATION.md)**
  *Scope:* Shared scientific explanations, terminology, overview/detail ordering,
  honest evidence coverage and readable views for notebooks and Pattern Walker.

1. **[Configuration & Datastore Lineage](../../skills/wielder/config_skills/SKILL_CONFIGURATION_GUIDELINES.md)**
   *Scope:* Wielder PyHocon constraint mapping, local environment sandboxing (`developer.conf`), explicit failure rules over protective exceptions, and `<run_uuid>` partition isolation parameters.

- **[Run provenance](../../skills/wielder/ops_skills/SKILL_RUN_PROVENANCE.md)**
  Preserve each execution's resolved configuration, code identity, dependencies and verified outputs.

1.1. **[The Wieldering Way: Epigenetic Config Contracts](../../skills/wielder/config_skills/SKILL_EPIGENETIC_CONFIG_CONTRACTS.md)**
   *Scope:* The Wieldering Way for library/functionality contracts: callers provide versioned HOCON and reusable libraries validate strict typed models without descriptor synthesis, callbacks, defensive defaults, or hidden fallback config.

1.2. **[Pattern Walker Skills](../../skills/pattern-walker/MASTER_SKILLS.md)**
   *Scope:* Pattern Walker-specific overlay skills for reverse API servers, metadata-driven clients, and revival workflows, inheriting Wielder/Antifragile doctrine instead of duplicating it.

1.3. **[External Projects](../../skills/wielder/architecture_skills/SKILL_EXTERNAL_PROJECTS.md)**
   *Scope:* Project-owned HOCON jobs, selection through context conf, and the boundary between project scripts and reusable module logic.

2. **[Wielder Ecosystem Guidelines](../../skills/wielder/config_skills/SKILL_ECOSYSTEM_GUIDELINES.md)**
   *Scope:* Multi-surface ecosystem topology, app-vs-deployment semantics, core-union ecosystem family contracts, thin phenotype overlays, dependency routing, concrete bootable ecosystems, and local WSL GPU cluster surface choices.

3. **[Workflow Validation Doctrine](../../skills/wielder/test_skills/SKILL_WORKFLOW_VALIDATION_GUIDELINES.md)**
   *Scope:* Front-and-center Wielder doctrine for treating workflow entrypoints as configurable integration, system, load, and production execution surfaces across ecosystems, surfaces, and stage tiers.

4. **[Antifragile Evolution During Live System Tests](../../skills/wielder/architecture_skills/SKILL_ANTIFRAGILE_EVOLUTION.md)**
   *Scope:* Treating live Wielder system tests as sanctioned engineering workbenches where real failures, operator feedback, reactive-system pressure, and workflow pressure guide small source/config improvements through managed entrypoints, with the local Reactive Manifesto as background vocabulary.

5. **[Wielder Scripting & Evaluation Skills](../../skills/wielder/script_skills/SKILL_WIELDER_SCRIPTS.md)**
   *Scope:* Thin Wielder orchestration scripts, configuration-driven filesystem operations, local action discipline, long-running handoffs, and backend CLI configuration from resolved HOCON.

5.0. **[Thermal Telemetry](../../skills/wielder/utility_skills/SKILL_THERMAL_TELEMETRY.md)**
   *Scope:* Thermal provider selection, hardware validation, adaptive pacing and worker leases.

5.1. **[Capability Surface Extraction](../../skills/wielder/utility_skills/SKILL_CAPABILITY_SURFACE_EXTRACTION.md)**
   *Scope:* Deriving the fullest honest operator-facing capability surface from an app, model, service, or module through typed contracts, config-owned defaults, shared projections, lifecycle events, artifact access, and validation ladders.

5.2. **[Code Scope Extraction](../../skills/wielder/utility_skills/SKILL_CODE_SCOPE_EXTRACTION.md)**
   *Scope:* Moving stable project-local helpers toward reusable Wielder SDK seams only when ownership, typed inputs, and plausible second clients are clear.

5.3. **[Functional Maximization](../../skills/wielder/utility_skills/SKILL_FUNCTIONAL_MAXIMIZATION.md)**
   *Scope:* Maximizing and auditing configurable tools, third-party models, services, and workflows for scenario coverage, advanced options, native output preservation, ecosystem boundaries, scientific honesty, fixture design, and inspectable knowledge extraction.

5.4. **[App Incorporation](../../skills/wielder/script_skills/SKILL_APP_INCORPORATION.md)**
   *Scope:* Incorporating, copying, reviving, or adapting an app/tool/model service from another repo or legacy codebase while preserving config ownership, ecosystem boundaries, fixtures, notebooks, and source provenance.

6. **[Local Hybrid Dev Workflow](../../skills/wielder/script_skills/SKILL_LOCAL_HYBRID_DEV_WORKFLOW.md)**
   *Scope:* Fast local app or service iteration against a full remote/provider ecosystem using thin hybrid overlays, local server/client/GPU-service restart discipline, provider-backed service probes, and clear handoffs for image, Kubernetes, Spark, or cloud runtime changes.

6. **[Wielder Imager & Staging Sandboxing](../../skills/wielder/ops_skills/SKILL_WIELDER_IMAGER.md)**
   *Scope:* Isolated Docker staging sandboxes, image build/push/runtime topology, committed-state image verification, build-surface detection, and workflow-driven image validation.

6.1. **[Uvenv Guidelines](../../skills/wielder/utility_skills/SKILL_UVENV_GUIDELINES.md)**
   *Scope:* uv-managed workspace Python environments, Wielder `uvenv` activation, VSCode/Pyright interpreter binding, shell-default isolation, and avoiding accidental inheritance from unrelated active virtualenvs.

6.2. **[Zshrc Guidelines](../../skills/wielder/utility_skills/SKILL_ZSHRC_GUIDELINES.md)**
   *Scope:* zsh startup files, project-local uvenv precedence, VSCode terminal isolation, prompt labels, and preventing global shell defaults from leaking between workspaces.

7. **[Git Versioning Guidelines](../../skills/wielder/ops_skills/SKILL_GIT_VERSIONING.md)**
   *Scope:* Agent-created commit provenance, adversarial pre-commit audit, super-repo/submodule commit order, and committed-state image/deploy version integrity.

8. **[Docker Skill](../../skills/wielder/ops_skills/DOCKER_SKILL.md)**
   *Scope:* Local Docker instability diagnosis for large images, Docker Desktop/WSL resource surfaces, buildx health, cache pressure, volume footprint, and safe prune levels.

9. **[Disk Cleanup](../../skills/wielder/ops_skills/SKILL_DISK_CLEANUP.md)**
   *Scope:* Safe local disk pressure triage across Docker build cache, unused images, Wielder staging sandboxes, Terraform provisioning clones, local buckets, and workstation caches.

9.1. **[WSL Cleanup](../../skills/wielder/ops_skills/SKILL_WSL_CLEANUP.md)**
   *Scope:* WSL disk-pressure recovery across Linux caches, Docker storage, active `unique_name` staging roots, `fstrim`, Windows-side VHDX compaction, and post-restart verification.

10. **[Spark Scalable Validation Doctrine](../../skills/wielder/test_skills/SKILL_SPARK_SCALABLE_VALIDATION_GUIDELINES.md)**
   *Scope:* Spark-specific doctrine for treating unit, integration, system, and load execution as one configurable validation family driven by the same pipeline core, source/sink contracts, and pressure settings.

11. **[Notebook Guidelines](../../skills/wielder/utility_skills/SKILL_NOTEBOOK_GUIDELINES.md)**
    Covers [reusable templates](../../skills/wielder/utility_skills/SKILL_NOTEBOOK_GUIDELINES.md#reusable-templates), study-specific copies, cell structure, script conversion, execution and verification.
    See [Notebook Catalog Organization](../../skills/wielder/utility_skills/SKILL_NOTEBOOK_CATALOG_ORGANIZATION.md) for inventory and navigation.

12. **[Raw Data Ingestion Tiering](../../skills/wielder/data_skills/SKILL_DATA_INGESTION_GUIDELINES.md)**
   *Scope:* Separating reusable protocol, transient experiment metadata, and empirical measurements; hashing protocol drift; keeping audit leftovers distinct from raw data tiers.

13. **[Table Schema Guidelines](../../skills/wielder/data_skills/SKILL_TABLE_SCHEMA_GUIDELINES.md)**
   *Scope:* Reusable table schema ownership, mandatory concise table/column descriptions, human-readable preview legends, and column ordering for inspection.

13.1. **[PySpark Guidelines](../../skills/wielder/data_skills/SKILL_PYSPARK_GUIDELINES.md)**
   *Scope:* PySpark/PySparker artifact jobs, Spark table IO, versioned HOCON job contracts, and Spark-backed ingestion, harmonization, materialization, and backfill boundaries.

14. **[Live Quality Assurance Testing](../../skills/wielder/test_skills/SKILL_TEST_GUIDELINES.md)**
   *Scope:* Mandating live endpoint validations over `unittest.mock` illusions, asserting PySpark O(1) dimensionality querying mathematically, using typed human-readable evidence reports for reactive distributed integration tests, and securely abstracting physical image sink footprints into `/tmp/` or ignored artifacts.

15. **[Reactive Distributed Integration Testing](../../skills/wielder/test_skills/SKILL_REACTIVE_DISTRIBUTED_INTEGRATION_TESTS.md)**
   *Scope:* First-principles live integration tests for distributed reactive flows, using simple node descriptions, provenance nuggets, explicit wait conditions, meaningful logs, and accumulated human-readable state reports.

16. **[Domain Scope & Boundary Preservation Constants](../../skills/wielder/architecture_skills/SKILL_SCOPE_GUIDELINES.md)**
   *Scope:* Task ownership, necessary cross-repository changes, scope boundaries and proportional validation claims.

17. **[Einstein Simplicity](../../skills/wielder/architecture_skills/SKILL_EINSTEIN_SIMPLICITY.md)**
   *Scope:* Clear explanations with technical terms beside plain meanings, and simple distributed orchestration with explicit ownership.

17.1. **[Wielder App Form](../../skills/wielder/architecture_skills/SKILL_WIELDER_APP_FORM.md)**
   *Scope:* Architectural form doctrine for Wielder apps as domain or subdomain functionality expressed into ecosystem phenotypes through modes, including service, Spark, ingestion, harmonization, materialization, aggregate reactive step mixes, source-transform-sink pipeline form, minimal app config, core ecosystem contracts, aggregated workflows, and thin surface wrappers.

17.2. **[Wielder App Creation](../../skills/wielder/architecture_skills/SKILL_WIELDER_APP_CREATION.md)**
   *Scope:* Create an app or add a placement using a working app as a slate. Trace config inheritance, reuse deployment machinery and prove lifecycle compatibility across contexts.

18. **[Naming Doctrine](../../skills/wielder/utility_skills/SKILL_NAMING_GUIDELINES.md)**
   *Scope:* Cohesive names, visible side effects, consequential state distinctions and safe API renames.

- **[Stage Execution](../../skills/wielder/architecture_skills/SKILL_STAGE_EXECUTION.md)**
  Keep computations independent of scheduling and select bounded execution per ecosystem.

19. **[Stepping Stone Parcelling Strategy](../../skills/wielder/architecture_skills/SKILL_PARCELLING_GUIDELINES.md)**
   *Scope:* Forbidding massive multi-file refactors and requiring incremental, test-gated stepping stones with explicit builder-to-skeptic handoff boundaries.

20. **[Handoff Protocol & Reporting](../../contracts/handoffs/SKILL_HANDOFF_PROTOCOL.md)**
   *Scope:* Formalizing the structured communication standard (Blue Team Proof vs Red Team Report) that must be passed natively between personas during context wiping to ensure execution tracing is never hallucinated.

21. **[Antifragile Planning](../../skills/wielder/agent_human_skills/SKILL_ANTIFRAGILE_PLANNING.md)**
   *Scope:* Convex, evidence-first planning for operating systems, with maturity honesty, config forensics, explicit approval boundaries, and plan/execution separation.

22. **[Grill Me](../../skills/wielder/agent_human_skills/SKILL_GRILL_ME.md)**
   *Scope:* One-question-at-a-time adversarial plan interrogation, with repository inspection before asking and a recommended answer for every question.

23. **[Operator Alignment](../../skills/wielder/agent_human_skills/SKILL_OPERATOR_ALIGNMENT.md)**
   *Scope:* Compressing repeated operator corrections and repository evidence into durable config, docs, tests, glossary terms, and task handoffs without relying on chat memory.

24. **[Security Guidelines](../../skills/wielder/ops_skills/SKILL_SECURITY_GUIDELINES.md)**
   *Scope:* Security, secrets, IAM/RBAC, runtime identities, cross-cloud credentials, and stage-tier naming for permission-bearing resources.

25. **[Security Versioning Gate](../../skills/wielder/ops_skills/SKILL_SECURITY_VERSIONING.md)**
   *Scope:* Pre-commit security/versioning audit for reusable framework repositories, clean trunk baselines, and branch contamination cleanup.

26. **[Clarity and Concision](../../skills/wielder/utility_skills/SKILL_CLARITY_AND_CONCISION.md)**
    Covers writing and revising explanations, [operator decisions](../../skills/wielder/utility_skills/SKILL_CLARITY_AND_CONCISION.md#operator-decisions), plan reviews and handoffs.

27. **[Agent Partner Communication](../../skills/wielder/agent_human_skills/SKILL_AGENT_PARTNER_COMMUNICATION.md)**
   *Scope:* External stakeholder messages where an agent speaks as a named partner to a human operator, preserving attribution, clear review asks, and non-impersonating Slack/email/doc tone.

28. **[WJobBard Guidelines](../../skills/wielder/script_skills/SKILL_WJOBBARD_GUIDELINES.md)**
   *Scope:* Scheduled or event-triggered Wielder jobs, lifecycle/result events, payload target references, and provider-backed runtime handoffs.

29. **[Service Deployment Guidelines](../../skills/wielder/script_skills/SKILL_SERVICE_DEPLOYMENT_GUIDELINES.md)**
   *Scope:* Service-named image and deploy entrypoints, plan/apply/run/delete/monitor command shape, image provenance, WJobBard composition, and hosted runtime boundaries.

30. **[Provisioning Guidelines](../../skills/wielder/ops_skills/SKILL_PROVISIONING_GUIDELINES.md)**
   *Scope:* Durable infrastructure planning and provisioning across provider surfaces, including cross-cloud dependency checks, workload identity federation, and links to Terraform, Kubernetes, WJobBard, storage cloning, security, imaging, and monitoring surfaces.

31. **[Model Artifact Provisioning](../../skills/wielder/ops_skills/SKILL_MODEL_ARTIFACT_PROVISIONING.md)**
   *Scope:* Generic workstation model tooling, app-owned model artifact provision steps, idempotent existing-cache behavior, and WClone/rclone/Hugging Face/Ollama cache surfaces.

32. **[Context Initiation Alignment](../../skills/wielder/agent_human_skills/SKILL_CONTEXT_INITIATION_ALIGNMENT.md)**
   *Scope:* Proportional workspace orientation, repository ownership and task-specific doctrine selection.

33. **[Context Recovery Alignment](../../skills/wielder/agent_human_skills/SKILL_CONTEXT_RECOVERY_ALIGNMENT.md)**
   *Scope:* Recovering intent and current state from repository evidence, resuming within existing authorization, and clarifying material ambiguity.

34. **[Antifragile Workstation Control Plane](../../skills/wielder/ops_skills/SKILL_ANTIFRAGILE_WORKSTATION_CONTROL_PLANE.md)**
   *Scope:* Designing, rebuilding, and recovering a human workstation that also acts as an infrastructure control plane, with explicit local-state taxonomy, auth/tooling validation, snapshots, and crash-recovery discipline.

35. **[Remote Workstation](../../skills/wielder/ops_skills/SKILL_REMOTE_WORKSTATION.md)**
   *Scope:* Remote Ubuntu workstation path geometry, dev/prod checkout roles, local-vs-remote handoff discipline, and secure site run/exposure planning.

36. **[MCP Browser Bridge](../../skills/wielder/utility_skills/SKILL_MCP_BROWSER_BRIDGE.md)**
   *Scope:* Connecting WSL-hosted Codex sessions to authenticated Windows Chrome profiles through Playwright MCP extension mode, including HTTP endpoint registration, host routing, validation, and common failure recovery.

37. **[Task Management White Paper](../../skills/wielder/utility_skills/TASK_MANAGEMENT_WHITE_PAPER.md)**
   *Scope:* Goal lineage, task parcelling, atomic execution visibility, compartmentalized access, ownership traceability, review roles, and asynchronous coordination doctrine.

38. **[Org Task Wielding](../../skills/wielder/utility_skills/SKILL_ORG_TASK_WIELDING.md)**
   *Scope:* Wielding task-management, messaging, documentation, diagramming, reporting, and adjacent organizational systems so configured third-party platforms advance explicit goals from the task-management white paper.

39. **[Monday MCP](../../skills/wielder/utility_skills/SKILL_MONDAY_MCP.md)**
   *Scope:* Connecting WSL-hosted Codex to monday.com through monday.com's MCP server, including Windows token bridging, local stdio registration, validation, and common failure recovery.

40. **[Wielder Handoff & Operator Command Reporting](../../skills/wielder/script_skills/SKILL_WIELDER_HANDOFF.md)**
   *Scope:* Wielder-style operator handoffs with config-owned intent, root-safe absolute commands, plan/apply/test reporting, and clear separation between agent-internal validation commands and human-run commands.

40.1. **[Wield Documentation](../../skills/wielder/script_skills/SKILL_WIELD_DOCUMENTATION.md)**
   *Scope:* Creating and maintaining project `wield_docs/` trees with current-directory-agnostic lifecycle handoffs, `-t` test handoffs, config-owned intent, expected evidence, and links to source tests.

41. **[Consulting Mode](../../skills/wielder/agent_human_skills/SKILL_CONSULTING_MODE.md)**
   *Scope:* Provisional architectural discussion, conflicting hypotheses, tradeoff exploration, and decision hygiene without turning operator indecision into implementation, config, or downstream handoff residue.

41. **[Runtime Event Logging](../../skills/wielder/ops_skills/SKILL_RUNTIME_EVENT_LOGGING.md)**
   *Scope:* Framed operator-readable logs for long-running workers, Kafka consumers, Spark jobs, and Wielder launchers, including lifecycle events, stable identifiers, busy heartbeats, and failure stack trace preservation.

## Related Catalogs

- **[Resolved Wielder Config](../configuration/RESOLVED_CONFIG.md)**
  *Scope:* Forensic guide for inspecting the resolved config contract before changing Python code.

- **[Wieldable Functionalities](WIELDABLE_FUNCTIONALITIES.md)**
  *Scope:* Growing index of reusable operator-facing Wielder capabilities such as Terraform provisioning, Kubernetes workloads, storage cloning, and runtime CLI configuration.
