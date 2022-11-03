The LOCKSS repository provides a store of `artifact`s, which are the individual files (plus metadata) which the system stores, audits & repairs, and serves/replays.  The [[artifact|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#artifact]] entity returned by verious endpoints contains headers and other metadata, including an `artifactId` which can be used to retrieve the content, and perform other actions on the artifact.

* The REST API is described [[here|https://lockss.readthedocs.io/en/latest/software/apis/laaws-repository-service.html]].  (Note, this API is undergoing significant revision, and this description reflects those revisions.  We expect they will appear in the develop branches in the first week or two of November.)
* Artifacts are identified by a tuple: (`namespace`, `AUID`, `URI`, `version`).  See the [[Glossary]].
  * Except in currently unusual circumstances, the namespace should be omitted from API calls and left to default.
  * `AUID` identifies the AU to which the Artifact belongs.
  * `URI` is the name of the Artifact.  In crawled AUs it's a URL; in non-crawled AUs (Named AUs) it may be any arbitrary, client-supplied string.
  * `version` is an integer which is assigned automatically - each addition of an Artifact with the same (namespace, AUID, URI) creates a new version.
* Endpoints that return lists/collections of objects (Namespaces, AUIDs, Artifacts) may return a page of data containing partial results, along with a continuation token to be used to fetch the next page.  This is to accomodate effectively unbounded numbers of AUs or Artifacts.

REST endpoints

* [[POST /artifacts|https://lockss.readthedocs.io/en/latest/software/apis/laaws-repository-service.html#createArtifact]] adds an artifact.  If successful it returns an [[Artifact|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#artifact]] in the response body.  The request parameters are specified as individual parts of the multipart/form-data body:
  * namespace - optional.
  * auid - required.
  * uri - required.
  * collectionDate - optional, default "now".
  * asHttpResponse - optional, default false.  If true, the `artifact` part is expected to be a complete HTTP response.  (Not implemented yet, behaves as if true.)
  * artifact - the content bytes.  If asHttpResponse is true this should be an entire HttpResponse (including the HTTP response headers), otherwise raw content.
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
  * limit - optional, the maximum number of artifacts returned in a page.  If omitted, defaults to the configured global default, or 1000 if no global default.
  * continuationToken - optional, the continuationToken returned from the previous request.  If supplied, the other optional parameters should be omitted.
* [[GET /artifacts|https://lockss.readthedocs.io/en/latest/software/apis/laaws-repository-service.html#getArtifactsFromAllAus]] looks up artifacts across AUs and returns all those that match all of the supplied criteria.  The interpretation of the parameters is the same as the preceeding endpoint except:
  * version - optional, must be either `ALL` or `LATEST`, defaults to `ALL`.
* [[GET /artifacts/{artifactid}|https://lockss.readthedocs.io/en/latest/software/apis/laaws-repository-service.html#getArtifact]] retrieves an artifact's response headers and content.
  * artifactid - required.
  * includeContent - optional.  If `NEVER`, only the headers are returned
  * asHttpResponse - optional.  If true, the `artifact-content` part will be a complete HTTP response, including response headers.  Default false.

  The response is a multipart/form-data containing these parts:
  * artifact-repo-props - a Json object comprising the identification info of the artifact:
    * X-LockssRepo-Artifact-Id
    * X-LockssRepo-Artifact-Namespace
    * X-LockssRepo-Artifact-AuId
    * X-LockssRepo-Artifact-Uri
    * X-LockssRepo-Artifact-Version
  * artifact-header - artifact metadata
  * artifact-http-status - the HTTP status code from the response (if an HTTP response)
  * artifact-content - the actual content (including HTTP response headers, if asHttpResponse is true)
* [[DELETE /artifacts/{artifactid}|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#deleteArtifact]]
* [[GET /aus/{auid}/size|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getArtifactsSize]]
* [[GET /aus|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getAus]]
* [[POST /aus/{auid}/bulk|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#handleBulkAuOp]]
* [[GET /namespaces||https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getNamespaces]]
* [[GET /repoinfo|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getRepositoryInformation]]
* [[GET /wayback/cdx/owb/|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getCdxOwb]]
* [[`GET /wayback/cdx/pywb/|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getCdxPywb]]
* [[GET /wayback/warcs/{fileName}|https://docs.lockss.org/en/latest/software/apis/laaws-repository-service.html#getWarcArchive]]
