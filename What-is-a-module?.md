A module is how rerun organizes commands. 
Think of a module as a command library. 
Sometimes commands in a module interoperate with other commands in the same module and sometimes with commands in other modules.
Each command in a module has a corresponding shell script. 

At the file level, a module is a directory 
layout convention that rerun knows about.
The `rerun` command itself does nothing
other than lookup the command script
from the module directory structure and pass 
any user arguments to it.

All the work is done by the script in the module.

### Why do we want a rerun module?

Generally, you create a new module any time you want to 
capture some process into a set of commands. Often times,
each command will be the official implementation for one
of your valuable "keeper scripts".

Other benefits:
* Makes TDD easier
* Makes your code easier to understand
* Keeps your implementations inside a black box
* Easier to work with team members with varying levels of programming experience. 


### Whats important to releasing a module?

It's good to imagine taking care of your module after you finish it.
Of course, you want ease of use. The rerun modular interface helps
users of the module by giving them a predictable command line syntax.
Documentation always helps an end user. The module should come with 
a set of docs suitable for two kinds of users:

* end user docs explain how to use the commands in the module
* developer docs that make the code visible and help in fixing bugs or add new features

Use `stubbs:docs` to generate a documentations site whenever you release your module.

Beyond this, the module should include a set of tests so anybody can verify the module works as intended. The `stubbs:test` command will run your test plans.

### How do I create a module?

[Stubbs](https://github.com/rerun/rerun/tree/master/modules/stubbs) is a tool to help you develop and maintain your own rerun modules. See the [[Tutorial]].

The stubbs module contains a set of commands that guide you
through the normal development cycle:

* Create a module. 
* Add a command.
* Add options to the command.
* Edit and Test the command.
* Release a module.

_Stubbs interactive mode_

Sometimes building up a command line is inconvenient.

The following stubbs commands support an interactive mode: add-module, add-command, add-option, rm-option.