## Context

R5 resolving may produce multiple matches for the same requirement. For example when the `osgi.extender=osgi.ds` capability is required, this can be satisfied by either Equinox DS or Felix SCR. The only way for the user to express a preference between these choices is to reorder the repositories, using the "Repository Selection" panel. However this is a very blunt tool, as it is not possible to express a preference between different resources within the same repository.

## Requirements

* It must be possible to express fine-grained preferences between providers of a capability.
* Preferences should be able to reorder the capabilities returned by the `findProviders()` method, e.g. to express that CapA is preferred over CapB, but CapB is still acceptable. 
* Preferences should be able to prevent capabilities being returned from the `findProviders()` method, e.g. to express that CapB is unacceptable.
* Preferences may be provided via the interactive resolve GUI in Bndtools.
* Preferences may be persisted in a workspace file, to avoid repeated prompting with the same questions.