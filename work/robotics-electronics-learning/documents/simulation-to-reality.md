# Simulation-to-reality product strategy

## Accepted value direction
Shorten the bridge from simulation to real devices. Teach engineering through interactive experimentation, not generic course consumption. The goal is transferable competence, not maximum fidelity for its own sake. Electronics-first, then embedded, automation, robotics and physical product engineering.

## Proposed progressive fidelity
| Stage | Learning objective | Example |
|---|---|---|
| Conceptual | Isolate a principle | Ideal RC model |
| Behavioral | Explore nonideal behavior and operating limits | Datasheet-based tolerances and nonlinearities |
| Device-specific | Use identifiable real components and tools | Real pinouts, firmware, virtual instruments |
| Physical | Build, measure and debug | Low-voltage prototype and comparison to prediction |

Authors select fidelity based on the objective. Disclose omitted phenomena, validity ranges and measurement uncertainty. Discrepancies become learning opportunities. Physical implementation is not another simulation level.

## Proposed reusable device registry
Manufacturer/model/revision, source/license, physical representation, pin mapping, parameters, behavioral models, environmental limits, simulation compatibility, verification evidence, procurement references and version history. Distinguish generic model, datasheet-derived model and physically checked model. Community contributions require human review; no claim of universal coverage or equivalence.

## Proposed learning flow
Learn → experiment → design with real parts → validate within model limits → export build artifacts → physical assembly → measure and compare. Candidate export: BOM, wiring, firmware where compatible and test checklist. Hardware partnerships, kits and model datasets are future options, not decisions.

## Validation
Compare simulation-only versus simulation-to-physical learning on independent completion, debugging time, safety and measured/predicted behavior. Define baselines, component constraints, tolerance and acceptable error before experiments. Verify education value, authoring cost and maintenance burden. No pilot results yet.

## Accepted refinement — 2026-12-08
PD-12–21: operational fidelity, shared project state, reusable multi-representation devices, independent physical build success, integrated workflow and interactive 3D where applicable. Rendering does not determine electrical behavior. See [virtual engineering workspace](virtual-engineering-workspace.md). Specific model contracts and fidelity thresholds remain proposed.
