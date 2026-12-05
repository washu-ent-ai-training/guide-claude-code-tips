<p align="center"><sub>Washington University in St. Louis</sub></p>

<h1 align="center">Claude Code Tips and Tricks</h1>

<p align="center"><b>Practical, verified tips for developers using Claude Code</b><br>WashU IT Enterprise AI</p>

> [!WARNING]
> **DRAFT.** Compiled from Anthropic's official documentation in December 2026 and still being reviewed. Claude Code
> changes often, so check the linked docs if something looks different.
>
> **At WashU:** sign in to the **WashU-managed Claude workspace** (check with `/status`; a personal account isn't covered, even with your
> @wustl.edu email) and never put PHI in Claude Code. For WashU-specific
> guardrails and starter templates, see [**Claude Code at WashU**](https://github.com/washu-ent-ai-training/guide-claude-code-at-washu).

A practical, no-fluff guide to getting more out of [Claude Code](https://code.claude.com/docs/en/overview), Anthropic's agentic coding tool, in the terminal, the desktop app, and the VS Code extension. Each tip was checked against the official docs in December 2026. Claude Code ships updates often, so if something looks different on your machine, run `claude --version` and look at the linked docs page.

> **The short version:** tell Claude what it can't see, give it a check it can run, and put rules that can never be broken in config, not in prose.

## 1. Install and first run

The native installer is the recommended route. Installing with npm is deprecated. The `curl ... | bash` and
`irm ... | iex` lines run Anthropic's install script; only run them from the official URLs shown.

```bash
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash

# Homebrew
brew install --cask claude-code

# Windows (PowerShell)
irm https://claude.ai/install.ps1 | iex

# then, from your project folder
cd my-project
claude
```

**VS Code:** install the "Claude Code" extension from the Extensions view. Some handy shortcuts are `Cmd+Esc` (Mac) or `Ctrl+Esc` (Linux) to move focus between the editor and Claude, and `Option+K` / `Alt+K` to insert an `@file#5-10` reference to your selected lines. Note that the extension doesn't put `claude` on your PATH, so install the CLI too if you want it in a terminal.

## 2. CLAUDE.md: keep it short

`CLAUDE.md` is a Markdown file that Claude loads at the start of **every** session. Every line in it costs a little attention on every task, so only write down things Claude can't work out by reading the repo.

| File | Scope | Commit it? |
|---|---|---|
| `~/.claude/CLAUDE.md` | You, in all projects | No |
| `./CLAUDE.md` or `./.claude/CLAUDE.md` | Everyone on the project | Yes |
| `./CLAUDE.local.md` | You, in this project | No (add to `.gitignore`) |
| `subdir/CLAUDE.md` | Loads when Claude works on files in that folder | Yes |

Files in parent folders load at launch. Files in subfolders load on demand, once Claude touches a file in that folder. If your repo already has an `AGENTS.md` and no `CLAUDE.md`, Claude Code reads the `AGENTS.md`.

**Recommended if your team uses several AI tools:** keep shared rules in `AGENTS.md` (the cross-tool standard that
Codex, Copilot, and others read) and put a single line, `@AGENTS.md`, at the top of `CLAUDE.md`, followed by anything
only Claude needs. Claude Code reads `AGENTS.md` on its own only when there's no `CLAUDE.md`, so the import keeps
both working. See the [AGENTS.md guide](https://github.com/washu-ent-ai-training/guide-agents-md).

**What belongs in it:**

- Exact commands for build, test, typecheck, and lint, including how to run *one* test file
- Places where the code is misleading ("`src/legacy/` is live, but don't copy its patterns")
- Decisions the team made that aren't written down anywhere in the code
- Anything you've had to correct twice already

```markdown
# Commands
- Install: pnpm install
- Run one test file: pnpm vitest run path/to/file.test.ts
- Typecheck: pnpm tsc --noEmit

# Conventions
- Use the error helpers in src/lib/errors.ts, never throw raw strings
- src/legacy/ is still live but don't copy its patterns into new code

# Gotchas
- Integration tests need DATABASE_URL set, see .env.example
```

**Tips**

- Run `/init` to generate a first draft. After that, most of the work is deleting lines. Try to stay **under 200 lines**.
- Run `/context all` to check which memory files actually loaded.
- Use `@path/to/file` to import another file, for example `@docs/testing.md`. Imports can nest up to four hops deep.
- Rules that only apply to part of the codebase go in `.claude/rules/*.md` with a `paths:` filter, so they only load when Claude is working in those paths:

  ```markdown
  ---
  paths:
    - "src/api/**/*.ts"
  ---
  - Validate request bodies with the zod schemas in src/api/schemas/
  ```

- **About the `#` shortcut:** old guides say to start a message with `#` to save a memory. The current docs no longer list it. Instead, say "remember that…" (Claude saves it to auto memory) or "add this to CLAUDE.md", or edit the files with `/memory`.
- Writing IMPORTANT or ALL CAPS won't make a rule stick. If Claude keeps missing a line, either the file is too long or the rule should be a [hook](#9-hooks-rules-that-always-run).

## 3. Workflow: explore, plan, code, commit

For anything bigger than a quick fix, split the work into phases:

1. **Explore.** Ask Claude to read the relevant code and explain it. Don't let it write anything yet.
2. **Plan.** Switch to **plan mode**, where Claude researches and proposes changes without editing your source files.
3. **Code.** Approve the plan and let Claude implement it, running checks as it goes.
4. **Commit.** Ask Claude to commit, or to open a PR (`create a pr`) if `gh` is installed.

Three ways to get into plan mode:

```text
Shift+Tab                         # cycle modes until the status bar shows "⏸ plan mode on"
/plan fix the auth bug            # enter plan mode with a task in one step
claude --permission-mode plan     # start a session in plan mode
```

Press `Ctrl+G` to open the proposed plan in your editor and change it before Claude starts. At the approval prompt, press `Esc` first if you want to leave plan mode, because `Shift+Tab` at that prompt **approves** the plan.

**Not sure what you want yet?** Ask Claude to interview you:

```text
I want to add rate limiting to the public API but haven't thought it through yet.
Interview me until you could write the spec, then write it to SPEC.md.
```

Then start a fresh session and build from `SPEC.md`.

**Write specific prompts.** Name the file, describe the symptom, and say what "fixed" looks like:

| Instead of | Try |
|---|---|
| "fix the login bug" | "users report login fails after the session times out. look at token refresh in src/auth/, write a failing test that reproduces it, then fix it" |

When you want the fuller version of something rather than the smallest thing that works, say **"be ambitious"** and list what you expect, for example empty and error states, or keyboard navigation.

## 4. Give Claude a check to run (test-driven loops)

Claude stops when the work *looks* done. Give it something that comes back pass or fail, and it can close the loop on its own. That check might be a test file, a build's exit code, a linter, or a script that compares output against a fixture.

A test-driven loop works well:

```text
write failing tests for the parser edge cases in tests/parser/, confirm they fail,
commit them, then implement until they pass. don't change the tests.
```

Here are your options, from softest to strictest:

- **In the prompt:** "run the auth tests after, and keep going until they pass."
- **`/goal`:** `/goal all tests in tests/auth pass and lint is clean`. A separate model checks the condition after every turn.
- **`Stop` hook:** Claude Code itself refuses to let the turn end until your script passes (see [Hooks](#9-hooks-rules-that-always-run)).
- **Fresh reviewer:** `/code-review` reviews your diff in a subagent that never saw the conversation.

Ask for **evidence**: the command Claude ran and what it printed. "All tests pass" on its own tells you very little.

## 5. Screenshots, files, and piped input

Hand Claude what it needs directly instead of describing it.

- **Images:** drag and drop an image into the window, paste one with `Ctrl+V` (`Alt+V` on Windows/WSL), or give a path. Mockups and screenshots of errors work especially well:

  ```text
  Generate CSS to match this design mockup [Image #1]
  ```

- **Files:** type `@` to autocomplete a path. `@src/utils/auth.js` includes the file's contents, and `@src/components` includes a directory listing.
- **Command output:**

  ```bash
  cat error.log | claude -p "what's going on here"
  ```

## 6. Keyboard tricks

| Key | What it does |
|---|---|
| `Esc` | Stop Claude mid-action. Work done so far is kept, so you can redirect. |
| `Esc` `Esc` (on an empty prompt) | Open the **rewind** menu to roll back code, conversation, or both. With text in the prompt, it clears the draft instead. |
| `Shift+Tab` | Cycle permission modes (Manual → Accept edits → Plan, plus Auto where available) |
| `!` at start | Shell mode. Runs a command directly and adds its output to the session, e.g. `! npm test` |
| `@` | File path autocomplete |
| `/` at start | Commands and skills |
| `Ctrl+G` | Edit your prompt (or a plan) in your default text editor |
| `Ctrl+O` | Toggle the transcript viewer to see detailed tool calls |
| `Ctrl+R` | Reverse-search prompt history |
| `Ctrl+B` | Send a running command or agent to the background |
| `Ctrl+S` | Stash the current prompt, and press again to restore it |
| `\` + `Enter` or `Ctrl+J` | New line without sending (works in any terminal) |
| `Ctrl+C` | Interrupt. On an empty prompt, press twice to exit. |

**Rule of thumb:** watch the first minute of a task and hit `Esc` as soon as Claude drifts. If you've corrected the same thing twice, run `/clear` and write one better prompt instead of trying a third correction.

> Checkpoints only cover files Claude edited with its own file tools. Changes made through Bash commands aren't restored, so keep using git.

## 7. Slash commands worth knowing

| Command | Use it to… |
|---|---|
| `/init` | Generate a starter `CLAUDE.md` |
| `/clear [name]` | Start fresh between unrelated tasks. A name labels the old session for `/resume`. |
| `/compact [focus]` | Summarize the conversation so far, e.g. `/compact keep the API changes and test commands` |
| `/context [all]` | See what's using context, and which memory files loaded |
| `/resume [session]` | Pick a past session back up. `claude --continue` / `claude --resume name` do the same from your shell. |
| `/rewind` | Roll back code and/or conversation (aliases `/undo`, `/checkpoint`) |
| `/plan [task]` | Enter plan mode |
| `/status` | Version, model, account, connectivity |
| `/permissions` | View and edit allow / ask / deny rules |
| `/memory` | Edit CLAUDE.md files and toggle auto memory |
| `/hooks` | View hook configuration |
| `/agents` | Reminds you how to manage subagents (ask Claude, or edit `.claude/agents/`) |
| `/mcp` | Manage MCP servers and OAuth logins |
| `/usage` (alias `/cost`) | Session cost and plan usage |
| `/model`, `/effort` | Switch model, or set reasoning effort (`low` … `xhigh`, `max`) |
| `/btw [question]` | Ask a side question without adding it to the history |
| `/code-review`, `/security-review` | Review your diff for bugs or vulnerabilities |
| `/doctor` | Diagnose setup problems. `/doctor prompt-audit` flags stale or conflicting instructions. |
| `/sandbox` | Turn on OS-level sandboxing for shell commands |

`/agents` and `/hooks` used to open full interactive editors. These days `/agents` only prints a reminder and `/hooks` only shows your configuration. The simplest way to create either one is to ask Claude ("write a hook that blocks edits to the migrations folder").

## 8. Permissions and modes

### Modes

| Mode | What happens |
|---|---|
| `default` (Manual) | Claude asks before edits and non-read-only commands |
| `acceptEdits` | File edits in your working directory go through without asking |
| `plan` | Claude researches and proposes but doesn't edit |
| `auto` | A background classifier reviews actions instead of you. This is the default in new terminal and VS Code sessions where it's available. |
| `dontAsk` | Anything that would prompt is denied (good for locked-down CI) |
| `bypassPermissions` | Approves everything not covered by deny/ask rules. **Only for isolated containers or VMs.** |

### Rules

Rules live in `settings.json` and are checked in this order: **deny, then ask, then allow**. The first match wins, and a deny at any level can't be overridden.

```json
{
  "permissions": {
    "allow": ["Bash(npm run test *)", "Bash(pnpm tsc --noEmit)"],
    "ask":   ["Bash(git push *)"],
    "deny":  ["Read(./.env)", "Read(./.env.*)", "Read(./secrets/**)"]
  }
}
```

- `Bash(git diff *)` matches `git diff` with or without arguments. The **space before `*`** matters, because `Bash(git diff*)` would also match `git diff-index`.
- Other rule forms: `Edit(/src/**/*.ts)`, `WebFetch(domain:example.com)`, `mcp__github__get_*`, `Agent(Explore)`.
- Path prefixes: `//` means absolute from the filesystem root, `~/` means your home folder, and `/` means relative to the settings file's project.

**Where settings live:**

- `~/.claude/settings.json`: just you, all projects
- `.claude/settings.json`: committed and shared with the team
- `.claude/settings.local.json`: just you, this project. "Yes, and don't ask again" saves rules here.

Too many prompts in Manual mode? Run `/fewer-permission-prompts`. It scans your recent sessions for common read-only commands and adds them to an allowlist.

## 9. Hooks: rules that always run

`CLAUDE.md` is guidance that Claude *usually* follows. A **hook** is a command that Claude Code (the harness) runs every time, whatever the model decides. Use hooks for rules with **zero** exceptions, like "always format" or "never edit `migrations/`."

**Format every file Claude edits** (`.claude/settings.json`):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
          }
        ]
      }
    ]
  }
}
```

**Don't let Claude finish until the typecheck passes:**

```json
{
  "hooks": {
    "Stop": [
      { "hooks": [ { "type": "command", "command": "pnpm tsc --noEmit 1>&2 || exit 2" } ] }
    ]
  }
}
```

How hooks work:

- Hook input arrives as JSON on **stdin**, with fields such as `tool_name` and `tool_input.file_path`.
- **Exit 2** is the blocking signal. On `PreToolUse` it blocks the tool call, and on `Stop` it sends Claude back to work. Whatever you print to stderr is shown to Claude.
- `PostToolUse` runs after the tool has already run, so it can't undo the call. It can only give feedback.
- `$CLAUDE_PROJECT_DIR` points at the project root, which is handy for scripts in `.claude/hooks/`.
- Commonly used events: `PreToolUse`, `PostToolUse`, `Stop`, `SessionStart`, `UserPromptSubmit`, `Notification`.

Hooks need `jq` for JSON parsing. Install it with `brew install jq` or `apt-get install jq`.

## 10. Skills and custom commands

A **skill** is a reusable procedure saved as `SKILL.md`. Custom slash commands have been **merged into skills**: old `.claude/commands/*.md` files still work, but new work should go in skills.

| Location | Scope |
|---|---|
| `.claude/skills/<name>/SKILL.md` | Project, shared through git |
| `~/.claude/skills/<name>/SKILL.md` | You, all projects |

You type `/name` to run it. Claude can also load a skill on its own when the `description` matches the task. Until then, only the name and description sit in context, which makes skills lighter than putting the same text in `CLAUDE.md`.

Useful frontmatter fields:

- `description`: what the skill does and when to use it. Claude reads this to decide when to load the skill.
- `disable-model-invocation: true`: only *you* can start it. Use this for anything with side effects, like a release.
- `argument-hint`: an autocomplete hint such as `[issue-number]`
- `allowed-tools`: tools the skill can use without prompting

Inside the body, `$ARGUMENTS` holds whatever you typed after the command, and `` !`git diff HEAD` `` runs a shell command and pastes its output in before Claude reads the skill. See [`templates/custom-command-example.md`](templates/custom-command-example.md).

## 11. Subagents

Subagents are helpers with their own context window. Claude already delegates on its own, for example sending wide codebase searches to the built-in **Explore** agent. Subagents are worth it when you want to:

- Run independent pieces of work in parallel
- Keep long output, like a full test run or a wide search, out of your main conversation
- Get a reviewer who hasn't seen how the code was written
- Restrict tools, for example a reviewer that can read but not edit

Define your own in `.claude/agents/` (project) or `~/.claude/agents/` (personal):

```markdown
---
name: reviewer
description: Reviews changed files against the spec they were built from. Use after implementing a feature, before opening the PR.
tools: Read, Grep, Glob
model: haiku
---
You're reviewing code you didn't write. Compare the changed files against the spec,
check every requirement is implemented and edge cases have tests,
and report only gaps that affect correctness. Skip style.
```

To call one, say `use the reviewer subagent to check SPEC.md against my changes`, or type `@agent-reviewer`.

**Cost note:** every subagent spends its own tokens. Subagents give you parallelism or a fresh pair of eyes, not a smarter answer. Use `model: haiku` for simple jobs.

## 12. MCP: connect outside tools

If a tool has a CLI (like `gh`), Claude can usually just use it. For systems without one, use the Model Context Protocol (MCP).
At WashU, use only MCP servers WashU has enabled or that you fully trust, pin versions for local servers, and
keep API keys out of shared config files:

```bash
# remote HTTP server
claude mcp add --transport http notion https://mcp.notion.com/mcp

# local stdio server (everything after -- is the launch command); pin an exact version
claude mcp add --transport stdio my-tool -- npx -y some-mcp-server@1.2.3

# share with the team via .mcp.json in the repo
claude mcp add --transport http shared-server --scope project https://example.com/mcp

claude mcp list
claude mcp remove notion
```

Scopes: `local` (the default: you, this project), `project` (`.mcp.json`, committed), and `user` (you, all projects). Inside a session, `/mcp` handles OAuth logins and lets you disable servers you aren't using. **Connected servers add tool definitions to your context even when idle**, so turn off the ones you don't need.

## 13. Context hygiene

Most current models have a 1M-token window and compact automatically, so running out is rare. A cluttered context still gives worse answers and costs more, because every request re-sends the whole conversation.

- **`/clear` between unrelated tasks.** It's free, and the next task stops paying for the last one's history.
- **`/compact <focus>`** when you want to keep going but trim the history.
- **`/context`** shows what's taking up space, and **`/usage`** shows where your spend went.
- **`/btw`** for quick questions that shouldn't stay in the history.
- **Name long-running work** with `/rename oauth-migration`, then pick it up later with `claude --resume oauth-migration`.
- Disable MCP servers you aren't using, and move rarely needed instructions out of `CLAUDE.md` into skills or path-scoped rules.

## 14. Parallel sessions with git worktrees

Give each parallel task its own checkout so edits can't collide:

```bash
claude --worktree feature-auth     # or: claude -w feature-auth
claude --worktree bugfix-123       # in a second terminal
```

- A worktree is a fresh checkout, so gitignored files like `.env` aren't there and dependencies aren't installed. List small files to copy in a `.worktreeinclude` file at the repo root (same syntax as `.gitignore`).
- Claude Code offers to clean up worktrees it created when you exit. Worktrees from `claude -p --worktree` you remove yourself with `git worktree remove <path>`.
- The **desktop app** can run several sessions side by side.
- A second session makes an easy independent reviewer: one session writes the code, another reviews `@path/to/file` without having seen how it was written.

## 15. Headless mode: `claude -p` in scripts and CI

`claude -p "prompt"` runs once and exits, which is how you use Claude Code in scripts, git hooks, and CI.

```bash
# one-off question
claude -p "What does the auth module do?"

# pipe in data, write out a result
cat build-error.txt | claude -p 'concisely explain the root cause of this build error' > output.txt

# JSON output, parsed with jq
claude -p "Summarize this project" --output-format json | jq -r '.result'

# pre-approve only the tools a job needs, deny everything else, cap the turns
claude --bare -p "Look at my staged changes and create an appropriate commit" \
  --allowedTools "Bash(git diff *),Bash(git status *),Bash(git commit *)" \
  --permission-mode dontAsk \
  --max-turns 20
```

Useful flags:

- `--bare` skips your hooks, skills, MCP servers, and `CLAUDE.md`, so runs start faster and behave predictably. It needs `ANTHROPIC_API_KEY` (or cloud provider credentials), because it doesn't use your claude.ai login.
- `--output-format json | stream-json`, plus `--json-schema` for structured output
- `--max-turns`, `--max-budget-usd` to cap the run
- `--append-system-prompt "You are a security engineer…"`
- `--continue` / `--resume <session_id>` for multi-step scripts

For GitHub workflows, see the [GitHub Actions docs](https://code.claude.com/docs/en/github-actions). **Try a batch job on three files first**, fix the prompt, then run the rest.

> **Heads-up:** without `--bare`, `claude -p` runs a repo's `.claude/settings.json` hooks and `.mcp.json` servers with **no trust dialog**. Don't run plain `claude -p` inside a repo you haven't reviewed.

## 16. Safety

- **Deny rules for secrets.** `deny` rules apply in every mode, including auto and bypass:
  ```json
  { "permissions": { "deny": ["Read(./.env)", "Read(./.env.*)", "Read(./secrets/**)", "Read(~/.ssh/**)"] } }
  ```
  Know the limits: a `Read` deny also covers simple commands like `cat .env`, but **not** a script that opens the file. For real enforcement, add the sandbox with `/sandbox`.
- **Untrusted repos.** Claude Code shows a workspace trust dialog the first time you open a folder, and project allow rules and hooks wait until you accept it. Read `.claude/settings.json`, `.claude/hooks/`, and `.mcp.json` before you trust a repo you cloned from a stranger.
- **Prompt injection.** Web pages, issues, READMEs, and MCP results can contain instructions aimed at the model. Review commands before approving them, avoid piping untrusted content straight into Claude, and only connect MCP servers you trust.
- **Bypass mode only in sandboxes.** `--dangerously-skip-permissions` (same as `--permission-mode bypassPermissions`) gives **no protection against prompt injection**. Only use it in containers, VMs, or dev containers with no access to your real machine or credentials. Claude Code refuses to run it as root.
- **Auto mode is a judgment call, not a guarantee.** Put your "never" rules in deny rules or hooks.
- **Review before you merge.** Run `/security-review` on your branch, and keep branch protection on `main` so a person approves the merge.
- Report suspicious behavior with `/feedback`, and file bugs at [github.com/anthropics/claude-code/issues](https://github.com/anthropics/claude-code/issues).

## 17. Old advice you can drop

| Old advice | Why it's outdated |
|---|---|
| "think hard / think harder" | Use `/effort` instead. Those words are ordinary text now. (`ultrathink` still asks for deeper reasoning on one turn.) |
| ALL CAPS / IMPORTANT in CLAUDE.md | Current models follow plain wording. Rules that must hold belong in hooks. |
| Describe your whole architecture in CLAUDE.md | Claude reads the repo itself. Only write what isn't in it. |
| "Don't be lazy, keep going" | Give Claude a check to pass instead (`/goal`, tests, a `Stop` hook). |
| `# note` to save a memory | Say "remember…" or use `/memory` instead. |
| `npm install -g @anthropic-ai/claude-code` | Use the native installer. |

## Sources

Official docs and pages read while writing this guide (December 2026):

- https://code.claude.com/docs/en/best-practices (the old `anthropic.com/engineering/claude-code-best-practices` post now redirects here)
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/common-workflows
- https://code.claude.com/docs/en/interactive-mode
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/permission-modes
- https://code.claude.com/docs/en/permissions
- https://code.claude.com/docs/en/hooks
- https://code.claude.com/docs/en/hooks-guide
- https://code.claude.com/docs/en/skills
- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/mcp
- https://code.claude.com/docs/en/headless
- https://code.claude.com/docs/en/security
- https://code.claude.com/docs/en/vs-code
- https://github.com/anthropics/claude-code

## Templates in this repository

| File | What it is |
|---|---|
| [`templates/hooks-format-example.json`](templates/hooks-format-example.json) | A `PostToolUse` hook that formats files after Claude edits them (merge into `.claude/settings.json`) |
| [`templates/custom-command-example.md`](templates/custom-command-example.md) | A skill you run as `/review-changes`; save as `.claude/skills/review-changes/SKILL.md` |

---

<p align="center"><sub><b>DRAFT</b> · WashU IT Enterprise AI · Washington University in St. Louis<br>
Not affiliated with or endorsed by Anthropic. Read-only. For WashU internal use; see <a href="LICENSE">LICENSE</a>.</sub></p>
