---
name: conducting-r-and-d
description: >-
  Conduct rigorous, iterative applied research, engineering R&D, invention,
  architecture discovery, simulation-first feasibility studies and audits of
  failed experiments. Use when asked to invent or improve a physical product,
  test a research hypothesis, find a performance breakthrough, run an R&D
  program, diagnose a failed prototype, or revisit a premature no-go. Separates
  capability discovery, validation and commercial engineering; explores
  alternatives before stopping. Not for routine literature summaries, ordinary
  feature implementation, or simple factual questions.
license: MIT
metadata:
  version: "1.0.0"
---

# Conducting R&D

An R&D team discovers what is possible, explains why an approach fails, invents a better approach, and tests it. It is neither a one-shot feasibility committee nor an advocate for a predetermined invention.

**Find the breakthrough; then engineer the economics.** Start with a real problem and physical or scientific constraints, not an arbitrary ceiling inherited from existing products. Keep safety, laws of nature, explicit user requirements and resource budgets binding throughout. A premium capability is a hypothesis about value, not permission to ignore cost or invent demand.

## First, scope the mission

Identify the intended outcome, intended user or scientific question, strongest alternative, decision to be made, permissible experiments and available tools. Inspect existing reports and code when continuing a project. Record the evidence cutoff, research budget, hard constraints, and assumptions. Ask only for genuinely blocking details; otherwise state reasonable defaults. For an open-ended study, start with analytical bounds and a few decisive experiments, not an exhaustive solver campaign.

Choose the relevant mode:

- **Discovery:** search broadly for mechanisms, architectures and unexpected capability. Keep exploratory findings labeled.
- **Confirmation:** freeze a specific hypothesis, primary metric, baseline, acceptance threshold and test protocol before looking at confirmatory results.
- **Development:** improve a demonstrated mechanism toward the required performance, reliability, manufacturability and cost.
- **Audit:** inspect previous work for false positives, false negatives and the cheapest decision-changing next step.

Read [architecture-search.md](references/architecture-search.md) for discovery and development, [experiment-protocol.md](references/experiment-protocol.md) before consequential experiments, and [audit-and-evals.md](references/audit-and-evals.md) for portfolio audits or methodology benchmarks. Use the existing scientific-literature-discovery or running-ml-experiments skill when applicable; do not force hardware commercial gates onto pure science or ML evaluation.

## Research loop

### 1. Establish the real problem and the baseline

- Describe a measurable outcome, the mechanism thought to enable it, and the context where it matters. For product research, document the existing workaround, buyer, price and alternative ways to accomplish the task.
- Search primary sources, published experiments, datasheets and competitive products. Look for negative evidence, direct prior art and adjacent fields. Record sources, units, conditions and applicability; absence of a search hit does not establish novelty.
- Separate user-required constraints and validated customer thresholds from engineering assumptions and aspirational targets. Give each bound an origin and a sensitivity range. Do not treat a competitor's current performance, an arbitrary payback period, or commodity price parity as a law of nature.
- Compare against optimized conventional hardware, software-only control, passive alternatives and competing architectures where relevant. Match workloads, delivered outcomes and system boundaries.

### 2. Discover the capability ceiling

Use the simplest defensible analytical model first. Calculate conservation balances, physical limits, observability, controllability or analogous fundamental bounds. Use an ideal mechanism or oracle to bound attainable improvement; label it as an upper bound, not a realizable product.

Ask what exceptional capability the best physically realizable system could deliver: speed, force, accuracy, reliability, runtime, task coverage, accessibility or another meaningful outcome. Sweep beyond incumbent specifications where physics and safety permit. Include commodity, premium and extreme-performance regions. Explain every imposed ceiling, and inspect whether any winner lies at a search boundary.

For a physical invention, examine whether combining complementary mechanisms (e.g. resource buffering plus direct feedback) enables more useful performance than either alone. Compare each mechanism separately and jointly. Do not assume synergy.

If an ideal bound rules out meaningful value across the stated scope, stop that hypothesis and show the bound. Otherwise identify what prevents the system from approaching it.

### 3. Invent alternative architectures

Decompose the problem into functions and bottlenecks. Explore materially different ways to deliver them before spending heavily on parameter optimization. Consider removing a function, integrating components, moving a resource to the point of use, changing the physical mechanism, exploiting a different timescale, and substituting computation for costly precision.

Normally consider three credible architecture families, including the strongest simple alternative. Fewer are appropriate when a defensible bound rules out others; explain why. Thousands of variations of one topology are not thousands of inventions.

For each survivor, specify operating modes, interfaces, energy or information flows, necessary components, and likely failure modes. Screen with reduced-order models; use established domain solvers and libraries for finalists. Discover available tools and APIs; never invent commands or solver capabilities.

### 4. Design and execute discriminating experiments

Write an experiment record before each consequential run: hypothesis, primary metric, baseline, workload/data split, decision threshold, controls, uncertainty method, resource cap and falsifier. Mark exploratory sweeps separately. Do not move a frozen acceptance line after seeing a result; preregister a new experiment if discovery changes the question.

Start with the cheapest test that distinguishes competing explanations. Reproduce an appropriate published or measured benchmark before trusting detailed predictions. Verify numerical implementation separately from validation against physical reality.

Use measured data where possible; preserve native resolution and sensor provenance. Label synthetic or reconstructed data. Run limiting cases, conservation checks and appropriate convergence tests. Include independent held-out data, calibration/validation separation, and plausible perturbations. Report uncertainty and failure cases, not only nominal optima.

A passed unit test, solver convergence or attractive CAD model does not establish empirical validity. If validation fails in the operating regime needed for a decision, repair the model or bound its uncertainty before claiming a win or loss.

### 5. Diagnose failures and redesign

For every consequential failure, identify the bottleneck quantitatively: how far from the goal, why, which terms dominate, and which uncertainty could reverse the conclusion.

Classify the obstacle as fundamental, architecture-specific, implementation-specific, economic or evidence-limited. Determine whether a different mechanism, functional integration, material, manufacturing process, control policy or application can remove it.

Propose a next experiment with a causal prediction. Preserve the original result and compare alternatives under matched conditions. Iterate while a specific, credible change could alter the decision and the research budget permits. Do not merely repeat a failed sweep, switch to a cherry-picked subset, or declare a success on a newly invented metric.

### 6. Engineer the system and its economics

For surviving candidates, produce a performance-cost-risk Pareto frontier. Distinguish maximum physical capability, minimum architecture delivering the capability, and commercial optimization.

Include complete-system effects: supporting electronics, mass, volume, thermal paths, losses, auxiliary energy, packaging, integration, calibration, assembly, yield, maintenance, reliability, compliance and lifecycle costs as relevant. Use actual component and manufacturing evidence where available; distinguish estimates from quotes.

For products, evaluate willingness to pay for new capabilities, premium performance, throughput, reliability, convenience, avoided infrastructure or other outcomes—not only electricity savings or component cost. Calculate break-even ranges and sensitivity; do not count overlapping benefits twice. Do not infer demand from a large market or technical feasibility. Price parity is only a gate when the user or customer actually requires it.

For science without a commercial objective, evaluate explanatory power, practical importance, reproducibility and remaining uncertainties instead.

### 7. Independently verify and decide

Have a separate reviewer or a distinct adversarial review pass reproduce the decisive result from frozen inputs, check assumptions and baselines, challenge search bounds, and identify what would change the recommendation. Report whether review was genuinely independent.

Choose the next action rather than forcing a binary verdict:

- **Promising:** a differentiated capability merits another bounded experiment.
- **Prototype ready:** computational evidence justifies a specific physical test; it does not establish safety or production readiness.
- **Evidence limited:** a named measurement or external fact is required; specify its acquisition protocol.
- **Architecturally blocked:** this implementation fails; another credible mechanism remains.
- **Economically blocked:** performance is possible but a quantified value or cost gap remains.
- **Archived:** further work is not justified at the current evidence and resource budget.
- **Disproven:** a reproducible counterexample or defensible bound defeats the stated hypothesis within its explicit scope.

Stop a line when a valid bound makes the goal impossible, an optimized alternative robustly dominates it, the best remaining experiment requires unavailable evidence or approval, or the bounded budget is exhausted. Distinguish stopping this architecture from ruling out an entire field. Do not keep a weak idea alive simply because it is interesting.

## Execution and handoff

Maintain a research notebook or project directory when writable. Record sources, data versions and checksums where feasible, code, environment, commands, parameters, seeds, raw results, failed runs, changed hypotheses and decision history. Prefer reproducible scripts over an elaborate orchestration framework.

Use specialist subagents only when they improve the result. Give each isolated work, explicit inputs, constraints, budget, expected output and independent review criteria. Verify session and tool capabilities before dispatching or resuming; never claim a task ran unless execution is observed. Avoid concurrent writes to the same artifacts.

Do not purchase equipment, deploy, contact customers, fabricate hardware, energize hazardous systems, or run human-subject experiments without appropriate authorization and qualified review. Follow domain-specific safety and ethics requirements. A simulation or static structural analysis is not safety certification.

## Output contract

For a completed research phase, produce:

- The scoped claim and decision, strongest baseline, justified bounds, and architectures actually considered.
- Evidence table with measured, sourced, estimated, simulated and unverified quantities clearly distinguished.
- Experiment records, decisive metrics with uncertainty, model-validation status, and links/paths to reproducible artifacts.
- Quantitative failure diagnoses, explored redesigns, and performance-cost trade-offs where relevant.
- Current classification, remaining uncertainty, and the cheapest next test with measurable outcomes, budget and prerequisites.

Use [report-template.md](references/report-template.md) for a full report or condensed handoff. If a tool or dataset is unavailable, say what was not run and provide a plan; never manufacture successful execution.

The measure of success is decision-relevant knowledge and better inventions, not the number of GO verdicts, simulations, agents or polished reports.
