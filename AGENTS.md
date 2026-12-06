# lint

Static analysis for my projects:
lint rules, linter configs, custom analyzers,
and the hooks that run them for coding agents.
See `README.md` for what lives here.

## Tools

Tools are pinned in `mise.toml` and `mise.lock`.
Run everything through the mise tasks (`mise tasks` lists them)
rather than calling linters or other tools directly;
the tasks set the flags and paths they need.

## Linting

The pre-commit hook runs `hk.pkl`'s linters and formatters on staged files,
so a commit may restage reformatted files or fail on a lint error.
Fix the cause rather than skipping the hook with `HK=0` or `--no-verify`.
The commit-msg hook rejects messages that are not conventional commits.

Never suppress a finding:
no `//nolint`, `#nosec`, `lint:ignore`, `# shellcheck disable`,
`biome-ignore`, `noqa` or any other inline or config-level exclusion.
Change the code until the check passes.
If you believe a rule is wrong, stop and say so instead of silencing it.

## Git

Every change goes through a pull request against `main`,
including small ones.
Never push to `main`, even though an admin token can bypass the ruleset.
Open pull requests as drafts; I review and merge them.
The squash-merged commit takes the PR title,
so write the title as a conventional commit.
