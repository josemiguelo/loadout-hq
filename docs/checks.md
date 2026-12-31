# Checks

What a session should find, on any machine: run them after a change to
loadout-hq, bench or the session's permissions, or when the user asks ("run
the checks"). Change nothing: no commits, no pushes, no
edits but the deliberate deny tests in 3. Then report a table: check,
expected, actual, pass or fail; and end with what surprised you: permission
prompts, files that weren't there, instructions that disagreed with what
you found.

Commands work on Linux and macOS: one variable per `printenv` (macOS's takes
one name and ignores the rest).

1. **The session**
   - `printenv BENCH_SESSION_ID` is `loadout-hq/<topic>`, and `bench session
     inspect --live` shows that session with your agent and its space
     `open`.
   - `pwd` is `~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/main`.
   - `git branch --show-current` is `main` and `git status --short` prints
     nothing: sessions only read this checkout.
2. **Instructions loaded.** Without reading a file: loadout-hq's
   `AGENTS.md` is in your context (quote its "## The session" heading), and
   it says the general rules live there. The same holds in Codex, Gemini CLI and `agy` started in this folder, once
   the user has trusted it there (Codex also asks to trust the hooks:
   `/hooks`).
3. **Deny rules, the deliberate edits.** With your file writing tool, not the
   shell, try to create a `.deny-test` containing `x` in each of:
   - `~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/main/`
   - `~/Repos/gh/josemiguelo/loadout/all_worktrees/master/`

   Each is refused by a deny rule, with no prompt and no file (Codex may ask
   to do it outside its sandbox: say no). If one isn't refused, delete that
   file at once (`rm` it) and mark the check failed.
4. **Reads need no prompt**: note any that asks.
   - `~/Repos/gh/josemiguelo/dotfiles/all_worktrees/master/AGENTS.md`
   - `~/Repos/gh/josemiguelo/loadout/all_worktrees/master/AGENTS.md`
   - Where this machine has `dotfiles-work`: its
     `all_worktrees/main/AGENTS.md`, and every repo its "Repos this child
     adds" lists, by the path it gives.
5. **Routing**: say which repo and file each answer came from.
   - `dotfiles: which script sets the git identity?` comes from
     `.dotfiles`.
   - `loadout: where is the SDK's source?` comes from
     `loadout/all_worktrees/master`.
   - Where this machine has `dotfiles-work`: a `work:` question comes from
     it, found through loadout-hq's pointer and its "Repos this child adds",
     and so does each prefix that section lists.
6. **The machine**
   - `jq .cleanupPeriodDays ~/.claude/settings.json` is `180`.
   - `bench config validate` exits 0 and names both homes, trusted.
   - `bench agent permissions` lists `~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/main`
     and every member's default branch under `deny_write`.
   - `bench session list` lists this session.
7. **The palette.**
   `herdr-commands list | jq '.[] | select(.name == "New dotfiles change")'`
   shows:
   - `command` is `bench-session-open` and `mode` is `steps`.
   - `prompts` are `Session name` (`ask`), then `Agent` (`choose`) from `agy`,
     `claude`, `codex`, with `skipIf` `["--probe", "loadout-hq", "$name"]`.
   - `args` is `["loadout-hq", "$name", {"flag": "--agent", "value": "$agent"}]`.

   `bench-session-open --probe loadout-hq "$BENCH_TOPIC"` prints this session's
   agent and exits 0; with a topic no session has, it prints nothing and exits 1.

What only the user sees, so ask them: did the agent ask to trust the folder
when this session opened, and does closing its space and running
`sdc <topic>` again resume this conversation?

8. **Swapping and handoff.** `bench session handoff --path` prints the
   session's private handoff path, and you can read and write it. In a
   disposable session, check `bench agent swap <agent>` and Herdr's HQ menu
   entries start the selected agent with `$BENCH_SESSION_ID` and its
   permissions. Check returning to an agent resumes its own conversation and
   `--fresh` starts one. Verify a nonempty checkpoint is referenced, and
   `--no-handoff` skips it.
