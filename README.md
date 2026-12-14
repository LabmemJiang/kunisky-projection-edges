# A trace criterion for the MANOVA edges of two projections

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/kunisky-projection-edges)

For two random orthogonal projections whose empirical spectral law converges to a MANOVA law, Kunisky's trace moment bound controls the largest and the smallest strictly positive eigenvalues. The argument uses principal-angle planes to bound both tails by one even trace moment.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
