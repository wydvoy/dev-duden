# Contributing to Dev Duden

Thanks for helping. Dev Duden is a plain Markdown dictionary, so contributing needs nothing more than a text editor and a pull request.

## What to contribute

- New terms that developers actually say at work, in any of the categories.
- Fixes to meanings or usage examples that are wrong, outdated or unclear.
- Better Plain and Simple explanations: clearer wording, a better example, or one that is wrong.
- Better aliases, abbreviations and related terms.
- New themed files for a subtopic that is missing from a category.

If you only want to point something out, open an issue instead: use the "Suggest a term" or "Report a wrong entry" form.

## Entry format

Every entry follows exactly this shape:

```markdown
### term (alias, abbreviation)
**Meaning:** one or two precise sentences.
**Usage:** "one short realistic sentence in quotes, the way an engineer says it."
**Related:** two to four related terms, comma separated
**Plain:** the meaning in plain English, in one or two short sentences.
**Simple:** one everyday example that makes it click, no jargon.
```

Example:

```markdown
### idempotency (idempotent operation)
**Meaning:** The property that performing an operation more than once has the same effect as performing it once. Idempotent endpoints can be retried safely after a timeout.
**Usage:** "Make the payment call idempotent with a request key so the client can retry without charging twice."
**Related:** retry, at-least-once delivery, request key, side effect
**Plain:** Doing it twice has the same effect as doing it once. So it is safe to try again after a timeout.
**Simple:** Pressing the lift button five times still calls just one lift.
```

Rules the site relies on:

- The heading is `###` followed by the term. Put aliases and abbreviations in parentheses after it.
- `**Meaning:**`, `**Usage:**`, `**Related:**`, `**Plain:**` and `**Simple:**` each sit on their own line, in that order, spelled exactly like that, colon inside the bold.
- Meaning and Usage are required. Related is strongly encouraged.
- Plain and Simple are optional but welcome. They power the "Make it simpler" button on [dict.dev](https://dict.dev): Plain is the first step, Simple the second. Add both or neither.
- Leave one blank line between entries.
- Keep it generic: no personal paths, accounts, machines, companies or project details.
- Write in English.

### Writing Plain and Simple

- **Plain** says the same thing as Meaning for someone who is not a developer yet. One or two short sentences, everyday words, no acronyms without explaining them.
- **Simple** is one concrete, everyday example or comparison, about 20 words. It should make the idea click, not repeat the definition.
- Both must stay true to Meaning. Don't add facts that Meaning doesn't support.
- If you change a Meaning, read Plain and Simple again and update them if they no longer fit.

## Where entries go

- Pick the category folder that fits best (see the table in the [README](README.md)). Cross-cutting terms go in `global/`.
- Add the entry to the matching themed file in that folder.
- If no file fits, create a new themed file in the folder, named in lowercase with hyphens (for example `message-queues.md`), starting with a `#` title and a one-line description.
- Check the term isn't already in that category. Search the repo before adding.
- Don't create files outside the category folders, and don't add per-category READMEs.

## Pull request checklist

- [ ] Every new or changed entry follows the format above.
- [ ] If a Meaning changed, its Plain and Simple still fit (or were updated).
- [ ] The term is not a duplicate within its category.
- [ ] Counts in the README table and the total line are updated if you added or removed entries.
- [ ] Facts are correct and the usage sentence sounds like something a developer would say.

Small focused pull requests are easiest to review. One topic per pull request is ideal.

## License of contributions

Dev Duden is licensed under [CC BY 4.0](LICENSE). By opening a pull request you agree that your contribution is published under that license.
