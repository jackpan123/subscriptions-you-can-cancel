# A menu for a restaurant

Write your dishes into a text file: a heading for each section, one dish on each line, the price at the end. Open Claude Code, Codex, Cursor or another agent in that folder, paste the prompt and replace the words in [brackets]. The ones you see are from our run.

```text
Make a menu from the dishes and prices in [kitchen/dishes.txt]: one page to print, and one
page for phones that I can put behind a QR code.

The place: [Osteria Bellacqua, a small Italian restaurant]
Paper: [A4, one side]
The look: [warm and simple, one colour, no clip art]

The dishes:

- Copy every dish, every price and every sign such as (v) exactly. Count them in my file and
  on both pages, and compare them with a script.
- Keep my sections and their order. Don't describe a dish, translate it or call it a
  favourite, if my list doesn't.
- Never guess about allergies. List for me what I should ask the kitchen.

The page to print:

- Guests read it at arm's length in dim light: dishes in at least 11 points, strong
  contrast, no thin letters.
- At most two typefaces. The price is easy to find next to its dish, without a row of dots.
  Say once that prices are in [euros].
- Opening hours, the cover charge and what the signs mean stand at the foot.
- No heading alone at the end of a column, and no big empty corner.

The page for phones: one HTML file, nothing loaded from other websites. It has to work at
390 pixels wide without zooming, and prices must be easy to change by hand.

Make the printed page a PDF with the fonts inside. Look at a picture of both and fix what is
cut off, crowded or hard to read. At the end, list what guests will ask that the menu
doesn't say. Please finish it without asking me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 121 seconds, $0.28 at API prices. A new price in all places took 32 seconds.

![A printed menu in dark brown on white, centred, with a price right after each dish, and next to it the same menu on a phone](../images/prompts/restaurant-menu.jpg)

- A PDF with large letters, and a page for phones that you can put behind a QR code.
- A script counted dishes, prices and signs in the list, on the print and on the phone page. All 18 were right.
- It never guessed what is in a dish. You get a list of what to ask the kitchen.

## What to watch

- It has one typeface, one colour and no ornament. Name a look if you want more.
- It says nothing about allergens. In the EU and the UK, your guests must be able to find out.
- You still have to put the phone page online and make the QR code.

## What to type next

When a price changes, type this in the same folder.

```text
[The burrata costs 13 now.] Change it everywhere and compare again.
```

## More

[Our article](https://skilltryout.com/learn/restaurant-menu-with-ai?utm_source=github) shows this result next to what one plain sentence gives you.

[Back to the list](../README.md)
