---
title: Upgrading
---

# Upgrading

Celeriant is pre-1.0. The 0.3.0 source release introduces a breaking client protocol for atomic guards and complete OCC conflicts. Coordinate server and client upgrades; package and container publication is separate from source availability.

## What the server checks

**Immutable settings.** On boot the node compares its flags with `server_meta.toml` in `--data-root` and refuses to start on a mismatch. Carry the same `--num-shards`, `--routing-rule`, `--timestamp-precision`, `--timestamp-epoch-offset-secs`, `--reserve-coordinator-shard`, `--wal-compression-level` and `--wal-dictionary-name` across the upgrade. See [configuration](/operations/configuration#settings-you-cannot-change-later).

**On-disk format.** Every block on disk carries a CRC and a format version. Each reader accepts exactly one version per block type and rejects anything else with `UnsupportedVersion`. There is no migration code. If a release bumps a block version, the new binary will not read the old WAL. No release so far has: the block versions are identical in every tag from 0.1.0 to 0.2.0.

**Client wire protocol.** Server 0.3.0 accepts V4 (bincode) and V5 (MessagePack). V2/V3 clients are rejected before execution. Use Rust 0.3.0, .NET 0.10.0 or the updated V5 Go client. Each connection verifies its protocol before mutations and pins it for the connection lifetime, including on reconnect. There is no automatic downgrade or legacy mode.

**Between the two nodes.** Replication and heartbeats use V2 frames. Neither node checks the other's release version. Nothing stops a mixed-version pair, and nothing verifies one either.

## Coordinated 0.3.0 upgrade

Drain application mutations and account for outstanding ambiguous outcomes before replacing servers and clients. Keep application traffic paused until both server nodes and all callers speak V4/V5; the follower-first mechanics below do not make old and new client protocols interoperable. Build the CLI from the matching source too.

This change leaves internode and persisted WAL formats unchanged. It does not establish general mixed-version or downgrade safety. Configure client receive ceilings and the server response ceiling for the new `25 + 74 * N` admission bound. See [limits](/reference/limits-defaults#conflict-response-admission).

## Rolling upgrade, two nodes

Upgrade the follower first so there is one failover, not two.

1. **Check health.** One node reports `celeriant_node_role` 1, and `celeriant_replication_s3_fallbacks_total` is flat. See [Monitoring](/operations/monitoring).
2. **Stop the follower.** The leader keeps accepting writes and replicates them through S3 while the follower is gone. Writes are slower but still land on two systems.
3. **Start the follower on the new version.** It boots, catches up from the S3 fallback batches and the leader, and rejoins.
4. **Wait for it to settle.** S3 fallbacks stop, and `celeriant_wal_seq` per shard matches the leader. Then wait at least `--s3-lease-duration-ms` (30 s by default) more. When the follower dropped, the leader renewed its lease in S3. Until that renewal expires, the follower will not challenge for the lease, and step 5 turns into a write outage as long as the time left on it.
5. **Stop the leader.** There is no graceful handover: shutdown does not release the lease. The follower's heartbeat lease expires after `--heartbeat-lease-duration-ms` (1500 ms by default), it takes the lease with a conditional write in S3, and it promotes. Writes are rejected until promotion finishes.
6. **Start the old leader on the new version.** It finds a valid lease held by the other node and joins as follower.

Writes in flight when the leader stops may have been applied without an answer reaching the client. Make writes [idempotent](/guides/idempotency) so the client can retry them safely.

## Single node

A standalone node has nowhere to fail over to. Stop it, swap the image or binary, start it. Boot re-checks `O_DIRECT` and validates `server_meta.toml` before opening the WAL. Plan for the write outage.

## 0.2.0 notes

- The node ID is now derived from `private_key` on every start, and the public key file is no longer read. An upgraded node keeps its identity as long as `private_key` is intact.
- The breaking changes are in the Rust client API (`ClientError` variants, `build_frame`, `ListOperations::new`), not the server or the wire. See the server repo's CHANGELOG.

:::warning No guarantee yet
Mixed-version clusters and downgrades are untested. Read the CHANGELOG for each release, rehearse the upgrade on a copy of the data, and keep a [backup](/operations/backup-recovery) you have restored.
:::
