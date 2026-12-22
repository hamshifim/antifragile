---
name: thermal-telemetry
description: Select and validate Wielder thermal providers, workload pacing, cooling holds and fail-closed lease enforcement.
---

# Thermal telemetry and throttling

Use this skill for runtime_stats, runtime_guard, adaptive_pacing and Wielder
workloads that depend on fresh host observations.

## Ownership

- The app declares CPU, GPU or mixed work. The host wrapper supplies the
  collector, sensor names, hard limits and sampling intervals. Identify the
  host of the physical device before selecting a collector. A pod can be
  remote from the process that owns the lease.
- Read the plan before launch. Verify the context, test identity, reference,
  volume, concurrency, workload device, selected provider and retention.
- Keep acquisition separate from decisions. Give the pacer and cooling hold
  the same observation as the hard guard. CPU pacing can ignore the GPU
  while every required GPU limit remains enforced.
- Authorize workers only until the observation expires. Include acquisition
  time in that budget. Revoke the lease on sensor failure, storage failure,
  timeout and shutdown. Never use the last good reading as a new sample.

## Provider selection

Use wielder/util/thermal_telemetry.py and the RuntimeStatsConfig contract.
Keep legacy GPU sampling for unspecified, GPU and mixed workloads unless
the caller requests a passive route. CPU work must avoid direct GPU queries.
Bind each required GPU index explicitly via passive_gpu_zones. Validate names
and units on the machine. A graphics thermal zone can measure a different
component than a GPU die. Firmware may return a placeholder while asleep.

- windows uses named Windows thermal counters, including the existing WSL
  CPUZ and GFXZ mapping. hp_bios is an explicit optional firmware collector.
  For HP the windows_thermal_zones list contains the firmware host names
  and passive_gpu_zones maps GPU indices to firmware sensor names.
- linux reads thermal zone types. Verify uniqueness on multi-device hosts.
- nvidia invokes nvidia-smi and may wake the device. Never use this as a
  fallback after a passive query fails.
- require_thermal_events rejects polling-only collectors. A log or cooling
  state notification alone cannot guarantee a temperature threshold.
  A future event provider must verify threshold coverage, device identity,
  liveness, expiry and bounded cancellation before advertising support.

## Extending and testing

For UnsupportedTelemetryError, inspect the actual OS, device and exposed
interfaces. Implement the smallest compatible provider and register its
capabilities. Preserve existing bindings and error semantics. Investigate
permissions and missing tools for SensorUnavailableError. Reject stale,
ambiguous or invalid measurements. Never relax a ceiling to complete a test.

Compare idle baseline, OS, firmware and direct queries at a fixed cadence.
Keep power plan, displays and workload constant, alternate query order,
allow cooling between trials, and record device power states and latency.
A device already in D0 gives no wake-up evidence. Latency alone cannot
establish energy usage. Preserve and restore any approved temporary settings.

Test hold entry, consecutive cool releases, stale leases, invalid readings,
emergency ceilings and unsupported hardware with controlled inputs. Use
a fresh small Wielder test run for real enforcement, inspect its trace and
verify output hashes. Record cache hits and any paths exercised only in tests.

## Observed on HP ZBook Fury 16 G11 under WSL

During the Noemie thermal smoke run, GFXZ fell from 66 to 37 to 25 °C in
two intervals, then returned to the mid 60s. A positive, fresh counter
can still represent a firmware placeholder. The guard compares the reported
value to its ceiling and cannot independently detect that condition.
Keep direct telemetry on GPU workloads. Verify a suspected placeholder with
independent evidence before defining a device-specific rejection rule.
Avoid a universal 25 °C cutoff. An HP BIOS reading taken between Windows
samples cannot establish which query woke the device.

## TODO · Verify GPU sleep and temperature accuracy

- [ ] Repeat baseline, Windows, HP and NVIDIA trials starting from confirmed
  GPU sleep. Record residency and energy with an independent observer and
  repeat under a fixed display setup. The D0-only trials measured latency.
- [ ] Match GFXZ and HP readings to an independent temperature source across
  sleep and wake transitions. If a placeholder is confirmed, reject it for
  that hardware profile and test lease revocation without waking the GPU.
- [ ] Check whether firmware can deliver temperature threshold notifications
  at the configured limits before enabling event-driven monitoring.
