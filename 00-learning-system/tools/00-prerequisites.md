# Tool guide 00: prerequisites

Dec 20, 2026 · @linux-liab-1

Save as `00-learning-system/tools/00-prerequisites.md`. You need Python 3, uv and Git before any other step in the Quick start. Each check below takes under a minute.

## Check what you have

```bash
python3 --version
uv --version
git --version
```

Versions on 2026-12-20: Python 3.12.3, uv 0.13.12, Git 2.56.1. Newer versions are fine. Use `python3`, not `python`, which does not exist on a fresh Ubuntu.

## Install what is missing

**Python 3.** Ubuntu 24.04 ships it. If `python3 --version` fails: `sudo apt update && sudo apt install -y python3`.

**uv** (installs to `~/.local/bin`, no sudo needed):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Open a new terminal, then run `uv --version`. If the command is not found, add `~/.local/bin` to your PATH: `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc`.

**Git:** `sudo apt install -y git`. Then set your identity once:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Rules

- Do not use system-wide `pip install`. Ubuntu 24.04 blocks it (PEP 668), and you should not work around it with `--break-system-packages`. Use uv for every Python package.
- Never paste API keys or tokens into notebooks, notes or chats. Keep them in a `.env` file, which `.gitignore` excludes.

## Next

Tool guide 01 sets up the uv project and the notebook kernel. Tool guide 02 sets up nbstripout.
