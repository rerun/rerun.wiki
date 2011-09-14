System Requirements: 

* Bash shell and a unix system environment. 

No packaging exists for rerun.  For now, simply "git clone" it.

    cd /tmp
    git clone git://github.com/dtolabs/rerun.git
    cd rerun

After it is downloaded, invoke the rerun executable to see a module list.

    $ ./rerun 
    [modules]
      stubbs: "Simple rerun module builder"

The [stubbs](https://github.com/dtolabs/rerun/tree/master/modules/stubbs)
module is included and you'll find it useful to create your own modules.
See [README.md](/dtolabs/rerun) for general usage information.

Rerun looks for modules in an environment variable called `RERUN_MODULES`
but if it is not set it checks the current working directory for a 
subdirectory called "modules".

If you care about packaging, feel free to contribute your ideas.