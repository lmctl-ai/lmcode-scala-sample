# Overview

A complete Scala 3 host for the shared lmcode shop corpus. The Java 21 SDK (`io.lmctl.lmcode`, catalog v3) is vendored unchanged in `vendor/lmcode-java/` and compiled by sbt's javac. The corpus is lmcode bytecode (DSLB v6); the SDK refuses v5.

Code: `src/main/scala/shop/Shop.scala` (domain: Shop, Ledger, Money in signed int64 cents), `Main.scala` (CLI protocol), `Protocol.scala` (byte-exact output). Host schema: `sample-suite/host.schema.json`, merged with std into `sample-suite/sample.dsl.json`. Dependencies are pinned by `sdk.lock` and `suite.lock`.
