---
layout: default
title: Home
permalink: /
description: Unofficial New York Yankees fan site. Roster, 2027 schedule, news, and transactions.
---

# New York Yankees

An unofficial fan site for the New York Yankees: the current 40-man roster, the full 2027 regular-season schedule, recent news, and recent transactions.

**Last updated:** Wednesday, Dec 16, 2026, 9:13 AM ET

That line is the refresh time. It is stored in `data/meta.json` as `last_updated` (ISO 8601 with an Eastern offset) and written into `index.html` as plain text, so visitors see it even if JavaScript does not run. Every Monday, Wednesday, and Friday check updates both files to the time of that run and commits, even when the roster, schedule, news, and transactions are unchanged. Use a message like `2026-12-17: Refresh timestamp, no roster changes` for those runs. Other pages still change only when their content changed. See [How this site is updated](MAINTAINING.md).

## On this site

- [40-man roster](roster.md) — 40 players. MLB lists every one of them as active. None are on the injured list.
- [2027 schedule](schedule.md) — all 162 regular-season games, from March 25 through September 26. Most start times are set. Game-by-game TV is still TBD.
- [News](news.md) — the lockout, the December 10 bargaining session, and the offseason roster moves.
- [Transactions](transactions.md) — official moves from November 2 through December 16, 2026.
- [How this site is updated](MAINTAINING.md)

## Right now

The 40-man roster is full. Major League Baseball locked out its players at 12:01 a.m. Eastern Time on Wednesday, December 2, 2026, after the collective bargaining agreement expired with no new deal. MLB.com reported that further free-agent signings and trades have to wait.

The 2027 regular season is on the official schedule. The Yankees' home opener is Thursday, March 25, 2027, against Toronto at Yankee Stadium, 1:35 p.m. Eastern Time. The last scheduled game is Sunday, September 26, at Baltimore. Twenty games still have no start time. No game has a published TV or streaming assignment in the official feed, so this site does not name YES, Amazon, or a national broadcaster for any of them.

Dates, times, and opponents can still change. The schedule feed does not list these games as cancelled.

## Sources

- [MLB Stats API, Yankees 40-man roster](https://statsapi.mlb.com/api/v1/teams/147/roster?rosterType=40Man), retrieved December 14, 2026
- [MLB Stats API transactions, November 2–December 16, 2026](https://statsapi.mlb.com/api/v1/transactions?teamId=147&startDate=2026-11-02&endDate=2026-12-16)
- [MLB Stats API, 2027 Yankees schedule with broadcast hydrate](https://statsapi.mlb.com/api/v1/schedule?sportId=1&teamId=147&season=2027&gameType=R&hydrate=broadcasts)
- [MLB.com: lockout begins December 2, 2026](https://www.mlb.com/news/mlb-lockout-begins-december-2-2026)
- [MLB.com Yankees schedule](https://www.mlb.com/yankees/schedule)
