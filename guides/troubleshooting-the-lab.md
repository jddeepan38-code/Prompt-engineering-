# Troubleshooting the lab

Problems with the model itself (keys, limits, models not found) are in `model-errors.md`. This page covers
`run_lab.py`, the prompt files and the results.

| What you see | Why | What to do |
|---|---|---|
| `Prompt file problem: ... has no "### user" section` | The prompt is not under a `### user` heading, or the heading has extra text after it. | Put `### user` alone on its line, with the prompt below it. See `templates/prompt-file.md`. |
| `... has no {{input}} placeholder` | The model would never see the test input. | Write `{{input}}` (two curly brackets each side) where the text should go. |
| `unknown setting` | The `settings:` line has a name the script does not know. | Allowed: `json_mode`, `temperature`, `max_tokens`. Example: `settings: json_mode=true` |
| `No prompts/extract/v4.md` | The version name in `--versions` does not match a file. | Use the file name without `.md`, for example `--versions v4`. |
| `Done: 0 new outputs, 15 reused` | Every output for these versions is already saved, and the prompt files have not changed. | That is the cache working. Use `--fresh` to ask the model again (for example after changing settings in `.env`). |
| `the prompt file changed since the last run, so its old outputs are replaced` | You edited a version you had already run. | Fine while you are still drafting it. Once a version has been scored, leave it alone and make a new version instead. |
| The run stops with `limit (429)` half-way | The free tier's per-minute or daily limit. | Outputs made so far are saved. Run the same command later; it continues where it stopped. Raise `--pause` (for example `--pause 8`) to go slower. |
| Every output says `[offline practice stand-in]` or the summary says PRACTICE RUN | `LLM_PROVIDER` is `offline` or not set. | Set a real provider in `.env` (see `start-with-a-free-model.md`) and run again. Delete `results/outputs/` from the stand-in first if you want a clean table. |
| The extract job fails `json_only` but passes `schema` | The JSON is wrapped in fences or has a sentence around it. | Ask for "the JSON object only, no code fences", and add `settings: json_mode=true`. |
| `json_mode` seems to do nothing | LM Studio and some OpenAI-style servers do not take this setting from the script. | Rely on the prompt wording there, and check the `json_only` column. |
| `--blind` says the sheet is still there | You have not run `--unblind` on the last sheet yet. | Finish scoring, save as CSV, run `--unblind`. |
| `--unblind` says some rows need numbers | A score is missing, not a number, or out of range (correct and faithful 0 to 2, format and tone 0 to 1). | Fix those rows and run `--unblind` again. Rows you already scored are kept. |
| Excel shows the outputs in one column, or `â‚¹` | Excel opened the CSV with the wrong settings. | In Excel use **Data > From Text/CSV**, choose UTF-8 and comma. Google Sheets and LibreOffice open it correctly. When saving from Excel, choose **CSV UTF-8**. |
| The summary has no human scores | `results/human-scores.csv` is missing or empty. | Do the blind scoring (`--blind`, score, `--unblind`). |
| Tests fail after you changed `run_lab.py` | A check now behaves differently. | Read the failing test's name: it says what behaviour broke. Fix the code, or update the test if you changed the rule on purpose and say so in your README. |

## Checking that everything still works

```
python -m unittest discover -s tests -v
python run_lab.py --report
```

The first runs the tests (no key needed). The second rebuilds `results/summary.md` from the saved outputs without
calling any model.
