# Bnd/Bndtools 3.1.0

## New Maven Plugins

TODO

## New Bndtools Template System

Bndtools 3.1 makes it much easier to define templates for new project and launch descriptors.

Previously templates could only be defined in an Eclipse plug-in, which meant figuring out how to get that plug-in installed into Eclipse using p2. Now, a template can be defined using any bundle in a repository, *or the workspace itself*. This means that you can define a template project in your workspace and immediately use it to generate additional projects from that template.

To get started building your own templates, create a new Bndtools project using the "Project Template Project". The generated template will be usable immediately, though not particularly useful. Refer to the `readme.txt` file in the new project for full details of how to customising the template.

## Standalone BndRun Files

Bndtools now supports bndrun files that are disconnected from a traditional bnd workspace. This means you can create a bndrun file anywhere, e.g. in a plain Java or Maven project with no `cnf` folder.

The bndrun must declare a `-standalone` instruction that lists repository URLs. These repositories will be used for resolving and running. For example:

    -standalone: \
        https://github.com/bndtools/bundle-hub/raw/master/index.xml.gz,\
        ${user.home}/.m2/repository/repository.xml
 
    -runrequires: \
        osgi.identity;filter:='(osgi.identity=org.apache.felix.gogo.command)',\
        osgi.identity;filter:='(osgi.identity=org.apache.felix.gogo.shell)'

    -runfw: org.apache.felix.framework; version=5

## Referencing Bundles by Content Hash

Bnd now supports referencing bundles (e.g. in -buildpath and -runpath) using their SHA-256 content hash. For example:

    -buildpath: slf4j.api; version=hash; hash=7fe83bfd5999fa4ef9cec...

The repository implementation is able to look up the content using the hash string rather than the BSN. The BSN is still provided, and bnd checks that the resource with the specified hash actually has that identity.

The default hash algorithm is SHA-256. You can specify a different algorithm by prefixing the hash string (however note that OSGi Release 5 Repository indexes always use SHA-256, so this feature is mainly for future use):

    -buildpath: slf4j.api; version=hash; hash=SHA-512:aa2f01e2404972a...

## Other Notable Changes

* Bndtools is now built targeting Eclipse Luna 4.4.2. So it requires Eclipse Luna 4.4.2 or later to run.
* Bndtools supports manually generating an OSGi Repository Index from a directory.
