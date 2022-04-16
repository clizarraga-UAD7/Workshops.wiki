## Introduction to Command Line Programming.
 
![Nautilus Pompilius](https://upload.wikimedia.org/wikipedia/commons/6/64/Nautilus_pompilius_%28YPM_IZ_022690%29_002.jpeg)

(Image: Nautilus Pompilius. Wikimedia Commons, CC)

***

[UNIX](https://en.wikipedia.org/wiki/Unix)/[Linux](https://en.wikipedia.org/wiki/Linux)/[MacOS](https://en.wikipedia.org/wiki/MacOS) or any [other Unix-like Operating systems](https://en.wikipedia.org/wiki/Unix-like), include a [Command Line Interface](https://en.wikipedia.org/wiki/Command-line_interface) via a [Terminal emulator program](https://en.wikipedia.org/wiki/Terminal_emulator). 

The user can interact with the [Operating System](https://en.wikipedia.org/wiki/Operating_system) via a [Shell or Command Line Interpreter](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_interpreter) or also known as Shell, that interprets a sequence of lines of text entered by a user. 

***

### UNIX Shells

There is a wide family of available of [UNIX shells](https://en.wikipedia.org/wiki/Unix_shell). We mention the most current used ones that come by default in Linux and MacOS systems:

* [Bourne Again Shell: `/bin/bash`](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) (Linux systems default)
* [Z shell: `/bin/zsh`](https://en.wikipedia.org/wiki/Z_shell) (MacOS systems default)

The Z Shell has backward compatibility with the Bash Shell have similar functionality. To find out which Shell your Terminal is running on, please type:

> `echo $SHELL` (ENTER)

One of the advantages of working with these Shells is that, they inherit the some editing commands from the [GNU Emacs Editor](https://en.wikipedia.org/wiki/GNU_Emacs). This allows us to move our cursor to move and "edit" the command line text.

For completeness we [summarize these commands](https://ccrma.stanford.edu/guides/package/emacs/emacs.html), because we will be using them extensively:

| Command | Action |
| :--     | :--    |
| **Positioning** |   | 
| `Ctrl+f`  | Moves the cursor one character **forward** |
| `ESC`, `f`    | Moves the cursor one word **Forward** |
| `Ctrl+b`  | Moves the cursor one character **backward** |
| `ESC`, `b`    | Moves the cursor one word **Backward** |
| `Ctrl+a`  | Moves the cursor to the **beginning of line** |
| `Ctrl+e`  | Moves the cursor to the **end of line** |
| `Ctrl+p`  | Moves the cursor to the **previous line** in commands history|
| `Ctrl+n`  | Moves the cursor to the **next line** in commands history|
| **Memory buffer** |         |
| `Ctrl+k`  | Sends contents of right region after cursor to memory (a.k.a. _Kill_. Memory keeps only last contents if overwritten) |
| `Ctrl+y` | Flushes the contents in memory into cursor position (a.k.a. _Yank_) |

Having these commands in mind, will ease our job of command line editing when needed. 

Also, take advantage of the word completion capability offered by the Shell, for example in the case of long file/directory names. 

***

#### Pipes and redirecting output

| Command | Action  |
| :--     | :--     |
| `cat file \| less`   | Redirects standard output as standard input to next command [_less_](https://www.linuxcommand.org/lc3_man_pages/less1.html) |
| `ls -al \| tee out.txt` | Sends output to screen and at the same time writes output to _out.txt_ | 
| `echo 'Hello Word!' > hello.txt` | Redirects standard output and writes it to a file _hello.txt_ |
| `echo 'Hello back!  >> hello.txt` | Appends the phrase to the end of the file _hello.txt_ | 


***

### Text processing in the Shell

The Shell includes at least the following tools for text processing:
* [`cut`](https://en.wikipedia.org/wiki/Cut_(Unix)):  A command-line utility that allows you to cut parts of lines from specified files or piped data and print the result to standard output.
* [`grep`](https://en.wikipedia.org/wiki/Grep). A command-line utility for searching plain data texts for [regular expressions](https://en.wikipedia.org/wiki/Regular_expression)
* [`sed`](https://en.wikipedia.org/wiki/Sed). It is a stream editor command-line tool, that parses and transforms text.  
* [`awk`](https://en.wikipedia.org/wiki/AWK). Is a programming language for text processing and data extraction. 
* [`perl`](https://en.wikipedia.org/wiki/Perl). Is a general-purpose UNIX [scripting language](https://en.wikipedia.org/wiki/Scripting_language) for making reporting easier. 

In this tutorial we will focus on: `cut`, `grep`, `sed` and `awk` only. Perl is out of the scope of this workshop. 

*** 

##### Downloading a common text file. 

For this purpose, we will download a free text file from the [Gutenberg Project](https://www.gutenberg.org/ebooks/17192):[The Raven](https://www.gutenberg.org/cache/epub/17192/pg17192.txt), a Poem by Edgar Allan Poe. (Please download [this short text file from Github](https://github.com/clizarraga-UAD7/Datasets/blob/main/TheRaven.txt))

*** 


***

#### Cut - A command-line utility for extracting sections of a line.

Reading the [Man Pages](https://www.linuxcommand.org/lc3_man_pages/man1.html): : [`man cut`](https://www.linuxcommand.org/lc3_man_pages/cut1.html)

```
Syntax:
cut OPTION... [FILE]...

Options description:
-f (--fields=LIST) - Select specifying a field, set of fields, or range of fields (Separated by "TAB").
-b (--bytes=LIST) - Select by specifying a byte, a set of bytes, or a range of bytes.  
-c (--characters=LIST) - Select by specifying a character, set of characters, or range of characters.

You can use one, and only one of the options listed above.

Other options are:
-d (--delimiter) - Specify a delimiter that will be used instead of the default “TAB” delimiter.   
--complement - Display complement the selection. 
-s (--only-delimited) - By default cut prints the lines that contain no delimiter character. 
--output-delimiter - The default of cut is to use the input delimiter as the output delimiter. 

The cut command can accept zero or more input FILE names. When FILE is -, cut reads the standard input.

```

| Examples |  
| :-- |
| `echo "Lorem ipsum dolor sit amet consectetur" \| cut -d ' ' -f 1,3` |
| `echo "Lorem ipsum dolor sit amet consectetur" \| cut -d ' ' -f 3-9` |
| `echo "Lorem ipsum dolor sit amet consectetur" \| cut -c 3-9` |
| `echo "Lorem ipsum dolor sit amet consectetur" \| cut -d ' ' -f -3`  |
| `echo "Lorem, ipsum, dolor, sit, amet, consectetur" \| cut -d ',' -f 3-`  |
| (Execute next 3 lines) |
| `echo "Lorem:ipsum:dolor:sit:amet:consectetur" > lorem.txt`           |
| `echo "urna:consequat:felis:vehicula:class:ultricies:mollis:dictumst" >> lorem.txt` |
| `cut -d ':' -f 3-5 lorem.txt` |


***

#### Grep - print lines that match patterns 

The `grep` filter searches file contents for a particular pattern of characters, and displays all lines that contain that pattern. The pattern that is searched is referred to as the _regular expression_. (`grep` = "global search for regular expression and print out")

We can check the [Man Pages](https://www.linuxcommand.org/lc3_man_pages/man1.html): [`man grep`](https://www.linuxcommand.org/lc3_man_pages/grep1.html)

```
 Syntax: 
 `grep` [options] pattern [files]
 
 Options Description: 
 -c : This prints only a count of the lines that match a pattern. 
 -h : Display the matched lines, but do not display the filenames. 
 -i : Ignores, case for matching. 
 -l : Displays list of a filenames only. 
 -n : Display the matched lines and their line numbers. 
 -v : This prints out all the lines that do not matches the pattern. 
 -e exp : Specifies expression with this option. Can use multiple times. 
 -f file : Takes patterns from file, one per line. 
 -E : Treats pattern as an extended regular expression (ERE) 
 -w : Match whole word. 
 -o : Print only the matched parts of a matching line, 
      with each such part on a separate output line.

 -A n : Prints searched line and nlines after the result. 
 -B n : Prints searched line and n line before the result. 
 -C n : Prints searched line and n lines after before the result. 

```

##### Learning common regex metacharacters


Square brackets can be used to define a list or range of characters to be found. So:

`[ABC]` matches A or B or C.<br>
`[A-Z]` matches any upper case letter. <br>
`[A-Za-z]` matches any upper or lower case letter. <br>
`[A-Za-z0-9]` matches any upper or lower case letter or any digit. <br>

Then there are:

`.` matches any character. <br>
`\d` matches any single digit. <br>
`\w` matches any part of word character (equivalent to `[A-Za-z0-9]`). <br>
`\s` matches any space, tab, or newline. <br>
`\` used to escape the following character when that character is a special character. So, for example, a regular expression that found `.com` would be `\.com` because `.` is a special character that matches any character. <br>
`^` is an “anchor” which asserts the position at the start of the line. So what you put after the caret will only match if they are the first characters of a line. The caret is also known as a circumflex. <br>
`$` is an “anchor” which asserts the position at the end of the line. So what you put before it will only match if they are the last characters of a line. <br>
`\b` asserts that the pattern must match at a word boundary. Putting this either side of a word stops the regular expression matching longer variants of words. So:
- the regular expression `mark` will match not only _mark_ but also find _marking_, _market_, _unremarkable_, and so on. <br>
- the regular expression `\bword` will match _word_, _wordless_, and _wordlessly_.
- the regular expression `comb\b` will match _comb_ and _honeycomb_ but not _combine_.
- the regular expression `\brespect\b` will match _respect_ but not _respectable_ or _disrespectful_.

Other useful special characters are:

`*` matches the preceding element zero or more times. For example, `ab*c` matches _ac_, _abc_, _abbbc_, etc. <br>
`+` matches the preceding element one or more times. For example, `ab+c` matches _abc_, _abbbc_ but not _ac_. <br>
`?` matches when the preceding character appears zero or one time. <br>
`{VALUE}` matches the preceding character the number of times defined by VALUE; ranges, say, 1-6, can be specified with the syntax `{VALUE,VALUE}`, e.g. `\d{1,9}` will match any number between one and nine digits in length. <br>
`|` means or. <br>
`/i` renders an expression case-insensitive (equivalent to `[A-Za-z]`).<br>


| Examples | Description |
| :--      | :--            |
| `grep -i Raven TheRaven.txt` | Print lines having the string `Raven` ignoring case  |
| `grep -n '^The' TheRaven.txt`| Print line number and lines beginning with `The`  |
| `grep 'en!$' TheRaven.txt` | Print lines ending with `en!` |
| `grep -in '\bsmil' TheRaven.txt` | Print the line number and line starting with word `smil` | 
| `grep '\bthe\b' TheRaven.txt \| wc` | Count the number of lines that include the word ` the ` |
| `grep 'ing\b' TheRaven.txt \| wc` | Count the number of lines that include a word ending with `ing` |

 

***

### Sed (stream editor). 

The `sed` command in UNIX stands for stream editor and it can perform many functions on file like searching, find and replace, insertion or deletion. 

We can check the [Man Pages](https://www.linuxcommand.org/lc3_man_pages/man1.html): [`man sed`](https://www.linuxcommand.org/lc3_man_pages/sed1.html)

***

### AWK (pattern scanning and processing language)

AWK is a full scripting language, as well as a complete text manipulation toolkit for the command line. The awk command was named using the initials of the three people who wrote the original version in 1977: Alfred Aho, Peter Weinberger, and Brian Kernighan. 

Check the [Man Pages](https://www.linuxcommand.org/lc3_man_pages/man1.html): [`man awk`](https://www.linuxcommand.org/lc3_man_pages/awk1.html). 


### References

* [`man cut`](https://www.linuxcommand.org/lc3_man_pages/cut1.html)
* [`man grep`](https://www.linuxcommand.org/lc3_man_pages/grep1.html)
* [16 grep Command Examples to Help You in Real-World](https://geekflare.com/grep-command-examples/). Abhishek Nair. GeekFlare.com.
* [How to Use the grep Command on Linux](https://www.howtogeek.com/496056/how-to-use-the-grep-command-on-linux/). Dave McKay. HowToGeek.com. 
* [`man sed`](https://www.linuxcommand.org/lc3_man_pages/sed1.html)
* [How to use the sed command on Linux](https://www.howtogeek.com/666395/how-to-use-the-sed-command-on-linux/). Dave McKay. HowToGeek.com. 
* [`man awk`](https://www.linuxcommand.org/lc3_man_pages/awk1.html)
* [How to use the awk command on Linux](https://www.howtogeek.com/562941/how-to-use-the-awk-command-on-linux/). Dave McKay. HowToGeek.com.
* [Linux Man Pages](https://www.linuxcommand.org/lc3_man_page_index.php#other)

***


Created: 04/13/2022 (C. Lizárraga); 
Last update: 04/14/2022 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)


<img src="https://datascience.arizona.edu/sites/default/files/footer-logo.png" width="256">
  
