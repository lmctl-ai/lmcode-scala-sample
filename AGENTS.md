# AGENTS.md

Scala 3 host sample for the shared lmcode shop corpus (Java 21 `io.lmctl.lmcode` SDK vendored unchanged in `vendor/lmcode-java`). Not an interpreter.

## Relationships

```repo-map
repo: lmctl-ai/lmcode-scala-sample
depends_on: lmctl-ai/lmcode-java
```

## Start here

- Read `durable-memory/index.md` first (overview, build/test, status).
- Code: `src/main/scala/shop/Shop.scala`, `Main.scala`, `Protocol.scala`.
- Contract and corpus: `sample-suite/CONTRACT.md`.

## Build and test

- Needs JDK 21, sbt, Python 3 and a v6-entries-capable lmscript: `LMSCRIPT_BIN=/path/to/lmscript ./test.sh`.
- `python3 scripts/sync.py check` rejects drift against `sdk.lock` and `suite.lock`.

## Rules for agents

- Never edit vendored SDK source, corpus bytes or locks by hand; use `scripts/sync.py`.
- Do not touch `.github/workflows` unless asked. Never commit secrets.
- Documentation: Markdown, no emoji, no transcripts.
