# Data and descriptive evidence

Use the [data templates](../assets/data.md) and keep reproducible code and output references. Apply these checks to relevant empirical, experimental, calibration, or validation data.

## Inventory and quality

Record source, coverage, observation grain, keys, units, definitions, raw versus constructed status, provenance, transformations, aggregation, and proxy limitations. Distinguish true zero, missing value, unrecorded event, and structural inapplicability. Check join cardinality, unmatched keys in each direction, and counts at the relevant grain.

Inspect missingness, duplication, implausible values, timestamp, label and unit consistency, coverage gaps, linkage, selection, and measurement error. Assess concentration by treatment, outcome, time, unit, or observed covariates as relevant. Report affected counts, denominators, and rates. Preserve audit evidence and document alternate cleaning rules and likely bias. Observed missingness patterns alone generally cannot distinguish MAR from MNAR. Avoid automatic imputation, outlier deletion, or filters selected for statistical significance. Route changes to agreed rules through researcher approval.

## Sample construction and summary

For each relevant RQ, define the target population, analytic unit, eligibility, window, sequential filters, joins, and aggregation. Reconcile stage counts within their grain. Document key changes when moving between grains. Compare included and excluded observations and quantify coverage, composition changes, and plausible selection risks.

For descriptive statistics, use appropriate counts, moments, quantiles or ranges, missingness, coverage and relevant subgroups. Examine within- and between-unit variation, especially within-unit variation for fixed-effects designs. Check baseline balance and attrition for experiments where applicable.

## Model-free evidence

Choose interpretable distributions, trends, group contrasts, binned scatterplots, or event-time patterns that address each RQ. Label sample, unit, denominator, comparison, uncertainty when applicable, and limitations. Check concentration or sensitivity to periods, subgroups, or influential units. Match the language to the design. Ordinary descriptive plots show patterns. Causal interpretation requires an appropriate design and evidence.

Verify that definitions and transformations can be reproduced, relevant counts reconcile, and each data issue is either quantified from actual evidence or explicitly unverified. Blank templates do not satisfy the gate.
