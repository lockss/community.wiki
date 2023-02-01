The most recent updates to Java 8 (OpenJDK 8u362 or Oracle Java 8u351) have disabled SHA-1 signatures in signed JARs.  This prevents the LOCKSS daemon from loading old plugins, which makes it appear as though AUs have disappeared. The solution is to rebuild the old plugin JARs.

The LOCKSS Team is taking care of this repackaging in the Global LOCKSS Network (GLN) and in LOCKSS networks we manage.

To determine which plugin JARs need to be rebuilt, run this one-liner on all the JARs in your plugin registry:

`unzip -p -C <plugin.jar> meta-inf/manifest.mf | grep -iqE 'sha-?1-digest:' && echo "Fix this one"`

Any JAR for which the output is `Fix this one` needs to be rebuilt from source, using the same mechanism that was used to build the JAR in the first place.  No changes to the plugin source are needed, as long as the packaging mechanism is run in a modern Java.
