# A business plan for the bank

Open Claude Code, Codex, Cursor or another agent in an empty folder, paste the prompt and replace the words in [brackets]. The ones you see are from our run.

```text
Write a business plan for my [mobile dog grooming van in Austin, Texas], that I can hand to
a bank. I can put in [$20,000] and want to borrow [$45,000]. I have [groomed dogs in a salon
for six years].

- Look up three real competitors with their prices, and the usual cost of [the van,
  insurance and permits]. Give the link for each fact.
- Show start-up costs, profit and loss for three years, cash month by month for the first
  year, and how the loan is paid back.
- Leave no blanks. Where you don't know something, choose something sensible, mark it as an
  estimate and list it at the end.
- Say what happens if I have 20% fewer customers than planned.

Give me a Word file. Please finish it without asking me anything.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 336 seconds, $1.00 at API prices.

![Ten plain pages with prices of named competitors, linked sources, tables for three years, a monthly cash table and a list of estimates](../images/prompts/business-plan.jpg)

- No blanks. Every estimate is marked, and listed in the plan.
- Four competitors with prices and links, cash month by month, and the loan year by year.

## What to watch

- It claimed a credit score and a first aid course that we had never mentioned, and told us so at the end. Read that message.
- There is no balance sheet, and every figure is typed, so nothing is calculated again when you change a price.
- It couldn’t open some official pages and used search results instead. Open the links.

## What to type next

For a spreadsheet and a balance sheet, type this in the same session. We haven’t run it on this plan.

```text
Put the figures of this plan into an Excel file with formulas, so that everything calculates
again when I change a price, the number of customers or the loan. Add a balance sheet for
three years.
```

## More

[Our article](https://skilltryout.com/learn/business-plan-with-ai?utm_source=github) shows this result next to what one plain sentence gives you.

[Back to the list](../README.md)
