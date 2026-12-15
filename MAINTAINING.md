---
layout: default
title: Maintaining this site
permalink: /maintaining/
description: Monday, Wednesday, and Friday refresh steps for the Yankees fan site.
---

# Maintaining this site

Refresh this site on **Monday, Wednesday, and Friday**, America/New_York. Skip a day only if you cannot reach the sources. Do not invent a roster spot, a game, a start time, or a TV assignment to fill a gap.

## Each refresh

1. Re-check the live sources below. The MLB Stats API is the primary machine-readable source. Use MLB.com, Yankees press releases, and ESPN to confirm anything that would change a page.
2. Compare the live 40-man roster to `data/roster.json` and the new transactions to `data/transactions.json`.
3. For 2027, request the schedule with `hydrate=broadcasts`. Update `data/schedule.json` and `schedule.md` only when a game, time, opponent, venue, or broadcaster actually differs. Leave TV as **TBD** until a broadcast object or an official listing names the network.
4. Edit roster, schedule, news, and transaction files only when their content changed.
5. On every Monday, Wednesday, and Friday check, set `data/meta.json` `last_updated` to the time of that run in ISO 8601 with an Eastern offset, for example `2026-12-15T08:05:00-05:00`, and write that same moment into `index.html` as plain HTML: `Last updated: Tuesday, Dec 15, 2026, 8:05 AM ET`. Put the same line in `README.md`. The formatted text has to be in the HTML itself so it still shows if JavaScript does not run. Commit this timestamp even when nothing else changed, with a message like `2026-12-17: Refresh timestamp, no roster changes`. When other pages did change, update the matching `.html` file as well as the `.md` file, and include those changes in the same commit. GitHub Pages serves the HTML, the same way the Games repo serves `index.html`.

Commit messages stay short and name the date and the change:

`2026-12-16: roster + transactions updated (Player X DFA'd)`

`2026-12-18: no roster change; December 17 bargaining note added to news`

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The page GitHub Pages serves at the site root. Same role as `index.html` in the Games repo. |
| `roster.html`, `schedule.html`, `news.html`, `transactions.html` | The pages visitors open from the home page. |
| `README.md` and the other `.md` files | The same words, kept so the content still lives in Markdown. |
| `data/meta.json` | Home-page `last_updated` time, ISO 8601 with an Eastern offset. Every Monday, Wednesday, and Friday check updates this and the line in `index.html`, then commits, even when nothing else changed. |
| `data/roster.json` | Same roster, for a diff. |
| `data/transactions.json` | Same transaction window, for a diff. One trade is one object even when the API repeats it. |
| `data/schedule.json` | 162 regular-season games. `broadcast` is `null` until MLB publishes one. |

`assets/style.css` is the shared stylesheet. The logo watermark is `assets/yankees-logo.svg`. `.nojekyll` tells GitHub Pages to serve these HTML files directly. Do not delete it. Without it, Pages runs Jekyll and the folder stops behaving like the Games site.

## Sources to open

- 40-man roster: <https://statsapi.mlb.com/api/v1/teams/147/roster?rosterType=40Man>
- Human-readable roster: <https://www.mlb.com/yankees/roster/40-man>
- Transactions (shift the dates forward): <https://statsapi.mlb.com/api/v1/transactions?teamId=147&startDate=2026-11-02&endDate=2026-12-14>
- Yankees transaction log: <https://www.mlb.com/yankees/roster/transactions>
- 2027 schedule and broadcasts: <https://statsapi.mlb.com/api/v1/schedule?sportId=1&teamId=147&season=2027&gameType=R&hydrate=broadcasts>
- Yankees schedule: <https://www.mlb.com/yankees/schedule>
- ESPN roster: <https://www.espn.com/mlb/team/roster/_/name/nyy/new-york-yankees>
- ESPN transactions: <https://www.espn.com/mlb/team/transactions/_/name/nyy>
- News: MLB.com Yankees coverage and club press releases at `mlb.com/press-release/` and `mlb.com/news/`

When a dollar figure appears only as "according to a source," keep that attribution. When the Stats API and a press release disagree, show both wordings and do not pick a number the club did not publish.

## Schedule and TV

The regular-season list is complete as published: 162 games. Twenty start times were still `startTimeTBD` on December 14, 2026, and every broadcaster was unpublished. Spring training (32 games, February 19 through March 22, 2027) is noted on the schedule page and is not mixed into the regular-season tables.

## GitHub Pages

Pages builds from the **main** branch, **root** folder (`/`). `index.html` in that folder is the site visitors get. Publishing from a docs folder, or from a gh-pages branch, will not match these links.

The footer disclaimer and the Wikimedia Commons credit stay on every page. Do not drop them.
