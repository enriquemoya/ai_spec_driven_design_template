# SKILL: ui-ux-checklist

## Purpose
Validate UI/UX against project rules, accessibility, and consistency.

## When to Use
Before implementing UI and during UI validation gates.

## Inputs
- Spec: `memory-bank/specs/SPEC-XXXX.md`
- Plan: `memory-bank/plans/SPEC-XXXX.plan.md` (if applicable)
- Patterns: `memory-bank/patterns/**`
- Decisions: `memory-bank/decisions/**`

## Output Requirements
- Must produce Artifact Contract JSON (v1)
- Must write/update artifacts under `memory-bank/` when creating new rules/patterns/reports

## Checklist
- Navigation and information hierarchy
- Error states and empty states
- Accessibility basics
- Performance: avoid heavy renders
- Consistent use of shadcn components

