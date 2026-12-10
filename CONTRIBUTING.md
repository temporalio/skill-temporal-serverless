# Contributing

Read [`AGENTS.md`](AGENTS.md) first. It holds the repository layout and the rules for writing the skill; this page covers the workflow.

## Making a change

1. Create a branch from `main` in a clone of the repository. If you installed the skill by cloning it into your agent's skills directory, as the README's [Installation](README.md#installation) section describes, use that clone. It is already installed, so skip step 2.
2. Load your clone as the installed skill. Move any existing install of the skill aside, then link your clone into the agent's skills directory. From the root of your clone, for Claude Code:

   ```bash
   mkdir -p ~/.claude/skills
   ln -s "$PWD" ~/.claude/skills/temporal-serverless
   ```

   For Codex, link it to `$CODEX_HOME/skills/temporal-serverless` if `CODEX_HOME` is set, otherwise to `~/.codex/skills/temporal-serverless`.
3. Open a new agent session so it loads your copy. Invoke the skill by name, `/temporal-serverless` in Claude Code or `$temporal-serverless` in Codex, and give it a task like the ones in the README's [Usage](README.md#usage) section.
4. Test the change as [Testing a change](#testing-a-change) describes.
5. Open a PR against `main` and request review from the AI Foundations team (`@temporalio/ai-sdk`). They own the repository, and every PR needs their approval to merge.

## Testing a change

- For a major change, such as a new provider, a new SDK guide, or a change to what the agent does in the deployment workflow or teardown, test the whole skill. In a new session, have the agent deploy a Worker to a real account, run a Workflow on it, and remove what it created.
- For a new provider, run that test with a fresh agent given only the skill files. Cover a Workflow on a running instance, a scale from zero where practical, an update and rollback, and one deliberate failure diagnosed from the docs. Note what the agent had to find outside the skill. A missing step, permission or field the skill depends on is a documentation gap. Checking an installed API, `--help` or linked docs is expected.
- Run the affected guide end to end, exactly as written, when the change alters what the agent does: a command, code, a config value, step order, or a wait or stop condition. Build, package and deploy as the provider's guide says, then register the version, check the Task Queue binding, run a Workflow of the type the sample registers, and confirm scale-in or shutdown.
- For a change that doesn't alter what the agent does, such as spelling, grammar, formatting, links or moving text between sections, check that links and anchors resolve and read the changed text in context.
- If you're not sure which applies, run the guide end to end.

## Pull requests

- Keep each PR to one change. Put a shared refactor in its own PR and explain it in the description.
- A large change can be split into stacked PRs, for example provider references, then SDK guides, then the `SKILL.md` and README wiring. In a stack, commit each fix on the lowest branch that owns the file and merge it up. The repository squash-merges, so once the lowest PR merges, move the next branch onto `main` with `git rebase --onto main <merged-branch>`.
- Before requesting review, read every changed sentence yourself and ask whether the agent needs it and whether it will stay true. This matters most for text an LLM drafted.
- When a reviewer flags a kind of problem, search every file for it. Fix the matches within your change's scope, and list the others in the PR description.
- Reply to each review comment with what changed.
