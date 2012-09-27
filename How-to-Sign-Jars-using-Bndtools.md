Peter Kriens responded to my (paulf) question on the above topic in the bndtools google group. 

I have copied Peter's response for the benefit of anyone looking for this info before I have "figured" it out.

I intend to rewrite this page with my findings, unless someone else beats me to it.

>> Peter's Response

Yes, but it lacks documentation ... so I can tell you how it works, you can figure it out, and then describe it in a Wiki page?

You first need to declare a aQute.bnd.signer.JartoolSigner plugin. This takes the following parameters:

"keystore"
"storetype"
"storepass"
"keypass"
"path"
"sigFile"
"digestalg"

Plugins are added in the 
If you read the documentation of the Jartool (which is used under the covers) these should all make sense. Look at the source code of the JartoolSigner, it simply executes the jartool command.

In you bnd file you want signed, add:

	-sign: alias 

The alias is the name of your private key in the given keystore.

Passwords are best not stored in bnd files, use environment variables (${env;MYPASSWORD} or use the bnd global settings (${global;secret}, can be set with "bnd settings a=c", these are stored in ~/.bnd/settings.json).

Look at JartoolSigner and JartoolSignerTest for more info.

Though it is unfortunately not documented, it has been in operation for many years in the OSGi build. If you get it to work, please document it on the bndtools github wiki.

Kind regards,

	Peter Kriens