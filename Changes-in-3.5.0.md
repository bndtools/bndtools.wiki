# Bndtools 3.5.0

* For Bnd 3.5.0 changes, see <https://github.com/bndtools/bnd/wiki/Changes-in-3.5.0>.

## Enhancements

* Support for bnd-indexer-maven-plugin in the m2e build is added, including an automatic trigger when any of the indexed workspace project artifacts change.
* The standalone bndrun editor is changed to automatically reload the bnd model when the bnd-indexer-maven-plugin index changes.
* Support for m2e is enhanced to add useful decorations to exported packages and files which declare OSGi components.

## Performance

Changes were made to improve performance with Eclipse workspaces having many hundreds of Bndtools project.

* When importing projects, a single job is used to initialize the Bnd Classpath Containers of all the imported projects rather than creating a job per project to initialize the project's Bnd Classpath Container.
* When initializing or updating a Bnd Classpath Container, any resource refreshing needed is done in the same thread rather than creating a job to perform the refresh operation.
* Since the Bnd library code is not yet fully thread safe, Bndtools has a lock to control calling the Bnd library code. When many threads contend for this lock, the logic will keep retrying as long as other threads are making progress obtaining and releasing the lock.

## Backwards compatibility

* The **Bndtools Bundle Hub** workspace template has been deprecated and will be removed in a future release of Bndtools. The [bndtools/bundle-hub](https://github.com/bndtools/bundle-hub) repository itself will remain available.

## Known Issues

* None at this time.
