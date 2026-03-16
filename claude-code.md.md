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


## Common Built-in Slash Commands


```markdown
| Command | Category | What It Does |
|---|---|---|
| `/compact [instructions]` | Context & Session | Compresses conversation history (~70% token reduction); add optional focus like `/compact focus on API modifications` |
| `/clear` | Context & Session | Wipes entire conversation history; use when switching tasks. CLAUDE.md stays intact |
| `/resume` | Context & Session | Picks up where you left off in a previous session |
| `/context` | Context & Session | Visualizes context window usage; if >80% full, time to `/compact` |
| `/export [filename]` | Context & Session | Exports current conversation to a file or clipboard |
| `/config` | Configuration & Setup | Opens interactive settings menu (permissions, theme, notifications, defaults) |
| `/model` | Configuration & Setup | Switches Claude model mid-session; strategy: Sonnet for most tasks, Opus for complex work |
| `/memory` | Configuration & Setup | Edit your CLAUDE.md memory files from within the session |
| `/add-dir` | Configuration & Setup | Adds additional working directories; handy for monorepos |
| `/init` | Configuration & Setup | Analyzes repo and generates CLAUDE.md with build commands, style rules, conventions |
| `/doctor` | Diagnostics & Health | Diagnoses environment/config issues; run after updates or when something breaks |
| `/cost` | Diagnostics & Health | Shows real-time token consumption and estimated session cost |
| `/bug` | Diagnostics & Health | Reports bugs directly to Anthropic |
| `/fast` | Newer / Specialized | Speed-optimized API settings for rapid iteration and live debugging |
| `/plan` | Newer / Specialized | Planning mode — Claude outlines its approach before acting |
| `/agents` | Newer / Specialized | Manages custom AI subagents with their own contexts |
| `/hooks` | Newer / Specialized | Manages lifecycle hooks (e.g., auto-format files after writes) |
| `/mcp` | Newer / Specialized | Manages MCP server connections (GitHub, Slack, databases, etc.) |
| `/install-github-app` | Newer / Specialized | Sets up Claude GitHub Actions integration for PR participation |
| `/ide` | Newer / Specialized | Manages IDE integrations (VS Code, JetBrains, etc.) |
| `/help` | Navigation | Lists all available commands including custom ones |
| `/login` / `/logout` | Navigation | Switch Anthropic accounts or sign out |
```

All Built-In Slash commands
```markdown
| Command | Category | What It Does |
|---|---|---|
| `/claude-developer-platform` | API & Development | Build apps with the Claude API or Anthropic SDK |
| `/debug` | API & Development | Debug your current Claude Code session by reading the session debug log |
| `/batch` | Agentic & Parallel Work | Research and plan a large-scale change, then execute it in parallel across 5–30 isolated worktree agents that each open a PR |
| `/agents` | Agentic & Parallel Work | Manage agent configurations |
| `/sandbox` | Agentic & Parallel Work | Configure sandbox settings |
| `/tasks` | Agentic & Parallel Work | List and manage background tasks |
| `/compact [instructions]` | Context Management | Clear conversation history but keep a summary in context |
| `/clear` | Context Management | Clear conversation history and free up context |
| `/context` | Context Management | Visualize current context usage as a colored grid |
| `/fork` | Context Management | Create a fork of the current conversation at this point |
| `/resume` | Context Management | Resume a previous conversation |
| `/rewind` | Context Management | Restore the code and/or conversation to a previous point |
| `/diff` | Code Review & Quality | View uncommitted changes and per-turn diffs |
| `/pr-comments` | Code Review & Quality | Get comments from a GitHub pull request |
| `/review` | Code Review & Quality | Review a pull request |
| `/security-review` | Code Review & Quality | Complete a security review of the pending changes on the current branch |
| `/simplify` | Code Review & Quality | Review changed code for reuse, quality, and efficiency, then fix any issues found |
| `/config` | Configuration & Settings | Open config panel |
| `/keybindings` | Configuration & Settings | Open or create your keybindings configuration file |
| `/model` | Configuration & Settings | Set the AI model for Claude Code |
| `/output-style` | Configuration & Settings | Set the output style directly or from a selection menu |
| `/permissions` | Configuration & Settings | Manage allow & deny tool permission rules |
| `/privacy-settings` | Configuration & Settings | View and update your privacy settings |
| `/theme` | Configuration & Settings | Change the theme |
| `/vim` | Configuration & Settings | Toggle between Vim and Normal editing modes |
| `/doctor` | Diagnostics & Health | Diagnose and verify your Claude Code installation and settings |
| `/insights` | Diagnostics & Health | Generate a report analyzing your Claude Code sessions |
| `/stats` | Diagnostics & Health | Show your Claude Code usage statistics and activity |
| `/status` | Diagnostics & Health | Show Claude Code status including version, model, account, API connectivity, and tool statuses |
| `/usage` | Diagnostics & Health | Show plan usage limits |
| `/chrome` | Integrations | Claude in Chrome (Beta) settings |
| `/desktop` | Integrations | Continue the current session in Claude Desktop |
| `/hooks` | Integrations | Manage hook configurations for tool events |
| `/ide` | Integrations | Manage IDE integrations and show status |
| `/install-github-app` | Integrations | Set up Claude GitHub Actions for a repository |
| `/install-slack-app` | Integrations | Install the Claude Slack app |
| `/mcp` | Integrations | Manage MCP servers |
| `/plugin` | Integrations | Manage Claude Code plugins |
| `/remote-control` | Integrations | Connect this terminal for remote-control sessions |
| `/remote-env` | Integrations | Configure the default remote environment for teleport sessions |
| `/login` | Account & Auth | Sign in with your Anthropic account |
| `/logout` | Account & Auth | Sign out from your Anthropic account |
| `/extra-usage` | Account & Auth | Configure extra usage to keep working when limits are hit |
| `/passes` | Account & Auth | Share a free week of Claude Code with friends and earn extra usage |
| `/upgrade` | Account & Auth | Upgrade to Max for higher rate limits and more Opus |
| `/copy` | Session & Navigation | Copy Claude's last response or a code block to clipboard |
| `/exit` | Session & Navigation | Exit the REPL |
| `/export` | Session & Navigation | Export the current conversation to a file or clipboard |
| `/help` | Session & Navigation | Show help and available commands |
| `/rename` | Session & Navigation | Rename the current conversation |
| `/statusline` | Session & Navigation | Set up Claude Code's status line UI |
| `/fast` | Session & Navigation | Toggle fast mode (Opus 4.6 only) |
| `/plan` | Session & Navigation | Enable plan mode or view the current session plan |
| `/voice` | Session & Navigation | Toggle voice mode |
| `/add-dir` | Project Setup | Add a new working directory |
| `/init` | Project Setup | Initialize a new CLAUDE.md file with codebase documentation |
| `/memory` | Project Setup | Edit Claude memory files |
| `/skills` | Project Setup | List available skills |
| `/feedback` | Support & Community | Submit feedback about Claude Code |
| `/bug` | Support & Community | Report a bug to Anthropic |
| `/mobile` | Support & Community | Show QR code to download the Claude mobile app |
| `/release-notes` | Support & Community | View release notes |
| `/stickers` | Support & Community | Order Claude Code stickers |
| `/takebreak` | Support & Community | Take a break (user command) |
```

```
claude mcp add playwright npx @playwright/mcp@latest
claude mcp list
```
