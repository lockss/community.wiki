The most recent updates to Java 8 ([OpenJDK 8u362](https://mail.openjdk.org/pipermail/jdk8u-dev/2023-January/016479.html) or [Oracle Java 8u351](https://bugs.java.com/bugdatabase/view_bug.do?bug_id=8274081)) have disabled SHA-1 signatures in signed JARs.  This prevents the LOCKSS daemon from loading plugins that were packaged a long time ago, which makes it appear as though AUs have disappeared. The solution is to rebuild the old plugin JARs using a contemporary Java.  (Simply resigning the existing JARs is not sufficient.)

The LOCKSS Team has taken care of this repackaging in the Global LOCKSS Network (GLN) and in LOCKSS networks we manage.  Self-managed PLNs that have old plugins may need to take some action.

To determine which plugin JARs need to be rebuilt, run this shell loop (for an appropriate set of JAR files, represented here as `/path/to/dir/*.jar`):

```
for j in /path/to/dir/*.jar ; do
  if test -s "${j}" && unzip -p -C "${j}" meta-inf/manifest.mf | grep -iqE 'sha-?1-digest:' ; then
    echo "Fix ${j}"
  fi
done
```

This loop will output the list of JARs that need to be rebuilt from source, using the same mechanism that was used to build the JAR in the first place.  For each affected plugin, increment the `plugin_version` in the source `.xml` file, package the plugin (using a reasonably recent Java version) and replace the JAR in the plugin registry with the newly generated JAR.

### UPDATE
We've just discovered that the recent Java 8 update disabled more than just SHA-1 signatures.  Certain signing keys generated a long time ago, using a weak cypher algorithm and/or short key length, will no longer be accepted.  The loop above will not detect this problem.  We believe plugins with this problem can be detected by running
`jarsigner -verify -verbose -strict plugin.jar` and looking for `is considered a security risk` in the output.  In this case it will be necessary to generate a new signing key, use it to regenerate/sign the plugin, and export the new public key to the PLN's public keystore.