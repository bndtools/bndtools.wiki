# Bnd/Bndtools 3.0.0

## New Eclipse Incremental Builder and Classpath Container implementations

* Access violations (e.g. using private, or more accurate not exported, packages) are now warnings
* We now faithfully use the built JAR file instead of the `bin` folder with `version=latest`. `version=project` uses the `bin` folder directly. Using the built JAR means that any extra packaged code will be visible in downstream projects.
* F3 _et al_ work despite having a binary reference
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
* Dependencies in `-buildpath` and/or `-runbundles` can be restricted to specific repositories. For example: `-buildpath: osgi.cmpn; version=5.0;  repo="Build*,Release"` (will match repositories named exactly "Release", or matching the pattern "Build*").
* Wildcards are permitted in `-buildpath`, for example: `-buildpath: *; repos=Build`. This will add **every** JAR in the Build repo to the build path! The intended purpose of this feature is to enable type-level searching over repository contents in Eclipse. We recommend not using wildcards outside of the `cnf` project.

## bnd-maven-plugin Changes

* The bnd-maven-plugin can now be added to the build configuration of the parent project POM, and will be inherited by the child projects. Therefore it is possible to configure the plugin just one time on the parent.
* Also, the plugin now inherits bnd properties and instructions from a `bnd.bnd` file that can be placed in the parent project. Settings in the `bnd.bnd` file of each module can supplement and override the settings in the parent `bnd.bnd`.
* The `bnd.bnd` file in each project is optional. If omitted, then only settings inherited from the parent (and bnd's built-in defaults) are applied.
* POM properties can be used in the `bnd.bnd` file. For example:
```
    Bundle-SymbolicName: ${project.groupId}.${project.artifactId}
```

## bnd Gradle Plugin Changes

* Includes the `biz.aQute.repository` code, so this jar is not needed on the `-pluginpath` to access the repository plugins.
* Can be used outside of a normal Bnd Workspace build environment. See [Gradle Plugin for non-Workspace builds](https://github.com/bndtools/bnd/wiki/Gradle-Plugin-for-non-Workspace-builds) for details.
* In the `build.gradle` file, `test.ignoreFailures = true` can be used to ignore test failures in the `test` task and `check.ignoreFailures = true` can be used to ignore test failures in the `check` task.

## Other Notable Changes

* The run resolution wizard now provides possible candidates for optional dependencies. You can select one or more of these to augment your run requirements and then re-resolve. Selected options can be removed again afterwards if you don't like the new result.
* The Repositories view has a new Advanced Search button, which will allow repositories to be searched for exported packages, or OSGi Services, or any other capability namespace. Note that only repositories implementing the OSGi Repository Service (OSGi Compendium, chapter 132) will return results:
[[images/Screen Shot 2015-08-22 at 11.54.55.png]]
* The Imports/Exports view has been renamed to the Resolution view, and displays all of the capabilities and requirements of the selected bundle, not just packages.
* The Repositories view has a Download button which will eagerly download and cache bundles from a remote repository. It can be used for individual bundles or an entire repository. The progress of the job can be tracked in the standard Eclipse Progress view. The job supports cancellation but not during the download of an individual resource, i.e. it will stop after finishing the current download.
* Bnd and Bndtools are now built targeting Java 7. So they require Java 7 or later to run.
* Bndtools is now built targeting Eclipse Kepler 4.3.2. So it requires Eclipse Kepler 4.3.2 or later to run.
* Multiple source folders can now be specified on the `src` property.

## Backwards compatibility

* Bnd plugins now get a TypeRef for .class arguments in annotations. This might break annotation processing related plugins.
* `-nobundles` now consistently takes a expression. Being unset and the values empty string, `false`, `not`, `off` are evaluated as `false`; otherwise the expression is evaluated as `true`. You can start with `!` to invert the following expression.
* Bnd now uses the OSGi specified `osgi.extender` name of `osgi.component` for Declarative Services. Previously, bnd used the placeholder name `osgi.ds`. So if you encounter resolution exceptions for `osgi.extender=osgi.component`, you will need to regenerate your repository indexes since they likely include capabilities for the temporary `osgi.ds` name rather than the specified `osgi.component` name.
* The Bnd annotations will be deprecated in a future release of Bnd. Please make plans to migrate to the OSGi Release 6 specified annotations which now offer more features than the bnd annotations.
* The `-dsannotations` instruction was changed to default to `*`. So this means Bnd will process OSGi DS annotations by default. To disable OSGi DS annotation processing, set to an empty value:
```
    -dsannotations:
```
* If you compile DS components using the R6/DS 1.3 component annotations you must use Bnd 3 to generate component xml descriptors. Use of earlier Bnd versions will result in faulty configuration-pid values.

## Known Issues

* On OS X Yosemite, an [Eclipse bug](https://bugs.eclipse.org/bugs/show_bug.cgi?id=446534) causes visibility issues on some dialogs. Eclipse 4.4.2 or later fixes this.
