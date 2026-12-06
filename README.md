# lint

Static analysis for my projects:
lint rules, linter configs, custom analyzers,
and the hooks that run them for coding agents.

## Developing

Tools are pinned in `mise.toml` and `mise.lock`.
`mise run lint` runs every linter in `hk.pkl`,
and `mise run fix` applies the fixes they offer.
CI runs the same check on every pull request and push to `main`.

## License

[MIT](LICENSE)
