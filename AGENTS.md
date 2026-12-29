# loadout-hq

The home repo for agents working on loadout and the configs it runs. Every
session starts here, in a worktree of its own: `start-dotfiles-change
<name>` makes it and opens the session in it (see "The session"). The work
itself happens in the repos below, never in their main checkouts: a
**feature** is one named change, and in every repo it touches it is a git
branch of that name checked out in its own git worktree of that name (the
**feature worktree**), where all its edits are made. This repo holds only
what the repos share: where each repo is, which one a request belongs to,
the rules true in all of them, and how a feature crosses them.

The general rules below hold everywhere; what's true of one repo stays in
that repo. **Read a repo's `AGENTS.md` before your first edit there**, and
follow it for the rest of the session: it decides how its feature worktrees
are made, how changes in them are tested and committed, and how they're
merged. Every worktree you edit—including this session's `loadout-hq`
worktree—must have its user window/tab open (`docs/worktrees.md`, step 3);
this is non-negotiable, and if it was closed, reopen it whenever you make a
change. Work this way from the first message on; nobody will ask for it by
name.

## The session

`start-dotfiles-change` runs you in the `agent` window of a session named
after the topic it was given, and tells you which in two variables. A
`SessionStart` hook puts both in your context, one per agent, all printing
the same line: `.claude/settings.json` (Claude Code), `.codex/hooks.json`
(Codex), `.gemini/settings.json` (Gemini CLI, which it also tells to read
this file) and `.agents/hooks.json` (Antigravity, `agy`). If you don't see
the line, read them (`printenv`) before anything else:

- `$LOADOUT_HQ_SESSION`: the session's name.
- `$LOADOUT_HQ_MUX`: `tmux`, `rex` or `herdr`. In Rex and Herdr a window is a
  tab. Rex's session id is in
  `~/.local/state/loadout-hq/$LOADOUT_HQ_SESSION.rex-session` (Rex's labels
  aren't unique); a Herdr session is the space named `$LOADOUT_HQ_SESSION`.

In Herdr, your terminal and every other run in **herdr-core**, its server:
`hc` drives terminals (list, read, send, run) and `herdr-app do` the app
(spaces, tabs, splits). Global `SessionStart` hooks (`.dotfiles`'
`herdr-agent-hooks` calling `herdr-agent-context`) load the `herdr-core`
skill, `hc --skill` and `herdr-app --skill` into your context at startup when
running in Herdr; read `hc --skill` or `herdr-app --skill` only if they aren't
already in context. How the user's configs use them is in `.dotfiles`'
`docs/herdr.md`. `herdr-app --skill` gives the rules while `herdr-app commands`
lists exact command names and arguments and `herdr-app ls` prints space, tab
and pane IDs — fetch what you need together (`herdr-app` isn't on a sandboxed
shell's `PATH`, so each extra call costs a retry).

Sub-agents, background tasks and long commands run with `hc` only when
`$LOADOUT_HQ_MUX` is `herdr`; in tmux and Rex, use your own.

You run in **this session's own worktree of loadout-hq**,
`~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/$LOADOUT_HQ_SESSION`, on a
branch of the session's name, made from `origin/main` (fetched first) when
the session opened; its branch tracks nothing. It's loadout-hq's part of
whatever this session changes: a change to loadout-hq is made right here,
never in `all_worktrees/main`, and finishing merges and removes it (see
`docs/worktrees.md`).

`.claude/settings.json` already lets you read every repo below and edit
their feature worktrees, so nothing needs adding: open what a request
needs, when it needs it. It denies edits in every main checkout (each
repo's `all_worktrees/main` or `all_worktrees/master`): a change goes
through a feature worktree and is merged into them.

The other agents don't read that file, so each has the same in its own rules:
change them together. `start-dotfiles-change` gives them to the agent when the
session opens, with `~/` and `*` written out as the folders there are then.

- `agy`: `.agents/permissions.json`, both what its sandbox lets it read and
  write (keeping `main` and `master` read-only) and the commands it runs
  outside the sandbox without asking. When `agy`'s terminal sandbox is enabled,
  pass `BypassSandbox: true` on the first attempt for these allowlisted
  host-socket, network and cross-repo commands rather than failing sandboxed
  first: `hc`, `herdr-app` (except `--skill` and `commands`), `herdr-open`,
  `tmux-server-cwd`, `workmux`, `git` writes/remotes in sibling repos (`add`,
  `commit`, `stash`, `merge`, `rebase`, `worktree`, `branch -d`, `fetch`,
  `pull`, `push`), `loadout` (`--repo`, `repo compile`, `chezmoi diff`,
  `config apply`, `script`, `bun`, `machine`), `npm run install-layout`, and
  `start-dotfiles-change --finish`.
- Codex: `.codex/permissions.json`, what its sandbox lets it write, shell
  commands included, and `.codex/rules/session.rules`, the commands it runs
  outside the sandbox without asking.

## Swapping agents

Before swapping or when nearing a quota limit, write a private checkpoint at
`~/.local/state/loadout-hq/$LOADOUT_HQ_SESSION.handoff.md`: objective, decisions,
worktrees, tests and next steps. Keep secrets out. `start-dotfiles-change
--handoff` prints its path; `--handoff --clear` removes it.

From the session worktree, run `hq-agent agy`, `hq-agent claude` or
`hq-agent codex`, or `start-dotfiles-change --swap <agent>`. Herdr's `+`
menu has matching HQ entries. A returning agent resumes its own conversation;
`--fresh` starts a new one. A swap points the agent to a nonempty checkpoint;
`--no-handoff` skips it.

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
- **loadout-hq** (this repo): this session's worktree,
  `~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/$LOADOUT_HQ_SESSION`;
  `all_worktrees/main` beside it is the default branch's, which only
  finishing moves, and the bare repo is two folders up.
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
`dotfiles:`, `loadout:`, `wiki:`, `skills:`, `hq:`; the rest is the task.
`loadout:` is always the app; a new or changed loadout is `dotfiles:` or a
child's prefix. Other prefixes are a child's: its `AGENTS.md` says where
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
- **Public repos**: `.dotfiles`, `loadout`, `loadout.wiki`, `skills` and
  this one are public, and so is their history. Nothing in them names the
  employer, its clients, their tools or private repos, a work machine or
  its hostname, or anything of a private child repo beyond its name. No
  secret goes into any repo.
- **Explicit over implicit** at every design fork: no auto-detection, no
  fallbacks, no heuristics; errors over guesses. A question ("is this ok?")
  means assess first and propose, don't jump to code. One exception: which
  multiplexer a terminal is in (tmux, Rex or Herdr) is read from the
  terminal's own markers, in one place (`#mux`, `.dotfiles`' `lib/mux.ts`);
  none, or two, is an error that names `LOADOUT_MUX`, which overrides.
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
- `start-dotfiles-change`, which opens these sessions, is `.dotfiles`'
  (`loadouts/claude/`: the command, and its mechanics in `#home-session`);
  what a session knows and may do is this repo's.

## More, when the task needs it

- Feature worktrees in every repo: making one, the user's window on it,
  and finishing a feature (commit, merge, push, remove the worktrees, end
  the session): `docs/worktrees.md`.
- What a session should find on any machine, to run after a change to
  loadout-hq, `start-dotfiles-change` or the session's permissions, or
  when the user asks for the checks: `docs/checks.md`.
