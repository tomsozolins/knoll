# Fork patches

This fork (tomsozolins/knoll) follows upstream `main` (gawashburn/knoll) and adds the patches below.
Each patch is one PR in this fork. Its PR description gives the purpose and the tests.
The root `CLAUDE.md` and `AGENTS.md` are upstream files. Put fork notes here.

## Rules

- Open PRs only in tomsozolins/knoll, never in gawashburn/knoll.
  `gh pr create` in a fork targets the parent repo by default, so always pass
  `--repo tomsozolins/knoll --base main`.
- The `upstream` remote is gawashburn/knoll. Upstream sync: on a branch, merge upstream `main` into fork `main`,
  open a PR, and merge it with a merge commit, not a squash. A squash drops the upstream commits from the
  history, so the next sync conflicts.
- A new patch: open its PR and add its row here in the same PR.
- Stacked PRs: merge only the PR that targets `main`. Then rebase the next PR onto `main`
  and retarget it to `main` before it merges, or its patch never reaches `main`.
- TODO: After each upstream release or sync, examine each row. If upstream has the same logic,
  open a PR that reverts the patch and removes its row.

## Build and test

The fork has no GitHub Actions. Do the build and tests locally.
On an upstream sync, delete again any workflow that upstream adds or changes.

- `test_real_default` and `test_real_daemon` apply the current display configuration again to the real displays.
  The package build skips them. A plain `cargo test`, the `coverage` package, and `nix flake check` run them.
- Before you push a PR, in the direnv dev shell:
  `cargo test --locked -- --skip test_real_default --skip test_real_daemon`, then `nix build`.
- After a PR merges to `main`, build knoll with Nix and push it to the `tomsozolins` Cachix cache:

```sh
nix build github:tomsozolins/knoll/<commit> --print-out-paths | cachix push tomsozolins
```

Build by the exact commit, so that the store path is the same as the one home-manager evaluates.
An input override such as `inputs.nixpkgs.follows` changes the store path, and the cache then has no match.

- When a change touches `rust-toolchain.toml`, set `rust-version` in `Cargo.toml` to the same version and update
  the `fromToolchainFile` hash in `flake.nix`: set it to `pkgs.lib.fakeHash`, run `nix build`, and copy the `got:` value.

## Patches

| PR | Patch | Upstream | Drop it when |
|---|---|---|---|
| https://github.com/tomsozolins/knoll/pull/1 | Flake description, package `meta`, project `CARGO_HOME` in the dev shells, `.envrc`, `.gitignore` entries, this file | - | never (fork setup) |
| https://github.com/tomsozolins/knoll/pull/1 | GitHub Actions workflows removed: the fork builds and tests only locally | - | never (fork setup) |
| https://github.com/tomsozolins/knoll/pull/1 | The package build skips the two tests that apply a display configuration | - | upstream does not run them in the package build |
| https://github.com/tomsozolins/knoll/pull/1 | Latest flake inputs, Rust toolchain, and crates; `rand` and `tempfile` moved to `dev-dependencies` | - | upstream has the same or newer versions |
