# Data foundations templates

## Source inventory

```csv
Source ID,Path or approved access location,Provenance and version,Collection process,Observation unit,Time and population coverage,Keys,Expected join cardinality,Access restriction,Linkage or coverage note
```

## Variable dictionary

```csv
Variable ID,Source ID,Field name,Construct and definition,Units,Observation level,Time grain,Keys,Raw or constructed,Transformation and aggregation,Meaning of zero or missing values,Proxy or coverage limits,Script or source locator
```

## Data quality issue log

```csv
Issue ID,Source ID,Variable,Observation level,Operational stage,Time location or subgroup,Affected count,Denominator,Rate,Potential cause,Diagnostic evidence,Random or systematic assessment,Proposed treatment,Actual treatment,Potential bias,Sensitivity check,Status,Code or output reference
```

## Sample construction

[RQ and target population, window, eligibility, and analysis unit. Record differences in grain or RQ-specific populations explicitly.]

```csv
RQ ID,Sample version,Step,Action and reason,Input unit,Input N,Excluded N,Added N,Output unit,Output N,Linkage keys and cardinality,Unmatched input or matched key counts,Coverage and composition change,Included versus excluded comparison,Selection risk,Code or output link
```

## Summary statistics

```csv
RQ ID,Sample ID,Group or period,Variable,Unit,Total N,Observed N,Missing rate,Mean,SD,Median,Quantiles,Range,Unit and time coverage,Within-unit variation,Between-unit variation,Source
```

## Model-free evidence note

### [RQ and exhibit ID]

- Descriptive question [pattern, comparison, or operational decision]
- Exhibit [plot or table link and replication entry point]
- Definition [sample ID, observation unit, period, subgroup, denominator and uncertainty if applicable]
- Observed pattern [magnitude and units, coverage and sensitivity to groups, periods, or influential units]
- Interpretation [claim scope, limitations, and follow-up]
