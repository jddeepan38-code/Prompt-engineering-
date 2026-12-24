# Start with a free model

You do not need to pay anything for this task. Pick one of the free options below, put its settings in a `.env` file,
and test the connection with one command: `python -m aikit`. Free limits and model names change often: the details here were checked on
7 December 2026, so look at the provider's own page if something does not match.

## The options

| Option | What you need | Good for | Watch out for |
|---|---|---|---|
| **Gemini API free tier** (Google AI Studio) | A Google account and an API key | Fast, strong answers; the easiest start | The free tier has request limits per minute and per day, and Google may use free-tier prompts to improve its products. Never send personal data. |
| **Groq free plan** | A Groq account and an API key | Very fast open models (for example `openai/gpt-oss-20b`) | The gpt-oss models "think" before answering, which uses output tokens. Limits per minute and per day. |
| **Ollama** on your computer | About 8 GB of RAM for a small model, a few GB of disk | Private, works offline, no limits except your computer's speed | Slower on a laptop without a graphics card. Small models make more mistakes. |
| **LM Studio** on your computer | The same as Ollama | A desktop app with a model browser and a local server | Start its server before you run the code. |

Hugging Face hosts most of the open models that Ollama and LM Studio download. Its hosted Inference Providers no longer
include free monthly credits for free accounts, so run Hugging Face models locally instead.

**Practice stand-in.** `LLM_PROVIDER=offline` uses a stand-in that follows a few simple rules. It is **not an AI**. It
only lets you check that the code runs before you have a key. Every result you score or report must come from a real
model; the scripts label stand-in output as a practice run.

## Set up Gemini (about 5 minutes)

1. Open <https://aistudio.google.com/apikey>, sign in, and choose **Create API key**.
2. Copy `.env.example` to `.env` in the repository folder (the same folder as the scripts).
3. In `.env`, set:
   ```
   LLM_PROVIDER=gemini
   LLM_MODEL=gemini-3.5-flash-lite
   GEMINI_API_KEY=paste-your-key-here
   ```
4. In a terminal in that folder, run `python -m aikit`. You should see the model name and a short reply.

Leave the temperature alone on Gemini 3 models: Google recommends their default of 1.0, and lower values can make them
repeat themselves. If a model name stops working, open the models page at <https://ai.google.dev/gemini-api/docs/models>
and pick a current Flash-Lite or Flash model. Your limits are shown in AI Studio.

## Set up Groq (about 5 minutes)

1. Open <https://console.groq.com/keys>, sign in, and create a key.
2. In `.env`, set:
   ```
   LLM_PROVIDER=groq
   LLM_MODEL=openai/gpt-oss-20b
   GROQ_API_KEY=paste-your-key-here
   LLM_REASONING_EFFORT=low
   ```
3. Run `python -m aikit`.

`LLM_REASONING_EFFORT=low` makes the gpt-oss models think less before answering: faster, cheaper on your limits, and
plenty for these jobs. If you ever get an empty reply, raise `LLM_MAX_TOKENS` (for example to 4096). Your limits are at
<https://console.groq.com/settings/limits>.

## Set up Ollama (15 to 30 minutes, mostly the download)

1. Install Ollama from <https://ollama.com> and open it once.
2. In a terminal, download a small model, for example `ollama pull llama3.2:3b` (about 2 GB). `ollama list` shows the
   exact names you have.
3. In `.env`, set:
   ```
   LLM_PROVIDER=ollama
   LLM_MODEL=llama3.2:3b
   ```
4. Run `python -m aikit`. The first answer is slow while the model loads.

## Set up LM Studio

1. Install LM Studio from <https://lmstudio.ai>, download a small instruct model in the app, and load it.
2. Start the local server: the **Developer** tab, or `lms server start` in a terminal. It listens on
   `http://localhost:1234/v1`.
3. In `.env`, set `LLM_PROVIDER=lmstudio` and `LLM_MODEL=` the model's identifier (shown in the app, or by `lms ls`).
4. Run `python -m aikit`.

Some models think before they answer (Qwen 3.5, for example): on a laptop that can take minutes per reply. Add
`LLM_REASONING_EFFORT=none` to `.env` to turn the thinking off. On a test PC this took a short reply from 15 seconds to 2.

## Keep the key safe

- The key goes **only** in `.env`. Never in the code, a notebook, a screenshot, a commit or a chat message.
- `.env` is listed in `.gitignore`. Before every commit, run `git status` and make sure `.env` is not listed.
- If a key leaks (pushed to GitHub, shown in a screenshot), delete it on the provider's page at once and make a new one.
  Deleting the file from the repository is not enough: the old commit still has it.
- The scripts never print the key. If you write your own code, do not print it either.

## What you must never send to a model

Personal information (names, phone numbers, addresses, ID numbers, marks), passwords, and private documents. Everything
in this pack is fictional, so it is safe to send. Free tiers may keep and read what you send.
