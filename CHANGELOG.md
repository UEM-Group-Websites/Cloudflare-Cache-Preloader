# Changelog

All notable changes to this project are listed here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html). There are no tagged releases yet, so everything so far is under Unreleased. Dependabot version bumps are left out.

## [Unreleased]

### Added

- Repo docs: README badges, MIT `LICENSE`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, and issue and pull request templates (2026-12-17).
- `CLAUDE.md` and `AGENTS.md` with commands, architecture and rate-limit notes for coding agents (2026-10-19).
- A SessionStart hook and install script so cloud sessions get uv and the dev dependencies (2026-10-18).
- `[n/total]` progress line in the log for each fetched page (2026-10-08).
- `time_budget_seconds`: a per-site deadline that covers both sitemap discovery and fetching, with a partial report when it runs out (2026-10-07).
- Dependabot for uv and GitHub Actions (2026-04-21).
- First version of the preloader (2026-04-21): walks each site's sitemaps, fetches every URL with browser-like headers, and writes a per-site `cf-cache-status` summary to the GitHub Actions run. Runs hourly from GitHub Actions, with HTTPX and optional Playwright fetchers.

### Changed

- CI installs with `--locked`, pins actions to commit SHAs, and installs Playwright only when a site's parsed config uses it (2026-10-18).
- The CLI exits with code 1 when a site crashes, when all of a site's sitemaps fail, or when a site gets no successful fetches (2026-10-18).
- Config validation is stricter: numeric fields are bounded, invalid URL filter regexes and duplicate site names are rejected, and `${VAR}` fails if the variable is unset. Bad config exits with code 2 (2026-10-18).
- Page fetching isolates errors per URL and shares one retry policy across fetchers. Playwright blocks images, media, fonts and stylesheets (2026-10-18).
- Dropped the unused `impersonate` extra (2026-10-18).
- Concurrency for the IEM and UEM sites raised from 2 to 6, so scheduled runs finish before the 45-minute job timeout (2026-10-07).
- `ruff format` is applied and checked in CI (2026-10-07).

### Fixed

- Sitemap edge cases: the 50 MB cap now covers gzip-encoded responses, multi-member `.gz` files decompress fully, and a valid but empty sitemap no longer counts as a failure (2026-10-18).
- A config file with invalid encoding now exits with code 2 and a message, not a traceback (2026-10-18).
- Exit code when every fetch fails (2026-10-18).
- Issues found by Codacy static analysis (2026-10-18).

### Security

- Sitemap discovery is hardened and rate-limited: depth and size caps, `defusedxml` parsing, and `request_delay_ms` applied to every request (2026-10-18).
- Workflows declare least-privilege `permissions` (2026-04-22).
