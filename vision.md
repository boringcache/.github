# BoringCache Vision

BoringCache exists so software teams get more out of the machines they already
have.

Most build time is repeated work: downloading the same packages, compiling the
same crates and objects, running the same tasks, and rebuilding the same
container layers whenever a fresh runner, container, or worktree starts without
the state another machine already produced. BoringCache shares compatible build
results across CI providers, Docker and BuildKit builders, coding-agent
sandboxes, and local developer machines while builds stay on your own runners
and hardware.

BoringCache does not replace your build tools or lock you into a hosted runner
fleet. Keeping cache data in commodity object storage makes it affordable,
durable, and portable; software engineering closes the speed gap:

- **Runner-local native tool serving**: the CLI runs a localhost proxy for
  remote-cache protocols that Cargo, sccache, ccache, Go, Gradle, Maven, Bazel,
  Turborepo, Nx, moon, Pants, Buck2, sbt, Xcode, Nix, BuildKit, and
  `actions/cache` already speak.
- **Direct object-storage transfers**: cached bytes move directly between the
  build machine and BoringCache-managed or customer-owned (BYOC) object
  storage, without routing payloads through the control plane.
- **Content-addressed and chunked reuse**: identical blobs are stored once per
  workspace, and content-defined chunking uploads and restores only modified
  chunks for large directories.
- **Warm-set preloading and fast transfers**: known working sets preload ahead
  of tool reads so builds do not stall waiting on sequential object-store
  lookups.
- **Simple, shared repository setup**: `boringcache onboard` writes one
  `.boringcache.toml` plan used identically on laptops, in CI through
  `boringcache/one`, inside Docker builds, and by coding agents using embedded
  CLI skills (`boringcache skills install`).
- **Evidence-driven caching**: sessions record cache hits, misses, bytes
  transferred, and save results so teams can verify what actually saved build
  time and skip caches that do not pay off.
- **Separated read and write trust**: pull requests and coding-agent sandboxes
  stay restore-only by default while trusted jobs publish updates using
  short-lived OIDC workload identity or scoped tokens, backed by server custody
  verification and optional customer publisher signatures.
