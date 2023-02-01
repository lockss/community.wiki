The most recent updates to Java 8 have disabled SHA-1 signatures in signed jars.  This prevents the LOCKSS daemon from loading old plugins, which makes it appear as though AUs have disappeared.  The solution is to rebuild the old plugin jars.

To determine which plugin jars need to be rebuilt, run this one-liner on all the jars in your plugin registry.

`unzip -p -C <plugin.jar> meta-inf/manifest.mf | grep -iqE 'sha-?1-Digest:' && echo "Fix this one"`

Any jar for which the output is "Fix this one" needs to be rebuilt from source, using the same mechanism that was used to build the jar in the first place.  No changes to the plugin source are needed, as long as the packaging mechanism is run in a modern java.
