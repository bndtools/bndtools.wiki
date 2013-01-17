
### Remove Bundles in Local Repo
* Close Eclipse
* Open workspace/yourproject/cnf/localrepo in file explorer or command line
* Delete the unwanted file **directories** on disk and also delete the index.xml file
* Restart Eclipse

It usually works on versions of bndtools earlier than V2.0. 
It seems to be consistent in removing bundles in version 2.

### Upgrade to Version 2
This is my (paulf) experience as at Jan 18, 2013

Uninstalling the old version of bndtools seems to upset eclipse. I don't know why!

To install the new version on a clean eclipse:-
Install new software using the link on https://github.com/bndtools/bndtools (bottom of the page)
