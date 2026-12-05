# Paperclip AI connection router (reference plugin)

A reference router plugin for [Paperclip](https://github.com/paperclipai/paperclip)
AI connection pools. It picks which saved AI account in a pool a new task
runs on: round robin, an optional usage threshold, and learned cool-downs
after provider quota failures.

This is an explicitly minimal foundation, not a complete pooling feature. See
[What this deliberately leaves out](#what-this-deliberately-leaves-out).

It is provider-generic. It works only with the host's AI connection pool
contract (opaque member IDs, bindings, model names and the host's usage read)
and has no code for any particular AI provider.

## What it does

The plugin implements the host's AI connection router contract
(`onRouteAiConnection`). The host still owns pools, pins, the rotation
cursor, authorization and the Connectors UI. For each allocation the host
sends the router only the pool members it has already authorized for that
agent, and the router returns one of their opaque member IDs (or "exhausted"
or "unavailable"). The router never sees credentials and cannot widen access.

It declares only these capabilities: `ai.connections.route`,
`events.subscribe`, `plugin.state.read` and `plugin.state.write`. It needs no
host change.

## Requirements

- A self-hosted Paperclip instance whose host implements the AI connection
  router contract. This release is built and tested against
  `@paperclipai/plugin-sdk` `2026.1202.0`, and the contract it uses is present
  in the published `paperclipai` host `2026.1202.0`. The contract is
  experimental: the plugin's version alone does not establish compatibility
  with another host release.
- Cloud-managed instances install only the plugins bundled with the
  application, so this plugin cannot be installed there.
- Node.js 24.11 or later, only if you build from source.

## Install

The host installs a plugin from an npm package name or from a local
directory. This plugin is not published to npm, so install it from a local
directory. The host does not accept a `.tgz` file or a URL directly, and the
**Install Plugin** dialog under Settings → Plugins accepts only npm package
names, so use the CLI.

1. Download `paperclip-plugin-ai-connection-router-0.1.0.tgz` and its
   `.sha256` file from the GitHub release, and check it:

   ```sh
   sha256sum -c paperclip-plugin-ai-connection-router-0.1.0.tgz.sha256
   ```

2. Extract it to a directory that stays in place (the host loads the plugin
   from that directory and does not copy it):

   ```sh
   mkdir -p ~/paperclip-plugins/ai-connection-router
   tar -xzf paperclip-plugin-ai-connection-router-0.1.0.tgz -C ~/paperclip-plugins/ai-connection-router
   ```

3. Install it by path with the Paperclip CLI, as an instance administrator:

   ```sh
   paperclipai plugin install ~/paperclip-plugins/ai-connection-router/package
   ```

   A path that starts with `/`, `./`, `../` or `~` is treated as a local
   directory (or pass `--local`). The plugin is ready after install; there is
   no separate enable step for the plugin itself. Installing the same plugin
   ID a second time returns `409 Plugin already installed`.

## Turn on routing

Installing the plugin does not enable routing, and enabling routing does not
enable any pool.

1. **Enable the experimental host flag.** `enableAiConnectionRouters` defaults
   to `false`, and there is no visible control for it in the Experimental
   settings page. An instance administrator sets it through the API:

   ```http
   PATCH /api/instance/settings/experimental
   Content-Type: application/json

   {"enableAiConnectionRouters": true}
   ```

2. **Create a pool.** In the company, open **Connectors**, choose
   **AI connection pool (reference)** (the name this plugin registers in the
   catalog) and add a connection pool: select existing saved AI accounts,
   arrange their order and save. A new pool is paused.

3. **Enable the pool** on its account page, and bind agents to it.

## Configuration

The plugin has no settings of its own. Everything it uses comes from the
pool, which you configure in the host:

| Pool setting | Effect on this router |
| --- | --- |
| Member order | The rotation order. |
| `mode` | `round_robin` (default) or `usage_aware`. |
| `thresholdPercent` | `usage_aware` only, 1–100 (default 90). New tasks skip a member whose usage is at or above it. |
| Member profile | The member's model. The host's runtime model for the run takes precedence. |

In `usage_aware` mode the host probes each member's usage before routing; in
`round_robin` mode it does not.

## Policy

- **New task, `round_robin`:** rotate through `memberOrder`, starting after
  `lastMemberId`.
- **New task, `usage_aware`:** also skip a member whose usage is at or above
  `thresholdPercent`. Unknown usage (no probe, a failed probe, or no percentage)
  stays unknown: such members are tried after members with known headroom. It is
  never treated as 0 % or as exhausted.
- **Hard limits, in either mode:** skip a member at a hard limit
  (`limitReached`, `allowed: false` or 100 % used). Only account-wide limits and
  limits scoped to the model the run executes count (the host-resolved
  `runtimeConfig.model`, which includes compatible model overrides, else the
  member profile model). A model-scoped limit is a `model:<id>` scope token, or
  a bare limit ID that the model name contains or whose last `_` segment is a
  word of the model name (the host's legacy per-model weekly windows are named
  that way, for example `seven_day_<model family>`). Limits for other models or
  features are ignored.
- **Pinned task:** keep `pinnedMemberId`. Return `exhausted` only at a hard
  limit or during a learned cool-down, so the host waits on that account. The
  threshold does not apply to pins, and the router never moves a pin.
- **`exhausted.retryAt`:** the earliest time any member is ready again. A
  member is ready when every blocking limit has reset and any cool-down has
  ended. A blocking limit with no known future reset counts as 15 minutes from
  now, so one member with a far reset never delays a member whose reset is
  unknown; a later known cool-down on that same member still holds.
- **Learned cool-downs, per agent** (for accounts without a usage read):
  - Each selection is recorded as `(agent, task key) → account` in plugin state.
  - `agent.run.failed` with `errorCode: "provider_quota"` cools that account
    (connection plus grant) **for the agent whose run failed only**, in every
    pool that holds the account. Other agents' tasks and pins on the same
    account are not affected. The error code is derived from run output, so it
    is not trusted to exclude a shared account: only the host's authenticated
    usage read (the candidate `usage`) excludes an account for every agent. The
    cool-down lasts until a named reset when the event carries one (a
    `retryNotBefore`/`resetsAt` field or an ISO-8601 time in the error text).
    A named reset is kept as given, even beyond 7 days. Otherwise the cool-down
    starts at 1 hour and doubles per strike, capped at 7 days.
  - `agent.run.finished` for that agent and account clears the cool-down.
  - Each terminal event consumes its selection, and a cool-down records the
    run that caused it, so a redelivered event adds no second strike. A
    selection made after a run finished belongs to a later run, so a late or
    redelivered event never consumes or changes it.
- **Fail open:** if plugin state cannot be read, the router routes without
  cool-downs instead of stalling the pool.

## What affects selection

- Only two signals affect selection: the host's authenticated usage read (the
  candidate `usage`) and a learned cool-down from a run that failed with
  `errorCode: "provider_quota"`.
- Authentication, network and adapter errors (any other `errorCode`) do not
  start a cool-down and do not cause learned failover.
- Nothing moves while a run is in progress. Pinned and in-progress tasks wait
  on their original account; only new tasks go to another account.
- Session adoption is host behaviour, not a feature of this plugin. The router
  only keeps the `pinnedMemberId` that the host gives it.

## Security notes

- **No credentials.** The host sends the router authorized metadata only:
  opaque pool member IDs, each member's connection and grant IDs, provider
  and method labels, model profile, the run's runtime model settings and
  sanitized usage observations. Account credentials stay in the host's secret
  store; the router never receives, stores or logs them, and it declares no
  secret or network capability.
- **Cannot widen access.** The router can only return the ID of a member the
  host offered. The host rechecks authorization before it commits a selection.
- **Plugin state** holds only opaque IDs, timestamps and strike counts:
  `(agent, task key) → {company, connection, grant, member, time}` selections
  and per-agent cool-downs `{until, strikes, lastRunId}`.
- **Logging.** The router logs only two warnings, when plugin state cannot be
  read or written, with the error message. It does not log requests, usage
  data or run output.
- **Untrusted run output.** A `provider_quota` failure is derived from run
  output, so it only cools the account for the agent that reported it.

## Testing

```sh
pnpm install --frozen-lockfile
pnpm typecheck
pnpm test
```

| Behaviour | Tests |
| --- | --- |
| Quota/error failover | `learns a provider_quota cool-down, fails new tasks over, keeps the pin waiting and clears on success`; `ignores other failures and runs it did not route`; `keeps a learned cool-down to the reporting agent: …` |
| Balancing offered (rotation, threshold, hard limit) | `round robin …`; `usage_aware …`; `applies hard limits in round_robin mode but not the threshold`; `legacy model windows: …`; `rotates a mixed OpenAI/Anthropic pool and skips the threshold and hard-limit member of either provider` |
| Unavailable usage | `orders unknown usage after known headroom but never treats it as exhausted or as 0 %`; `names members the host did not offer and returns unavailable when none is offered`; `routes without cool-downs when plugin state cannot be read` |
| Pinned/session behaviour | `pinned task … and never moves the pin`; `reports an unoffered pin as unavailable instead of moving it`; `assesses the effective model: a pin …` |

The mixed-provider test runs the real worker and policy on fake data: two
bindings for different providers in one pool. All usage data and failures in
the tests are fake; no provider is called.

## What this deliberately leaves out

- Pinned and in-progress tasks wait on their original account. This is not
  transparent failover: only new tasks move to another account.
- No measured balancing percentages. The router rotates and skips.
- Unknown usage stays unknown. There is no passive usage parsing from run
  output.
- No account-wide cool-down learned from run failures. A `provider_quota`
  failure cools the account only for the agent that reported it; another agent
  still uses that account until the host's usage read shows a limit.

## Validation not performed

- No proof on a live instance. The evidence is unit tests on fake data.
- No live provider calls.
- No measured balancing.

## Limitations

- Run lifecycle events carry the issue and run IDs, not the router task key. The
  router matches a failure to the issue, the run, or the timer heartbeat. A
  retry that reuses an earlier run's task key is not matched, so its failure
  teaches nothing.
- Plugin state has no compare-and-set, so two concurrent quota failures on one
  account can record one strike instead of two.

## Build from source

```sh
pnpm install --frozen-lockfile
pnpm build            # dist/manifest.js, dist/worker.js
pnpm build:artifact   # artifact/paperclip-plugin-ai-connection-router-0.1.0.tgz (+ .sha256)
```

`build:artifact` bundles the worker and manifest, with the exact
`@paperclipai/plugin-sdk` version pinned in `package.json`, into a
self-contained tarball that also ships `LICENSE` and `THIRD_PARTY_NOTICES.md`.
It is byte-reproducible: on Linux with GNU tar and gzip, a clean build of the
release commit produces the same sha256 as the release asset.

## Licence

MIT. See [LICENSE](LICENSE). The release tarball also includes
`THIRD_PARTY_NOTICES.md` for the bundled packages.
