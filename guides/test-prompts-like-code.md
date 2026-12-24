# Test prompts like code

A prompt is a small program written in English. Like code, it needs fixed test inputs, versions, automatic checks and
a person who looks at the results. This lab gives you all four. This guide explains how to use them well.

## The loop

1. **Write a version** in `prompts/<job>/vN.md`. At the top, write what changed and why (one or two lines).
2. **Run it** on all five inputs: `python run_lab.py --job <job> --versions vN`.
3. **Read the automatic checks** in `results/summary.md` (the table, and "What still fails").
4. **Read the outputs themselves**: `python run_lab.py --show <job> vN <input>`. The checks miss things.
5. **Change one thing** that the failures point to, and save it as the next version. Do not edit a version you have
   already run: make a new file. The old file and its outputs are your evidence of what did not work.
6. When you have at least three versions per job, **score the outputs blind** (below) and pick the winner.

## Why five inputs, and why these five

One input tells you almost nothing: a prompt that works on the easy case often fails on the awkward one. Each job's
five inputs in `data/jobs.json` include easy cases and traps (a missing date, a reward that is not money, a notice
full of numbers). Do not edit the inputs to make a prompt pass. If you think an expected answer is wrong, say so in
your README and explain why.

## Change one thing at a time

If v2 adds a role, an example and a format rule at once and the score goes up, you do not know which change helped,
and you may be carrying two useless lines into every later version. One change per version is slower to write and
much faster to learn from. Two small, related changes are fine if you say so in the notes.

## What the automatic checks can and cannot tell you

| Job | Checks | What they cannot see |
|---|---|---|
| Summarise | only bullets, at most 3; 20 words or fewer each; the key dates, times and amounts kept; no number that is not in the notice | Whether the bullets pick the facts that matter, or read well |
| Extract | the reply is JSON only; it fits the schema; each field compared with the expected answer (half a point for a close answer) | Whether a "close" answer is acceptable for an app |
| Email | subject line; greeting; 150 words or fewer; key facts kept; no placeholders; signed by the sender | Tone, politeness, whether a person would send it |

The checks accept a fact written another way when it keeps the same value: `9:00 am`, `9 a.m.` and `09:00` all
count, and so do `35 rupees`, `Rs. 35` and `₹35`. `six books` does not count for `6 books`, because the task says to keep
numbers exactly as written.

> Try this: run the email job on the practice stand-in with a prompt that asks for a subject, a sign-off with the
> sender's name and a 150-word limit. It can pass every automatic check with an email that starts "Ask: an update..."
> and that nobody would send. Checks catch format problems. People judge meaning and tone.

## Score with the rubric, without knowing the version

Each output gets up to 6 points:

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| **Correct**: does the job | Wrong or missing | Partly right | Right |
| **Faithful**: nothing invented, nothing important dropped | Invents or changes a fact | Drops something that matters | Every fact true and kept |
| **Format**: exactly what was asked | Wrong format | Right format | (1 is the maximum) |
| **Tone**: polite, clear, safe | Rude, odd or unsafe | Fine | (1 is the maximum) |

People give better scores to the version they expect to win. Blind scoring stops that:

1. `python run_lab.py --blind` writes `results/blind-scoring.csv`: every output with a code (B001, B002...) in a
   random order, without the version or model.
2. Open it in Excel, Google Sheets or LibreOffice. Fill in `correct`, `faithful`, `format` and `tone` for each row.
   Add a note when you take points away. Save it as CSV.
3. `python run_lab.py --unblind` matches the codes back to versions, saves `results/human-scores.csv` and adds the
   averages to `results/summary.md`.

Scoring 45 outputs takes about an hour. If a classmate scores the same file too, compare your scores: where you
disagree by 2 or more points, your rubric needs a clearer rule.

## Variation: run it again

The same prompt can give different outputs. Before you call a winner, run the two best versions with `--repeat 3`.
If v3 beats v2 on one run but not on the next, the difference is noise, not a better prompt. The summary reports how
many inputs gave different outputs across repeats.

## Picking the winner

Pick the version with the best human score, and use the automatic score and the failures to explain why. A good
results table shows, per job: each version, its automatic score, its human score, and one sentence on what changed.
A winner that is only 1 or 2 points ahead on 5 inputs is a weak win: say so.

## Keep the evidence

Commit `prompts/` (every version), `results/outputs/` (every output), `results/summary.md` and
`results/human-scores.csv`. A reviewer must be able to see that the numbers in your table came from real runs.
`python run_lab.py --report` rebuilds the summary from the saved outputs without calling the model, so anyone can
check it.
