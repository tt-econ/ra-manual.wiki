The following are the core tools we use in our projects. Individual Github repositories document their own requirements, including specific modules or libraries as well as software not listed here.

## JIRA

We use JIRA to manage tasks and structure communication around projects. JIRA is used in professional software project management and can be a highly customized tool. The downside is that there are frequent changes to the interface. For an older introduction of JIRA, you can refer to [this user guide](https://confluence.atlassian.com/jira064/jira-user-s-guide-720416011.html). 

Project-related work is broken down into [JIRA tasks](https://github.com/ttecon/ra_manual/wiki/JIRA-Tasks). We use JIRA Cloud which is an online platform.

**Setup Steps:** Ask for an invitation to join our JIRA team and accept the invitation. You can login to our team's JIRA from https://ttecon.atlassian.net/.

Note, you should update your full name after account creation. You can update your avatar by visiting https://ttecon.atlassian.net/secure/ViewProfile.jspa?name=USERNAME, replacing `USERNAME` with your username. Customized initials avatar can be created using [this online tool](https://google-avatar.herokuapp.com/).

## Github & Git

We store our project repositories on Github. We use the Git version control system to organize our code and data. We use Github wikis (like this one!) to store supplemental information related to our projects.

Anyone who is new to Git / Github should start by reading the following Github guides (takes about 20 minutes).
* [Git Handbook](https://guides.github.com/introduction/git-handbook/)
* [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/)
* [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)

The book [Pro Git Second Edition](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) is the standard source of more detailed documentation. It provides a good practical reference for how to execute specific tasks. It is freely available online.

For deeper understanding, we strongly recommend that you read chapters 4-9 of the book [Version Control with Git, 2nd Edition](https://www.amazon.com/Version-Control-Git-collaborative-development-ebook/dp/B008Y4OR3A/ref=mt_kindle?_encoding=UTF8&me=&qid=1531951134). It provides a much more detailed ground-up explanation of how Git works and why. Many aspects of Git are confusing to newcomers, and understanding the underlying structure will make your work more efficient (and less frustrating!).

Because we use [JIRA](https://github.com/ttecon/ra_manual/wiki/Setup#JIRA), we do not use [Github issues](https://guides.github.com/features/issues/).

**Setup Steps:** [Install the Github desktop client and create a Github account](https://help.github.com/articles/set-up-git/). When you install the desktop client, be sure to click the button to install the Git command-line tools as well. Give your Github ID to a team member who can give you permissions to the appropriate repositories.

## Git LFS

Git LFS is a separate piece of software that allows Git to handle large files. We require everyone running one of our repositories to have Git LFS installed because inadvertently committing large files directly can cause bad things to happen.

**Setup Steps:** [Install Git LFS](https://git-lfs.github.com/). Note that you only need to do step 1 under "Getting Started" at this point.

## Research Computing Servers, Network Drives, and the Command Line

In some cases, we have to store data on a secure server. For the BU Shared Computer Cluster, see their [quick start guide](https://www.bu.edu/tech/support/research/system-usage/scc-quickstart/).

A good command of the command line is helpful. See for example this [free tutorial](http://linuxcommand.org/lc3_learning_the_shell.php). On the command line, you will need to use a command-line-based text editor. This [interactive Vim tutorial](https://www.openvim.com/) is a good introduction.

If we use the BU server simply to store large shared data that are not sensitive, the code itself can be run on a personal computer. The data can still be accessed as a shared network drive which BU SCC provides [instructions](https://www.bu.edu/tech/support/remote/ad/) for.

**Setup Steps:** Vim is included in any Unix/Linux system. For a set of useful Vim settings, refer to our [dotfiles](https://github.com/ttecon/dotfiles). Ask a team member to give you access to any secure server you will need for your project(s).


## Python

We use Python to control the running of code and for many other data building and analysis tasks. There are many excellent online introductions to Python including [this one](http://swcarpentry.github.io/python-novice-inflammation/) from Software Carpentry and [one on economic modeling](https://python.quantecon.org) by Thomas J. Sargent and John Stachurski. The book [Learning Python](https://www.amazon.com/Learning-Python-5th-Mark-Lutz/dp/1449355730/ref=sr_1_3?ie=UTF8&qid=1531952469&sr=8-3&keywords=learning+python) by Mark Lutz is the definitive manual.

Python currently exists in two different development streams, Python 2 (versions numbered 2.X) and Python 3 (versions numbered 3.X). We use Python 3 for our projects and you should make sure you have this version installed. 

We have developed some simple Python tools for managing the execution of code in our repositories which are collected in the [`ttmake`](https://github.com/ttecon/ttmake) repository. You can learn more about these tools as you begin working with our repositories.

**Setup Steps:** All Mac / Linux machines and many Windows machines come with Python installed. You can confirm whether it is by going to a terminal / bash window and typing `python`. If it is installed, you should see a welcome message indicating the version of Python (you can type `quit()` to exit). If it is not installed, or if you only have the 2.X version, you can install the most recent version [here](https://www.python.org/getit/). You can also use [Anaconda](https://www.anaconda.com/distribution/) to manage your Python installation and packages. We do not recommend using Homebrew to manage Python.

## LaTeX and LyX

We use [LaTeX](https://www.latex-project.org/) for our projects and occasionally [LyX](https://www.lyx.org) for shorter documents. Note that you will need to install a TeX system such as MiKTeX or TeX Live on Windows and MacTeX on Mac OS before installing the LyX software. 

**Setup Steps:** [Install MacTeX for Mac](https://tug.org/mactex/mactex-download.html), [Install MiKTeX for Windows](https://miktex.org/download), or [Install TeX Live for Windows](https://www.tug.org/texlive/acquire-netinstall.html). [Install LyX](https://www.lyx.org/Download).

## R

[R](https://www.r-project.org/) is one of the main statistical packages we use. Good resources for learning R are the [Analysis](http://swcarpentry.github.io/r-novice-gapminder/) and [Programming](http://swcarpentry.github.io/r-novice-inflammation/) tutorials from Software Carpentry. [R4DS](https://r4ds.had.co.nz/) is a great introduction to all stages of the data analysis pipeline. We also use [data.table](https://cran.r-project.org/web/packages/data.table/vignettes/) for fast and concise data manipulation. [Datacamp](https://www.datacamp.com/) is a very useful set of interactive courses covering a wide range of topics; several introductory courses are free, while more advanced courses require a subscription. For a more advanced treatment of base R, see [Advanced R](https://adv-r.hadley.nz/), and for more information on producing R packages, see [R Packages](http://r-pkgs.had.co.nz/).

**Setup Steps:** [Install R](https://cran.cnr.berkeley.edu/). [Install R Studio](https://www.rstudio.com/), an extremely useful integrated development environment. We do not recommend using Homebrew to install R.

## Stata

[Stata](https://www.stata.com/) is the other main statistical package we use. Some resources for learning Stata are the [UNC Population Center Tutorial](http://www.cpc.unc.edu/research/tools/data_analysis/statatutorial) and Christopher Baum's lecture [A Little Bit of Stata Programming Goes a Long Way](http://www.stata.com/meeting/11uk/baum.pdf).

**Setup Steps:** Stata is commercial software and will be typically purchased / installed through your university.

## Others

### Freely available programming books

Please see this [repo by the Free Ebook Foundation](https://github.com/EbookFoundation/free-programming-books).

### Text editor

We strongly recommend [Visual Studio Code](https://code.visualstudio.com/) as the text editor of choice. 

With the right extensions, it can serve as a useful IDE for many programming languages, including [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python), [LaTeX](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop), [Julia](https://marketplace.visualstudio.com/items?itemName=julialang.language-julia), [Stata](https://marketplace.visualstudio.com/items?itemName=Yeaoh.stataRun), and others. It also works well with Git through [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens).