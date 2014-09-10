Bndtools should integrate with Maven. There are a large number of developers that user the maven-bundle-plugin and they would really benefit from IDE support as provided by bndtools.
Note that a previous attempt done with the bnd-maven-plugin does not give the right type of integration as maven OSGi developers are using the maven-bundle-plugin and migrating away from that plugin is not a feasible solution.

Ideally bndtools would be enhanced a little bit so that it works in the maven-bundle-plugin context as well. This context *is* substantially different from the traditional bndtools context in that maven is used for building, and not bnd, although the maven-bundle-plugin leverages bnd under the hood as well.

Requirements:
* Provide the bndtools editor/IDE experience for Maven developers. This should include
** An editor for the OSGi metadata, where package exports and import, versions and other OSG manifest headers can be edited.
** Error markers on the source files and packages as provided by bndtools. 

* Use maven dependencies instead of bnd (cnf-based) dependencies.
** To ensure fidelity between IDE builds and headless Maven builds.

