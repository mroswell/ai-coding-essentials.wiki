1. /init creates CLAUDE.md — the project map
1. \# saves preferences — they land in auto-memory, viewable with /memory
1. Edit ~/.claude/CLAUDE.md manually for global preferences (it won't be created automatically)

1. Screenshot paste shortcut is Ctrl-V (not Cmd-V)
1. Interrupt Claude by pressing Escape key
1. Press Escape key twice to go back in conversation history.
1. /compact to summarize conversation history
1. /clear
1. **Name change:** What was called the "Claude Code SDK" was renamed to the Claude Agent SDK in late 2025. The old package (claude-code-sdk) is now deprecated. The current packages are @anthropic-ai/claude-agent-sdk (TypeScript) and claude-agent-sdk (Python).



**If Claude Code text is garbling or blanking out in the VS Code terminal:**

1. Open VS Code Settings (`Cmd+,`)
2. Search for `terminal.integrated.gpuAcceleration`
3. Change the value to `off`
4. In the terminal, type `exit` and press Enter to close Claude Code and the current terminal session
5. Open a new terminal tab with `` Ctrl+Shift+` `` or from the menu: **Terminal → New Terminal**
6. In the new terminal, type `claude` to restart Claude Code

## Key Built-in Slash Commands

| Command | Description |
|--------|-------------|
| `/help` | Displays a list of all available commands and their functions |
| `/login` / `/logout` | Initiates or ends the Anthropic account session |
| `/clear` | Erases the current conversation history to start fresh |
| `/compact` | Condenses conversation history, useful for long sessions and managing context windows |
| `/model` | Allows selecting or switching the AI model being used |
| `/init` | Generates a CLAUDE.md guide for project setup |
| `/add-dir` | Enables adding working directories to the current session (temporary or persistent) |
| `/install-github-app` | Sets up Claude GitHub Actions |
| `/cost` | Displays usage statistics for the subscription |

```
claude mcp add playwright npx @playwright/mcp@latest
claude mcp list
```
