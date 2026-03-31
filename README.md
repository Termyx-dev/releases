# Termyx

**Run your development like a system — not a sequence of commands.**
**Termyx connects your terminal, Git workflows, and AI agents into a single execution layer.**

Termyx gives you a single unified interface to manage all your git worktrees, run terminal sessions scoped to each branch, and monitor changes in real-time — making it the ideal companion for workflows where you have Claude Code (or other AI agents) working across multiple branches at once.

## Key Features

### Worktree Management
- Add git projects and view all worktrees in a tree structure
- Fuzzy finder (`Cmd+W`) for instant worktree switching
- Persistent projects across sessions
- Auto-detect worktree status (main, detached, bare)

### Embedded Terminals (Full PTY)
- Full-featured terminals with native pseudo-terminal support
- Terminals are **scoped per worktree** — each worktree has its own set
- Create (`Cmd+N`), switch (`Cmd+1-9`), rename, and reorder terminals via drag-and-drop
- File drag-and-drop support to paste paths directly into the terminal

### Live Changes Panel
- Real-time unstaged and staged diffs with syntax highlighting
- Stage/unstage individual files or all at once
- Expandable context lines
- Theme-aware diff colors with line numbers

### Multi-Window Profiles
- Create named profiles with custom colors and themes
- Per-profile layout preferences (vertical/horizontal)
- System tray integration to launch profile-specific windows
- Each profile maintains its own projects and state

### Theming
- 5+ built-in themes (dark and light variants)
- Theme-aware terminal, diff, and syntax highlighting
- Per-profile theme selection

### Additional Highlights
- Three resizable panels: sidebar, terminal, and info/changes
- Commit timeline with authors and timestamps
- Auto-updater with signed binaries
- First-launch onboarding flow
- Full keyboard shortcuts for every action

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Cmd+N` | New terminal |
| `Cmd+1-9` | Switch terminal |
| `Cmd+W` | Worktree switcher |
| `Cmd+B` | Toggle sidebar |
| `Cmd+J` | Toggle right panel |
| `Cmd+P` | Open profiles |
| `Cmd+,` | Settings |

## Contributing

We'd love your help to make Termyx better! If you have ideas for new features, encounter any bugs, or want to suggest improvements, please **open an issue** on our GitHub repository.

- **Feature requests** — Tell us what would make your workflow better
- **Bug reports** — Help us squash issues by describing what happened, what you expected, and steps to reproduce
- **General feedback** — We're always looking for ways to improve the experience

Every issue helps us understand how developers use Termyx and where we should focus next. Don't hesitate to open one — no suggestion is too small.