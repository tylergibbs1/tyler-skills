# Architecture discovery and performance-first engineering

Read when designing a new system, improving an existing architecture, or investigating an apparent feasibility failure.

## 1. Translate a problem into a measurable capability

Write a one-sentence opportunity: "For [user or application] under [conditions], deliver [task outcome] beyond [current alternative] by removing [bottleneck]."

For a product, separate the outcome (e.g. completing a task faster) from its proxy (e.g. peak electrical power). Find the cost and limitations of the workaround. For scientific research, replace the buyer and economics with the phenomenon, competing explanation and practical or scientific significance.

Create a constraint register:

| Constraint | Classification | Source | Value/range | Consequence |
|---|---|---|---|---|
| Conservation or material limit | Physical | Equation/measurement | With units | Binding |
| Safety/explicit user limit | Hard | Requirement | With units | Binding |
| Incumbent rating | Reference | Datasheet | With units | Baseline, not ceiling |
| Desired improvement | Exploratory | Hypothesis | Range | Sweep, then confirm |
| Price or performance threshold | Customer/assumed | Evidence or estimate | Range | Sensitivity |

An arbitrary ceiling is a potential false negative. An actual physical or safety ceiling is not negotiable.

## 2. Search the mechanism space, not just parameter space

Draw functional blocks: source, conversion, transport, storage, sensing, control, output, losses, environment. Identify which block limits the outcome and why.

Consider these moves only where a physical explanation exists:

- Localize a resource or reaction path instead of building infrastructure around the device.
- Decouple peak from average demand with a suitable buffer; check duration, recovery, sustained energy balance, and whether scheduling is cheaper.
- Extract or redistribute heat instead of demanding more performance from a thermally constrained component.
- Measure the desired physical outcome rather than a proxy; use feedback to make new performance controllable.
- Substitute estimation or calibration for unnecessary mechanical precision, provided observability and uncertainty permit.
- Integrate functions and eliminate components, not simply add programmability.
- Change operating mode, geometry, coupling or material; account for transition cost and failure behavior.
- Move to an adjacent application whose workload or value genuinely fits the mechanism.

First estimate an idealized bound. Then include actual losses, component limitations, packaging, transitions and environmental constraints. Do not mistake an ideal oracle for a deployable controller.

For complementary mechanisms, use matched ablations: baseline, A only, B only, A+B. Measure the actual task outcome. An interaction is meaningful only if the combined design provides additional value beyond the individual interventions, after accounting for costs and uncertainty.

## 3. Use a hierarchy of model fidelity

| Stage | Typical work | Advancement criterion |
|---|---|---|
| Analytical | Bounds, units, conservation, geometry, observability | Meaningful capability remains possible |
| Reduced order | Equivalent circuits, lumped dynamics, calibrated response | Candidate improves a useful outcome |
| Detailed | Domain-appropriate FEM, dynamics, CFD or experiments | Decisive predictions withstand validation |
| System | Workload replay, reliability, cost, integration | Advantage survives complete-system accounting |
| Prototype | Instrumented, reviewed decisive experiment | Expected information justifies resources |

Choose the appropriate solver for the physics, not the most familiar application. Do not build a simulator when an existing tool is suitable. Do not use structural analysis as proof of thermal, electromagnetic, acoustic, fatigue or dynamic behavior outside its supported analysis.

If a surrogate or optimizer selects a finalist, independently re-evaluate it with the appropriate higher-fidelity model. Examine whether the design falls outside the calibration domain or exploits numerical artifacts.

## 4. Keep baselines fair

Run the strongest conventional design and the candidate on identical tasks with consistent measurement and assumptions. Use both matched-resource and matched-task comparisons if they answer different decisions.

Include passive solutions, optimized software/control, existing premium products, external infrastructure and straightforward scaling when appropriate. A gain over a deliberately weak baseline is not a product advantage.

Compare actual achieved task performance, not only intermediate metrics. Report separate results for unfavorable workloads. If a candidate meets a different, newly identified use case, register a new hypothesis; do not count that as a success against the original.

## 5. Search and interpret the Pareto frontier

Explore broad but physically plausible ranges. Include an ideal upper bound and incumbent designs. Inspect the search for truncation: which parameters hit their min/max, and why were those limits chosen? Extend promising nonphysical-limit boundaries within the authorized budget. A frontier at the edge of the chosen range is not evidence that the best achievable design was found.

Report absolute metrics, incremental gains, uncertainty and complete cost rather than an arbitrary weighted score. Separate peak versus sustained operation, headline performance versus useful workload, and prototype cost versus production cost.

For customer-facing research, test premium and constrained-installation segments separately. Work backward from credible value to a maximum installed cost and maximum allowable BOM. Record the commercial evidence gap and do not assume a premium price simply because a design is faster.

## 6. Illustrative examples (hypothetical, not measured results)

**Pulsed thermal processing.** A conventional tool tops out at 2 kW. A study that only searches 0–2 kW can never discover whether 6 kW pulses produce a qualitatively different outcome. Expand the peak range subject to electrical, thermal and safety bounds; model actual tasks and recovery. Evaluate direct temperature feedback alone and with extra power. Compare against a higher-capacity supply and optimized conventional control. If the workload demands 6 kW continuously, storage does not fix an undersized average supply.

**Precision motion.** A low-cost robotic stage lacks accuracy for a target task. Compare local sensor feedback, mechanical stiffness, an external correction stage and a conventional precision stage. Do not assume software can correct unobservable errors or deformation outside its correction bandwidth. If a passive design already delivers the required accuracy, the new architecture must provide another meaningful benefit.

**Near-miss economics.** A candidate costs 110 units against a justified ceiling of 100. Diagnose the dominant cost, explore integration or a different mechanism and calculate a credible cost-reduction route. If the candidate's performance is identical to a simpler baseline, reducing price alone may still leave no reason to build it. Do not treat 10% over budget as either automatic abandonment or automatic success.

## Engineering references

These are methodological anchors, not a claim of formal compliance:

- NASA Systems Engineering Handbook, design solution definition and trade studies: https://www.nasa.gov/reference/4-4-design-solution-definition/
- NASA Standard for Models and Simulations (NASA-STD-7009): https://standards.nasa.gov/standard/nasa/nasa-std-7009
- NIST/SEMATECH e-Handbook of Statistical Methods: https://www.itl.nist.gov/div898/handbook/
