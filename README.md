# loadout-hq

A home repo (Matt Pocock's
[Home Repo pattern](https://aihero.dev/the-home-repo-pattern)) for the
agents that work on loadout and the configs it runs: `.dotfiles`,
`loadout`, `loadout.wiki`, `skills`, `bench`, and a private child repo of
`.dotfiles` where a machine has one.

`bench session open <topic> --home loadout-hq` (`sdc <topic>`) opens a Herdr
space named `loadout-hq/<topic>` on this repo's main checkout, with `agy`
running in it (`--agent claude` or `--agent codex` for those). `AGENTS.md` (which Claude Code
loads through `CLAUDE.md`) points at each repo by its real path, so
nothing is linked or cloned in here and the repos keep their layout under
`~/Repos/gh/josemiguelo`.

- `AGENTS.md`: the session, the repos, where a request goes, the rules
  shared by all of them, how they depend on each other.
- `docs/worktrees.md`: feature worktrees in every repo, the user's window
  on each, finishing a feature.
- `.bench.toml`: the home's members, what a session's agent may read, edit and
  run without asking, and the session's layout.
- `.claude/settings.json`, `.agents/permissions.json` (`agy`),
  `.codex/permissions.json` and `.codex/rules/` (Codex): the permissions from
  before bench, kept while it's being tried out (`AGENTS.md`, "The session").

This repo is public. A private child repo appears here by name only; the
repos and prefixes it adds are in its own `AGENTS.md`.
