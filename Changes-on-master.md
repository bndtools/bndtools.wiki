## Since 2.2.2.REL

*Note:* This page describes the unreleased development version

Updated to commit: fed0a90

## Notes
* We added JUnit 4 support for regular (non-integration) tests to the project templates. Integration tests are restricted to JUnit 3 until we find the time and inspiration to update our JUnit runner (patches welcome!). If you're creating a new project in an existing workspace (with an existing cnf) then you might want to add the JUnit and Hamcrest-Core jars to your buildrepo, or re-create your cnf.

## New
* Add JUnit 4 support for regular (non-integration) JUnit tests to the templates (Ferry Huberts)

## Fixes
* Fix #766: Release tool: doesn't respect bnd -diffignore instruction (PK Söreide)
* Fix #773: Release UI split pane divider (PK Söreide)
* Fix #769: index.xml.gz is not a gzip file (not compressed) (Ferry Huberts)
* Fix #779: JarEditor fails with URI scheme is not "file" due to custom URI handler from Jazz/RTC (Peter Kirschner)
* Various fixes and improvements to the release tooling (PK Söreide)

## Misc
