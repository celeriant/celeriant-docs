---
title: Limits and defaults
---

# Limits and defaults

Server limits and their defaults. Every one is a flag; see [Configuration](/operations/configuration) for the matching `CELERIANT_` environment variables.

| Limit | Default | Flag |
| --- | --- | --- |
| Max client request size (compressed and uncompressed) | 16 MiB | `--max-request-size` |
| Max response size | 64 MiB | `--max-response-size` |
| Max inter-node request size | 64 MiB | `--internode-max-request-size` |
| Max requested watch latency | 2000 ms | `--max-requested-latency-ms` |
| Max watch subscribers (per shard) | 16384 | `--max-watch-subscribers` |
| Max schema definition size | 16 KiB | `--max-schema-size-bytes` |
| List page size | 2000 entities | `--list-page-size` |
| Max list scan duration | 2000 ms | `--list-max-duration-ms` |
| Max concurrent list operations (per shard) | 16 | `--list-max-concurrent` |
| Max concurrent backward metablock scans (per shard) | 64 | `--read-max-concurrent` |
| Max TLS handshakes in flight (per shard, per port) | 8 | `--handshake-concurrency` |
| Inter-shard channel size | 8192 | `--mesh-channel-size` |
| Slow-client / idle timeout | 30 s | `--client-connection-timeout-ms` |
| Max open files (per shard) | 1000 | `--max-open-files` |
| WAL file size | 1 GiB | `--shard-log-preallocate-bytes` |
| Cache memory | 80% of detected memory | `--memory-consumption-percent` |

## Fixed by the protocol

These are not flags.

- **Fixed-size requests: 1007 bytes.** Read, details, trim, delete, watch, list and Identify bodies must fit in one 1024-byte frame. A delete naming many aggregates or a watch with large filter sets hits this first. See [Wire protocol](/reference/wire-protocol).
- **Identify nonce window:** at most 2 minutes old, at most 60 s in the future.
- **Compression threshold:** variable-size bodies under 1024 bytes are sent uncompressed.
- **Aggregate versions are 1-based.** An `expected_version` of 0 asserts the aggregate has no events yet, for a [conditional create](/guides/handling-conflicts).

## Conflict-response admission

Every write and delete reserves `25 + 74 * N` uncompressed response body bytes, where `N` counts all entries with an expected version, including guards. The 17-byte frame header is excluded. With no pins, the reservation is still 25 bytes. Checked arithmetic rejects overflow.

The server checks its response ceiling before mutation; each client independently checks its receive ceiling before sending. A request can therefore be rejected even when all pins would succeed. Server codes are 2015 for writes and 4008 for deletes. Setting the response cap equal to the request cap does not establish that the response fits.

Both compressed and uncompressed lengths are bounded. Compression cannot repair admission; if compression expands a fitting conflict response past its cap, the server sends the uncompressed body.

## Fixed at first start

The server records these in the data root on first start and refuses to start if they later change:

- **Shards**: `--num-shards`, default the CPU count.
- **Routing rule**: `--routing-rule`, default `aggregate_id`.
- **Timestamp precision**: `--timestamp-precision`, default `milliseconds`; `microseconds` and `nanoseconds` also available. `--timestamp-epoch-offset-secs` too.
- **Coordinator shard**: `--reserve-coordinator-shard`.
- **WAL compression**: `--wal-compression-level` (default 3) and `--wal-dictionary-name`.

## Client defaults

The clients cap requests on their own side, below the server's value.

| Setting | .NET `CeleriantPoolOptions` | Rust `PoolOptions` |
| --- | --- | --- |
| Max request size | `MaxRequestSize` 10 MB (10,000,000 bytes) | `max_request_size` 10 MB |
| Size checked on | uncompressed and compressed | uncompressed and compressed length |
| Max response size | `MaxResponseSize` 64 MiB | `max_response_size` 64 MiB |
| Connect timeout | `ConnectionTimeout` 5 s | `connection_timeout` 5 s |
| Request timeout | `RequestTimeout` 30 s | `request_timeout` 30 s |
| Idle eviction | `IdleTimeout` 25 s | `idle_timeout` 25 s |
| Connections per node | `MaxConnections` 10 | `max_connections_per_node` 10 |

A default .NET or Rust client rejects writes between 10 MB and 16 MiB that the server would accept; raise `MaxRequestSize` or `with_max_request_size`. Rust checks the uncompressed length before sending, as the server does, so compression never lets a request past the cap. The 0.10.0 .NET client also checks both lengths. Idle eviction sits under the server's 30 s idle timeout on purpose. See [Clients](/clients/overview).

There is no fixed cap on the number of aggregates or events.
