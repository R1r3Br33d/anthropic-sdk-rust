---
name: pull-request
description: Use before committing, pushing, or opening or updating a pull request in this repository, and when judging whether a change is breaking or what its changelog entry needs.
---

## This repository's own rules

### What a release may change

- The crate follows SemVer as Cargo defines it. New fields, variants and methods are not breaking. Beta items, defaults, retry rules and the minimum Rust version may change in a minor release, and the changelog says so.
- The public API has types of `http`, `http-body`, `bytes`, `serde`, `serde_json` and `futures-core`. A type of any other crate appears only behind a Cargo feature.
- In this repository, `detect-breaking-changes` compiles a use of every public item of the base, hand-written ones too. It misses what a function does: changed defaults and newly rejected inputs. Call those out yourself.
- A value, variant or error code that gains a name silently stops matching `Unknown` or `Other`, so nothing may be readable only through that arm. New information about an error is a new method, or a new field of its variant; an existing kind or variant is never split.
- A trait that callers implement gains only methods with a default body that is safe to fall back on, since existing wrappers do not forward them. A new transport capability goes through `send`.

## Rules every generated repository shares

### Branches

- PRs target the repository's default branch. In the public repository that is `main`. Elsewhere, don't assume its name (`gh repo view --json defaultBranchRef` shows it).
- Rebase onto the current base before you ask for review. A stale base shows up as unrelated changed files.

### Running the checks

- `./scripts/lint` and `./scripts/test` are what CI runs, so run them before you push.
- It is fine to call the tools behind `./scripts/lint` and `./scripts/test` directly for a quick, targeted check while you work.
- Where `./scripts/mock` exists, `./scripts/test` starts a mock API server on port 4010, unless one is already up or `TEST_API_BASE_URL` is set. The mock server needs Node.
- `./scripts/mock` runs the mock server on its own. It serves `scripts/mock-spec.json.gz` unless you pass a spec path or URL, and `--daemon` runs it in the background.
- Nothing in a default run calls a real endpoint. A test that does is skipped unless an environment variable turns it on.
- Rarely silence a checker. A suppression usually means the code is doing something wrong, so fix the code or its types first. One that stays names its rule and has an obvious reason.

### Commits and pull requests

- Commit subjects and PR titles follow Conventional Commits (`feat(scope):`, `fix(scope):`, `chore`, `docs`). A `!` or a `BREAKING CHANGE:` footer marks the release as breaking (a major version, or a minor one below 1.0). Only a maintainer adds one.
- If `.version-manifest.json` exists, every PR adds a changelog entry or carries the `skip-changelog` label, and CI fails it otherwise. An entry is a new file in `.changelog/`, the directory beside `CHANGELOG.md`, under any name such as `close-socket.md`. Its first line is a Conventional Commits subject such as `fix(client): close the socket on timeout`. What users need beyond that, such as migration notes, goes in a body: a blank line, then any Markdown. A footer in the body has no effect, so only a `!` marks an entry as breaking. Release automation moves the entry into `CHANGELOG.md` when it sets the version, with the body under the subject's line, so don't edit `CHANGELOG.md` by hand. If that manifest doesn't exist, release automation writes `CHANGELOG.md` and the version files from the commit subjects, and a manual edit is overwritten or conflicts with the release PR.
- Either way, release automation writes the version, so don't edit it by hand. Where PRs add entries, a maintainer sets the version of the next release by adding the file `.changelog/version`. It holds one line, a version higher than the current one, such as `2.0.0`. A PR that adds only that file needs no entry.
- Where PRs add entries and `.version-manifest.json` lists several packages, each package has its own `CHANGELOG.md` and `.changelog/`, and a PR adds an entry to every package it changes. A release leaves out a package whose `.changelog/` holds no file, so a change merged with `skip-changelog` ships only once another change has added an entry for that package.
- An entry's type is one of `feat`, `fix`, `perf`, `revert`, `chore`, `docs`, `style`, `refactor` and `build`. `test` and `ci` are hidden commit types, so CI fails a PR whose entry has one, with or without a `!`. Where release automation writes `CHANGELOG.md` from commit subjects, `release-please-config.json` lists the commit types, and a subject with no type doesn't reach the changelog.
- A change users will notice gets a changelog note, even when it fixes a bug, so don't give it a hidden commit type. Rejecting input that used to be accepted is one such change, and so is a different error type.
- Make one logical change per PR. Unrelated fixes, formatting churn, and incidental lockfile changes go elsewhere. Split a large feature into stacked PRs.
- When you replace a PR, close the old one with a link to the new one.
- Port a behavior change to the other SDKs and link the sibling PRs, or say why it is specific to this language.
- A PR description says what was wrong, with a short before and after, what changed, and how you know it works.
- It lists every new public name, parameter, and option. It calls out behavior changes, wire-level changes, breaks in hand-written API, divergence from the other SDKs, and anything you could not verify.
- Update the description when a later commit changes the scope.

## Rules the Claude SDKs and the CLI share

- An unreleased API feature has its own branch, and hand-written work for that feature targets it. Those branches get force-pushed, so rebase with `git rebase --onto <new-base> <old-base-sha>`.
