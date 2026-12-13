# CLAUDE.md

Project instructions for Claude Code. This repo is built to a production-grade standard. Follow everything here unless Rajan says otherwise in the session.

> *Built from `~/.claude/templates/CLAUDE.md`. Its rules mirror `~/.claude/rules/dev.md`; change both together.* Keep this file short and current: when a command or convention changes, update it in the same commit. Personal, uncommitted overrides go in `CLAUDE.local.md` (gitignored).

## Project

- **Name:** Certgen
- **What it is:** a standalone Ruby CLI that issues free Let's Encrypt SSL certificates via DNS-01, for people who upload certificates to cPanel or manually managed servers
- **Repo:** `cdrrazan/certgen` · **Visibility:** public
- **Stack:** Ruby 3.3+ · OptionParser · acme-client 2.0 · rubyzip 2.4 · RSpec 3.13 · RuboCop 1.75 (+ performance, rspec). Standalone CLI, no gemspec.
- **Live / demo:** none (CLI)
- **Author:** Rajan Bhattarai (@cdrrazan) · github@rajan.dev

## Where planning lives

- **Tickets:** GitHub issues

Read freely, and follow links before acting. Creating, moving, completing or commenting needs Rajan's OK for that item.

## Commands

Verified on this repo:

```bash
bin/setup                 # install Bundler (if missing) and gems
bin/certgen --help        # CLI usage
bin/certgen test --domain example.com --email you@example.com      # staging run (interactive, needs real DNS)
bin/certgen generate --domain example.com --email you@example.com  # production cert (rate-limited)
DEBUG=1 bin/certgen ...   # full backtrace on unexpected errors
bundle exec rspec         # tests (RSpec always, never Minitest)
bundle exec rubocop       # lint
bundle exec rubocop -a    # safe autocorrect
```

Specs must never hit the real ACME API: stub `Acme::Client` the way the existing specs do. Certificates are written to `~/.ssl_output/<domain>/` and the account key to `~/.certgen/acme_account.key`; never commit either.

## How to work in this repo

1. **TDD with RSpec.** Write the failing spec first, then the implementation, then refactor. No feature or bug fix lands without a spec.
2. **Before finishing any task:** tests pass, the linter is clean, and docs are updated (README, CHANGELOG `Unreleased`) if behaviour, flags or output changed.
3. **Commit only when Rajan asks** ("commit", "commit this"; an approved `/rsynk-dev-ship` plan counts), then in small, atomic commits. If Rajan says "don't commit", "I'll commit" or "review only", leave changes unstaged and hand back suggested commit messages instead. One concern per commit, using Conventional Commits:
   `feat:` `fix:` `refactor:` `test:` `docs:` `style:` `chore:` `build:` `ci:` `perf:`
   Example: `fix(cli): reject empty --domain values`
4. **Branches:**
   - **Base branch:** `develop` if it exists on origin, else `main`. Flow: feature → `develop` → `main`.
     `BASE=$(git ls-remote --exit-code --heads origin develop >/dev/null 2>&1 && echo develop || echo main)`
   - **Never commit directly to `develop` or `main`.** Always: create branch → commit → push → open a PR into `$BASE`. Only exception: Rajan explicitly says "commit to main" (or "straight to main"); then commit and push to `main` that one time.
   - **Branch name:** `type/TICKET-desc` (e.g. `fix/42-dns-polling-timeout`), or `type/desc` when there's no ticket. `type` is the Conventional Commit type.
   - **Push and PRs need Rajan's OK.** Never force-push, never merge a PR.
5. **Ask before:** adding a dependency, changing the public API (`Certgen.generate`), CLI commands/flags or env var names, or any architectural change.
6. **Lead with one recommendation** and its reason; Rajan confirms decisions that shape scope or structure.
7. **Don't guess.** If context is missing, ask. Never invent URLs, credentials, version history or features in docs.

## Code standards

### Naming

- **Ruby:** `snake_case` methods/variables/files · `CamelCase` classes/modules · `SCREAMING_SNAKE_CASE` constants · predicates end in `?` · dangerous methods end in `!` · file paths match constants (`lib/certgen/generator.rb` → `Certgen::Generator`).
- **Names should say what something is or does.** No abbreviations except well-known ones (`id`, `url`, `csr`, `dns`).

### Comments and docs in code

- **YARD** on every class, module and public method: a summary line, plus `@param`, `@return`, `@raise`, and `@example` for non-obvious public APIs.
- **Inline comments explain *why*, not *what*:** ACME protocol quirks, workarounds, edge cases, non-obvious decisions. No noise comments. No commented-out code; git history keeps it.
- When you change code, update its comments in the same commit.

### Ruby CLI conventions

- Standalone CLI (converted from a gem; no gemspec): `bin/certgen` → `Certgen::CLI` → `Certgen::Generator`. Use `require_relative` for internal files.
- OptionParser only (no Thor) · stdlib first, minimal dependencies · `Certgen::VERSION` lives in `lib/certgen.rb`, SemVer.
- `# frozen_string_literal: true` and single-quoted strings everywhere (RuboCop enforces both).
- Domain errors raise `Certgen::Error`; the CLI turns them into `abort` messages. Interrupts exit 130.
- Never rename the `generate` / `test` commands or the `--domain` / `--email` / `--version` / `--help` flags without approval.

## Required repo files

Keep all of these present and accurate. Public-only items are marked (P).

| File | Purpose |
|---|---|
| `README.md` | Badges (real ones only), overview, features, tech stack, architecture (Mermaid), setup, usage, project structure, contributing, license, author |
| `LICENSE` | MIT |
| `CONTRIBUTING.md` | Setup, branching, commit style, code style, tests |
| `CODE_OF_CONDUCT.md` (P) | Contributor Covenant v2.1, contact github@rajan.dev |
| `SECURITY.md` (P) | Supported versions, private reporting |
| `CHANGELOG.md` | Keep a Changelog + SemVer. Add entries under `Unreleased` as you go. |
| `.github/PULL_REQUEST_TEMPLATE.md` | Summary, type, checklist |
| `.github/ISSUE_TEMPLATE/` (P) | Bug/feature issue forms |
| `.github/CODEOWNERS` | `* @cdrrazan` |
| `.github/FUNDING.yml` (P) | The project is fundable; add it only once real funding handles exist |
| `.github/workflows/ci.yml` | RuboCop + RSpec (Ruby 3.3 and 3.4) on push/PR |
| `.github/dependabot.yml` | Weekly, grouped minor/patch, open-PR limit 5, for Bundler and GitHub Actions |
| `.editorconfig`, `.gitignore`, `.gitattributes` | Consistent formatting and line endings |
| Ruby version | Pinned in `ci.yml` (`.ruby-version` is gitignored in this repo) |

`docs/` isn't needed while the CLI stays this small; the architecture diagram lives in the README.

## Definition of done

- [ ] Specs written first (RSpec) and passing
- [ ] Linter clean
- [ ] Public methods/classes documented (YARD)
- [ ] README updated if behaviour, flags or output changed
- [ ] `CHANGELOG.md` `Unreleased` entry added for user-facing changes
- [ ] Atomic Conventional Commits, no secrets committed
- [ ] CI green

## Never

- Commit secrets, ACME account keys, certificate private keys or generated certificate files
- Force-push, or commit directly to `develop` / `main` (unless Rajan explicitly says "commit to main")
- Mix unrelated changes in one commit
- Add dependencies without asking
- Write placeholder images, fake badges, or invented docs content
- Rename public APIs, env vars or CLI commands/flags without explicit approval
- Run `certgen generate` against production Let's Encrypt unless asked (rate limits); use `test` instead
