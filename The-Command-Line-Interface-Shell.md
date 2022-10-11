# The Command Line Interface Shell

***

## The Command Line Interface (CLI)

The [Command Line Interface](https://en.wikipedia.org/wiki/Command-line_interface) is the standard way of interacting thru a [shell](https://en.wikipedia.org/wiki/Shell_(computing)) (command line interpreter) with an [Operating System](https://en.wikipedia.org/wiki/Operating_system) ([UNIX](https://en.wikipedia.org/wiki/Unix), [Linux](https://en.wikipedia.org/wiki/Linux), [MacOS](https://en.wikipedia.org/wiki/MacOS),and others). There are several shell options in the Unix/Linux systems environments, which are used in diverse applications:

<img width="512" alt="Screen Shot 2022-02-24 at 16 46 50" src="https://user-images.githubusercontent.com/97635720/155626381-e75384a0-515b-43b1-b8bb-ad4bc160a633.png">

* [Bourne Shell - /bin/sh](https://en.wikipedia.org/wiki/Bourne_shell)
* [**Bourne Again Shell - /bin/bash**](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) - Most used by default.
* [C Shell - /bin/csh](https://en.wikipedia.org/wiki/C_shell)
* [Debian Almquist Shell - /bin/dash](https://en.wikipedia.org/wiki/Almquist_shell#dash)
* [Korn Shell - /bin/ksh](https://en.wikipedia.org/wiki/KornShell)
* [Tcsh - /bin/tcsh](https://en.wikipedia.org/wiki/Tcsh)
* [Z shell - /bin/zsh](https://en.wikipedia.org/wiki/Z_shell)

Many Linux systems users use _/bin/bash_, that comes configured by default. To find out which _shell_ you are using in a terminal session type: _echo $SHELL_.

The _Shell_ or _command line interpreter_, is the intermediary between the user and the operating system. It interprets what we type. If the typed command is not recognized by the interpreter it will generate a warning or help us complete the posible commands. 

 
<img width="768" alt="Screen Shot 2022-02-24 at 17 28 25" src="https://user-images.githubusercontent.com/97635720/155630461-86cb5a80-9c2c-4da5-8373-08eecb6c3837.png">


It's possible to change the Shell program, simply we can run a Shell on top of another. To finish a user session in that Shell, we type _exit_.

Most shells are equivalent, they have many characteristics in common. The differences are noted when we try to write [Sell command scripts](https://en.wikipedia.org/wiki/Shell_script), called [Shell Scripting](https://en.wikipedia.org/wiki/Scripting_language) which is done to automate repetitive tasks. 


***

### CLI Options

There are several options to access a CLI on a local computer:

* **Linux Terminal** that is included in every Linux system.
* **MacOS Terminal** included in every MacOS system, under _Applications/Utilities_.

If the previous local options are not available, there are cloud accessible CLI options:

* [**Google Cloud Shell**](https://shell.cloud.google.com/), requiring a Google account.
* [**Cyverse Cloud Shell**](https://de.cyverse.org/apps) for Cyverse users.  
* [**UA HPC Interactive Desktop**](https://ood.hpc.arizona.edu/pun/sys/dashboard/batch_connect/sys/bc_desktop/desktop/session_contexts/new), for UA HPC users.  

***

### Google Cloud Shell

<img width="840" alt="Screen Shot 2022-02-24 at 15 58 33" src="https://user-images.githubusercontent.com/97635720/155621942-aae78491-e26f-4981-a7f4-b6a4f60d8d06.png">

(Image credit: Author, CC)


Google offers a Shell for a Command Line Interface. We can connect to it using a Google Account via a Web Browser. Recommended browsers are _Firefox_, _Google Chrome_, bur does not exclude others (?). 

The URL for launching a Google Cloud Shell is: https://shell.cloud.google.com

(You can watch an **Introduction to Google Cloud Shell** in this [6 min video by Diane K. Patterson](https://arizona.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=0b928f13-61d5-4cc2-9adb-add50123d4a8)).

Also, it is important that you read this [Basic Tutorial about Google Cloud Shell Setup](https://github.com/clizarraga-UAD7/Workshops/blob/main/Google_cloudshell_setup.pdf) by Dianne K. Patterson.
 
***

### CyVerse CLI

<img width="840" alt="Cyverse VICE CLI" src="https://github.com/clizarraga-UAD7/Workshops/blob/main/CyverseVICE_CLI.png?raw=true">

(Image credit: Author, CC)

If you are a CyVerse user, you can launch a _CLI Cloud Shell_ instance, via the [Discovery Environment Dashboard](https://de.cyverse.org/dashboard), under _Apps_, and then access it thru the _Analyses_ option. This is an Ubuntu Linux terminal. 

When you are done, type _exit_ in the terminal, and then go to _Analyses_, select the _running Cloud Shell_ and go to _More actions_ and _Terminate_ the Shell.
***

### UA HPC Interactive Desktop

<img width="840" alt="UA HPC Interactive Desktop" src="https://github.com/clizarraga-UAD7/Workshops/blob/main/HPC_InteractiveDesktop.png?raw=true">

(Image credit: Author, CC)

If you are a UA HPC user, then you can access via web the [ood.hpc.arizona.edu](https://ood.hpc.arizona.edu/) dashboard and request an _Interactive Desktop_, that offers you a virtual Centos 7 Linux system. Use the default values, specify your HPC group and launch the instance. You may need to wait in the queue, until the Desktop is ready and open it. 

When you are done, you can select System/Shutdown the Interactive Desktop. 

***


## UNIX Shell


<img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/UNIXShell_image.png?raw=true" width="840" alt="Unix Shell">


The [command line interface (CLI)](https://en.wikipedia.org/wiki/Command-line_interface) or [Shell](https://en.wikipedia.org/wiki/Shell_(computing)), is inherited from the [UNIX shell](https://en.wikipedia.org/wiki/Unix_shell), and it includes a family of user and system administration commands.

In the following table we present a minimum set of commands to get started.

| Command |   Description |
| :-:     |   :--         |
| [`man command1`](https://www.man7.org/linux/man-pages/man1/man.1.html) | Show manual entry for `command1` |
| [`apropos`](https://www.man7.org/linux/man-pages/man1/apropos.1.html) | Search the manual pages and descriptions |
| [`pwd`](https://www.man7.org/linux/man-pages/man1/pwd.1.html) | Present working directory |
| [`cd`](https://www.man7.org/linux/man-pages/man1/cd.1p.html) | Change to directory |
| `cd` or `cd ~` | Change to Home directory |
| `cd ..` | Change to parent directory |
| [`ls -al`](https://www.man7.org/linux/man-pages/man1/ls.1.html) | List all files in directory |
| `ls -alR`    | List all files recursively |
| [`cat file1`](https://www.man7.org/linux/man-pages/man1/cat.1.html) | Concatenate `file1` and display contents to screen |
| `cat file1 file2 > file3` | Concatenates `files1` and `file2` and writes to `file3` |
| `cat file4 >> file3`    | Appends `file4` contents to existing `file3` |
| [`cp`](https://www.man7.org/linux/man-pages/man1/cp.1.html) | Copy files and directories |
| `cp file1 dir1` | Make a copy of `file1` into directory `dir1` |
| `cp -r dir1 dir2` | Copy recursively directory `dir1` into directory `dir2` |
| [`mv`](https://www.man7.org/linux/man-pages/man1/mv.1.html) | Rename files |
| `mv file1 new_file` | Renames `file1` to `new_file` |
| [`rm`](https://www.man7.org/linux/man-pages/man1/rm.1.html) | Remove or delete files (Use with Caution) |
| `rm file1` | Removes `file1` permanently |
| `rm -r dir1` | Removes the directory `dir1` and all its contents permanently | 
| [`rmdir`](https://www.man7.org/linux/man-pages/man1/rmdir.1p.html) | Removes an empty directory | 
| [`history`](https://www.man7.org/linux/man-pages/man3/history.3.html) | Show command line history |
| [`clear`](https://www.man7.org/linux/man-pages/man1/clear.1.html) | Clear the terminal screen |
| [`touch`](https://www.man7.org/linux/man-pages/man1/touch.1.html) | Create an empty file if it does not exist |
| [`head`](https://www.man7.org/linux/man-pages/man1/head.1.html) |  Show the first part of a file |
| [`tail`](https://www.man7.org/linux/man-pages/man1/tail.1.html) | Show the last part of a file |
| [`more`](https://www.man7.org/linux/man-pages/man1/more.1.html) | Show the contents of a file, one page at a time forward |
| [`less`](https://www.man7.org/linux/man-pages/man1/less.1.html) | The opposite of more. Show the contents of a file, one page at a time forward and backward |

Other useful commands 

| Command | Description |
| :-: | :-- |
| [`echo`](https://www.man7.org/linux/man-pages/man1/echo.1.html) | Display a line of text |
| `echo abcd > file1` | Echo `abcd` and write to `file1` |
| `echo $SHELL` | Display the value of the `SHELL` variable |
| `echo $PATH`  | Display `PATH` environment variable |
| [`file`](https://www.man7.org/linux/man-pages/man1/cp.1.html) | Return the type of file |
| [`tar cvf dir1.tar dir1`](https://www.man7.org/linux/man-pages/man1/tar.1.html) | Archive a whole directory and contents |
| `tar xvf dir.tar` | Will unarchive tar file and restore its contents and directory structure | 
| [`gzip file.tar`](https://linux.die.net/man/1/gzip) | Will produce compressed  `file.tar.gz` |
| [`gunzip file.tar.gz`](https://linux.die.net/man/1/gzip) | Will uncompress file and return `file.tar` |

## File ownership & permissions.

<img src="https://pbs.twimg.com/media/FcWdtXLWQAAZwY1?format=jpg" width=640 alt="File permissions">

| Command | Description |
| :-: | :-- |
| [`chown username filename`](https://www.man7.org/linux/man-pages/man1/chown.1.html) | Change ownership of a file |
| [`chgrp group name filename`](https://www.man7.org/linux/man-pages/man1/chgrp.1.html) | Change group name of a file |
| [`chmod +x filename`](https://www.man7.org/linux/man-pages/man1/chmod.1.html) |  Making a file executable | 
| or `chmod 755 filename` | 

## Process/Job control
| Command | Description |
| :-: | :-- |
| `Ctrl-C`| Abort job execution |
| `Ctrl-Z`| Suspend job execution |
| [`jobs -l`](https://www.man7.org/linux/man-pages/man1/jobs.1p.html)| List jobs of current session |
| [`ps ax`](https://www.man7.org/linux/man-pages/man1/ps.1.html)| List system processes |
| `ps u`| List user processes |
| `command &` | Run `command` in background |
| [`fg %Number`](https://www.man7.org/linux/man-pages/man1/fg.1p.html) | Run job in foreground |
| [`kill -9 PID](https://www.man7.org/linux/man-pages/man1/kill.1.html) | Terminate process with ID number | 

## Other utilities
| Command | Description |
| :-: | :-- |
| [`cal 10 2022`](https://www.man7.org/linux/man-pages/man1/cal.1.html) | Displays a calendar |
| [`date`](https://www.man7.org/linux/man-pages/man1/date.1.html) | Displays system date and time | 
| [`bc -il (ENTER)`](https://www.man7.org/linux/man-pages/man1/bc.1p.html) | Arbitrary precision calculator |

## Text editors.

If you need to create/edit/modify a text file or source code, most systems include a family of basic editors. 

Please explore the possible text editors included in your system:

* [vim text editor](https://en.wikipedia.org/wiki/Vim_(text_editor)): [vim help](https://readthedocs.org/projects/vimguide/downloads/pdf/latest/) | [vim 101](https://www.linux.com/training-tutorials/vim-101-beginners-guide-vim/). Vim is a free and open-source, screen-based text editor program.
* [pico text editor](https://en.wikipedia.org/wiki/Pico_(text_editor)): [pico editor manual](https://documentation.its.umich.edu/node/241). Pico is a text editor for Unix and Unix-like computer systems. 
* [Emacs](https://en.wikipedia.org/wiki/Emacs) : [Basic Emacs](https://www.cs.colostate.edu/helpdocs/emacs.html) | [Emacs HowTo](https://tldp.org/HOWTO/pdf/Emacs-Beginner-HOWTO.pdf). Emacs or EMACS is a family of text editors that are characterized by their extensibility. 
* [Atom text editor](https://en.wikipedia.org/wiki/Atom_(text_editor)) | [Atom basics](https://flight-manual.atom.io/getting-started/sections/atom-basics/). Atom is a free and open-source text and source code editor for macOS, Linux, and Microsoft Windows with support for plug-ins written in Node.js, and embedded Git Control, developed by GitHub. 
* [Visual Studio Code](https://code.visualstudio.com/) | [Docs](https://code.visualstudio.com/docs). Visual Studio Code, also commonly referred to as VS Code, is a source-code editor made by Microsoft for Windows, Linux and macOS. Features include support for debugging, syntax highlighting, intelligent code completion, snippets, code refactoring, and embedded Git.


***

## Resources

**Online Help**
* [Explain Shell](https://explainshell.com/#). Explains a Linux command.
* [Linux Commands Cheat Sheet. Option 1](https://www.guru99.com/linux-commands-cheat-sheet.html) 
* [Linux Commands Cheat Sheet. Option 2](https://linuxconfig.org/linux-commands-cheat-sheet)

**Other resources**
* [Neuro Imaging Workshop](https://bitbucket.org/dpat/neuro4rii/src/main/). Dianne K. Patterson, UofA
* [UNIX Tutorial for Beginners](http://www.ee.surrey.ac.uk/Teaching/Unix/). M.Stonebank@surrey.ac.uk.
* [UNIX Camp for Neuroimagers. Openclass.ai.](https://arizona.openclass.ai/classes/unix-camp-for-neuroimagers).  Dianne K. Patterson, UofA. 


***

Created: 02/24/2022 (C. Lizárraga); 
Updated: 10/10/2022 (C. Lizárraga).


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)


[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
