# doze-binaries

> [!IMPORTANT]
> **Archived.** Nothing is built, checked or published here any more, and no fix is coming, security fixes of the
> databases included.

[doze](https://github.com/doze-dev/doze) runs databases as containers now, from each program's own image:

```sh
doze add postgres        # writes the block into doze.hcl; also valkey, kvrocks, mariadb, temporal, mongo
```

```hcl
container "db" {
  image = "postgres:18"
  port  = 5432
  env   = { POSTGRES_PASSWORD = "dev" }

  volume "data" { path = "/var/lib/postgresql" }
}
```

This repository built the engines that doze's database modules ran. Those modules are gone. The
[releases](https://github.com/doze-dev/doze-binaries/releases) stay, unchanged, so that a doze from before that, with
a `doze.lock` that names one of these builds, can still fetch it. Do not use them for anything new.

What follows is how it worked, as it was written then.

## What it was

Prebuilt database-engine binaries for doze: built in CI, published to a rolling GitHub release, and consumed by doze
as a binary **mirror**. No third-party repackagers: doze controlled the whole chain.

**Engines & platforms**

| Engine | What we ship | How it's produced |
|---|---|---|
| **PostgreSQL** | every minor of majors 14–18 | built from source (`git.postgresql.org`) |
| **Valkey** | every stable release from 8.0 | built from source (no upstream binaries) |
| **Kvrocks** | every stable 2.x from 2.1 | built from source (RocksDB-backed; the slow one) |
| **FerretDB** | 2.7.0 (gateway↔documentdb pairing gates a back-catalog) | compiled from source (pure Go) |
| **DocumentDB** | the extension release the ferret module pins | Postgres 18 + Microsoft's extension chain, from source |
| **MariaDB** | every GA patch of the 11.4/11.8/12.x lines | built from source (earlier releases repackaged upstream's tarball on x86_64 — see [plugin parity](#the-mariadb-back-catalog-ships-different-auth-plugins-per-architecture)) |
| **Temporal** | every stable CLI release from 1.0 | compiled from source (pure Go) |

The authoritative list is [`versions.yaml`](versions.yaml) — exact versions are
**pinned explicitly** there, nothing is auto-resolved, so a release builds
precisely what's listed and every change is a reviewable diff. (The table above
is policy prose; when it disagrees with the catalog, the catalog is right.)

Targets (3 triples, all on native runners — no cross-compilation/emulation;
Intel macOS is not supported):

| Triple | Runner |
|---|---|
| `x86_64-unknown-linux-gnu` | `ubuntu-22.04` |
| `aarch64-unknown-linux-gnu` | `ubuntu-22.04-arm` |
| `aarch64-apple-darwin` | `macos-14` |

> **glibc floor.** Linux binaries link the system glibc dynamically, so they
> require a glibc at least as new as the build runner's (Ubuntu 22.04 → glibc
> 2.35). All other non-system libraries are bundled and the rpath is rewritten to
> `$ORIGIN/../lib`, so the trees are otherwise relocatable. macOS builds bundle
> their Homebrew dylibs and are ad-hoc codesigned. Linux binaries are stripped
> of debug info (`--strip-debug`, so `.symtab` survives and crash backtraces
> still name functions) and the Go engines build with `-s -w`; upstream build
> types vary and several default to shipping DWARF, which had made kvrocks
> 513MB where 481MB of it was `.debug_*`.

## Layout

```
versions.yaml              the cumulative catalog: engines, versions, triples
cmd/dzb/                   Go tool for the data work (no drift with doze's schema):
  catalog.go                 versions.yaml types + `engines`/`latest` subcommands
  plan.go                    catalog minus published index -> CI build matrix
  manifest.go                dist/*.tar.gz -> index.yaml (per-engine manifest)
scripts/                   shell, for orchestrating CLIs:
  package.sh                 tar.gz + .sha256 a staged install dir
  smoke.sh                   publish gate: boot + exercise every archive
  parity.sh                  publish gate: a version's triples must match
  parity-waivers.txt         divergences that shipped before that gate existed
  bundle-linux-deps.sh       copy non-system .so + patchelf rpath
  bundle-macos-deps.sh       install_name_tool relocation + ad-hoc codesign
recipes/<engine>/build.sh  build one (version, triple) into an archive
                           (documentdb splits its build across several files)
.github/workflows/
  release.yml                push/dispatch -> one build-engine call per engine
  build-engine.yml           reusable: plan -> build matrix -> publish (per engine)
  verify.yml                 re-smoke every PUBLISHED artifact (was weekly)
  ci.yml                     PR checks: dzb tests, shell lint, one recipe build
```

The split is deliberate: shell orchestrates CLI tools (`tar`, `patchelf`,
`configure && make`, …), where it's the right tool; the Go `dzb` tool owns the
*data work* — version resolution and the manifest schema — where types and tests
pay off. The manifest format intentionally mirrors doze's own
`internal/binaries`, and the plan is to fold `dzb manifest` into doze's
`mirror-index` command so there is a single definition shared by producer and
consumer.

Archive naming: `<engine>-<full>-<triple>.tar.gz` (PostgreSQL keeps the
`postgresql-` prefix and a three-part version for doze compatibility).

## The manifest

Each engine has its own rolling release (tag = the engine name), and `dzb
manifest` emits that engine's `index.yaml`, served alongside its archives. It
nests doze's `{versions, artifacts}` shape under the engine key:

```yaml
engines:
  postgres:
    versions:
      "16": 16.9.0
    artifacts:
      16.9.0:
        x86_64-unknown-linux-gnu:
          url: https://.../postgresql-16.9.0-x86_64-unknown-linux-gnu.tar.gz
          sha256: "..."
```

(The schema is multi-engine so a combined manifest also validates, but each
release ships only its own engine's slice.)

## Using it from doze

doze resolves each engine from its own release base — `…/releases/download/<engine>`
— by default, so no configuration is needed. To point at a fork or internal
mirror, override per engine (used as-is) or globally (the engine name is
appended):

```sh
export DOZE_POSTGRES_MIRROR=https://github.com/you/doze-binaries/releases/download/postgres
export DOZE_MIRROR=https://bin.mycorp.dev        # ...mycorp.dev/postgres, /valkey, ...
```

doze resolves a major version through `index.yaml`, downloads the per-triple
archive, verifies its SHA-256, and records the pin in `doze.lock`.

## Releasing (no longer done)

Run the **release** workflow — manual dispatch, or automatically when
`versions.yaml`, `recipes/`, `scripts/`, or `cmd/` change on `main`.

To publish new versions, **add** entries to `versions.yaml` and push. A release
builds only the entries not already published, merges them into the engine's
`index.yaml`, and appends the new archives to that engine's rolling release.

To **recreate** an already-published artifact (e.g. a bad build), dispatch the
release workflow with the `rebuild` input — `16.14.0` for every triple of that
version, or `16.14.0:aarch64-apple-darwin` for one. This is the only way to
overwrite a published artifact; note it changes the checksum, so any `doze.lock`
pinned to the old build must be re-resolved.

### Append-only & immutable (why old versions keep working)

A binaries mirror is only useful if `doze.lock` files keep resolving years later,
so publishing is strictly **append-only**:

- **Never rebuilt.** `dzb plan` skips any `(engine, version, triple)` already in
  the published `index.yaml` (unless explicitly forced via the `rebuild` input).
  Builds aren't bit-reproducible, so rebuilding changes a checksum and breaks
  every lockfile that pinned it — we never do it implicitly.
- **Never dropped.** `dzb manifest` *merges* new archives into the existing
  published manifest; removing a line from `versions.yaml` does **not** remove
  the published binary (so don't expect it to — the catalog only grows).
- **Never deleted.** Only `index.yaml` is overwritten on publish; existing
  version archives are left untouched.

Because archive URLs are deterministic (`<base>/<engine>-<full>-<triple>.tar.gz`),
doze can re-fetch any locked version directly and verify it against the lock's
checksum — independent of the manifest. `index.yaml` is for *discovery* and
resolving a bare major; a pinned version installs as long as its frozen archive
exists, which is forever.

## Verification

### Same tree on every triple

A version must ship the *same* tree on every architecture. If it doesn't, a
working config becomes an arch-dependent failure — the engine starts on your
laptop and refuses to start in production, with an error that points at your
config rather than at the binary. `scripts/parity.sh` diffs `bin/`, `share/` and
`lib/plugin/` across a version's triples and enforces that:

- **PR (`ci.yml`)** — the trees a recipe change just built on Linux and macOS
  are diffed against each other. No waivers.
- **Release (`build-engine.yml`)** — every freshly built archive is diffed
  before anything is uploaded. No waivers: a published archive is immutable, so
  this is the last moment a divergence can be stopped.
- **Weekly (`verify.yml`)** — the whole published catalog, reusing the listings
  the verify sweep already downloads. Divergences that shipped before the gate
  existed are declared in [`scripts/parity-waivers.txt`](scripts/parity-waivers.txt);
  anything else fails.

Bundled system libraries (the flat files in `lib/`) are excluded — those
genuinely differ per OS, and smoke's relocation check already proves each one
resolves.

#### PostgreSQL sorts differently on macOS than on Linux

The parity gate compares *which files* ship, and deliberately ignores the
bundled system libraries in `lib/` — those legitimately differ per OS. That
leaves one real cross-platform difference it cannot see:

| | x86_64 Linux | aarch64 Linux | aarch64 macOS |
|---|---|---|---|
| bundled ICU | **70** | **70** | **78.3** |

True for every major, 14 through 18. ICU decides how text sorts, so for the
same doze-pinned postgres version:

- `ORDER BY x COLLATE "en-x-icu"` can return a **different row order** on macOS
  than on Linux.
- Moving a data directory or physical backup between the two triggers
  PostgreSQL's collation-version-mismatch warning, and indexes on ICU-collated
  columns may be silently mis-sorted until `REINDEX`.

Scope: doze provisions clusters with `--locale=C` under the **libc** provider,
so ICU is not the default collation — this only bites if you explicitly use
`*-x-icu` collations or an ICU-provider database.

The macOS side is now pinned (`icu4c@78`, which is what every published archive
already links) so it can no longer drift build-to-build. Closing the gap
entirely is not possible through Homebrew — its oldest versioned formula is
`icu4c@75` against Linux's 70 — and would mean building ICU from a pinned
source tarball on both platforms. MariaDB is unaffected: it bundles no ICU on
any triple and carries its own collation data.

#### The MariaDB back-catalog ships different auth plugins per architecture

**Permanent for the 21 versions listed in
[`scripts/parity-waivers.txt`](scripts/parity-waivers.txt)** — every 11.4.x and
11.8.x, plus 12.0.2, 12.1.2 and 12.2.2. Until the recipe was unified, x86_64
Linux repackaged upstream's generic binary tarball while the other triples built
from source, and the two are not the same tree. Published archives are immutable
— consumers pin their checksums — so these can only be documented:

| `lib/plugin/…` | server plugin | x86_64 Linux | aarch64 Linux | aarch64 macOS |
|---|---|---|---|---|
| `auth_parsec.so` | `parsec` | **missing** | yes | yes |
| `auth_mysql_sha2.so` | `caching_sha2_password` | **missing** | yes | yes |
| `sha256_password.so` | `sha256_password` | **missing** | yes | yes |
| `auth_pam.so`, `auth_pam_v1.so` | `pam` | yes | **missing** | yes |
| `auth_gssapi.so` | `gssapi` | yes | **missing** | yes |
| `hashicorp_key_management.so` | — | yes | **missing** | yes |
| `provider_lzo.so` | — | yes | **missing** | yes |

So on those versions a `settings = { plugin_load_add = "auth_parsec" }` works on
arm64 and fails on x86_64 — MariaDB packages PARSEC's server half separately and
it is simply not in the tarball.

The trap is what sits next to it. Upstream's tarball *does* ship a `parsec.so`,
and the server plugin is *named* `parsec`, so reaching for that one looks
reasonable — but it is the **client** plugin: it exports
`_mysql_client_plugin_declaration_`, not `_mysql_plugin_interface_version_`.
Loading it server-side fails with *"Can't find symbol
`_mysql_plugin_interface_version_`"*, which reads like a corrupt plugin rather
than an absent one. The two files are not interchangeable.

Every MariaDB version published after those builds from source on all three
triples and carries the full set. If you need one of these plugins, move to a
release that isn't in the waiver file.

### The version gate

Every archive must contain the version its **name** claims. `smoke.sh` derives
the version from the archive filename and asserts the binary reports it.

This is not theoretical bookkeeping: temporal 1.6.0 through 1.8.0 all shipped
reporting `0.0.0-DEV`. The recipe stamped `-X <pkg>.Version=$version`, upstream
moved that package to `internal/`, and `go build -X` ignores an unknown symbol
in complete silence — no warning, no error, exit 0. The binaries built, booted,
served traffic and lied about what they were. Every gate passed, because nothing
compared the label to the contents.

### The smoke gate

Every artifact passes `scripts/smoke.sh` before it publishes: extraction to a
throwaway path, a relocation check on every bundled library, then a real boot
and real operations (postgres boots and runs role/database/schema DDL plus
`CREATE EXTENSION` for everything the archive ships; valkey and kvrocks answer
commands; mariadbd initializes and serves a query; temporal's dev server comes
up). The weekly **verify** workflow re-runs the *current* gate against every
already-published artifact — published archives are immutable, so this is how
the back-catalog gets re-examined when the gate deepens or runner images drift.
