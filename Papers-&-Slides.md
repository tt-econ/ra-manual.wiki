## Plots

We use data visualization to help uncover and exhibit patterns in data and to communicate information to our audiences. Every visualization—graph, map, or image—you create should be easy to interpret and follow the guidelines in [Schwabish 2014](http://www.jstor.org/stable/43193723?seq=1#page_scan_tab_contents). 

- Plots should always be exported in a high quality format such as EPS or PDF, but PDF is preferred and should be the default. 
  - To facilitate reproducibility, it is recommended to specify as many details (e.g., size, resolution) as possible when exporting a figure.

- Plots are preferably produced using R's [ggplot2](https://ggplot2-book.org) (see [here](https://cedricscherer.netlify.app/2019/08/05/a-ggplot2-tutorial-for-beautiful-plotting-in-r/) or a tutorial). We use `theme_tt()` provided in [`ttr`](https://github.com/ttecon/ttr) package to format plots.

- Choosing how to visualize data is not always straightforward—the discussions [here](https://medium.com/multiple-views-visualization-research-explained/multiple-views-on-how-to-choose-a-visualization-b3ffc99fcddc) may be helpful.

## Styles

### Systems

- We use LaTeX and BibTeX and compile with `latexmk` with the `-lualatex` option to use the LuaLaTeX engine for better font support.

- We use the [AEA bib style](https://github.com/wschpero/resources/blob/master/bibtex/aea-bibtex.md).

- We use [Natbib](https://ctan.org/pkg/natbib?lang=en).

- The [`template`](https://github.com/ttecon/template/tree/master/lib/latex) provides our LaTeX style files and definitions.

- We aim to make values in tables and in-line text reproducible—see [Reproducibility of Values in Papers](https://github.com/ttecon/ra_manual/wiki/Reproducibility-of-Values-in-Papers).


### Specific styles

For style questions not explicitly addressed here, we will follow the AER. For those not addressed by the AER, we will follow the CMOS. 

- Except where noted below, we use a "conversational" rule to decide where to put commas. There is no need to flag commas to be added or subtracted unless there is a clear typo or a significant issue of clarity or ambiguity.

- References to numbered tables, figures, figure panels, sections, and appendixes should be capitalized: “See Table 3” not “See table 3.”

- References to numbered equations should be lowercase and put the equation number in parentheses: "See equation (3)" not "See Equation (3)".

- Use “serial comma”: “apples, pears, and bananas” not “apples, pears and bananas.”

- No commas before years in parenthetical references: “(Thakral and Tô 2021)” not “(Thakral and Tô, 2021).”

- Use “et al.” for references to papers with four or more authors.

- Separate multiple references in parenthetical references with semicolons not commas: “(Thakral and Tô 2021; Tô 2022)” not “(Thakral and Tô 2021, Tô 2022)”

- No nested parentheses in parenthetical references: "Some authors (e.g., Thakral and Tô 2010)..." not "Some authors (e.g., Thakral and Tô (2010))..."

- Possessive apostrophe before parenthetical reference: "Thakral's (2022) approach" not "Thakral (2022)'s approach"

- Use numerals for numbers >=10 (“increases 10 percentage points”) and write out numbers <10 (“increases nine percentage points”). This rule should be broken when necessary to maintain parallelism (“with 3, 12, and 100 observations respectively” not “with three, 12, and 100 observations respectively”).

- Titles of sections are written in “title caps” (e.g., "Main Results" not "Main results").

- Subsections, tables, figures, axis labels, row and column headers in tables, etc. should only have the first word capitalized (e.g., “Log population” not “Log Population”)

- The “references” section of the online appendix should include only those references cited in the online appendix but not cited in the body of the paper.

- Mathematical symbols and equations introduced mid-sentence should not be introduced with commas (e.g., "We define an indicator for treatment d_i ...", not "We define an indicator for treatment, d_i, ...").

### LaTeX reference commands

- We use [`cleveref`](https://ctan.org/pkg/cleveref?lang=en) and commands `Cref` (capitalize first letter) and `cref` (lowercase first letter) to reference tables, figures, equations, sections/subsections. This package can distinguish what type of object is being referenced, and therefore you do not need to write that down.

- We label different types of objects differently:

object 	        |prefix
----------------|----------------
equation	|eq:
table   	|tab:
figure	        |fig:
section 	|sec:
subsection	|subsec:
subsubsection	|subsubsec:
appendix	|app:


### LaTeX citation commands

Most of the citation rules above will be enforced with the right LaTeX citation commands with [Natbib](https://mirrors.rit.edu/CTAN/macros/latex/contrib/natbib/natnotes.pdf)