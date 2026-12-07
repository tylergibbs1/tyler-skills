# Experiment protocol and evidence discipline

Read before running a decision-changing experiment or claiming a quantitative result.

## Before execution

Create one immutable record per confirmatory experiment. A Markdown or JSON record is enough.

- ID, date, research mode, precise claim, and competing explanation.
- Mechanism, expected direction and meaningful magnitude, primary outcome and units.
- Strongest baseline, matched conditions, controls, and comparison method.
- Data sources, acquisition conditions, train/calibration/dev/test partition where relevant, and missing channels.
- Measurement method, uncertainty, independent experimental unit and repeat count.
- Acceptance or rejection condition, its rationale, and the planned treatment of an inconclusive result.
- Safety constraints, budget (time, compute, money), and stopping rule.
- Code revision, dependency versions and input manifest.

Discovery is allowed to be open-ended. Mark discovery results exploratory; use fresh data or independent trials to confirm a newly discovered effect. Never silently reuse the data that selected a winner as independent confirmation.

## Choose the smallest discriminating test

Rank potential tests by whether plausible outcomes would change the decision, the cost to get them, the quality of the evidence and irreversibility. A hand calculation, literature benchmark, sensor log or cheap coupon test may be more useful than a large search.

If the dominant unknown is customer demand, a manufacturing quote, a material property or a high-bandwidth physical measurement, do not substitute synthetic data or a more elaborate solver for it. Specify the missing evidence and a safe acquisition plan. Do not claim a measurement was made merely because a protocol was written.

Use appropriate controls:

- Positive control: a known effect within the model or instrument's valid regime.
- Negative control: a known no-effect condition or physically impossible/irrelevant mechanism.
- Matched optimized baseline and component ablations as applicable.
- Independent validation outside the calibration data.
- Randomization, counterbalancing, blinding, paired comparisons or blocking where appropriate for the domain.

## Verification versus validation

Verification asks whether the implementation solves the intended equations. Validation asks whether those equations and assumptions predict reality adequately for the intended decision.

Check units, dimensional consistency, analytical limiting cases, conservation, solver convergence, mesh/timestep refinement, tolerance sensitivity and code tests as appropriate. These are verification, not real-world validation.

For validation, reproduce measured quantities under matched conditions. Report error by regime and the validation range, not only an average. Do not extrapolate fresh-cell measurements into hot or aged high-rate operation, or low-rate data into sub-millisecond transients, without evidence and uncertainty bounds. Mark out-of-domain predictions explicitly.

Assess whether model error and measurement uncertainty are smaller than the claimed advantage. If not, classify the result as evidence limited, improve calibration or collect a more decisive measurement.

## Data integrity

Preserve raw data and license terms. Log source URLs, access date, publication date, versions, checksums where practical, channel definitions, units, sample rate, sensor location, timing alignment, missing values and preprocessing.

Use the correct independent unit (e.g. device, specimen, machine, patient, day, source recording) rather than counting correlated rows as independent trials. Select uncertainty and statistical methods suitable for the actual design. Pair arms on equivalent workloads and cluster or block repeated observations where warranted. Report sample size and intervals or defensible bounds; do not invent precision.

For uncertainty, separate known variability from lack of knowledge. Test joint plausible variations and adverse cases, not just favorable one-at-a-time sweeps. Report the fraction of scenarios passing only with its scenario definition; a sensitivity sweep is not necessarily a probability distribution.

## After execution

Save inputs, commands, outputs, failures, artifacts and runtime. Report the result against the frozen criterion and the observed mechanism. Record changed assumptions and explain deviations from the plan. Keep post-hoc observations separate.

For each failed design, fill a short failure record:

| Field | What to record |
|---|---|
| Target vs. result | Absolute values, units, uncertainty |
| Limiting mechanism | Evidence and dominant terms |
| Root cause type | Fundamental / architecture / implementation / economic / evidence |
| Repair hypothesis | Specific change and why it should work |
| Required improvement | Quantified remaining gap |
| Next experiment | Expected discriminating outcomes and cost |
| Decision | Continue, hold, archive or disprove scoped claim |

If a result is reproduced by an independent reviewer, record the reviewer, method, inputs and discrepancies. A second model reviewing its own answer is not independent experimental replication.

## Safety and execution scope

Use safe simulations, public or authorized data and approved test equipment. Follow applicable domain safety, regulatory and ethics requirements. No unapproved physical actuation, hazardous energized experiments, purchases, external outreach or human testing. Record what can be tested in software and what requires a qualified engineer or laboratory. Verification of a partial model cannot establish product certification.

## Further reading

- NASA model and simulation credibility standard: https://standards.nasa.gov/standard/nasa/nasa-std-7009
- NIST/SEMATECH statistics handbook, experimental design and measurement: https://www.itl.nist.gov/div898/handbook/
