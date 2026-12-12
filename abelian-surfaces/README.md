# Modularity of abelian surfaces over $\mathbb{Q}$

11 December 2026 · 1,169 pages

[PDF](modularity-of-abelian-surfaces.pdf) · [Single-file LaTeX](https://raw.githubusercontent.com/Rogerhu12/math-preprints/main/abelian-surfaces/modularity-of-abelian-surfaces.tex) · [Section files](source/) · [All preprints](../)

**Review status.** GPT-6 Astra Pro generated the mathematical statements, proofs and exposition. Other model instances contributed to the work and reviewed it. The full proof has yet to be verified by a human expert.

The draft proposes that every abelian surface over the rationals is modular. It treats all polarization types, including isogeny classes that contain no principally polarized surface over the rationals. It describes the automorphic sources for one compatible system at every coefficient prime. The relation between this statement and the conductor and converse questions in the paramodular conjecture is discussed on page 13.

## Reading guide

| Location | Topic |
| --- | --- |
| [Introduction](source/sections/introduction.tex), pp. 13–17 | Definition 1.1, Theorem 1.2, the existing criteria and the four cases |
| [Section 2](source/sections/systems.tex), p. 18 | Isogenies, induction and compatible systems |
| [Sections 3–4](source/sections/polarizations.tex), pp. 25–30 | Polarizations, local Jacobians and the [endomorphism classification](source/sections/classification.tex) |
| [Sections 5–6](source/sections/geometrically-split.tex), pp. 31–41 | Geometric splitting and [two-dimensional sources](source/sections/other-endomorphisms.tex) |
| [Section 7](source/sections/no-principal-example.tex), p. 41 | A rational isogeny class without a principal polarization |
| [Section 8](source/rm-algebra.tex), p. 42 | Real multiplication over its field of definition |

The [main source file](source/main.tex) lists the subsequent arguments in reading order. The PDF bookmarks cover all 153 sections and their subsections.

## Building the paper

Use XeLaTeX with a full TeX Live installation. Run the following command three times in the directory containing the single-file source to resolve the references and table of contents.

```sh
xelatex -no-shell-escape -halt-on-error -interaction=nonstopmode modularity-of-abelian-surfaces.tex
```

For the modular version, run the same command on `main.tex` inside [source](source/). The compiled bibliography [main.bbl](source/main.bbl) is included alongside the BibTeX databases.
