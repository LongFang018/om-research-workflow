# Method-specific deliverable templates

## Analytical

### Model specification

- RQ, decision makers, benchmark [operational relevance and abstraction]
- Sequence and information [timing, observed state, uncertainty]
- Mathematical setup [state and decision variables, parameter domains and units, stochastic assumptions, objective, constraints]
- Solution [concept, feasibility, scope and omitted features]

### Proposition and comparative statics table

```csv
Result ID,Statement,Claim type,Proof status,Assumptions and domain,Proof or derivation locator,Feasibility or edge cases,Parameter varied,Fixed parameters,Relation and shape,Numerical verification,Boundary,Testable prediction and proxy,Managerial implication
```

## Simulation

### Simulation design record

- Question and benchmark [decision, scenario, baseline]
- Model and input provenance [logic, event timing, distributions, calibration source]
- Run design [code and environment, configuration, seeds or streams, initialization and warm-up, horizon, replications]
- Verification and validation [known cases, invariants, calibration sample, independent validation sample or unavailable status, diagnostics and limits]

### Scenario and computational results table

```csv
Run ID,Scenario,Baseline,Inputs and varied parameters,Fixed conditions,Seeds or streams,Replications,Metric and units,Contrast,Uncertainty and correlation handling,Feasibility,Solver or method,Tolerance or gap,Runtime and compute settings,Sensitivity,Config and output link
```

## Experimental

### Experimental protocol and analysis plan

- RQ and mechanism [hypotheses, intended population]
- Treatment and assignment [arms, randomization unit, algorithm, timing, actual exposure, consent, incentives]
- Outcomes and estimands [measures, ITT or other target, timing, assumptions]
- Sample and inference [power inputs, planned size, eligibility and exclusions, clustering, multiple outcomes, missingness and attrition plan, spillovers]
- Governance [approval and consent sources or status, plan date or registration, outcome access date, protocol version]
- Diagnostics [assignment fidelity, baseline balance, attrition, noncompliance, spillovers, manipulation checks]

### Assignment, exposure, and analysis counts

```csv
Arm,Randomization unit,Assigned N,Exposed N,Outcome observed N,Analyzed N,Attrition rate and denominator,Exclusion or noncompliance reason,Measurement or spillover note,Output link
```

### Protocol deviation log

```csv
Deviation ID,Date,Planned procedure,Actual procedure,Affected unit or count,Timing relative to outcome access,Impact on estimand or analysis,Approval source or status,Mitigation and result label,Source
```

## Mixed-method

### Integration memo

[Overall question, method roles, sequencing, shared data or assumptions, construct comparability, integrated interpretation, unresolved disagreements, and limits]

### Cross-method evidence matrix

```csv
Claim or prediction ID,Method and role,Construct and operationalization,Unit and population or domain,Timing,Estimand or model output,Evidence and locator,Branch assumption or boundary,Corroborates complements or conflicts,Uncertainty or explanation,Discriminating next step,Integrated claim scope
```
