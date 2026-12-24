# How a model reads your prompt

Five facts explain most of what you will see in this lab. Knowing them turns "the AI is being weird" into a
problem you can fix.

## 1. It only knows what is in the request

The model does not see your screen, your goal, the rubric or the other test inputs. It sees the messages that
`run_lab.py` sends, and nothing else. If your prompt says "Summarise this", the model has to guess the length, the
reader, the format and what matters. It guesses something reasonable for an average reader, which is rarely what you
wanted.

> A useful test: hand your prompt and one input to a classmate who has not read the task. Whatever they would have to
> ask you ("how long?", "bullets or a paragraph?", "what if there is no date?") is missing from the prompt.

## 2. It writes one piece of text at a time, each piece chosen from likely next pieces

The model reads all the text so far and picks a likely next piece (a token: a short word or part of a word), then
the next, and so on. Two consequences:

- **Format follows from the start.** If the reply starts with "Sure! Here is a summary:", the rest will be a chatty
  summary. Asking for "only the bullets" or "only the JSON" stops that opening.
- **Some randomness is normal.** The same prompt can give slightly different answers. The `temperature` setting
  controls how adventurous the choices are. Many current models are tuned to work best at their default, so change it
  only if a guide for your model says so, and test the effect.

## 3. System and user messages do different jobs

| Message | What to put in it | Example |
|---|---|---|
| `### system` | Who the model is writing as, for whom, and rules that hold for every input | "You write short, polite emails for college students." |
| `### user` | The job for this input, and the input itself | "Write an email from these details: ..." |
| `### assistant` (optional) | An example answer, after an example `### user` message | Shows the exact format you want |

The system message is optional. Rules in it tend to be followed for the whole conversation, which matters more in a
chatbot (Task 2) than in a single request.

## 4. Length is counted in tokens, and tokens are limited

A token is roughly three quarters of an English word; Indian names, numbers and other scripts often take more tokens.
Every request has a limit on the input and on the reply (`LLM_MAX_TOKENS`). Free tiers also limit tokens per minute
or per day. Longer prompts are not better prompts: each extra sentence should earn its place in your test results.

## 5. It is trained to be helpful, and that causes trouble

Models try to give an answer even when the input does not have one. Ask for a lost item's date when the message says
"Monday evening" and many models will invent a date. Ask for an email without the sender's name and you get
`[Your Name]`. The fix is to say what to do when information is missing ("use null", "sign with the name in From").

## What this means for the lab

1. Say the job, the reader and the format in numbers ("at most 3 bullets, 20 words or fewer each").
2. Mark clearly where the input starts and ends (tags such as `<notice> ... </notice>`), so the model does not treat
   words in the input as instructions.
3. Say what to do when something is missing or unclear.
4. Show one example when the format is strict.
5. Then test: the five inputs and the checks will tell you which of these actually helped with your model.
