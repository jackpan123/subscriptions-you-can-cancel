# A PowerPoint presentation

Open Claude Code, Codex, Cursor or another agent in an empty folder, paste the prompt and replace the words in [brackets]. The ones you see are from our run.

```text
Make a PowerPoint presentation.

Subject: [turn the old fire station in our town into a library]
Who listens: [the town council, who decide about the money]
What they should do afterwards: [say yes to the library]
How long I speak: [10 minutes]

First write the slide titles alone. Each is a full sentence with the point of its slide, and
read in order they tell the whole story. Then make the slides:

- About one slide a minute, 16:9, one point on each.
- Show the point with a large figure, a chart, a comparison or a picture. Use a list only
  when nothing else fits, and no more than 30 words on a slide.
- Look up what I don't know. Open the page behind every figure you use, name it on the slide
  and put the address on the last slide. No source, no figure.
- Make real PowerPoint charts and tables, not pictures of them.
- One or two typefaces, two colours, no text smaller than 18 points.
- Write what I should say into the speaker notes, about 130 words a minute.

Save it as a .pptx file. If you build it with python-pptx, add the notes master to
presentation.xml, because the preview on a Mac hangs without it. Then turn every slide into
a picture, look at each one and fix text that is cut off, small or crowded.

At the end, tell me which facts I should check and what only I can add. Please finish it
without asking me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 7 minutes, $1.05 at API prices.

![Eleven white slides with full sentences as titles, a drawing of a library, three charts, a timeline and a list of sources](../images/prompts/presentation.jpg)

- Ten slides and one with the sources. The titles are full sentences and tell the story on their own.
- Three charts that you can edit in PowerPoint, and speaker notes for about ten minutes.
- We looked up every figure from outside. They match the pages they come from.

## What to watch

- It looks plain: white, with one drawing and no photo. Name your colours, or give it your logo.
- We wanted a yes to the library. The slides ask for a study first, because the AI had no price. Put your own facts into the prompt.
- Right isn’t the same as useful: the building costs of other libraries are from 2012.
- There is no PowerPoint on our Mac. The picture comes from its built-in preview, and we drew the style of the charts from what the file says.

## More

[Our article](https://skilltryout.com/learn/presentation-with-ai?utm_source=github) shows this result next to what one plain sentence gives you.

[Back to the list](../README.md)
