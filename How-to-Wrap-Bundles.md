Many of us need to wrap bundles so that we can use them. The following is a short recipe how to use bndtools to maintain these wrapped bundles.

*     Just create a new project in bndtools for all (or related) jars that you want to convert.
*     Give this project a name that will be the prefix of the bundle symbolic name of the converted jars. E.g. if your company is acme, call the project 'com.acme'
*   Download the jar and sources in a jar directory
* Create a new bundle descriptor with a -classpath entry (File/New/Bundle Descriptor), for example:

`-classpath: jar/htmlcleaner-2.2.jar, jar/htmlcleaner-2.2-src.zip`

`Export-Package: org.htmlcleaner.*;version=1.0`

`Import-Package: org.apache.tools.ant;resolution:=optional,\`

`org.jdom;resolution:=optional,\`

`*`

`Bundle-Version: 2.2.1`

After saving this file, look in the generated directory, voila, there is your bundle! You can reuse the same project for any number of bundles you want to wrap.

You can then release the bundle to one of the repositories. Select the bnd.bnd file and select Release Bundle with the context menu.
