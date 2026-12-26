# Working in this repository

Anthropic's Rust client library for the Claude API, imported as `anthropic`. Most of it is generated from the OpenAPI spec, with hand-written helpers on top.

Detailed rules are in `.claude/rules/`, and Claude Code loads each file when you work on a path it covers. Other tools and people should open the files listed under "Where the rules are".

The generator's own copy of these rules is one `CLAUDE.md`, so an update from it can conflict with this split. Carry a changed rule into the file that now holds it. Rules about this repository's hand-written code go under "This repository's own rules" in those files. A change to any other rule belongs in the generator, and the SDKs for this API in other languages carry the same text for the shared ones.

## Layout

- `src/resources/` has a handle per resource, and `src/types/` mirrors it with params and models.
- `src/dispatch/` is the one request loop. `src/transport/` is the seam to the HTTP client and the timer.
- Hand-written: `src/helpers/`, `src/platforms/`, `src/credentials/` (but for `cache`), the `custom` modules of `src/dispatch`, `src/error` and `src/telemetry`, `src/lib.md`, `examples/` and `README.md`.
- Hand-written tests are in `tests/helpers.rs` and its folders, with shared fakes in `tests/common`.

## Rules for every change

- Check whether a line is generated before you change it, because hand-written code also sits inside generated files. `.claude/rules/generated-code.md` has the command. Fix generated behavior in the generator or the spec.
- Stable and beta are parallel copies. When you change one, check its twin.
- Follow the shape of the existing siblings, and extend a shared helper rather than copying it.
- Send what the caller passed, let the API validate it, and pass through data this version doesn't recognize. A permission or security decision treats an unrecognized value as a denial.
- Anything with a public path is public API. New things start as `pub(crate)`.
- Write no comment by default. Public items get a doc comment whose first line stands alone.
- A behavior change comes with a test that fails before it and passes after.

## Boundaries

- Run `./scripts/lint` and `./scripts/test` before you push.
- Never commit `.stats.yml`, `scripts/mock-spec.json.gz`, or another file only the generator writes. Avoid editing `.github/workflows`.
- Release automation writes the version and `CHANGELOG.md`. Add a file in `.changelog/` instead.
- Only a maintainer marks a change as breaking.
- Library code never panics on outside input, prints to stdout, or shows a credential in errors, logs or debug output.

## Where the rules are

- `.claude/rules/hand-written-code.md`: names, shapes, errors and docs of this crate's own code
- `.claude/rules/generated-code.md`: telling generated lines apart, design, comments
- `.claude/rules/client-library.md`: compatibility, options, requests, errors
- `.claude/rules/rust.md`: public API and style in Rust
- `.claude/rules/claude-sdks.md`: beta headers, platform clients, streaming, tools
- `.claude/rules/tests.md`: tests, fixtures and tripwires
- `.claude/skills/pull-request/SKILL.md`: checks, changelog entries, breaking changes, PR descriptions
