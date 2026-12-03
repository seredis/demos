# Set-member expiration (Redis 8.12)

An interactive terminal demo of Redis 8.12's per-member set expiration
([redis/redis#15938](https://github.com/redis/redis/pull/15938)): `SADDEX`, `SEXPIRE`/`SPEXPIRE`
(`EXPIREAT` variants too), `STTL`/`SPTTL`, `SEXPIRETIME`/`SPEXPIRETIME` and `SPERSIST` — the
hash-field-TTL idea (7.4's `HEXPIRE`) brought to sets.

The scenario is a **presence board**: one set, `presence:lobby`, where each member carries its own
TTL. Someone active keeps being re-added with `SADDEX EX` ("touch"); someone who goes quiet simply
disappears — no sweeper job, no per-user shadow keys. Bots simulate the traffic on different
rhythms: the ones whose touch period is under the 12s TTL stay resident, the slower ones keep
lapsing and rejoining, which is the feature doing its job. `host` is added with a plain `SADD` and
never expires: TTL-carrying and permanent members coexist in one set.

StackExchange.Redis has the family on `IDatabase` from **3.5.0**, marked `[Experimental]` while
8.12 is in preview (`SER011`, suppressed for every demo in
[`Directory.Build.props`](../Directory.Build.props)):

| command | API |
| --- | --- |
| `SADDEX key [MNX\|MXX] [EX ..\|KEEPTTL] MEMBERS n ...` | `SetAdd(key, value(s), Expiration, When)`: a `TimeSpan` or `DateTime` converts implicitly, `Expiration.KeepTtl` sends `KEEPTTL`, `When.NotExists`/`When.Exists` send `MNX`/`MXX` |
| `SEXPIRE` / `SEXPIREAT` | `SetMemberExpire(key, members, TimeSpan \| DateTime, ExpireWhen)` → `ExpireResult[]` |
| `SPTTL` | `SetMemberGetTimeToLive(key, members)` → `long[]` (ms; `-1` no expiry, `-2` no such member) |
| `SPEXPIRETIME` | `SetMemberGetExpireDateTime(key, members)` → `long[]` |
| `SPERSIST` | `SetMemberPersist(key, members)` → `PersistResult[]` |

[`CoreUsage.cs`](CoreUsage.cs) is the **complete** application-side usage — every
`SADD`/`SADDEX`/`SEXPIRE`/`SPERSIST`/`SREM` call plus the `SMEMBERS` + `SPTTL` board read, one
small method per command; everything else is plumbing.

Things the demo surfaces, each observable on screen:

- **per-member TTLs, live** — the board polls `SMEMBERS` + `SPTTL` every 250ms and draws each
  member's countdown;
- **the reply codes** — every manual action logs the raw per-member code and what it means
  (`1` applied, `0` condition not met, `-2` no such member, `2` deleted because the expiry was
  already past); the client surfaces them as `ExpireResult` (`Success`, `ConditionNotMet`,
  `NoSuchField`, `Due`) and `PersistResult`;
- **conditions** — `SEXPIRE 25 GT` lengthens a shorter TTL (`[1]`) but loses to a *pinned* member
  (`[0]`: no expiry counts as infinite), and `SADDEX MNX` is **all-or-nothing across the batch**:
  one existing member vetoes the whole call, and nothing is added at all;
- **`SPERSIST`** — pins a member (TTL ∞); pinned does not mean permanent — `SREM` still works;
- **notifications, including 8.12's new subkey channels** — the event log is fed by
  `notify-keyspace-events "EsgT"`: the classic `__keyevent@0__` channels count `sadd`/`sexpire`/
  `srem`/`spersist`, and the new `T` (subkey-event) class delivers
  `__subkeyevent@0__:sexpired` with a payload that **names the member that lapsed**, not just the
  key (`<keylen>:<key>|<len>:<member>,...`). The client builds the channel with
  `RedisChannel.SubKeyEvent(KeyNotificationType.SExpired, db)` and parses the payload with
  `KeyNotification.TryParse` + `GetSubKeys()`, so the demo does no string handling of its own.

## 1. Setup infrastructure

Requires Docker with the compose plugin.

```bash
docker compose up -d --wait
```

This starts the official `redis:8.12.0` image, listening on host port `16441`.

## 2. Run

Needs the .NET 10 SDK and StackExchange.Redis 3.5.0 or later, which the project references.

```bash
dotnet run                 # interactive
dotnet run -- --scripted   # hands-free tour, prints the transcript, exits non-zero on any error
```

Keys: `↑`/`↓` select · `A` add a guest (20s TTL) · `T` touch (`SADDEX EX 15`) · `G` lengthen
(`SEXPIRE 25 GT`) · `P` pin (`SPERSIST`) · `X` expire in 2s · `K` kick (`SREM`) · `N` the `MNX`
all-or-nothing demo · `B` pause/resume the bots · `Q` quit.

Pause the bots (`B`) and just watch: the TTL bars run down, members start `! fading`, and the
`sexpired` notifications name them as they go.

## 3. Teardown

```bash
docker compose down
```
