<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/signal-hero-dark.svg">
  <img src="./assets/signal-hero.svg" alt="Aronno — I build engineering software. Materials science, numerical methods, tools." width="100%">
</picture>

I’m Aronno. I build scientific software for materials engineering, numerical analysis and practical automation. I focus on tools you can run, inspect and reproduce.

## Start here

- **[Try MatLens ↗](https://aronno01.github.io/MatLens/)** — tensile-test analysis in your browser, no installation.
- **[Reproduce a benchmark ↗](https://github.com/Aronno01/MatLens#try-the-scientific-workflow)** — use the same synthetic data and settings.
- **[Explore AV-Combiner ↗](https://github.com/Aronno01/AV-Combiner)** — a Windows utility for joining video and audio.

## 01 / MatLens

**Scientific tensile analysis** · v0.2.0 · [54 passing automated tests](https://github.com/Aronno01/MatLens/blob/main/docs/verification.md)

MatLens turns force–extension or stress–strain observations into fitted mechanical properties, residual plots, sensitivity analyses and reproducible exports. Processing stays in your browser. It is an educational and exploratory tool, not a certified testing system.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/benchmark-readable-dark.svg">
  <img src="./assets/benchmark-readable.svg" width="100%" alt="Synthetic tensile benchmark: corrected crosshead and direct extensometer reach 200 MPa at 0.100% strain (200 GPa); uncorrected crosshead at 0.125% (160 GPa).">
</picture>

**160 → 200 GPa:** accounting for machine compliance recovers the intended synthetic specimen stiffness. A direct extensometer needs no machine correction. The chart uses synthetic data, not experimental results.

[**Open MatLens ↗**](https://aronno01.github.io/MatLens/) · [Source](https://github.com/Aronno01/MatLens) · [Methodology](https://github.com/Aronno01/MatLens/blob/main/docs/methodology.md)

### Reproduce it yourself

Use a rectangular specimen of **10 × 2 mm** and **50 mm** gauge length. Import as raw force–extension with the correct measurement source.

- [Crosshead data](https://github.com/Aronno01/MatLens/blob/main/examples/synthetic-crosshead.csv): stiffness **0 N/mm → 160 GPa**; **320,000 N/mm → 200 GPa**.
- [Extensometer data](https://github.com/Aronno01/MatLens/blob/main/examples/synthetic-extensometer.csv): **0 N/mm → 200 GPa**; positive stiffness is rejected.
- [Full verification record](https://github.com/Aronno01/MatLens/blob/main/docs/verification.md): regression, sensitivity, proof stress and test instructions.

## 02 / AV-Combiner

**Two streams. One output.** A desktop tool for combining video and audio with FFmpeg, including stream-copy when formats are compatible.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/av-readable-dark.svg">
  <img src="./assets/av-readable.svg" width="100%" alt="Video and audio inputs feed FFmpeg to produce a single output file.">
</picture>

[**Windows release ↗**](https://github.com/Aronno01/AV-Combiner/releases/tag/v1.0.0) · [Source & setup](https://github.com/Aronno01/AV-Combiner)

## Toolkit

- **Build:** JavaScript · Python · HTML/CSS · SVG · FFmpeg.
- **Explore:** mechanics of materials · experimental data · numerical methods · engineering visualization.

**Define. Model. Test. Document.**
