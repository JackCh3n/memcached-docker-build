# Contributing to memcached-docker-build

Thanks for taking the time to contribute! 🎉

## Development workflow

1. **Fork** the repository and create a feature branch:
   ```bash
   git checkout -b feat/your-feature
   ```
2. **Make your changes** — keep them focused and well-documented.
3. **Syntax-check** shell scripts:
   ```bash
   bash -n build-memcached.sh
   bash -n build.sh
   bash -n build-native.sh
   bash -n install.sh
   ```
4. **Test the build locally** if you have Docker:
   ```bash
   ./build.sh image
   ./build.sh build 1.6.47
   ```
5. **Commit** with a clear message and open a **Pull Request**.

## Versioning conventions

Unlike `redis-docker-build` (which keeps one branch per Redis major line), memcached's
build system is stable across the 1.5/1.6 lines, so **this repo keeps a single `main`
branch** and supports the whole 1.5.x / 1.6.x range via the version parameter.

| Trigger | Builds | Release |
|---|---|---|
| push to `main` / `master` | default version (`1.6.47`), both arches | `latest` (rolling) |
| tag `vMemcached-x.y.z` | that version only | tag-named release (frozen) |
| manual dispatch | any version / libevent mode / arch | `vMemcached-{version}` |

When bumping the default version, update **all** of:
`build.sh`, `build-native.sh`, `.github/workflows/build.yml`, `.cnb.yml`, `README.md`.

## memcached build system notes

memcached uses **autotools**, not a hand-written Makefile like Redis:

- The release tarball ships a pre-generated `configure` / `Makefile.in`. If we ever fall back
  to a GitHub source archive (which has neither), `build-memcached.sh` runs `./autogen.sh`,
  which is why the image also installs `autoconf automake libtool`.
- **Never use a bare `make`.** `Makefile.am` declares
  `noinst_PROGRAMS = memcached-debug sizes testapp timedrun`, so a bare `make` compiles the
  entire source tree a second time for `memcached-debug`. Build only the release binary:
  `make -j"$JOBS" memcached`.
- **Do not use `make install` either** — automake's `install-am` depends on `all-am`, which
  drags in those same `noinst_PROGRAMS`. `build-memcached.sh` collects the three artifacts it
  needs (`memcached`, `doc/memcached.1`, `scripts/memcached-tool`) directly from the build tree.

## libevent must stay statically linked

This is the single most important design decision in this repo:

- memcached's **only** external dependency is libevent, and the source tree does **not** vendor it.
- EL7 provides libevent 2.0.21, so a naive build links `libevent-2.0.so.5`.
- Kylin V10 SP3 / openEuler / UOS ship libevent 2.1.x (`libevent-2.1.so.6`) — or no libevent at all.
  Shipping the EL7 binary there fails with a missing `libevent-2.0.so.5`.

Therefore the Dockerfile builds libevent from source into `/opt/libevent` with
`--disable-shared --enable-static --with-pic` and `build-memcached.sh` configures memcached with
`--with-libevent=/opt/libevent`, so `-levent` can only resolve to the static archive.

- `--with-pic` is **required**: EL7's toolchain builds PIE executables by default, and a non-PIC
  static archive fails to link with `R_X86_64_32S` / `ADR_PREL_PG_HI21` relocation errors.
- `build-memcached.sh` appends `-levent_pthreads -lpthread` *after* `-levent` (static linking is
  order-sensitive: later libraries satisfy earlier undefined symbols).
- The artifact must keep shipping `LICENSE.libevent.txt`; statically linking BSD-3-Clause code
  into a distributed binary requires carrying its license text.
- `--libevent system` exists as an escape hatch, but the resulting artifact needs libevent 2.x on
  the target host. Keep the default `auto` → static behaviour.

### Pinned version: 2.1.13-stable

`LIBEVENT_VERSION` in the Dockerfile defaults to `2.1.13-stable` (2026-07-01). 2.1.12-stable is from
2020; 2.1.13 carries several upstream security fixes (evhttp smuggling, evtag/evrpc OOB read and
integer overflow, evdns OOB write, `evbuffer_add_reference` dangling pointer).

**Those CVEs are not reachable from our binary** — verified by code search: memcached 1.6.47
references none of `evhttp`/`evdns`/`evtag`/`evrpc` and never calls `evbuffer_add_reference`.
The bump is about not shipping a statically-linked library with known CVEs (scanners/SBOM flag it)
and staying current, not about an exploitable path.

When bumping further, check the configure flags first — **2.1.13 removed `--disable-benchmark`**.
autoconf only *warns* about unknown options, so a stale flag silently compiles the bench programs
instead of failing. Verify with `./configure --help | grep -oE '\-\-(disable\|enable)-[a-z0-9-]+'`
before editing the Dockerfile. Also confirm `libevent.a` and `libevent_pthreads.a` are still
produced (`grep -E 'lib_LTLIBRARIES|libevent_pthreads_la_SOURCES' Makefile.am`) — both are
required by `build-memcached.sh`.

## TLS is native-build-only

memcached's `configure.ac` hard-asserts `OPENSSL_VERSION_NUMBER >= 0x10101000L` (OpenSSL ≥ 1.1.0)
for `--enable-tls`. EL7 only has OpenSSL 1.0.2k, so **CI/container TLS builds are impossible**.
`build-memcached.sh` refuses `--tls yes` when OpenSSL < 1.1.0 with an actionable error, and the
GitHub workflow fails fast for the same reason. TLS must be built on the target host with
`build-native.sh <version> system yes`. Do not weaken these guards — silently producing a
TLS-less or unloadable binary is worse than a clear failure.

## Installer (`install.sh`) notes

- The installer is **strictly offline**: no network calls, no `curl`/`wget` dependency.
- Keep it **bash 4.2** compatible (CentOS 7) — no `mapfile`, no `${var,,}`, no associative arrays.
- Version gating order (must stay this way):
  not installed → install; pkg > installed → update; pkg == installed → skip; pkg < installed →
  **refuse** unless `--force`.
- Back up old binaries (`/var/backups/memcached-<timestamp>/`) before overwriting.
- **memcached has no config file.** Its parameters live in `/etc/sysconfig/memcached`
  (`EnvironmentFile` for the unit). Never overwrite an existing one — it holds the operator's
  `-l` / `-m` tuning. The installer only adjusts the `USER=` line to match `--user`.
- The unit template contains a `@BIN_DIR@` placeholder which the installer substitutes with the
  real install prefix, so `--prefix` works. If you add assets, keep that substitution in mind.
- memcached refuses to run as root without `-u`; the user is created by the installer and the
  sysconfig `USER=` value must always name an existing account. Note that
  `--static yes` (fully static) is *not* the default for this reason: a static glibc can break
  `getpwnam`/NSS lookups on hosts whose glibc differs from the build host.
- Detect the package by **content** (`memcached` + `BUILD-INFO.txt`), not by the presence of the
  exec bit — some filesystems lose it, and `install -m 0755` fixes it anyway.

## Windows: cmd `.bat` only — no PowerShell, and mind the encoding

memcached has **no upstream Windows support** (no Windows build files; `fork`/`setsid`,
`pthread_create`, `sys/un.h`, `getpwnam` in the core), so **do not add an MSVC / Cygwin / MinGW
build path** to this repo. It cannot be verified in CI, and shipping an unverifiable binary is
worse than declaring it unsupported. Windows users are served by running the existing Linux
artifacts under WSL2 or Docker — see `windows/README.md`.

Three hard rules for the Windows helpers:

1. **No PowerShell.** The Windows entry point is `windows/memcached-wsl.bat` — plain `cmd`
   builtins plus `wsl.exe`. Do not reintroduce a `.ps1`; keep the download/JSON parsing inside
   `wsl-install.sh` (runs in WSL, where bash/curl/grep/sed exist) rather than in the `.bat`.
2. **`.bat` uses git `working-tree-encoding` to carry two encodings.** `.gitattributes` pins
   `*.bat text eol=crlf working-tree-encoding=GBK`: the **repository blob is UTF-8** (so GitHub /
   CNB web view, VS Code and grep render it correctly), while the **Windows working tree is GBK**
   (so `cmd` with code page 936 displays Chinese properly). After editing a `.bat`, run
   `git add --renormalize windows/` so the blob is re-encoded to UTF-8.

   Two approaches are known **not** to work — do not reintroduce them:
   - **UTF-8 + BOM**: `cmd` does not accept a UTF-8 BOM in `.bat`; it treats the BOM as part of the
     first command (`'ï»¿@echo' is not recognized`).
   - **UTF-8 + `chcp 65001` inside the batch file**: `cmd` reads batch files in blocks, so switching
     the code page mid-file makes it continue at an offset computed under the old code page — lines
     get truncated and comment fragments are executed as commands (and stray files get created).
3. `windows/` is copied into every package by all three packagers, like `assets/` — keep that in
   sync. `wsl-install.sh` deliberately re-implements the protocol probe (subshell-isolated
   `/dev/tcp`, CR stripping); if you change that pattern in `build-memcached.sh`, change it here
   too. When adding a `.bat`, verify it actually runs:
   `cmd //d //c "<abs-path>\memcached-wsl.bat --help"` (use `//c` or `MSYS_NO_PATHCONV=1` from
   Git Bash, otherwise MSYS mangles the argument).

## Versioning: `VERSION` is the single source

`VERSION` holds the project version; `install.sh` (`SCRIPT_VERSION`), the CI pipelines and the
Releases all derive from it. Increment rules: start at `1.0`; `+0.0.1` per commit; `+0.1` for a
vulnerability fix; `+1` for a big change/rewrite. When you bump it:

- update `VERSION` **and** the version tables in `README.md` (Chinese + English);
- CI reads `VERSION` on every `main` push: if `v<version>` does not exist yet it tags, publishes
  the Release and pushes multi-arch images; otherwise it only builds (verification). So bumping
  the version is what "ships" a release — don't expect a push without a bump to publish anything.
- GitHub creates the tag (with `GITHUB_TOKEN`, which does not re-trigger workflows, and the tag
  name `v1.2.3` does not match the `vMemcached-*` trigger either). **CNB deliberately never pushes
  a git tag** — CNB documents no "CI pushes don't recurse" guarantee, so it only publishes
  artifacts and images.

## CI notes

- GitHub Actions and CNB pipelines must stay in sync for the **default version** — change both
  together. Both produce **x86_64 + aarch64**.
- **CNB is a two-pipeline setup.** `runner` (tags/cpus) can only be set at the **pipeline** level,
  so `.cnb.yml` defines two parallel pipelines per trigger (`cnb:arch:amd64` +
  `cnb:arch:arm64:v8`) that **share one stage list** via a YAML anchor. aarch64 uses CNB's native
  ARM nodes — no QEMU.
- **Publishing must stay idempotent and race-safe.** Both arch pipelines publish into the *same*
  release, so `ensure-release` does GET-then-create, tolerates `409/422` (the other pipeline won
  the race) and PATCHes an existing release instead of recreating it. Upload only globs the local
  `dist/`, so the two arches never overwrite each other.
- CNB API calls need `Accept: application/vnd.cnb.api+json` on GET/POST/PATCH (Content-Type alone
  returns 406). Do not introduce raw `\n` inside a JSON body — escape it (see `ensure-release`).
- The GitHub release job requires `contents: write`; CNB needs `CNB_TOKEN` (already in the env).
- The tarballs must stay **self-contained**: the packaging step copies `install.sh`,
  `assets/memcached.service`, `assets/memcached.sysconfig` and `LICENSE` into each `dist/<pkg>/`
  before `tar`. If you add a new asset file, add it to all three packagers (`.cnb.yml`,
  `build.yml`, `build.sh`).
- Release titles must be **English**; notes use `--notes-file` (a plain `\n` passed to `--notes`
  is treated literally).
- The in-container smoke test (`version` handshake + `set`/`get` round-trip) must pass; a failing
  smoke test fails the build on purpose. It talks to memcached over bash's built-in `/dev/tcp`, so
  no `nc`/`telnet` dependency is needed.

### Docker images (multi-arch)

Both platforms also publish a **runtime** image (not the EL7 builder image):

- `docker/Dockerfile` + `docker/entrypoint.sh`. The base image **must stay glibc-based**
  (debian/ubuntu/centos) — the artifact is glibc-linked, so `alpine` (musl) cannot run it.
- GitHub: each matrix job pushes `ghcr.io/<owner>/memcached:<version>-<amd64|arm64>`, then the
  release job runs `docker buildx imagetools create` to combine them into `:<version>` + `:latest`.
  Needs `permissions: packages: write` and `docker/login-action` against ghcr.io.
- CNB: `services: - docker` at the **pipeline** level (like `runner`, it is not allowed on a
  stage) starts dind and **auto-logs-in to CNB's own registry** `${CNB_DOCKER_REGISTRY}` — no
  credentials involved. Each pipeline pushes its arch tag; the `docker-manifest` stage synthesises
  the multi-arch tag only when both arch tags exist (`imagetools create` is idempotent, so both
  pipelines racing is harmless).
- Image publishing is gated on `VERSION_CHANGED`, same as the Release. If you add a stage that
  publishes, give it the same guard so a no-bump push stays verify-only.

### Rolling Release hygiene

`latest` must contain **only the current version's two tarballs**. Both platforms delete stale
attachments before uploading:

- GitHub: `delete_stale_assets` in `build.yml` calls the REST API directly (list release assets →
  delete any name not in `$FILES`). The previous `gh release view --json assets -q ...` loop
  silently deleted nothing — assets from 1.6.45 lingered in `latest` after the 1.6.47 release —
  so don't go back to `gh -q` for this; the REST version prints each deleted id.
- CNB: the `cleanup-stale-attachments` stage calls
  `DELETE /{slug}/-/releases/{release_id}/assets/{asset_id}` (requires `repo-release:rw`, which
  `CNB_TOKEN` has) for every attachment whose name is not `memcached-<version>-{x86_64,aarch64}.tar.gz`.
  `cnbcool/attachments` only uploads, it never prunes.
- `STABLE_TAG_BUILD` (`vMemcached-*` tag builds) must publish the Release but **must not** push
  versioned images — image tags use the project version, which a tag build must not overwrite.

## Architecture notes

- `Dockerfile` serves **both** architectures via `--build-arg BASE_IMAGE`:
  - x86_64 → `centos:7.6.1810` (vault path `7.6.1810`)
  - aarch64 → `arm64v8/centos:7` (vault path `altarch/7`)
  The `VAULT_PREFIX` build arg is auto-derived when left empty.
- CentOS 7 is EOL; `vault.centos.org` is unreachable from many networks. Use a domestic
  archive mirror (`OS_MIRROR`) rather than hardcoding vault.centos.org.
- The devtoolset repo **must** point at the CDN host `buildlogs.cdn.centos.org`, not the origin
  `buildlogs.centos.org`. The origin 302-redirects RPM requests to the CDN, and CentOS 7's yum
  does not follow 302 → `HTTP Error 302 - Found` / `No more mirrors to try`. The redirect is
  intermittent, which makes this a hard-to-reproduce failure.
- memcached itself compiles fine with EL7's stock GCC 4.8.5 (it only needs `__sync_*` builtins,
  not C11 atomics). devtoolset-10 is used for consistency with `redis-docker-build` and for
  noticeably better aarch64 (Kunpeng 920) code generation. Artifacts still only require glibc 2.17.

## Reporting issues

Open an issue with:
- Target environment (`uname -m`, `cat /etc/os-release` or `cat /etc/.productinfo`, `getconf PAGESIZE`)
- Whether the target host has libevent installed (`ldd $(command -v memcached)`)
- The exact command that failed
- Full error output (log snippet), plus `dist/*/BUILD-INFO.txt` if the artifact was produced

Thank you for helping make this project better!
