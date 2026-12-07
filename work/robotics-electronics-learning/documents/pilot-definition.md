# Virtual electronics laboratory — pilot definition

## Purpose and boundary
Validate one complete simulation-first learning loop: human-authored academic content, interactive 3D engineering devices, real electrical simulation, behavioral assessment and a corresponding physical build. The pilot is a vertical product slice; broader MVP scope remains unknown.

## Accepted curriculum direction (PP-01, PP-02)
| Lab | Topic | Learning outcome |
|---|---|---|
| 01 | Electrical foundations | Voltage, current, resistance, polarity, breadboard connectivity and LED/resistor circuit |
| 02 | Dynamic circuit behavior | RC transient response, time constants, waveform measurement |
| 03 | Electronic switching | Transistor control signals, saturation and load switching |
| 04 | Electromechanical systems | DC motor, inductive load and protection circuit behavior |
| 05 (optional) | Embedded control | Firmware and PWM actuator control |

First runtime PoC implements only Lab 01 OR Lab 02. Choose based on engine support, physical test simplicity and educational coverage. Subsequent labs are progressive curriculum direction, not first PoC backlog.

## Pilot experience and scope
Academic material and virtual workspace coexist. Author configures initial circuit state, permitted components, parameters, guidance and assessment conditions. Learner can independently modify circuit outside guided mode. Synchronized schematic, 3D breadboard and measurement views use one project state.

In scope: human-authored material, interactive 3D devices/terminals and wiring, shared topology, actual electrical solver, virtual instrument, functional homework assessment, corresponding real-device BOM and build instructions, minimal code-first SDK, AI-assisted author workflow, and independent second-author contribution.

Deferred: full visual author editor, public marketplace, comprehensive MCU emulation, advanced physics/robotics, learner-facing AI tutor and generic LMS features.

## Two PoCs (PP-03–05)
| Deliverable | Goal |
|---|---|
| Engineering Runtime | Shared circuit state, synchronized 2D/3D, wiring, solver and instrument behavior |
| Educational Authoring | Executable lessons, assignment assertions, reusable device assets, author review and AI-assisted code-first creation |

Both share an engineering project model. Specify runtime first; no final stack, contract or implementation has been approved.

## Milestones
| ID | Deliverable | Validation |
|---|---|---|
| M1 | Shared engineering project model | Consistent connectivity across views |
| M2 | Interactive 3D breadboard | Correct terminal selection and wiring |
| M3 | Electrical simulation | Compare results to analytical/reference solutions |
| M4 | Virtual instruments | Measurements reflect solver state |
| M5 | Executable lesson SDK | New lesson without platform-core changes |
| M6 | Functional assessment | Correct and incorrect circuits distinguished |
| M7 | Physical transfer | Corresponding real low-voltage circuit built and measured |
| M8 | Independent author contribution | Second author creates a working lesson using existing infrastructure |

M1–M4 primarily runtime; M5–M6 primarily authoring; M7–M8 end-to-end validation. Sequence is planning guidance, not time estimates.

## Candidate experimental acceptance thresholds
| Metric | Initial target | Clarification required before validation |
|---|---|---|
| Electrical calculations | Within 1% of analytical reference for supported ideal circuits | Reference conditions, units and absolute tolerance near zero |
| Independent build success | At least 80% of pilot learners | Cohort, baseline, permitted help, task and time window |
| Authoring extensibility | New lessons require no platform-core modifications | Define extension points and independent author review |
| Device reuse | Same definition in at least three labs | Evaluate across curriculum, not first single-lab PoC |
| Desktop rendering | Sustained ≥30 FPS on defined reference hardware | Hardware/browser, scene, measurement window and load |
| Basic simulation execution | Client-side | Solver, supported circuit class and fallback |
| Asset provenance | 100% of published assets have source and license documented | Verify distribution rights and versioned provenance |

All are candidate targets, not observed results or external benchmarks. Physical model accuracy requires separate component-specific tolerances, measured conditions, instrument uncertainty and safety review. Use low-voltage, current-limited hardware and appropriate supervision; simulation is not safety certification.

## Exit criteria
Working runtime and authoring PoCs; bounded learning task and physical comparison; independent second author; documented reproducibility, licenses, measured cost and limitations. Refine curriculum and MVP only after evidence. Commercial demand, retention, author economics and pricing remain open.
