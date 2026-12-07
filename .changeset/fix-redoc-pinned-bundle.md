---
"docs": patch
---

Fix the API spec pages (/api/voting/spec/, /api/voting/spec-v0/,
/api/proposals/spec/) rendering empty. The Redoc bundle is now pinned to the
versioned 2.5.4 UMD build on jsdelivr with a sha384 SRI hash, matching the
mermaid loader convention: cdn.redoc.ly "latest" now serves a Redoc 3.x ES
module that fails as a classic script and exposes no window.Redoc global. Closes
#194.
