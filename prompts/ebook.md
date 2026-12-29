# An ebook from an article

Open Claude Code, Codex, Cursor or another agent in an empty folder, paste the prompt and replace the words in [brackets]. If your text is a file, put it into the folder and write its name instead of the link.

```text
Turn this article into an ebook that I can offer as a free download: [link]

It is by [author, publication and licence]. We are [name] and our colour is [#0E7C66]. The
readers are [people who cook at home and have no background in science].

- Edit, don't rewrite. Keep the author's sentences, and leave out what only makes sense on a
  web page.
- Pages of 6 x 9 inches with 11 point text, a cover, contents with links, and page numbers.
  Every chapter starts on a new page.
- Draw the charts again, so that every label can be read on a phone. Every figure must be in
  the article.
- End with a one-page checklist that uses only advice from the article.

Look at every finished page as a picture. Fix pages that are nearly empty, text that is cut
off and labels that are too small.

Give me a PDF, an EPUB and the cover as a PNG file. Check the EPUB with EPUBCheck, or tell
me that you couldn't. List what you left out and what you added. Please finish it without
asking me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 287 seconds, $0.92 at API prices.

![Seventeen small pages with a green cover, two redrawn charts, shaded example boxes and a checklist](../images/prompts/ebook.jpg)

- A PDF of 17 pages and an EPUB, with a checklist at the end.
- It drew the chart of the article again, in two parts. With a shorter prompt it only made the picture smaller.

## What to watch

- One page stayed two thirds empty.
- It couldn’t install EPUBCheck, the official test, and said so. We haven’t checked that EPUB either.
- The licence of an article may not cover its photos. Look before you publish.

## More

[Our article](https://skilltryout.com/learn/ebook-with-ai?utm_source=github) shows this result next to what one plain sentence gives you. The text is from “You want to reduce the carbon footprint of your food? Focus on what you eat, not whether your food is local” by Hannah Ritchie, [Our World in Data](https://ourworldindata.org/food-choice-vs-eating-local), [CC BY](https://creativecommons.org/licenses/by/4.0/).

[Back to the list](../README.md)
