

 * The ```runrequires``` syntax has changed.
   Before:
   ```
   -runrequires: bundle;filter:='(symbolicname=org.apache.felix.scr)'
   ```

   Now:
   ```
   -runrequires: osgi.identity;filter:='(osgi.identity=org.apache.felix.scr)'
   ```
   (see https://github.com/bndtools/bndtools/issues/512)