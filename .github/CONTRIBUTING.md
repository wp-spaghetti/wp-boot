# Contributing to wp-boot

Thank you for your interest in contributing!

Please note we have a [code of conduct](CODE_OF_CONDUCT.md), please follow it
in all your interactions with the project.

## Repository Structure

```text
├── bootstrap.php               # Required by wp-config.php: loads .env, defines the WordPress constants
├── post-cmd.sh                 # Composer post-install/update hook: syncs WordPress into public/
├── rsync-dirs.txt              # Core directories synced with --delete
├── rsync-files.txt             # Root files synced without --delete
├── composer.json               # WordPress, plugins, themes and translations
├── .env.dist                   # Template of the variables bootstrap.php reads
├── .github/
│   ├── actions-policies/       # Actions policies, applied by setup-repo.sh
│   ├── rulesets/               # Branch rulesets, applied by setup-repo.sh
│   ├── scripts/
│   │   └── setup-repo.sh       # Labels, rulesets and policies of the GitHub repository
│   └── workflows/
│       ├── ci.yml              # Lint on pull requests and on main
│       ├── release.yml         # Semantic release
│       ├── commitlint.yml      # Commit message linting on PRs
│       ├── labeler.yml         # Auto-label PRs
│       ├── auto-merge.yml      # Auto-merge Dependabot PRs
│       └── stale.yml           # Stale issue/PR housekeeping
└── .releaserc.json             # Semantic release configuration
```

## How to Contribute

### Reporting Issues

When reporting:

- Include the wp-boot and WordPress versions, and the PHP version
- Describe how the installation is laid out (where `public/` and
  `private/wp-boot/` are) and the `wp-config.php` block you use
- Include the environment variables involved, with every secret removed

### Proposing Changes

We use [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow):
short-lived branches from `main`, merged through pull requests.

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Lint locally (see below)
5. Submit a pull request against `main`

## Linting Locally

The same checks as `ci.yml`, run in Docker:

```bash
docker run --rm -v "$PWD":/app -w /app composer:2 \
  sh -c 'composer validate --strict --no-check-all \
    && composer install --no-progress --no-interaction --no-scripts \
    && composer normalize --dry-run \
    && composer lint'
docker run --rm -v "$PWD":/mnt koalaman/shellcheck:stable -x \
  post-cmd.sh .github/scripts/setup-repo.sh
```

`composer lint:fix` applies the PHP CS Fixer changes instead of showing them.

## Code Style

- Comments and any other text inside the code are in English
- Explain *why*, not *what*
- PHP follows the rules in `.php-cs-fixer.dist.php`
- Shell scripts are bash, indented with tabs, and must pass shellcheck
- rsync filters go in `rsync-dirs.txt` and `rsync-files.txt`, not in
  command-line flags

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org). Allowed
types are the conventional ones plus `deps` (used by Dependabot):

```bash
feat: load .env.local after .env
fix(post-cmd): strip carriage returns from .env
docs(readme): document WP_BOOT_SYNC_ENABLED
deps: update johnpbloch/wordpress to 7.2.1
chore: tidy up .gitignore
```

Commit types drive the release: `feat` bumps the minor version, `fix`,
`perf`, `refactor`, `deps` and `docs(readme)` bump the patch version, and a
`BREAKING CHANGE` footer bumps the major version. Renaming or removing an
environment variable is a breaking change.

## Release Process

Releases are automated through GitHub Actions:

1. A push to `main` triggers `release.yml`
2. Conventional commits determine the version bump
3. The changelog is updated and a GitHub release is created
4. Packagist picks up the new tag

## Questions?

- Open a [Discussion](https://github.com/wp-spaghetti/wp-boot/discussions)
- Check the [Documentation](https://github.com/wp-spaghetti/wp-boot)

## License

By contributing, you agree your contributions will be licensed under the
GPL-3.0-or-later license.
