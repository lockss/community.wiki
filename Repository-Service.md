### Artifacts

The LOCKSS repository provides a store of `artifact`s, which are the individual files (plus metadata) which the system stores, audits & repairs, and serves/replays.  An artifact may be either a complete HTTP response, including the HTTP response headers, or a plain file.  The former is used to preserve web sites, usually collected bythe LOCKSS crawler (or other pluggable crawlers), and may be used to replay the site.  Plain files are typically directly stored and retrieved by external clients as part of a PLN infrastructure.  The audit/repair mechanism works the same for both.

The repository comprises an artifact index, which stores identifying information and provides efficient lookup and searching, and a datastore, which is a collection of large WARC files each containing multiple artifact data.  HTTP response artifacts are stored as WARC response records; plain file artifacts are stored as WARC reource records.

The [[artifact|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#artifact]] entity returned by verious endpoints contains headers and some metadata, including an `artifactId` which can be used to retrieve the content, and perform other operations on the artifact.

Artifacts are identified by a tuple: (`namespace`, `AUID`, `URI`, `version`).  See the [[Glossary]].
* `namespace` can (and should) be omitted in most circumstances.  It defaults to "lockss".
* `AUID` identifies the AU to which the Artifact belongs.
* `URI` is the name of the Artifact.  In crawled AUs it's a URL; in non-crawled AUs (Named AUs) it may be any arbitrary, client-supplied string.
* `version` is an integer which is assigned automatically - each addition of an Artifact with the same (namespace, AUID, URI) creates a new version.

### Storing/retrieving artifacts

Artifact data are transmitted to and from the repository in a multipart request or response body.  There are parts for identifiers, metadata, headers, and one arbitrarily large part for the actual data.  The repository client we provide accomodated arbitrarily large data by streaming it directly between disk (or in the case of crawlers, publishers' sites) and the multipart message being sent or received.  Other Java (and Python?) libraries exist to do that same thing.

"Store" is accomplished with the `POST /artifacts` endpoint below, follwed by a PUT to commit the artifact.  "Fetch" is a two step operation - first a lookup/search using the second or third endpoint below to find the desired artifact or artifacts in the index, then a GET using the artifactId in the found artifact(s) to retrieve the actual data.  The same endpoint is used to find a single artifact (by fully-specifying the artifact with AUID, URI, and version), and to search for multiple artifacts (by being less specific).  The former will return 0 or 1 artifact, the latter 0 or N artifacts.

### REST endpoints

The repository REST API is described [[here|https://lockss.readthedocs.io/en/latest/software/apis/laaws-repository-service.html]].  (Note, this API is undergoing significant revision, and this description reflects those revisions.  We expect they will appear in the develop branches by the middle of November.)

Endpoints that return lists/collections of objects (Namespaces, AUIDs, Artifacts) may return a page of data containing partial results, see [[REST---APIs]].

* [[POST /artifacts|https://lockss.readthedocs.io/en/latest/software/apis/laaws-repository-service.html#createArtifact]] adds an artifact.  If successful it returns an [[Artifact|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#artifact]] in the response body.  The request parameters are specified as individual parts of the multipart/form-data body:
  * namespace - optional.
  * auid - required.
  * uri - required.
  * collectionDate - optional.  An integer, default "now".
  * status - optional.  If this artifact represents an HTTP response this should be the HTTP status line, else it should be omitted.
  * headers - optional, the HTTP response headers if an HTTP response artifact; omitted for a plain-content artifact.
  * payload - the content bytes.
* [[PUT /artifacts/{artifactid|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#updateArtifact]] is used to `commit` added artifacts.  Artifacts must be committed in order to become permanent:
  * artifectid - the ID from the artifact returned by the add request.
  * committed = true to commit the artifact.
* [[GET /aus/{auid}/artifacts|https://lockss.readthedocs.io/en/latest/software/apis/laaws-repository-service.html#getArtifacts]] looks up artifacts in a single AU and returns all those that match all of the supplied criteria.  The normal way to look up a single artifact is to supply URI + version = LATEST (which, along with the required AUID and default namespace, uniquely identify an artifact); this will return an array containing zero (if not found) or one artifacts.
  * namespace - optional.
  * auid - required.
  * uri - optional, if included restricts the results to those artifacts in the AU with the specified uri.
  * uriPrefix - optional, if included restricts the results to those artifacts in the AU whose uri begins with the specified string.
  * version - optional, may be an integer or the string "LATEST".  If included restricts the results to those artifacts with the specified version, or the latest version.
  * includeUncommitted - optional, default false.  If true the result will include any matching uncommitted artifacts.
  * limit - optional, the maximum number of artifacts returned in a page.  If omitted, defaults to the configured global default (which defaults to 1000).
  * continuationToken - optional, the continuationToken returned from the previous request.  If supplied, the other optional parameters should be omitted.
* [[GET /artifacts|https://lockss.readthedocs.io/en/latest/software/apis/laaws-repository-service.html#getArtifactsFromAllAus]] looks up artifacts across AUs and returns all those that match all of the supplied criteria.  The interpretation of the parameters is the same as the preceeding endpoint except:
  * version - optional, must be either `ALL` or `LATEST`, defaults to `ALL`.
* [[GET /artifacts/{artifactid}|https://lockss.readthedocs.io/en/latest/software/apis/laaws-repository-service.html#getArtifact]] retrieves an artifact's response headers and payloat.
  * artifactid - required.
  * includeContent - optional, determines whether the payload part should be included in the response.  (Transmitting a large payload may be time consuming, and sometimes only the HTTP response headers are needed).  An enum:
    * ALWAYS (default) - include payload.
    * NEVER - do not include payload.
    * IF_SMALL - include the payload if it's below a threshold size.  (Mitigates the cost of a second request in cases where including the payload is cheap.  Useful when it's not known whether the payload will be needed until the headers are examined.)

  The response is a multipart/form-data containing these parts:
  * artifact-repo-props - a Json object containing the identification info of the artifact:
    * X-LockssRepo-Artifact-Id
    * X-LockssRepo-Artifact-Namespace
    * X-LockssRepo-Artifact-AuId
    * X-LockssRepo-Artifact-Uri
    * X-LockssRepo-Artifact-Version
  * artifact-http-status - the HTTP status line from the response, if an HTTP response, else omitted.
  * artifact-header - HTTP response headers.
  * payload - the actual data.
* [[DELETE /artifacts/{artifactid}|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#deleteArtifact]] - deletes the artifact with the matching artifactid.
* [[GET /aus/{auid}/size|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getArtifactsSize]] - return an [[AuSize|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#auSize]] object with the total payload size of all artifacts in the AU, all latest-version artifacts in the AU, and the disk space consumed by the AU.
* [[GET /aus|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getAus]] - return a (paged) list of all the AUIDs
* [[POST /aus/{auid}/bulk|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#handleBulkAuOp]] - start/end "bulk mode", which allows a batch of artifacts to be added at much greater speed by updating the index only once at the end of the batch.
* [[GET /namespaces||https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getNamespaces]] - return a (paged) list of all the namespaces.
* [[GET /repoinfo|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getRepositoryInformation]] - return a [[RepositoryInfo|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#repositoryInfo]] containing characteristics and capacity of storage spaces, etc.
* [[GET /wayback/cdx/owb/|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getCdxOwb]] - lookup an artifact and return a CDX record suitable for use by replay engines.
OpenWayback or PyWb
* [[`GET /wayback/cdx/pywb/|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getCdxPywb]] - lookup an artifact and return a CDX record suitable for use by replay engines.
* [[GET /wayback/warcs/{fileName}|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getWarcArchive]] - given a CDX record, return a WARC with the specified content.

To Do;

* Describe atomicity, commit, bulk
