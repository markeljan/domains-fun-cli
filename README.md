# domains.fun CLI

Turn an export from your domain registrar into a renewal checklist. Check how many names expire in the next 30 days, how many have auto-renew turned off and which records still need a date.

The default audit runs offline. It prints JSON counts and leaves domain names out of the result. You can also [try the free browser tool](https://domains.fun/domain-portfolio-import) or [use a skill to read the counts](https://domains.fun/agents#skills).

## Try it in a terminal

On macOS or Linux with [Homebrew](https://github.com/markeljan/homebrew-tap), run

```sh
brew install markeljan/tap/domains-fun
printf '%s\n' 'Domain,Expiry,AutoRenew' 'example.com,2031-12-01,Off' 'example.org,2021-02-01,On' | domains-fun audit
```

Before December 2031, this example shows two unique names, one past expiry and one active with auto-renew off. For your own list, use `domains-fun audit < names.csv`. Verify renewal settings at your registrar before making a decision.

## Use the verified release with Node.js

This repository distributes the [v1.2.0 release](https://github.com/markeljan/domains-fun-cli/releases/tag/v1.2.0). It contains the same executable as the [download from domains.fun](https://domains.fun/downloads/domains-fun-cli-1.2.0.tgz). With Node.js 22.14 or later, you can run it directly from a checkout of the release. No dependency installation is needed.

```sh
git clone --branch v1.2.0 --depth 1 https://github.com/markeljan/domains-fun-cli.git
cd domains-fun-cli
shasum -a 256 -c SHA256SUMS
node bin/domains-fun.cjs --help
```

Replace `domains-fun` below with `node bin/domains-fun.cjs` when running from a checkout. Check the executable digest against the [independent copy on domains.fun](https://domains.fun/downloads/SHA256SUMS). The bundled dependency notices follow the program in the same file.

## Commands

Run `domains-fun --help` to list all commands. Public research and discovery checks work without signing in.

```sh
domains-fun vercel --csv | domains-fun audit
domains-fun audit < names.csv
domains-fun audit --rates < names.csv
domains-fun plan example.com
domains-fun value example.com
domains-fun search studio
domains-fun doctor
```

Use `domains-fun vercel --csv` with an optional team slug in a signed-in Vercel CLI session. It reads purchases and transfers from Vercel and prints a private CSV to stdout. It skips linked projects and marks expired, undated and unverified registrations inactive. The interactive import keeps these on hold. No domains.fun login is required for CSV export. Pipe to audit to see totals only, or [use the browser tool](https://domains.fun/vercel-domain-export).

Audit reads one UTF-8 CSV, TSV or name list from standard input, up to 2 MB and 10,000 rows. It returns JSON counts only. Duplicate records merge. Conflicts, inactive names and past expiry dates are counted separately. Expiries use UTC.

Audit runs offline by default. Add `--rates` to download one standard price table without sending domains or extensions. Annual and 30-day subtotals are in US cents. Missing prices stay unknown. Check the amounts at your registrar, especially for premium renewals.

The plan command submits one name to the public API for an appraisal and buyer ideas. It skips a live DNS check. The value command can query public DNS.

Private portfolio and import commands use a one-time browser sign-in.

```sh
domains-fun portfolio
domains-fun renewals
domains-fun offers
domains-fun import names.txt
domains-fun namecheap
domains-fun vercel [team-slug]
```

## Sign-in and credentials

Private commands start a temporary loopback callback on `127.0.0.1` and open a one-time OAuth 2.0 PKCE approval page in your browser. Add `--no-browser` to print the approval URL and open it yourself on the same computer.

Read-only commands request `portfolio.read`. Import commands request `portfolio.read` and `portfolio.write`. Tokens stay in memory for that command only and are revoked on exit. No credentials are stored locally. If disconnection cannot be confirmed, revoke **domains.fun CLI** in [Connections](https://domains.fun/app?view=connections).

## Restrictions

The CLI never lists domains, spends money, sends messages, accepts offers, changes DNS or transfers domains.

Imports require an interactive terminal and a personal workspace. Sample workspaces cannot receive imports. Text file imports accept 1 to 250 root names, one per line, and keep imported domains private. Use the [domains.fun web app](https://domains.fun/app) for CSV files.

Never pass tokens, API keys or other credentials as command arguments. The `namecheap` command prompts interactively for your username, approved IPv4 address and hidden API key. The `vercel` command reads purchases and transfers through your signed-in Vercel CLI and skips project links. Both commands print the registration records locally and require typing `PREVIEW` before sharing them with domains.fun. Every import batch of up to 250 names requires typing `IMPORT` before anything is saved.

## Distribution and license

This package is private to prevent accidental publishing to the npm registry and is distributed as a downloadable HTTPS tarball. Check downloaded files against the [published checksums](https://domains.fun/downloads/SHA256SUMS). See `LICENSE` for connector terms and `bin/domains-fun.cjs` for bundled third-party notices.

[CLI guide](https://domains.fun/developers#cli) · [Support](https://domains.fun/support) · [Privacy](https://domains.fun/privacy) · [Terms](https://domains.fun/terms)
