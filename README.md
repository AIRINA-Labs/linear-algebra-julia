# Applied Linear Algebra with Julia — AIRINA Labs

A Quarto-based course site for **Applied Linear Algebra with Julia**, hosted by [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

- **Live site**: <https://airina-labs.github.io/linear-algebra-julia/>
- **Catalogue entry**: <https://airina-labs.github.io/courses/academic/algebre-lineaire/>
- **Sister site (TDA)**: <https://airina-labs.github.io/tda/>

## Structure

```
.
├── index.qmd                # Overview + auto-listing
├── about.qmd                # Audience, prereqs, licence, citation
├── lectures/                # Lecture notes (Quarto .qmd, LaTeX math, Julia snippets)
│   ├── 01-why-julia.qmd
│   ├── 02-vectors-matrices.qmd
│   ├── 03-linear-maps.qmd
│   ├── 04-decompositions.qmd
│   └── 05-applications.qmd
├── labs/                    # Runnable Julia labs
│   └── 01-first-contact.qmd
├── resources.qmd            # Books, packages, exercises
├── assets/styles.css        # AIRINA + Julia-purple brand touches
├── _quarto.yml              # Site config — execute.eval=false for scaffold
└── .github/workflows/
    └── publish.yml          # Quarto -> gh-pages on every push
```

## Rendering mode

Scaffold ships with `execute.eval: false` so CI doesn't need Julia installed. Julia code in `.qmd` files is rendered as **static syntax-highlighted blocks**.

To enable live execution of Julia cells:

1. Per-cell: add `#| eval: true` to the chunk header.
2. Per-file: set `execute: { eval: true }` in the frontmatter.
3. Globally: flip `execute.eval` in `_quarto.yml` to `true` AND uncomment the Julia setup step in `.github/workflows/publish.yml`.

## Local development

```bash
# Install Julia 1.10+ from https://julialang.org/downloads/
# Install Quarto 1.5+ from https://quarto.org/docs/download/

# Preview with live reload
quarto preview

# Full render
quarto render
```

## Licence

- Content: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Code: MIT

## Citation

```bibtex
@misc{airina2026lajulia,
  title        = {Applied Linear Algebra with Julia},
  author       = {{AIRINA Labs}},
  year         = {2026},
  howpublished = {\url{https://airina-labs.github.io/linear-algebra-julia/}}
}
```
