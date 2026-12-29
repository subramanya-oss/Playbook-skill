# UI and Workflow State Coverage

For every meaningful page, component or asynchronous workflow, assess applicable states:

- Initial / not yet requested
- Loading / skeleton / progress
- Populated / normal success
- Empty dataset / first-use empty
- No search results / filtered empty
- Partial data / degraded response
- Validation errors / invalid input
- Permission denied / unauthenticated / expired session
- Network failure / server failure / timeout
- Pending / processing / queued
- Success / confirmation
- Conflict / stale data / concurrent update
- Disabled / read-only / unavailable
- Offline / reconnecting, where relevant

Do not implement irrelevant states mechanically. State what applies, what is intentionally unsupported and how the user recovers from failures.
