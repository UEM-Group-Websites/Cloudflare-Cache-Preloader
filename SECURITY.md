# Security Policy

## Supported versions

This project has no releases. Only the latest commit on `main`, the code that runs in the scheduled workflow, gets security fixes.

## Reporting a vulnerability

Please do not report security issues in public issues, pull requests or discussions.

Report them privately through GitHub instead:

1. Go to the repo's [Security tab](https://github.com/UEM-Group-Websites/Cloudflare-Cache-Preloader/security).
2. Click **Report a vulnerability**.
3. Describe the issue, the steps to reproduce it, and the impact you expect.

We aim to:

- reply within 3 business days,
- tell you within 10 business days whether we will fix the issue, and our plan,
- credit you in the fix, unless you would rather stay anonymous.

## Scope

In scope:

- Code in `src/preloader`, such as config parsing, `${VAR}` interpolation, sitemap parsing and fetching.
- The GitHub Actions workflows in `.github/workflows`, including how they handle secrets.
- Dependencies pinned in `uv.lock`, where the flaw affects this project.

Out of scope:

- The websites this tool warms, and their Cloudflare or Wordfence setup. Report those to the site owners.
- Flaws in third-party packages that do not affect this project. Report those upstream.
- Reports that only show the tool can send many requests. Rate limits are set in `config/sites.yml` on purpose.

## Testing rules

Do not run the preloader, or any other load or attack tool, against the production sites in `config/sites.yml`. Test against a server you control.
