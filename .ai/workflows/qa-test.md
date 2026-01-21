# Workflow: qa:test

## Goal
Generate and run tests aligned to spec priority order.

## Preconditions
- Implementation exists for a step or spec

## Steps
1. unit-test-expert generates unit tests
2. e2e-web-expert generates Cypress tests (as applicable)
3. rn-e2e-expert generates Appium flows (as applicable)
4. Run test suite and write report

## Outputs (Artifacts)
- `memory-bank/reports/qa/SPEC-XXXX.tests.md`

## Failure Modes
- Flaky tests → write troubleshooting note and stop

