## What and why

<!-- What does this change, and why? Link any related issue, e.g. "Fixes #123". -->

## How I tested it

<!-- Commands you ran and what you saw. Use --dry-run, or --site plus --max-urls, rather than a full run against production. -->

## Effect on the sites

- [ ] No change to request rate, concurrency or run time
- [ ] Changes request rate, concurrency or run time (explain below, and keep `request_delay_ms` at 500 or more for the Wordfence sites)

## Checklist

- [ ] `uv run --locked pytest -q` passes
- [ ] `uv run --locked ruff check src tests` and `uv run --locked ruff format --check src tests` pass
- [ ] `uv.lock` is in sync if dependencies changed
- [ ] New config options are added to `Defaults`, `Site`, `ResolvedSite` and `resolve()`, and documented in `config/sites.example.yml`
- [ ] Docs updated if behaviour changed
- [ ] No secrets in code, config or logs
