# Simulation and computational research

Use the [simulation design and scenario templates](../assets/method-records.md#simulation).

1. Specify the operational question, model logic, event sequence, inputs and distributions, parameter provenance, and calibration. Document initialization, warm-up, horizon or stopping condition, random streams and seeds, replications, metrics, and benchmark.
2. Verify implementation with known cases, invariants, or benchmark comparisons. Check operational and conceptual validity and compare with holdout observations when feasible. Report which data were used for calibration and which for validation. Apply the [data workflow](data.md) when these data require checks.
3. Compare meaningful scenarios and test sensitivity to assumptions and inputs. Quantify simulation noise, use inference aligned to the replication unit, and account for paired or otherwise correlated outputs when relevant. For computational optimization comparisons report feasibility, objective, baseline, solver tolerance or gap, runtime, and comparable compute conditions as applicable.
4. Preserve configuration, code, environment, and seeds needed for reproduction. Label simulation or optimization results with the scenarios tested and scope of validity.

Acceptance requires verification, traceable run settings, defensible calibration and validation claims, and uncertainty on comparative conclusions when applicable. Report missing validation and model boundaries. Simulated effects alone do not establish real-world causality. Apply relevant [shared gates](quality-gates.md).
