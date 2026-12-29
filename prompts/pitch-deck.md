# A pitch deck for investors

Save your notes as `notes.txt` in an empty folder, open Claude Code, Codex, Cursor or another agent there and paste the prompt.

Write into the notes what you do and for whom, the problem, prices, what one sale costs you, how many customers you have, revenue by month, who is on the team, how much you want and what for. Half sentences are fine. Leave out what you don’t know.

```text
Make a pitch deck for investors from notes.txt. It will be sent by email, so it has to work
without me talking.

First write the slide titles alone. Each is a full sentence that makes one point, and read
in order they make the whole case. Then make the slides:

- 10 to 12 slides, 16:9. Problem, solution, proof that people pay, how we earn, market,
  competition, team, plan, what we ask for.
- One point on each slide. Use large figures, and a chart where numbers change over time.
- Use only the numbers in my notes. If you work one out, show how. If an investor will
  expect a number I don't have, such as the market size, don't make it up: put it on a list
  for me.
- No text smaller than 18 points.

Give me an editable PowerPoint file and a PDF. Look at every slide as a picture and fix text
that is cut off, small or crowded. At the end, list what is missing and the five hardest
questions an investor will ask. Please finish it without asking me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 168 seconds, $0.45 at API prices.

![Twelve cream and dark green slides with full sentences as titles, a bar chart of revenue and a comparison with repair shops](../images/prompts/pitch-deck.jpg)

- Twelve slides as PowerPoint and PDF, with a chart of the revenue and a table against the competition.
- A list of what was missing, and the five hardest questions an investor will ask.
- It noticed that two numbers in our notes didn’t fit together.

## What to watch

- The market slide names no figure, because our notes had none. Look it up and keep the source.
- It added short explanations that we never wrote, and told us which slides to check.
- It is plain: cream and dark green. Name your colours, or give it your logo.

## More

[Our article](https://skilltryout.com/learn/pitch-deck-with-ai?utm_source=github) shows this result next to what one plain sentence gives you.

[Back to the list](../README.md)
