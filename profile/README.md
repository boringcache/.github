# BoringCache

BoringCache is a shared build cache for CI runners, Docker and BuildKit builds,
coding-agent sandboxes, and local development. Keep your existing machines and
build tools while reusing dependency downloads, compiler results, task outputs,
container layers, and content-chunked directory archives across builds.

## Install and connect a repository

```bash
curl -sSL https://install.boringcache.com/install.sh | sh
cd your-project
boringcache onboard
```

`boringcache onboard` connects a workspace and writes `.boringcache.toml` so
local shells, coding agents, Docker builds, and CI share one cache plan. In
GitHub Actions, `boringcache/one` runs native tool adapters, Docker and
BuildKit caching, and archive profiles from that same plan. Coding agents can
install BoringCache skills directly from the CLI with
`boringcache skills install`.

Pull requests and coding-agent sandboxes stay restore-only by default while
trusted jobs publish updates.

[Get started](https://boringcache.com/docs) ·
[Installation guide](https://boringcache.com/docs/installation) ·
[Supported tools](https://boringcache.com/docs/adapters) ·
[GitHub Actions](https://boringcache.com/docs/github-actions)

## Build results

The [benchmarks](https://boringcache.com/benchmarks) publish measured workloads,
comparison conditions, and links to the public runs. The
[demo](https://boringcache.com/demo) shows recorded builds and workspace
reports.

## Repositories

- [`cli`](https://github.com/boringcache/cli) — CLI downloads and installation
- [`one`](https://github.com/boringcache/one) — GitHub Action for shared build caching
- [`buildkit`](https://github.com/boringcache/buildkit) — signed managed BuildKit image
- [`benchmarks`](https://github.com/boringcache/benchmarks) — public benchmark index and checks
- [`ruby`](https://github.com/boringcache/ruby) — prebuilt Ruby distributions
- [`builder`](https://github.com/boringcache/builder) — application builds with Dagger, Ruby, and Mise

[Documentation](https://boringcache.com/docs) ·
[Pricing](https://boringcache.com/pricing) ·
[Support](mailto:support@boringcache.com) ·
[Security](https://boringcache.com/security) ·
[boringcache.com](https://boringcache.com)
