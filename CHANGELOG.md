# Changelog

What changed, newest first. [`VERSION`](VERSION) holds the newest date. Every page carries the version it was set up or last updated with (`BRIEF_VERSION`, just under the settings in `page/index.html`), and each run of the task copies `VERSION` into the page's data, so the page says when a newer one is out.

To update, ask Claude: "Update my Daily brief from github.com/berend-66/daily-brief". It follows **Updating an existing brief** in [`CLAUDE.md`](CLAUDE.md) and makes the changes listed under every version after yours, keeping your settings, sign-offs and corrections. Nothing changes until you ask.

## 2026-12-04

**A game in the view.** In the view (the sheep button, or the clock), a target button starts sheep toss: a sheep hops over the fence to your feet, and you flick it into the ring on the grass. Rings in a row count, and the wind picks up as your streak grows. Your best is kept in the page's database (`brief/game`), so it's the same on every device; the task never reads it.

**Calls as a week.** The Calls tab can show the whole week as one grid, like your calendar, next to the list per day. For the days before today to show, Part 3 of the prompt reads the whole week:
- In Part 3's first line, the calendar is read `for this whole week, Monday through Sunday (meetings move during the day), and` instead of `for today and for the rest of the week through Sunday (meetings move during the day) and`.
- The first bullet under Part 3's data shape becomes: `Include the days of this week in order, Monday through Sunday, each labelled "<Weekday> <day> <Month>", and today's "Today · <Weekday> <day> <Month>". Skip any other day with nothing scheduled. Always include today, with an empty events array if there is nothing. The page shows the days before today only in its week view.`

**The sheep keep moving.** When a phone drops the page's graphics (after a while in the background) or a photo fails to load, the living background now rebuilds itself instead of standing still.

To update: make the two prompt changes above and republish the page: `page/index.html` with their `BRIEF_CONFIG`. No new files; their database rules already cover `brief/game`.

## 2026-11-20

**An unsent draft no longer counts as a reply.** An empty reply sitting in Drafts made the task think an email was answered and drop it from the list. In the prompt:
- After the list under Catch-up, add the line: `Throughout, a reply means an email {{NAME}} actually sent. An unsent draft, even one addressed to the sender, is not a reply.`
- In Part 2, under Fetch, `If a hit was sent by {{NAME}}, it is handled` becomes `If a hit is an email {{NAME}} actually sent (not a draft), it is handled`.

**The page says when a newer version is out.** Each run first reads this repo's `VERSION` file and writes the date into `brief/calendar` as `latest`; the page compares it with its own `BRIEF_VERSION`.
- In the prompt, copy these from `prompt/daily-brief.md`: the section `## Version check` (after "Where the results go"), the `latest` line in Part 3's data shape, and the hard limit on tools, which now includes `this page's database and the version file above`.
- Republish the page: `page/index.html` with their `BRIEF_CONFIG`.

## Before 2026-11-20

Briefs set up before 20 November 2026 have no `BRIEF_VERSION` in their page. Bring them up to date in one go: republish the current `page/index.html` with their `BRIEF_CONFIG`, and rebuild the prompt from `prompt/daily-brief.md` with the details in their current prompt, keeping anything they changed on purpose.
