# AGENTS.md - t02-studio

T02 Studio: a free, open-source visual label editor and printer driver for Phomemo T02
thermal printers (384-dot strip). Python Flask backend + browser editor; ships as a
Windows EXE (PyInstaller), a Docker service, and a macOS RFCOMM bridge. Not affiliated
with Phomemo.

## Setup and test (verified)

```bash
python -m venv .venv && .venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m unittest discover -s tests -v   # 70 tests, ~6 s (passed, Python 3.12)
node tests/test_studio_core.js                      # passed
node tests/test_experiments.js                      # passed
```

Python tests fake the serial printer and never print paper. There is no JS build step.

Other entry points:

- Windows: `.\start.ps1` (local run); `python -m PyInstaller --clean --noconfirm T02-Studio.spec`
  then `python scripts/smoke_exe.py dist/T02-Studio.exe` (as in `windows-release.yml`).
- Docker / Mac mini: `docker compose up -d --build` (see `docs/mac-mini-docker.md`).
- Copy `.env.example` to `.env` for local settings; `.env` is git-ignored.

## Layout

- `src/t02studio/` - `server.py` (Flask), `printer.py`, `protocol.py`, `raster.py`, `pdf.py`,
  `profiles.py`, `discovery.py`, `desktop.py`, `launcher.py`, `mac_bridge.py`,
  `static/` (editor JS/CSS), `templates/`.
- `tests/` - `test_*.py` (unittest) and `test_*.js` (Node geometry/UI core tests).
- `scripts/` - `smoke_exe.py`; `scripts/mac/` RFCOMM bridge (`bridge_server.py`, Swift helper).
- `docs/` - deployment notes, roadmap, screenshots. `examples/` - sample design + print.
- `T02-Studio.spec`, `Dockerfile`, `compose.yaml`, `start.ps1` - packaging/run.

## Conventions

- Python 3 with stdlib `unittest`; plain browser JavaScript, no bundler.
- Run both the Python and Node tests before a PR (`CONTRIBUTING.md`).
- Bluetooth COM printing is Windows-only; keep platform-specific code behind checks.
- LAN exposure is opt-in and private-LAN only; do not widen bind addresses by default.

## Hard rules

- Never commit secrets, tokens, `.env` files or private keys.
- Never push to `main`; never force-push; never merge your own PR.
- Work on a branch named `card/<id>` and open the pull request as a **draft**.
- Do not delete or rewrite history; keep changes scoped to the card.
