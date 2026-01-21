# Workflow: audit:code

## Goal
Audit implementation against spec; generate gaps and iteration prompt.

## Preconditions
- Tests executed

## Steps
1. code-auditor compares code and tests to SPEC
2. Write `memory-bank/reports/code-audit/SPEC-XXXX.code.md`
3. Produce `memory-bank/prompts/SPEC-XXXX.iteration-N.prompt.md`

## Outputs (Artifacts)
- Code audit report
- Iteration prompt

## Failure Modes
- Missing critical requirements → blocked until addressed

