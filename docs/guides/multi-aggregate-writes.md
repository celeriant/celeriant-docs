---
title: Atomic multi-aggregate writes
---

# Atomic multi-aggregate writes

A transfer debits one account and credits another. Two separate writes leave a window where money has left and not arrived, and a crash in that window needs a saga to clean up. One `WriteRequest` naming both aggregates commits both or neither, provided they live on the same shard. See [Consistency boundaries](/concepts/consistency-boundaries).

## A transfer

```csharp
using Celeriant.Client.Requests;
using Celeriant.Client.Serialization;

var json = JsonEventSerializer.Default;

await pool.WriteAsync(new WriteRequest
{
    ClientId = writerId,
    Writes = new Dictionary<AggregateKey, SingleAggregateWrite>
    {
        [fromAccount] = new()
        {
            Events = [AggregateEventExtensions.Create(TransferredOutType, new TransferredOut(amount, toId), json)],
            ExpectedVersion = fromVersion,
        },
        [toAccount] = new()
        {
            Events = [AggregateEventExtensions.Create(TransferredInType, new TransferredIn(amount, fromId), json)],
            ExpectedVersion = toVersion,
        },
    },
});
```

`ClientId` sits on the request and covers every aggregate in it. Each `SingleAggregateWrite` carries its own events, `ExpectedVersion`, `AllowCreate` and `EnforceClientIdempotency`.

`AllowCreate` defaults to `false` here, unlike the single-aggregate `WriteAsync` overload where it defaults to `true`. Set it when the write may create an aggregate.

## What atomic means

The server checks all participants against one coherent shard state and enqueues accepted appends without yielding between the decision and enqueue. One rejection leaves every participant unchanged. Only entries with events create batches. Success retains the deployment's durability contract: local durability in standalone mode, replicated durability in a cluster.

An OCC rejection throws `WriteOccException` (2003) with every conflicting key and its expected/current versions in `Conflicts`. A non-OCC error, including a missing or deleted guard target, can take precedence over that list. Re-read the relevant state and reconsider the whole request. `WriteResponse.MaxAggregateVersion` is set when exactly one entry appends events, regardless of guard count; zero or multiple append entries return `null`.

## Check another aggregate without appending

Use `SingleAggregateWrite.Guard(version)` to append only while another aggregate remains at the observed head. Both keys must share a shard.

```csharp
var response = await pool.WriteAsync(new WriteRequest
{
    ClientId = writerId,
    Writes = new Dictionary<AggregateKey, SingleAggregateWrite>
    {
        [fenceKey] = SingleAggregateWrite.Guard(fenceVersion),
        [targetKey] = new()
        {
            Events = newEvents,
            ExpectedVersion = targetVersion,
        },
    },
});
```

A guard is an empty `Events` array with `ExpectedVersion` set. Both `AllowCreate` and `EnforceClientIdempotency` must be false; enabling either is malformed guard error 2014. An empty entry without a pin remains error 2000.

- A genuinely absent aggregate passes version zero without being created. A positive pin on an absent aggregate returns `AggregateNotExists` (2005).
- Deleted and pending-deleted aggregates reject every guard with the deletion/recreation error (2006), even when recreation is allowed or the preserved version matches.
- A live aggregate compares its current head. Trimming does not change that comparison; a stale pin below the read floor is still OCC.
- A guard adds no events, version increment, idempotency state, watch notification, WAL item or replication item.

Requests containing only guards are supported. They return no aggregate version and retain durability waits and rollback checks. Success observes a condition at the decision; it does not lock or reserve it afterward. Several writers can pass the same unchanged fence. If a success response is lost, retrying can fail OCC after the fence moves. Delete/recreate can also reuse head versions, so a matching version does not establish that an aggregate was never replaced.

Every write reserves `25 + 74 * N` response body bytes for its `N` pinned entries before mutation, even if the pins would pass. Client and server enforce their own ceilings. See [limits and defaults](/reference/limits-defaults#conflict-response-admission).

## The shard rule

Every aggregate in one request must route to the same shard. The server checks this when it routes the request, before any shard looks at events or guards, and rejects a split request with **9001 `ShardRoutingMultipleShards`** (`ShardRoutingException` in .NET, with the cluster's shard count in `NumShards`).

Placement is plain modulo, no hash:

```
routing_id = org_id | aggregate_type_id | aggregate_id   (per --routing-rule)
shard      = routing_id % num_shards
```

The routing id is the Guid read as a 128-bit big-endian integer, which is its canonical hex string read as one number. With `--reserve-coordinator-shard`, shard 0 carries no data and the formula becomes `routing_id % (num_shards - 1) + 1`. `--routing-rule`, `--num-shards` and `--reserve-coordinator-shard` are all fixed when the data directory is first initialised; the node refuses to start if they change.

9001 is not a conflict. Retrying the same keys fails the same way every time.

## Picking the routing rule

| Aggregates you co-commit | Rule | Cost |
|---|---|---|
| Any two in the same org (accounts in one tenant) | `org_id` | That tenant's writes serialise on one shard |
| Any two of the same aggregate type | `aggregate_type_id` | That type's writes serialise on one shard |
| Mostly single-aggregate writes | `aggregate_id` (default) | Co-committed aggregates need ids chosen to share a shard |

Under `org_id` and `aggregate_type_id`, co-location is automatic within the org or type and still possible across them, if those ids share a modulus.

## Co-locating ids under `aggregate_id`

Random Guids scatter evenly, which is what you want for single-aggregate writes and exactly what breaks pairs. If two aggregates will ever commit together, mint the second id on the first one's shard:

```csharp
using System.Globalization;

// Mirrors the server's data_shard_for_routing_id.
static int ShardOf(Guid routingId, int numShards, bool reserveCoordinatorShard = false)
{
    if (numShards <= 1) return 0;
    var id = UInt128.Parse(routingId.ToString("N"), NumberStyles.HexNumber);
    return reserveCoordinatorShard
        ? (int)(id % (UInt128)(numShards - 1)) + 1
        : (int)(id % (UInt128)numShards);
}

static Guid NewIdOnSameShard(Guid partner, int numShards)
{
    int target = ShardOf(partner, numShards);
    while (true)
    {
        var candidate = Guid.NewGuid();
        if (ShardOf(candidate, numShards) == target)
            return candidate;
    }
}
```

That takes `num_shards` draws on average. The client has no call that reports the shard count; take it from your deployment config (it cannot change after init) or from `ShardRoutingException.NumShards`.

This only works for pairs you know about at allocation time. Two accounts created independently and later asked to transfer will usually sit on different shards. If arbitrary pairs must co-commit, `aggregate_id` is the wrong rule; route by `org_id` or `aggregate_type_id`.

## Troubleshooting 9001

1. The rule does not match the invariant: a transfer across orgs on an `org_id` cluster, say. Pick the rule that groups what you co-commit. The rule is fixed at init, so that means a new cluster.
2. `aggregate_id` routing with ids that were never co-located. Allocate them together as above.
