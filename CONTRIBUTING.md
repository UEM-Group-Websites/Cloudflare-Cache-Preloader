# Contributing

Thanks for helping out. Please follow our [Code of Conduct](CODE_OF_CONDUCT.md). This guide covers setup, checks and the rules that keep the preloader from hurting the sites it warms.

## Setup

You need [uv](https://docs.astral.sh/uv/). It picks up Python 3.11 from `.python-version`.

```bash
uv sync --extra dev                      # app + test and lint tools
uv sync --extra dev --extra playwright   # also the browser fetcher
uv run playwright install chromium       # only if you work on PlaywrightFetcher
```

## Before you open a pull request

Run the same checks as CI:

```bash
uv run --locked pytest -q
uv run --locked ruff check src tests
uv run --locked ruff format --check src tests
```

- **Lockfile:** CI installs with `--locked`, so `uv.lock` must match `pyproject.toml`. Change dependencies with `uv add` or `uv remove`, or run `uv lock` after editing `pyproject.toml` by hand, and commit both files.
- **Style:** Ruff handles lint and format, with a line length of 120. Run `uv run ruff format src tests` to fix formatting.
- **Tests:** add or update tests for any behaviour change. Tests must not touch the network: mock HTTP with `respx`, and stub retry backoff by patching `fetcher._sleep`. Mark tests that need the real network with `@pytest.mark.live`.

## Trying a change locally

A run without `--dry-run` sends real traffic to production sites. Start with discovery only, then fetch a small sample from one site:

```bash
uv run python -m preloader --config config/sites.yml --dry-run
uv run python -m preloader --config config/sites.yml --site "IEM Website" --max-urls 20 -v
```

## Changing config or tuning values

- **New config option:** add the field to `Defaults`, `Site` and `ResolvedSite` in `config.py`, wire it up in `Config.resolve()`, and document it in `config/sites.example.yml`.
- **Rate limits:** both sites run Wordfence, which blocks IPs that go over about 240 requests a minute. Keep `request_delay_ms` at 500 or more for them. Read the comments in `config/sites.yml` before you change any tuning value.
- **Time budget:** `time_budget_seconds` must stay below the workflow's `timeout-minutes`, so the run summary still gets written before GitHub stops the job.
- **Secrets:** never commit tokens or keys. Header values can read environment variables with `${VAR}`; set the real values as GitHub Actions secrets.

## Commits and pull requests

- Branch from `main` and keep each pull request to one change.
- Write short commit subjects in the imperative mood. A [Conventional Commits](https://www.conventionalcommits.org/) prefix (`fix:`, `docs:`, `chore:`) is welcome.
- Say in the pull request what changed, why, and how you tested it. Mention any change to request rate or run time.
- Pin new GitHub Actions to a full commit SHA, with the version in a comment, as the existing workflows do.
- CI, CodeQL and Codacy run on every pull request, and all must pass before merge.

## License

By contributing, you agree that your work is released under the [MIT License](LICENSE).
