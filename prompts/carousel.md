# A carousel for LinkedIn and Instagram

Save your article as `article.md` in an empty folder, open Claude Code, Codex, Cursor or another agent there, paste the prompt and replace the words in [brackets]. You can also give it a link, but some websites refuse it.

```text
Make a swipe carousel for Instagram and LinkedIn from the article in article.md. It is
[title, author, publication and link]. My name is [name], my handle is [@handle] and my
colour is [#0E7C66].

Start with the slide titles alone. Read in order, they must tell the whole story. Then make
the slides:

- 8 to 10 slides, 1080 x 1350 pixels, one idea on each.
- People read them on a phone. Titles are at least 80 pixels high, and no text is smaller
  than 32.
- Show the point where you can, with a chart, a count or a before and after. No slide with
  only bullet points.
- Every figure must be in the article. Tell me about any you worked out yourself.
- Name the source on the last slide.

Look at every finished slide as a picture. Fix text that is cut off, small or crowded.

Give me the slides as PNG files, one PDF with all of them for LinkedIn, a caption for each
platform and alt text for each slide. Please finish it without asking me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 132 seconds, $0.57 at API prices.

![Ten white and green slides with large black titles, most with a bar chart or counted squares](../images/prompts/carousel.jpg)

- Ten slides that can be read on a phone, nine of them with a chart or a count.
- A PDF for LinkedIn, a caption for each platform and alt text for each slide.
- One claim in the article didn’t fit its own figures. The agent left it out and told us why.

## What to watch

- Every run looks different. If you post often, name your font and your colours.
- It is your name on the slides, so compare every figure with the article.

## More

[Our article](https://skilltryout.com/learn/carousel-with-ai?utm_source=github) shows this result next to what one plain sentence gives you. The text is from “You want to reduce the carbon footprint of your food? Focus on what you eat, not whether your food is local” by Hannah Ritchie, [Our World in Data](https://ourworldindata.org/food-choice-vs-eating-local), [CC BY](https://creativecommons.org/licenses/by/4.0/).

[Back to the list](../README.md)
