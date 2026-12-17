# SE.Redis demos

Self-contained, runnable demos for [StackExchange.Redis](https://github.com/seredis/StackExchange.Redis)
features. Each folder has its own README, its own `docker-compose.yml` for the Redis servers it
needs, and pins the library version it targets, so demos can sit on different releases.

As seen at .NET Conf 2026: [watch the talk](https://www.youtube.com/live/utUNTsYMkWs?t=16755).

| Demo | Shows | Library |
|----------|-------|---------|
| [`arrays/`](arrays/) | Native arrays in Redis 8.8 via `IDatabase.Array*`: a 48-slot telemetry ring where the server owns the cursor and the wrap-around (`ARRING`/`ARSEEK`/`ARNEXT`), `AROP` aggregates and `ARGREP` regex search run where the data lives, plus `ARSET` retcons, `ARLASTITEMS` recency and `ARINFO` slice internals. Interactive TUI. | 3.5.x |
| [`caching/`](caching/) | Client-side caching in v4: the tracking modes (`CLIENT TRACKING` per-key and broadcast, keyspace notifications, none), admission on first or repeated miss, the policies (`TimeToLive`, `RefreshAfter`, grace), manual `Invalidate`, `GetClientCache()` counters, and the hit rate measured on the server. Interactive TUI. | 4.0 alpha |
| [`compacthash/`](compacthash/) | Compact hashes + `HIMPORT` in Redis 8.10 via `HashImport`: the same 14-field orders dataset loaded plain vs through a shared-schema template at 100/5k/50k keys — 43% less hash memory and ~2.5× the load throughput at scale, with the template counters, encodings and `MEMORY USAGE` fair-share all measured on the server. Scripted console run. | 3.5.x |
| [`extending/`](extending/) | Extending the client in v4 as an external module author (think `JSON.*`/`FT.*`), played out on real commands: the ad-hoc `ExecuteResp`, the interpolated `db.Context.SendAsync<T>($"…")` form, a command surface of your own (`[Resp]`, command groups), `WithKeyPrefix` and the key-vs-value trap, `Compose` for run-time arguments, a custom reply handler over `RespReader` under both RESP2 and RESP3, and retry categories (and the client-side caching they unlock). Scripted console run. | 4.0 alpha |
| [`geofailover/`](geofailover/) | Connection groups: weighted members, health checks, circuit breaker, failover and failback, per-command retry categories. A scripted console run and an interactive TUI. | 3.5.x |
| [`hitless/`](hitless/) | Smart client handoffs (hitless upgrades): maintenance notifications over RESP3 (`MOVING`, `MIGRATING`/`MIGRATED`, `FAILING_OVER`/`FAILED_OVER`, slot migration), the modes (`Auto`, `Enabled`, `Disabled`), asking `MOVING` for the successor, relaxed timeouts, and the traffic a disruption costs with and without them. Interactive TUI. **Bring your own Redis Enterprise cluster**: no Docker setup. | 3.5.x |
| [`hotkeys/`](hotkeys/) | `HOTKEYS` in Redis 8.6: server-side per-key CPU and network profiling via `IServer.HotKeysStart/Get/Stop/Reset` — a live "`top` for keys" over a Zipf workload where hot-by-volume, hot-by-CPU (`SINTERCARD`) and hot-by-bytes (`LRANGE`) are different keys; spikes, sampling ratios, capture sessions. Interactive TUI. | 3.5.x |
| [`hybridcache/`](hybridcache/) | Active vs passive cache invalidation: the in-box `HybridCache` over `IDistributedCache`-on-redis against [`StackExchange.Redis.HybridCache`](https://github.com/seredis/StackExchange.Redis.HybridCache) on client-side caching — the same application code, two "web servers" sharing one redis, measuring how long server B keeps serving a value server A already changed (`SetAsync`, `RemoveAsync`, `RemoveByTagAsync`, and the tag-memo flaw when the invalidator goes quiet). A scripted console run and an interactive TUI with live per-server price charts and in-app implementation switching. | 4.0 alpha + HybridCache 0.1.29-alpha |
| [`roaring/`](roaring/) | Compressed (roaring) bitmaps in Redis 8.12, measured against classic string bitmaps on an 8.10 baseline: `MEMORY USAGE` across population shapes (~100× sparse, ~5,000× clustered, parity on noise), server-side µs/call for `BITCOUNT`/`BITOP`/`SETBIT` from `INFO commandstats`, the transparent encoding (same `IDatabase` calls throughout), config-driven live migration, and the one new user-facing command, `BITRANGEINTARRAY` (`IDatabase.StringBitPositions`). Scripted console run. | 3.5.x |
| [`setexpiry/`](setexpiry/) | Set-member expiration in Redis 8.12 (`SADDEX`, `SEXPIRE`, `SPTTL`, `SPERSIST`) via `IDatabase.SetAdd` with an `Expiration` and `IDatabase.SetMember*`, as a live presence board: per-member TTL countdowns, the reply codes, the `GT`/`MNX` conditions (including `MNX`'s all-or-nothing batch veto), and 8.12's new subkey notification channels, where `__subkeyevent@0__:sexpired` names the member that lapsed (`RedisChannel.SubKeyEvent`, `KeyNotification.GetSubKeys`). Interactive TUI. | 3.5.x |
| [`vectorsets/`](vectorsets/) | Vector sets in Redis 8.0 via `IDatabase.VectorSet*`: nearest-neighbour image matching over MNIST digits rendered in the terminal — the query and its matches as images, recall measured against exact-f32 ground truth, `NOQUANT`/`Q8`/`BIN` as three copies of one corpus (18.4/7.2/3.9MB), `FILTER` expressions, exact vs HNSW. Interactive TUI. | 3.5.x |

## Running a demo

Each demo's README gives the manual steps (`docker compose up -d --wait`, then `dotnet run`).
`run.sh` does both in one go, and runs the demo as a native-AOT Release binary:

```bash
./run.sh                          # list the demos (* marks the ones already compiled)
./run.sh compacthash              # start its containers, compile if needed, run
./run.sh hybridcache/tui          # demos that share a folder are named by path
./run.sh hybridcache              # ...or by the folder alone, which means its tui
./run.sh geofailover/tui -- --scripted    # arguments after the name go to the demo
./run.sh hitless/present          # preset: hitless with its presentation arguments
./run.sh --all                    # precompile everything (e.g. before presenting); runs nothing
```

To show the code before running it, `coreusage.sh` and `setup.sh` print a demo's `CoreUsage.cs`
(the library calls the demo is about) or `Setup.cs` (how the connection is configured), through
`bat`/`batcat` when installed and `cat` otherwise:

```bash
./coreusage.sh caching            # then: ./run.sh caching
./setup.sh caching
./coreusage.sh                    # list the demos that have a CoreUsage.cs
./coreusage.sh caching -r 20:60   # further arguments go to bat (here: a line range)
```

Not every demo has these files; the single-file demos keep everything in `Program.cs`.

- **Infrastructure**: `docker compose up -d --wait` runs in the demo's folder (or the parent that
  holds the shared `docker-compose.yml`) before the demo starts; it is silent when the containers
  are already up. Nothing is torn down afterwards: `docker compose down` in that folder does that.
  `NO_DOCKER=1` skips the step.
- **Compiling**: the first run of a demo prints `First run, precompiling ...` and takes 15-20
  seconds; later runs start the prebuilt binary from `<demo>/bin/Release/aot/` directly. The binary is
  rebuilt when the demo's sources or the shared package versions change (by content, so a
  `git pull` or a branch switch is handled); `REBUILD=1` forces it, which is what a new SDK needs.
- **`hitless/present`** is `hitless` with `--rate 3000 --timeout 300 --mode Disabled`: open-loop
  traffic with a tight command timeout, notifications off to start (press `F` for the "before",
  `N` to switch to Auto, `F` again for the "after"). `RATE` and `TIMEOUT` override the numbers,
  and any further arguments are passed through with later ones winning. It still needs a Redis
  Enterprise cluster (see the [hitless README](hitless/)); there is no Docker step.
- **Native AOT** needs `clang` (or `gcc`) and the zlib headers on top of the SDK. All the demos
  compile. `hitless` does so with trim/AOT warnings about reflection-based `System.Text.Json`
  in its fault injector, so treat it as less proven than the rest under AOT. The two
  `hybridcache` demos also print such warnings, but those are about the libraries' default
  serializer, which the demos replace with a source-generated one (`Serialization.cs`); both run
  correctly as native AOT. `dotnet run` is unaffected by any of this and remains the reference way to run a demo.

## Requirements

All demos need the .NET 10 SDK. The caching, geo failover, hybridcache, roaring, extending and set-expiry demos also need Docker with the compose plugin; the hitless demo needs a Redis Enterprise cluster instead (see its README).
