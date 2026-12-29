# A resume and cover letter

Put your resume and the job post into one folder, open Claude Code, Codex, Cursor or another agent there and paste the prompt. Write the names of your files into the [brackets]. In a chat app, attach the resume and paste the post.

```text
Tailor my resume to this job. My resume is in [resume.docx], the job post is in [job.txt].

1. List what the job asks for. Next to each point, quote the line in my resume that shows
   it, or write "not shown".
2. Rewrite the resume on one page. What fits this job best comes first, every point starts
   with what I did, and the post's own words appear where they are true of me.
3. Add nothing that isn't in my resume: no skill, number, job title or date.
4. Use one column, the usual headings and real text, with my contact details in the text and
   not in the page header. No tables, text boxes or icons.

Save it as a Word file. Then show me the list from step 1, what you changed, and five
questions whose answers would make the resume stronger. Don't ask me anything before you
have finished.
```

## What came out

One run in Claude Code with Claude Sonnet 5.6, without a skill. This is the first result, whole and not edited. 68 seconds for the resume, 43 for the letter and the questions, $0.31 at API prices for both.

![A plain resume on one page, a cover letter, and ten interview questions with answers on two pages](../images/prompts/application.jpg)

- A list of 22 things the job asks for, each with a line from the resume or “not shown”.
- A resume on one page. We found nothing in it that was made up.
- A letter that names the biggest gap, and ten interview questions with answers.

## What to watch

- The letter says what you haven’t done. The AI took that from silence, so check it.
- Some words grew: “responsible for” became “manage”. It asked us to confirm two of them.
- It hadn’t opened the file in Word. Look at every page yourself.

## What to type next

For the letter and the interview, type this in the same session.

```text
Now write the cover letter for this job, at most 250 words. Open with my strongest proof,
name my biggest gap openly, and don't repeat the resume. Then write the ten questions they
are most likely to ask me, each with an answer built only from my resume. Where I have no
example, say so and tell me what to think about. Save each as a Word file.
```

## More

[Our article](https://skilltryout.com/learn/tailor-resume-with-ai?utm_source=github) shows this result next to what one plain sentence gives you.

[Back to the list](../README.md)
