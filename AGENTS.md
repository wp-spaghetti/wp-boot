# AGENTS.md

Instructions for AI agents working on this repository. Everything a human
contributor needs is in [CONTRIBUTING](.github/CONTRIBUTING.md): read it, this
file does not repeat it.

## Hard rules

- **The only change wp-boot makes to a WordPress install is the block in
  `wp-config.php`** documented in the README. No new directories in the
  document root, no relocated core: that is what sets it apart from Bedrock
  and WP Starter.
- **`--delete` stays confined to what WordPress ships**: the core directories
  in `rsync-dirs.txt` and the bundled plugins and themes in `post-cmd.sh`.
  Site content is never deleted.
- **`post-cmd.sh` syncs only with `WP_BOOT_SYNC_ENABLED=true`**: a
  `composer create-project` must not write into `public/`.
- **`bootstrap.php` must run on the PHP floor of `composer.json`**, not on the
  8.4 that the lint job uses.
- **Never read `.env`.** Only `.env.dist` is tracked.
- **Do not edit `CHANGELOG.md`.** semantic-release writes it from the commit
  log.
- Renaming or removing an environment variable or a constant defined by
  `bootstrap.php` is a breaking change: say so in the commit footer.

## Commands

Everything runs in Docker. If you cannot run it, say which commands have to be
run and what output to look for. The lint commands are in CONTRIBUTING and
mirror `ci.yml`.

## Conventions

- Code, comments and commit messages in English. Comments explain why, not
  what.
- Conventional Commits, plus the `deps` type: the type decides the release
  (see CONTRIBUTING). Body lines up to 150 characters.
- Shell scripts are bash, must pass `shellcheck -x` and are indented with
  tabs, like the existing ones.
- rsync filters go in `rsync-dirs.txt` and `rsync-files.txt`, not in
  command-line flags.

## Private notes

`agents/` is gitignored. If your checkout has it, it holds the maintainer's
notes: read what is relevant to the task, never reference it from versioned
files.
