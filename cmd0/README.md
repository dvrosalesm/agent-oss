# cmd0

A desktop AI agent that runs in your system tray, providing instant access to an LLM-powered assistant via a global hotkey.

**Repository:** [github.com/dvrosalesm/cmd0](https://github.com/dvrosalesm/cmd0)

## Features

- **Global hotkey**: `Cmd+0` (macOS) or `Super+-` (Linux) summons a floating chat window
- **Web capabilities**: DuckDuckGo search and URL content retrieval
- **Browser automation**: Playwright-based Chrome control — navigation, interaction, screenshots
- **System integration**: Bash command execution, file I/O, desktop notifications
- **Screenshots**: Platform-specific capture (screencapture on macOS, grim/slurp on Linux)
- **Self-modification**: The `/0` command lets the agent edit and reload its own source code
- **Task scheduling**: Background task daemon for recurring or one-time operations
- **State management**: Snapshot saving and restoration
- **Safe mode**: `--safe` flag disables self-modification and restricts file system access

## Tech Stack

- Electron 41+
- TypeScript
- LLM providers: OpenRouter or Fireworks AI

## Requirements

- macOS 13+ or Linux (Wayland/X11)
- Node.js 18+
- Linux additional packages: grim, slurp, libnotify, wl-clipboard

## Installation

```bash
git clone https://github.com/dvrosalesm/cmd0.git
cd cmd0
./install.sh
```

The application prompts for an API key on first launch.

## License

MIT
