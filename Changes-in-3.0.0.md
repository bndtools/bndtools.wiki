# Bndtools 3.0.0

## New Eclipse Incremental Builder and Classpath Container implementations
* Access violations (e.g. using private, or more accurate not exported, packages) are now warnings
* We now faithfully use the built JAR file instead of the `bin` folder with `version=latest`. `version=project` uses the `bin` folder directly. Using the built JAR means that any extra packaged code will be visible in downstream projects.
* F3 et al work despite having a binary reference
* Project dependencies are now faithfully recorded in the project’s dynamic dependencies, this results in building the projects in proper bnd order.
* You can add a `packages` attribute on a bundle in the `-buildpath` with a (comma separated) wildcarded expression for packages that are not exported but should not generate access warnings.
* Non-bundle jars are fully visible, they generate no warnings
* `cnf` will refresh if any of the `build.bnd`, `ext/*.bnd`, or included files have changed
* Project is now rebuilt when:
 - `cnf` was refreshed
 - Any resource in the project that is not in `generated`, `src`, `test`, `bin_test` has changed
 - Any upstream dependency has changed its `generated/buildfiles` file
* Error markers in `test` are not blocking the build. In `src` they are blocking by default but this can be changed in the preferences.
* The option to include Eclipse build path dependencies is removed
* Builder implementation code is now split in separate classes for handling markers & errors, deltas, cnf, and general build making it a lot more easy to maintain.
* Workspace is refreshed if you actually build classes in the `cnf` project (yes you can …) so that any bnd plugins that are built in the `cnf` project are refreshed. 

## Other Notable Changes

* The run resolution wizard now provides possible candidates for optional dependencies. You can select one or more of these to augment your run requirements and then re-resolve. Selected options can be removed again afterwards if you don't like the new result.
* Bnd and Bndtools are now built targeting Java 7. So they require Java 7 or later to run.
* Bndtools is now built targeting Eclipse Kepler 4.3.2. So it requires Eclipse Kepler 4.3.2 or later to run.

## Backwards compatibility

* Bnd plugins now get a TypeRef for .class arguments in annotations. This might break annotation processing related plugins.
* `-nobundles` now consistently takes a expression. Being unset and the values empty string, `false`, `not`, `off` are evaluated as `false`; otherwise the expression is evaluated as `true`. You can start with `!` to invert the following expression.
* Bnd now uses the OSGi specified `osgi.extender` name of `osgi.component` for Declarative Services. Previously, bnd used the placeholder name `osgi.ds`. So if you encounter resolution exceptions for `osgi.extender=osgi.component`, you will need to regenerate your repository indexes since they likely include capabilities for the temporary `osgi.ds` name rather than the specified `osgi.component` name.

## Known Issues

* On OS X Yosemite, an [Eclipse bug](https://bugs.eclipse.org/bugs/show_bug.cgi?id=446534) causes visibility issues on some dialogs. Eclipse 4.4.2 or later fixes this.