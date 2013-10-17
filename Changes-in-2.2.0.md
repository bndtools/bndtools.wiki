## Bndtools 2.2.0.REL

Note: 2.2.0.REL was never officially released.

This page describes the changes since 2.1.0.REL.

It describes the changes in Bndtools itself, not those in Bnd (which is used internally in Bndtools).

For the bnd changes, see https://github.com/bndtools/bnd/wiki/Changes-in-2.2.0.

## Notes
* Bndtools now requires at least Eclipse 3.7.2 (Indigo SR2)


## Notes from 2.1.0.REL
* Existing workspaces should update their cnf/buildrepo/biz.aQute.launcher to version 1.0.6 to fix issues with paths containing whitespace.
* We're deprecating running from a *.bnd file, which is why we're no longer showing the 'Run Requirement/Resolve' panel on the Run tab. Users are strongly advised to migrate their run settings into *.bndrun files


## New
* Baselining is now fully supported (Neil Bartlett)
* JPM integration (Neil Bartlett)
* Support for Felix Dependency Manager (Paul Bakker)
* Support for Amdatu (Paul Bakker)
* Updating version information without releasing is now possible (PK Söreide)
* New Blueprint XML file wizard (Tim Ward, Neil Bartlett)
* Bndtools can now generate a Gradle build file (Experimental & disabled for release) (Paul Bakker, Ferry Huberts)


## Fixes
* Fix #619: replace exisiting build entry on 'add to build path' (Neil Bartlett)
* Fix #681: Dragging version of dependency to -buildpath => use Major.minor segments only (Neil Bartlett)
* Fix #682: Wrong plugin class used for HttpBasicAuthURLConnector (Ferry Huberts)
* Fix #686: add -runsystemcapabilities to bndrun files by default (Ferry Huberts)
* Fix #694: Allow override of proposed release version (PK Söreide)
* Fix #673: Use a macro to ensure welcome page has correct Bndtools version (Ferry Huberts)
* Fix #693: workspace build errors right after eclipse startup (Neil Bartlett)
* Fix #695: Release bundle without a valid repository fails silently (PK Söreide)
* Fix #696: Release bundles UI hangs (PK Söreide)
* Fix #697: Why are there two different UIs for releasing a bundle (PK Söreide)
* Fix #703: Make the bundle description a single line editor on the description tab (Ferry Huberts)
* Fix #704: Bnd Editor: Run tab: workspace repository must be first (Neil Bartlett)
* Fix #712: Renaming project throws NPE when framework running (Neil Bartlett)
* Fix #719: new project wizard should skip the 'Java Settings' (Neil Bartlett)
* Fix #722: Saving a bndrun causes stack overflow (Bryan Hunt)
* Fix #740: Add ee.minimum 1.2.1 and osgi.core 4.3.1 to buildrepo template (BJ Hargrave)
* Allow drag from an IndexedRepo with non-workspace files (Neil Bartlett)
* Allow run from project without bnd.bnd (Neil Bartlett)
* Better error reporing and quick-fixes (Neil Bartlett)
* Build/template: enable asserts for junit tests (Ferry Huberts)
* Fix DND from Calculated Imports to Private/Export package (Neil Bartlett)
* Improved resolution-reasons display (Neil Bartlett)
* Various improvements to the repositories view (Neil Bartlett)
* Various improvements to the resolver (Neil Bartlett)
* Various improvements to the templates (Various)
* Various fixes to included bnd plugins (Various)


## Misc
* Bndtools uses the latest version of the Felix resolver (Neil Bartlett)
* Various tweaks to the UI (Various)
