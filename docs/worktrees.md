# Feature worktrees

A feature is one named change. In every repo it touches, it is a git branch
of that name checked out in a git worktree of that name, the feature
worktree, beside the repo's main checkout, which is never edited. One
feature's name is the session's topic everywhere: the branch, the worktree's
folder, and the part of the user's window's name after its prefix. Name it short,
saying why the change is made (`kitty-dashboard-key`,
`finish-feature-rule`). Each repo's part of a feature is its own worktree
and its own commit.

## Starting work in a repo

1. **Read that repo's `AGENTS.md`** before the first edit there.
2. **Make the feature worktree** and add it to the session: a new branch
   `<topic>` from the local default branch, checked out in
   `<repo>/all_worktrees/<topic>`. bench opens no window for it (step 3) and
   never fetches: `git pull --ff-only` in the main checkout first when the
   change needs what's on GitHub.

   | Repo | Command | Lands at | Window prefix |
   |---|---|---|---|
   | `.dotfiles` | `bench session add-repo dotfiles` | `~/Repos/gh/josemiguelo/dotfiles/all_worktrees/<topic>` | `loadouts` |
   | `loadout` | `bench session add-repo loadout` | `~/Repos/gh/josemiguelo/loadout/all_worktrees/<topic>` | `loadout` |
   | `loadout.wiki` | `bench session add-repo loadout-wiki` | `~/Repos/gh/josemiguelo/loadout.wiki/all_worktrees/<topic>` | `wiki` |
   | `skills` | `bench session add-repo skills` | `~/Repos/gh/josemiguelo/skills/all_worktrees/<topic>` | `skills` |
   | `bench` | `bench session add-repo bench` | `~/Repos/gh/josemiguelo/bench/all_worktrees/<topic>` | `bench` |
   | `herdr-omarchy` | `bench session add-repo herdr-omarchy` | `~/Repos/gh/josemiguelo/herdr-omarchy/all_worktrees/<topic>` | `herdr` |
   | `loadout-hq` | `bench session add-repo --self`, only once you edit it | `~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/<topic>` | `hq` |
   | a child's repo | as the child's `AGENTS.md` says | | |

   A worktree that's there already joins the session with `--adopt`
   (`--branch <branch>` when it isn't named after the topic). `--plan` shows
   what any of these would do.

3. **A window for the user**: a shell in the worktree, in this session,
   running `nvim -c G` (fugitive's git status) so they can follow the
   changes; quitting nvim leaves the shell. Its name is the repo's prefix
   above, a space, then the topic; a child's `AGENTS.md` gives its repos'
   prefixes. Non-negotiable for every worktree you edit (including the
   session's `loadout-hq` worktree, even a one-line fix): if the window/tab
   isn't open—even if it was closed earlier—open or reopen it whenever you
   make a change.

   A window is a tab of the session's space:
   ```bash
   bench session open-tab --space "loadout-hq/<topic>" --name "<prefix> <topic>" --cwd <worktree> --ensure -- nvim -c G
   ```
   `--ensure` uses the tab when one of that name is open (without it, that's
   an error), so running it again is safe. It doesn't show the tab (`--select`
   does). Herdr's own outer shell drops into interactive zsh when `nvim`
   exits.
4. **Work there**: read and edit its files by their full paths, run its
   commands with `cd <worktree> && …`. Say which worktree and window you
   used.

## Swapping agents

Before swapping or when nearing a quota limit, write a private checkpoint at
the path `bench session handoff --path` prints: objective, decisions,
worktrees, tests and next steps. Keep secrets out. `bench session handoff`
says whether there is one, `bench session handoff --clear` removes it.

Quit the agent, then run `bench agent swap <agy|claude|codex>` in a shell of
the session's space, or pick an HQ entry of Herdr's `+` menu. A returning
agent resumes its own conversation; `--fresh` starts a new one. A swap points
the agent to a nonempty checkpoint; `--no-handoff` skips it.

## Finishing a feature

When the user asks to finish a feature, do this for every worktree `bench
session inspect` lists, in this order. `bench session finish` never pushes,
and it closes the space, which ends you: so merge and push first, repo by
repo, and run it last, when all it has left is to clean up.

1. **Sandbox failures (Codex and `agy`)**: before committing, merging, or
   closing the session, review this session and tell the user which commands
   failed because of the agent's sandbox (including first-attempt failures
   that only succeeded after `BypassSandbox: true` or outside the sandbox),
   with the error or missing path/rule for each; if none failed, say so
   briefly. If any failed, wait for the user's go-ahead before continuing so
   they can update permissions or sandbox mounts while the session is still
   open.
2. **Commit** everything in the worktree, in the repo's style and by its
   `AGENTS.md`. Anything still uncommitted: warn and stop.
3. **Merge** into the default branch (`master`, or `main` for `skills`,
   `bench`, `herdr-omarchy` and `loadout-hq`), as the repo's `AGENTS.md` says where it does:
   ```bash
   cd <main checkout> && git pull --ff-only
   bench wt merge <topic> --repo <member>
   ```
   (`--repo loadout-hq` for this repo, last.) It rebases the branch if the
   default one moved, fast-forwards the default branch in its checkout, and
   keeps the worktree. Use `cd <repo> && git <subcommand>` rather than `git
   -C <repo> <subcommand>` so commands match each agent's `git <subcommand>`
   allow rules. In `.dotfiles`, the main checkout's uncommitted
   `machines/state/<machine>.json`, which loadout writes, stops a merge that
   touches it: `git stash` it for the merge and pop it after, never commit it
   unasked. Then `loadout chezmoi diff` and `loadout config apply` from the
   main checkout, never plain `chezmoi`: it reads a build of symlinks that
   only loadout commands refresh, so after a merge that deletes a file it
   stops on the dead link, and on a machine whose loadout is a child repo
   it reads a build nothing refreshes. In `herdr-omarchy`, `npm run
   install-layout` from the main checkout. Not merged: warn and stop.
4. **Push** the default branch, and only it, from its main checkout: a
   feature's branch stays local unless the user asks to push it. One that was
   pushed is deleted from GitHub now that the default branch has it (`git
   push origin --delete <topic>`), or it stays there for good. Default
   branch unpushed: warn and stop.
5. **Clean up and end the session**, last, only once every touched worktree
   passed steps 2 to 4:
   ```bash
   bench session finish --plan
   bench session finish
   ```
   The plan has to say `none, already up to date` for each repo's commits: if
   it would merge something, that's step 3 or 4 unfinished: warn and stop.
   `finish` removes the worktrees (after their `pre_remove` hooks), deletes
   their branches and the handoff, forgets the session and closes its space,
   its windows included (ending this agent, so nothing after it runs). It
   refuses uncommitted changes. If it stops halfway, fix the cause and run it
   again. `--no-mux` leaves the space open, `--keep-worktrees` and
   `--keep-branches` keep those.

If any worktree fails a step, warn the user with the full list of what's
blocking (uncommitted, unpushed, unmerged) and remove nothing: they may
still need those worktrees to fix it. Say which repos already merged or
pushed in the meantime.

## Abandoning a session

A session that won't be finished stays saved, with its worktrees and
branches, until it's dropped. When the user asks to drop it:

1. List what would be lost: each worktree's uncommitted changes and the
   commits its default branch lacks (`cd <worktree> && git status --short &&
   git log --oneline <default branch>..HEAD`). Ask before dropping any.
2. `bench session drop --plan`, then `bench session drop`: it removes the
   worktrees, adopted ones too, forgets the session with its handoff and
   closes its space (ending this agent). The branches stay:
   `--delete-branches` deletes the merged ones, and with `--force-branches`
   the unmerged ones too. It refuses uncommitted changes; `--force` loses
   them. Both force flags only when the user says so.

   In `.dotfiles`, its `pre_remove` hook (`dotfiles-worktree-check`) stops the
   drop while files only the worktree manages exist in `$HOME`: its
   `docs/worktrees.md` says what to do.

From a shell outside the session, name it: `bench session drop
loadout-hq/<topic>`. `bench session close --in loadout-hq/<topic>` only closes
the space and keeps the session.

## Repairing a session

After a space, worktree or branch changed without bench, `bench session
repair --plan`, then `bench session repair`: it corrects what bench saved
(forgets what's gone, takes the new branch or space name) and changes no repo
and no space.
