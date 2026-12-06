---
name: market-wrap
description: Research and write a global cross-asset market wrap (equities, rates, FX, commodities, crypto, volatility/credit, market-moving events, 7-day economic calendar, outlook with scored calls) as a dated HTML page under a base folder, and rebuild that folder's archive page. Run by the market-wrap cloud schedule; use when asked to "run the market wrap", "write today's wrap", or /market-wrap [base-dir].
argument-hint: "[base-dir]"
allowed-tools: [Bash, Read, Write, Edit, Glob, Grep, WebSearch, WebFetch, Agent]
---

# Market Wrap

> Self-describing: fold future learnings into this file directly — never into Claude memory (memory does not transfer between machines). Keep it generic, concise, well-structured.

Arguments: $ARGUMENTS

Paths `scripts/`, `assets/`, `references/` below are relative to this skill's directory; pass them to Bash as absolute paths. Run every script with `python3 -I`. This skill writes files only; committing is the caller's job.

## Steps

1. **Setup.**
   - The base dir is the argument, else `market-wrap` at the repository root. Resolve it to an absolute path.
   - The as-of `date` is `TZ=America/New_York date +%F`: the date of the latest US session close.
   - The edition follows the as-of date: `weekday` Mon–Fri, `weekend` Sat–Sun.
   - The wrap dir is `<base>/wraps/<date>/`; its inputs go in `<wrap>/data/`.
2. **Prices.** Run `scripts/fetch_markets.py --out <data>/markets.json`. Its table is the price truth for the wrap. If it exits non-zero, every price must come from research instead: tag those rows "web" via `extra_rows` and say so in the final report.
3. **Calendar.** Run `scripts/fetch_calendar.py --date <date> --out <data>/calendar.json`. It is the economic calendar's truth: releases, central bank decisions, speeches and auctions, with consensus and prior. If it exits non-zero, it writes no file, `render` shows no fetched rows, and the `calendar` lane researches the whole economic calendar; say so in the final report.
4. **History.** Run `scripts/wrap.py history <base> --before <date>`.
   - `previous.wrap_data.calls` are the calls to score.
   - `previous.wrap_data.outlook_events` holds the event and scenario ids to reuse for events that carry over; `render` then shows each probability's change.
   - When `previous.wrap_data` is null, or lacks those keys because an older wrap used another format, Read that page and take its outlook and calls from the text.
   - Earlier wraps are never edited, renamed or deleted.
5. **Research.** Read `references/research.md`. Spawn its lanes for this edition as parallel subagents in one message. Then run its coordinator checks.
6. **Write.** Read `references/report.md`, then write `<data>/content.json` to its contract. Score the previous calls against `markets.json` and the lane notes.
7. **Render.** Run `scripts/wrap.py render <base> --date <date>`. It writes `<wrap>/index.html`. If it reports contract violations, fix `content.json` and re-run. A re-run on the same date overwrites that page and nothing else.
8. **Archive.** Run `scripts/wrap.py index <base>`: it rebuilds the archive page `<base>/index.html`.
9. **Report.** Reply with the page path, the headline, the takeaways, the scorecard tally, and any fetch that failed.

## Gotchas

- Yahoo answers 429 to a full browser User-Agent; `fetch_markets.py` sends a bare `Mozilla/5.0`. If every Yahoo symbol fails anyway, it is rate limiting: wait a minute and re-run once.
- In a cloud session, a fetch failing with a proxy or "host not allowed" error means the environment's network access blocks the domain, not that the API is down. Say so in the report.
- Session dates differ by market. The dashboard tags any row whose session date is older than most, so a stale close is never presented as today's.
- Futures (`=F`) are Yahoo's continuous contract, which rolls to the next month before expiry. News may quote the expiring contract's settle, which can differ by dollars. Keep the dashboard's figure, and name the contract in prose when the two diverge. The dashboard tags rolled rows "roll": their 1W/1M/YTD and sparkline mix two contracts. Their 1D is Yahoo's own day change on the new contract, which is correct even when it disagrees with the sparkline.
- FXStreet's calendar API answers 401 without `Referer`/`Origin: https://www.fxstreet.com`; `fetch_calendar.py` sends both. TradingEconomics (guest API discontinued, site behind a JS bot challenge), Investing.com and MarketWatch block scripts, so do not try them as fetch sources.
- Non-US yields, the UST 2Y and single stocks are not in the watchlist. They come from the `macro-rates-fx` and `equities` lanes and render as `extra_rows`.
- To change the watchlist, edit `WATCHLIST` in `scripts/fetch_markets.py`. The archive columns are `INDEX_KEYS` in `scripts/wrap.py`. Page styling lives in `assets/wrap.css`, inlined into every wrap and the archive, so a style change reaches only pages rendered after it.
