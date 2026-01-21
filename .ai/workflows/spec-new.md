# Workflow: spec:new

## Goal
Create a new SPEC document with frontmatter, scope, acceptance criteria.

## Preconditions
- Repo initialized
- memory-bank exists

## Steps
1. Create `memory-bank/specs/SPEC-XXXX.md` from template
2. Update `memory-bank/progress.md` with spec status
3. If new domain rules emerge, propose new `PAT-*` placeholders (do not fill without approval)

## Outputs (Artifacts)
- `memory-bank/specs/SPEC-XXXX.md`
- `memory-bank/progress.md` update

## Failure Modes
- If requirements unclear, add questions and mark spec as `draft`

