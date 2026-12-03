---
"docs": patch
---

Correct the client timeout the Backend to Hydra Calls page gives for
`/settle/close`. The backend now waits 30 minutes by default, not 16, and the
`HYDRA_SETTLE_CLOSE_TIMEOUT_MS` environment variable overrides it.
