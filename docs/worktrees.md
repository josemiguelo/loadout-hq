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
   `hq <feature>`, or the prefix a child's `AGENTS.md` gives its repo. First
   check the name isn't taken.

   When `$LOADOUT_HQ_MUX` is `tmux`:
   ```bash
   tmux list-windows -t "=$LOADOUT_HQ_SESSION" -F '#W'
   w=$(tmux new-window -d -P -F '#{window_id}' -t "=$LOADOUT_HQ_SESSION:" -n "<prefix> <feature>" -c <worktree>)
   tmux send-keys -t "$w" 'nvim -c G' Enter
   ```
   When it's `rex`, where a window is a tab:
   ```bash
   s=$(cat ~/.local/state/loadout-hq/$LOADOUT_HQ_SESSION.rex-session)
   rex window ls -s "$s"
   rex window new -s "$s" "<prefix> <feature>" -c <worktree> --focus=false --interactive -- zsh -c 'nvim -c G; exec zsh'
   ```
   When it's `herdr`, where a window is a tab of the session's space (it
   refuses a name that's taken, and doesn't show the tab):
   ```bash
   herdr-open tab --space "$LOADOUT_HQ_SESSION" --name "<prefix> <feature>" --folder <worktree> --command 'nvim -c G; exec zsh'
   ```
4. **Work there**: read and edit its files by their full paths, run its
   commands with `cd <worktree> && …`. Say which worktree and window you
   used.

## Finishing a feature

When the user asks to finish a feature, do this for every feature worktree
it has (one per repo it touched, and this session's loadout-hq worktree),
in this order:

1. **The tmux server's folder**: run `tmux-server-cwd`. A server keeps the
   folder it started from for life, and once that folder is gone tmux
   ignores `-c` and opens every new pane there. If it prints a path inside a
   feature worktree of the feature or this session's loadout-hq worktree, or
   one ending in ` (deleted)`, warn the
   user and stop: merging removes the worktree. Only restarting the server
   fixes it, and that ends every session, so it's theirs to do. Compare real
   paths (`realpath`).
2. **Commit** everything in the worktree, in the repo's style and by its
   `AGENTS.md`. Anything still uncommitted: warn and stop.
3. **Merge** into the default branch (`master`, or `main` for `skills` and
   `loadout-hq`) as the repo's `AGENTS.md` says. In `.dotfiles`:
   `workmux merge --cleanup` from the worktree (the main checkout's
   uncommitted `machines/state/<machine>.json`, which loadout writes, stops
   it: `git stash` it for the merge and pop it after, never commit it
   unasked), then `loadout chezmoi diff` and `loadout config apply` from the
   main checkout. Never plain `chezmoi`: it reads a build of symlinks that
   only loadout commands refresh, so after a merge that deletes a file it
   stops on the dead link, and on a machine whose loadout is a child repo
   it reads a build nothing refreshes. In `loadout-hq`, when this session
   committed to its worktree: `git -C ~/Repos/gh/josemiguelo/loadout-hq fetch
   origin`, the session's branch rebased onto `origin/main` if `main` moved
   since, then `main`'s worktree brought to it
   (`git -C ~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/main pull
   --ff-only` and `merge --ff-only $LOADOUT_HQ_SESSION`). Not merged: warn
   and stop.
4. **Push** the default branch, and only it: a feature's branch (in
   `loadout-hq`, the session's) stays local unless the user asks to push it.
   One that was pushed is deleted from GitHub now that the default branch
   has it (`git push origin --delete <feature>`), or it stays there for
   good. Default branch unpushed: warn and stop.
5. **Clean up**, only once every touched worktree passed steps 1 to 4:
   remove each feature worktree and its window the way the repo's
   `AGENTS.md` says. Not this session's loadout-hq worktree: you run in it,
   so it goes in step 6. In Herdr a feature's window is a tab of the session's
   space: it ends with the space, in step 6.
6. **End the session**, last, in one command: it leaves the worktree
   (`cd ~`, so removing it doesn't delete the shell's cwd and break what
   runs after — Bun in `herdr-open` fails on a deleted cwd), removes this
   session's loadout-hq worktree, its branch (only when `origin/main` has
   every commit of it) and its state files, then ends the session and this
   agent, so nothing after it runs. In tmux:
   ```bash
   cd ~ && b=~/Repos/gh/josemiguelo/loadout-hq s=$LOADOUT_HQ_SESSION && git -C $b merge-base --is-ancestor $s origin/main && git -C $b worktree remove $b/all_worktrees/$s && git -C $b branch -D $s && rm -f ~/.local/state/loadout-hq/$s.* && tmux kill-session -t "=$s"
   ```
   In Rex, whose id is read before its file goes:
   ```bash
   cd ~ && b=~/Repos/gh/josemiguelo/loadout-hq s=$LOADOUT_HQ_SESSION && r=$(cat ~/.local/state/loadout-hq/$s.rex-session) && git -C $b merge-base --is-ancestor $s origin/main && git -C $b worktree remove $b/all_worktrees/$s && git -C $b branch -D $s && rm -f ~/.local/state/loadout-hq/$s.* && rex kill "$r"
   ```
   In Herdr, closing the session's space ends the agent and its tabs:
   ```bash
   cd ~ && b=~/Repos/gh/josemiguelo/loadout-hq s=$LOADOUT_HQ_SESSION && git -C $b merge-base --is-ancestor $s origin/main && git -C $b worktree remove $b/all_worktrees/$s && git -C $b branch -D $s && rm -f ~/.local/state/loadout-hq/$s.* && herdr-open close --label "$s"
   ```
   If `merge-base` says no, the branch has commits `origin/main` lacks:
   that's step 3 or 4 unfinished, so warn and stop.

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
2. **Its loadout-hq worktree and branch**, last, with finishing's step 6
   command, which also ends the session. Its `merge-base` check stops it
   when the branch has commits `origin/main` lacks: list them
   (`git -C ~/Repos/gh/josemiguelo/loadout-hq log --oneline
   origin/main..$LOADOUT_HQ_SESSION`), and only when the user says to drop
   them, run the same command without the `git -C $b merge-base
   --is-ancestor $s origin/main &&` part. A worktree with uncommitted
   changes needs `worktree remove --force`, also only when the user says so.
