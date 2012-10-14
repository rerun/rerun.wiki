Don't tools like cfengine, puppet and chef for configuration management or
mcollective, juju, fabric, salt and func for distributed execution already
cover the bases when it comes to automation? 
The answer to that question is most likely "Yes". So why introduce a tool like rerun?

During my travels through large mature enterprise organizations I see
a pretty common need to improve handoffs between teams that use 
traditional shell scripting approaches. Handoff problems typically stem from the lack of consistent syntax, documentation and the form of the tools passed between groups.

![logo](rerun-logo.png)

Rerun is aimed at organizational issues and not technical ones.
Rerun wants to help you raise the bar on how you write tools you want to implement in traditional shell.
You might find rerun useful for groups that have scripting skills
but are unable to adopt a more sophisticated (and probably superior) 
alternative. Rerun can help bridge your efforts from ad hoc scripting
to modularized formalized procedures that ultimately may be replaced
by a more sophisticated tool or process.

Virtues `rerun` strives for:

* _Stupid simple_. The `rerun` implementation is one executable script.
* _Clean interfaces_. Put a standard calling syntax on your scripts.
* _Modularity_. Scripts are organized into rerun modules and commands.
* _Low barrier of entry_. In mature orgs, some teams can't foist ruby or python writing skills on other teams.
* _Path of least resistance_. For devs who hand over traditional scripts to the ops side of the house.
* _Simple convention_. Scripts (and optional metadata) are organized into simple directory layout.
* _Development guard rails_. Includes a tool to help create modules. The included "stubbs" module will help you maintain rerun conventions.
* _No root user_. Rerun does not assume you are running as root (and I would discourage it, if sudo can be used).
* _Nice operating environment_. Bash command completion makes it easy to list and use rerun commands (with a little color thrown in to boot). 

If this effort strikes your fancy consider a [[Contribution]].

## Why the name?

Who doesn't find inspiration mining [TV culture](http://en.wikipedia.org/wiki/What's_Happening!!) for a suitably campy yet short name for their open source project?

![rerun dance](https://riverdalesecondgrade.wikispaces.com/file/view/rerun-dance-o.gif/247773623/rerun-dance-o.gif)

## Next steps

[&larr; Home](/rerun/rerun/wiki)
__|__
[Installation &rarr;](Installation)