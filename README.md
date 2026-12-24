# Prompt Engineering Lab

**EdVyro Generative AI - Task 1**

A beginner-friendly project pack for designing, testing, and improving prompts for generative AI. It combines practical guides with a Python-based lab so prompt changes can be evaluated against fixed examples instead of relying on a single successful response.

## Project goals

- Write prompts with clear instructions and predictable output formats.
- Improve prompts in small, documented iterations.
- Test each version on the same inputs and compare its results.
- Combine automatic checks with human review.
- Compare prompt performance across models and document limitations.

## The three lab tasks

| Task | Goal |
| --- | --- |
| Summarise a campus notice | Produce a concise summary while preserving important facts. |
| Extract lost-and-found details | Convert an informal message into structured JSON. |
| Write a polite email | Draft a short email using the facts and tone provided. |

Each task has five fixed test inputs and multiple prompt versions. The lab checks formatting and expected details; human review is needed to judge meaning, usefulness, and tone.

## What is included

- [`prompt-lab/`](./prompt-lab/): prompt versions, test data, Python runner, tests, saved outputs, and result reports.
- [`guides/`](./guides/): tutorials on prompt patterns, model behavior, model setup, evaluation, comparison, and troubleshooting.
- [`examples/example-iteration.md`](./examples/example-iteration.md): a worked example of improving a prompt over several versions.
- [`templates/prompt-file.md`](./templates/prompt-file.md): a template for writing and documenting prompts.
- [`diagrams/prompt-lab-loop.svg`](./diagrams/prompt-lab-loop.svg): a visual overview of the experiment loop.
- [`prompt-lab-record.xlsx`](./prompt-lab-record.xlsx): a workbook for recording runs, scores, and decisions.
- [`START-HERE.html`](./START-HERE.html): the project-pack overview and suggested starting path.
- [`checklist.md`](./checklist.md) and [`how-to-submit.md`](./how-to-submit.md): preparation and submission guidance.

## Getting started

### Requirements

- Python 3.9 or newer.
- A model provider or local model server for real model runs. The lab's tests can run without an API key.
- The lab uses the Python standard library; no package installation is required.

### Run the lab

From the project directory:

```bash
cd prompt-lab
python -m unittest discover -s tests
```

To run the lab with a model, copy `.env.example` to `.env`, configure the provider settings in `.env`, and check the setup:

```bash
cp .env.example .env
python -m aikit
python run_lab.py
```

To rebuild the report from saved outputs:

```bash
python run_lab.py --report
```

Model runs may use provider resources or incur charges; check the provider's terms and limits before running them.

## Guides

- [Start with a free model](./guides/start-with-a-free-model.md)
- [How a model reads your prompt](./guides/how-a-model-reads-your-prompt.md)
- [Prompt patterns](./guides/prompt-patterns.md)
- [Test prompts like code](./guides/test-prompts-like-code.md)
- [Compare two models](./guides/compare-two-models.md)
- [The three lab tasks](./guides/the-three-jobs.md)
- [Model errors](./guides/model-errors.md)
- [Troubleshooting the lab](./guides/troubleshooting-the-lab.md)

## Results and interpretation

Saved outputs and the generated report are in [`prompt-lab/results/`](./prompt-lab/results/). Review the underlying outputs as well as the scores: automated checks can catch format and fact errors, but cannot fully assess whether a response is sensible, clear, or appropriately toned. Record conclusions, model comparisons, and limitations in the lab write-up and workbook before treating the results as final.

## Security and responsible use

- Never commit API keys or other credentials. Keep them in the ignored `.env` file; `.env.example` contains configuration guidance only.
- The supplied examples are fictional. Do not send personal information, passwords, or private documents to a model.
- Review model outputs before relying on them; a passing automated check does not guarantee a correct or appropriate response.

## Submission

See [`how-to-submit.md`](./how-to-submit.md) for the required deliverables and final checks.
