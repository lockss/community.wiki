The LOCKSS migration tool provides a way to copy content and
configuration from LOCKSS 1.x to LOCKSS 2.x.  It requires that both V1 and
V2 be running simultaneously, either on the same or on different
machines.  The migrator is a new V1 component which talks to the V2 REST
services to store content, configuration, and state information (such
as agreement histories).  It is operated from the V1 Web UI.

For this preview (copying from 1.76 to 2.0-alpha6), the set of AUs to copy is determined by selecting
either all AUs or just those belonging to a single plugin.  Migrating
content takes significant time, and is highly dependent on content
characteristics and environment (file size distribution, network
vs. local storage, etc.).  We recommend you start by selecting a single
plugin at a time to get an idea how slow it will be.  

In some cases (e.g. GLN nodes) we expect it will take months to
migrate all the content.  The final migration tool will facilitate
running both V1 and V2 in tandem so that content collection, polling,
and access are not interrupted while migration proceeds.  If
performing a same-host migration, content will be incrementally
deleted from V1 as it is moved, if necessary to reclaim disk space.
(The migration preview does not delete any content, nor transfer the
"live" copy of any content to V2.)

The migrator can perform 3 functions: copy, verify URL and version
counts, and/or verify the copied content.  Performing a full content
compare takes almost twice as long so may not be practical for the
final, complete migration, but we encourage you to opt for that for at
least some of your experiments in order to help find any problems and
build confidence.

## Instructions

1. Start a LOCKSS V2 cluster, either by [[installing the production version of the system|https://docs.lockss.org/projects/manual/en/2.0-alpha6/installing/index.html]],
or by running the [[development sandbox|LOCKSS 2.0 Sandbox - runcluster]].

2. Disable crawling in V2.  This isn't required, but will avoid one
   class of spurious compare errors.

   *   In the V2 UI click Expert Config, enter
       `org.lockss.crawler.enabled=false`
       in the text box and click Update.

3. In the V1 UI, select "Migrate V1 Content".

    *   Select a plugin (the number in parentheses is the number of AUs)

    *   Enter the name of the host where V2 is running, or "localhost" if
        it's running on the same host as V1.

    *   Enter the admin username and password you configured for V2.

    *   Select one of the copy/verify options and possibly "Full content
        compare".

    *   Click Start.

4. You can see the content appearing in the V2 UI in Daemon Status /
   Repositories and Namespaces.  If V2 is configured to load the same
   plugins as V1, the AUs will be created as they're copied.

A migration report will be written on the V1 host to
`/var/log/lockss/v2migration.txt`, and an error report to
`/var/log/lockss/v2migration.err`.  If you encounter errors we ask
that you forward them to us.  We expect some errors at this point -
persistent network errors (timeouts, etc.) are not retried forever
(rerunning the tool will fix these but currently takes prohibitively
long), there are some differences in Unicode character encoding
between V1 and V2 repositories, and there are some situations where
the V1 repository cannot distinguish between two URLs which differ
only in character encoding or the presence of a final slash.  And of
course, if an AU is crawled on either V1 or V2 while it's being
copied, compare errors are likely.  (The final migration tool will
ensure this doesn't happen.)
