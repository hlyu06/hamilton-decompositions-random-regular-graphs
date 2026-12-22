# Building the manuscript

The entry point is [source/Hamilton.tex](source/Hamilton.tex). This single file contains the manuscript and its bibliography. No external figures or BibTeX step are needed.

Use pdfLaTeX with a recent LaTeX kernel supporting `\NextLinkTarget`. The paper uses the standard `article` class and the packages `fontenc` (T1), `lmodern`, `geometry`, `amsmath`, `amssymb`, `amsthm`, `mathtools`, `bm`, `microtype`, `booktabs`, `xcolor` and `hyperref`.

Run the following commands in a POSIX shell from the repository root. Three passes resolve the citations and cross-references. The commands leave the [supplied PDF](Hamilton.pdf) unchanged.

~~~sh
(
    set -eu
    cd source
    export TZ=UTC
    export openin_any=p openout_any=p
    for pass in 1 2 3
    do
        pdflatex -no-shell-escape -halt-on-error -interaction=nonstopmode -recorder Hamilton.tex
    done
)
~~~

The result is `source/Hamilton.pdf`. The supplied 46-page PDF was built with pdfTeX 1.40.26 (TeX Live 2025/dev/Debian). Differences in the TeX distribution, packages, fonts or build timestamp can affect the PDF.

The build also creates auxiliary files in `source/`. Only `Hamilton.tex` belongs in that directory in the repository.
