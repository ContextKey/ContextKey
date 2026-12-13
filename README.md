# ContextKey

**Local-first memory, project tasks, and AES-GCM encrypted secrets vault for AI agents on macOS.**

Website: https://contextkey.github.io

## Install

### Homebrew (recommended, no Gatekeeper prompt)
```bash
brew install --cask --no-quarantine ContextKey/tap/contextkey
```

### DMG (GitHub Releases)
Download the latest `.dmg` from [Releases](https://github.com/ContextKey/ContextKey/releases/latest), drag `ContextKey.app` to **Applications**, and run once:
```bash
xattr -dr com.apple.quarantine /Applications/ContextKey.app
```

## Features
- **Project Passports (`project_context`)** — compact structured briefs (stack, repo path, build/test commands, rules, open tasks) in one MCP call.
- **Secrets Vault (AES-GCM 256)** — agents run commands (`secret_exec`) or export `.env` (`secret_export_env`) without ever seeing raw keys in LLM chat.
- **Kanban & Analytics** — task board, subtasks, 14-week contribution heatmap, live MCP call log.
- **1-Click Setup & Rules** — auto-detects Claude Desktop, Claude Code, Cursor, Antigravity, Windsurf, VS Code, Codex, OpenCode, Zed, Cline, WorkBuddy.

## License & Privacy
- [LICENSE.md](LICENSE.md)
- [PRIVACY.md](PRIVACY.md)
