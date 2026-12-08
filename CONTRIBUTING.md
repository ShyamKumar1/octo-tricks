# Contributing

The bar is deliberately high: everything in this repo has to work today, on a real GitHub session, with nothing installed.

## Adding a trick

1. Open an issue with the trick, or send a PR that edits `README.md`.
2. Verify it live before you send it. Copy the URL, press the keys, run the command.
3. Say what breaks. Every entry that has a catch, a limit or a surprise gets a callout saying so. An entry without one is usually an entry nobody tested.
4. If it's a third-party tool, name the catch: what it samples, what it costs, what it does with private code.

## Format

One entry per row or one short code block. The shape that works:

```
/path/to/thing        what it does, in the space available
```

No screenshots unless the trick is visual. No "coming soon". No `awesome-` filler.

## Dead tricks

If something stops working, don't delete it — move it to **Dead tricks** with one line explaining what replaced it. That section is the most useful part of the repo, and deleting history just lets the same bad advice come back.

## Style

- Sentence case for headings.
- Explain the consequence, not the mechanism: "a fresh push looks like it did nothing" beats "the CDN caches for 300 seconds".
- British spelling, second person, no exclamation marks.
- Assume the reader is a competent engineer who has never clicked that tab.
