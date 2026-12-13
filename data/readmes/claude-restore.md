# claude-restore

Your computer crashed (or restarted for an update) and took a row of Claude Code tabs with it. `claude-restore` brings them back.

It finds the sessions you were using before the restart, skips any you've already reopened, and opens the ones you pick in new terminal tabs, each in the right folder and resumed where you left off.

```
  claude-restore · sessions open before restart at Sun 09:55
  3 of 4 selected

 ❯ ● Fix checkout race condition                                          14h ago
     ~/code/shop-api  ⎇ fix/checkout  12.4MB
     "ok run the tests again and then push"

   ● Landing page redesign                                                14h ago
     ~/code/marketing-site  ⎇ main  3.1MB
     "make the hero section less tall on mobile"

   ○ Quick question about regex                                           18h ago
     ~  220KB
     "why does this match the empty string"

   ● Migrate auth to new provider                                         15h ago
     ~/code/shop-api/.claude/worktrees/auth  ⎇ auth-migration  41.0MB
     "keep going with the session table"

  ↑↓ move   space select   a all/none   enter open   q quit
```

## Install

Needs Python 3.8+ (already on macOS and most Linux systems) and no other dependencies.

```sh
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/faarisaahmed/claude-restore/main/claude-restore -o ~/.local/bin/claude-restore
chmod +x ~/.local/bin/claude-restore
```

If `~/.local/bin` isn't on your `PATH`, add `export PATH="$HOME/.local/bin:$PATH"` to your `~/.zshrc` or `~/.bashrc`.

## Use

```sh
claude-restore              # pick from sessions open before the last restart
claude-restore --hours 48   # look further back (default 24)
claude-restore --recent     # ignore the restart: sessions closed in the last N hours
claude-restore --all        # reopen everything without asking
claude-restore --print      # just print the resume commands
```

Each row shows the session title, its folder and git branch, and the last thing you typed, so you can tell similar sessions apart.

## Where sessions open

| You're running it in | Sessions open as |
| --- | --- |
| iTerm2 | new tabs |
| Terminal.app | new windows |
| tmux (any terminal) | new tmux windows |
| anything else | it prints the commands to run |

On macOS, the first time it opens tabs you'll be asked to let your terminal control itself. Click **Allow**.

## How it works

Claude Code saves every conversation to `~/.claude/projects/<folder>/<session-id>.jsonl` as it goes, so nothing is lost in a crash. The hard part is finding them again: `claude --resume` only lists sessions from the folder you're in, and a session that ended up in a worktree or a different copy of a repo is easy to lose.

`claude-restore`:

1. Lists transcripts last written in the window before your last boot.
2. Skips sessions that are running right now (from `~/.claude/sessions/`).
3. Works out the folder each one has to be resumed from, including git worktrees.
4. Runs `cd <folder> && claude --resume <id>` in a new tab for each one you pick.

It only reads Claude Code's files and never changes them. Anything that was running inside a session, like a dev server or a build, stopped with the crash, so ask Claude to start it again.

## License

MIT
