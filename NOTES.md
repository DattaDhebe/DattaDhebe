# Engineering notes

[Profile](https://github.com/DattaDhebe) · [Project roadmap](ROADMAP.md)

## APE

**Does a shorter instruction save money when the answer has to be right?** I compared the original instructions, APE’s released rule and a shorter candidate across [216 local sessions](https://dattadhebe.github.io/ape/grounded/). I counted failed attempts in the cost of each success.

| Change from the original instructions | Codex | Claude Code |
| :--- | ---: | ---: |
| Released rule | +36.3% | +9.0% |
| Shorter candidate | +0.1% | −5.9% |

These estimates use discounted cache prices for the local test mix. Both clients lost one repair they had previously passed. The shorter candidate missed the decision threshold, so I kept the existing setup. [Read the test plan and results](https://github.com/DattaDhebe/ape/blob/main/eval/agent/grounded/README.md).

Two related experiments explored [automatic checks across 144 sessions](https://dattadhebe.github.io/ape/reporter/two-checks.html) and [moving examples out of a project guide across 64 sessions](https://dattadhebe.github.io/ape/defer/). In the latter, both agents got fewer tasks right on the first attempt.

The community-run [Claude Skills Registry](https://majiayu000.github.io/claude-skill-registry/?q=agent-prompt-engineer) [published](https://github.com/majiayu000/claude-skill-registry-core/issues/631#issuecomment-8095683047) my [`agent-prompt-engineer`](https://github.com/DattaDhebe/ape/tree/main/skills/agent-prompt-engineer) skill.

## StockLab

**Does the group with the higher win rate also earn the higher return?** In this fictional US market, the full group won more often at both costs. The three highest-ranked stocks earned the higher net return in both runs.

| Round-trip cost | Top three win rate | Full group win rate | Top three net return | Full group net return |
| :--- | ---: | ---: | ---: | ---: |
| 0.20% | 59.38% | 60.91% | +13.97% | +11.69% |
| 0.40% | 54.17% | 55.45% | +6.93% | +4.79% |

[Replay the simulation](https://dattadhebe.github.io/stocklab/) or use Python 3.11 or later.

From the root of [the StockLab version used for this chart](https://github.com/DattaDhebe/stocklab/tree/a33b18981ad07492838cb81d616fbb9a84ffcbec), generate the sample prices once. Both runs select up to three stocks per window and cover 50 windows of five sessions each.

```sh
python -m stock_pick_lab demo --market us --output demo.csv
python -m stock_pick_lab backtest --data demo.csv --as-of 2025-12-31 --benchmark INDEX:DEMO_US --limit 3 --horizon 5 --cost-bps 20
python -m stock_pick_lab backtest --data demo.csv --as-of 2025-12-31 --benchmark INDEX:DEMO_US --limit 3 --horizon 5 --cost-bps 40
```

Doubling round-trip costs from 0.20% to 0.40% reduced profitable trades from **57 to 52 out of 96** for the top-three strategy. Compare `picks.wins`, `picks.resolved_trades` and `picks.total_return_pct`. These simulated results illustrate the effect of costs on fictional prices.

## DashDOM

**How does an agent get just the first route name?** In the [selector challenge](https://dattadhebe.github.io/dashdom/), the page has a title, two route headings and two departure times. After navigation, use the same CSS selector in both calls to `dashdom_extract` and change only the limit.

| Arguments | Text returned in document order |
| :--- | :--- |
| `{"selector":"h2","text_only":true}` | Night trains, Ferry routes |
| `{"selector":"h2","text_only":true,"limit":1}` | Night trains |

The selector skips the title and both departure times. The first heading in the HTML wins even though the ferry leaves earlier in the day. The browser challenge simulates the matches locally. To see how DashDOM handles a page that changes after a form submission, [follow the MCP session](https://github.com/DattaDhebe/dashdom#follow-a-session).

[Read the tool reference](https://github.com/DattaDhebe/dashdom/blob/main/docs/SPEC.md) · [Inspect the Rust implementation](https://github.com/DattaDhebe/dashdom/blob/main/src/document.rs)

## RelDoc

**Why did the ARMv7 download shrink by 446 bytes?** The bundle still contained the audio library. The APKs chosen for ARMv7 lacked `lib/armeabi-v7a/libvoice.so`. All four profiles received the library after the rebuild. This verifies the package contents. Running the app on a device is a separate test.

[Inspect the recorded build](https://github.com/DattaDhebe/reldoc/blob/main/docs/evidence/windows-2026-12-27.txt) · [Compare device profiles](https://dattadhebe.github.io/reldoc/) · [Review the benchmarks](https://github.com/DattaDhebe/reldoc#benchmarks)
