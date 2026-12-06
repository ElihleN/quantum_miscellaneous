# Quantum algorithm benchmarking

Status: planned research project.

Build a reproducible framework for comparing quantum circuits and algorithms under explicitly defined simulation or hardware conditions.

## Experimental design

- Select small reference circuits with known expected outputs.
- Record qubit count, depth, two-qubit gate count and compilation settings.
- Compare ideal and noisy simulation using consistent shot budgets.
- Report accuracy, runtime and uncertainty separately, without assuming quantum advantage.

## Workspace

`src/` for reusable implementations, `notebooks/` for experiments, `tests/` for validation, and `results/` for reproducible outputs.
