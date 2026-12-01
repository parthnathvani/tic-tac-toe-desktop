# Contributing to Tic-Tac-Toe

Thank you for contributing to this open-source Tic-Tac-Toe desktop game!

## Development Setup

1. Clone the repository and create a virtual environment (Python 3.11+):

   ```powershell
   git clone https://github.com/<OWNER>/<REPO>.git
   cd <REPO>
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install the package with development dependencies:

   ```powershell
   pip install -e ".[dev]"
   ```

3. Run the game locally:

   ```powershell
   python -m tictactoe
   ```

## Code Quality & Testing

Before opening a pull request, ensure all checks pass:

```powershell
ruff check src tests scripts
mypy src
pytest
```

### Architecture Guidelines

- Keep `src/tictactoe/core/` completely free of `pygame` imports so game rules and AI strategies remain fast and unit-testable headlessly.
- Use `src/tictactoe/services/paths.py` for any bundled asset or user-data path lookups so frozen PyInstaller builds work identically to source runs.
- Keep UI colors inside `ThemePalette` (`src/tictactoe/ui/theme.py`) rather than hardcoding RGB tuples inside scenes or widgets.
- Add unit tests in `tests/` for any new gameplay rule, AI behavior, or persistence logic.

## Pull Request Process

1. Fork the repository and create a feature branch (`git checkout -b feat/my-change`).
2. Keep commits focused and descriptive.
3. Verify CI checks (`ruff`, `mypy`, `pytest`) pass locally.
4. Open a pull request describing what changed and why.
