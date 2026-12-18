# JOBY stock pitch builder

A web app that builds a sourced investment pitch on Joby Aviation (NYSE: JOBY). Joby makes eVTOL air taxis and has no air-taxi revenue yet, so P/E and normal DCFs don't work. I valued it on cash runway, dilution, FAA certification progress and bear/base/bull fleet scenarios instead.

It pulls live data from SEC EDGAR, Yahoo Finance and Google News, and every number links to its source and date. The home page is a briefing with the current call. The other tabs cover the overview, financials, valuation (editable DCF and reverse DCF), news, risks and a one-page printable pitch.

![Briefing page](docs/screenshots/briefing.png)

| Valuation | Financials | Pitch | Mobile (dark) |
| --- | --- | --- | --- |
| ![Valuation](docs/screenshots/valuation.png) | ![Financials](docs/screenshots/financials.png) | ![Pitch](docs/screenshots/pitch.png) | ![Mobile](docs/screenshots/mobile-briefing.png) |

## Findings (Nov 4, 2026)

- At about $5.16, the stock price assumes about 2,640 aircraft flying by 2035. My base case has 800. My probability-weighted value is $4.19, so the call is SELL.
- Joby has about 11 quarters of cash left at its current burn, and the share count is up 64% since 2021, with more dilution likely.
- It's about 75% through stage 4 of 5 of FAA certification.

Sources and the full math are on the Valuation page and in [docs/VALUATION.md](docs/VALUATION.md).

## What I learned

- A company with no revenue needs scenarios, not one forecast. $3.69 of my $4.19 target comes from the bull case alone.
- Asking "what does the price assume?" gives one concrete number to argue about.
- Keyword rules are easy to fool. Mine tagged "Air Force raises Joby's autonomy bet to $37M" as a stock offering. It was a contract.

## Run it

```bash
npm install && npm run dev
```

No API keys needed. `npm run snapshot` pulls fresh data, and telling Claude Code "refresh the Joby briefing" updates the briefing by following [docs/REFRESH.md](docs/REFRESH.md).

Built with Next.js 16, TypeScript, Tailwind, Recharts and Vitest.
