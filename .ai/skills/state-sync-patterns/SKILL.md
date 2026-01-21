# SKILL: state-sync-patterns

## Purpose
Design offline-first sync protocol: events, queues, conflict resolution, retries, idempotency.

## When to Use
Whenever implementing KDS/POS offline-first, multi-device sync, or eventual consistency.

## Inputs
- Spec: `memory-bank/specs/SPEC-XXXX.md`
- Plan: `memory-bank/plans/SPEC-XXXX.plan.md` (if applicable)
- Patterns: `memory-bank/patterns/**`
- Decisions: `memory-bank/decisions/**`

## Output Requirements
- Must produce Artifact Contract JSON (v1)
- Must write/update artifacts under `memory-bank/` when creating new rules/patterns/reports

## Checklist
- Define event types and payloads
- Define ordering + idempotency keys
- Define conflict resolution rules
- Define local storage + outbox
- Define server reconciliation
- Write PAT-IO-* pattern

