# Prompt lab results

Made by run_lab.py on 2026-12-23 20:43. Models: gemini:gemini-3.5-flash-lite, groq:openai/gpt-oss-20b.
Auto score: the share of automatic checks passed (0 to 100%). Human score: your rubric score out of 6, from results/human-scores.csv. Outputs: results/outputs/.

## Summarise a campus notice

| Version | Model | Outputs | Auto score | bullets_only | short_bullets | keeps_facts | no_new_numbers | Human (of 6) | Output tokens | Seconds |
|---|---|---|---|---|---|---|---|---|---|---|
| v1 | gemini:gemini-3.5-flash-lite | 5 | 64% | 0/5 | 2/5 | 4/5 | 5/5 | 6.0 (5 scored) | 121 | 3.1 |
| v2 | gemini:gemini-3.5-flash-lite | 5 | 95% | 5/5 | 3/5 | 4/5 | 5/5 | 6.0 (5 scored) | 78 | 2.6 |
| v3 | gemini:gemini-3.5-flash-lite | 5 | 95% | 5/5 | 4/5 | 4/5 | 5/5 | 6.0 (5 scored) | 66 | 2.6 |
| v3 | groq:openai/gpt-oss-20b | 5 | 97% | 5/5 | 4/5 | 4/5 | 5/5 | 6.0 (5 scored) | 145 | 1.0 |

Best automatic score: v3 on groq:openai/gpt-oss-20b (97%). The automatic checks cannot judge meaning or tone: decide the winner with your human scores too.

What still fails in the latest version:

- v3 S3 (gemini:gemini-3.5-flash-lite): short_bullets (longest bullet 21 words; 1 over 20)
- v3 S4 (gemini:gemini-3.5-flash-lite): keeps_facts (missing: "220", "75%")
- v3 S2 (groq:openai/gpt-oss-20b): short_bullets (longest bullet 21 words; 1 over 20)
- v3 S3 (groq:openai/gpt-oss-20b): keeps_facts (missing: "18,000")

## Turn a messy lost-and-found message into JSON

| Version | Model | Outputs | Auto score | json_only | schema | fields | Human (of 6) | Output tokens | Seconds |
|---|---|---|---|---|---|---|---|---|---|
| v1 | gemini:gemini-3.5-flash-lite | 5 | 0% | 0/5 | 0/5 | 0/5 | 6.0 (5 scored) | 91 | 1.6 |
| v2 | gemini:gemini-3.5-flash-lite | 5 | 100% | 5/5 | 5/5 | 4/5 | 6.0 (5 scored) | 80 | 4.5 |
| v2 | groq:openai/gpt-oss-20b | 5 | 99% | 5/5 | 5/5 | 4/5 | 6.0 (5 scored) | 167 | 0.7 |
| v3 | gemini:gemini-3.5-flash-lite | 5 | 100% | 5/5 | 5/5 | 5/5 | 6.0 (5 scored) | 74 | 3.2 |
| v3 | groq:openai/gpt-oss-20b | 5 | 100% | 5/5 | 5/5 | 4/5 | 6.0 (5 scored) | 140 | 0.7 |

Best automatic score: v3 on gemini:gemini-3.5-flash-lite (100%). The automatic checks cannot judge meaning or tone: decide the winner with your human scores too.

What still fails in the latest version:

- v3 E4 (groq:openai/gpt-oss-20b): fields (6.5/7 right; place: got "in the basketball court", expected "basketball court" (close))

## Write a polite email

| Version | Model | Outputs | Auto score | subject | greeting | length | keeps_facts | no_placeholders | signed | Human (of 6) | Output tokens | Seconds |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v1 | gemini:gemini-3.5-flash-lite | 5 | 79% | 5/5 | 5/5 | 4/5 | 4/5 | 2/5 | 3/5 | 6.0 (5 scored) | 177 | 3.3 |
| v2 | gemini:gemini-3.5-flash-lite | 5 | 100% | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 | 6.0 (5 scored) | 137 | 3.1 |
| v3 | gemini:gemini-3.5-flash-lite | 5 | 100% | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 | 6.0 (5 scored) | 92 | 3.3 |
| v3 | groq:openai/gpt-oss-20b | 5 | 99% | 5/5 | 5/5 | 5/5 | 4/5 | 5/5 | 5/5 | 6.0 (5 scored) | 127 | 6.9 |

Best automatic score: v2 on gemini:gemini-3.5-flash-lite (100%). The automatic checks cannot judge meaning or tone: decide the winner with your human scores too.

What still fails in the latest version:

- v3 M2 (groq:openai/gpt-oss-20b): keeps_facts (missing: "6 weeks")
