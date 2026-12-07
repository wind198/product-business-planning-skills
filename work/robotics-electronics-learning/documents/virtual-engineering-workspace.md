# Virtual engineering workspace — product strategy

## Accepted direction
A virtual laboratory with integrated human-authored teaching, community assets and AI-assisted authoring. Use 3D where meaningful to transfer real-world device identification, pin mapping, instrument operation and assembly skills; retain schematic and analytical views for topology, mathematics and measurements. Prioritize operational fidelity and independent physical implementation over photorealism. Reuse existing engineering infrastructure before proprietary development.

## Proposed architecture boundary
A shared engineering project model contains device identity, electrical connections, parameters and firmware references. Schematic, physical workspace and analytical views synchronize to this state; layout and rendering never substitute for the simulation solver. Specialized engines supply behavior and measurements. A reusable device registry links physical assets, schematic symbol, pin mapping, model, controls, limitations, datasheet and verification evidence. Evaluate Circuit JSON and existing libraries first; no final architecture approved.

## Preferred evaluation baseline
Three.js / React Three Fiber, GLB/glTF, existing CAD/parametric geometry and community asset generation. Latest stable compatible versions, permissive assets where possible, explicit asset-level licensing, and future OpenUSD/SimReady interoperability investigation. See technical investigations. No selected versions or universal compatibility claims.

## Candidate experiment
One human-authored electronics lesson with author review, interactive 3D/schematic, actual electrical simulation and measured output, behavioral assignment and safe physical build using corresponding components. RC circuit for simple integration or transistor DC motor control for richer transfer; choose after spike. Minimal author tooling, no broad course marketplace, no universal simulation or robotics suite.

Measure independent physical build completion (primary educational metric), time to working device, debugging time, simulation-to-measurement error within defined conditions, author time-to-publish, device reuse, and cost per completed practical lab. Define thresholds, baseline and safety review before pilot. No results or committed MVP.

## Pilot decision update — 2026-12-08
See [pilot definition](pilot-definition.md) and [runtime PoC handoff](../investigations/engineering-runtime-poc-handoff.md). Pilot direction accepted; exact first experiment, architecture and dependencies remain open.
