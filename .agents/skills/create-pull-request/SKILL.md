---
name: create-pull-request
description: Create a GitHub pull request from local changes. Commits any uncommitted and untracked files, puts the commits on a branch, writes a proper title and description ending with a smiley, and opens the PR with the gh CLI. Use whenever the user wants to create, open, raise or submit a pull request (PR).
---

# Create Pull Request

Turn the local changes into a GitHub pull request with a clear description, using `git` and the `gh` CLI. Uncommitted changes, including untracked files, are committed first.

## Rules

1. **Commit outstanding work, nothing else.** Uncommitted changes, including untracked files, are staged and committed as part of this skill (step 2). Never stash or discard anything. Never commit files that look like secrets (`.env`, keys, credentials) or are ignored by `.gitignore`; flag them to the user instead.
2. **Never rewrite history.** No force-push, rebase, amend or reset.
3. **Approval before any remote write.** Show the branch name, title and full description in chat, and wait for the user to confirm before pushing or creating the PR. Reading (git status, log, diff, `gh pr list`) runs automatically.
4. **Never invent details.** Describe only what the commits and diff show. Do not make up issue numbers, test results or motivations; ask when something is unclear.

## Defaults

- **Base branch:** `main`, unless the user names another.
- **Pull request type:** a normal PR, unless the user asks for a draft.
- **Branch name:** `feature/<short-kebab-case-slug>` derived from the commits, unless the user supplies one.

## Steps

### 1. Inspect the working tree

1. Run `git status --short --branch` and note the current branch, modified files and untracked files (`??`).
2. Run `git fetch origin` so the base branch is current.

### 2. Check for an existing PR

If already on a feature branch, run `gh pr list --head <branch> --state open`. If a PR exists, report its URL and **stop**; do not create a duplicate.

### 3. Choose the branch and commit outstanding work

1. If on the base branch, create a new branch at the current commit with `git switch -c <branch-name>`. The base branch itself is left untouched locally. If already on a feature branch, reuse it.
2. If the working tree has modified or untracked files, stage them with `git add -A` (after excluding anything covered by the secrets rule) and commit with a short imperative message summarising the change, ending with the trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`. Group unrelated changes into separate commits where that is clearer.
3. Run `git status --short` to confirm the working tree is clean.

### 4. Gather the committed changes

1. Run `git log --oneline origin/<base>..HEAD` and `git diff origin/<base>...HEAD --stat`, then read the diff as needed to understand the changes.
2. If there are still no commits ahead of the base branch, **stop** and tell the user there is nothing to open a PR for.

### 5. Write the title and description

Draft from the commits and diff.

**Title:** short, imperative, under about 72 characters, for example `Add vote reveal to room view`.

**Description**, in this structure:

```
## Summary
<one to three sentences: what this PR does and why>

## Changes
- <key change>
- <key change>

## Related
<issue or story reference only if found in the commits or branch name, otherwise omit this section>

## How to test
1. <step>
2. <step>
```

**The description must end with a smiley emoticon, `:-)`, as its very last characters.** Nothing follows it: no footer, signature, checklist or trailing text.

### 6. Confirm, then publish

1. Show the branch name, title and full description in chat and ask the user to confirm or request changes. Wait.
2. After confirmation, push with `git push -u origin <branch>` (never with `--force`).
3. Create the PR with `gh pr create --base <base> --head <branch> --title "<title>" --body-file <file>`, adding `--draft` if requested. Write the body to a temporary file outside the repository, and delete it afterwards.
4. Report the PR URL.
