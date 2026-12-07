# Electronics simulation ecosystem and physical transfer

Prior research from product pages/documentation, not hands-on testing. All capabilities, licensing and current commercial availability require verification before selection.

| Candidate | Investigation focus |
|---|---|
| [CircuitJS](https://falstad.com/circuit/) / [JS interface](https://circuitjs1.falstad.com/circuit/doc/js-interface.html) | Interactive circuits, measurements, control API; GPL implications |
| [ngspice](https://ngspice.sourceforge.io/shared.html) | Quantitative analog analysis, shared-library API, license notices |
| [PhET](https://phet.colorado.edu/en/licensing) | Concept visualization, community activities, commercial licensing |
| [Wokwi](https://docs.wokwi.com/) | MCU/peripheral simulation, analog limits, integration rights |
| [AVR8js](https://github.com/wokwi/avr8js) | Browser AVR emulation; validate license and coverage |
| [Renode](https://github.com/renode/renode) | Firmware simulation and automated tests |
| Modelica/OpenModelica, Jupyter, KiCad, Arduino | Adjacent modeling, authoring and real hardware ecosystems |

Direct competitor leads: [Zen Circuit Lab](https://zencircuitlab.com/), [Breadboard Simulator](https://breadboardsimulator.com/), [OhmLens](https://ohmlens.com/), [de:volt Learn](https://learn.devoltapp.com/), [CircuitLab](https://www.circuitlab.com/), [Experimenters](https://experimenters.app/), [Tinkercad Circuits](https://www.tinkercad.com/circuits). Compare actual course/lab integration, author extensibility, component fidelity, assessment, BOM/firmware transfer, physical practice, licensing and revenue. Published features do not establish a gap or traction. See [hands-on vs virtual labs study](https://doi.org/10.3390/info15110672).

## Proposed investigation and spike
- RC circuit executable lesson: explanation, interactive model, waveform, assignment and assertions; ideal model explicitly labeled.
- Evaluate engine integration before custom solvers. Compare browser/runtime limits, numerical accuracy, reproducibility, APIs, license, maintenance and author effort.
- Device-specific model pilot: select accessible low-voltage component, record manufacturer/model/revision, datasheet/parameters, pinout, constraints and validity domain; compare predicted vs measured behavior with documented conditions and tolerances.
- Transfer deliverables: compatible BOM, wiring/pin mapping, firmware if applicable, test procedure and measurement comparison. No universal device fidelity or firmware compatibility claimed.
- Safety: simulation is not certification; physical work requires suitable supervision, safe voltage/current limits, component ratings and explicit instructions, especially for younger learners.
- Record cost, time-to-build, time-to-debug, model error and independent learner transfer. Thresholds and sample design pending.

PD-01–06 (executable lesson, electronics fundamentals, reuse, community authors, simulation-first not only, extensible infrastructure) and PD-07–11 (transferability, fidelity progression, device registry, traceability, physical competence) were discussed; core direction approved, detailed mechanisms remain proposed.

## Follow-up investigations — 2026-12-08
See [competitive workflow analysis](competitive-workflow-analysis.md), [unified electronics workspace](unified-electronics-workspace.md), and [open-source 3D engineering](open-source-3d-engineering.md). These record follow-up research and evaluation candidates; no tests executed.
