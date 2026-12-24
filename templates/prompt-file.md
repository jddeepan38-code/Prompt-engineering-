# How a prompt file is laid out

Copy this layout for every new version: `prompts/<job>/v2.md`, `prompts/<job>/v3.md` and so on. Everything above the
first `###` heading is your notes; the script does not send it.

```
# Extract: v2

What changed from v1: named the seven fields and asked for JSON only.
Why: v1 replied in sentences, so code could not read it (json_only 0/5).

settings: json_mode=true

### system
(Optional.) Who the model writes as, for whom, and rules for every input.

### user
The job, the rules, the format, and the input:

<message>
{{input}}
</message>
```

## The parts

| Part | Required? | What it does |
|---|---|---|
| Notes at the top | Yes, by our rules | What changed from the last version and why, in one or two lines. Your README and workbook quote these. |
| `settings:` line | No | `json_mode=true` asks the provider for JSON. `temperature=0.3` changes the randomness. `max_tokens=800` changes the reply limit. Separate several with commas. |
| `### system` | No | A system message. |
| `### user` | Yes | The user message. It must contain `{{input}}`. |
| `### assistant` | No | An example answer. Put it after an example `### user`, then finish with the real `### user` that has `{{input}}`. |

Headings must be alone on their line: `### user`, not `### user message`.

## Example answer as an earlier turn

```
### system
You turn messy messages into JSON.

### user
<message>lost a blue pen in room A-101</message>

### assistant
{"item": "pen", "colour": "blue"}

### user
<message>
{{input}}
</message>
```

## Rules for versions

- A new idea is a new file. Never change a version after you have scored it.
- Keep failed versions: they are part of your evidence.
- One main change per version, written in the notes.
- `python run_lab.py --show <job> <version> <input>` prints exactly what was sent, so you can check the layout.
