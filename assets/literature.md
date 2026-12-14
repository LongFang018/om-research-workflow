# Literature review templates

## Literature search log

Use stable Paper IDs. Record one row per verified citation edge when a paper has multiple citation paths. Layer 1 contains seeds and Layer 2 contains direct citations verified in a seed. For cross-listed papers, keep the same Paper ID. Record optional forward discoveries in Search route and leave Layer empty for that route. Record screening rationale and project relevance by stream. Reuse project columns that carry equivalent information.

```csv
Paper ID,Title,Authors,Year,Venue,Publication status,DOI or stable URL,Research stream,Seed ID,Parent Paper ID,Layer,Citation path,Search route,Query or citation locator,Search or verification date,Inclusion or exclusion rationale,Metadata source,Access status,Relevance,Review status,Citation verification status
```

## Empirical literature review

Use linked Study or Finding IDs for materially distinct studies or results. Record effect size with the outcome unit and comparison and include uncertainty when reported. For mechanisms, record what the authors propose and the type and strength of evidence they provide.

```csv
Paper ID,Study or Finding ID,Research question,Empirical setting,Data source,Data level or observation unit,Temporal granularity,Sample period,Sample size,Data structure,Dependent variables,Dependent variable operationalization,Independent variables or treatment,Independent variable operationalization,Moderators and controls,Empirical strategy,Parameter of interest,Source of variation,Identifying assumptions and threats,Main results and direction,Effect size and units,Comparison group or baseline,Uncertainty,Heterogeneity,Proposed mechanism,Mechanism evidence and type,Limitations,Relevance to current research,Page table or figure locator
```

## Analytical and modeling literature review

Use a Prediction ID for each distinct relationship worth tracking. Specify the tested range and fixed settings for each numerical result. Link a formal proposition and a numerical illustration when both are relevant and label their evidence separately.

```csv
Paper ID,Prediction ID,Research question,Operational setting,Model structure and type,Decision makers,Decision variables,Objective,Constraints,Assumptions,Key parameters and units,Varied parameter and range,Outcome variables and units,Fixed parameters or scenario,Parameter-outcome relationship,Numerical or simulation findings,Thresholds and nonlinearity,Interaction effects and conditioning values,Evidence type,Formal proposition and proof status,Underlying mechanism,Boundary conditions,Managerial implications,Testable prediction and potential empirical validation,Required data,Observable proxies and limitations,Identification requirements,Validation feasibility,Figure proposition or page locator
```

## Synthesis by research stream

### Search scope and access

[Selection criteria, seed and citation coverage, optional search routes, and access or verification limits]

### [Stream name and relevance to the research question]

- Established findings [claim across papers, evidence type, scope, Paper IDs and locators]
- Mechanisms [supported explanation, type and strength of evidence, alternatives or untested links, Paper IDs and locators]
- Contradictions and boundary conditions [empirical settings, constructs, designs, or model assumptions that could account for differences]
- Implications for the project [testable prediction, measure or observable proxy, transferable design, or managerial decision]

### Project positioning

[Closest work, established knowledge relevant to the RQ, provisional gap and confidence, and the evidence needed to resolve remaining uncertainty]
