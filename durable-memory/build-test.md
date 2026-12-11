# Build and test

Requirements: JDK 21, sbt, Python 3, Bash and a v6-entries-capable `lmscript` (npm `@lmctl-ai/lmctl` 0.2.444 or newer reproduces the pinned sources).

- `LMSCRIPT_BIN=/path/to/lmscript ./test.sh` runs `test.lms` against all corpus cases byte-for-byte.
- `python3 scripts/sync.py check` verifies vendored files against the locks.
- Other checks live in `scripts/` (`check-bytecode.py`, `check-invocations.py`, dry-mode and mutation tests); native builds via `scripts/build-native.sh`.
