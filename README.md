# kemal-cache

[![CI](https://github.com/kemalcr/kemal-cache/actions/workflows/ci.yml/badge.svg)](https://github.com/kemalcr/kemal-cache/actions/workflows/ci.yml)

## Powerful Caching For Kemal Applications

`kemal-cache` is production-oriented response caching middleware for [Kemal](https://kemalcr.com/).
It is built for teams that want lower response times, less repeated work, and safer HTTP caching behavior without bolting on a large framework.

Use it when your application serves expensive pages, API responses, catalog endpoints, content feeds, or read-heavy routes that should be fast on repeat requests.

## Table Of Contents

- [Requirements](#requirements)
- [Why `kemal-cache`](#why-kemal-cache)
- [What You Get](#what-you-get)
- [Quick Start](#quick-start)
- [Out-Of-The-Box Behavior](#out-of-the-box-behavior)
- [Installation Notes](#installation-notes)
- [Common Use Cases](#common-use-cases)
- [Configuration](#configuration)
- [Stores](#stores)
- [Invalidation](#invalidation)
- [Observability](#observability)
- [Operational Notes](#operational-notes)
- [How It Works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [Documentation](#documentation)
- [Development](#development)

## Requirements

- **Crystal** `>= 1.19.1` (see [`shard.yml`](shard.yml))
- **Kemal** `>= 1.10.0` — your app must depend on [Kemal](https://kemalcr.com/); `kemal-cache` is middleware for Kemal routes
- **Redis** (optional) — only if you use `Kemal::Cache::RedisStore`; add the [`redis`](https://github.com/jgaskins/redis) shard and `require "kemal-cache/redis"`

Pin a release in `shard.yml` when you want stable upgrades:

```yaml
dependencies:
  kemal-cache:
    github: kemalcr/kemal-cache
    version: ~> 1.2.0
```

## Why `kemal-cache`

- Kemal-native middleware with a clean Crystal API
- safe-by-default behavior for authenticated, cookie-bearing, and private responses
- in-memory and Redis-backed stores
- custom cache keys, filters, invalidation, and TTL policies
- optional per-process cache stampede protection
- automatic `ETag` and `Last-Modified` generation
- conditional request support with `304 Not Modified`
- built-in counters and event hooks for observability
- focused surface area that stays easy to reason about

## What You Get

`kemal-cache` is designed to cover the caching capabilities most Kemal apps actually need:

- route-level response caching with minimal setup
- storage-agnostic design via `Store`
- strong default rules around what should not be cached
- request-aware cache keys
- explicit invalidation APIs
- safe fallback behavior when cached payloads are corrupt
- deployment flexibility from single-process apps to multi-instance Redis-backed setups

## Benchmarks

Numbers from [kemal-cache-benchmark](https://github.com/sdogruyol/kemal-cache-benchmark) (same app with vs without `kemal-cache`; see that repo for hardware, `wrk` commands, and full output).

- **Lighter route:** **~1.6×** throughput, **~34%** lower average latency
- **Heavier route:** **~5.7×** throughput, **~82%** lower average latency

```mermaid
xychart-beta
    title "Throughput vs uncached (higher is better)"
    x-axis ["Lighter route", "Heavier route"]
    y-axis "multiplier" 0 --> 6
    bar [1.6, 5.7]
```

## Quick Start

Add the shard to `shard.yml`:

```yaml
dependencies:
  kemal-cache:
    github: kemalcr/kemal-cache
```

Install dependencies:

```bash
shards install
```

Then add the middleware. Use an explicit `Kemal::Cache::Config` instance when you will need the same config later for [invalidation](#invalidation), [stats](#observability), or [events](#observability):

```crystal
require "kemal-cache"

config = Kemal::Cache::Config.new
use Kemal::Cache::Handler.new(config)

get "/articles" do
  "Expensive response"
end

Kemal.run
```

Every response will include `X-Kemal-Cache: MISS` or `X-Kemal-Cache: HIT`, so cache behavior is visible immediately during development and debugging.

## Out-Of-The-Box Behavior

Without any configuration, `kemal-cache`:

- caches `GET` requests only
- uses `context.request.resource` as the GET cache key
- caches successful `2xx` responses only
- stores entries for `10.minutes`
- uses `Kemal::Cache::MemoryStore`
- bypasses requests with `Authorization` or `Cookie`
- skips storing responses with `Set-Cookie`
- skips storing responses with `Cache-Control: no-store`, `no-cache`, or `private`
- bypasses range requests and skips storing partial responses
- skips storing responses with `Vary: *`
- reuses other `Vary` responses only when their request headers match
- skips storing responses larger than `1_048_576` bytes
- skips storing responses that call `flush`
- auto-generates `ETag` and `Last-Modified`
- returns `304 Not Modified` for matching conditional requests

Those defaults are intentionally conservative so the middleware is useful in production without forcing you to hand-audit every route first.

## Installation Notes

`require "kemal-cache"` loads the core middleware and `MemoryStore`.

If you want Redis support, add `redis` to your application and require the Redis entrypoint explicitly:

```yaml
dependencies:
  kemal-cache:
    github: kemalcr/kemal-cache
  redis:
    github: jgaskins/redis
```

```crystal
require "kemal-cache/redis"
```

This keeps the base package lean for applications that only need in-process caching.

## Common Use Cases

### Cache Expensive HTML Pages

```crystal
require "kemal-cache"

use Kemal::Cache::Handler.new

get "/pricing" do
  render "src/views/pricing.ecr"
end
```

### Cache API Responses With A Custom TTL

```crystal
config = Kemal::Cache::Config.new(
  expires_in: 2.minutes
)

use Kemal::Cache::Handler.new(config)

get "/api/products" do
  ProductSerializer.render(ProductQuery.latest)
end
```

### Share Cache Across Multiple App Instances With Redis

```crystal
require "kemal-cache/redis"

store = Kemal::Cache::RedisStore.from_env("REDIS_URL", namespace: "shop-api-cache")
config = Kemal::Cache::Config.new(store: store)

use Kemal::Cache::Handler.new(config)
```

## Configuration

Create a custom `Kemal::Cache::Config` when you want to tune behavior:

```crystal
require "kemal-cache"

config = Kemal::Cache::Config.new(
  expires_in: 2.minutes,
  max_ttl: 10.minutes,
  ttl_resolver: ->(context : HTTP::Server::Context, key : String) { 2.minutes },
  collapse_concurrent_misses: false,
  cacheable_methods: ["GET"],
  cacheable_status_codes: [200, 202],
  max_body_bytes: 128_000,
  cache_streaming: false,
  auto_etag: true,
  auto_last_modified: true,
  conditional_get: true,
  skip_if: ->(context : HTTP::Server::Context) { context.request.path.starts_with?("/admin") },
  should_cache: ->(context : HTTP::Server::Context) { context.response.status_code == 202 }
)

use Kemal::Cache::Handler.new(config)
```

### Cache Keys

By default the GET key is `context.request.resource`, which includes the path and query string. Enabled non-GET methods prefix their keys with the method and a space, such as `POST /articles`.

Responses with `Vary` are checked against the request headers that produced them. A key holds one response at a time. Include commonly used variant headers in a custom key to keep multiple variants hot.

Override it with `key_generator` when you need to change cache granularity:

```crystal
config = Kemal::Cache::Config.new(
  key_generator: ->(context : HTTP::Server::Context) do
    locale = context.request.headers["Accept-Language"]? || "default"
    "#{context.request.resource}:#{locale}"
  end
)
```

### TTL Policies

Response `Cache-Control: max-age` and `s-maxage` can shorten the configured TTL, taking the response's `Age` into account. Requests with `no-cache`, `no-store`, or `max-age=0` bypass the cache.

Use `expires_in` when every cached response should use the same TTL:

```crystal
config = Kemal::Cache::Config.new(
  expires_in: 10.minutes,
  max_ttl: 30.minutes
)
```

Use `ttl_resolver` when the TTL should vary by route or resolved cache key:

```crystal
config = Kemal::Cache::Config.new(
  key_generator: ->(context : HTTP::Server::Context) { context.request.path },
  max_ttl: 5.minutes,
  ttl_resolver: ->(context : HTTP::Server::Context, key : String) do
    case key
    when "/homepage"
      30.seconds
    when "/catalog"
      10.minutes
    else
      context.request.path.starts_with?("/api/") ? 15.seconds : nil
    end
  end
)
```

Returning `nil` falls back to `expires_in`.

When `max_ttl` is set, both `ttl_resolver` results and the `expires_in` fallback are clamped to that maximum.

Invalid TTL behavior is fail-fast:

- `expires_in` must be positive
- `max_ttl`, when set, must be positive
- `ttl_resolver` may return `nil` or a positive TTL
- zero or negative resolved TTL values raise `ArgumentError`

### Cache Stampede Protection

Enable `collapse_concurrent_misses` to coalesce concurrent cache misses for the same resolved key within the current process:

```crystal
config = Kemal::Cache::Config.new(
  collapse_concurrent_misses: true
)
```

For buffered responses, the first request computes and stores the response while other in-flight requests for the same key wait and retry. When the middleware determines that a live response cannot be cached, waiting requests proceed without waiting for the stream to finish. Cacheable streams still share the fill.

This protection is opt-in and process-local. It reduces duplicate origin work inside one app instance, but it does not coordinate across multiple processes or hosts.

### Methods And Status Codes

Opt in to additional HTTP methods:

```crystal
config = Kemal::Cache::Config.new(
  cacheable_methods: ["GET", "POST"]
)
```

Restrict or broaden the status-code policy:

```crystal
config = Kemal::Cache::Config.new(
  cacheable_status_codes: [200, 203, 301]
)
```

Pass `nil` to cache every response status code:

```crystal
config = Kemal::Cache::Config.new(
  cacheable_status_codes: nil
)
```

### Request And Response Filters

Use `skip_if` to bypass both lookup and storage:

```crystal
config = Kemal::Cache::Config.new(
  skip_if: ->(context : HTTP::Server::Context) do
    context.request.query_params["preview"]? == "true"
  end
)
```

Use `should_cache` for the final storage decision after the response is built:

```crystal
config = Kemal::Cache::Config.new(
  should_cache: ->(context : HTTP::Server::Context) do
    context.response.status_code == 202
  end
)
```

Temporarily disable caching without removing the middleware:

```crystal
config = Kemal::Cache::Config.new(enabled: false)
```

### Response Size And Streaming Guards

Adjust the body size limit:

```crystal
config = Kemal::Cache::Config.new(
  max_body_bytes: 128_000
)
```

Disable the body size limit entirely:

```crystal
config = Kemal::Cache::Config.new(
  max_body_bytes: nil
)
```

A response starts streaming when it flushes or exceeds the body limit. Exceeding the limit stops capture. Flushes reach the client with either setting.

Allow storage of completed streams within the body limit:

```crystal
config = Kemal::Cache::Config.new(
  cache_streaming: true
)
```

### HTTP Validators

Automatic validators are added to buffered cacheable responses. A streaming route can set its own validators before its first flush.

Validator support is enabled by default:

```crystal
config = Kemal::Cache::Config.new(
  auto_etag: true,
  auto_last_modified: true,
  conditional_get: true
)
```

If your application already manages validator headers, `kemal-cache` preserves them.

You can disable automatic validators or conditional handling:

```crystal
config = Kemal::Cache::Config.new(
  auto_etag: false,
  auto_last_modified: false,
  conditional_get: false
)
```

## Stores

### `MemoryStore`

`Kemal::Cache::MemoryStore` is the default store.
It is thread-safe and process-local, which makes it a strong fit for development, single-instance deployments, and lightweight production services.

You can also cap the number of retained entries:

```crystal
store = Kemal::Cache::MemoryStore.new(max_entries: 10_000)
config = Kemal::Cache::Config.new(store: store)
```

Writes reclaim expired entries before evicting the oldest live entry. A limit of zero disables retention.

### `RedisStore`

`RedisStore` is intended for shared caching across multiple application instances:

```crystal
require "kemal-cache/redis"

store = Kemal::Cache::RedisStore.new(
  URI.parse("redis://localhost:6379/0"),
  namespace: "my-app-cache"
)

config = Kemal::Cache::Config.new(store: store)
use Kemal::Cache::Handler.new(config)
```

You can also build it from an environment variable:

```crystal
store = Kemal::Cache::RedisStore.from_env("REDIS_URL")
config = Kemal::Cache::Config.new(store: store)
```

`RedisStore#clear` removes namespaced entries using Redis `SCAN`. The built-in Redis client uses a namespace generation to prevent in-flight responses from restoring invalidated entries across instances. Redis TTLs below 1 ms are rounded up to 1 ms.

The isolated Redis key format starts a fresh cache on upgrade. Previous entries expire on their existing TTLs. Restricted Redis ACLs need `EVAL` and access to the new `kemal-cache-v2.*` key pattern along with the ordinary cache commands.

### Custom Stores

Build your own store by inheriting from `Kemal::Cache::Store`:

```crystal
class CustomStore < Kemal::Cache::Store
  def get(key : String) : String?
    # fetch from storage
  end

  def set(key : String, value : String, ttl : Time::Span) : Nil
    # write to storage with ttl
  end

  def delete(key : String) : Nil
    # delete a single key
  end

  def clear : Nil
    # clear the namespace
  end
end
```

Wire it into the config:

```crystal
config = Kemal::Cache::Config.new(store: CustomStore.new)
use Kemal::Cache::Handler.new(config)
```

## Invalidation

Remove a cached entry by exact key:

```crystal
config = Kemal::Cache::Config.new
config.invalidate("/articles?page=2")
```

Use `try_invalidate` when you want a non-raising result:

```crystal
removed = config.try_invalidate("/articles?page=2")
```

Invalidate directly from a request context when the key depends on request data.
This computes the resource key once and removes the GET key and each configured non-GET method's key.
The string overload removes one exact key, such as `POST /articles`.

```crystal
post "/articles/cache/invalidate" do |env|
  config.invalidate(env)
  env.response.status_code = 204
end
```

You can also use the non-raising variant from a request context:

```crystal
post "/articles/cache/invalidate" do |env|
  env.response.status_code = config.try_invalidate(env) ? 204 : 503
end
```

Purge the configured store:

```crystal
config.clear_cache
```

Use `try_clear_cache` when cache backend failures should be handled without raising:

```crystal
cleared = config.try_clear_cache
```

## Observability

Each config instance exposes thread-safe counters:

```crystal
config.stats.hits
config.stats.misses
config.stats.cacheable_requests
config.stats.stores
config.stats.store_errors
config.stats.bypasses
config.stats.not_modified
config.stats.invalidations
config.stats.clears
config.stats.requests
config.stats.hit_ratio
```

Semantics:

- `not_modified` is a subset of `hits`
- `cacheable_requests` is `hits + misses`
- `requests` is `cacheable_requests + bypasses`

You can also subscribe to lifecycle events:

```crystal
config = Kemal::Cache::Config.new(
  on_event: ->(event : Kemal::Cache::Event) do
    Log.info do
      "type=#{event.type} key=#{event.key} path=#{event.path} " \
      "method=#{event.http_method} status=#{event.status_code} detail=#{event.detail}"
    end
  end
)

use Kemal::Cache::Handler.new(config)
```

Available event types:

- `Hit`
- `Miss`
- `Store`
- `StoreError`
- `Bypass`
- `NotModified`
- `Invalidate`
- `Clear`

Common bypass details include `disabled`, `method_not_cacheable`, `skip_if`, `authorization_header`, and `cookie_header`.

## Operational Notes

- `MemoryStore` is process-local, so each app instance keeps its own cache.
- Use `RedisStore` when multiple instances should share cached responses.
- `collapse_concurrent_misses` only collapses misses inside the current process.
- `clear_cache` clears the configured store namespace. Config invalidation discards in-flight fills started before it, including fills for other keys in that store or Redis namespace.
- Custom stores and custom Redis clients get in-flight write protection within a single store object. Shared backends can override the generation operations to coordinate across instances.
- Corrupt cached payloads are discarded automatically and retried as cache misses.
- Store `get`, `set`, and corrupt-payload `delete` errors fail open at the middleware layer and are emitted as `StoreError` events.
- Upstream middleware headers are preserved unless the cached response intentionally replaces the same header name.

## How It Works

On a cache miss, the middleware buffers the response up to the configured limit. A flush or an oversized body starts forwarding bytes to the client. Eligible completed responses are stored with the resolved TTL.

On a cache hit, it restores the cached body, status, and response headers without invoking the rest of the handler chain.

For safer defaults, the middleware bypasses authenticated and cookie-bearing requests and refuses to store responses that explicitly opt out of caching.

## Troubleshooting

**Nothing is cached.** Confirm the request is `GET` (unless you changed `cacheable_methods`), the response status is allowed (`2xx` by default), and the request is not skipped by default rules: `Authorization` or `Cookie` on the request, `Set-Cookie` or restrictive `Cache-Control` / `Vary` on the response. See [Out-Of-The-Box Behavior](#out-of-the-box-behavior).

**Invalidation has no effect.** The string passed to `invalidate` must match the stored cache key — usually `context.request.resource` (path and query). If you use `key_generator`, compute the same key for invalidation.

**Redis errors without broken responses.** Backend failures are fail-open: the request still completes. Monitor `StoreError` in `on_event` and `stats.store_errors` — see [Observability](#observability).

**Redis specs fail locally.** Start Redis and set `REDIS_URL` — see [Development](#development).

## Documentation

Generate HTML API docs from doc comments:

```bash
crystal doc
```

Open `docs/index.html`. In an app that depends on this shard, run `crystal doc` in your project after `shards install` so `kemal-cache` types are included.

## Development

```bash
shards install
crystal spec
crystal tool format --check
```

To run the real Redis integration spec locally, start Redis and set `REDIS_URL`:

```bash
REDIS_URL=redis://localhost:6379/0 crystal spec
```

## License

This project is released under the [MIT License](LICENSE).

## Contributing

1. Fork it (<https://github.com/kemalcr/kemal-cache/fork>)
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create a new Pull Request

## Contributors

- [Serdar Dogruyol](https://github.com/sdogruyol) - Author
