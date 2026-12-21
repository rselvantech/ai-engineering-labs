# nbstripout quick reference

Dec 20, 2026 · @linux-liab-1

`nbstripout` removes notebook outputs from what Git commits, while your local notebook keeps them. Use it in `ai-engineering-labs` so keys and large dumps printed by a cell never enter history.

## Why it matters

A `.ipynb` file stores each cell’s output inside the file. If a cell printed an API key or a long response, committing the notebook commits that output, and it stays in Git history.

## Prerequisites

- **Python 3:** Ubuntu 24.04 ships it as `python3` (3.12.3 on your machine). The bare `python` command does not exist here, so use `python3`.
- **uv:** installs `nbstripout` and manages Python environments. Yours is in `~/.local/bin`.
- **Git:** the filter runs inside Git, so the repo must be a Git repository.

Check all three:

```bash
python3 --version
uv --version
git --version
```

Versions on 2026-12-20, Ubuntu under WSL: Python 3.12.3, uv 0.13.12, Git 2.56.1, nbstripout 0.9.2. If a command behaves differently, compare versions first.

## Set up

Install the tool with `uv tool install`, not plain `pip`: Ubuntu 24.04 blocks system-wide `pip install` (PEP 668), and `uv tool` puts the `nbstripout` command in `~/.local/bin`, which is already on your PATH, so Git can find it from any shell.

```bash
uv tool install nbstripout
nbstripout --version      # if not found: uv tool update-shell, then reopen the terminal
cd ai-engineering-labs
nbstripout --install --attributes .gitattributes
```

- This writes three lines to `.gitattributes`: `*.ipynb filter=nbstripout` (the stripping rule), `*.zpln filter=nbstripout` (Zeppelin notebooks, unused here and harmless) and `*.ipynb diff=ipynb` (notebook diffs without outputs). Commit that file.
- The filter itself lives in your local `.git/config`, so run the install command again on a new clone or machine.
- Without `--attributes .gitattributes`, the rule goes to `.git/info/attributes`, which is local and not shared.
- Check the setup with `nbstripout --status`.

Then commit the file and test the filter once on a throwaway notebook:

```bash
nbstripout --status       # expect: nbstripout is installed in repository ...
git add .gitattributes
git commit -m "Add nbstripout filter via .gitattributes"

# throwaway test: a notebook with one cell that prints something, run it, save it
git add test.ipynb
git commit -m "test notebook"
git show HEAD:test.ipynb | grep -A1 outputs     # expect: "outputs": []
git reset --hard HEAD~1                          # remove the test commit and file
```

The status output shows the filter calling Python inside the `uv` tool directory (`~/.local/share/uv/tools/nbstripout`). Keep the tool installed with `uv tool`, and do not remove it while the repo uses the filter.

## Keep outputs for one notebook

Only do this when the results should show on GitHub. Use one of these:

| Method | How |
| --- | --- |
| Notebook metadata | Add `"keep_output": true` to the notebook-level metadata (in the `.ipynb` JSON, under the top-level `metadata` key) |
| One cell | Add the tag `keep_output`, or set `{ "keep_output": true }` in the cell metadata |
| `.gitattributes` | Add a line after the general rule: `path/to/notebook.ipynb -filter` |

Do not set `keep_output` to false in a cell’s metadata while its tags include `keep_output`; the tool raises an error.

Check that the exemption works:

```bash
git check-attr filter -- path/to/notebook.ipynb
# expected: filter: unset
```

**Before committing a notebook with outputs,** scan for secrets:

```bash
git add path/to/notebook.ipynb
git diff --staged | grep -n -i -E 'key|token|secret|sk-|bearer'
```

Also read the outputs by eye. If a secret was committed, rotate the key; removing the file later does not remove it from history.

## Other commands

- Strip one notebook in place: `nbstripout notebook.ipynb`. This clears the outputs in your working copy too.
- Remove the setup: `nbstripout --uninstall --attributes=.gitattributes`, using the same scope as the install.

## Habit

With outputs stripped, GitHub shows code but not results. Write observations and interpretation in the notebook’s Markdown cells or in `notes.md`.

## Sources

Checked against the [nbstripout GitHub page](https://github.com/kynan/nbstripout), its [PyPI page](https://pypi.org/project/nbstripout) and the tool’s source as published by Debian; I did not run the tool. Test it once on a throwaway notebook before relying on it.
