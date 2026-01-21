# Workflow: impl:step

## Goal
Implement a specific plan step with strict traceability.

## Preconditions
- Plan validated or developer-approved for the step

## Steps
1. Implement only the selected step
2. Update `memory-bank/progress.md`
3. Add/Update patterns only when needed
4. Do not proceed if new questions arise

## Outputs (Artifacts)
- Code changes
- Progress update
- Optional PAT/ADR artifacts

## Failure Modes
- If spec mismatch found, stop and open a code audit note

