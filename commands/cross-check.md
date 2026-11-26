---
description: Review code or a plan with Opus, then verify it with Astra
agent: build
model: openai/gpt-6.2-astra
---

Task: $ARGUMENTS

Run a read-only cross-check. Keep the results in this conversation. Do not edit files, implement the plan, or post comments or issues. Pass these constraints to each reviewer.

If the first word of the task is `blind`, select blind mode and remove that word before resolving the target. An explicit target always wins, even if its diff is empty.

With no target, use the work in progress. If the conversation is about a plan awaiting review, review that plan. For code, identify the relevant checkout (including linked worktrees) and the PR just discussed or associated with its branch. Use the PR's actual base, not an assumed `main`. Without a PR, use the branch's known target or the repository's default branch; if the conversation identifies only a specific commit, use its diff instead.

Review the full PR or branch change together with local work on that same branch. When the checkout contains the PR head, compare the merge base to the working tree so local commits and subsequent edits are included. Inspect staged, unstaged, and non-ignored untracked changes too: a commit-to-commit diff omits local edits, and a working-tree diff alone omits untracked files and can hide staged changes later undone. Report each issue once and identify any finding that applies only to the index. If the checkout is on an unrelated branch, review the identified PR separately without mixing in unrelated files. If no committed change is in scope, review local changes alone. Resolve the target read-only; ask only if a material ambiguity remains, and stop if there is nothing to review.

State the selected target and give each reviewer the same scope, base/head revisions where applicable, and relevant user requirements. Ask reviewers to inspect the repository themselves.

- **Default:** Ask a fresh `general` subagent using `claude-agent/opus` to review the target or draft the requested plan. When its report arrives, verify it yourself as Astra.
- **Blind:** Launch two fresh `general` subagents, one using `claude-agent/opus` and one using `openai/gpt-6.2-astra`. Give them the same brief without either model's prior findings, proposed solutions, or conclusions. Collect both reports before comparing them.

If a requested reviewer fails or is unavailable, identify the missing pass. Do not substitute another model or present a partial run as a completed cross-check.

For a code review, check each distinct claim against the code. Lead with confirmed findings in severity order, citing the file, line, and a concrete input or reachable path that triggers the problem. Briefly identify refuted or unresolved claims and the evidence or information behind that verdict. In blind mode, attribute each finding to Opus, Astra, or both. For a confirmed finding only one reviewer caught, name a specific check that would have surfaced it; do not guess why the other model missed it.

For planning, check assumptions, existing callers, and dependencies against the repository. Return one revised plan, noting what changed after verification and which decisions still need user input. In blind mode, identify consequential differences between the two proposals.
