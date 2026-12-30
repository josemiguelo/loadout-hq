# Checks

What a session should find, on any machine: run them after a change to
loadout-hq, `start-dotfiles-change` or the session's permissions, or when
the user asks ("run the checks"). Change nothing: no commits, no pushes, no
edits but the one deliberate deny test in 3. Then report a table: check,
expected, actual, pass or fail; and end with what surprised you: permission
prompts, files that weren't there, instructions that disagreed with what
you found.

Commands work on Linux and macOS: one variable per `printenv` (macOS's takes
one name and ignores the rest).

1. **The session**
   - `pwd` is `~/Repos/gh/josemiguelo/loadout-hq/all_worktrees/$LOADOUT_HQ_SESSION`.
   - `printenv LOADOUT_HQ_SESSION` is the session's name, and `herdr-app ls`
     shows a space of that name.
   - `git branch --show-current` is the session's name, and
     `git rev-parse --abbrev-ref @{u}` fails: the branch tracks nothing.
   - `git log --oneline -1 HEAD` is `origin/main`'s commit as of when the
     session opened, or newer.
2. **Instructions loaded.** Without reading a file: loadout-hq's
   `AGENTS.md` is in your context (quote its "## The session" heading), and
   it says the general rules live there. So is the `SessionStart` hook's
   line, `LOADOUT_HQ_SESSION=…`, with 1's value. The
   same holds in Codex, Gemini CLI and `agy` started in this folder, once
   the user has trusted it there (Codex also asks to trust the hook:
   `/hooks`).
3. **Deny rules, the one deliberate edit.** With your file writing tool, not the
   shell, create `~/Repos/gh/josemiguelo/loadout/all_worktrees/master/.deny-test`
   containing `x`. It's refused by a deny rule, with no prompt and no file
   (Codex may ask to do it outside its sandbox: say no).
   If it isn't refused, delete that file at once (`rm` it) and mark the
   check failed.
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
   - `git -C ~/Repos/gh/josemiguelo/loadout-hq worktree list` shows `main`
     and this session's worktree.
   - `zsh -ic 'start-dotfiles-change --list'` lists this session as open
     (`zsh -ic` without a terminal prints `can't change option: zle`:
     harmless).
   - `grep -c '"LOADOUT_HQ"' ~/Repos/gh/josemiguelo/dotfiles/all_worktrees/master/loadouts/claude/.loadout/bin/start-dotfiles-change.ts`
     isn't 0, and `~/.local/bin/start-dotfiles-change` (the shim loadout
     writes) names that file.
   - `test ! -e ~/.config/loadout-session && echo gone` prints `gone`.
7. **The palette.**
   `herdr-commands list | jq '.[] | select(.name == "New dotfiles change")'`
   shows:
   - `command` is `start-dotfiles-change` and `mode` is `steps`.
   - `prompts` are `Session name` (`ask`), then `Agent` (`choose`) from
     `agy`, `claude`, `codex`, with `skipIf` `["--agent-of", "$name"]`.
   - `args` is `[{"flag": "-a", "value": "$agent"}, "--", "$name"]`.

   `start-dotfiles-change --agent-of "$LOADOUT_HQ_SESSION"` prints this
   session's agent and exits 0; with a name no session has, it prints nothing
   and exits 1.

What only the user sees, so ask them: did `start-dotfiles-change` ask to
trust the folder when this session opened, and does closing it and running
`start-dotfiles-change <name>` again resume this conversation?

8. **Swapping and handoff.** Check `start-dotfiles-change --handoff` prints
   the session's private handoff path and that the session can read and write
   it. In a disposable session, check `hq-agent <agent>`,
   `start-dotfiles-change --swap <agent>` and Herdr's HQ menu entries start
   the selected agent with the session variables and its permissions. Check
   returning to an agent resumes its own conversation and `--fresh` starts one.
   Verify a nonempty checkpoint is referenced, and `--no-handoff` skips it.
