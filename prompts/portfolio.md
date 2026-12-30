# A portfolio website

Make a folder called `work`. Put in the pictures you want to be hired for, and a file `notes.txt` with a few words about each one: what it is, for whom, the year, what they needed, what you did and what came of it.

Open Claude Code, Codex, Cursor or another agent in the folder that holds `work`, paste the prompt and replace the words in [brackets]. The ones you see are from our run.

```text
Make a portfolio website from the pictures and notes in the folder [work].

Who I am: [Mara Lindqvist, poster designer in Malmö]
Who should hire me: [concert halls, schools and magazines]
What visitors should do: [write to mara@lindqvist.example]

Look at every picture before you write a word. Then:

- Put the strongest work first. Under each project: its name, who it was for, the year, and
  two sentences about what the job was and what I did.
- Use only facts from my notes and what you can see in the pictures. No invented clients,
  prizes, numbers or quotes.
- The work is the largest thing on the page. Show every picture whole, never cropped.
  Everything else stays quiet: one typeface, plenty of space, one colour taken from the
  work.
- My name, what I do and where I am can be read without scrolling. A way to write to me
  stands at the top and at the end.
- Make the pictures small enough to load fast on a phone, and describe each one for people
  who can't see it.
- Add a title and a description for Google, and a picture for when somebody shares the link.

Give me one folder that I can upload to any web host: index.html with the pictures beside
it, no build step, nothing loaded from other websites.

Open the page in a browser at 1440 and 390 pixels, look at pictures of both and fix what is
cut off, crowded or hard to read. At the end, list what a client will want to know that is
missing from my notes. Please finish it without asking me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 208 seconds, $0.41 at API prices.

![Five screens of a grey page: a small name and a red button above two whole posters, an orange wall chart, a yellow card, and the email address](../images/prompts/portfolio.jpg)

- Two whole posters on the first screen. Above them the name, who she works for and a button for email.
- No picture is cropped. Each one was made smaller, in two sizes, and described for people who can’t see it.
- A list of eleven things a client will want to know, such as who may reuse a poster and for how long.

## What to watch

- The picture for shared links needs the address of your website. Put it in before you upload.
- A click on a picture does nothing. If your work has small print, ask for a view in full size.
- With short notes like ours, the texts only say what you see. Write down what the client needed.

## More

[Our article](https://skilltryout.com/learn/portfolio-website-with-ai?utm_source=github) shows this result next to what one plain sentence gives you.

[Back to the list](../README.md)
