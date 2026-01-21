# SKILL: prisma-guidelines

## Purpose
Model DB with Prisma + migrations, with safe evolutions.

## When to Use
When designing schema.prisma or migrations.

## Inputs
- Spec: `memory-bank/specs/SPEC-XXXX.md`
- Plan: `memory-bank/plans/SPEC-XXXX.plan.md` (if applicable)
- Patterns: `memory-bank/patterns/**`
- Decisions: `memory-bank/decisions/**`

## Output Requirements
- Must produce Artifact Contract JSON (v1)
- Must write/update artifacts under `memory-bank/` when creating new rules/patterns/reports

## Checklist
- Prefer explicit relations
- Use Decimal for money
- Soft delete policy if needed
- Migration safety notes
- Write PAT-DB-* pattern

