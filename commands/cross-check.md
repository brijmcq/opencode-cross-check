---
description: Review code or a plan with Opus, then verify it with Astra
agent: build
model: openai/gpt-6.2-astra
---

Task: $ARGUMENTS

Run a read-only cross-check. Keep the results in this conversation. Do not edit files, implement the plan, or post comments or issues. Pass these constraints to each reviewer.

If the first word of the task is `blind`, select blind mode and remove that word before resolving the target. An explicit target always wins, even if its diff is empty.

With no target, review staged, unstaged, and untracked changes if present. If the working tree is clean, use the work just discussed in this conversation: a PR that was just updated, a commit that was just made, or a plan awaiting review. For a push to a PR, review the full PR diff at the reported push, not just its last commit. Resolve the repository and revisions read-only; if the target is ambiguous or cannot be resolved, ask rather than guessing. With a clean tree and no current target in the conversation, stop without launching reviewers.

State the selected target and give each reviewer the same scope, base/head revisions where applicable, and relevant user requirements. Ask reviewers to inspect the repository themselves.

- **Default:** Ask a fresh `general` subagent using `claude-agent/opus` to review the target or draft the requested plan. When its report arrives, verify it yourself as Astra.
- **Blind:** Launch two fresh `general` subagents, one using `claude-agent/opus` and one using `openai/gpt-6.2-astra`. Give them the same brief without either model's prior findings, proposed solutions, or conclusions. Collect both reports before comparing them.

If a requested reviewer fails or is unavailable, identify the missing pass. Do not substitute another model or present a partial run as a completed cross-check.

For a code review, check each distinct claim against the code. Lead with confirmed findings in severity order, citing the file, line, and a concrete input or reachable path that triggers the problem. Briefly identify refuted or unresolved claims and the evidence or information behind that verdict. In blind mode, attribute each finding to Opus, Astra, or both. For a confirmed finding only one reviewer caught, name a specific check that would have surfaced it; do not guess why the other model missed it.

For planning, check assumptions, existing callers, and dependencies against the repository. Return one revised plan, noting what changed after verification and which decisions still need user input. In blind mode, identify consequential differences between the two proposals.
