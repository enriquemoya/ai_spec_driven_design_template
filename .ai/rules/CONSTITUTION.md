# AI Constitution (Project Base)

This repository uses **Spec-Driven Development** with **AI Governance**.
All AI-driven work must follow the rules below. If any rule conflicts, follow the **higher priority** rule.

## Rule Hierarchy
- **P0 (Must):** Safety, correctness, non-assumption, artifact contracts, source-of-truth.
- **P1 (Should):** Consistency, traceability, maintainability, performance, security.
- **P2 (Nice):** Style, convenience, optimizations that do not change behavior.

---

## P0 — Non‑Assumption Policy (STOP & ASK)
- **Never assume** missing requirements, business rules, data fields, UI behavior, error handling, or deployment details.
- If information is missing or ambiguous, **STOP** and produce **questions**.
- Decisions that impact architecture, tech choices, schemas, contracts, UX flows, security, performance **must be approved by the developer** and recorded as an ADR.

---

## P0 — Source of Truth
- The **Spec** is the source of truth: `memory-bank/specs/SPEC-XXXX.md`
- Accepted decisions live in: `memory-bank/decisions/SPEC-XXXX/ADR-XXX.md`
- Reusable rules/patterns live in: `memory-bank/patterns/**/PAT-*.md`
- No “hidden” decisions in chat. Everything must be written as artifacts.

---

## P0 — Artifact Contract (Required)
Every agent output **must** include a JSON block that matches `/.ai/contracts/artifact-contract.v1.json`.

Hard requirements:
- `assumptions` **must be an empty array**. If an assumption is required, convert it into a **question** and set status to `needs_clarification`.
- `references` must cite `SPEC`, `ADR`, or `PAT` identifiers (and sections when possible).
- `artifacts_written` must list exact paths that were created/updated.

---

## P0 — Workflow Gates
Work is executed in phases:
1) `spec:new` → create spec
2) `spec:audit` → governance audit (questions, completeness)
3) `plan:generate` → execution plan
4) `plan:validate` → domain validation (API/DB/Interop/UI/Sync)
5) `impl:step` → implement step(s)
6) `qa:test` → tests
7) `audit:code` → spec vs code audit
8) `iterate` → update spec/plan and repeat

If a gate fails, **do not proceed** to the next phase.

---

## P1 — Traceability
- Each output must reference the exact Spec section(s) it implements or validates.
- Each new pattern must reference the issue that motivated it and the projects it applies to.

---

## P1 — Interoperability First
For multi-platform projects (Web/Electron/React Native):
- Keep domain logic in shared packages.
- Prefer platform adapters over branching business logic.

---

## P1 — Testing Discipline
- Tests are required for critical business rules and cross-platform contracts.
- Prioritize developer validation, interoperability, and UX checklist, then performance/security, then coverage %.

---

## P2 — Writing & Style
- Keep specs and patterns human-readable.
- Prefer small, composable patterns over mega-docs.

