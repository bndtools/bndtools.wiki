# Bndtools 2.4.0

* More accurate resolving of Run Requirements
* Bugfixes enabling integration of [JPM repositories](http://jpm4j.org/).
* Select workspace projects by version in `-buildpath`
* Improved [Gradle plugin](https://github.com/bndtools/bndtools/wiki/Gradle-Plugin). Requires Gradle 2.0 or later.
* [OSGi enRoute](http://blog.osgi.org/2014/02/enroute-time.html) templates.
* Improved build error reporting for Declarative Services components.
* Improved views and diagnostics for Resolution results.
* Improved build speed
* Baselining support for Java 8 default methods
* Exclude mechanism for specific resources while baselining
* Java 8 compatibility for repositories
* Various bug fixes

# Backwards compatibility

* Using relative paths to plugins may break. Use ${plugin-dir} to fix this: https://github.com/bndtools/bndtools/issues/902
* Bundle descriptor file names should not contain the full name of the project

# Known Issues

* On OS X Yosemite, an [Eclipse bug](https://bugs.eclipse.org/bugs/show_bug.cgi?id=446534) causes visibility issues on some dialogs.
