## Welcome to the Github Wikis and Github Pages Tutorial.

![girkliemac](https://girliemac.com/assets/images/articles/2013/12/jekyll.png)

(Image credit: girliemac.com, CC)

***

### Learning goals

* Identify the different options in Github for writing Documentation projects.
* Recognize the different Markdown Languages used in each online documentation option.
* Visualize the different available edition tools.
* Construct a document in Github Wikis.
* Use the Atom Editor in Github documents preparation.
* Reproduce the process of preparation in Github Pages with the help of the Atom Editor + Github Desktop. 

**Prerequisites:** [Introduction to Github Repositories](https://github.com/clizarraga-UAD7/Workshops/wiki/Introduction-to-Github)

***

[Github Pages](https://docs.github.com/en/pages) uses [Jekyll](https://www.markdownguide.org/tools/jekyll/) for generating [Markdown Language code](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) that is later converted into HTML for creating static web pages. Markdown files end with the extension _.md_, like _Readme.md_. 


### Github Markdown Language

![Markdown Language](https://mdg.imgix.net/assets/images/markdown-flowchart.png?auto=format&fit=clip&q=40&w=1080)

(Image credit: Matt Cone, Markdownguide.org, CC)

[Markdown](https://en.wikipedia.org/wiki/Markdown) is a lightweight [Markup Language](https://en.wikipedia.org/wiki/Markup_language) for creating formatted text using a plain-text editor. [John Gruber](https://en.wikipedia.org/wiki/John_Gruber) and [Aaron Swartz](https://en.wikipedia.org/wiki/Aaron_Swartz) created Markdown in 2004 as a markup language that is appealing to human readers in its source code form.

There are other known markup languages that we may be unaware they are markup languages:

* [HyperText Markup Language - HTML](https://en.wikipedia.org/wiki/HTML). Created by [Sir Tim Berners-Lee](https://en.wikipedia.org/wiki/Tim_Berners-Lee) in 1989 while working at [CERN](https://en.wikipedia.org/wiki/CERN), just before he created the first [HyperText Transfer Protocol - HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) communication application between a computer and a WWW server. 

* [LaTeX](https://en.wikipedia.org/wiki/LaTeX). It a set of macros for interpreting [TeX](https://en.wikipedia.org/wiki/TeX) documents. TeX is a [typesetting system](https://en.wikipedia.org/wiki/Typesetting) written by [Donald Knuth](https://en.wikipedia.org/wiki/Donald_Knuth) in 1978. Later [Leslie Lamport](https://en.wikipedia.org/wiki/Leslie_Lamport) built LaTeX in 1984 based on TeX to ease writing technical documents. 

Github supports a [class of markup languages](https://gist.github.com/ChrisTollefson/a3af6d902a74a0afd1c2d79aadc9bb3f) besides Markup, with its own [Markdown flavor syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

Google Colab uses [marked.js](https://marked.js.org), similar but not quite identical to the Markdown used by Jupyter and Github. Colab supports ([MathJax](https://www.mathjax.org))  [LaTeX](https://en.m.wikibooks.org/wiki/LaTeX)  equations like Jupyter, but does not allow HTML tags in the Markdown. Colab does not support some GitHub additions like emojis and to-do checkboxes.

[RStudio](https://www.rstudio.com) uses [R Markdown](https://bookdown.org/yihui/rmarkdown/). 

![R Markdown](https://olearydj.github.io/antisimplistic/images/rmd-process.png)

(Image credit: Dan O'Leary, Antisimplistic Blog, CC) 

RStudio files .Rmd are converted to Markdown via [knitr](https://yihui.org/knitr/), then [Pandoc](https://pandoc.org) translates the Markdown file .md into a desired output format. 

***

#### Exercise 1.
Please create a new Repository in Github.com for this Workshop. We will use it to replicate some of the activities shown here. 

***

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

Github Wikis will allow you to build a rich documentation site, organized by sections within a document and laying out a structured collection of documents which makes them easy to navigate. 

File organization, creation, edition, preview and saving is very straightforward. 

***

#### Exercise 2.
As a proof of concept, please use the text generator [Lorem Ipsum Text Generator](https://www.lipsum.com) to help you fill in text in your Repository Wiki. 

***

### Github Pages 

On the other hand, it is possible for a user to create a [Github Page](https://docs.github.com/en/pages), hosted on Github. Only one page is allowed per account, but there can be as many project pages, one per repository. There is a 1GB disk space limit per page. See [Github Pages Quick Start](https://docs.github.com/en/pages/quickstart), for instructions or select [Project Site in this Menu](https://pages.github.com) for a Repository and follow the instructions.

A Github Page for a user account will have the URL: https://user.github.io. On the other hand a user Repository Project Site will have URL: https://user.github.io/repository_name.

The above menu will ask you to select a web page theme from a menu (recommended). Any theme can later be enriched. The menu  

And you are almost done, and ready for editing the content of either the _Readme.md_ file or an _index.md_ file.

The following method and tips are suggested for editing the page content. 

* First, **clone** the Github user/Repository web page on your local computer using Github Desktop.
* In your computer **locate** the markup file you will be editing, predefined by the selected theme.
* I will assume it is inside the _/doc_ directory. 
* **Plan to create subdirectories** under _/doc_ for auxiliary files like for example: images, data, pdf, ... that your project page will store, for a well structured repository. 
* **Create empty markup files** from the terminal or editor that will be subpages part of your web page. For example: CV.md, Infrastructure.md, Experiments.md, ... (it can be done later).

Next, it is **recommended** to use a text editor for creating/editing the web page content.

***

### Atom Editor 

![Atom Editor](https://upload.wikimedia.org/wikipedia/commons/thumb/7/7b/Icon_Atom.svg/246px-Icon_Atom.svg.png)

The [Atom Editor](https://atom.io) is recommended to be used for this purpose, please download it on your local computer. Atom is a very customizable and intuitive editor part of the Github software tools ecosystem, just like Github Desktop.

Once we have installed it, we need to [configure Atom for editing markdown files](https://www.portent.com/blog/content/atom-markdown.htm).  The following three packages need to be installed:

* language-markdown
* markdown-writer
* markdown-viewer

To install packages in Atom from Menu open: **Atom -> Preferences -> Packages -> +Install**, search and install the above 3 packages. 

After the installations have been completed, we can start editing the Github Pages index file: _index.md_ or _Readme.md_. Within Atom, you can use the command _CTRL+SHIFT+M_ to preview file changes. 

### Basic Atom Command Keys 

Atom inherits many of the commands from the [Emacs Editor](https://ftp.gnu.org/old-gnu/Manuals/emacs-20.7/html_chapter/emacs_8.html) (Same command keys are included in the **Github Markup Editor** and in the [Linux Bash Command Line Interface](https://mehmandarov.com/navigating-and-editing-the-command-line/)).

<table>
  <tr> 
    <td>Ctrl-F</td>
    <td>Move cursor Forward</td>
  </tr>
  <tr> 
    <td>Ctrl-B</td>
    <td>Move cursor Backward</td>
  </tr>
  <tr> 
    <td>Ctrl-N</td>
    <td>Move cursor to Next line</td>
  </tr>
  <tr> 
    <td>Ctrl-P</td>
    <td>Move cursor to Previous line</td>
  </tr>
  <tr> 
    <td>Ctrl-E</td>
    <td>Move cursor to End of Line</td>
  </tr>
  <tr> 
    <td>Ctrl-A</td>
    <td>Move cursor to Beginning of Line</td>
  </tr>
  <tr> 
    <td>Ctrl-k</td>
    <td>Send contents to memory buffer</td>
  </tr>
</table>




Explore the Atom Menu to see [all available accessibility key shortcuts ](https://atomtexteditor.com).

***

#### Exercise 3.
Please use again the text generator [Lorem Ipsum Text Generator](https://www.lipsum.com), to generate text and compose the Readme.md or index.md file contents.
 
***

### Ready to publish

After some edits and you are satisfied with edit changes, you can start synchronizing files from your local repository with the remote repository using Github Desktop.

After file synchronization, you can check the GitHub.io URL address corresponding to your Github page or project.

![Atom-Github](https://github.com/clizarraga-UAD7/Workshops/blob/main/GithubAtomEdition.png?raw=true)

***

Please see the [Mockup Github Documentation Project Example](https://github.com/clizarraga-UAD7/ProjectX).

### Useful edition resources
* [Lorem Ipsum - Text Generator](https://www.lipsum.com)
* [Wikimedia Commons - CC Images](https://commons.wikimedia.org/wiki/Main_Page)
* [Unsplash - CC Images](https://unsplash.com)


### Basic References

* [Github Pages](https://pages.github.com)
* [Github Pages Documentation](https://docs.github.com/en/pages)
* [Basic Writing and Formatting Syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
* [Writing Documents on Github](https://docs.github.com/en/get-started/writing-on-github)
* [Basic Markdown Syntax](https://www.markdownguide.org/basic-syntax)
* [Jekyll Markdown](https://www.markdownguide.org/tools/jekyll/)
* [Working with Tables in Github Markdown](https://www.pluralsight.com/guides/working-tables-github-markdown)
* [An Introduction to Publishing with R Markdown](https://olearydj.github.io/antisimplistic/r/2020/12/08/rmd-intro.html)
* [Atom Tutorial for Beginners](https://flight-manual.atom.io/getting-started/sections/atom-basics/)


***

Created: 02/15/2022 (C. Lizarraga); 
Last update: 02/21/2022 (C. Lizarraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
