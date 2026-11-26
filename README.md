# `/cross-check` for OpenCode

Get a code review or implementation plan from Claude Opus and have GPT Astra check it against your repository. Use `blind` when you want to see what either model missed: two fresh reviewers get the same task, and you get one report that attributes findings to each reviewer.

```text
/cross-check
/cross-check review this branch against main
/cross-check blind review this branch against main
/cross-check plan how to make webhook retries idempotent
```

With no target (`/cross-check` or `/cross-check blind`), the command reviews uncommitted changes first. If the tree is clean, it uses the PR, commit, or plan you were just discussing. For example, running `/cross-check` right after pushing a fix to a PR reviews the full PR at that push. To review only the fix, use `/cross-check review commit <sha>`. With a clean tree and no current target, it stops.

The command asks the reviewers to report in the current conversation without editing files or posting to your PR. These are prompt instructions; OpenCode's agent permissions still apply.

## Install globally

Requires OpenCode V2 with `openai/gpt-6.2-astra` and `claude-agent/opus` available in `/models`, and permission to launch the built-in `general` subagent. The command uses your existing provider accounts. Review context is sent to those providers.

```sh
git clone https://github.com/brijmcq/opencode-cross-check.git
cd opencode-cross-check
commands_dir="${XDG_CONFIG_HOME:-$HOME/.config}/opencode/commands"
mkdir -p "$commands_dir"
cp -i commands/cross-check.md "$commands_dir/cross-check.md"
```

OpenCode picks up the command without a restart. To update, run `git pull --ff-only` in the clone and repeat the copy. To uninstall, remove `cross-check.md` from the global commands directory.

If your providers expose different model IDs, edit the installed Markdown file: set `model:` to your Astra ID and update the corresponding subagent IDs in the prompt. The default runs one Opus pass and one Astra verification; `blind` adds an independent Astra pass before verification.
