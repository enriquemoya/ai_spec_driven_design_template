# Workflow: plan:validate

## Goal
Validate plan by domains: API, DB, Interop, State Sync, UI/UX.

## Preconditions
- Plan exists

## Steps
1. Run validators: api-development-expert, prisma-schema-expert, interop-expert, state-sync-expert, frontend-expert
2. Each writes report under `memory-bank/reports/plan-validation/`
3. If any `needs_clarification` → stop and collect questions

## Outputs (Artifacts)
- Domain reports in `memory-bank/reports/plan-validation/`

## Failure Modes
- Conflicting recommendations → require developer decision + ADR

