# An architecture diagram

Open Claude Code, Codex, Cursor or another agent in the folder of your project, paste the prompt and replace the question in [brackets] with your own.

```text
Draw an architecture diagram of the project in this folder. It should answer one question:
[what happens between taking a photo and seeing the name of the animal?]

Read the code first. Then:

- List every part and every connection you want to draw, with the file that proves it. If
  you can't name a file, leave it out or mark it as a guess.
- Show only what the question needs, twelve boxes at most. Name the parts as the code names
  them.
- Put a label on every arrow that says what travels along it. Number the steps in order.
- Show which parts run on our side and which belong to somebody else.
- Mark what happens later in the background with a dashed line.

Draw it as an SVG and save a PNG 2400 pixels wide. Then look at the PNG: no arrow may run
through a box or a word, and no text may be cut off. Fix it until that is true.

Give me the two files and the list with the proof. Please finish it without asking me
anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 70 seconds, $0.20 at API prices.

![Seven boxes joined by thirteen numbered arrows with labels, two colours for our own and foreign parts, and a red note about failed jobs](../images/prompts/architecture-diagram.jpg)

- An SVG and a PNG with seven boxes and thirteen numbered arrows, and the file and line that prove each one.
- It found a bug: a comment says that failed jobs are tried again, and no setting makes that happen.

## What to watch

- One part isn’t in our folder. The agent drew it from the other side and said so. Look for such notes.
- It guessed which parts run on our own servers. Tell it, if you use somebody else’s.

## More

[Our article](https://skilltryout.com/learn/architecture-diagram-with-ai?utm_source=github) shows this result next to what one plain sentence gives you.

[Back to the list](../README.md)
