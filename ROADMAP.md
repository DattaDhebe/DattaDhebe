# Open-source roadmap

[Datta Dhebe](https://github.com/DattaDhebe) · [Engineering notes](NOTES.md)

## Available now

Each challenge includes English and Spanish instructions and a result card you can save and share yourself.

| Project | What you can do | English | Español |
| :--- | :--- | :--- | :--- |
| [APE](https://github.com/DattaDhebe/ape) | Compare how a coding agent fixes the same double-click bug with two sets of instructions. Check your work locally. | [Fix the button](https://dattadhebe.github.io/ape/#practice) | [Corregir el botón](https://dattadhebe.github.io/ape/#practice/es) |
| [StockLab](https://github.com/DattaDhebe/stocklab) | Change simulated costs and compare two groups of fictional stocks in your browser. | [Run the replay](https://dattadhebe.github.io/stocklab/) | [Repetir la simulación](https://dattadhebe.github.io/stocklab/es/) |
| [DashDOM](https://github.com/DattaDhebe/dashdom) | Choose the CSS selector that returns two route names, then limit the result to the first match. | [Select the routes](https://dattadhebe.github.io/dashdom/) | [Elegir las rutas](https://dattadhebe.github.io/dashdom/?lang=es) |
| [RelDoc](https://github.com/DattaDhebe/reldoc) | Find a missing Android library and test a size limit against recorded builds. | [Check the release](https://dattadhebe.github.io/reldoc/challenge/) | [Revisar la versión](https://dattadhebe.github.io/reldoc/challenge/?lang=es) |

## Where you can contribute

Check the project’s issues for the latest discussion before starting. A short example in your preferred language is welcome.

- **Language review** · [APE #2](https://github.com/DattaDhebe/ape/issues/2) asks whether a shorter instruction makes the priority of a duplicate charge ambiguous. Reply with your reasoning. No coding required.
- **Python documentation** · Try the [two sample CSV files in StockLab #3](https://github.com/DattaDhebe/stocklab/pull/3/files). Can you reproduce the duplicate error and recover three rows without changing either original file?
- **HTML examples** · [Suggest a DashDOM test case](https://github.com/DattaDhebe/dashdom/issues/new) with a few lines of fictional HTML, a CSS selector and the text it should return.
- **Spanish documentation** · Compare [RelDoc’s Spanish explanation](https://github.com/DattaDhebe/reldoc/pull/2/files) with the [recorded measurements](https://github.com/DattaDhebe/reldoc/blob/main/docs/evidence/windows-2026-12-27.txt). Does the example make it clear why lowering the limit by one byte affects only the two ARM64 profiles?

## Ideas for the next round

These are proposals for discussion. There are no scheduled release dates.

| Project | Proposed improvement | How to evaluate it |
| :--- | :--- | :--- |
| APE | Extend the language comparison with examples suggested by readers. | Keep the original benchmark fixed and publish the new cases separately with the expected decisions. |
| StockLab | Add a second fictional market replay. | Show the input assumptions and reproduce every displayed metric with the local CLI. |
| DashDOM | Add a page that fills in route names after a form submission. | Check that the agent waits for both routes and reads them in document order. |
| RelDoc | Add a second packaging case. | Include baseline, candidate and rebuilt APK evidence so readers can verify the affected device and the fix. |

[Propose an APE example](https://github.com/DattaDhebe/ape/issues/1) · [StockLab issues](https://github.com/DattaDhebe/stocklab/issues) · [DashDOM issues](https://github.com/DattaDhebe/dashdom/issues) · [RelDoc issues](https://github.com/DattaDhebe/reldoc/issues)
