Rerun concepts worth noting:


_Modules_

* A directory containing an organized set of Commands and corresponding scripts.

_Commands_

* A named action with a corresponding script. Command parameters are called *options*. Each option can take an argument, default value and state if it is required.

_Tests_

* A Command unit test script executed by [roundup](https://github.com/bmizerany/roundup).

_Archives_

* An executable self-contained packaged set of Modules and rerun. Archives provide an easy distribution format.

-Metadata_

* A set of properties about a module, command or option. Metadata properties are simple key value pairs (e.g., PROP=VAL)

Of course, there is the basic notion of command dispatch, but that's the basis for this whole project!

