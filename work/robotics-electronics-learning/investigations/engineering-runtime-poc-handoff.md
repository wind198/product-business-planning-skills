# Engineering Runtime PoC — next-session handoff

Status: specification pending. This is a work plan, not an approved architecture or code implementation.

## Resume sequence
1. Read project README, state/checkpoint.yaml, state/workflow.yaml, knowledge/facts and knowledge/decisions; use current main and preserve history.
2. Read documents/pilot-definition.md, documents/virtual-engineering-workspace.md, documents/simulation-to-reality.md, investigations/unified-electronics-workspace.md and investigations/open-source-3d-engineering.md.
3. Draft Engineering Runtime PoC specification for review. Resolve only questions necessary for first LED/resistor or RC experiment; record assumptions and alternatives. Do not expand to full motor curriculum or MVP.
4. After approval, plan implementation and validation; then draft Educational Authoring PoC specification. Benchmark competitor workflows and evaluate authoring economics in parallel planning where appropriate.

## Specification deliverables
| Area | Required design questions |
|---|---|
| Experiment | Select first circuit and learning objectives; component variants, safe voltage/current, physical reference and failure cases |
| Shared circuit model | Evaluate Circuit JSON and existing representations; stable IDs, device instances, terminals, breadboard connectivity, nets, parameters, layout vs topology, serialization, revision/state ownership |
| Device contract | Geometry/asset references, physical dimensions and terminal positions, interaction, electrical model binding, controls, provenance, validity and verification; separate rendering from simulation |
| 3D runtime | Evaluate stable Three.js/React Three Fiber, GLB/glTF, existing KiCad/Antmicro/JSCAD assets; selection, placement, wiring, terminal snapping, camera and accessibility |
| Schematic view | Reuse existing viewer/editor where feasible; synchronization and cross-selection; avoid divergent circuit models |
| Solver | Evaluate ngspice WASM/EEcircuit and CircuitJS; netlist mapping, DC/transient coverage, errors, numerical validation, browser execution and fallback; do not implement custom solver prematurely |
| Measurements | Instrument interaction and mapping to solver outputs; units, sampling, timebase, invalid circuit handling |
| Lesson boundary | Minimal public APIs for initial state, allowed devices, controls, observable behavior and assertions; authoring system spec follows |
| Testing | Model round trips, netlist equivalence, deterministic fixtures, reference calculations, physical measurements, rendering performance, license/provenance audit |
| Implementation plan | Bounded milestones, dependencies, deliverables and explicit stop/go gates; no unverified versions or estimates |

## Decisions still open
Exact first experiment, engine and versions, circuit schema, initial device set, rendering baseline, physical test procedure, numerical tolerances and implementation repository. Keep pilot separate from commercial MVP. Authoring, learner and market validation remain pending.

## Suggested next-chat prompt
Read https://github.com/wind198/product-business-planning-skills on main. Focus on work/robotics-electronics-learning. Resume from state/checkpoint.yaml and investigations/engineering-runtime-poc-handoff.md. Draft the Engineering Runtime PoC specification, following accepted decisions and leveraging mature open-source packages. Do not implement until specification is reviewed.
