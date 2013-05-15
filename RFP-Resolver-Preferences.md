## Context

R5 resolving may produce multiple matches for the same requirement. For example when the `osgi.extender=osgi.ds` capability is required, this can be satisfied by either Equinox DS or Felix SCR. The only way for the user to express a preference between these choices is to reorder the repositories, using the "Repository Selection" panel. However this is a very blunt tool, as it is not possible to express a preference between different resources within the same repository.

## Requirements

* It must be possible to express fine-grained preferences between providers of a capability.
* Preferences should be able to reorder the capabilities returned by the `findProviders()` method, e.g. to express that CapA is preferred over CapB, but CapB is still acceptable. 
* Preferences should be able to prevent capabilities being returned from the `findProviders()` method, e.g. to express that CapB is unacceptable.
* Preferences may be provided via the interactive resolve GUI in Bndtools.
* Preferences may be persisted in a workspace file, to avoid repeated prompting with the same questions.

## Technical Solution

Okay I know this is an RFP but I can't resist some discussion of possible solutions.

A preference is a match rule. The resolve context calls the `findProviders()` method of each repository and then applies the rulebase to the capabilities. Each matching rule adjusts the score of the target capability, or removes it entirely.

Examples of rules, in a kind of pseudo-code:

* "For namespace `osgi.extender` matching `(osgi.extender=osgi.ds)(osgi.identity=org.eclipse.equinox.ds)` adjust score -10"
* "For namespace `osgi.extender` matching `(osgi.extender=osgi.ds)(osgi.identity=org.apache.felix.scr)` adjust score +10"

Together these ensure Felix SCR is preferred over Equinox DS. To ensure we *never* get Equinox DS:

* "For namespace `osgi.extender` matching `(osgi.extender=osgi.ds)(osgi.identity=org.eclipse.equinox.ds)` remove provider"

## ResolverHook Plugin Interface

Bnd 2.2 supports a `ResolverHook` plugin interface, similar to the OSGi standard interface of the same name. If installed as a workspace plugin, the Resolve Context will call its `filterMatches` method before returning the provider candidates to the resolver. The solution could be built on this hook plugin; however this approach has some limitations:

* The plugin is installed into the Workspace, and so affects all resolutions against all bndrun files in that workspace. We will probably need different rules for different bndrun files.
*  The `filterMatches` method takes a Collection rather than a List, therefore it is easy to remove matches but hard to reorder them.
* If rules are persisted in the bndrun file but the plugin is not installed in the workspace, then no rule processing will occur.

Probably the rule processing needs to be implemented directly in the Resolve Context.