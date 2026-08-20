# Build and Release

Source: [`docs/build-and-release/`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/tree/main/docs/build-and-release).

粵語摘要：安裝程式冇簽署（unsigned）,Windows 會彈出「未知發行者」警告,呢個係項目政策,唔係漏咗嘢。

## Verified baseline

The verified published baseline is
[`v0.2.55`](https://github.com/Ding-Ding-Projects/material-cookie-clicker/releases/tag/v0.2.55)
at commit `a98e38c07423a7cfb4cb3190412884a404a7245e`, published 2026-08-19. It is a non-draft
release containing an unsigned Squirrel.Windows `MaterialCookieClicker-Setup.exe`, `RELEASES`, a
full `.nupkg`, `release-changelog.json`, icon evidence, committed line-count evidence, and a
dim-sum code-name link. The Release, CI, and Pages workflows completed successfully for it.

## Unsigned installer policy

**Code signing is permanently prohibited for this project.** Windows releases ship unsigned
Squirrel.Windows assets — `Setup.exe`, `RELEASES`, and a full `.nupkg` (plus deltas when produced).
Installing therefore triggers an unknown-publisher/SmartScreen warning; the project's own
documentation states this plainly rather than hiding it. Packaging keeps `forceCodeSigning`,
`signExecutable`, and related signer controls explicitly `false`; no certificate discovery or
signer invocation is permitted anywhere in the pipeline. Squirrel's public icon URL is pinned to an
immutable commit whose bytes match the generated release icon — never a moving branch, `latest`, or
a superseded logo commit. A signer attempt, a missing Squirrel asset, a wrong package version, a
stale artifact, or a setup executable that is not `NotSigned` blocks publication outright.

## One-click build scripts

The repository root carries three scripts, each supporting `/s`, `--silent`, and `SILENT=1` for
unattended use, using user/project-scoped caches (no elevation required), exiting non-zero on real
failure, and reporting exact phases, paths, duration, artifact path, size, and SHA-256 hash:

1. **`download-dependencies.bat`** — obtains every pinned build/runtime requirement from canonical
   upstream sources.
2. **`build.bat`** — builds the runnable app from a bare checkout and optionally launches it.
3. **`build-installer.bat`** — produces and verifies the same unsigned installer CI publishes
   (without publishing it), asserting the artifact actually exists, is the expected size and shape,
   and reporting its SHA-256 so it can be compared against a released digest.

## Dependency bootstrap

The root dependency fetcher resolves every declared build/run/test dependency from canonical
sources (never ad-hoc mirrors), pins exact versions and digests, reuses verified warm caches, and
operates without administrator elevation wherever a user-scoped install route exists. Partial
installs, missing package modules, warm-tree residue from a prior build, and undeclared
parent-directory `node_modules` are all treated as failures rather than silent successes —
post-install assertions verify the actual expected files exist rather than trusting exit codes
alone.

## CI, Pages, and release workflow

Every branch push and every manual dispatch of the Release workflow packages one uniquely tagged
release. The build-only CI workflow deliberately has no manual-dispatch route, so a manual release
request cannot accidentally produce a build with no corresponding release. A non-`main` release is
published without replacing the stable `latest` release pointer; a `main` release becomes latest.

**By standing project policy, GitHub Actions runs no tests and no lint** — nothing in CI gates
publication on a test or lint verdict; checking happens locally before a push (see
[Testing and Evidence](Testing-and-Evidence)). A release stays a draft while every binary and
metadata asset uploads through its numeric release ID; the workflow verifies the exact asset-name
set, uploaded state, non-zero size, and SHA-256 digest of each before one final API mutation writes
the completed notes and publishes the release. All later operations in the workflow are read-only
verification. A separate Pages workflow publishes the static documentation site.

Every release also carries UTC workflow timing (start, completion, duration), release icon
integrity evidence, a dim-sum code-name link into the public `Ding-Ding-Projects/dim-sum-photos`
catalog when it is reachable, and committed source line-count evidence for that exact tagged
commit.

## Automatic updates

Installed copies check the unsigned Squirrel feed on startup and on a bounded background schedule,
download without blocking gameplay, then show a persistent, non-blocking ready notice naming the
version, release notes link, the unsigned-artifact warning, and `Restart`/`Later` actions. The feed
is HTTPS and enabled by default. Offline states, invalid metadata or hash, corrupt assets,
cancellation, rollback, and unsaved-work protection must all remain visible and recoverable — no
spinner may imply success it has not achieved. Implemented in `src/main/update-service.ts` and
`src/renderer/components/UpdateNotice.tsx`, tested by `tests/game/updates.test.ts`, captured at
`captures/app/update-notice.png`. Recorded as *implemented; evidence pending* — the notice-rendering
capture exists but complete failure-state captures do not.

## Release icon integrity

The shipped application mark has exactly one committed SVG master
(`assets/material-cookie-clicker-logo-master.svg`, an accessible 512×512 local SVG with bounded
seven-chip geometry and no scripts, embedded documents, external references, doctypes, or
entities) and one deterministic generator (`scripts/generate-app-icon.mjs`) that recreates both the
installed `.ico` and the social-preview image from it. `npm run brand:check` regenerates both
derivatives in memory, compares their bytes against the committed files, then runs
`scripts/verify-brand-release-integrity.mjs`, which produces a
`material-cookie-clicker.brand-release.v1` machine-readable proof. This contract covers the
installed application and Squirrel package identity only — a user-selected appearance logo in the
in-app editor never changes the executable, installer identity, data directory, update feed, or
release assets themselves.

## Suggested articles

- [Testing and Evidence](Testing-and-Evidence) — why CI runs no tests, and where verification
  actually happens
- [Architecture](Architecture) — the main/renderer/preload split these build scripts package
- [FAQ](FAQ) — why the installer is unsigned and what that means for you
