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

Rerun allows you to create modules in a supported interpreted language (currently, bash and python). 

### Any pointers to shell programming and utilities?

Tip#1: Stick with [POSIX syntax](http://pubs.opengroup.org/onlinepubs/9699919799/utilities/contents.html).

See: http://shellhaters.heroku.com/posix for a great table of contents.

### Do I need development tools?

You need a good text editor (e.g., Vim, emacs or Textmate) and a shell.

### Does rerun generate man pages?

The stubbs:docs command will generate a unix style manage page for you if
you are developing a module.

Users can run "rerun --manual <module>" to see a man page for the given module.

![screenshot](rerun-module-manual.png)


### Odd and Humorous

Fun and odd realizations may strike you while getting to know rerun. We want to keep these for posterity. Send us yours!

[[Quotes]]
     