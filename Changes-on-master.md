## Since 2.3.0.REL

*Note:* This page describes the unreleased development version

Updated to commit: ee8d266

## Notes
* The Ant headless build solution is deprecated and will be removed in a future release.
* We added JUnit 4 support for regular (non-integration) tests to the project templates. Integration tests are restricted to JUnit 3 until we find the time and inspiration to update our JUnit runner (patches welcome!). If you're creating a new project in an existing workspace (with an existing cnf) then you might want to add the JUnit and Hamcrest-Core jars to your buildrepo, or re-create your cnf.

## New
* bnd can now handle plain jars (non-bundles) in a FileRepo (Ferry Huberts)
* Bndtools menu -> Refresh Repos now refreshes repo caches (Carter Smithhart)
* Allow non-bundles to be put into a FileRepo (Ferry Huberts)

## Fixes
* Fix #428: 'add project nature' doesn't setup headless build files (Ferry Huberts)

## Misc
* Cleanups in the cnf templates (Ferry Huberts)
* template: add baseline and diffignore examples in build.bnd (Ferry Huberts)
* The junit jar in the cnf template was moved from buildrepo/org.junit to buildrepo/JUnit
* The hamcrest-core jar in the cnf template was moved from buildrepo/org.hamcrest to buildrepo/hamcrest-core
