## Bndtools 2.2.1.REL

This page describes the changes since 2.2.0.REL.

It describes the changes in Bndtools itself, not those in Bnd (which is used internally in Bndtools).

Updated to commit bc4b27e.

## Notes


## Notes from 2.2.0.REL
* Bndtools now requires at least Eclipse 3.7.2 (Indigo SR2)
* Existing workspaces should update their cnf/buildrepo/biz.aQute.launcher to version 1.0.6 to fix issues with paths containing whitespace.
* We're deprecating running from a *.bnd file, which is why we're no longer showing the 'Run Requirement/Resolve' panel on the Run tab. Users are strongly advised to migrate their run settings into *.bndrun files


## New


## Fixes
* Fix concurrency issues in bnd workspace initialisation (PK Söreide)
* Fix performance issues with source bundle lookup (PK Söreide)
* Make sure bnd workspace is ready before initializing WorkspaceR5Repository (PK Söreide)
* Fix #757 - Add / Remove Bndtools project nature not working in 2.2.0.REL

## Misc
