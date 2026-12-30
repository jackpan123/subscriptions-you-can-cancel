# An invoice

Open Claude Code, Codex, Cursor or another agent in an empty folder, paste the prompt and replace the words in [brackets]. The ones you see are from our run. Add your bank account to the payment line. We forgot ours.

```text
Make an invoice as a PDF that I can send to my client.

From: [Mara Lindqvist, Kaptensgatan 9, Malmö, Sweden, mara@lindqvist.example]
To: [Northlight Library, 12 Mill Street, Leeds, United Kingdom]
Number and date: [2026-014, today]
What I did: [a poster for the repair café (£420), 6.5 hours of drawing icons at £58 an hour,
200 printed flyers at £0.38 each]
Already paid: [a deposit of £150]
Payment: [bank transfer within 14 days]

The facts:

- Use only what I gave you. Never make up a tax number, a tax rate, a bank account, a phone
  number or an address, and leave no blanks or examples on the page. What is missing goes on
  a list for me.
- Let a script do the sums in whole [pence], not in your head, and show me the sums.
- Write the day the money is due as a date.

The page:

- A4, one page, black on white with one colour. It has to work on a printer without colour,
  too.
- What is still to pay, and by when, is the first thing the client sees.
- One line for each job: what, how many, price for one, amount. Amounts line up on the
  right, all with two decimals.

Save the facts in a small file next to the PDF, so that next month I only change the lines.
Then look at a picture of the finished page and compare every name, amount and date with
what I gave you.

At the end, tell me what an invoice from my country to this client usually has to say that
is missing here, and on which official page I can check it. Please finish it without asking
me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 150 seconds, $0.30 at API prices. The next invoice in the same folder took 25 seconds.

![Two invoices in the same design, each with a dark blue bar at the top that says how much to pay and by when](../images/prompts/invoice.jpg)

- The amount and the day it is due stand at the top, where your client looks first.
- The sums come from a script, in whole pence, with every step shown.
- Your facts stay in a small file. For the next invoice we typed one sentence.

## What to watch

- Without your bank account nobody can pay it. The page doesn’t show that, only the message of the agent does.
- Some countries want more than a PDF between companies, such as Belgium. Our article has the official pages.
- It tells you what to check about tax. The answer has to come from you or your accountant.

## What to type next

For the next invoice, type this in the same folder.

```text
Make the next invoice for the same client, dated today: [a poster for the spring book sale
(£380) and 3 hours of changes at £58 an hour]. [No deposit this time.]
```

## More

[Our article](https://skilltryout.com/learn/invoice-with-ai?utm_source=github) shows this result next to what one plain sentence gives you.

[Back to the list](../README.md)
