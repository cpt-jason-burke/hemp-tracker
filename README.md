# Hemp Ban Tracker

A plain-language tracker of the federal and state hemp THC laws, and the public reaction to them. Covers hemp first, plus wider marijuana law news, updated twice a day. Made to share with family: one page, works on a phone, no sign-in.

| Path | What it is |
| --- | --- |
| `docs/index.html` | The web page. Served by GitHub Pages from the `docs/` folder. |
| `docs/data.json` | Everything the page shows: summary, federal law and bills, states, Florida, polls, lawsuits, what's next, sources. Update this file to refresh the tracker. |

The date at the top of the page comes from `asOf` in `docs/data.json`. The "What's new" list comes from `updates` (newest first, `["Mon D", "text"]`); keep it to about the last two weeks. This is a summary, not legal advice.
