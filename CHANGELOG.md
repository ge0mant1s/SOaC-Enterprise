# Changelog

All notable changes to SOaC-Enterprise are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and releases use
[Semantic Versioning](https://semver.org/) with git tags named `vMAJOR.MINOR.PATCH`.

Each release lists fixed security vulnerabilities under **Security**, including the
CVE/GHSA identifier when one has been assigned.

## [Unreleased]

### Security
- Validation harness (dev-only): npm overrides raised to `tar` 8.0.5 → 8.2.3 (GHSA-q6pp-gp3x-fc7h high, GHSA-4fq2-59rh-c7cw, GHSA-5vw7-xqq4-x9hg, GHSA-qxp6-2fh7-hvwj, GHSA-2h56-6pjq-xv8m, GHSA-9pfw-68pj-348w, GHSA-hjrx-998g-jwmr, GHSA-q375-c72j-q2hj), `minimatch` 11.0.10 → 11.0.31 (GHSA-p9q2-3w37-w9wr) and `glob` 14.0.7 → 14.0.9; the lockfile also moves `brace-expansion` 5.1.2 → 5.1.6 and `@isaacs/nonrecursive-glob-match` 1.1.0 → 1.1.14. SBOM regenerated.
- Removed `orjson` 3.13.0 from `requirements.txt` (GHSA-x24x-6cph-g679 critical, GHSA-8w9h-qcf8-jg86 and GHSA-gxwc-9pfr-x84p high, GHSA-xx49-6mph-j9xm medium; every release affected and no patched version). `langchain` 1.5.2 → 1.7.1, `langsmith` 0.15.1 → 0.18.2 and `langgraph-sdk` 0.4.7 → 0.4.17 now depend on Trail of Bits' fork `meteorjson` 3.13.0 instead (includes the buffer-reservation and allocation fixes).
- Validation harness (dev-only): `semver` 6.3.1 → 6.3.2 and 7.8.5 → 7.8.6 in the lockfile (GHSA-rfgr-cjwv-66j6 / CVE-2026-137201, ReDoS in range parsing). SBOM regenerated.
- `sigma-cli` 3.1.0 -> 4.0.0 (`pysigma` 1.5.1 -> 2.0.2) in `requirements.txt`. This removes `diskcache` 5.6.3 (GHSA-w8v5-vhqr-4h9v / CVE-2025-69872 / PYSEC-2026-2447, unsafe pickle deserialization, no upstream fix); `pysigma` now uses `diskcache-community` 5.8.3 with `SafeDisk`.
- Demo Flask apps (`integration/console`, `integration/editor`) no longer start with the Werkzeug debugger on; debug is opt-in via `FLASK_DEBUG=1` and the server binds to `127.0.0.1` (CodeQL `py/flask-debug`).
- Workflows: `persist-credentials: false` on every checkout, no package-manager cache in the release and SBOM jobs, step output passed via env in release signing (zizmor: artipacked, cache-poisoning, template-injection; now 0 findings).
- CodeQL now also analyses GitHub Actions workflows (`actions` language).
- Validation harness (dev-only): npm overrides raised to `tar` 8.0.5 (GHSA-25mm-r35j-6hgm / CVE-2026-140252 and the rest of the 2026-12 node-tar batch), `minimatch` 11.0.10 (GHSA-cf2h-pxjq-68xw / CVE-2026-140008) and `glob` 14.0.7 (GHSA-qxr8-q827-836c / CVE-2026-137196); `cross-spawn` 7.0.6 → 7.1.2 in the lockfile (GHSA-ghv9-86vm-4v8m). SBOM regenerated.
- `publish-results.yml` waits out grc.store's 10-minute per-target window after the last successful publish instead of failing with `429 rate_limited` when two merges land minutes apart.
- `GOVERNANCE.md` documents the single-maintainer review policy, its compensating controls, and the accepted Scorecard `Code-Review` / `Branch-Protection` findings.
- Added `.github/CODEOWNERS`; CI now fails if `patches/workflows/` drifts from `.github/workflows/` (re-synced `release-signing.yml` and `osps-baseline.yml` after Dependabot bumps).

## [2.1.1] - 2026-10-15

Security-hardening release. No changes to threat packages or detection content.

### Added
- ClusterFuzzLite fuzzing of the validation harness (Jazzer.js), on pull requests and as a daily batch run.
- Dynamic-analysis test suite and run-time assertions in the harness.
- Signed releases: artifacts are signed with Sigstore cosign (keyless) and get SLSA build provenance. v2.1.1 is the first signed release.
- Dependency-review and SBOM workflows; `tools/sync-workflows.sh` to apply staged workflow fixes.
- OpenSSF Best Practices (passing) and Scorecard badges in the README.

### Changed
- Python dependencies hash-pinned (`requirements.txt`).
- Harness: TypeScript 4.9 -> 5.9.3, lockfile-only installs (`npm ci`), `@jazzer.js/core` 2.1.0 pinned exactly; SBOM regenerated.
- ClusterFuzzLite base image pinned by digest; all GitHub Actions pinned by commit SHA; workflow write permissions granted only at job level.

### Security
- `tar` forced to 7.5.22 in the harness dev tree, clearing critical/high advisories that came in through `cmake-js`.
- No vulnerabilities in SOaC-Enterprise itself were reported or fixed (no CVE/GHSA assigned).

## [2.1.0] - 2026-10-13

### Added
- 10 new threat intelligence packages (`pkg-023` – `pkg-032`), bringing the catalog to 32 packages.
- OpenSSF Scorecard workflow, CodeQL analysis (Python, JavaScript/TypeScript), and Dependabot version + security updates.
- `SECURITY.md` (private vulnerability reporting, response targets), `GOVERNANCE.md`, `security-insights.yml`, and `docs/SUPPLY_CHAIN.md`.
- CycloneDX SBOM for the validation harness in `sbom/`.
- Testing policy and contribution requirements in `CONTRIBUTING.md`; pull request template.

### Changed
- Branch protection on `main`: required status checks, one approving review, no force pushes.
- GitHub Actions pinned to full commit SHAs with least-privilege permissions.
- Python dependency floors raised to current releases (pandas, openai, anthropic, sigma-cli, uvicorn, elasticsearch-dsl).

### Security
- No vulnerabilities in SOaC-Enterprise itself were reported or fixed in this release (no CVE/GHSA assigned).
- Dependency updates delivered via Dependabot as listed under *Changed*.

## [2.0.0] - 2026-03

### Added
- v2.0-PLATINUM: Play → Verify → Integrate lifecycle, evidence-based validation engine, four-role model. See `docs/releases/v2.0/`.

## [1.0.0] - 2026-03

### Added
- Initial stable release. See `RELEASE_1.0_ROADMAP.md`.

[Unreleased]: https://github.com/ge0mant1s/SOaC-Enterprise/compare/v2.1.0...HEAD
[2.1.1]: https://github.com/ge0mant1s/SOaC-Enterprise/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/ge0mant1s/SOaC-Enterprise/releases/tag/v2.1.0
