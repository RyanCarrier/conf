---
name: herdr-worktree
description: "Spin up an isolated Herdr workspace + git worktree for one or more GitHub issues (or ad-hoc tasks) and open Claude in each with the /auto-branch command typed, submitted when the user clearly asked for the agent to start and left unsubmitted when unsure. Use when the user asks to start, handle, take on, work on, kick off, or spin up issue(s) in worktrees / new workspaces — e.g. 'start #146', 'handle those issues now', 'kick these off', 'spin up worktrees for the ones we just made'. One Herdr workspace per issue. Wraps the gwthcauto shell function; only works when THIS session is inside Herdr (HERDR_ENV=1)."
---

# herdr-worktree

Open a fresh Herdr workspace + git worktree for a GitHub issue (or ad-hoc task) and launch Claude in it, with `/rc-toolkit:auto-branch <issue>` typed. It is **submitted** (`-g`) when the user clearly asked for the agent to start, and **left for the user to submit** when unsure, so they can review it first. Runs **in the background by default**: the new workspace is created unfocused and a desktop notification fires when Claude is ready, so a launch never pulls the user out of the workspace they are in. This is the Herdr-native version of `gwtatauto`.

> There is an in-place sibling, `gwthauto` (no `c`), that does the same branch-name + worktree + typed `/auto-branch` flow **in the workspace you're already in** — no new workspace, no `-f`, quiet (no notifications). This skill is for the "spin up a fresh isolated workspace" case and uses `gwthcauto`; only reach for `gwthauto` if the user explicitly wants to take over the current workspace.

## Prerequisites (check first)

1. **This session must be inside Herdr.** Run `test "${HERDR_ENV:-}" = 1`. If it fails, say the session is not inside Herdr and STOP — do not try to substitute another mechanism. (Outside Herdr, the user runs `gwtatauto <issue>` or `gwtauto <issue>` themselves in a terminal.)
2. `gwthcauto` must be defined (it lives in the user's sourced profile, `~/.rcarrier_gwt.sh`). `jq`, `gh`, and `claude` must be on PATH — `gwthcauto` checks and errors clearly if not.

## How to run

One invocation per issue, via Bash:

```bash
gwthcauto [-m <model>] [-e <effort>] [-f] [-g] <issue-number | "task description">
```

- `gwthcauto 146` — background; notifies when `/auto-branch` is typed and ready
- `gwthcauto -m opus -e high 146` — Opus at high effort
- `gwthcauto --model fable make the retry backoff jittered`
- `gwthcauto -f 146` — also switch to the new workspace (default: stay put)
- `gwthcauto -g 146` — also submit `/auto-branch` (auto-launch)

Pick the flags from what the user asked for:

- `-g`/`--go` (submit `/auto-branch`) when the request clearly means "start the agent working". Examples: "start it", "set it off", "set off an agent", "kick it off", "launch it", "get an agent on it", "let it run", "don't wait for me", "submit it".
- **No `-g` when unsure.** Leave it typed for the user to submit when the request only says to create or open the worktree ("spin up a worktree", "open a workspace for #146", "get it ready"), when the user says they want to set something in the pane themselves, or when you cannot tell which they meant. A typed command costs the user one Enter. A wrongly started agent costs a run they did not want.
- `-f`/`--focus` only when they want to be taken there — "switch me to it", "open it in front of me", "take me to that workspace", "focus it". Combine with `-g` if they ask for both (`gwthcauto -g -f 146`).

`-e`/`--effort` (`low | medium | high | xhigh | max`) sets Claude's effort at launch; `gwthcauto` rejects any other value before it makes a branch. Always pass it: take it from the issue's `Suggested model ... (effort: ...)` line, or from the user if they name one (the user's choice wins). With no hint, use the mapping below. Report the model and effort you launched with.

It: has a headless haiku name the branch, `gwta` creates the worktree (in a subshell, so the caller's pane does not move), opens a new Herdr workspace at the worktree with Claude **unfocused** (background), and — via a background poller — types `/rc-toolkit:auto-branch <issue>` into that pane once Claude is ready, **without submitting it**, then fires a `worktree ready` desktop notification. `-f/--focus` switches to the workspace instead; `-g` also presses Enter to launch.

## Model mapping

Default **Opus**. Use `-m opus` explicitly for Trivial–High. Use `-m fable` **only** for genuinely High + open-ended long-horizon work (native/FFI/concurrency, can't be proven locally). If the issue body carries a `Suggested model:` line, follow it, effort included.

Effort with no hint: Trivial/Low → `-e medium`, Medium → `-e high`, High → `-e xhigh`.

To change effort on a session that is already running, type `/effort <level>` into its pane (`herdr pane send-text <pane> "/effort xhigh"`, then `herdr pane send-keys <pane> Enter`). It works while the agent is busy and applies from its next reply. It also saves that level as the user's default for new sessions, so say so.

## Guardrails

- **Confirm the issue number(s)/description with the user before running.** Each call creates a real git worktree and launches a real Claude instance (cost). Do not run speculatively. If the user refers to issues indirectly ('handle those', 'the ones we just made'), resolve them to concrete issue numbers from the conversation and confirm the list first.
- **One workspace per issue.** For several issues, call `gwthcauto` once per issue. (Only relevant here: if two issues touch the same file, tell the user to merge them in order — that's a per-project concern, not this skill's.)
- **Submit only on a clear "start it"; otherwise leave it typed. Never focus unless asked.** Use `-g` when the user clearly asked for the agent to start (see "How to run"). When unsure, omit it: `/auto-branch` stays typed and the user submits. Do not send Enter into the pane yourself afterwards, and do not switch the user to it unless they asked (`-f`). In your report, say which you did: "started" or "typed, waiting for you to submit".
- **Don't assume success.** The `/auto-branch` typing is backgrounded and driven off herdr's agent status (it waits for the agent to reach `idle`); a `worktree ready` notification fires when it lands. If a new worktree first shows Claude's trust-folder dialog, a `worktree needs you` notification fires instead — the user opens that workspace and trusts the folder, then the command is typed. After running, report the workspace id and that a notification will fire. If it never types (no notification after ~2 min), the user can type `/rc-toolkit:auto-branch <issue>` themselves in the new workspace.

## If something goes wrong

`gwthcauto` echoes what it did (branch, worktree path, workspace id). Since this session is inside Herdr, drive and inspect the new workspace with the **`herdr` skill** (load it) or `herdr --help`:

- Find it: `herdr workspace list`, then `herdr pane list --workspace <id>`.
- See the pane: `herdr pane read <pane> --source visible --lines 40`.
- Check Claude is up: `herdr agent get <pane>` (`agent_status` is `idle`/`working`/`done`), or `herdr pane process-info --pane <pane>` and look at `.cmdline` for `claude` — on macOS the `.name` field is the version string (e.g. `2.1.265`), not `claude`.
- Inspect/adjust the launcher itself: the `gwthcauto` function lives in `~/.rcarrier_gwt.sh`.

Common failures:
- **Not in Herdr** (`HERDR_ENV` unset) → `gwthcauto` refuses; the user runs `gwtatauto`/`gwtauto` in a plain terminal instead.
- **Missing `jq` / `gh` / `claude`** → `gwthcauto` errors naming the missing tool.
- **Branch/worktree** → haiku failed to name a valid branch, or the branch/worktree already exists; rerun or let the user resolve it.
- **`/auto-branch` not typed** (background poller timed out — Claude slow to start, or a trust-folder dialog still open) → nothing is lost; type `/rc-toolkit:auto-branch <issue>` in the new workspace by hand.

## When NOT to use

- Outside Herdr (see prerequisite 1).
- When the user wants to work in the current session/branch rather than spin up a new isolated worktree.
