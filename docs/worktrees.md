# Feature worktrees

A feature is one named change. In every repo it touches, it is a git branch
of that name checked out in a git worktree of that name, the feature
worktree, beside the repo's main checkout, which is never edited. One
feature's name is the same everywhere: the branch, the worktree's folder,
and the part of the user's window's name after its prefix. Name it short,
saying why the change is made (`kitty-dashboard-key`,
`finish-feature-rule`). Each repo's part of a feature is its own worktree
and its own commit.

## Starting work in a repo

1. **Read that repo's `AGENTS.md`** before the first edit there.
2. **Make the feature worktree** (a new branch `<feature>` from the default
   branch, checked out in its own folder), without workmux's windows or
   agent (you are the agent):

   | Repo | Command | Lands at |
   |---|---|---|
   | `.dotfiles` | `cd ~/Repos/gh/josemiguelo/dotfiles/all_worktrees/master && workmux add <feature> --headless` | `~/Repos/gh/josemiguelo/dotfiles/all_worktrees/<feature>` |
   | `loadout` | `cd ~/Repos/gh/josemiguelo/loadout/all_worktrees/master && workmux add <feature> --headless` | `~/Repos/gh/josemiguelo/loadout/all_worktrees/<feature>` |
   | `loadout.wiki` | `cd ~/Repos/gh/josemiguelo/loadout.wiki/all_worktrees/master && workmux add <feature> --headless` | `~/Repos/gh/josemiguelo/loadout.wiki/all_worktrees/<feature>` |
   | `skills` | `cd ~/Repos/gh/josemiguelo/skills/all_worktrees/main && workmux add <feature> --headless` | `~/Repos/gh/josemiguelo/skills/all_worktrees/<feature>` |
   | `loadout-hq` | none: this session's own worktree is its part of the feature, on the session's branch | `~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/$LOADOUT_HQ_SESSION` |
   | a child's repo | as the child's `AGENTS.md` says | |

3. **A window for the user**: a shell in the worktree, in this session,
   running `nvim -c G` (fugitive's git status) so they can follow the
   changes; quitting nvim leaves the shell. Its name is the repo's prefix,
   a space, then the feature's name: `loadouts <feature>`,
   `loadout <feature>`, `wiki <feature>`, `skills <feature>`,
   `hq <feature>`, or the prefix a child's `AGENTS.md` gives its repo.
   Non-negotiable for every worktree you edit (including this session's
   `loadout-hq` worktree, even a one-line fix): if the window/tab isn't
   open—even if it was closed earlier—open or reopen it whenever you make a
   change. First check the name isn't taken.

   When `$LOADOUT_HQ_MUX` is `tmux`:
   ```bash
   tmux list-windows -t =<session> -F '#W'
   tmux new-window -d -t =<session>: -n "<prefix> <feature>" -c <worktree> 'nvim -c G; exec zsh'
   ```
   When it's `rex`, where a window is a tab:
   ```bash
   s=$(cat ~/.local/state/loadout-hq/$LOADOUT_HQ_SESSION.rex-session)
   rex window ls -s "$s"
   rex window new -s "$s" "<prefix> <feature>" -c <worktree> --focus=false --interactive -- zsh -c 'nvim -c G; exec zsh'
   ```
   When it's `herdr`, where a window is a tab of the session's space (it
   refuses a name that's taken, doesn't show the tab, and Herdr's own outer
   shell drops into interactive zsh when `nvim` exits):
   ```bash
   herdr-open tab --space "$LOADOUT_HQ_SESSION" --name "<prefix> <feature>" --folder <worktree> --command 'exec nvim -c G'
   ```
4. **Work there**: read and edit its files by their full paths, run its
   commands with `cd <worktree> && …`. Say which worktree and window you
   used.

## Swapping agents

Keep a private checkpoint at `~/.local/state/loadout-hq/$LOADOUT_HQ_SESSION.handoff.md`
before swapping or when nearing a quota limit. Include the objective, decisions,
worktrees, tests and next steps; no secrets. `start-dotfiles-change --handoff`
prints the path and `--handoff --clear` removes it.

Run `hq-agent <agy|claude|codex>` in this session's worktree, or
`start-dotfiles-change --swap <agent>`. Herdr's `+` menu has HQ entries.
The agent resumes its own conversation; `--fresh` starts a new one and
`--no-handoff` skips the checkpoint prompt.

## Finishing a feature

When the user asks to finish a feature, do this for every feature worktree
it has (one per repo it touched, and this session's loadout-hq worktree),
in this order:

1. **Sandbox failures (Codex and `agy`)**: before committing, merging, or
   closing the session, review this session and tell the user which commands
   failed because of the agent's sandbox (including first-attempt failures
   that only succeeded after `BypassSandbox: true` or outside the sandbox),
   with the error or missing path/rule for each; if none failed, say so
   briefly. If any failed, wait for the user's go-ahead before continuing so
   they can update permissions or sandbox mounts while the session is still
   open.
2. **The tmux server's folder**: run `tmux-server-cwd`. A server keeps the
   folder it started from for life, and once that folder is gone tmux
   ignores `-c` and opens every new pane there. If it prints a path inside a
   feature worktree of the feature or this session's loadout-hq worktree, or
   one ending in ` (deleted)`, warn the
   user and stop: merging removes the worktree. Only restarting the server
   fixes it, and that ends every session, so it's theirs to do. Compare real
   paths (`realpath`).
3. **Commit** everything in the worktree, in the repo's style and by its
   `AGENTS.md`. Anything still uncommitted: warn and stop.
4. **Merge** into the default branch (`master`, or `main` for `skills` and
   `loadout-hq`) as the repo's `AGENTS.md` says. In `.dotfiles`:
   `workmux merge --cleanup` from the worktree (the main checkout's
   uncommitted `machines/state/<machine>.json`, which loadout writes, stops
   it: `git stash` it for the merge and pop it after, never commit it
   unasked), then `loadout chezmoi diff` and `loadout config apply` from the
   main checkout. Never plain `chezmoi`: it reads a build of symlinks that
   only loadout commands refresh, so after a merge that deletes a file it
   stops on the dead link, and on a machine whose loadout is a child repo
   it reads a build nothing refreshes. In `loadout-hq`, when this session
   committed to its worktree: `cd ~/Repos/gh/josemiguelo/loadout-hq && git
   fetch origin`, the session's branch rebased onto `origin/main` if `main`
   moved since, then `main`'s worktree brought to it
   (`cd ~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/main && git pull
   --ff-only && git merge --ff-only <session>`). Use `cd <repo> && git
   <subcommand>` rather than `git -C <repo> <subcommand>` so commands match
   each agent's `git <subcommand>` allow rules. Not merged: warn
   and stop.
5. **Push** the default branch, and only it: a feature's branch (in
   `loadout-hq`, the session's) stays local unless the user asks to push it.
   One that was pushed is deleted from GitHub now that the default branch
   has it (`git push origin --delete <feature>`), or it stays there for
   good. Default branch unpushed: warn and stop.
6. **Clean up**, only once every touched worktree passed steps 2 to 5:
   remove each feature worktree and its window the way the repo's
   `AGENTS.md` says. Not this session's loadout-hq worktree: you run in it,
   so it goes in step 7. In Herdr a feature's window is a tab of the session's
   space: it ends with the space, in step 7 (to close one earlier, get its id
   from `herdr-app ls` and run `herdr-app do tab.close --id <tab-id>`).
7. **End the session**, last, with the literal session name `<session>`:
   ```bash
   start-dotfiles-change --finish <session>
   ```
   It refuses uncommitted changes or commits `origin/main` lacks (never
   takes `--force`), leaves the worktree first, removes this session's
   loadout-hq worktree, its branch and its state files, then closes only
   this session's tmux session, Rex session or Herdr space (ending this
   agent, so nothing after it runs). If it refuses, that's step 3, 4 or 5
   unfinished: warn and stop.

If any worktree fails a step, warn the user with the full list of what's
blocking (uncommitted, unpushed, unmerged) and remove nothing: they may
still need those worktrees to fix it. Say which repos already merged or
pushed in the meantime.

## Abandoning a session

A session that won't be finished still holds its loadout-hq worktree, its
branch and its state files, which nothing else removes.

**From a shell outside the session** (the user's, once its session is
closed): `start-dotfiles-change --drop <name>`. It refuses while the
session is open, and while its worktree has uncommitted changes or commits
`origin/main` lacks, which it lists; `--drop --force <name>` drops them,
only when the user says so. `start-dotfiles-change --list` shows every
session's worktree, whether it's open, its commits `origin/main` lacks and
its uncommitted changes.

**From inside the session**, when the user asks this agent to drop it:

1. **Its feature worktrees in the other repos** go the way each repo's
   `AGENTS.md` says for abandoning a feature (`.dotfiles`:
   `workmux remove <feature>`). `--drop` never touches them. Ask before
   dropping anything uncommitted or unpushed: list it first.
2. **Its loadout-hq worktree and branch**, last:
   - If the worktree is clean and `origin/main` has every commit of the
     branch, run `start-dotfiles-change --finish <session>`.
   - If it has commits `origin/main` lacks or uncommitted changes, list them
     (`cd ~/Repos/gh/josemiguelo/loadout-hq && git log --oneline
     origin/main..<session>` and `git status --short`), and only when the
     user says to drop them, tell them to close the session and run
     `start-dotfiles-change --drop --force <session>` (or confirm removing
     the worktree, branch, state files and session manually).
