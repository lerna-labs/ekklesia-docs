# docs

## 1.4.2

### Patch Changes

- ed74dd8: Raise the `mongodb` development dependency to 7.9.1 and its declared
  range to `^7.9.0`, which clears GHSA-qmhq-mh7j-xr7c, GHSA-77w5-j825-v4qm and
  GHSA-c5cf-gf4q-92vj. Update every `semver` copy in the lockfile to a version
  outside GHSA-rfgr-cjwv-66j6, with a scoped override for the exact `semver` pin
  in `postman-collection`. All of these are development-scope dependencies, so
  no published artifact or site content changes.

## 1.4.1

### Patch Changes

- 7c22c0f: Correct the F-008 entry of the security audit page. CIP-179 is still
  Proposed, not final: version 4 was merged on 23 June 2026 and a breaking
  version 5 on 21 July 2026. Both versions specify integer tags for question
  types. The page no longer says the migration is scheduled under
  `ekklesia/2.0`; it states that the migration has not shipped and is tracked in
  lerna-labs/ekklesia-hydra#105.
- 5cd3bbf: Fix the API spec pages (/api/voting/spec/, /api/voting/spec-v0/,
  /api/proposals/spec/) rendering empty. The Redoc bundle is now pinned to the
  versioned 2.5.4 UMD build on jsdelivr with a sha384 SRI hash, matching the
  mermaid loader convention: cdn.redoc.ly "latest" now serves a Redoc 3.x ES
  module that fails as a classic script and exposes no window.Redoc global.
  Closes #194.
- 7d82691: Correct the client timeout the Backend to Hydra Calls page gives for
  `/settle/close`. The backend now waits 30 minutes by default, not 16, and the
  `HYDRA_SETTLE_CLOSE_TIMEOUT_MS` environment variable overrides it.
- 071637e: Update the `cross-spawn` build-tooling dependency to 7.1.2 in the
  lockfile, which clears GHSA-ghv9-86vm-4v8m.

## 1.4.0

### Minor Changes

- d6f66b8: Add a Compatibility page listing the backend, proposal module,
  frontend and Hydra middleware versions, with commits, that the integration
  tests have run together. The same sets are published as compatibility.json
  with a JSON Schema at compatibility.schema.json, and pull request validation
  fails when the page, the data and the built site disagree.

## 1.3.0

### Minor Changes

- f1c94ce: Add a System Flowcharts page with diagrams of how the Ekklesia
  services call each other, the ballot lifecycle including the backend startup
  scripts and where snapshot and live chain data are used, the path of a vote
  through the Hydra head, and tally and settlement. Pages can opt in to Mermaid
  diagrams through front matter.

### Patch Changes

- 934a248: Add a Backend to Hydra Calls page under Hydra & Architecture. For
  ballot startup, voter login, vote submission, and results rollup it lists what
  the backend sends to the Hydra middleware (endpoint, payload fields,
  authentication), what the middleware does in the head, and what it returns.
- b6bcae8: Pin browserslist to 4.28.7 or later via an npm override. It is a
  transitive dependency of Jest through Babel's compilation-target resolution,
  and floats on a caret range that the lockfile had not yet picked up. This
  closes GHSA-73wf-gq98-2v4g in the build tooling.
- 56cd12a: Pin fast-uri to 3.1.6 or later via an npm override. It is a
  transitive dependency of ajv, which openapi-to-postmanv2 uses to validate
  schemas while generating the downloadable Postman collections. This closes
  GHSA-4c8g-83qw-93j6, GHSA-v2hh-gcrm-f6hx, GHSA-7p8r-x3mc-p8w7,
  GHSA-q3j6-qgpj-74h6, GHSA-v39h-62p7-jpjc, GHSA-f65p-4m7j-42xc, and
  GHSA-jqff-g426-hqxp in the build tooling.
- 75d656e: Pin js-yaml to 4.3.1 or later on the 4.x branch and 3.15.1 or later
  on the 3.x branch, and lodash to 4.18.1 or later, via npm overrides. This
  closes GHSA-5p4m-2wfm-xmqj, GHSA-52cp-r559-cp3m, and GHSA-r5fr-rjxr-66jc in
  the build tooling used to lint the OpenAPI specs and generate the downloadable
  Postman collections.
- 6e6e887: Pin uuid to 11.1.1 or later, brace-expansion to 2.1.4 or later on the
  2.x branch and 1.1.18 or later on the 1.x branch, and yaml to 1.10.3 or later,
  via npm overrides. uuid and yaml are transitive dependencies of
  openapi-to-postmanv2, used to validate the OpenAPI specs and generate the
  downloadable Postman collections; brace-expansion reaches the tree twice
  through Jest, once via glob on the 2.x branch and once via test-exclude on the
  1.x branch, and each branch needed its own override to stay unmerged. This
  closes GHSA-w5hq-g745-h8pq, GHSA-rgw5-rvv9-x895, GHSA-mh99-v99m-4gvg, and
  GHSA-48c2-rrv3-qjmp in the build tooling. All four packages are
  development-scope dependencies used only while linting specs and generating
  downloads, so no published artifact or site content changes.
- ee5f0d1: Raise the fast-uri override to 3.1.9 or later, which closes
  GHSA-w74x-v6f9-j3xg, GHSA-wjr9-j795-jxcr, GHSA-xhq7-xmqj-769h and
  GHSA-333x-w4r6-6crp. fast-uri is a development-scope transitive dependency of
  openapi-to-postmanv2 (through ajv), so no published artifact or site content
  changes.
- f5ef584: Raise the fast-uri override to 3.1.8 or later, which closes
  GHSA-hrr3-gc8f-f4qj, and raise the brace-expansion overrides to 2.1.7 or later
  on the 2.x branch and 1.1.21 or later on the 1.x branch. fast-uri is a
  transitive dependency of openapi-to-postmanv2 (through ajv), used to generate
  the downloadable Postman collections; both brace-expansion copies arrive only
  through Jest. All three are development-scope dependencies, so no published
  artifact or site content changes.
- 61854b7: Raise the `js-yaml` override floors to `^4.3.2` and `^3.15.2` so a
  fresh install cannot resolve a version covered by GHSA-2883-xcg3-v3hh.

## 1.2.0

### Minor Changes

- 7c260cc: Publish the findings of the independent security audit and the
  remediation applied to each one. The new page under Auditability records the
  structure of the engagement, the sixteen findings by severity, and the
  disposition of each, including the four where the fix diverges from the
  recommendation or the finding was contested with evidence. It also publishes
  the two Critical defects found by our own cryptographic replay of a settled
  mainnet ballot, which fell outside the external auditor's scope, and the four
  items that remain open, each with the reason it is open. The protocol
  versioning decision is explained where it belongs, alongside the findings that
  required it, since that is what allows the ballots settled under the previous
  version to keep verifying unchanged. Linked from the Auditability section of
  the navigation and from the auditability overview, next to the voter and
  technical auditor guides.

### Patch Changes

- 5b7dcff: Document the specVersion 2.0 canonical JSON rule and correct the
  pages that drifted from it. The technical audit guide now states which
  serialization each hashing phase uses, since canonical (sorted-key) JSON
  applies to the per-voter evidence envelopes but not to the question
  contentHash behind the on-chain ballot merkle root. It also records the two
  envelope guarantees that let an auditor implement the canonical form without a
  full RFC 8785 library: numeric values are always integers within IEEE-754
  double range, and object keys are always ASCII protocol field names. String
  values may be any UTF-8, and candidate labels never appear in an envelope. The
  authority guide no longer describes the pinned ballot JSON as canonicalized,
  which collided with the narrower meaning 2.0 gave that word, and the wallet
  integration guide notes that the signing payload is already in lexicographic
  order so both encodings agree.

## 1.1.0

### Minor Changes

- 4a3da83: Show the documentation version and build date in the site footer, and
  cut releases through an accumulating release pull request.
- 50856e1: Add the central issue templates, contributor and security policies,
  dependency automation, and changelog versioning for the documentation site.
- 822d1b2: Publish the site when a release is cut rather than on every merge, so
  what is live always matches a released version.

### Patch Changes

- 5fbe619: Route Hydra SDK issues to that project's own tracker rather than the
  central one.
- aef72a0: Teach the ballot auditor that specVersion 2.0 hashes vote evidence
  envelopes as canonical JSON. Step 6 now picks the envelope encoding from the
  ballot's declared specVersion instead of always serializing in insertion
  order, so 2.0 ballots verify while previously settled ballots keep verifying
  under the older encoding. When no version matches, the failure now reports
  whether the other encoding would have matched, so a future format change reads
  as a format change rather than as evidence tampering.
- 48b1751: Require a changelog entry on every change, including editorial fixes.
