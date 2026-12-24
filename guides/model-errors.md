# When the model call fails

Every script in this pack reports model problems in one line that starts with the kind of problem. Find the kind
below. Run `python -m aikit` after each fix: it sends one tiny request and shows whether the set-up works.

| What you see | What it means | What to do |
|---|---|---|
| `setup`: `GEMINI_API_KEY is not set` (or `GROQ_API_KEY`) | The script could not find the key. | Check that `.env` is in the folder you run the command from (or one of the three folders above it), that the line has no spaces around `=`, and that the file is called `.env`, not `.env.txt`. In Windows File Explorer, turn on **View > File name extensions** to see the real name. |
| `setup`: `LLM_PROVIDER "..." is not one of ...` | A typing mistake in `.env`. | Use one of `offline`, `gemini`, `groq`, `ollama`, `lmstudio`, `openai`. |
| `auth` (401 or 403) | The key was refused. | Copy the key again with no spaces or quotes around it. If it still fails, delete it on the provider's page and make a new one. |
| `not_found` (404) | The model name is wrong or the model was retired. | Check the name on the provider's models page and fix `LLM_MODEL`. For Ollama, run `ollama list` and copy the name exactly. |
| `limit` (429) | You used up the free requests for now. | Wait a minute for a per-minute limit, or until the next day for a daily one. Saved outputs are kept, so you can run the same command again later. Or switch provider in `.env`. |
| `bad_request` (400) | The request was refused, often because it was too long or used a setting the model does not accept. | Read the message after "The server said". Shorten the input, or remove the setting from your prompt file. |
| `bad_request`: `used up its output tokens before answering` | A reasoning model (such as gpt-oss on Groq) spent its whole token budget thinking. | Set `LLM_REASONING_EFFORT=low` in `.env` (`none` in LM Studio), or raise `LLM_MAX_TOKENS` (for example to 4096). |
| `blocked` | The provider's safety filter stopped the request or the answer. | Look at the input: is anything in it that could look harmful out of context? Rephrase. Count it as a failed output in your results, do not hide it. |
| `network`: `Could not reach http://localhost:11434` | Ollama is not running. | Open the Ollama app (or run `ollama serve`), then try again. |
| `network`: `Could not reach http://localhost:1234/v1` | LM Studio's server is not started. | In LM Studio, open the **Developer** tab and start the server, or run `lms server start`. Load a model too. |
| `network`: `did not answer within 90 seconds` | A large model on your computer, a model that thinks before it answers, or a slow network. | Raise `LLM_TIMEOUT` (for example to 300). For a model that thinks first, set `LLM_REASONING_EFFORT=none` in LM Studio (`low` on Groq), or use a smaller model. |
| `network`: anything else | No internet, a firewall, or a college network that blocks the address. | Try another network (a phone hotspot), or use Ollama or LM Studio, which need no internet. |
| `server` (500 to 504) | A problem on the provider's side. | The scripts already try again twice. Wait a few minutes. |

## Other problems

- **`python` is not recognised (Windows).** Use `py` instead of `python`, or reinstall Python with **Add python.exe to
  PATH** ticked.
- **Strange characters such as `â‚¹` instead of the rupee sign.** The files are UTF-8. Open them in VS Code, or in
  Excel use **Data > From Text/CSV** and choose UTF-8.
- **The answer is in another language, or cut off.** Cut off: raise `LLM_MAX_TOKENS`. Wrong language: say the language
  in the prompt ("Answer in English").
- **Answers change every run.** That is normal: models pick words with some randomness. Test with several inputs and,
  where it matters, repeat runs (Task 1 has `--repeat`).
