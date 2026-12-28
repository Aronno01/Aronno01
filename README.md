<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/signal-hero-dark.svg">
  <img src="./assets/signal-hero.svg" alt="Aronno — I build engineering software. Materials science, numerical methods, tools." width="100%">
</picture>

<p align="center">
  <a href="https://aronno01.github.io/MatLens/"><b>Live lab ↗</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/Aronno01/MatLens"><b>Source ↗</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/Aronno01/MatLens/blob/main/docs/verification.md"><b>Lab notes ↗</b></a>
</p>

I'm Aronno. I build browser-based scientific tools and practical software around materials engineering, numerical analysis and automation. I like work that can be run, inspected and reproduced.

## Start here

- **[01 · Try MatLens](https://aronno01.github.io/MatLens/)** — open the tensile-test analysis workspace; no installation required.
- **[02 · Reproduce a benchmark](https://github.com/Aronno01/MatLens/blob/main/docs/verification.md)** — follow the documented verification steps using the synthetic datasets.
- **[03 · Explore AV-Combiner](https://github.com/Aronno01/AV-Combiner)** — a desktop audio/video combination utility.

## On my workbench / MatLens

<p><b>Latest update: v0.2.0</b> · 54 passing automated tests · educational and exploratory analysis</p>

<a href="https://github.com/Aronno01/MatLens">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/matlens-benchmark-dark.svg">
  <img src="./assets/matlens-benchmark.svg" width="100%" alt="Synthetic tensile benchmark: 160 GPa uncorrected crosshead versus 200 GPa corrected crosshead and direct extensometer.">
</picture>
</a>

The update addresses an important measurement distinction: a crosshead records machine compliance as well as specimen deformation, while a direct extensometer measures specimen extension. The synthetic check verifies the corrected and direct slopes agree at 200 GPa. These data are constructed, not real experimental results.

`JavaScript` · `Numerical analysis` · `SVG / Canvas` · `Local-first`

[**Open MatLens ↗**](https://aronno01.github.io/MatLens/) &nbsp;·&nbsp; [Methodology ↗](https://github.com/Aronno01/MatLens/blob/main/docs/methodology.md) &nbsp;·&nbsp; [Source ↗](https://github.com/Aronno01/MatLens)

### Experiments you can reproduce

| Experiment | Evidence |
| :--- | :--- |
| Machine compliance | [Synthetic crosshead data](https://github.com/Aronno01/MatLens/blob/main/examples/synthetic-crosshead.csv): 160 GPa uncorrected, 200 GPa corrected |
| Direct measurement | [Extensometer data](https://github.com/Aronno01/MatLens/blob/main/examples/synthetic-extensometer.csv): 200 GPa; invalid double correction blocked |
| Numerical verification | [Verification guide](https://github.com/Aronno01/MatLens/blob/main/docs/verification.md): regression, sensitivity and proof stress |

## Other selected work

<a href="https://github.com/Aronno01/AV-Combiner">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/av-flow-dark.svg">
  <img src="./assets/av-flow.svg" width="100%" alt="AV-Combiner: two streams, one output. Python and FFmpeg.">
</picture>
</a>

**[AV-Combiner ↗](https://github.com/Aronno01/AV-Combiner)** — media utility for joining video and audio using FFmpeg.

## Toolkit

- **Build:** JavaScript · Python · HTML/CSS · SVG · FFmpeg.
- **Explore:** mechanical behaviour · experimental data · numerical methods · engineering visualization.

**Define. Model. Test. Document.**

---
<sub>Aronno01 / Selected work, reproducible examples and ongoing learning.</sub>
