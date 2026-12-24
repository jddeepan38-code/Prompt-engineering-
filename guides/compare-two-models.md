# Compare two models

Step 4 of the task: run your best prompts on a second model and compare. The question is practical: if this prompt
went into an app, would it still work if the app switched models next month?

## Pick the second model

Pick a model from a different family or a different size, so the comparison means something:

| If your first model was | Good second choices |
|---|---|
| Gemini Flash-Lite | Groq `openai/gpt-oss-20b`, or a small local model in Ollama |
| Groq gpt-oss | Gemini Flash-Lite, or a local model |
| A local model | Gemini Flash-Lite or Groq gpt-oss |

Put the second provider's key in the same `.env` (both keys can live there). `LLM_PROVIDER` stays your first model;
the `--model` option picks the second one for a single run.

## Run it

Use each job's winning version (it may be a different version number per job):

```
python run_lab.py --job summarise --versions v3 --model groq:openai/gpt-oss-20b
python run_lab.py --job extract --versions v4 --model groq:openai/gpt-oss-20b
python run_lab.py --job email --versions v3 --model groq:openai/gpt-oss-20b
```

For Ollama, the model name has its own colon, which is fine: `--model ollama:llama3.2:3b`.

The outputs are saved next to the first model's, and `results/summary.md` shows both models in each job's table.
Then run `python run_lab.py --blind` again (after `--unblind` for the first batch, and moving the old file aside) to
score the new outputs.

## Keep it fair

- Same prompt file, same five inputs, same settings line.
- Do not tune the prompt for the second model before the first comparison run. If you then improve it for the second
  model, save it as a new version and report both runs.
- Run both models at about the same time of day if you record speed: free services slow down when busy.

## What to compare

| Measure | Where it comes from |
|---|---|
| Automatic score and each check | `results/summary.md` |
| Human score (of 6) | Your blind scores |
| Output tokens | `results/summary.md` (a reasoning model also uses tokens you do not see) |
| Seconds per output | `results/summary.md` |
| Failures | "What still fails" in the summary, and the outputs themselves |

## Write it up

In the workbook's **Model comparison** sheet and in your README, answer:

1. Did the winning prompt still win on the second model? Which job transferred worst?
2. What kind of mistake did each model make? (For example: one model kept adding an introduction line, the other
   changed `9:00 am` to `9 am`.)
3. Which model would you choose for each job, and why: quality, speed, limits, privacy or cost?
4. What would you change in the prompt so it works on both?

A small model failing the extraction job is a useful finding, not a bad result. Report it honestly.
