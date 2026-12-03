# Technical Design Document (LaTeX)

Source for the platform's technical design document.

```text
docs/latex/
├── main.tex          # document entry point
├── .latexmkrc        # build settings (output goes to build/)
└── sections/         # one file per chapter
```

## Build

Install a TeX distribution first: MacTeX on macOS (`brew install --cask mactex-no-gui`) or TeX Live on Linux.

```bash
cd docs/latex
latexmk           # builds build/main.pdf
latexmk -c        # removes auxiliary files
```

You can also open `main.tex` in Overleaf or VS Code with the LaTeX Workshop extension.

To add a chapter, create a file in `sections/` and add an `\input{sections/<name>}` line to `main.tex`.
