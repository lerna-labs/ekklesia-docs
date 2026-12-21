---
"docs": patch
---

Raise the `mongodb` development dependency to 7.9.1 and its declared range to
`^7.9.0`, which clears GHSA-qmhq-mh7j-xr7c, GHSA-77w5-j825-v4qm and
GHSA-c5cf-gf4q-92vj. Update every `semver` copy in the lockfile to a version
outside GHSA-rfgr-cjwv-66j6, with a scoped override for the exact `semver` pin
in `postman-collection`. All of these are development-scope dependencies, so no
published artifact or site content changes.
