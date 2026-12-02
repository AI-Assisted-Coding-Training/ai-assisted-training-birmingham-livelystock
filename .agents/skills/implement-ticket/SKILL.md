---
name: implement-ticket
description: Take a GitHub ticket (issue) from idea to pull request. Given a ticket ID, fetches the ticket, plans the work, grills the user on the plan, reviews the plan, implements it, and then calls the create-pull-request skill. Use whenever the user wants to implement, build, pick up, work on or deliver a ticket, story or issue by its number, e.g. "implement ticket 12" or "implement #12".
---

# Implement Ticket

Deliver one ticket end to end: sync main, fetch, plan, grill, review, implement, open a PR. Run the steps **in order**; do not start a step until the previous one is complete.

## Parameter

- **Ticket ID**: the GitHub issue number (`12` or `#12`). If the user did not give one, ask for it with `ask_user` before doing anything else.

## Rules

1. **Read-only until step 5.** Apart from syncing `main` in step 0, steps 1-4 must not change any file or remote state. No code, no branches, no commits.
2. **Follow the project constraints** in `AGENTS.md`: a single HTML file with plain HTML, CSS and vanilla JavaScript, no frameworks, build systems or bundlers; the backend is unchanged and `docs/api-contract.md` is the source of truth for the integration.
3. **The ticket defines scope.** Implement the acceptance criteria and nothing beyond them. If a criterion needs backend support that the API contract does not provide, flag it in the grilling step rather than working around it.
4. **Never invent details.** Ask the user when the ticket or contract is unclear.
5. **Do not skip a gate.** The user must answer the grilling questions, and approve the final plan in the review, before implementation starts.

## Steps

### 0. Sync with the latest main

This is the very first action, before fetching the ticket or reading any code, so everything that follows is based on the latest `main`. Never skip it.

1. Run `git fetch origin main` and `git status --short --branch`.
2. If the working tree has uncommitted or untracked changes, **stop** and tell the user. Never stash, discard or reset anything to get past this.
3. If not on `main`, run `git switch main`.
4. Run `git pull --ff-only origin main`. If it fails because local `main` has diverged, **stop** and tell the user. Never force, rebase or reset.
5. Confirm `git rev-parse HEAD` equals `git rev-parse origin/main`, and tell the user the commit now checked out.

### 1. Fetch the ticket

1. Run `gh issue view <ID> --json number,title,body,url,state,labels,assignees`. Use `--repo <OWNER/REPO>` if the repository is not the current one.
2. Always fetch the parent Epic and its contents alongside the ticket. Find the parent and its sibling Stories in one call:
   ```bash
   gh api graphql -H "GraphQL-Features: sub_issues" \
     -f owner="<OWNER>" -f name="<REPO>" -F number=<ID> -f query='
   query($owner: String!, $name: String!, $number: Int!) {
     repository(owner: $owner, name: $name) {
       issue(number: $number) {
         number title body url state
         parent {
           number title body url state
           subIssues(first: 50) { nodes { number title body url state } }
         }
       }
     }
   }'
   ```
   Use the Epic's body for the wider goal and context, and its sibling Stories to see what is already delivered, what comes next and what this ticket must not duplicate. If the ticket has no parent Epic, say so and continue. Also fetch any `Blocked by #N` tickets (see `.agents/skills/backlog-assistant/references/github-cli.md`).
3. If the ticket is closed, not found, or has no acceptance criteria, tell the user and ask whether to continue.
4. Show a short summary in chat: ticket number, title, goal and acceptance criteria; the Epic's title and goal; the sibling Stories with their state; dependencies.

### 2. Plan

1. Read `AGENTS.md`, `docs/api-contract.md` and the existing application code relevant to the ticket. Use an `explore` sub-agent only if the codebase is large.
2. Draft a plan covering:
   - **Approach**: how the ticket will be met within the project constraints.
   - **Changes**: files and the parts of the application to be added or modified.
   - **API usage**: which WebSocket messages from the contract are sent and handled.
   - **Acceptance criteria mapping**: each criterion and how it will be satisfied and verified.
   - **Risks and open questions**: ambiguities, gaps in the contract, dependencies not yet delivered.
3. Keep the plan in chat (or in the session `files/` folder). Do not write it into the repository.

### 3. Grilling

Keep this light. Invoke the `grilling` skill on the plan from step 2, with these limits:

- **One round** of at most 5 questions, using the grilling format with a recommended answer for each.
- Ask only about decisions that could change the plan: open questions, ambiguous acceptance criteria and contract gaps. Skip anything you can look up or sensibly decide yourself, and state those assumptions in the plan.
- Add a follow-up round only if an answer opens a question that blocks the plan.

Once the user has answered, update the plan to reflect every answer and move on. If there are no real questions, say so and go straight to the review.

### 4. Review

1. Invoke the `review` skill on the updated plan. Pass it the plan, the ticket's goal and acceptance criteria, the Epic context and the grilling answers.
2. Present the final plan it returns in chat, with the review findings and any open questions.
3. Ask the user to approve it with `ask_user`. If they request changes, revise the plan and invoke the `review` skill again. **Do not continue without approval.**

### 5. Implement

1. Implement the approved plan with the smallest change that meets the acceptance criteria. Match the style of the existing code.
2. Verify each acceptance criterion. Run any existing tests or linters. Where the change is UI, open it in the browser and exercise it. Fix anything that fails before moving on.
3. Do not commit, branch or push here. The next step does that.
4. Report to the user what was built and how each acceptance criterion was verified. Be honest about anything not verified.

### 6. Create the pull request

Invoke the `create-pull-request` skill. Pass it the ticket reference (`Closes #<ID>`) so it appears in the `## Related` section, and the ticket title for the branch name and PR title. That skill commits the work, asks the user to confirm the branch, title and description, and then pushes and opens the PR.

Report the PR URL when it finishes.

### 7. Summary of work done

Display a summary table of all steps executed (steps 1–6) showing:

- **Step**: step name and number
- **Model**: which AI model was used (e.g., `gpt-6-astra`, `claude-sonnet-5.5`)
- **Input tokens**: estimated or actual input token count
- **Output tokens**: estimated or actual output token count
- **Cost**: estimated cost in USD (calculated from input and output tokens using the model's pricing)

Include:
1. A header with the ticket title and PR URL
2. The summary table sorted by step order
3. Total counts for input tokens, output tokens, and total cost
4. Any notes about token or cost estimation methodology
