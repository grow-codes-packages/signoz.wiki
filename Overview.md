# SigNoz SDK

[![Grow Codes](https://img.shields.io/badge/Grow%20Codes-grow.codes-2ea44f)](https://grow.codes)
[![CI](https://github.com/grow-codes-packages/signoz/actions/workflows/ci.yml/badge.svg)](https://github.com/grow-codes-packages/signoz/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](license.md)

One API for **SigNoz** in five languages: TypeScript, Rust, Go, Python and Java. Every package
has the same functions, options, defaults, error codes and behaviour, tested against a real
`signoz/signoz-community:v0.150.0 (+ signoz-otel-collector + ClickHouse)` in Docker.

| Language | Package | Coverage |
| - | - | - |
| TypeScript | [`@grow-codes/signoz`](https://www.npmjs.com/package/@grow-codes/signoz) | ![TypeScript coverage](https://img.shields.io/endpoint?url=https://grow-codes-packages.github.io/signoz/badges/coverage-typescript.json) |
| Rust | [`grow-signoz`](https://crates.io/crates/grow-signoz) | ![Rust coverage](https://img.shields.io/endpoint?url=https://grow-codes-packages.github.io/signoz/badges/coverage-rust.json) |
| Go | [`github.com/grow-codes-packages/signoz/go`](https://pkg.go.dev/github.com/grow-codes-packages/signoz/go) | ![Go coverage](https://img.shields.io/endpoint?url=https://grow-codes-packages.github.io/signoz/badges/coverage-go.json) |
| Python | [`grow-signoz`](https://pypi.org/project/grow-signoz/) | ![Python coverage](https://img.shields.io/endpoint?url=https://grow-codes-packages.github.io/signoz/badges/coverage-python.json) |
| Java | [`codes.grow.packages:signoz`](https://central.sonatype.com/artifact/codes.grow.packages/signoz) | ![Java coverage](https://img.shields.io/endpoint?url=https://grow-codes-packages.github.io/signoz/badges/coverage-java.json) |

## What you get

- **Ingest over OTLP** to the SigNoz collector (HTTP protobuf or gRPC, gzip, SigNoz Cloud
  ingestion key): batching log client, log exporter and OpenTelemetry tracing
  ([Ingest](Functions-Ingest)).
- **Query API**: raw log queries with a lossless keyset cursor, live tail, log fields and values,
  raw span queries, full traces from the waterfall, trace search, services, operations,
  dependencies ([Logs](Functions-Logs), [Traces](Functions-Traces)).
- **Aggregations**: count, percentiles, sums … grouped, as scalars or time series, plus raw
  `queryRange` requests ([Aggregate](Functions-Aggregate)).
- **`FilterBuilder`** for safe SigNoz filter expressions ([FilterBuilder](Functions-Filter)).
- **Client** with health, authenticated ping and server version ([Client](Client)).
- **Configuration** from code or `GROW_SIGNOZ_*` / vendor environment variables, immutable
  and validated ([Configuration](Configuration)).
- **Retries** with full-jitter backoff and `Retry-After`, connect/request/total timeouts and
  cancellation in every language.
- **Typed errors** with one set of codes across languages ([Error handling](Errors)).
- **Redaction everywhere**: credentials never appear in errors, logs, hooks or `toString`
  ([Redaction](Redaction)).
- **Logging**: batching log client, logger facade, redaction processor, framework adapters and
  log search ([Logging](Logging)).
- **Tracing**: OpenTelemetry setup, span helpers, propagation, framework adapters and trace
  queries ([Tracing](Tracing)).
- **Every function** with an example in all five languages ([Functions](Functions)).

Start with [Install](Install) and the [Quickstart](Quickstart).

> **Independent project**
    This SDK is made by [Grow Codes](https://grow.codes). SigNoz is a trademark of
    its owner (SigNoz, Inc.); this project is not affiliated with or endorsed by it. See
    [License & disclaimer](License).

---
_Source: [`docs/index.md`](https://github.com/grow-codes-packages/signoz/blob/main/docs/index.md)_
