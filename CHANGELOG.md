# Changelog

What changed, newest first. [`VERSION`](VERSION) holds the newest date. Every page carries the version it was set up or last updated with (`BRIEF_VERSION`, just under the settings in `page/index.html`), and each run of the task copies `VERSION` into the page's data, so the page says when a newer one is out.

To update, ask Claude: "Update my Daily brief from github.com/berend-66/daily-brief". It follows **Updating an existing brief** in [`CLAUDE.md`](CLAUDE.md) and makes the changes listed under every version after yours, keeping your settings, sign-offs and corrections. Nothing changes until you ask.

## 2026-11-20

**An unsent draft no longer counts as a reply.** An empty reply sitting in Drafts made the task think an email was answered and drop it from the list. In the prompt:
- After the list under Catch-up, add the line: `Throughout, a reply means an email {{NAME}} actually sent. An unsent draft, even one addressed to the sender, is not a reply.`
- In Part 2, under Fetch, `If a hit was sent by {{NAME}}, it is handled` becomes `If a hit is an email {{NAME}} actually sent (not a draft), it is handled`.

**The page says when a newer version is out.** Each run first reads this repo's `VERSION` file and writes the date into `brief/calendar` as `latest`; the page compares it with its own `BRIEF_VERSION`.
- In the prompt, copy these from `prompt/daily-brief.md`: the section `## Version check` (after "Where the results go"), the `latest` line in Part 3's data shape, and the hard limit on tools, which now includes `this page's database and the version file above`.
- Republish the page: `page/index.html` with their `BRIEF_CONFIG`.

## Before 2026-11-20

Briefs set up before 20 November 2026 have no `BRIEF_VERSION` in their page. Bring them up to date in one go: republish the current `page/index.html` with their `BRIEF_CONFIG`, and rebuild the prompt from `prompt/daily-brief.md` with the details in their current prompt, keeping anything they changed on purpose.
