# Cloudflare Cache Preloader

[![CI](https://github.com/UEM-Group-Websites/Cloudflare-Cache-Preloader/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/UEM-Group-Websites/Cloudflare-Cache-Preloader/actions/workflows/ci.yml)
[![Cloudflare Cache Preload](https://github.com/UEM-Group-Websites/Cloudflare-Cache-Preloader/actions/workflows/preload.yml/badge.svg?branch=main)](https://github.com/UEM-Group-Websites/Cloudflare-Cache-Preloader/actions/workflows/preload.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![HTTPX](https://img.shields.io/badge/httpx-HTTP%2F2-1F6FEB)](https://www.python-httpx.org/)
[![Pydantic v2](https://img.shields.io/badge/pydantic-v2-E92063?logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![Playwright (optional)](https://img.shields.io/badge/playwright-optional-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev/python/)
[![pytest](https://img.shields.io/badge/tested%20with-pytest-0A9EDC?logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-edge%20cache-F38020?logo=cloudflare&logoColor=white)](https://www.cloudflare.com/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Pre-warms the Cloudflare edge cache by walking each site's sitemap and fetching every URL with browser-like headers, on a schedule, from GitHub Actions. Publishes a per-site summary (URLs scanned, `cf-cache-status` breakdown, errors) to the GitHub Actions run summary.

## How it works

1. Reads `config/sites.yml`.
2. For each site, fetches the configured `sitemap_urls` and recursively walks any `<sitemapindex>` (gzipped sitemaps supported).
3. Fetches every discovered URL with the configured `User-Agent`, `Accept`, etc., bounded by `concurrency`. Cloudflare treats this as a real visitor and populates the edge cache at the POP closest to the runner's egress IP.
4. Writes a markdown summary table to `$GITHUB_STEP_SUMMARY`.

## Quick start

Local dev:

```bash
uv sync --extra dev
uv run python -m preloader --config config/sites.yml --dry-run     # discover URLs only
uv run python -m preloader --config config/sites.yml --site "IEM Website"    # run one site (exact name)
uv run pytest -q
```

GitHub Actions:

- Cron: hourly, plus manual `workflow_dispatch` (with optional `site` and `dry_run` inputs).
- See `.github/workflows/preload.yml`.

## Configuration

See [`config/sites.example.yml`](config/sites.example.yml) for every supported field.

Minimal example:

```yaml
defaults:
  fetcher: httpx
  concurrency: 3
  request_delay_ms: 500      # ~120 req/min; keep under Wordfence's 240/min
sites:
  - name: my-site
    sitemap_urls:
      - https://example.com/sitemap.xml
```

Per-site overrides are supported for every default. `sitemap_urls` is an ordered fallback: the first entry that yields URLs wins. Environment-variable interpolation works in headers using `${VAR}` (braces required; the only supported syntax), e.g. `Authorization: "Bearer ${MY_TOKEN}"`. An unset variable is a config error.

### Fetchers

- `httpx` (default) — async HTTP/2 with browser headers. ~100–300 ms/URL.
- `playwright` — opt-in per site for sites with bot protection. Lazy-imported; only installed in CI when at least one site uses it. ~2–3 s/URL.

`curl-impersonate` was deprecated in Feb 2025 and Cloudflare now detects its TLS fingerprint, so it isn't included. Use `playwright` if you hit bot challenges.

## Region targeting (India / SEA)

GitHub-hosted runners are in US Azure regions. Cloudflare warms the POP closest to the **egress IP**, so this v1 warms US POPs, not Indian/SEA ones.

To warm Indian/SEA POPs, register a self-hosted GitHub Actions runner on a small VPS in Mumbai or Singapore (DigitalOcean, Hetzner, Oracle Free Tier all work) and add a second job to `preload.yml`:

```yaml
preload-india:
  runs-on: [self-hosted, mumbai]
  # ... same steps as `preload`
```

GitHub-hosted larger runners in South India / Southeast Asia exist (announced Apr 2024) but require a paid Team/Enterprise plan.

## Project layout

```
src/preloader/
  config.py     # pydantic + YAML loader, env interpolation
  sitemap.py    # recursive sitemap walker, gz support
  fetcher.py    # HttpxFetcher + lazy PlaywrightFetcher
  runner.py     # async orchestrator → SiteReport
  summary.py    # markdown renderer for $GITHUB_STEP_SUMMARY
  cli.py        # argparse entry: --config / --site / --dry-run
config/sites.yml          # active config
config/sites.example.yml  # documented example
.github/workflows/
  preload.yml   # scheduled cron job
  ci.yml        # tests + lint on push/PR
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, checks and the rate-limit rules. Everyone taking part agrees to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Security

Please report vulnerabilities privately. See [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) © 2026 Renderbit Technologies
