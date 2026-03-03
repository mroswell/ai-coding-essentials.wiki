1. /init creates CLAUDE.md — the project map
1. \# saves preferences — they land in auto-memory, viewable with /memory
1. Edit ~/.claude/CLAUDE.md manually for global preferences (it won't be created automatically)

1. Screenshot paste shortcut is Ctrl-V (not Cmd-V)
1. Interrupt Claude by pressing Escape key
1. Press Escape key twice to go back in conversation history.
1. /compact to summarize conversation history
1. /clear



**If Claude Code text is garbling or blanking out in the VS Code terminal:**

1. Open VS Code Settings (`Cmd+,`)
2. Search for `terminal.integrated.gpuAcceleration`
3. Change the value to `off`
4. In the terminal, type `exit` and press Enter to close Claude Code and the current terminal session
5. Open a new terminal tab with `` Ctrl++Shift+` `` or from the menu: **Terminal → New Terminal**
6. In the new terminal, type `claude` to restart Claude Code