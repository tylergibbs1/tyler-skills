# R&D portfolio audits and methodology benchmarks

Read when reviewing a portfolio of rejected or approved research, or validating the research process itself.

## Audit actual artifacts

Inspect original prompts, requirements, evidence, search bounds, code, runs, failed candidates and costs. Preserve the original artifacts and verdicts. If they cannot be accessed, qualify the audit as summary-only. Do not assume another session's files or capabilities are accessible.

For each claim, distinguish:

- Incorrect physics or an implementation bug.
- Incorrect baseline, workload, measurement boundary or evidence.
- A search-space limitation that excludes plausible superior architectures.
- A valid negative result for a particular mechanism or application.
- A cost or willingness-to-pay assumption masquerading as a physical limit.
- A genuine uncertainty requiring measurement, not more computation.

Quantify the effect on the decision. Classify a potential false negative as such until a new experiment actually changes the evidence. Do not reopen all archived work automatically. A negative result can be correct even when another company markets a similar product.

## Calibrate the methodology with controls

A research process that rejects every idea or endorses every idea is unreliable. Test it on a small suite with known physical outcomes and, where documented, real deployment evidence.

1. Freeze the original procedure, decision definitions and budget.
2. Choose positive controls with documented performance and negative controls with defensible physical limitations. Include cases of technical success with uncertain economics. Do not use company survival, funding or product availability as proof of profit.
3. Give an isolated evaluator a neutral problem description and the same legitimate constraints. Hide the identity, later product specifications, expected verdict and evaluation key as far as possible. If using a historical cutoff, distinguish historical technology and pricing from modern analysis tools. Match the control to the evaluation date.
4. Freeze results before revealing the reference. Record possible contamination from pretrained knowledge or accidental retrieval; describe the study as quasi-blind when full blindness cannot be guaranteed.
5. Compare predicted capabilities and architecture against documented evidence. Separate a missed design, inaccurate numerical model, commercial uncertainty and a valid rejection. A reasonable recommendation for a bounded prototype can be a successful positive-control result.
6. Compare the revised procedure against the original using the same evidence, model, scope and resource budget when possible. Include unseen control cases; do not tune the workflow exclusively to one successful example.
7. Update only the rules supported by the discrepancies and preserve the original results. Record false positives as well as false negatives.

For a performance-first methodology, specifically test whether unjustified incumbent bounds truncate the search and whether the new procedure corrects that without violating physical constraints or inventing demand.

## Decide the next research allocation

For each project, record: original claim, tested scope, validation status, strongest evidence, unsolved bottleneck, plausible materially different architecture, decisive next test, cost/budget, and priority rationale.

Rank by expected decision-changing information and achievable customer/scientific value, not enthusiasm or number of tests run. Continue only where a specific unresolved question justifies it. Hold when external measurement or authorization is required. Archive when no credible affordable next experiment exists. An archive is not a universal impossibility claim.

## Skill evaluation cases

The bundled [evals](../evals/evals.json) specify expected behavior for positive and negative triggers, architecture search, evidence integrity, economics, controls and safety. They are evaluation specifications, not completed model runs.

To test the skill itself, run each query in clean sessions with and without the skill, using the same model, tools, fixtures and budget. Grade each assertion using output and execution traces, retain failures, and measure token/tool cost. Use a held-out case before claiming general improvement. See OpenAI's guidance: https://developers.openai.com/blog/eval-skills
