# RA Pre-Filing Check: Slice of Day Demo

An interactive demo of how I'd approach a monthly Resource Adequacy (RA) compliance showing, built for the Associate Portfolio Management Analyst interview.

**Live demo:** [rishabk18.github.io/ra-prefiling-check](https://rishabk18.github.io/ra-prefiling-check/)

## What it does

1. **Contract data:** 16 mock RA contracts, the kind of result a SQL join between contracts and resource reference data returns.
2. **Validate:** five checks (duplicates, unmapped types, missing NQC, NQC above nameplate, expired contracts) with every fix written to a change log.
3. **Slice of Day:** hourly capacity by resource type against load plus an 18% planning reserve margin, plus a storage charging sufficiency check.
4. **Close the gap:** costed procurement options, with the least-cost plan that clears every hour found automatically.
5. **Filing summary:** a readiness checklist before reviewer sign-off.

The key insight: unvalidated data shows every hour covered. Clean data reveals real shortfalls.

## Tech

Single-file HTML, CSS, and vanilla JavaScript. No dependencies, no build step. Chart drawn as inline SVG.

## Disclaimer

Mock portfolio, illustrative prices, and simplified rules. Independent project, not affiliated with or endorsed by Pacific Gas and Electric Company.

Built by Rishab Kumar | [LinkedIn](https://linkedin.com/in/rishabkumar18) | [Portfolio](https://rishabk18.github.io/RK18.github.io/)
