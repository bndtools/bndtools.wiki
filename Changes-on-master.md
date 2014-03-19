## Since 2.2.2.REL

*Note:* This page describes the unreleased development version

Updated to commit: f8dbd0c

## Notes
* We added JUnit 4 support for regular (non-integration) tests to the project templates. Integration tests are restricted to JUnit 3 until we find the time and inspiration to update our JUnit runner (patches welcome!). If you're creating a new project in an existing workspace (with an existing cnf) then you might want to add the JUnit and Hamcrest-Core jars to your buildrepo, or re-create your cnf.

## New
* Add JUnit 4 support for regular (non-integration) JUnit tests to the templates (Ferry Huberts)
* Set the bundle version to '0.0.0.${tstamp}' for all new projects (Ferry Huberts)
* Fix #765: release tool: ui need to indicate when no version adjustment is needed (PK Soreide)
* Fix #723: release tool: add 'Select All' and 'Unselect All' buttons (PK Soreide)
* Fix #789: templates: add javadoc target to ant build files (Ferry Huberts)

## Fixes
* Fix #766: Release tool: doesn't respect bnd -diffignore instruction (PK Söreide)
* Fix #773: Release UI split pane divider (PK Söreide)
* Fix #769: index.xml.gz is not a gzip file (not compressed) (Ferry Huberts)
* Fix #779: JarEditor fails with URI scheme is not "file" due to custom URI handler from Jazz/RTC (Peter Kirschner)
* Fixes and minor enhancements to the release functionality (PK Soreide)
* Fix #664: release: always uses the 'Release' repo (PK Soreide)
* Fix #667: release: NPE if trying to release build.bnd (PK Soreide)
* Fix #731: Creating a new project sometimes causes an Invalid thread access (Marcel Offermans)
* Fix #749: Include files not properly refreshing includees (PK Soreide)
* Fix #816: Ant build does not work, tasks missing (Marcel Offermans)
* Fix #800: Generate Maven layout settings from new Bnd project wizard (Ferry Huberts)
* Remove exact duplicates from RunBundles after resolution wizard finishes (Carter Smithhart)
* Improved JUnit test case selections (Peter Kriens)
* Various minor fixes to the Ant templates (Ferry Huberts)
* Various fixes for findbugs warnings (Ferry Huberts)
* Various fixes and improvements to the release tooling (PK Söreide)

## Misc
