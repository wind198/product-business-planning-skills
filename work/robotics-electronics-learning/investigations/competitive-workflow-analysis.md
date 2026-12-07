# Competitive analysis — operational fidelity

Published product descriptions and prior discussion, not hands-on benchmarks. Links and claims need fresh verification before external use. No market gap or traction established.

| Competitor / precedent | Reported capability | Test to perform |
|---|---|---|
| [Zen Circuit Lab](https://zencircuitlab.com/about) | Real parts, interactive lessons, guided bench builds and projects | Trace component model, physical build and community workflow |
| [Breadboard Simulator](https://breadboardsimulator.com/) | 3D breadboard, analog simulation, embedded targets, courses | Test wiring continuity, model accuracy and author extensibility |
| [de:volt Learn](https://docs.devoltapp.com/learn) | Guided exercises, circuit assessment and classroom capabilities | Test behavioral grading and external authoring |
| [OhmLens](https://ohmlens.com/) | Interactive circuit explanations | Test transition to independent physical projects |
| [Digilent](https://digilent.com/blog/getting-the-most-out-of-your-analog-discovery-lab-3/) | Physical instruments, curriculum and simulation comparison | Compare instrument operation and measurement workflows |
| [VISIR](https://doi.org/10.1109/TLT.2012.20) | Remote real circuits and measurement | Evaluate cost, availability and operational fidelity |
| [PhET](https://phet.colorado.edu/en/activities/contribution-guidelines) | Community educational activities | Compare contribution granularity and review |
| [Wokwi](https://docs.wokwi.com/chips-api/getting-started) | Extensible simulated devices | Compare model reuse, [agent integration](https://docs.wokwi.com/wokwi-ci/mcp-support) and hardware transfer |

[VISIR limitations research](https://www.mdpi.com/2813-8856/2/4/20) is a lead for distinguishing operating real hardware remotely from a realistic learning experience.

## Implications
Real parts, 3D, AI agents, assessment, open components and real measurements each have precedents. Do not equate feature integration with defensibility without benchmark evidence. Compare end-to-end learning workflows using the same task and measure time to working physical circuit, independent completion, debugging effort, author time, component reuse, model error and cost per successful lab. Operational fidelity is the priority: meaningful transferable actions, not just visual realism or numerical precision.

Candidate pilot: low-voltage transistor-controlled DC motor, or simpler RC circuit for initial integration. Establish safe operating limits, supervision, tolerances and test procedures before physical work.
