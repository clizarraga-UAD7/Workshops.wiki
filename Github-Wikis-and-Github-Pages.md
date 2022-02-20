## Welcome to the Github Wikis and Github Pages Tutorial.

![girkliemac](https://girliemac.com/assets/images/articles/2013/12/jekyll.png)

(Credit: girliemac.com, CC)

***


[Github Pages](https://docs.github.com/en/pages) uses [Jekyll](https://www.markdownguide.org/tools/jekyll/) for generating [Markdown Language code](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) that is later converted into HTML for creating static web pages. Markdown files end with the extension _.md_, like _Readme.md_. 


### Github Markdown Language

![Markdown Language](https://mdg.imgix.net/assets/images/markdown-flowchart.png?auto=format&fit=clip&q=40&w=1080)

[Markdown](https://en.wikipedia.org/wiki/Markdown) is a lightweight [Markup Language](https://en.wikipedia.org/wiki/Markup_language) for creating formatted text using a plain-text editor. [John Gruber](https://en.wikipedia.org/wiki/John_Gruber) and [Aaron Swartz](https://en.wikipedia.org/wiki/Aaron_Swartz) created Markdown in 2004 as a markup language that is appealing to human readers in its source code form.

There are other known markup languages that we may be unaware they are markup languages:

* [HyperText Markup Language - HTML](https://en.wikipedia.org/wiki/HTML). Created by [Sir Tim Berners-Lee](https://en.wikipedia.org/wiki/Tim_Berners-Lee) in 1989 while working at [CERN](https://en.wikipedia.org/wiki/CERN), just before he created the first [HyperText Transfer Protocol - HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) communication application between a computer and a WWW server. 

* [LaTeX](https://en.wikipedia.org/wiki/LaTeX). It a set of macros for interpreting [TeX](https://en.wikipedia.org/wiki/TeX) documents. TeX is a [typesetting system](https://en.wikipedia.org/wiki/Typesetting) written by [Donald Knuth](https://en.wikipedia.org/wiki/Donald_Knuth) in 1978. Later [Leslie Lamport](https://en.wikipedia.org/wiki/Leslie_Lamport) built LaTeX in 1984 based on TeX to ease writing technical documents. 

Github supports a [class of markup languages](https://gist.github.com/ChrisTollefson/a3af6d902a74a0afd1c2d79aadc9bb3f) besides Markup, with its own [Markdown flavor syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

Google Colab uses [marked.js](https://marked.js.org), similar but not quite identical to the Markdown used by Jupyter and Github. Colab supports ([MathJax](https://www.mathjax.org))  [LaTeX](https://en.m.wikibooks.org/wiki/LaTeX)  equations like Jupyter, but does not allow HTML tags in the Markdown. Colab does not support some GitHub additions like emojis and to-do checkboxes.

[RStudio](https://www.rstudio.com) uses [R Markdown](https://bookdown.org/yihui/rmarkdown/). 

![R Markdown](https://olearydj.github.io/antisimplistic/images/rmd-process.png)

RStudio files .Rmd are converted to Markdown via [knitr](https://yihui.org/knitr/), then [Pandoc](https://pandoc.org) translates the Markdown file .md into a desired output format. 

### Github Wikis

Every Repository created in Github includes a **Wiki Tab** for writing code/project documentation. It includes an Editor (**Write Tab**) with a basic set of most frequently used functions and a **Preview Tab** for monitoring formatted output.

Frequent [basic edition](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github) options:
* Header sizes: h1 (large), h2 (medium), h3 (small).
* The hyperlink editor
* Image insert option
* Typesetting: bold, italics and HTML code insert.
* Lists: Bullets, numbered lists
* Blockquote 
* Horizontal rule 

But the editor does not exclude other [advanced markup functions](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting) for:

* Table editions
* Formatted code cells 
* Footnotes
* More...

or if you know [how to write HTML code](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML), it can be inserted directly. 

File edition, preview and saving is very straightforward. 

## Github Pages 

On the other hand, it is possible for a user to create a [Github Page](https://docs.github.com/en/pages), hosted on Github. Only one page is allowed per account, but there can be as many project pages, one per repository. There is a 1GB disk space limit per page. See [Github Pages Quick Start](https://docs.github.com/en/pages/quickstart), for instructions or select [Project Site in this Menu](https://pages.github.com) and follow the instructions.



 



### General References

* [Github Pages](https://pages.github.com)
* [Github Pages Documentation](https://docs.github.com/en/pages)
* [Basic Writing and Formatting Syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
* [Writing Documents on Github](https://docs.github.com/en/get-started/writing-on-github)
* [Basic Markdown Syntax](https://www.markdownguide.org/basic-syntax)
* [Jekyll Markdown](https://www.markdownguide.org/tools/jekyll/)


***

Created: 02/15/2022 (C. Lizarraga); 
Last update: 02/15/2022 (C. Lizarraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)


<img src="https://datascience.arizona.edu/sites/default/files/footer-logo.png" width="256">
