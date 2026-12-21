# Tool guide 01: uv environment

Dec 20, 2026 · @linux-liab-1

Save as `00-learning-system/tools/01-uv-environment.md`. The whole repository shares one uv project: one `pyproject.toml`, one `uv.lock` and one `.venv` at the root. Prerequisites: tool guide 00.

## How it works

- `pyproject.toml` and `uv.lock` are committed. They record which libraries the repository needs.
- `.venv` is the virtual environment uv builds from them. Git ignores it.
- Every notebook in every topic folder uses this one `.venv`, so there is nothing to create per folder.

## Everyday commands

Run all of them from the repository root.

```bash
uv add numpy matplotlib        # add libraries, updates pyproject.toml and uv.lock
uv add --dev ipykernel         # notebook kernel, only if pyproject.toml does not list it yet
uv sync                        # build or repair .venv from uv.lock
uv run python script.py        # run a script inside .venv
uv remove <package>            # drop a library
```

After `uv add` or `uv remove`, commit `pyproject.toml` and `uv.lock` together, with a message such as `Add numpy and matplotlib`.

## Use the environment in VS Code notebooks

1. Open a `.ipynb` file in VS Code.
2. Choose Select Kernel, then Python Environments, then the entry whose path ends in `.venv/bin/python`.
3. If VS Code offers to install ipykernel into the system Python, cancel. Select the `.venv` kernel instead.

## Set up on a new machine

```bash
git clone git@github.com:rselvantech/ai-engineering-labs.git
cd ai-engineering-labs
uv sync
uv tool install nbstripout
nbstripout --install --attributes .gitattributes
```

The last two commands are explained in tool guide 02. Use the HTTPS clone URL if you have not set up SSH keys.

## Check it works

```bash
uv run python -c "import numpy; print(numpy.__version__)"
```

A version number means the environment is ready.

## When something fails

| Symptom | Fix |
| --- | --- |
| `uv: command not found` | Open a new terminal, or add `~/.local/bin` to PATH (tool guide 00) |
| `externally-managed-environment` error | You ran plain `pip`. Use `uv add` instead |
| Notebook cannot import a library | The kernel is not `.venv`. Reselect it, then run `uv sync` |
| `.venv` is broken or missing | Delete the folder and run `uv sync` |
