# A landing page

Open Claude Code, Codex, Cursor or another agent in an empty folder, paste the prompt and replace the words in [brackets]. The ones you see are from our run.

```text
Make a landing page as one index.html file that I can upload to any web host.

What I offer: [bike repair at your door for commuters in Utrecht]. The name is [Spoke &
Door].
Price: [€39 for a tune-up, €59 for a full service].
What visitors should do: [book by mail, hello@spokeanddoor.example]

Write the text before you design anything:

- The headline says what I do, for whom and where, in under ten words.
- Then: why this is easier than the usual way, how it works in three steps, the prices, and
  answers to four questions that stop people from booking.
- One action on the whole page. The same button at the top, after the prices and at the end.
- Use only facts I gave you. No invented reviews, customer numbers, guarantees or opening
  hours. Where a fact is missing, leave it out and list it for me at the end.

Then the design:

- One accent colour, one or two typefaces, plenty of space. No stock photos and no emoji.
- It has to work on a phone 390 pixels wide without scrolling sideways.

Open the page in a browser at 1440 and 390 pixels, look at pictures of both and fix what is
cut off, crowded or hard to read. Please finish it without asking me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 96 seconds, $0.29 at API prices.

![Four screens of a cream and rust page for a bike repair service: headline, comparison, steps and prices, questions](../images/prompts/landing-page.jpg)

- One file for any web host: why this is easier, how it works, the prices, and four questions with answers.
- It works on a phone. The agent looked at it 390 and 320 pixels wide.
- A list of ten facts we had forgotten to give it.

## What to watch

- “Are new parts included in the price?” gets the answer “Ask before you book.” It couldn’t know. Write the real answer.
- If you don’t name a colour and a style, you get the taste of the model.

## More

[Our article](https://skilltryout.com/learn/landing-page-with-ai?utm_source=github) shows this result next to what one plain sentence gives you.

[Back to the list](../README.md)
