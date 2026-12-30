# BoringCache Philosophy

## Software craft over expensive hardware

Object storage is durable, portable, and affordable, while compilers, task
runners, and container builders expect low-latency cache lookups. BoringCache
bridges that gap in software—with a runner-local CLI proxy, direct
object-storage transfers, content-addressed blobs, content-defined chunk
deduplication, and warm-set preloading—instead of tying your cache to an
expensive runner fleet.

## Share build cache anywhere tools run

A build cache should follow the repository across CI providers, self-hosted
runners, Docker and BuildKit builds, coding-agent sandboxes, and developer
laptops. One `.boringcache.toml` plan combines native remote-cache adapters,
Docker and BuildKit layer or mount caches, and directory archives without
reconfiguring each environment by hand.

## Use the compute you already pay for

Keep your existing runners, Dockerfiles, and developer machines. BoringCache
does not sell compute or lock builds to a proprietary fleet; it moves cached
build state to and from the machines that already run your builds.

## Earn its place on every run

Caching has a real cost: archiving, compression, transfer, extraction, and
startup warmup. Native adapters let each build tool own its own action digests,
cache keys, and correctness checks, while directory archives verify content
digests. Workspace reports and CLI diagnostics record hits, misses, bytes
transferred, and save outcomes so engineers and coding agents can verify what
saved time and stop caching what does not.

## Make the safe path the default path

Pull requests, forks, and coding-agent sandboxes restore shared cache with
read-only credentials by default. Trusted branches and release workflows
publish updates using short-lived OIDC workload identity or scoped save tokens.
Server signatures verify BoringCache custody, and optional customer signatures
verify publisher identity.

## Keep setup simple and understandable

Use each build tool's standard flags, environment variables, and remote-cache
protocols. Document configuration files, credentials, local proxy processes,
and stored workspace data plainly so teams can inspect, tune, or remove
BoringCache cleanly.
