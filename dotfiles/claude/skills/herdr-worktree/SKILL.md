---
name: herdr-worktree
description: Create or open a git-worktree-backed herdr workspace so an agent gets its own isolated checkout of a branch, laid out as a terminal tab split 60/40 with the harness beside it plus a lazygit tab, and bind your own session to that checkout with EnterWorktree. Use when the user asks to work on a branch in a separate workspace, to spin up an isolated checkout, to open an existing worktree as a space, when parallel work on two branches of one repo would otherwise collide in a single checkout, or when you need to reach the agent running in another herdr space. Requires running inside herdr (HERDR_ENV=1).
---

# herdr worktree spaces

A herdr **space** is identified by a directory. A **worktree-backed space** is a
space whose directory is a git worktree — a second checkout of the same repo on
a different branch, sharing one `.git`.

This is how two agents work on two branches of one repo without fighting: each
gets its own working directory, its own `git status`, its own build output.

Everything below shows up in the herdr sidebar immediately; there is no
separate "register with the UI" step.

## Check you are inside herdr first

```bash
test "${HERDR_ENV:-}" = 1
```

If this fails, stop and say you are not running inside herdr. Do not try to
drive someone else's session from outside.

**Never run bare `herdr`** — it launches or attaches the TUI, and with no TTY
it panics with `failed to initialize terminal`. Always use a subcommand.

## Say WHY the worktree exists

The agent in the new space opens with a prompt the layout script builds:

> You are working in the git worktree for branch refactor/rename-providers-to-doctors, checked out at /Users/nishantsingh/.herdr/worktrees/carestackone/refactor-rename-providers-to-doctors. The main checkout is /Users/nishantsingh/src/github.com/personal/projects/carestackone.

That is orientation and nothing else. It tells the agent where it is standing
and leaves it with no idea what it is standing there for, so it opens by asking
— or worse, guesses from the branch name. The branch name is a slug, not a
brief.

`--context` appends your sentences to that same prompt. **Put the brief in a
file and make `--context` a one-line pointer to it.** Write the file first —
the worktree does not exist yet, so it has to live outside:

```bash
mkdir -p ~/.cache/herdr-briefs
cat > ~/.cache/herdr-briefs/rename-providers-to-doctors.md <<'BRIEF'
# Rename Provider -> Doctor

Rename the Provider model and everything that references it to Doctor, across
the API and the web app.

## Constraints
- Keep the DB column names for now; a migration comes later.
- Do not touch the billing serializers; they are mid-review on another branch.

## Where to start
Map every usage before changing anything.
BRIEF

herdr-worktreeizer refactor/rename-providers-to-doctors main \
  --harness claude \
  --context "Read ~/.cache/herdr-briefs/rename-providers-to-doctors.md in full — it is your task brief — then carry it out."
```

which the agent receives as one prompt:

> You are working in the git worktree for branch ... The main checkout is ... Read ~/.cache/herdr-briefs/rename-providers-to-doctors.md in full — it is your task brief — then carry it out.

**Always pass it when you know the task**, which is almost always — the user
just told you why they want the worktree. Omit it only when you genuinely do
not know, and say that you did.

Why a file rather than the prose inline, given inline is fewer keystrokes:

- **Long inline context breaks agent startup.** The whole brief becomes one
  shell-quoted argument to `herdr agent start`, and a paragraphs-long one has
  been observed to blow the 90s startup timeout. The failure is the silent kind
  described below — you get a pane with the command sitting in it unexecuted and
  no agent at all. A one-line pointer never gets near that.
- **It survives quoting.** Apostrophes, `$`, backticks and quotes in your brief
  all have to run the gauntlet of a shell argument; in a heredoc'd file they are
  just text. `'BRIEF'` quoted as above disables interpolation entirely.
- **It can have structure.** Headings, bullets and a constraints section read
  far better to a fresh agent than one undifferentiated paragraph, and the file
  stays on disk as a reference the agent can re-read mid-task instead of
  scrolling back to turn one.
- **You can hand it more later.** Append to the file and tell the agent to
  re-read it, rather than restating everything in a message.

Keep the pointer sentence itself short and imperative, and give the path in
full. "Read X, then carry it out" is doing real work: without it an agent may
treat the path as trivia and open by asking what to do.

What belongs in it, given the agent starts with no other context:

- the goal in a sentence or two, in the user's terms
- the constraints and non-goals you were given — what NOT to touch is the part
  a fresh agent cannot infer and will get wrong
- where to start, if the user named a file, a ticket or an approach
- anything the user said that the branch name does not carry

What does not: the branch, the checkout path or the source repo — the first
sentence already states all three, and repeating them wastes the turn.

Mind the mechanics, all three inherited from how the prompt is delivered:

- **It submits on launch.** The context is the harness's own argument, not
  typed into the pane, so the agent spends a turn on it immediately. Write it
  as an instruction you actually want acted on, not as a note to be read later.
- **One shell argument, so quote it.** Newlines survive; an unquoted string
  loses everything after the first space. With the brief in a file the pointer
  is short enough that this stops being a hazard.
- **Only claude, codex and opencode carry it.** Any other kind starts bare and
  `--context` is silently dropped (the layout log says so). If the user picked
  one of those, tell them the space has no task in it.

### The branch name IS the agent name

`herdr-space-layout` names the agent after the branch's last segment
(`agent_name=${branch##*/}`) and passes it to `herdr agent start` unchanged — no
truncation, no sanitising. `herdr` then rejects anything that is not

> lowercase letters, digits, `-` or `_`, starting with a letter, **1–32 chars**

So `fix/devsh-migrate-against-stale-api-image` fails: the last segment is 37
characters. Pick the last segment to fit *before* you create anything —
`fix/devsh-stale-api-image` is the same branch, 21 characters, and works. The
name must also be **unique across live agents**, so two worktrees ending in the
same segment collide with `agent_name_taken` even in different repos.

### Verify the agent actually started

None of these failures reach your terminal. `herdr-worktreeizer` prints nothing
on success *or* on this kind of failure, **exits 0 either way**, and the sidebar
still shows a healthy-looking space with three tabs — so "I created it and
passed the context" is a claim you cannot make from the exit code. On failure
the layout falls back to `herdr pane run "$hpane" "$HARNESS"`, which leaves the
bare harness picker in the pane and throws your `--context` away.

The log is the only place it is recorded, so read it every time:

```bash
tail -2 ~/.cache/herdr-space-layout.log
```

You want the pair:

```
agent 'devsh-stale-api-image' (claude) started in w1T:p2
laid out ws=w1T cwd=... worktree=1 kind='claude' context=yes tabs=2
```

`context=yes` alone is not success — it only means the string reached the layout
script. Without a preceding `agent ... started` line, no agent exists and the
brief went nowhere. Cross-check with

```bash
herdr api snapshot | jq -r '.result.snapshot.agents[]? | "\(.name) \(.workspace_id) \(.cwd)"'
```

and if the space is empty, `herdr worktree remove --workspace <ws>`, delete the
branch, fix the name, and create it again.

`--context` also works on the open path, where it is the way to hand an
existing branch a fresh assignment:

```bash
herdr-worktreeizer --open refactor/rename-providers-to-doctors \
  --harness claude --context "Read ~/.cache/herdr-briefs/rename-providers-to-doctors.md — the handover section at the bottom is new — then carry on."
```

Same file, appended to rather than rewritten: the agent picking the branch up
gets the original brief and the handover in one read.

## Ask which harness BEFORE you create the space

The harness is not a detail you can fix afterwards. `herdr-space-layout` starts
the chosen agent in the harness pane with the branch context as its opening
prompt, so the choice is baked in at creation time — changing your mind later
means `prefix+shift+a` in that space, which ends the running agent's process.

So unless the user already named one, **ask** with AskUserQuestion. The options
are the harnesses this dotfiles repo actually configures — one directory each
under `dotfiles/` — plus `none`:

```
AskUserQuestion(questions=[{
  header: "Harness",
  question: "Which harness should run in the <branch> worktree space?",
  multiSelect: false,
  options: [
    {label: "claude",   description: "Claude Code — config tracked in dotfiles/claude"},
    {label: "codex",    description: "OpenAI Codex — config tracked in dotfiles/codex"},
    {label: "opencode", description: "OpenCode — config tracked in dotfiles/opencode"},
    {label: "none",     description: "Leave the picker in the pane; choose in the space"},
  ],
}])
```

Then pass the answer straight through as `--harness <kind>`. "none" means omit
the flag entirely.

Re-derive the list rather than trusting this snippet — `ls dotfiles/` is the
source of truth for which harnesses are configured here, and a fourth may have
been added since. AskUserQuestion takes at most four options, so a fifth
configured harness means dropping `none` and letting the user type it under
"Other".

`harness --list` is the other half of the picture: it prints one
`kind<TAB>label` per line for every recognised CLI actually on PATH, and that
list is longer (`pi`, `gemini`, `cursor`, `amp`, `droid`, `copilot`, ... are
all recognised kinds). Installed-but-unconfigured harnesses are legitimate
answers; they just start with stock settings, so they belong under "Other"
rather than in the offered options.

Only the three configured ones get an opening prompt: `claude` and `codex` take
it positionally, `opencode` needs `--prompt`. Any other kind starts bare and
the branch context is not typed in for it, so say so if the user picks one.

Skip the question when the user has already said which harness they want, or
when they asked for no agent at all.

## Create a space for a NEW branch

Preferred — one command, creates worktree + space + tabs:

```bash
herdr-worktreeizer <branch> [base] --harness <kind> --context "<why>"
# e.g. herdr-worktreeizer feat/thing main --harness claude --context "Add ..."
```

Non-interactive when given arguments, which is the agent path. Without
arguments it opens a create/open menu, which is the human path (bound to
prefix+shift+g).

Raw equivalent, if you need control over the steps:

```bash
herdr worktree create --workspace "$WS" --branch feat/thing --base main \
  --label feat-thing --focus
```

The checkout lands in `~/.herdr/worktrees/<repo>/<branch with / as ->`.

## Bind YOUR OWN session to the checkout

Creating the space is not enough, and the gap is easy to miss because the
sidebar looks right. `herdr-worktreeizer` gives the **user** a visible
workspace; it does not move **your** working directory.

Your Bash cwd resets between calls, so without this step every command needs
its own `cd` and one omission writes to the source branch — exactly what the
worktree existed to prevent. That happened in a real session before it was
caught.

Immediately after create/open:

```
EnterWorktree(path="~/.herdr/worktrees/<repo>/<branch with / as ->")
```

The path must appear in `git worktree list` for the repo that owns it, which
it does — herdr just created it. Once bound, cwd persists across Bash calls
and git operations outside the worktree are refused.

`ExitWorktree` will NOT delete a worktree entered this way. Use
`action: "keep"` to return to the original directory; real teardown is the
`herdr workspace close` / `herdr worktree remove` commands below.

### One entry only, for herdr worktrees

You get **one** EnterWorktree into a herdr checkout per session. Entering
another is rejected.

The reason is a mismatch worth understanding rather than memorising: the
first entry only requires the path to be in `git worktree list`, which a
herdr worktree satisfies. But **switching** from one worktree to another
additionally requires the target to live under the repo's
`.claude/worktrees/`, and herdr puts its checkouts in `~/.herdr/worktrees/`.
So the second hop has nowhere legal to land.

Practical consequence: decide which branch this session owns before binding.
To work a second branch, that is a second session — which is the model herdr
spaces already assume.

### While bound

- **Write plain, single-purpose commands.** The harness must be able to prove
  statically that a command stays inside the worktree, and refuses when it
  cannot. A heredoc with a redirect, or `cd ../.. && git ...`, are both
  rejected even when harmless.

- **A fresh checkout has no build artifacts.** Dependencies, `node_modules`,
  virtualenvs and the like belong to the source checkout — and container
  volumes usually bind there too, so nothing is shared. Install inside the
  worktree before trusting any verification step. (On this machine `pnpm` is
  not on PATH; `corepack pnpm install` works.)

## Handing a task to the agent in another space

`herdr-handoff` does this in one command, across harness kinds — the agent on
the other side can be claude, codex or opencode and the call is the same,
because delivery rides `herdr agent prompt` and herdr owns per-kind submission.

```bash
herdr-handoff list                                   # who is out there
herdr-handoff send homelab "Bump the k3s chart to 1.31 and push the branch."
herdr-handoff send w8:p2 "Run the suite and tell me what fails." --reply
```

`--reply` blocks until the other agent settles and prints what it wrote back,
which turns a fire-and-forget nudge into an actual request/response. Address a
target by name, by pane id, or by its directory basename.

Two things it handles that hand-rolling `herdr agent prompt` does not:

- **The brief goes inline, not as a path.** A pointer to a file under
  `~/.cache` made opencode stop and ask permission to read outside its working
  directory, and a handoff stalled on a dialog nobody was watching.
- **The reply lands in the RECIPIENT'S cwd**, the one place every harness
  writes unprompted; the sender collects it and deletes it, so no repo is
  polluted. Asking the recipient to run a command instead does not work —
  told to run `herdr-handoff reply ...`, opencode printed the command as prose
  rather than executing it.

It refuses to prompt an agent in the `blocked` state, because that means a
permission dialog is up and a submitted prompt would answer someone else's
yes/no question.

### Why not just ListAgents

`ListAgents` is claude-to-claude only — an opencode or codex pane is not a peer
and cannot be messaged that way. It also lists peers by **session name**, which
has nothing to do with the herdr **space label**: the agent in the `_dotfiles`
space registers as `herdr-implementation`, and sessions show up as
`carestackone-d9` while their space is labelled `carestackone`. Matching a
space label against that list concludes "no agent there" while an agent is
sitting right in it. Two separate namespaces, with no mechanical join.

`herdr agent list` is the richer source for the herdr half — `name`, `agent`
(the kind), `agent_status`, `cwd` and `pane_id` per live agent, which is more
than `herdr api snapshot` reports. `herdr-handoff list` is a readable view of
exactly that.

## Open a branch that ALREADY has a worktree

`create` fails or duplicates if the worktree exists. Use `open`:

```bash
herdr-worktreeizer --open <branch>      # branch name, or the checkout's directory name
# --harness and --context apply here too; see the two sections above.
```

Same tab layout as create, and it is a no-op-plus-focus when the worktree is
already open as a space. With no branch argument it shows a picker.

Raw equivalent:

```bash
herdr worktree list --workspace "$WS"   # what exists, and what is already open
herdr worktree open --workspace "$WS" --path <checkout> --label <label> --focus
```

Each entry in `worktree list` carries **`open_workspace_id`, present only when
this session already has that worktree open**. When it is set, `herdr workspace
focus "$id"` instead of opening — opening again stacks a duplicate space.

Address the checkout by `--path`, not `--branch`: paths are unique, and it is
the field `worktree list` gives you. `open` works wherever the checkout lives —
including `<repo>/.claude/worktrees/` — so there is no need to relocate
anything.

Beware `--cwd`: when you address the source repo by directory rather than by
`--workspace`, herdr materialises a space for the source repo too, so you get
two new spaces instead of one.

## Resolving which workspace you are acting on

This is the part that breaks silently. Two callers, two answers:

- Running in a **pane**: `HERDR_WORKSPACE_ID` is set — use it. The pane you are
  in is not necessarily the focused one.
- Running in a **popup**: `HERDR_ENV` is set but `HERDR_WORKSPACE_ID` is **not**.
  Fall back to the focused workspace:
  `herdr api snapshot | jq -r .result.snapshot.focused_workspace_id`

Passing an empty `--workspace` is not harmless — herdr answers with no source
repo, which surfaces as a confusing "not inside a git repository" while sitting
in a perfectly good one.

## The shape of a space

You almost certainly do not need to build one. `herdr-worktreeizer` calls
`herdr-space-layout`, which is the ONE place that decides what a space looks
like -- shared with `herdr-sessionizer` so the two cannot drift.

**The harness is a PANE, not a tab.** A worktree space comes out as:

```
tab 1 terminal        tab 2 lazygit
+-----------------+-------------+
| shell / nvim    | harness     |
|      60%        |    40%      |
+-----------------+-------------+
```

The harness shares the terminal tab as a right-hand split at ratio **0.6**
(ratio is the LEFT pane's share). Its agent is named after the branch's last
segment (`feat/vault-rotation` -> `vault-rotation`) and opens with the branch
and checkout in its prompt, plus whatever `--context` added. The space lands on
the harness pane. `--harness <kind>` picks which one without prompting; without
a TTY the picker is skipped and the menu is left in the pane.

This is the default. The escape hatch is an opt-OUT file, applied without a
rebuild:

```bash
touch ~/.local/state/herdr/harness-as-tab   # -> back to 1:terminal 2:harness 3:lazygit
rm    ~/.local/state/herdr/harness-as-tab   # -> the split (default)
```

Opt-out rather than opt-in because that file is machine-local state and is not
tracked in the repo: a fresh install would otherwise silently build the old
shape. A FILE, not an env var: these scripts are launched by herdr
keybindings, which do not inherit the shell you would export a variable in.

### Never look for a tab labelled `harness`

It is the single most likely way to get this wrong, and it fails silently in
the expensive direction: with the split on there is no such tab, so code that
hunts for one concludes the space has no harness and **creates a second
agent** in a space that already had one. Find the harness by its AGENT:

```bash
herdr agent list      # name, kind, agent_status, cwd, pane_id -- pane_id is the answer
```

`herdr-handoff` already does this, which is why it keeps working unchanged.

### Tab numbers are not stable across spaces

With the split on, a NEW space has lazygit at `prefix+2`. Spaces that were
retrofitted by moving an existing harness pane kept their original numbering,
so lazygit is still `prefix+3` there. Do not tell the user a number; tell them
the label.

### Retrofitting a space that still has a harness tab

`pane move` relocates the pane itself, so the running agent survives -- same
process, same `terminal_id`, same `agent_session`. Nothing is resumed or
restarted:

```bash
herdr pane move <harness pane> --tab <terminal tab> --split right \
  --target-pane <terminal pane> --ratio 0.6 --no-focus
```

herdr closes the emptied harness tab itself (`closed_tab_id` in the result).
Verify by comparing `agent_session.value` before and after: equal means the
conversation survived.

A space used to also get a gh-dash tab and a `hunk diff --watch` tab; both were
dropped, so do not add them back by hand and do not tell the user to expect
them. `gh-dash-session` is still installed, so offer it as a command to run
when PRs are the actual question.

If you are building a space by hand anyway, `workspace create`, `tab create`
and `worktree create` all return `result.root_pane.pane_id` and
`result.tab.tab_id`, and tab 1 already exists as the workspace root:

```bash
herdr tab rename "$TAB1" terminal
# harness: a split of tab 1, not a tab of its own
HP=$(herdr pane split "$TAB1_PANE" --direction right --ratio 0.6 --cwd "$CHECKOUT" \
     | jq -r .result.pane.pane_id)
herdr agent start "$AGENT_NAME" --kind claude --pane "$HP" --timeout 90000 -- "$CONTEXT"
# lazygit still gets its own tab
TJ=$(herdr tab create --workspace "$WS" --cwd "$CHECKOUT" --label lazygit --no-focus)
herdr pane run "$(printf '%s' "$TJ" | jq -r .result.root_pane.pane_id)" lazygit
```

Panes are resizable after the fact, and `--amount` is a DELTA on the ratio, not
a target -- there is no absolute setter. Growing the left pane is
`--direction right` (the divider moves right):

```bash
herdr pane resize --pane <left pane> --direction right --amount 0.1
herdr pane zoom   --current --toggle        # prefix+z: either pane full-screen
```

Use `pane run` rather than launching the tool as the pane's command: it types
into the tab's shell, so quitting lazygit leaves a usable shell instead of
closing the tab. Creation order IS tab order, so create tabs in the order you
want them.

## Labels

Label collisions are invisible in the sidebar and easy to create: the same
branch name often exists in several repos. Prefix with the repo when that can
happen — `fcc-nbo-poc` vs `feat-nbo-fcc-poc` for `feat/nbo-fcc-poc` in two
different repos.

## Cleaning up

```bash
herdr workspace close "$WS"                    # closes the space, keeps the checkout
herdr worktree remove --workspace "$WS"         # closes the space AND deletes the checkout
```

`remove` deletes the working directory. The branch and its commits survive —
removing a worktree is not deleting a branch — but **`--force` discards
uncommitted changes** in that checkout. Never pass `--force` without saying so
first. A `locked` worktree refuses removal until `git worktree unlock`.
