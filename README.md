<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/project-keys-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/project-keys-light.svg">
  <img src="./assets/project-keys-light.svg" width="100%" alt="Datta Dhebe · Backend engineering and applied AI · Creator of APE, StockLab and RelDoc">
</picture>

<div align="center">

Information Technology Analyst at **NTT DATA** · **6+ years in software development**<br>
I build backend services and tools that developers and AI agents can run locally.

[**APE challenge**](https://dattadhebe.github.io/ape/#start) &nbsp; · &nbsp; [**StockLab challenge**](https://dattadhebe.github.io/stocklab/) &nbsp; · &nbsp; [**RelDoc challenge**](https://dattadhebe.github.io/reldoc/challenge/) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/dattadhebe/) &nbsp; · &nbsp; [**♡ Sponsor**](https://github.com/sponsors/DattaDhebe) &nbsp; · &nbsp; [Brave Rewards](#brave-rewards)

</div>

## [APE](https://github.com/DattaDhebe/ape) · Agent Prompt Engineer

**Can a coding agent prevent a duplicate save and still let you retry?** APE turns rough requests into reusable prompts. Try the same task in two copies of the sample project, with APE’s rule in just one.

> Fix the Save button so a double-click sends just one request. Let me retry if saving fails.

<a href="https://dattadhebe.github.io/ape/#start">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ape-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/ape-light.svg">
  <img src="./assets/ape-light.svg" width="100%" alt="The first click sends one request. A second click during the save sends no extra request. If the save fails, the user can retry.">
</picture>
</a>

[**Run the challenge →**](https://dattadhebe.github.io/ape/#start) · [Inspect the sample code](https://github.com/DattaDhebe/ape/tree/main/examples/save-button) · [Compare costs](https://dattadhebe.github.io/ape/compare/) · [MIT license](https://github.com/DattaDhebe/ape/blob/main/LICENSE) · [♡ Sponsor APE](https://github.com/sponsors/DattaDhebe)

The community-run [Claude Skills Registry](https://majiayu000.github.io/claude-skill-registry/?q=agent-prompt-engineer) [published](https://github.com/majiayu000/claude-skill-registry-core/issues/631#issuecomment-8095683047) my [`agent-prompt-engineer`](https://github.com/DattaDhebe/ape/tree/main/skills/agent-prompt-engineer) skill.

Across [216 local sessions](https://dattadhebe.github.io/ape/grounded/) with Codex and Claude Code, I compared three instruction sets and counted failed attempts in the cost of each correct result.

<details>
<summary><strong>APE findings</strong> · Cost, test feedback and shorter project guides</summary>

- In the [216-session comparison](https://github.com/DattaDhebe/ape/blob/main/eval/agent/grounded/README.md), the current rule increased estimated cost per success for both agents on the local task mix.
- [144 local sessions](https://dattadhebe.github.io/ape/reporter/two-checks.html) explored how automatic checks affected verified repairs.
- [64 local sessions](https://dattadhebe.github.io/ape/defer/) tested what happened when examples moved out of the main guide. Both agents got fewer tasks right on the first attempt.

</details>

## [StockLab](https://github.com/DattaDhebe/stocklab) · Stock research for people and AI agents

**Do the top three still beat the full group when costs double?** Compare two strategies in a fictional US market. Change the trading costs and see whether the strategy with the higher win rate also earns the higher net return.

<a href="https://dattadhebe.github.io/stocklab/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stocklab-replay-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/stocklab-replay-light.svg">
  <img src="./assets/stocklab-replay-light.svg" width="100%" alt="StockLab simulation with fictional prices in 2025. Cumulative net return fell from 13.97% at 0.20% cost to 6.93% at 0.40% cost.">
</picture>
</a>

[**Run the challenge →**](https://dattadhebe.github.io/stocklab/) · [How the replay works](https://github.com/DattaDhebe/stocklab/blob/main/docs/replay.md) · [Connect an agent](https://github.com/DattaDhebe/stocklab/blob/main/docs/agents.md) · [♡ Sponsor StockLab](https://github.com/sponsors/DattaDhebe)

<details>
<summary><strong>Reproduce both simulations</strong> · Python 3.11+ and fictional data</summary>

From the root of [the StockLab version used for this chart](https://github.com/DattaDhebe/stocklab/tree/a33b18981ad07492838cb81d616fbb9a84ffcbec), generate the sample prices once. Both runs select up to three stocks per window and cover 50 windows of five sessions each.

```sh
python -m stock_pick_lab demo --market us --output demo.csv
python -m stock_pick_lab backtest --data demo.csv --as-of 2025-12-31 --benchmark INDEX:DEMO_US --limit 3 --horizon 5 --cost-bps 20
python -m stock_pick_lab backtest --data demo.csv --as-of 2025-12-31 --benchmark INDEX:DEMO_US --limit 3 --horizon 5 --cost-bps 40
```

Doubling round-trip costs from 0.20% to 0.40% reduced profitable trades from **57 to 52 out of 96** for the top-three strategy. Compare `picks.wins`, `picks.resolved_trades` and `picks.total_return_pct`. These simulated results illustrate the effect of costs on fictional prices.

</details>

## [RelDoc](https://github.com/DattaDhebe/reldoc) · Android and Flutter release checks

**Would you ship a build that got 446 bytes smaller?** Find the device that lost a native library, decide what the rebuilt APKs prove, then set the smallest download growth limit that passes a separate size check.

<a href="https://dattadhebe.github.io/reldoc/challenge/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/reldoc-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/reldoc-light.svg">
  <img src="./assets/reldoc-light.svg" width="100%" alt="RelDoc checks for libvoice.so. All four profiles pass at baseline, the ARMv7 profile fails in the candidate, and all four pass after the fix.">
</picture>
</a>

[**Run the challenge →**](https://dattadhebe.github.io/reldoc/challenge/) · [Live demo](https://dattadhebe.github.io/reldoc/) · [View the build log](https://github.com/DattaDhebe/reldoc/blob/main/docs/evidence/windows-2026-12-27.txt) · [Benchmarks](https://github.com/DattaDhebe/reldoc#benchmarks) · [♡ Sponsor RelDoc](https://github.com/sponsors/DattaDhebe)

The challenge and live demo use recorded Android build results. No installation or uploads needed.

## Other projects

| Project | What you can try |
| :--- | :--- |
| [**RecallOps**](https://github.com/DattaDhebe/recallops) | [Run the local API demo](https://github.com/DattaDhebe/recallops#exact-local-api-demo) to find similar incidents and inspect the evidence for each match. [Local setup](https://github.com/DattaDhebe/recallops#local-quick-start) uses Python and SQLite. Cloud validation is pending. |
| [**Student Health ML**](https://github.com/DattaDhebe/student-health-risk-analytics) | [Check a prediction export](https://github.com/DattaDhebe/student-health-risk-analytics#try-it-without-data-or-credentials) or [review the CatBoost baseline](https://github.com/DattaDhebe/student-health-risk-analytics#verified-reference-result), which reached 94.91% balanced accuracy on synthetic data. |
| [**AI Lead Agent**](https://github.com/DattaDhebe/dhebe-ai-lead-agent) | [Track leads in Flutter](https://github.com/DattaDhebe/dhebe-ai-lead-agent#features) and review a WhatsApp reply drafted by Gemini before sending it manually. |
| [**TTS Humanize**](https://github.com/DattaDhebe/tts_humanize) | [Prepare transcribed audio](https://github.com/DattaDhebe/tts_humanize#workflow), check the dataset and train a VITS speech model with Coqui TTS and PyTorch. |
| [**Résumé Builder**](https://github.com/DattaDhebe/resume_builder) | [Run the Flutter app](https://github.com/DattaDhebe/resume_builder#quick-start) to preview a PDF in three layouts or [tour the code](https://github.com/DattaDhebe/resume_builder#a-guided-code-tour). |

<details>
<summary><strong>More projects</strong> · Speech, Android, NLP and developer tools</summary>

| Project | What to explore |
| :--- | :--- |
| [Personal Voice TTS](https://github.com/DattaDhebe/personal-voice-tts#train-and-generate-speech) | Choose a checkpoint and generate speech with a trained VITS model. |
| [Samsung Smart TV Remote](https://github.com/DattaDhebe/samsung_remote#code-tour) | Trace a button press to an infrared command on a compatible Android phone. |
| [Rumor Detection](https://github.com/DattaDhebe/Rumor-Detection-Project#explore-the-project) | Explore a historical Django and LSTM research prototype for social conversations. |

**Other work with private source code**

- **CodeMe** is a local coding assistant with repository search, Git context and approval controls for edits and commands.
- **DhebeVoice** reads text, EPUB, PDF and web content aloud on Android.
- **Dhebe Studios** brings together PDF, image, encoding and developer utilities.

</details>

<details>
<summary><strong>Engineering toolkit</strong> · Backend, cloud, AI and mobile</summary>

| Focus | Technologies |
| :--- | :--- |
| Backend | Python · FastAPI · C# · ASP.NET Core · Java · Spring Boot |
| Cloud and data | Azure Functions · Storage Queues · SQL · MongoDB · SQLite |
| Developer tools | Rust · Command-line tools · MCP servers · GitHub Actions |
| Applied AI | RAG · Ollama · PyTorch · CatBoost · Speech synthesis |
| Web and mobile | Angular · TypeScript · Flutter · REST APIs · Role-based access |

</details>

## Brave Rewards

To support APE, StockLab or RelDoc with BAT, open [my GitHub profile](https://github.com/DattaDhebe) in Brave and select the BAT icon in the address bar. If the panel shows a blue checkmark next to **@DattaDhebe**, choose **Contribute**. Otherwise, you can use [GitHub Sponsors](https://github.com/sponsors/DattaDhebe).

## Connect

<div align="center">

Open to collaboration on **backend engineering**, **AI developer tools** and **applied ML**.

[**Connect on LinkedIn ↗**](https://www.linkedin.com/in/dattadhebe/) &nbsp; · &nbsp; [Explore my repositories](https://github.com/DattaDhebe?tab=repositories)

</div>
