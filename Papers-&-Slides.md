## Plots

We use data visualization to help uncover and exhibit patterns in data and to communicate information to our audiences. Every visualization—graph, map, or image—you create should be easy to interpret and follow the guidelines in [Schwabish 2014](http://www.jstor.org/stable/43193723?seq=1#page_scan_tab_contents). 

- Plots should always be exported in a high quality format such as EPS or PDF. To facilitate reproducibility, it is recommended to specify as many details (e.g., size, resolution) as possible when exporting a figure.

- Plots are preferably produced using R's [ggplot2](https://ggplot2-book.org) (see [here](https://cedricscherer.netlify.app/2019/08/05/a-ggplot2-tutorial-for-beautiful-plotting-in-r/) or a tutorial). We use `theme_tt()` provided in [`ttr`](https://github.com/ttecon/ttr) package to format plots.

- Choosing how to visualize data is not always straightforward, the discussions [here](https://medium.com/multiple-views-visualization-research-explained/multiple-views-on-how-to-choose-a-visualization-b3ffc99fcddc) may be helpful.

## Styles

- We use LaTeX and BibTeX and compile with `latexmk` with the `-lualatex` option to use the LuaLaTeX engine for better font support.

- We use the [AEA bib style](https://github.com/wschpero/resources/blob/master/bibtex/aea-bibtex.md).

- The [`template`](https://github.com/ttecon/template/tree/master/lib/latex) provides our LaTeX style files and definitions.

- We aim to make values in tables and in-line text reproducible--see [Reproducibility of Values in Papers](https://github.com/ttecon/ra_manual/wiki/Reproducibility-of-Values-in-Papers).