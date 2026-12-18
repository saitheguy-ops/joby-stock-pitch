# JOBY stock pitch builder

A web app that builds a sourced investment pitch on Joby Aviation (NYSE: JOBY). Joby makes eVTOL air taxis, and its air-taxi business has no revenue yet. The app pulls live data from SEC EDGAR, Yahoo Finance and Google News, values the company with a scenario DCF you can edit, and puts the case on one printable page. Every number links to its source and date. If a source is down, the app says so instead of guessing.

The home page (`/`) is a briefing with the current call: verdict, price target, a status scorecard, what changed, upcoming events and things to watch. A Claude Code session writes it in [`content/briefing.md`](content/briefing.md) and can only cite facts from [`data/snapshot.json`](data/snapshot.json). The other tabs hold the live details behind it.

To refresh it, tell Claude Code "refresh the Joby briefing". It follows [docs/REFRESH.md](docs/REFRESH.md): run `npm run snapshot`, compare against the last briefing, change the [assumptions](content/assumptions.json) only when there's logged evidence, rewrite the briefing, save a dated copy in `content/briefings/`, run `npm run briefing:check`, lint, tests and build, then push to `main`. No API keys are involved.

![Briefing page](docs/screenshots/briefing.png)

| Valuation | Financials | Pitch | Mobile (dark) |
| --- | --- | --- | --- |
| ![Valuation](docs/screenshots/valuation.png) | ![Financials](docs/screenshots/financials.png) | ![Pitch](docs/screenshots/pitch.png) | ![Mobile](docs/screenshots/mobile-briefing.png) |

## Why this was hard

Joby isn't profitable, and its air-taxi business hasn't earned anything yet. The revenue it does have (about $53M in 2025, mostly Blade charter flights) says little about the air-taxi network it's building. P/E, revenue multiples and a DCF built on today's cash flows all need earnings to start from, so I used different measures:

- Cash runway: how many quarters Joby can keep going before it needs more money
- Cash burn and dilution: how fast it spends, and how much shareholders get diluted each time it raises
- Certification: how close it is to FAA approval to fly paying passengers
- Fleet economics: a bear/base/bull model of how many aircraft it could fly and what each one could earn
- A reverse DCF: how big Joby has to get to justify today's stock price

## Findings (snapshot: Nov 4, 2026, before Q3 2026 results)

- At about $5.16, a reverse DCF that holds my base-case economics fixed needs about 2,640 aircraft in service by 2035. My base case has 800. My probability-weighted value is $4.19, 19% below the price, which is a SELL under the ±15% rule I set up front. Price from [Yahoo Finance](https://finance.yahoo.com/quote/JOBY/); the model is on the Valuation page.
- Joby has $2.26B in cash and short-term investments against $202M of free-cash-flow burn in Q2. That's about 11 quarters of runway, or about 9 after the roughly $450M cash part of the pending Resonant acquisition ([10-Q](https://www.sec.gov/Archives/edgar/data/1819848/000181984826000435/joby-20260630.htm), [8-K](https://www.sec.gov/Archives/edgar/data/1819848/000162828026055505/joby-20260808.htm)). The share count is up 64% since Aug 2021, and a $750M at-the-market program is in place ([424B5](https://www.sec.gov/Archives/edgar/data/1819848/000162828026055507/atm424b5.htm)), so dilution will keep going.
- Joby says it's about 75% through stage 4 of 5 of FAA type certification and is aiming for first passengers in 2026 ([10-Q](https://www.sec.gov/Archives/edgar/data/1819848/000181984826000435/joby-20260630.htm)). The assumptions that move the value most are fleet size at scale, margin, launch year and how fast it ramps.

## Pages

0. Briefing (`/`): verdict, scorecard, what changed, events timeline and things to watch. It warns when the data is more than 14 days old.

The detail pages each open with a live three-line summary, with the long tables and charts in collapsible sections.

1. Overview: the company in its own words, a price chart (1M/1Y/5Y/Max), market cap, shares, 52-week range and runway.
2. Financials: income statement, balance sheet and cash flow from EDGAR XBRL (annual and quarterly), with charts of cash, burn and share count, and the runway and dilution math.
3. Valuation: editable bear/base/bull DCF, probability-weighted target, sensitivity grid, tornado chart, reverse DCF and live comps. [docs/VALUATION.md](docs/VALUATION.md) walks through it.
4. News & Catalysts: a tagged news timeline, the earnings date, dated milestones from filings and recent 8-Ks.
5. Risks: seven risk themes built from the latest 10-K risk factors, live data and headlines.
6. The Pitch: one page rendered from [`content/pitch.md`](content/pitch.md) (labeled DRAFT) next to a live check panel. It prints to PDF cleanly.

## Run it

```bash
npm install && npm run dev
```

Open http://localhost:3000. You don't need any API keys. You can set `SEC_USER_AGENT="Your Name you@example.com"` (see `.env.example`), since the SEC asks automated clients to identify themselves.

```bash
npm test            # unit tests: DCF, probability weighting, runway, dilution, parsing, snapshot, briefing
npm run lint
npm run build
npm run snapshot          # fetch fresh data into data/snapshot.json
npm run snapshot:check    # validate it (sources, dates, 60-day news window, staleness)
npm run briefing:check    # lint content/briefing.md; every URL must be in the snapshot
```

To deploy, import the repo into Vercel (free tier works) with no extra configuration. Set `SIMULATE_OUTAGE=all` (or `sec`, `yahoo`, `news`) locally to see how each page behaves when a source is down.

## Tech stack

- Next.js 16 (App Router, Cache Components) and TypeScript
- Tailwind CSS v4 and Recharts
- `yahoo-finance2`, SEC EDGAR JSON APIs, and Google News RSS via `fast-xml-parser`
- `react-markdown`
- Vitest, plus Playwright for screenshots

## Design choices

- Financials come straight from SEC XBRL instead of a data vendor. Quarterly cash flows are worked out from year-to-date filings (Q2 = H1 − Q1) and flagged in the tables.
- Each data source is cached for about an hour (`use cache` + `cacheLife`), and pages stream data in at request time. Errors are never cached, and the build doesn't need network access.
- The assumptions are mine and labeled as mine. Each has a tooltip saying why it matters. Live inputs (cash, debt, shares, burn, price) are sourced and can't be edited.
- The DCF treats the pending Resonant acquisition as value-neutral, and it only lowers cash in the pro-forma runway. The adjustment lives in `src/lib/adjustments.ts` with its 8-K link.
- News tags come from visible keyword rules, so you can see (and argue with) why a headline counts as a catalyst or a risk.
- Comps are re-checked as still listed on every refresh, and converted to USD when a company reports in another currency.
- If one Yahoo host is blocked on your network, requests retry on Yahoo's other host.
- Dark mode follows the OS, and printing is always light.

## What I learned

- A pre-revenue company needs scenarios, not one forecast. With no air-taxi revenue, P/E and EV/Sales don't say much, so I weighted bear, base and bull DCFs by probability. That also showed how much the answer rests on judgment: $3.69 of my $4.19 target comes from the bull case alone.
- A reverse DCF gives you something concrete to argue about. Asking "what does today's price assume?" instead of "what is it worth?" came out to about 2,640 aircraft in service by 2035, one number anyone can push back on.
- For a company burning about $200M a quarter, cash runway and dilution matter as much as the business. The 10-Q cash balance, the share count on each cover page and the $750M at-the-market program say a lot about how much current shareholders will own later.
- Reading the 10-K risk factors, 10-Qs, 8-Ks and the 424B5 myself taught me where each number comes from, and that every claim in a pitch needs a source and a date.
- Automated labels need a person to check them. My keyword rules tagged "Air Force raises Joby's autonomy bet to $37M" as a stock offering because it matched "raises … $". It was a contract, which is good news.
- Analysis goes stale. Joby reported Q3 results the same day I finished the first draft, so everything in the app shows an as-of date, and the written pitch has to be re-checked after each earnings report.

## Repo map

```
src/lib/        data sources (edgar, yahoo, news, filings), valuation math, metrics, snapshot, briefing parser
src/app/        one folder per page (/ is the Briefing)
content/briefing.md      current briefing; content/briefings/ holds dated copies
content/assumptions.json scenario assumptions + changelog
content/pitch.md         editable one-page pitch
data/snapshot.json       the facts a briefing may cite (npm run snapshot)
docs/REFRESH.md          refresh procedure for Claude Code
docs/VALUATION.md        plain-language valuation walkthrough
tests/          Vitest unit tests
scripts/        snapshot, snapshot-check, briefing-check, screenshots
```
