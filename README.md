# Tic-Tac-Toe Desktop Edition

A modern, offline, open-source **Tic-Tac-Toe (O/X)** desktop game built with **Python** and **Pygame (`pygame-ce`)**.

## Features

- **Player vs Player (PvP):** Local two-player hot-seat mode with alternating starting marks across rounds.
- **Player vs Computer (PvE):**
  - **Easy:** Casual random legal play.
  - **Medium:** Tactical AI that takes immediate wins and blocks obvious threats.
  - **Hard:** Unbeatable Minimax AI with Alpha-Beta pruning, depth-aware scoring, and varied optimal openings.
- **Score Tracking & Match History:** Persistent lifetime scoreboard, win streaks, and scrollable match history stored locally in `%LOCALAPPDATA%\TicTacToe\`.
- **Modern Responsive UI:** Smooth anti-aliased vector marks, hover ghost previews, animated winning strike line, resizable window, and full keyboard navigation.
- **Dark & Light Themes:** Instant live theme switching persisted across sessions.
- **Sound Effects with Mute:** Bundled offline WAV effects with a one-click mute toggle and safe fallback on audio-less systems.
- **100% Offline:** Zero network calls at runtime.

---

## Installation (Windows)

> **Note:** Replace `<OWNER>/<REPO>` with your actual GitHub repository owner and name once published.

### Option 1: Install via Windows Command Prompt (CMD)

Run the automated PowerShell installer directly from `cmd.exe` (downloads the latest GitHub Release, verifies its `SHA-256` checksum against `SHA256SUMS.txt`, and runs the silent Windows installer):

```bat
powershell -NoProfile -ExecutionPolicy Bypass -Command "& ([scriptblock]::Create((irm https://raw.githubusercontent.com/<OWNER>/<REPO>/main/scripts/install.ps1))) -Repo '<OWNER>/<REPO>'"
```

To install the **portable single-file `.exe`** to `%LOCALAPPDATA%\Programs\TicTacToe` and add it to your user `PATH`:

```bat
powershell -NoProfile -ExecutionPolicy Bypass -Command "& ([scriptblock]::Create((irm https://raw.githubusercontent.com/<OWNER>/<REPO>/main/scripts/install.ps1))) -Repo '<OWNER>/<REPO>' -Portable -AddToPath"
```

### Option 2: Download from GitHub Releases

1. Open your repository's **Releases** page on GitHub.
2. Download either:
   - `TicTacToe-vX.Y.Z-win64-setup.exe` — Recommended Windows installer (Start Menu shortcut, optional Desktop icon, clean uninstaller, per-user install by default).
   - `TicTacToe-vX.Y.Z-win64-portable.exe` — Standalone portable executable (zero install required).
3. *(Note)* Because open-source community builds are unsigned, Windows SmartScreen may ask for confirmation on first launch (**More info -> Run anyway**). You can always verify the file hash against `SHA256SUMS.txt` using:
   ```bat
   certutil -hashfile TicTacToe-vX.Y.Z-win64-setup.exe SHA256
   ```

---

## Controls & Shortcuts

| Input | Action |
| :--- | :--- |
| **Mouse Click** | Place mark / interact with UI |
| **`1` – `9`** | Place mark in cells 1–9 (top-left to bottom-right) |
| **Arrow Keys + `Enter`/`Space`** | Move keyboard cell focus and place mark |
| **`R`** | Start new round |
| **`T`** | Toggle Dark / Light theme |
| **`M`** | Mute / unmute sound effects |
| **`H`** | Open Match History |
| **`Esc`** | Return to Menu |

---

## Running & Building from Source

### Prerequisites

- Python 3.11+
- *(Optional, for building `.exe` installer locally)* [Inno Setup 6](https://jrsoftware.org/isinfo.php)

### Run Locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
python -m tictactoe
```

### Run Tests & Quality Checks

```powershell
ruff check src tests scripts
mypy src
pytest
```

### Build Windows `.exe` and Installer Locally

```powershell
powershell -ExecutionPolicy Bypass -File scripts\build_windows.ps1
```

Outputs are created in `dist\`:
- `dist\TicTacToe\TicTacToe.exe` (`--onedir` bundle)
- `dist\TicTacToe-v<version>-win64-portable.exe` (standalone portable executable)
- `dist\TicTacToe-v<version>-win64-setup.exe` (Inno Setup installer, when `ISCC.exe` is installed)
- `dist\SHA256SUMS.txt`

---

## Project Architecture

```text
src/tictactoe/
├── core/       # Pure-Python Board, GameSession, and Easy/Medium/Hard AI (no Pygame imports)
├── services/   # Resource/AppData path resolution, atomic JSON storage, mixer audio
└── ui/         # Theme palettes, responsive layout, vector widgets, animations, and scenes
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

## License

Licensed under the [MIT License](LICENSE).
