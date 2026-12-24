# Prompt engineering lab

Status: prompts v1 to v3 are written. No real-model runs or human scores yet.

Three jobs (summarise a notice, extract JSON from a message, write a polite email), each tested with several prompt
versions on five fixed inputs, scored automatically and by hand, and compared across two models.

## How to run it

```
python -m unittest discover -s tests          # the tests (no key needed)
copy .env.example .env                         # Windows; on macOS or Linux: cp .env.example .env
python -m aikit                                # choose a model in .env first; this checks the set-up
python run_lab.py                              # runs every prompt version on every input
python run_lab.py --report                     # rebuilds results/summary.md from the saved outputs
```

**TO FILL IN after running on a real model.** Python version, models and settings.

## Results

**TO FILL IN after running on a real model.** Paste the tables from `results/summary.md` and name each winner using the human scores.

### Summarise

**TO FILL IN after running on a real model.**

### Extract

**TO FILL IN after running on a real model.**

### Email

**TO FILL IN after running on a real model.**

## What changed in each version, and why

These reasons are what each change is meant to fix. Check them against your results.

| Job | v1 to v2 | v2 to v3 |
|---|---|---|
| Summarise | Added bullet, word and number rules | Added the reader and an order of importance |
| Extract | Named the fields, formats and unclear-case rules; JSON mode | Added one worked example |
| Email | Added layout, 150-word limit and sign-off | Added rules against invented details and for tone |

## Second model

**TO FILL IN after running on a real model.** Run each winner on a second model.

## Decisions and disagreements

- The item name has no colour or brand.
- For a time range, use the start time.
- Anything offered in return, including food, counts as a reward.
- A weekday with no date, or "evening" with no time, is null.
- A help desk with no room code gives a null contact room.
- E4: "red" describes the keychain, not the keys. The data accepts either red or null.

## Limits

There are only five inputs per job, one or two models and one scorer, so a small score difference may be chance. The automatic checks cannot judge meaning or tone.

## Files

- `prompts/<job>/vN.md`: every version, with notes on what changed
- `data/jobs.json`: the jobs, the five inputs each, and the expected answers
- `results/outputs/`: every output, with its automatic checks
- `results/summary.md`: the tables
- `results/human-scores.csv`: the rubric scores
- `docs/prompt-lab-record.xlsx`: the workbook
