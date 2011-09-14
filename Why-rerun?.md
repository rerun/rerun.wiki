Don't tools like chef and puppet for configuration management or
mcollective, fabric and func for distributed execution already
cover the bases? 
The answer to that question is "Yes" so why introduce a tool like rerun?

During my travels in large mature enterprise organizations I see
a not so uncommon need to enhance traditional shell scripting 
approaches that facilitate handoffs between teams.

Rerun is aimed more at organizational issues and not technical ones.
You might find rerun useful for groups that have scripting skills
but are unable to adopt a more sophisticated (and probably superior) 
alternative.

Here are some virtues `rerun` aims to achieve:

* Stupid simple. The `rerun` implementation is one executable script.
* Establish common invocation and option passing. Puts a standard calling syntax on your scripts.
* Modularity: Scripts are organized into rerun modules.
* For mature orgs that have political restrictions. Some teams can't foist ruby or python writing skills.
* Might be easier to pass traditional scripts from the apps side of the house to the ops side
* Simple convention. Scripts (and optional metadata) are organized into simple layout.
* Includes a tools to help create modules. The included "stubbs" modules will help you keep to rerun conventions.
