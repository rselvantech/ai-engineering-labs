# Quick start: how to run a study session

Dec 20, 2026 · @linux-liab-1

## Words and files

To run a study session you need one prompt, one short opener and one status file. Everything else is optional.

| Word | Meaning |
| --- | --- |
| Topic | One subject, such as linear algebra. It has one folder with `notes.md`, `status.md` and notebooks. |
| Unit | One teachable piece of a topic, such as vectors. One commit per unit. |
| Session | One chat with Claude, on one topic and in one mode. A topic usually takes several sessions. |
| Track | A group of related topics in the study map, labelled A to L. It is a planning label, never a chat. |
| Mode | LEARN (new material), DEEPEN (fix a weak topic) or CONSOLIDATE (weekly clean-up and reviews). |

The three things you paste into every session chat, in this order:

1. `00-learning-system/tutor-prompt.md`, the only prompt.
2. The opener: seven short lines saying what this session is about. The template is `00-learning-system/templates/opener.md`.
3. The topic’s `status.md`, which carries target level, hours, source and where you stopped.

The source material (transcript, page text, notes) goes in last, in the same message or the next one.

## Start here: set up, then run the first session

Do these in order. Part A takes about 30 minutes and is done once. Part B is the first real session, on linear algebra, and takes two to three hours.

### Part A. One-time setup

**Step 1. Update the repository and make a branch.**

```bash
cd ~/ai-engineering-labs
git switch main && git pull
git switch -c setup-learning-system
```

**Step 2. Create the folders.**

```bash
mkdir -p 00-learning-system/templates 00-learning-system/tools
mkdir -p 01-foundations/python 01-foundations/mathematics/linear-algebra
```

**Step 3. Save the tutor prompt.** Open the doc “Tutor prompt”, export it as Markdown (or copy its text) and save it as `00-learning-system/tutor-prompt.md`. Use `code 00-learning-system/tutor-prompt.md` to open the file in VS Code and paste.

**Step 4. Save this guide** the same way as `00-learning-system/quick-start.md`.

**Step 5. Create the two templates.** Save this as `00-learning-system/templates/opener.md`:

```text
Mode: LEARN | DEEPEN | CONSOLIDATE
Topic: <topic name as in the study map>
Folder: <path inside the repository>
Source: <title and part; transcript pasted below>
Resume from: none (new topic) | status.md pasted below
Prerequisites: <comfortable or not, one phrase each>
Notes: <anything else>
```

Save this as `00-learning-system/templates/status.md`:

```markdown
# Status: <topic>
- Track / folder:
- Topic type (L3 topics): build | conceptual (fixed up front; only I change it, with a reason)
- Primary source and status (V, S or L):
- Target level / achieved level:
- State: Not started | In progress | Understood | Practised | Needs revision | Completed
- Last updated:
- Hours: estimated <n> / actual <n>
- Source check at session start (content, date, cost, fit for stage): <result, or "estimate pending">
- Covered:
- Still unclear:
- Next step:
- Evidence links (notes, notebooks, decision records):
- Prerequisites and their states:
- Gap-check rule: a failed prerequisite gap check is reported in Shared updates, and I set that prerequisite topic to Needs revision
- Review dates (about +7 and +30 days, L3-L4 topics only):
- Shared updates:
```

**Step 6. Create the Python pointer file** `01-foundations/python/README.md`:

```markdown
# Python
Python is learned in a separate repository: <link to your Python repository>.
Gate for the API topics: a 200-line script that calls an LLM API.
```

**Step 7. Save the three tool guides** into `00-learning-system/tools/`: the doc “Tool guide 00: prerequisites” as `00-prerequisites.md`, “Tool guide 01: uv environment” as `01-uv-environment.md`, and “nbstripout quick reference” as `02-nbstripout.md`. If `python3 --version`, `uv --version` or `git --version` fails, follow guide 00 first.

**Step 8. Add the libraries the first lesson uses.**

```bash
uv add numpy matplotlib
uv add --dev ipykernel
```

**Step 9. Commit and merge.**

```bash
git add -A
git status                      # only the files above should be listed
git commit -m "Add learning system files and first topic folders"
git switch main && git merge setup-learning-system && git push
```

### Part B. First session: linear algebra

**Step 10. Make the topic branch.**

```bash
git switch -c topic-linear-algebra
```

**Step 11. Create the topic’s `status.md`.** Save this as `01-foundations/mathematics/linear-algebra/status.md`. It carries the facts from the study map, because the chat never sees the map:

```markdown
# Status: Linear algebra, vectors and the dot product
- Track / folder: B / 01-foundations/mathematics/linear-algebra
- Topic type (L3 topics): not applicable (L2 topic)
- Primary source and status (V, S or L): 3Blue1Brown, Essence of Linear Algebra, chapters 1, 2 and 9; L until the session's source check
- Target level / achieved level: L2 / none yet
- State: Not started
- Last updated:
- Hours: estimated 10 (whole topic) / actual
- Source check at session start (content, date, cost, fit for stage): estimate pending
- Covered:
- Still unclear:
- Next step: diagnostic, then chapter 1
- Evidence links (notes, notebooks, decision records):
- Prerequisites and their states: basic Python (not yet checked); NumPy (not yet checked)
- Gap-check rule: a failed prerequisite gap check is reported in Shared updates, and I set that prerequisite topic to Needs revision
- Review dates (about +7 and +30 days, L3-L4 topics only): not applicable
- Shared updates:
```

**Step 12. Get the transcripts.** On YouTube, open chapter 1 “Vectors, what even are they?”, chapter 2 “Linear combinations, span, and basis vectors” and chapter 9 “Dot products and duality” of 3Blue1Brown’s *Essence of linear algebra*. Under each video, open the description and choose “Show transcript”, then copy the text. Paste all three into one file outside the repository, for example `~/study-sources/linear-algebra-3b1b.txt`. Do not commit it.

**Step 13. Open a new chat** on claude.ai. In your first message paste, in this order: the whole tutor prompt, then this opener, then the `status.md` from step 11, then the transcript text (or send the transcripts in a second message that starts “transcripts follow”):

```text
Mode: LEARN
Topic: Linear algebra, vectors and the dot product
Folder: 01-foundations/mathematics/linear-algebra
Source: 3Blue1Brown, Essence of Linear Algebra, chapters 1, 2 and 9; transcripts pasted below
Resume from: status.md pasted below
Prerequisites: basic Python <comfortable or not>; NumPy <comfortable or not>
Notes: first session, also a test of this whole process
```

**Step 14. Answer the diagnostic.** Claude opens with three questions. Answer them without looking anything up.

**Step 15. Work through the lesson.** Claude teaches one step at a time and asks you to predict and to check. Answer each one. For the experiments, create `01-foundations/mathematics/linear-algebra/01-vectors.ipynb` in VS Code, pick the `.venv` kernel, and write your prediction in a Markdown cell before running each code cell. If you lose the thread, send the video timestamp and the sentence where you lost it.

**Step 16. End the session.** After the unit is done, or after one to two hours, type exactly: `End the session: return the files.`

**Step 17. Close out.** Follow “End a session” below.

**Step 18. Run the resume test.** Open a fresh chat. Paste the tutor prompt, an opener with `Resume from: status.md pasted below`, and the new `status.md`. Ask: “Using only these files, what was covered, what is still unclear and what comes next?” If the answer matches what you remember, the process works.

The pilot passes when all of these hold:

- `status.md` is complete, including actual hours and the source check.
- Every evidence link in it points to a file that exists in the repository.
- The resume test answer matches your memory of the session.
- The branch merges to `main` with no conflicts, and the committed notebook shows no outputs.

## Start a session

Every session is one chat, one topic, one mode. Pick the case that fits.

### Case 1. Start a new topic

1. **Pick the topic** from the study map. Note its track, folder path, primary source and estimated hours.
2. **Make the branch.**

```bash
cd ~/ai-engineering-labs
git switch main && git pull
git switch -c topic-<name>       # for example topic-embeddings
```

3. **Create the topic folder and its status file.**

```bash
mkdir -p <folder path>            # for example 02-ml-fundamentals/classical-ml/regression
cp 00-learning-system/templates/status.md <folder path>/status.md
code <folder path>/status.md
```

Fill in the facts from the study map: track and folder, primary source and its status, target level, estimated hours, prerequisites. Leave Covered, Still unclear and Evidence links empty.

4. **Collect the source text outside the repository.** For a video, copy its transcript (Show transcript under the video description). For a book or paper, copy the chapters or sections you will use. Save to `~/study-sources/<topic>.txt`. The session cannot watch videos, so it works only from the text you paste.
5. **Fill in the opener.** Copy `00-learning-system/templates/opener.md`, set `Mode: LEARN`, and fill the other fields. Use `Resume from: none (new topic)` only if the status file is empty; otherwise write `status.md pasted below`.
6. **Open a new chat.** Paste, in this order: `tutor-prompt.md`, the opener, `status.md`, then the source text.
7. **Answer the three diagnostic questions** without looking anything up. If you answer two or more correctly, the session skips the basics.
8. **Work through the unit.** Answer each prediction and check question before reading on.

### Case 2. Continue a topic you started earlier

1. **Switch to the topic branch and bring in changes from main.**

```bash
cd ~/ai-engineering-labs
git switch topic-<name>
git merge main
```

If the branch was already merged and deleted, create it again with `git switch -c topic-<name>`.

2. **Open the topic’s `status.md`** and read Next step and Still unclear. They tell you where you stopped.
3. **Collect the source text** for the next part, as in Case 1 step 4.
4. **Fill in the opener** with `Mode: LEARN` and `Resume from: status.md pasted below`.
5. **Open a new chat** and paste the tutor prompt, the opener, the current `status.md` and the source text. The session reads the status file, summarises where you are in two or three lines, and continues from Next step.

### Case 3. Go deeper on a topic (DEEPEN)

Use this when a topic is understood but you need more depth: a harder exercise, a second source, or a weak spot flagged in Still unclear.

1. Follow Case 2 steps 1 and 2.
2. In the opener set `Mode: DEEPEN` and, in Notes, say exactly what to deepen (for example “matrix multiplication as transformations; I could not explain it in the last session”).
3. Paste the tutor prompt, the opener and the current `status.md`, plus the extra source text if you have one.
4. The session raises the depth of exercises, asks for explain-back and records any level change as evidence in `status.md`.

### Rules that apply to every start

- Never run two sessions on the same topic at the same time.
- Keep at most two topics active until the pilot passes and the first Consolidate has run; after that, at most three.
- A session edits only its own topic folder. Shared files (the index and the resource catalogue) change only in Consolidate.

## End a session

Do this every time, even if you stop early.

1. **Ask for the files.** In the chat, type exactly: `End the session: return the files.`
2. **Check what comes back.** You should get four things: the updated `status.md`, the updated `notes.md`, any notebooks, and a short summary. Each file is in a code block headed by its repository path. If one is missing, ask for it by name.
3. **Save each file at the path in its heading.** Open the file in VS Code, paste, save. Keep the notebook only if it runs.
4. **Run the notebooks cleanly.** In each notebook choose Restart kernel, then Run All. It should finish with no errors.
5. **Review what changed.**

```bash
cd ~/ai-engineering-labs
git status
git diff
```

Only files in this topic’s folder should appear. Notebook diffs should show no outputs (the nbstripout filter removes them when you commit).

6. **Commit one unit.**

```bash
git add <topic folder>
git diff --staged | grep '^+' | grep -n -i -E 'api[_-]?key|secret|token|bearer |sk-[A-Za-z0-9]|BEGIN [A-Z ]*PRIVATE KEY'
git commit -m "<topic>: <unit> (target L2)"
```

`git add` stages new files too, so the scan sees them. No output is the good result. If a line matches, read it; if it is a real secret, unstage with `git restore --staged <file>`, remove it and rotate the key.

7. **Merge and push when the topic reaches a stopping point** (a finished unit or the end of the topic):

```bash
git switch main && git merge topic-<name> && git push
```

If you will continue tomorrow, you can instead push the topic branch: `git push -u origin topic-<name>`.

8. **Check hours.** Open `status.md` and make sure Hours shows the actual time spent. Correct it if the session guessed.
9. **Check the state.** The session may propose Understood or Practised. Change it yourself if you disagree. If a prerequisite gap check failed, set that prerequisite topic to Needs revision.

## Consolidate

Consolidate is the only mode that touches shared files: the learning index, the resource catalogue and the reviews. Budget about 1 hour a week; it is counted in the hours total of the topic map. Run it after about three topic sessions, once a week, or when a 7-day or 30-day review is due, whichever comes first.

1. **Make a branch.**

```bash
cd ~/ai-engineering-labs
git switch main && git pull
git switch -c consolidate-$(date +%F)
```

2. **Gather the inputs.** Copy the text of every `status.md` you changed since the last Consolidate, plus `00-learning-system/learning-index.md` and `00-learning-system/resource-catalogue.md` if they exist. The first time, they do not exist yet; tell the session to create them.
3. **Fill in the opener.**

```text
Mode: CONSOLIDATE
Topic: all active topics
Folder: 00-learning-system
Source: none
Resume from: status files and shared files pasted below
Prerequisites: none
Notes: merge shared updates; rebuild the index; reviews due: <list>; L4 explain-back for <topic> if due
```

4. **Open a new chat** and paste the tutor prompt, the opener, then the status files and shared files.
5. **Work through the tasks.** The session merges each topic’s Shared updates into the index and catalogue, lists reviews due, and asks you review questions (for L3 and L4 topics at about 7 and 30 days). Answer without looking at notes. For an L4 topic it asks you to explain a design decision out loud in writing.
6. **End the session** with `End the session: return the files.` Save every returned file at its path, including updated `status.md` files.
7. **Commit and merge.**

```bash
git add -A
git diff --staged | grep '^+' | grep -n -i -E 'api[_-]?key|secret|token|bearer |sk-[A-Za-z0-9]|BEGIN [A-Z ]*PRIVATE KEY'
git commit -m "Consolidate $(date +%F)"
git switch main && git merge consolidate-$(date +%F) && git push
```

## When something goes wrong

| Situation | What to do |
| --- | --- |
| You are lost in a video or lesson | Send the timestamp and the sentence where you lost the thread. The session names the missing prerequisite, gives a bridge of about 10 minutes, then resumes. Write it under Still unclear in `status.md`. |
| A prerequisite is weak | Ask for a gap check. The session reports the result in Shared updates; you set that prerequisite topic to Needs revision, then run it in DEEPEN mode. |
| The source is paid or restricted | Continue with the free part, log the cost in `status.md`, and never let cost block the topic. |
| The chat hits a length limit | Type `End the session: return the files.` early, save the files, and start a new chat with `Resume from: status.md pasted below`. |
| The session says it watched a video | Reply: “Work from the pasted transcript only and say what you could not see.” |
| You committed a secret | Rotate or revoke the key first. Deleting the file later does not remove it from Git history. Then clean up. |
| You use a new machine | `git clone` the repository, run `uv sync`, run `uv tool install nbstripout`, then `nbstripout --install --attributes .gitattributes`. |
| The plan changes | Add or drop the topic in the study map, create or archive its folder, and tell the next Consolidate session. |
| A notebook shows outputs in a diff | Run `nbstripout --status` in the repository. If the filter is not active, repeat the nbstripout install step. |
| A session edits files outside its topic | Do not commit those changes; restore them with `git restore <path>` and tell the session to stay in its folder. |
