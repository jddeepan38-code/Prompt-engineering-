# How to submit Task 1

You submit **one link**: a public GitHub repository (recommended) or a Google Doc that anyone with the link can view.

## Option A: a GitHub repository (recommended)

1. Make the `prompt-lab/` folder your repository. Put the workbook in it as `docs/prompt-lab-record.xlsx`.
2. Before the first commit, check that `.env` will not be committed: run `git status` and make sure `.env` is not in
   the list. (`.gitignore` already lists it.)
3. Commit and push: `prompts/` (every version), `data/jobs.json`, `results/` (outputs, `summary.md`,
   `human-scores.csv`), `README.md` (filled in), `docs/prompt-lab-record.xlsx`, the code and the tests.
4. Make the repository public and open the link in a private browser window to check that it works without signing in.
5. Submit the repository link.

## Option B: a Google Doc

Use this only if you cannot use GitHub. The Doc must contain:

1. Every prompt version for each job, with its "what changed and why" notes.
2. The five test inputs per job (you may link to `data/jobs.json` in a shared Drive folder instead).
3. The outputs: for each version, at least the outputs for all five inputs. Put the full `results/` folder in a shared
   Drive folder and link it.
4. The results tables from `results/summary.md`, with your human scores, and the winner for each job.
5. The second-model comparison.
6. The workbook, shared from Drive (view access).

Share: **Share > General access > Anyone with the link > Viewer**. Check the link in a private window.

## What the reviewer checks

| Area | What they look for |
|---|---|
| Versions | At least three versions per job, one main change each, with a reason based on the previous version's results |
| Evidence | Outputs for every version and input from a real model (not the practice stand-in); the summary rebuilds from them |
| Scoring | Human scores for every output of the three main versions, and a results table per job with a justified winner |
| Second model | The winning prompts run on a different model, with an honest comparison |
| Write-up | README sections filled in, decisions on unclear cases explained, limits stated |
| Safety | No key anywhere in the repository or its history; no personal data sent to a model |

## Before you submit

- [ ] `python -m unittest discover -s tests` passes.
- [ ] `python run_lab.py --report` runs and `results/summary.md` has no PRACTICE RUN line.
- [ ] The workbook's **Summary** sheet says **Ready: Yes**.
- [ ] Search your repository for `API_KEY=` followed by anything: only `.env.example` may contain the name, with no
      value after it.
