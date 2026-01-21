# Workflow: spec:audit

## Goal
Audit a spec for completeness and ambiguity; produce questions and an audit report.

## Preconditions
- SPEC exists

## Steps
1. spec-auditor reads SPEC
2. Produce `questions` if any ambiguity
3. Write `memory-bank/reports/spec-audit/SPEC-XXXX.audit.md`
4. If approved, set SPEC status to `approved` (frontmatter)

## Outputs (Artifacts)
- `memory-bank/reports/spec-audit/SPEC-XXXX.audit.md`
- `memory-bank/questions/SPEC-XXXX.questions.md` (if needed)

## Failure Modes
- If assumptions are required → convert to questions and stop

