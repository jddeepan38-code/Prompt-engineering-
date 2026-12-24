# The three jobs

What "good" means for each job, and what makes the five test inputs hard. The exact goals and inputs are in
`data/jobs.json`. Read the inputs before you write v2: the traps are where your prompt has to make decisions.

## Job 1: summarise a campus notice

**Goal:** at most 3 bullet points, each 20 words or fewer, keeping every date, time, place and amount exactly as
written. Readers see the summary on a phone in a WhatsApp group, so the first bullet must carry the main action.

| Input | What it is | What makes it hard |
|---|---|---|
| S1 | A water cut notice for a hostel | Six times and dates in a short text; the cans and the laundry are easy to drop |
| S2 | New library borrowing rules | Two groups with different limits; the model must not mix up 6 books / 21 days with 4 books / 14 days |
| S3 | Robotics club minutes | Four agenda items into three bullets; something has to be merged or left out |
| S4 | A news story about a hackathon | Many numbers (220, 61, 24, 75%, 25,000, 30%): which matter, and none may change |
| S5 | Changes to a course project | Three changes, each with numbers; the deadline change matters most |

**Decisions your prompt must make:** what counts as the main point; whether a weekday is needed with a date; what to
drop when there is too much. A bullet that keeps all the numbers but reads like a list of figures is still a weak
summary: your human scores should show that.

## Job 2: turn a messy lost-and-found message into JSON

**Goal:** exactly seven fields: `item`, `colour`, `place`, `date_lost` (YYYY-MM-DD), `time` (HH:MM, 24-hour),
`contact_room`, `reward_offered` (true or false). Use `null` for anything the message does not say. The year is
2026. An app reads this JSON with code, so the format must be exact every time.

| Input | What makes it hard |
|---|---|
| E1 | "black bottle (milton one, has stickers)": what is the item, and is the brand part of it? "around 3pm" must become `15:00`. |
| E2 | "yesterday (thursday 5th feb)": the message does give the date. No time at all. A reward in rupees. |
| E3 | "quarter past 1 in the afternoon" must become `13:15`. "reward: chocolates": is that a reward? |
| E4 | No date (only "Monday evening"), no time, no room ("contact the Help Desk"). The red belongs to the keychain, not the keys. |
| E5 | A place with two parts, a time range ("between 10.30 and 11"), and a treat offered instead of money. |

**Decisions your prompt must make:** how to name the item; what to do with a time range; whether a non-money offer is
a reward; what to do with "Monday" when no date is given. The expected answers in `jobs.json` take these positions:
item without brand or colour; the start of a time range; anything offered in return is a reward; no date means
`null`. If you disagree with one, you may argue for it in your README, but your prompt must then state your rule.

**Common failures:** the JSON wrapped in ```` ```json ```` fences (code reading the reply then breaks); `"unknown"` or
`""` instead of `null`; `"true"` as text instead of `true`; extra fields such as `notes`; dates without the year.

## Job 3: write a polite email

**Goal:** a subject line, a greeting, the request with every fact given, a thank-you and the sender's name, in 150
words or fewer. Polite, not grovelling. No placeholders such as `[Your Name]`.

| Input | Reader | What makes it hard |
|---|---|---|
| M1 | A professor | Asking for an extension without excuses or drama; the roll number and the new date must be there |
| M2 | A hostel warden | A request for a room change that explains the need without oversharing medical detail |
| M3 | An HR manager at a company | Asking for an update without sounding pushy; the reference code and both dates matter |
| M4 | A classmate (society secretary) | Friendly and sorry, but short; offering help (the poster) |
| M5 | The librarian | Brief: a small fine, a clear reason, the evidence |

**Decisions your prompt must make:** how formal for each reader (the inputs say the tone); whether to include the roll
number or room in the signature; how to stay under 150 words. Watch for invented details: a model may "helpfully"
add a doctor's name, a date or a promise that is not in the details. That loses the Faithful points.

## Before you start v2

For each job, run v1, then answer three questions in your notes:

1. Which check failed most often?
2. Looking at the outputs themselves, what would a real reader complain about?
3. Which one change would fix the most of that?

That change is v2.
