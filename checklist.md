# Task 1 checklist: prompt engineering lab

## Set-up

- [ ] The tests pass: python -m unittest discover -s tests
- [ ] A real model is set in .env, and python -m aikit shows its reply
- [ ] .env is not in git status, and no key is in any file or commit

## Prompts

- [ ] At least three versions per job (v1 plus two improvements)
- [ ] Each version has notes: what changed and why, based on the last results
- [ ] No version was edited after it was scored

## Runs and scores

- [ ] Every version run on all five inputs, on a real model
- [ ] Blind scores for all outputs of the three main versions (45 outputs)
- [ ] results/summary.md rebuilt with --report, with no PRACTICE RUN line

## Second model

- [ ] Each job's winning version run on a second model
- [ ] Those 15 outputs scored blind too
- [ ] The comparison written up in the README and the workbook

## Write-up

- [ ] README: every italic line replaced
- [ ] Workbook Summary says Ready: Yes
- [ ] The repository or Doc opens in a private window without signing in
