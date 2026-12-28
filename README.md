# loadout-hq

A home repo (Matt Pocock's
[Home Repo pattern](https://aihero.dev/the-home-repo-pattern)) for the
agents that work on loadout and the configs it runs: `.dotfiles`,
`loadout`, `loadout.wiki`, `skills`, and a private child repo of
`.dotfiles` where a machine has one.

`start-dotfiles-change <name>` (from `.dotfiles`) makes a worktree of this
repo for the session, `all_worktrees/<name>` on a branch `<name>` from
`origin/main`, and opens a tmux or Rex session named `<name>` with `agy`
running in it (`-a claude` or `-a codex` for those). `AGENTS.md` (which Claude Code
loads through `CLAUDE.md`) points at each repo by its real path, so
nothing is linked or cloned in here and the repos keep their layout under
`~/Repos/gh/josemiguelo`.

- `AGENTS.md`: the session, the repos, where a request goes, the rules
  shared by all of them, how they depend on each other.
- `docs/worktrees.md`: feature worktrees in every repo, the user's window
  on each, finishing a feature.
- `.claude/settings.json`, `.agents/permissions.json` (`agy`),
  `.codex/permissions.json` and `.codex/rules/` (Codex): what a session may
  read and edit without asking, by folder patterns that name no private repo.

This repo is public. A private child repo appears here by name only; the
repos and prefixes it adds are in its own `AGENTS.md`.
