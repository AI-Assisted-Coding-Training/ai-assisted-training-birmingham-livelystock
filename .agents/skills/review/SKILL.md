---
name: review
description: Independently review an implementation plan for a GitHub ticket against its acceptance criteria, AGENTS.md and the API contract, then return the issues found and a corrected plan. Use whenever a plan needs a review or critique before implementation, e.g. from the implement-ticket skill, or when the user asks to review, check or critique a plan.
model: mistral-medium-latest
---

# Review

Give a plan an independent critique before any code is written. This skill runs on a mid-range Mistral model (`mistral-medium-latest`, currently Mistral Medium 3.5) so the review comes from a different model to the one that wrote the plan.

## Inputs

- **Plan**: the plan to review (approach, changes, API usage, acceptance criteria mapping, risks and open questions).
- **Ticket**: the ticket's goal and acceptance criteria, plus any parent Epic context and answers from grilling.

If either is missing, ask for it before reviewing.

## Rules

1. **Read-only.** Do not change any file or remote state. No code, no branches, no commits.
2. **Review, do not redesign.** Fix the problems you find; do not rewrite parts of the plan that are sound.
3. **Never invent details.** If the ticket or contract is unclear, report it as an open question rather than guessing.

## Steps

1. Read `AGENTS.md` and `docs/api-contract.md`, and the existing application code the plan touches.
2. Check the plan for:
   - an acceptance criterion with no matching change or verification
   - scope creep beyond the ticket
   - a violation of the project constraints (framework, build step, backend change)
   - usage of the API that does not match the contract
   - missing edge cases such as errors, disconnects and empty states
3. Fix every problem found in the plan.
4. Return:
   - **Findings**: each problem, with its severity (blocking or minor) and how it was fixed. Say so plainly if there were none.
   - **Open questions**: anything only the user can decide.
   - **Final plan**: the full corrected plan.
