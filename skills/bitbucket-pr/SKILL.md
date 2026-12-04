---
name: bitbucket-pr
description: Publish committed changes, create or update Bitbucket pull requests, write PR summaries from the branch diff, and squash-merge PRs when requested. Use across Bitbucket repositories and follow each repository's contribution rules.
---

# Bitbucket pull requests

Identify the repository from the request or Git remote. Use the branch and target named by the user, or the repository's documented workflow and configured default branch. Read applicable contribution instructions and PR templates. Use recent comparable PRs to fill gaps in conventions when helpful.

## Create or summarize a PR

- Determine the source branch and inspect the complete diff from the target branch's merge base. Distinguish committed changes from local edits and assets. When the user also requests a commit, stage only changes in scope and follow the repository's commit convention.
- Write a concise title and follow the repository's PR template. Without a template, use sections for changes and verification. Explain user-visible effects and meaningful tradeoffs. Include migration or compatibility notes and evidence such as screenshots only when relevant. State which checks actually ran and report any material unverified behavior.
- For a summary-only request, return the summary. For a create request, push the scoped commits if needed and verify the remote source branch contains them. Look up existing open PRs for the same source and target and reuse one if present. Update its text only when requested or when the task clearly calls for it. Prefer the Bitbucket connector and return the verified PR URL, branches, and relevant validation results.

## Squash-merge a PR

- Treat opening a PR and merging it as separate actions. Merge when the current request authorizes that merge and the intended PR is clear. If the user asks for both, complete both within that authorization. Resolve ambiguity about the PR or target before merging.
- Read the live PR title, description, source, destination, and mergeability. Follow repository approval, CI, and branch rules. If Bitbucket reports an unmet requirement, identify it and leave the PR open. For a PR already merged, report the existing result.
- Explicitly request the `squash` strategy where supported. Use the PR title as the commit subject, followed by a blank line and the PR description as the body. Preserve the description's formatting and omit the blank line and body if it is empty. Use a user-provided message or required repository format when applicable. Preserve the source branch by default unless the user requests deletion or an applicable repository rule requires closure.
- Confirm the PR is merged and report its URL, destination, and resulting commit hash. After an ambiguous response, check PR state before retrying. Repository-wide merge settings are a separate operation.
