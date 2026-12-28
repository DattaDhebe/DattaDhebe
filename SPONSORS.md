[![A sponsor’s heart connects to APE, StockLab, DashDOM and RelDoc.](./assets/sponsors/routes.svg)](https://github.com/DattaDhebe)

## Sponsor APE, StockLab, DashDOM and RelDoc

I’m Datta, a backend engineer. I build open-source tools for coding agents, stock research, fast web automation and mobile release checks. Try all four projects for free.

| [Monthly](https://github.com/sponsors/DattaDhebe?frequency=recurring) | [One-time](https://github.com/sponsors/DattaDhebe?frequency=one-time) |
| :---: | :---: |
| [![Select $5 a month. An example moves from a setup guide to a terminal and passes a check.](./assets/sponsors/tiers/guides.svg)](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703505)<br>[**$5 · Guides and examples**](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703505) | [![Select $10 one time. A magnifying glass follows a row of tests to find a failure.](./assets/sponsors/tiers/test-cases.svg)](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703508)<br>[**$10 · New test cases**](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703508) |
| [![Select $25 a month. Four animated gauges illustrate benchmark runs for APE, StockLab, DashDOM and RelDoc.](./assets/sponsors/tiers/benchmarks.svg)](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703506)<br>[**$25 · Regular benchmarks**](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703506) | [![Select $50 one time. The same example runs through A and B for a side-by-side comparison.](./assets/sponsors/tiers/comparisons.svg)](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703507)<br>[**$50 · Side-by-side comparisons**](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703507) |

- **[$5 a month · Guides and examples](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703505)** · Help keep setup guides and examples current for APE, StockLab, DashDOM and RelDoc so anyone can run them locally.
- **[$10 one time · New test cases](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703508)** · Help test how APE handles retries, how StockLab handles higher fees, how DashDOM reads changing pages and how RelDoc catches missing libraries.
- **[$25 a month · Regular benchmarks](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703506)** · Support benchmarks for APE’s cost per correct result, StockLab’s returns after fees, DashDOM’s task completion time and RelDoc’s device compatibility.
- **[$50 one time · Side-by-side comparisons](https://github.com/sponsors/DattaDhebe/sponsorships?tier_id=703507)** · Help compare prompts in APE, strategies after fees in StockLab, browser task results in DashDOM and Android builds before and after a fix in RelDoc.

### [<img src="./assets/ape-logo.svg" width="24" height="24" alt=""> APE · Agent Prompt Engineer](https://github.com/DattaDhebe/ape)

**When can a coding agent skip a retry?** In a local replay, APE could have avoided 43 retries by reading JSON inside a Markdown code block. Two of those replies still had wrong values. That’s why I check the answers as well as the format.

[![In a local JSON replay, APE’s object check would have reduced model calls from 107 to 64 by skipping 43 retries.](./assets/sponsors/retries.svg)](https://dattadhebe.github.io/ape/accept/#object-retry)

[Try the APE challenge](https://dattadhebe.github.io/ape/#practice) · [See the retry study](https://dattadhebe.github.io/ape/accept/#object-retry) · [Explore 216 local sessions](https://dattadhebe.github.io/ape/grounded/)

### [<img src="./assets/stocklab-logo.svg" width="24" height="24" alt=""> StockLab](https://github.com/DattaDhebe/stocklab)

**Can a strategy win less often and still finish ahead?** In StockLab’s fictional market, the top three stocks had a lower win rate than the full pool but earned a higher net return. Change the trading costs to see if the lead holds.

[![At 0.40% round-trip cost, the top three won 54.17% of trades and returned 6.93%. The full pool won 55.45% and returned 4.79%. Fictional US prices, 2025.](./assets/sponsors/rankings.svg)](https://dattadhebe.github.io/stocklab/)

[Try the StockLab challenge](https://dattadhebe.github.io/stocklab/) · [See the method](https://github.com/DattaDhebe/stocklab/blob/main/docs/replay.md)

### [<img src="./assets/dashdom-logo.svg" width="38" height="24" alt=""> DashDOM](https://github.com/DattaDhebe/dashdom)

**I built DashDOM for AI agents that need speed.** This headless Rust browser runs JavaScript, fills out forms and returns structured data over MCP without drawing a page on screen.

DashDOM v0.1.0 finished 20 local tasks in a median of **102.5 ms**, compared with **1,407.8 ms** for Chrome for Testing. That’s **13.7× as fast** on this workload.

[![DashDOM speedup on 20 local tasks. 11.7× vs WebKit, 13.7× vs Chrome for Testing, 17.9× vs Brave, 18.7× vs Edge and 24.5× vs Firefox.](https://raw.githubusercontent.com/DattaDhebe/dashdom/b5ccfee924d00ab7e5690ff67b1839db614e8c2e/assets/browser-times.svg)](https://dattadhebe.github.io/dashdom/browsers.html)

All six browsers passed 1,600 tasks each over 80 warm rounds on one Windows 11 PC. DashDOM used MCP and the others used Playwright. Timings exclude startup and public network traffic.

[Compare browsers](https://dattadhebe.github.io/dashdom/browsers.html) · [Method and data](https://github.com/DattaDhebe/dashdom/blob/b5ccfee924d00ab7e5690ff67b1839db614e8c2e/docs/BENCHMARKS.md#browser-comparison-on-windows) · [Try the DashDOM challenge](https://dattadhebe.github.io/dashdom/) · [Español](https://dattadhebe.github.io/dashdom/?lang=es) · [Follow an MCP session](https://github.com/DattaDhebe/dashdom#follow-a-session)

### [<img src="./assets/reldoc-logo.svg" width="24" height="24" alt=""> RelDoc](https://github.com/DattaDhebe/reldoc)

**Why did the estimated Android download shrink by 446 bytes?** The APKs for one ARMv7 device profile were missing `libvoice.so`. RelDoc caught the gap and verified that the rebuilt package included the library.

[![The ARMv7 download estimate fell from 9,253 to 8,807 bytes. The missing libvoice.so returns in the rebuilt package.](./assets/sponsors/package.svg)](https://dattadhebe.github.io/reldoc/challenge/)

[Try the RelDoc challenge](https://dattadhebe.github.io/reldoc/challenge/) · [Open the live demo](https://dattadhebe.github.io/reldoc/)

---

All four projects are free and MIT-licensed. Thank you for helping me keep the code, examples and test results public.
