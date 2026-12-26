<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img src="./assets/hero-dark.svg" width="100%" alt="Datta Dhebe · Backend engineering and applied AI · Creator of APE, Agent Prompt Engineer">
</picture>

<p align="center">
  <img src="./assets/toolkit.svg" width="510" alt="Python · .NET · Java · Azure · Flutter">
</p>

<div align="center">

Information Technology Analyst at **NTT DATA** · **6+ years in software development**<br>
I build backend services and AI tools for testing code and investigating incidents.

**[APE · Agent Prompt Engineer](https://github.com/DattaDhebe/ape)**<br>
The community-run [Claude Skills Registry](https://majiayu000.github.io/claude-skill-registry/?q=agent-prompt-engineer) published my [`agent-prompt-engineer`](https://github.com/DattaDhebe/ape/tree/main/skills/agent-prompt-engineer) skill.

[**Try APE**](https://dattadhebe.github.io/ape/#start) · [Publication confirmation](https://github.com/majiayu000/claude-skill-registry-core/issues/631#issuecomment-8095683047) · [**♡ Sponsor APE**](https://github.com/sponsors/DattaDhebe) · [LinkedIn](https://www.linkedin.com/in/dattadhebe/) · [All repositories](https://github.com/DattaDhebe?tab=repositories)

</div>

---

### `// START_HERE`

| What would you like to try? | Start here | What you need |
| :--- | :--- | :--- |
| Test a coding agent on a double-click bug | [APE challenge](https://dattadhebe.github.io/ape/#start) | Coding agent and Node.js 22 or 24 |
| Compare cost per successful task | [Cost calculator](https://dattadhebe.github.io/ape/compare/) | Browser and usage data from both runs |
| Find a past incident that matches a new one | [RecallOps local setup](https://github.com/DattaDhebe/recallops#local-quick-start) | Python 3.11+ and SQLite, no cloud account |
| Check a model’s prediction export | [Synthetic example](https://github.com/DattaDhebe/student-health-risk-analytics#try-it-without-data-or-credentials) | Python 3.11, sample data included |
| Turn résumé text into a printable PDF | [Résumé Builder setup](https://github.com/DattaDhebe/resume_builder#quick-start) | Flutter and Dart |

---

### `// INSIDE_APE`

**Can an agent prevent a duplicate save and still let you retry?** Give it this request in two identical sample projects, one with APE’s coding rule and one without.

> Fix the Save button so a double-click sends just one request. Let me retry if saving fails.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/save-test-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/save-test-light.svg">
  <img src="./assets/save-test-dark.svg" width="100%" alt="A click starts one save request. A second click while saving must send no extra request. A failed save must enable another attempt.">
</picture>

[**Run the exercise →**](https://dattadhebe.github.io/ape/#start) · [Inspect the sample code](https://github.com/DattaDhebe/ape/tree/main/examples/save-button) · [MIT license](https://github.com/DattaDhebe/ape/blob/main/LICENSE)

I also compared three instruction sets across **[216 local sessions](https://dattadhebe.github.io/ape/grounded/)** with Codex and Claude Code. The study tracks first-attempt accuracy and counts failed attempts when estimating the cost of a correct result.

<details>
<summary><strong>APE findings</strong> · Cost, test feedback and shorter project guides</summary>

- In the [216-session comparison](https://github.com/DattaDhebe/ape/blob/main/eval/agent/grounded/README.md), the current rule increased estimated cost per success for both agents on the local task mix.
- [144 local sessions](https://dattadhebe.github.io/ape/reporter/two-checks.html) explored how automatic checks affected verified repairs.
- [64 local sessions](https://dattadhebe.github.io/ape/defer/) tested what happened when examples moved out of the main guide. Both agents got fewer tasks right on the first attempt.

</details>

---

### `// SELECTED_PROJECTS`

<table>
  <tr>
    <td width="33%" valign="top">
      <code>01 / AGENTS</code>
      <h3><a href="https://github.com/DattaDhebe/ape">APE</a></h3>
      <p>Turn a rough request into a reusable prompt. Check that a rewrite keeps the exceptions that matter.</p>
      <a href="https://github.com/DattaDhebe/ape/tree/main/skills/agent-prompt-engineer"><strong>Read the skill →</strong></a>
    </td>
    <td width="33%" valign="top">
      <code>02 / BACKEND</code>
      <h3><a href="https://github.com/DattaDhebe/recallops">RecallOps</a></h3>
      <p>Find resolved incidents for the same service and review the evidence behind each match. Cloud validation is pending.</p>
      <a href="https://github.com/DattaDhebe/recallops#exact-local-api-demo"><strong>Run the API demo →</strong></a>
    </td>
    <td width="33%" valign="top">
      <code>03 / ML</code>
      <h3><a href="https://github.com/DattaDhebe/student-health-risk-analytics">Student Health ML</a></h3>
      <p>Compare class recall across folds. The CatBoost baseline reached 94.91% balanced accuracy on synthetic data.</p>
      <a href="https://github.com/DattaDhebe/student-health-risk-analytics#verified-reference-result"><strong>Inspect the result →</strong></a>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <code>04 / MOBILE</code>
      <h3><a href="https://github.com/DattaDhebe/dhebe-ai-lead-agent">AI Lead Agent</a></h3>
      <p>Track leads and follow-ups in Flutter. Gemini drafts a WhatsApp reply for you to review and send manually.</p>
      <a href="https://github.com/DattaDhebe/dhebe-ai-lead-agent#features"><strong>Explore the MVP →</strong></a>
    </td>
    <td width="33%" valign="top">
      <code>05 / SPEECH</code>
      <h3><a href="https://github.com/DattaDhebe/tts_humanize">TTS Humanize</a></h3>
      <p>Prepare transcribed audio, check the dataset and train a VITS speech model with Coqui TTS and PyTorch.</p>
      <a href="https://github.com/DattaDhebe/tts_humanize#workflow"><strong>See the workflow →</strong></a>
    </td>
    <td width="33%" valign="top">
      <code>06 / PRODUCTIVITY</code>
      <h3><a href="https://github.com/DattaDhebe/resume_builder">Résumé Builder</a></h3>
      <p>Import career details, edit them locally and preview a PDF in three layouts. Built with Flutter and Hive.</p>
      <a href="https://github.com/DattaDhebe/resume_builder#a-guided-code-tour"><strong>Tour the prototype →</strong></a>
    </td>
  </tr>
</table>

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
| Applied AI | RAG · Ollama · PyTorch · CatBoost · Speech synthesis |
| Web and mobile | Angular · TypeScript · Flutter · REST APIs · Role-based access |

I start with a baseline, test failure cases and document what I can reproduce. In RecallOps, that means showing operators the evidence for a match. In APE, it means counting failures and retries when comparing costs.

</details>

---

### `// CONNECT`

<div align="center">

Open to collaboration on **backend engineering**, **AI developer tools** and **applied ML**.

[**Connect on LinkedIn ↗**](https://www.linkedin.com/in/dattadhebe/) &nbsp; · &nbsp; [Explore my repositories](https://github.com/DattaDhebe?tab=repositories)

</div>
