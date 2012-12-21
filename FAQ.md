## General

### Why rerun?

We have a page just for that question! See: [[Why rerun?]] 

### What are the system requirements?

A unix environment and a bash shell. 
At this time Centos/Ubuntu/RedHat Linux, Mac OS X and Solaris have been tested. In theory, rerun could work on a Windows host using a cygwin environment (let us know if you try rerun on cygwin). 

### Is rerun a big framework?

No. Rerun is a small shell script and a set of conventions. Most of this project content is documentation.
Functionality is delivered through rerun modules. See [stubbs](/rerun/rerun/tree/master/modules/stubbs) to make a module.

### Do I need to know Bash?

No. If you are just executing rerun commands you just need some amount of command-line shell familiarity.

If you are creating modules and implementing command scripts, basic shell scripting is assumed. Rerun itself is written using Bash.

### Any pointers to shell programming and utilities?

Tip#1: Stick with [POSIX syntax](http://pubs.opengroup.org/onlinepubs/9699919799/utilities/contents.html) for best compatibility. See: http://shellhaters.heroku.com/posix for a great table of contents.

Steve Parker has a well known tutorial for bash scripting: http://steve-parker.org/sh/sh.shtml

### Do I need development tools?

You need a good text editor (e.g., Vim, emacs or Textmate) and a shell.

### Does rerun have software dependencies?

Rerun itself depends on the bash shell and a small number of ubiquitous unix utilities like grep and awk.
If you are generating documentation using the `stubbs:docs` command, you will also need pygmentize and markdown.

### Odd and Humorous

Fun and odd realizations may strike you while getting to know rerun. We want to keep these for posterity. Send us yours!

[[Quotes]]
     