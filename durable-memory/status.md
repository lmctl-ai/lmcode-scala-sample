# Status and next

The sample passes the full corpus byte-for-byte (108 cases at the time of writing; see README for the current number). CI and release workflows exist under `.github/workflows`.

Next: when the upstream suite or SDK changes, update through `scripts/sync-suite.sh` or `scripts/sync-sdk.sh`, never by hand, and keep this chapter in step.
