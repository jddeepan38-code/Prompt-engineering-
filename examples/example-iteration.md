# Example: three versions of one prompt, written up

This is a finished write-up for a **different** job, so you can see the level of detail expected without being given
your answers. The job: sort feedback cards from Banyan Court Canteen into a category and an urgency.

> The scores and outputs below are illustrative. They show how to lay out and explain results; they were not measured
> on a particular model. Your own write-up must use your own runs.

## The job and the checks

- Output: two lines, `Category: food | service | hygiene | price | other` and `Urgency: high | normal`.
- High urgency: anything about health or safety (hygiene, illness, broken glass).
- Five test cards, including one about cockroaches (hygiene, high), one that praises the food but complains about the
  price (price, normal), and one in Hinglish ("chai bahut thandi thi, aur staff ne ignore kiya").
- Automatic checks: exactly two lines; values from the allowed lists; category and urgency compared with the expected
  answers.

## v1: first try

```
### user
Sort this feedback.

{{input}}
```

**Result:** automatic score 20%. Every output was a paragraph ("This feedback seems to be about the food, which the
customer found..."). No output had the two lines, so code could not read any of them.

**What to change:** the format. Everything else can wait until the replies are readable.

## v2: the format

What changed: the exact two-line format with the allowed values, and "reply with the two lines only".

```
### user
Sort this canteen feedback card.

Reply in exactly this form, with the two lines only:
Category: food | service | hygiene | price | other
Urgency: high | normal

{{input}}
```

**Result:** automatic score 76%. Format right on 5 of 5. Two wrong answers: the cockroach card got
`Urgency: normal`, and the Hinglish card got `Category: food` (the cold tea) when the real complaint was the staff
ignoring the customer.

**What to change:** the model has no rule for urgency, and no rule for cards with two complaints.

## v3: the rules for the unclear cases

What changed: a rule for high urgency, a rule for mixed cards, and tags around the card.

```
### system
You sort feedback cards for the manager of a college canteen.

### user
Sort the card between the <card> tags.

Rules:
- Urgency is high only for health or safety: hygiene, illness, injury, broken glass. Everything else is normal.
- If the card has more than one complaint, choose the category of the complaint the writer is most upset about.
- Hinglish and Hindi cards are fine: read them as they are.

Reply in exactly this form, with the two lines only:
Category: food | service | hygiene | price | other
Urgency: high | normal

<card>
{{input}}
</card>
```

**Result:** automatic score 96%. All urgencies right. The Hinglish card is now `service` on two of three repeat runs
and `food` on the third: the "most upset about" rule is still a judgement call for that card.

## Results table

| Version | What changed | Auto score | Human score (of 6) | Main failure left |
|---|---|---|---|---|
| v1 | First try | 20% | 1.4 | Paragraphs instead of the two lines |
| v2 | Exact format, two lines only | 76% | 4.2 | Urgency for hygiene; mixed complaints |
| v3 | Urgency rule, mixed-card rule, tags | 96% | 5.6 | The Hinglish card varies between runs |

**Winner: v3.** It fixed the two failures v2 left, and the human scores agree with the automatic ones. The win over v2
is clear (1.4 points on average across 5 cards, with the same failure fixed on repeat runs). It is not perfect: one
card still varies, which an app would need to handle by asking a person when the category is unclear.

## On a second model

v3 on a small local model: format right on 5 of 5, but it marked the price card as `high` urgency. Adding "Price
complaints are always normal urgency" fixed it there without changing the first model's results (saved as v4 and run
on both).

## What this write-up does well

- Each version has one main change, and the reason comes from the previous version's failures.
- The table gives numbers and a sentence; the text says what is still wrong.
- It admits uncertainty (one card varies) instead of claiming a perfect prompt.
