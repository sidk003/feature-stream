# feature-stream

Real-time feature store for public crypto market ticks (Python 3.11+). Public data and personal accounts only. No employer code, data or internal details.

## Roadmap (finish and test one stage before the next)

1. Asyncio ingest, bounded queue, batching
2. Kafka, keyed by symbol; consumer groups, duplicates, rebalancing
3. Redis latest features: TTLs, stampede protection
4. Parquet on S3, partitioned by date and symbol
5. Failure tests, circuit breaker, Streamlit dashboard (throughput, p99, drift)

## Current focus

Stage 1: the ingest consumer flushes a batch at 100 items or 50 ms, whichever comes first. Document what is lost if the process crashes.

## Conventions

- Record design decisions and trade-offs in DESIGN.md.
- Every change ships with tests.
- Measure before claiming any number, and keep the benchmark script in the repository.
