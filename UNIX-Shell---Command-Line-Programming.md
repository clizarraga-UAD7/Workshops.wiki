## Introduction to Command Line Programming.
 
![Nautilus Pompilius](https://upload.wikimedia.org/wikipedia/commons/6/64/Nautilus_pompilius_%28YPM_IZ_022690%29_002.jpeg)

(Image: Nautilus Pompilius. Wikimedia Commons, CC)

***

[UNIX](https://en.wikipedia.org/wiki/Unix)/[Linux](https://en.wikipedia.org/wiki/Linux)/[MacOS](https://en.wikipedia.org/wiki/MacOS) or any [other Unix-like Operating systems](https://en.wikipedia.org/wiki/Unix-like), include a [Command Line Interface](https://en.wikipedia.org/wiki/Command-line_interface) via a [Terminal emulator program](https://en.wikipedia.org/wiki/Terminal_emulator). 

The user can interact with the [Operating System](https://en.wikipedia.org/wiki/Operating_system) via a [Shell or Command Line Interpreter](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_interpreter) or also known as Shell, that interprets a sequence of lines of text entered by a user. 

***

### UNIX Shells

There is a wide family of available of [UNIX shells](https://en.wikipedia.org/wiki/Unix_shell). We mention the most current used ones that come by default in Linux and MacOS systems:

* [Bourne Again Shell: /bin/bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) (Linux systems default)
* [Z shell: /bin/zsh](https://en.wikipedia.org/wiki/Z_shell) (MacOS systems default)

The Z Shell has backward compatibility with the Bash Shell have similar functionality. To find out which Shell your Terminal is running on, please type:

> echo $SHELL (ENTER)

One of the advantages of working with these Shells is that, they inherit the some editing commands from the [GNU Emacs Editor](https://en.wikipedia.org/wiki/GNU_Emacs). This allows us to move our cursor to move and "edit" the command line text.

For completeness we [summarize these commands](https://ccrma.stanford.edu/guides/package/emacs/emacs.html), because we will be using them extensively:

| Command | Action |
| :--     | :--    |
| **Positioning** |   | 
| **Ctrl+f**  | Moves the cursor one character **forward** |
| **ESC, f**    | Moves the cursor one word **Forward** |
| **Ctrl+b**  | Moves the cursor one character **backward** |
| **ESC, b**    | Moves the cursor one word **Backward** |
| **Ctrl+a**  | Moves the cursor to the **beginning of line** |
| **Ctrl+e**  | Moves the cursor to the **end of line** |
| **Ctrl+p**  | Moves the cursor to the **previous line** in commands history|
| **Ctrl+n**  | Moves the cursor to the **next line** in commands history|
| **Memory buffer** |         |
| **Ctrl+k**  | Sends contents of right region after cursor to memory (a.k.a. _Kill_. Memory keeps only last contents if overwritten) |
| **Ctrl+y** | Flushes the contents in memory into cursor position (a.k.a. _Yank_) |

Having these commands in mind, will ease our job of command line editing when needed. 

Also, take advantage of the word completion capability offered by the Shell, for example in the case of long file/directory names. 

***

### Text processing in the Shell

The Shell includes at least the following tools for text processing:
* [grep](https://en.wikipedia.org/wiki/Grep). A command-line utility for searching plain data texts for [regular expressions](https://en.wikipedia.org/wiki/Regular_expression)
* [sed](https://en.wikipedia.org/wiki/Sed). It is a stream editor command-line tool, that parses and transforms text.  
* [AWK](https://en.wikipedia.org/wiki/AWK). Is a programming language for text processing and data extraction. 
* [Perl](https://en.wikipedia.org/wiki/Perl). Is a general-purpose UNIX [scripting language](https://en.wikipedia.org/wiki/Scripting_language) for making reporting easier. 

In this tutorial we will focus on: _grep, sed_ and _AWK_ only.

*** 

For this purpose, we will download a free text file from the [Gutenberg Project](https://www.gutenberg.org/ebooks/11):[Alice’s Adventures in Wonderland](https://www.gutenberg.org/files/11/11-0.txt), by Lewis Carroll. 

*** 

#### Grep (global search for regular expression and print out)

The grep filter searches file contents for a particular pattern of characters, and displays all lines that contain that pattern. The pattern that is searched is referred to as the _regular expression_ (grep stands for global search for regular expression and print out). 

[**man grep**](https://www.linuxcommand.org/lc3_man_pages/grep1.html)
```
 Syntax: 
 grep [options] pattern [files]
 
 Options Description <br>
 -c : This prints only a count of the lines that match a pattern. <br>
 -h : Display the matched lines, but do not display the filenames. <br>
 -i : Ignores, case for matching. <br>
 -l : Displays list of a filenames only. <br>
 -n : Display the matched lines and their line numbers. <br>
 -v : This prints out all the lines that do not matches the pattern. <br>
 -e exp : Specifies expression with this option. Can use multiple times. <br>
 -f file : Takes patterns from file, one per line. <br>
 -E : Treats pattern as an extended regular expression (ERE) <br>
 -w : Match whole word. <br>
 -o : Print only the matched parts of a matching line, <br>
      with each such part on a separate output line.<br>

 -A n : Prints searched line and nlines after the result. <br>
 -B n : Prints searched line and n line before the result. <br>
 -C n : Prints searched line and n lines after before the result. <br>
```


Text here
 
***


Created: 04/13/2022 (C. Lizárraga); 
Last update: 04/14/2022 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)


<img src="https://datascience.arizona.edu/sites/default/files/footer-logo.png" width="256">
  
