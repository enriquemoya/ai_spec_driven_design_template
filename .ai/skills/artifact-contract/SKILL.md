# SKILL: artifact-contract

## Purpose
Enforce the standard JSON contract and zero-assumption policy.

## When to Use
Always, for any agent output.

## Inputs
- Spec: `memory-bank/specs/SPEC-XXXX.md`
- Plan: `memory-bank/plans/SPEC-XXXX.plan.md` (if applicable)
- Patterns: `memory-bank/patterns/**`
- Decisions: `memory-bank/decisions/**`

## Output Requirements
- Must produce Artifact Contract JSON (v1)
- Must write/update artifacts under `memory-bank/` when creating new rules/patterns/reports

## Checklist
- Validate JSON against schema
- assumptions must be []
- references must include SPEC/ADR/PAT
- artifacts_written must be real paths

