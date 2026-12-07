## Fork

This is a personal fork of `acsandmann/rift`. `origin` is `alain-sarti/rift`, `upstream` is `acsandmann/rift`.

- Update from upstream with `git fetch upstream && git merge upstream/main`. Never rebase `main`.
- Issues, labels and PRs belong to the fork. Pass `-R alain-sarti/rift` to every `gh` command; without it `gh` can resolve to upstream.
- Keep fork-only files in paths upstream doesn't use (`AGENTS.md`, `CLAUDE.md`, `GLOSSARY.md`, `docs/`), so upstream merges stay conflict-free.

## Agent skills

### Issue tracker

Issues live in GitHub Issues on the fork, `alain-sarti/rift`, never on upstream. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels, each named after its role. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Check command

Run this before every commit. It mirrors the fork's CI (`.github/workflows/rust.yml`): format, compile, tests.

```sh
cargo +nightly fmt --all --check && cargo check --locked && cargo nextest run -E 'not binary(settings_native)'
```

It needs the nightly toolchain with `rustfmt`, and `cargo-nextest`. `settings_native` drives real AppKit windows and is left out, as in CI.
