# CLAUDE.md — AI Assistant Guide

## Project Overview

**Telegram-Start-Pause-Music-PC-bot** is a Telegram bot that remotely controls
music playback (play/pause) on a host PC. A user sends commands to the bot via
Telegram; the bot translates those commands into system-level media key presses
or calls to a local media player API on the machine where the bot is running.

---

## Repository Status

> **Note:** This repository is currently in its initial state with no source
> files committed yet. This document establishes the intended structure,
> conventions, and workflows to follow when code is added.

---

## Expected Technology Stack

| Layer | Likely Technology |
|---|---|
| Language | Python 3.10+ |
| Telegram API | `python-telegram-bot` or `pyTelegramBotAPI (telebot)` |
| Media control | `keyboard` / `pyautogui` / `playerctl` (Linux) / `pywin32` (Windows) |
| Config management | `.env` file + `python-dotenv` |
| Dependency management | `pip` + `requirements.txt` |

---

## Anticipated Project Structure

```
Telegram-Start-Pause-Music-PC-bot/
├── CLAUDE.md              # This file — AI assistant guide
├── README.md              # Human-facing project documentation
├── requirements.txt       # Python dependencies
├── .env.example           # Template for environment variables (never commit .env)
├── .gitignore             # Excludes .env, __pycache__, venv/, etc.
├── bot.py                 # Entry point — initialises and starts the bot
├── config.py              # Loads and validates environment variables
├── handlers/
│   ├── __init__.py
│   └── music.py           # /play, /pause, /stop command handlers
└── controls/
    ├── __init__.py
    └── media.py           # Platform-specific media key/player control logic
```

---

## Environment Variables

The bot requires the following environment variables (store in `.env`, never
commit it):

```
TELEGRAM_BOT_TOKEN=<your-bot-token-from-BotFather>
ALLOWED_USER_IDS=<comma-separated Telegram user IDs allowed to control the bot>
```

- `TELEGRAM_BOT_TOKEN` — obtained from [@BotFather](https://t.me/BotFather).
- `ALLOWED_USER_IDS` — security gate: only listed user IDs can issue commands.
  Always restrict access; never run an open bot that accepts commands from
  anyone.

---

## Development Workflow

### Setup

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # fill in your values
```

### Running the bot

```bash
python bot.py
```

### Dependency management

- Pin all dependencies with exact versions in `requirements.txt`.
- Use `pip freeze > requirements.txt` after adding new packages.
- Do not commit a `venv/` directory; it must be in `.gitignore`.

---

## Coding Conventions

### Python style

- Follow **PEP 8**. Use 4-space indentation.
- Maximum line length: **100 characters**.
- Use **f-strings** for string formatting (not `%` or `.format()`).
- Use **type hints** on all function signatures.
- Module-level docstrings for every file; function-level docstrings for public
  functions.

### Naming

| Construct | Convention | Example |
|---|---|---|
| Variables / functions | `snake_case` | `send_reply`, `user_id` |
| Classes | `PascalCase` | `MusicController` |
| Constants | `UPPER_SNAKE_CASE` | `ALLOWED_USER_IDS` |
| Files / modules | `snake_case` | `media.py`, `config.py` |

### Error handling

- Never swallow exceptions silently.
- Log errors with Python's `logging` module (not `print()`).
- For Telegram handler errors, send a user-friendly reply before re-raising or
  logging the exception.

### Security

- **Never hard-code the bot token** or any credentials in source files.
- Always validate `user_id` against `ALLOWED_USER_IDS` before executing any
  media command.
- Treat all Telegram message content as untrusted input.
- Keep `.env` in `.gitignore`; only commit `.env.example` with placeholder
  values.

---

## Git Conventions

### Branching model

- `main` — stable, deployable code only.
- `claude/<description>-<id>` — AI-generated feature branches.
- Feature branches are merged via Pull Request; no direct pushes to `main`.

### Commit messages

Follow the **Conventional Commits** format:

```
<type>(<scope>): <short summary>

[optional body]
```

Common types: `feat`, `fix`, `docs`, `refactor`, `chore`, `test`.

Examples:
```
feat(handlers): add /play and /pause command handlers
fix(controls): handle missing playerctl on non-Linux systems
docs: initialise CLAUDE.md with project conventions
chore: add .gitignore and .env.example
```

### What to commit

- Source files, `requirements.txt`, `.env.example`, `CLAUDE.md`, `README.md`.
- **Never commit** `.env`, `venv/`, `__pycache__/`, `*.pyc`, IDE config files.

---

## Testing Guidelines

- Place tests under a `tests/` directory mirroring the source layout.
- Use **pytest** as the test runner.
- Mock Telegram `Update`/`Context` objects and system media calls — tests must
  not require a real bot token or an active media player.
- Run tests before every commit:
  ```bash
  pytest --tb=short
  ```

---

## Platform Notes

The media control layer must handle cross-platform differences:

| Platform | Recommended approach |
|---|---|
| Linux | `playerctl play-pause` via `subprocess` |
| macOS | AppleScript via `subprocess` or `osascript` |
| Windows | `pywin32` `SendMessage` with `WM_APPCOMMAND`, or `keyboard` library |

Detect the platform at runtime with `sys.platform` and branch accordingly.
Raise a clear `NotImplementedError` for unsupported platforms rather than
failing silently.

---

## Key Architectural Decisions

1. **Single-user or restricted multi-user** — the bot is designed to control
   the host machine, so strict user allowlisting is mandatory.
2. **Polling vs Webhooks** — start with long-polling (simpler setup); migrate
   to webhooks if latency becomes an issue.
3. **Stateless handlers** — command handlers should contain minimal logic;
   delegate all platform-specific work to the `controls/` layer.
4. **No database** — this bot is intentionally simple; avoid adding persistence
   unless a concrete requirement arises.
