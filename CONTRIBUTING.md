# Contributing to Certgen

Thanks for taking the time to improve Certgen. This guide covers everything you need to get a change from your machine into a merged pull request.

## Getting set up

Requirements: Ruby 3.3 or newer and Bundler.

```bash
git clone https://github.com/cdrrazan/certgen
cd certgen
bin/setup            # installs Bundler (if missing) and the gems
```

Check that everything works before you change anything:

```bash
bundle exec rspec    # test suite
bundle exec rubocop  # linter
```

Both should pass on a fresh clone.

## Branches

- Branch from `main` (or `develop`, if it exists on the remote).
- Name branches `type/short-description`, using a Conventional Commit type, e.g. `fix/dns-polling-timeout` or `feat/wildcard-domains`. Add an issue number when there is one: `fix/42-dns-polling-timeout`.
- Never push directly to `main`; every change lands through a pull request.

## Commits

We use [Conventional Commits](https://www.conventionalcommits.org/):

| Type | Use it for |
|---|---|
| `feat:` | A new user-facing feature |
| `fix:` | A bug fix |
| `refactor:` | Code changes that don't change behaviour |
| `test:` | Adding or fixing specs |
| `docs:` | README, guides, code comments |
| `style:` | Formatting only |
| `chore:` | Config and housekeeping |
| `build:` | Dependencies, tool versions |
| `ci:` | GitHub Actions |

Keep commits atomic: one concern per commit. Example: `fix(cli): reject empty --domain values`.

## Code style

- RuboCop is the source of truth (`.rubocop.yml`, with `rubocop-performance` and `rubocop-rspec`). Run `bundle exec rubocop -a` for safe autocorrections.
- Single-quoted strings, `# frozen_string_literal: true` at the top of every Ruby file, 120-character lines.
- Naming: `snake_case` for methods, variables and files; `CamelCase` for classes and modules; `SCREAMING_SNAKE_CASE` for constants; predicates end in `?`, dangerous methods in `!`. File paths match the constant they define (`lib/certgen/generator.rb` → `Certgen::Generator`).
- Document every class, module and public method with YARD (`@param`, `@return`, `@raise`). Inline comments explain *why*, not *what*.
- Stdlib first. Please open an issue before adding a new gem.

## Tests

- Specs live in `spec/` and use RSpec. Write the failing spec first, then the fix.
- Never hit the real Let's Encrypt API from a spec. Stub the `Acme::Client` objects, as the existing specs do.
- Run the whole suite with `bundle exec rspec`, or one file with `bundle exec rspec spec/certgen/cli_spec.rb`.

## Pull requests

1. Make sure `bundle exec rspec` and `bundle exec rubocop` both pass.
2. Add an entry under `Unreleased` in [CHANGELOG.md](CHANGELOG.md) for anything user-facing.
3. Update the README if you changed commands, flags or output.
4. Open the PR against `main` and fill in the template. Explain *why* the change is needed, not only what it does.

CI runs the linter and the specs on every pull request; it needs to be green before review.

## Reporting bugs and requesting features

Use the [issue forms](https://github.com/cdrrazan/certgen/issues/new/choose). For security problems, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## Code of conduct

By taking part in this project you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
