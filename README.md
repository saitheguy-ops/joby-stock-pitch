# JOBY stock pitch builder

A web app that builds a sourced investment pitch on Joby Aviation (NYSE: JOBY), an eVTOL air-taxi company. It pulls live data from SEC EDGAR, Yahoo Finance and Google News, values the company with a scenario DCF you can edit, and puts the case on one printable page. Every number links to its source and date, and if a source is down the app says so instead of guessing.

![Briefing page](docs/screenshots/briefing.png)

| Valuation | Financials | Pitch | Mobile (dark) |
| --- | --- | --- | --- |
| ![Valuation](docs/screenshots/valuation.png) | ![Financials](docs/screenshots/financials.png) | ![Pitch](docs/screenshots/pitch.png) | ![Mobile](docs/screenshots/mobile-briefing.png) |

## Why this was hard

Joby isn't profitable and its air-taxi business has no revenue yet. Its current revenue (about $53M in 2025, mostly Blade charter flights) says little about the network it's building, so P/E, revenue multiples and a normal DCF don't work. I used these instead:

- Cash runway: how long Joby can operate before it needs more money
- Burn and dilution: how fast it spends, and how much shareholders get diluted when it raises
- Certification: how close it is to FAA approval to carry paying passengers
- Fleet scenarios: bear/base/bull models of how many aircraft it could fly and what each could earn
- Reverse DCF: how big Joby has to get to justify today's price

## Findings (Nov 4, 2026, before Q3 results)

- At about $5.16, the price assumes about 2,640 aircraft in service by 2035. My base case has 800. My probability-weighted value is $4.19, 19% below the price, which is a SELL under my ±15% rule. ([Yahoo Finance](https://finance.yahoo.com/quote/JOBY/))
- $2.26B of cash against $202M of quarterly burn is about 11 quarters of runway, or about 9 after the pending Resonant acquisition. The share count is up 64% since Aug 2021, and a $750M at-the-market program means more dilution. ([10-Q](https://www.sec.gov/Archives/edgar/data/1819848/000181984826000435/joby-20260630.htm), [8-K](https://www.sec.gov/Archives/edgar/data/1819848/000162828026055505/joby-20260808.htm), [424B5](https://www.sec.gov/Archives/edgar/data/1819848/000162828026055507/atm424b5.htm))
- Joby says it's about 75% through stage 4 of 5 of FAA type certification and is aiming for first passengers in 2026. ([10-Q](https://www.sec.gov/Archives/edgar/data/1819848/000181984826000435/joby-20260630.htm))

## Pages

- Briefing (`/`): the current call, a scorecard, what changed, upcoming events and things to watch
- Overview: price chart, market cap, shares and runway
- Financials: statements from SEC filings, with cash, burn and share-count charts
- Valuation: editable bear/base/bull DCF, sensitivity grid, reverse DCF and comps ([walkthrough](docs/VALUATION.md))
- News & Catalysts: tagged headlines, earnings date and milestones from filings
- Risks: seven themes from the 10-K risk factors
- The Pitch: one printable page from [`content/pitch.md`](content/pitch.md)

## What I learned

- A company with no revenue needs scenarios, not one forecast. It also showed how much rests on judgment: $3.69 of my $4.19 target comes from the bull case alone.
- Asking "what does the price assume?" gives one concrete number (2,640 aircraft) that anyone can argue with.
- For a company burning $200M a quarter, runway and dilution matter as much as the business itself.
- Reading the 10-K, 10-Qs and 8-Ks directly taught me that every claim in a pitch needs a source and a date.
- Automated labels need checking. My keyword rules tagged "Air Force raises Joby's autonomy bet to $37M" as a stock offering. It was a contract.
- Analysis goes stale fast. Joby reported Q3 the day I finished the first draft, so everything in the app shows an as-of date.

## Run it

```bash
npm install && npm run dev
```

Open http://localhost:3000. No API keys needed. `npm run snapshot` pulls fresh data, and `npm test` runs the unit tests for the valuation math. To update the briefing, tell Claude Code "refresh the Joby briefing" and it follows [docs/REFRESH.md](docs/REFRESH.md). It deploys to Vercel's free tier with no setup.

Built with Next.js 16, TypeScript, Tailwind CSS, Recharts, `yahoo-finance2` and Vitest. Financials come straight from SEC XBRL filings instead of a data vendor, and each source is cached for about an hour.
