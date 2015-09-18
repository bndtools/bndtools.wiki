# Bnd/Bndtools 3.1.0

## Standalone BndRun Files

Bndtools now supports bndrun files that are disconnected from a traditional bnd workspace. This means you can create a bndrun file anywhere, e.g. in a plain Java or Maven project with no `cnf` folder. The bndrun must declare a `-standalone` instruction that lists repository URLs. These repositories will be used for resolving and running. For example:


    -standalone: \
        https://github.com/bndtools/bundle-hub/raw/master/index.xml.gz,\
        ${user.home}/.m2/repository/repository.xml
    -runrequires: \
        osgi.identity;filter:='(osgi.identity=org.apache.felix.gogo.command)',\
        osgi.identity;filter:='(osgi.identity=org.apache.felix.gogo.shell)'
    -runfw: org.apache.felix.framework; version=5

## Manual Directory Indexing

You can now manually generate an OSGi Repository Index from a directory:

[[images/indexer-wizard.png]]

## Other Notable Changes

* Bndtools is now built targeting Eclipse Luna 4.4.2. So it requires Eclipse Luna 4.4.2 or later to run.
