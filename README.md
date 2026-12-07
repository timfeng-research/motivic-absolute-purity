# Integral motivic cohomology and the absolute purity conjecture for the sphere

Working draft · Version 1 · December 7, 2026 · 22 pages

| Author | Affiliation | Email |
| --- | --- | --- |
| Mengzhudong Feng | Instanton AI | [research@timfeng.com](mailto:research@timfeng.com) |
| Haoran Yin | University of Illinois Urbana-Champaign | [hy42@illinois.edu](mailto:hy42@illinois.edu) |

[Paper page](https://www.timfeng.com/research/motivic-absolute-purity) · [PDF](https://github.com/timfeng-research/motivic-absolute-purity/releases/download/v1/paper-v1.pdf) · [LaTeX source](https://github.com/timfeng-research/motivic-absolute-purity/releases/download/v1/source-v1.zip) · [Version 1 release](https://github.com/timfeng-research/motivic-absolute-purity/releases/tag/v1)

## Integral absolute purity for the motivic sphere

**Together, these two papers prove the integral absolute purity conjecture for the motivic sphere under strict log resolution. For every closed immersion of regular Noetherian schemes, the canonical purity map for the integral sphere is an equivalence.**

The first paper proves sphere purity away from mixed characteristic (0, 2) and reduces the remaining case to η-completeness of the mod-2 Moore spectrum. The second paper establishes that completeness and applies the reduction.

1. [*Integral motivic cohomology and the absolute purity conjecture for the sphere*](https://www.timfeng.com/research/motivic-absolute-purity) — [Theorem B, p. 2](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=2) and [Proposition 9.3, p. 13](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=13).
2. [*Specialization of the mod-2 motivic Moore spectrum in mixed characteristic (0,2) and absolute purity*](https://www.timfeng.com/research/motivic-moore-specialization) — [Theorem 6.3 and Corollary 6.4, p. 9](https://www.timfeng.com/research/motivic-moore-specialization/paper-v1.pdf#page=9).

## Integral motivic cohomology

Assuming strict log resolution for arithmetic schemes, the authors prove absolute purity for integral motivic cohomology along closed immersions of regular Noetherian schemes. They give two proofs, one using the coniveau spectral sequence and the other using deformation to the normal cone. They deduce purity for the motivic sphere after inverting 2 and integral sphere purity away from mixed characteristic (0, 2).

## Reading guide

- [Theorems A and B, p. 2](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=2). The resolution hypothesis and the two main purity statements.
- [Cohomology on a resolution, p. 8](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=8). Section 5 develops the coniveau argument for cohomology with support.
- [Integral motivic cohomology, p. 10](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=10). Section 7 passes from residue-prime coefficients to integral purity.
- [Purity for the sphere, p. 11](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=11). Section 8 identifies the remaining obstruction in mixed characteristic (0, 2).
- [Regular Cartier divisors, p. 12](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=12). Section 9 reduces the problem at 2 to the components of the special fiber.
- [Deformation to the normal cone, p. 18](https://www.timfeng.com/research/motivic-absolute-purity/paper-v1.pdf#page=18). Appendix B gives the vanishing argument for the second proof.

## Acknowledgment of AI assistance

OpenAI Codex assisted with the development of the arguments, the preparation of the text, and the typesetting.

## Citation

Mengzhudong Feng and Haoran Yin. *Integral motivic cohomology and the absolute purity conjecture for the sphere*. Working draft, version 1, December 7, 2026. [Versioned citation metadata](https://github.com/timfeng-research/motivic-absolute-purity/blob/v1/CITATION.cff).

```bibtex
@misc{fengyin2026absolutepurity,
  author = {Feng, Mengzhudong and Yin, Haoran},
  title = {Integral motivic cohomology and the absolute purity conjecture for the sphere},
  year = {2026},
  note = {Working draft, version 1, December 7, 2026},
  url = {https://github.com/timfeng-research/motivic-absolute-purity/releases/tag/v1}
}
```

## Build

Unpack the source archive and run the following command with TeX Live and latexmk installed. The bibliography is included in `main.tex`. The command produces `main.pdf`.

```sh
latexmk -pdf -halt-on-error main.tex
```
