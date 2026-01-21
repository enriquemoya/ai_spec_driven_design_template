# Workflow: plan:generate

## Goal
Generate execution plan from approved spec; include validators and artifacts per step.

## Preconditions
- SPEC status is `approved`

## Steps
1. plan-generator writes `memory-bank/plans/SPEC-XXXX.plan.md`
2. Include step list with: inputs, outputs, validators, risks, and questions gates
3. plan-linter validates format and traceability

## Outputs (Artifacts)
- `memory-bank/plans/SPEC-XXXX.plan.md`
- `memory-bank/reports/plan-validation/SPEC-XXXX.plan-lint.md`

## Failure Modes
- If missing decisions → create questions and stop

