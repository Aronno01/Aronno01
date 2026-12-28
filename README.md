<picture>
  <img src="./assets/lab-hero.svg" alt="Aronno — Engineering through code. Materials science, scientific software, numerical analysis and automation." width="100%">
</picture>

**I’m Aronno, a Materials Science & Engineering student building tools for scientific analysis and practical automation.**  
I like making engineering ideas tangible: working software, interpretable data, and reproducible results.

[**Launch MatLens**](https://aronno01.github.io/MatLens/) · [Explore my repositories](https://github.com/Aronno01?tab=repositories) · [Reproduce a benchmark](https://github.com/Aronno01/MatLens#try-the-scientific-workflow)

---

## 01 · Flagship project / MatLens

**Scientific tensile analysis in your browser** · v0.2.0 · [54 automated tests](https://github.com/Aronno01/MatLens/blob/main/docs/verification.md)

Analyse stress–strain and force–extension data, investigate the chosen fitting interval, inspect residuals, explore sensitivity, and export reproducible results. All computation stays in the browser. MatLens is an exploratory engineering tool, not certified testing software.

<img src="./assets/lab-benchmark.svg" alt="Synthetic benchmark: corrected crosshead and direct extensometer return 200 GPa, versus 160 GPa for uncorrected crosshead. Chart of stress in MPa against strain in percent." width="100%">

A synthetic 200 GPa specimen illustrates why machine compliance matters: ignoring it gives 160 GPa, and the correct compensation recovers 200 GPa.

[**Open MatLens ↗**](https://aronno01.github.io/MatLens/) · [Source code](https://github.com/Aronno01/MatLens) · [Methodology](https://github.com/Aronno01/MatLens/blob/main/docs/methodology.md)

<details>
<summary><b>Reproduce the synthetic benchmark</b></summary>

Use a rectangular specimen of **10 × 2 mm** and a **50 mm** gauge length. Import as raw force–extension with the correct measurement source.

- [Crosshead data](https://github.com/Aronno01/MatLens/blob/main/examples/synthetic-crosshead.csv): stiffness **0 N/mm → 160 GPa**; **320,000 N/mm → 200 GPa**.
- [Extensometer data](https://github.com/Aronno01/MatLens/blob/main/examples/synthetic-extensometer.csv): **0 N/mm → 200 GPa**; positive stiffness is rejected.
- [Verification record](https://github.com/Aronno01/MatLens/blob/main/docs/verification.md): regression, sensitivity, proof stress and test instructions.

</details>

## 02 · Desktop utility / AV-Combiner

**Two streams. One output.** A Windows desktop utility designed to combine video and audio through FFmpeg, including stream-copy for compatible formats.

<img src="./assets/lab-av.svg" alt="Video and audio feed FFmpeg to produce a combined media file; intended workflow." width="100%">

[**Windows release ↗**](https://github.com/Aronno01/AV-Combiner/releases/tag/v1.0.0) · [Source & setup](https://github.com/Aronno01/AV-Combiner)

The portable release is available; the current source has a documented startup blocker. See the repository notes for details.

---

## My working toolkit

**Engineering:** mechanics of materials · numerical methods · experimental data · visualization  
**Development:** Python · JavaScript · HTML/CSS · SVG · FFmpeg  
**Principles:** preserve raw measurements · document assumptions · verify against known benchmarks

> Model what matters. Build something useful. Verify the result.
