# Development

The repository includes both the [draft PDF](../paper/moore-conjecture.pdf)
and its [TeX source](../paper/moore-conjecture.tex). The source contains
the bibliography. The [proof map](Proof.md) follows the section and
proposition numbers in the draft.

## Rebuild the PDF

Use XeLaTeX and `latexmk` from TeX Live. Run the following commands from
the repository root.

```sh
cd paper
latexmk -xelatex -outdir=build moore-conjecture.tex
```

The rebuilt PDF is `paper/build/moore-conjecture.pdf`. Git ignores the
build directory, so the command leaves the distributed PDF unchanged.
