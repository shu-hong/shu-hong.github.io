# Research map figure

Source for `images/research-map.svg` (shown on the Research page). `figure.tikz` is a web copy of
Fig. 1 of the research statement (`temp/ResearchStatement/figs/Figure1_Stages_v19.tikz`):
Fira Sans instead of the serif font, citations removed, "My work" bullets reflowed, future directions in bold.

Rebuild (TeX Live + poppler):

    pdflatex research-map.tex
    pdftocairo -svg research-map.pdf ../../images/research-map.svg

Folders starting with `_` are not published by Jekyll.
