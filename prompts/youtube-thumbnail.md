# A YouTube thumbnail

Open Claude Code, Codex, Cursor or another agent in an empty folder, paste the prompt and replace the words in [brackets]. The ones you see are from our run.

```text
Make three YouTube thumbnails for my video.

Title: [I tracked every dollar for a year]
What happens in it: [I found small subscriptions that cost me $1,140 a year and cancelled
most of them].

- 1280 x 720 pixels, PNG, each under 2 MB.
- Two to four words on each, and not the words of the title. The thumbnail and the title
  should add up to one thought.
- One thing to look at: a number, an object or a before and after. Draw it large.
- The words must be readable when the picture is 168 pixels wide, so make them at least 150
  pixels high.
- Keep the bottom right corner empty. YouTube puts the length of the video there.
- The three should be different ideas, not one idea in three colours.
- Show nothing that doesn't happen in the video.

Make a small copy of each, 168 pixels wide, look at it and fix whatever you can't read. Tell
me in one line each what idea it tests. Please finish it without asking me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 73 seconds, $0.21 at API prices.

![Three thumbnails: Tiny charges $1,140 on black, Still paying? with a receipt on red, and Mostly gone with six of eight tiles crossed out](../images/prompts/youtube-thumbnail.jpg)

- Three ideas instead of one idea in three colours, and a line on what each one tests.
- The words are at least 150 pixels high. It checked them on copies 168 pixels wide.

## What to watch

- “Mostly gone” shows eight tiles with six crossed out. We had never said how many. Give it the real number.
- There is no face, no photo and no scene. That can work for a video about money, not for one about food.

## More

[Our article](https://skilltryout.com/learn/youtube-thumbnail-with-ai?utm_source=github) shows this result next to what one plain sentence gives you.

[Back to the list](../README.md)
