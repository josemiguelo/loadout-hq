# loadout-hq

The home repo for agents working on loadout and the configs it runs. Every
session starts here, in this repo's main checkout, which it only reads:
`bench session open <topic> --home loadout-hq` opens it (see "The session").
The work itself happens in the repos below, never in their main checkouts: a
**feature** is one named change, and in every repo it touches it is a git
branch of that name checked out in its own git worktree of that name (the
**feature worktree**), where all its edits are made. This repo holds only
what the repos share: where each repo is, which one a request belongs to,
the rules true in all of them, and how a feature crosses them.

The general rules below hold everywhere; what's true of one repo stays in
that repo. **Read a repo's `AGENTS.md` before your first edit there**, and
follow it for the rest of the session: it decides how its feature worktrees
are made, how changes in them are tested and committed, and how they're
merged. Every worktree you edit—including the session's `loadout-hq`
worktree, when it has one—must have its user window/tab open
(`docs/worktrees.md`, step 3); this is non-negotiable, and if it was closed, reopen it whenever you make a
change. Work this way from the first message on; nobody will ask for it by
name.

## The session

A session is one topic in this home, `loadout-hq/<topic>`, and
[bench](https://github.com/josemiguelo/bench) keeps track of it: its Herdr
space (of the same name, its windows are tabs), its agent's conversation and
its worktrees. It opens with `bench session open <topic> --home loadout-hq`,
`sdc <topic>` in the shell, or "New dotfiles change" in Herdr's palette;
opening it again shows its space, or makes it anew with its agent back in its
conversation.

`bench session inspect` says which session you're in, its agent and its
worktrees; `bench session list` lists them all. An agent bench launched has
`$BENCH_SESSION_ID` (`loadout-hq/<topic>`), `$BENCH_HOME`, `$BENCH_TOPIC` and
`$BENCH_RUN_ID`. Without them bench goes by the Herdr space your terminal is
in; it never guesses from the folder or branch.

You start in **the home's main checkout**,
`~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/main`, which every session reads and none edits: never write or commit there. Each
repo you change, this one too, gets a feature worktree of the topic's name,
which the session keeps track of (`docs/worktrees.md`):

- a repo below: `bench session add-repo <member>`
- this repo: `bench session add-repo --self`, before the first edit of its
  docs or permissions
- a worktree that exists already: the same with `--adopt`

Your terminal and every other run in **herdr-core**, Herdr's server:
`hc` drives terminals (list, read, send, run) and `herdr-app do` the app
(spaces, tabs, splits). Global `SessionStart` hooks (`.dotfiles`'
`herdr-agent-hooks` calling `herdr-agent-context`) load the `herdr-core`
skill, `hc --skill` and `herdr-app --skill` into your context at startup;
read `hc --skill` or `herdr-app --skill` only if they aren't already in
context. How the user's configs use them is in `.dotfiles`'
`docs/herdr.md`. `herdr-app --skill` gives the rules while `herdr-app commands`
lists exact command names and arguments and `herdr-app ls` prints space, tab
and pane IDs — fetch what you need together (`herdr-app` isn't on a sandboxed
shell's `PATH`, so each extra call costs a retry).

Sub-agents, background tasks and long commands always run with `hc`.

**Permissions** come from bench each time it launches an agent: no writes in
this home's main checkout or in a member's protected branches, writes in the
topic's worktrees, plus `[home.permissions]` in `.bench.toml`. `bench agent
permissions` shows what the session's agent gets. An agent keeps the rules it
started with: after a change, open or swap again.

- **Claude Code and `agy`** get the paths and the commands. When `agy`'s
  terminal sandbox is enabled, pass `BypassSandbox: true` on the first attempt
  for the allowed commands that need a host socket, the network or another
  repo, rather than failing sandboxed first: `bench`, `hc`, `herdr-app`
  (except `--skill` and `commands`), `git` writes/remotes in sibling repos
  (`add`, `commit`, `stash`, `merge`, `rebase`, `worktree`, `branch -d`,
  `fetch`, `pull`, `push`), `loadout` (`--repo`,
  `repo compile`, `chezmoi diff`, `config apply`, `script`, `bun`,
  `machine`), `npm run install-layout`.
- **Codex** gets the paths, for its sandbox, shell commands included. bench
  can't give it commands: the ones it runs outside the sandbox without asking
  are in `.codex/rules/session.rules`.

A new rule goes in `.bench.toml`, and a command also in
`.codex/rules/session.rules`. `.claude/settings.json` applies to Claude Code on
top of bench's rules, and alone when bench didn't launch it: it keeps the
default branches' checkouts read-only either way.

## Swapping agents

Before swapping or when nearing a quota limit, write a private checkpoint at
the path `bench session handoff --path` prints: objective, decisions,
worktrees, tests and next steps. Keep secrets out. `bench session handoff`
says whether there is one, `bench session handoff --clear` removes it.

Quit the agent, then run `bench agent swap <agy|claude|codex>` in a shell of
the session's space, or pick an HQ entry of Herdr's `+` menu. A returning
agent resumes its own conversation; `--fresh` starts a new one. A swap points
the agent to a nonempty checkpoint; `--no-handoff` skips it.

## The repos

One entry per repo: what it is, where it lives, where to clone it from if
it's missing.

- **.dotfiles** (the public config repo: a folder per tool in `loadouts/`,
  the TypeScript manifests, `machines/`, the committed `loadout.lock.json`):
  `~/Repos/gh/josemiguelo/dotfiles/all_worktrees/master`, the default
  branch's worktree, which this machine applies (`LOADOUT_REPO`, chezmoi's
  `sourceDir`); feature worktrees go beside it, and the bare repo is two
  folders up. Its folder drops the leading dot: `.dotfiles` everywhere in
  this home means this repo. Clone it with `bootstrap.sh`'s layout if
  missing (bare, from `https://github.com/josemiguelo/.dotfiles.git`). A
  machine still on the old plain clone in `~/.local/share/chezmoi` moves
  with its `loadouts/chezmoi/.loadout/move-checkout.ts` (its
  `docs/worktrees.md`).
- **loadout** (the CLI: TypeScript compiled by bun, the engine, the home
  screen, their tests and releases):
  `~/Repos/gh/josemiguelo/loadout/all_worktrees/master`, the default
  branch's worktree; feature worktrees go beside it, and the bare repo is
  two folders up. Clone from `git@github.com:josemiguelo/loadout.git` if
  missing.
- **loadout.wiki** (loadout's user docs):
  `~/Repos/gh/josemiguelo/loadout.wiki/all_worktrees/master`, the default
  branch's worktree; feature worktrees go beside it, and the bare repo is
  two folders up. Clone from `git@github.com:josemiguelo/loadout.wiki.git`
  if missing. It has no `AGENTS.md`: loadout's sets its voice (friendly,
  direct, concise, an example wherever one fits).
- **skills** (general-purpose agent skills, linked into
  `~/.claude/skills/<name>` on every machine by `.dotfiles`' `skills-repo`
  script): `~/Repos/gh/josemiguelo/skills/all_worktrees/main`, the default
  branch's worktree; feature worktrees go beside it, and the bare repo is
  two folders up. Clone from `https://github.com/josemiguelo/skills.git` if
  missing.
- **bench** (the CLI for worktrees, Herdr spaces and these sessions:
  TypeScript compiled by bun, its docs in `docs/`):
  `~/Repos/gh/josemiguelo/bench/all_worktrees/main`, the default branch's
  worktree; feature worktrees go beside it, and the bare repo is two folders
  up. `.dotfiles`' `bench-install` script clones and builds it.
- **herdr-omarchy** (Herdr's `omarchy` layout, its mods, themes and keys; a
  personal version of `shafiqimtiaz/herdr-omarchy`, the remote `upstream`,
  which is never pushed to):
  `~/Repos/gh/josemiguelo/herdr-omarchy/all_worktrees/main`, the default
  branch's worktree; feature worktrees go beside it, and the bare repo is two
  folders up. `.dotfiles`' `herdr-omarchy-layout` script clones and installs
  it.
- **loadout-hq** (this repo):
  `~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/main`, the default
  branch's worktree, which every session reads and only finishing moves;
  a session's own (`bench session add-repo --self`) goes beside it, and the
  bare repo is two folders up.
- **dotfiles-work** (a private child repo of `.dotfiles`):
  `~/Repos/gh/josemiguelo/dotfiles-work/all_worktrees/main`, the default
  branch's worktree; feature worktrees go beside it, and the bare repo is
  two folders up. Not every machine has it: if it's missing, ask before
  cloning. **Its `AGENTS.md` lists the repos and
  prefixes it adds** (`work:` and others): read it when a request names one,
  or when nothing here covers it. Everything about it beyond its name lives
  there, never in this repo, which is public.

Read-only, on Omarchy machines:

- **Omarchy upstream** (Omarchy's source: release diffs, migrations, shell
  QML): `~/Repos/gh/omacom/omarchy`, plain https clone of
  `https://github.com/basecamp/omarchy.git`, default branch `quattro`,
  releases tagged `vX.Y.Z`. Read it after `git fetch --tags origin`, with
  `git show <tag>:<path>`, never by checking tags out. Never make a
  temporary clone; if it's missing, clone it there.

Every other repo under `~/Repos/gh/josemiguelo` is outside this home: leave
it alone unless the user names it or a child's `AGENTS.md` lists it.

## Where a request goes

| The request is about… | Repo |
|---|---|
| a new or changed loadout any machine could use: a program, a script, a dotfile, a machine, a profile, `data` | `.dotfiles` |
| what only a child repo's machine has | that child (`dotfiles-work`) |
| the loadout app itself: engine, CLI, home screen, its tests or release | `loadout` |
| loadout's user docs | `loadout.wiki` |
| a general-purpose agent skill | `skills` |
| the bench app itself: worktrees, spaces, sessions, launching agents | `bench` |
| Herdr's look and mods: the `omarchy` layout, bar, switcher, themes, the keys they ship | `herdr-omarchy` |
| how these agents work: this file, its docs, the session's permissions | `loadout-hq` |

**A loadout change on a machine whose loadout is a child repo** goes to
`.dotfiles`, the child, or both:

- **`.dotfiles`**: what any machine could use and names nothing private: a
  program or script declared generically, a profile, a `data` key, a hook a
  child's file plugs into.
- **The child**: that machine's own. Adding a program to it is an edit of
  the child's machine file, even when the program is `.dotfiles`'.
- **Both**: a new hook and the file that uses it, a new `data` key and the
  machine that sets it. Two feature worktrees and two commits, `.dotfiles`
  first: the child compiles against `.dotfiles`' main checkout, so its part
  compiles after `.dotfiles`' part has merged.

A message starting with a repo and a colon goes there, no guessing:
`dotfiles:`, `loadout:`, `wiki:`, `skills:`, `bench:`, `herdr:`, `hq:`; the rest is the task.
`loadout:` is always the app; a new or changed loadout is `dotfiles:` or a
child's prefix. `herdr:` is always `herdr-omarchy`; Herdr's settings, scripts
and palette are `dotfiles:` (`loadouts/herdr/`). Other prefixes are a child's: its `AGENTS.md` says where
they go.

Unsure which repo, or a request that spans two: say which repos you'd touch
and ask first.

## General rules

These hold in every repo above. The repos' own `AGENTS.md` don't repeat
them: they add only what's true of that repo.

- **Git**: run `git commit` or `git push` only when the user explicitly asks
  in that turn, never from "go" or a finished task. Commits follow the
  existing style: short, lowercase, imperative, why over what. A push
  pushes the current branch.
- **Public repos**: `.dotfiles`, `loadout`, `loadout.wiki`, `skills`, `bench`,
  `herdr-omarchy` and this one are public, and so is their history. Nothing in them names the
  employer, its clients, their tools or private repos, a work machine or
  its hostname, or anything of a private child repo beyond its name. No
  secret goes into any repo.
- **Explicit over implicit** at every design fork: no auto-detection, no
  fallbacks, no heuristics; errors over guesses. A question ("is this ok?")
  means assess first and propose, don't jump to code.
- **Linux AND macOS**: everything works on both (the user runs both), the
  TypeScript and the shell. macOS ships BSD tools: no `\|` in a BRE
  (`sed -nE` with `|`); `cat -A`, bare `sed -i`, `timeout` and GNU
  `readlink -f` are absent or differ; `script` takes its arguments the
  other way round. BSD failures tend to be silent. Test on this machine and
  reason about the other platform before claiming done.
- **Writing style** everywhere (comments, docs, READMEs, the wiki, agent
  files): succinct, direct, present tense, no important detail dropped.

## How the repos depend on each other

- A change to the loadout app often needs a `min_tool_version` bump in
  `.dotfiles` and a wiki update: one feature, a feature worktree and a
  commit in each of the three repos.
- The wiki's examples link into `.dotfiles` `master`: a rename there can
  break it.
- A child repo's compile reads `.dotfiles`' main checkout, whose lock must
  be current: a feature that spans both is merged in `.dotfiles` first.
  Once a `.dotfiles` manifest change is merged, the child's lock is stale
  and its pre-commit hook refuses the next commit: recompile the child
  (`loadout --repo <worktree> repo compile`) and commit its lock with that
  change. The hook also type-checks, so a new worktree of the child needs
  `bun install` first.
- `skills` reaches agents only through `.dotfiles`' `skills-repo` script.
- `bench`, which opens these sessions, is a repo of its own; its config, the
  palette's launchers and the `+` menu's entries are `.dotfiles`'
  (`loadouts/bench/`, `loadouts/herdr/`). What a session knows and may do is
  this repo's: `.bench.toml` (members, permissions, layout) and these docs.
- `herdr-omarchy` reaches Herdr by copy: `npm run install-layout` from the
  checkout that has the change. `.dotfiles` (`loadouts/herdr/`) clones it, sets
  Herdr's settings and adds this machine's keys on top.

## More, when the task needs it

- Feature worktrees in every repo: making one, the user's window on it,
  and finishing a feature (commit, merge, push, remove the worktrees, end
  the session): `docs/worktrees.md`.
- What a session should find on any machine, to run after a change to
  loadout-hq, bench or the session's permissions, or
  when the user asks for the checks: `docs/checks.md`.
