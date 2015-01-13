# Bndtools 2.4.1

Bndtools 2.4.1 includes the following changes to [2.4.0](https://github.com/bndtools/bndtools/wiki/Changes-in-2.4.0):

* [bnd#708](https://github.com/bndtools/bnd/issues/708) Package not imported when a sub-package is contained in the bundle
* [bndtools#954](https://github.com/bndtools/bndtools/issues/954) Runfile resolver seems to be very fragile and easy to provoke into OOM errors
* [-pom instruction](http://bnd.bndtools.org/instructions/pom.html) enhancements to provide more control over the location and contents of the generated pom file
* [bnd#746](https://github.com/bndtools/bnd/pull/746) Always setup launcher cwd as same as project base
* [bnd#744](https://github.com/bndtools/bnd/pull/744), [bndtools#981](https://github.com/bndtools/bndtools/pull/981) Sanitize URIs for when dropped from external browser
* [bnd#729](https://github.com/bndtools/bnd/pull/729) Permit cardinality:=multiple on Require-Capability
* [bnd#755](https://github.com/bndtools/bnd/issues/755) Felix SCR 1.8 supports DS 1.2 

# Known Issues

* On OS X Yosemite, an [Eclipse bug](https://bugs.eclipse.org/bugs/show_bug.cgi?id=446534) causes visibility issues on some dialogs.
