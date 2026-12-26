---
paths:
  - "**/*.rs"
  - "Cargo.toml"
---

## Rust

### Overview

- `src/resources/` has a handle per resource, with its methods. `src/types/` mirrors it, with each method's params and the models.
- `src/dispatch/` is the one request loop: headers, retries, deadlines, redirects and error mapping. Every method goes through it.
- `src/transport/` is the seam to the HTTP client and the timer. The crate builds without reqwest and tokio, so nothing outside the `reqwest` and `rt-tokio` features names them.
- The version lives in `Cargo.toml` and `Cargo.lock`. A dependency of generated code is changed in the generator. Other features, dependencies and examples are added to `Cargo.toml`, with dependencies sorted by name; then run `./scripts/lock`.

### Build, test, lint

- For a quick check, the tools to call directly are `cargo fmt`, `cargo clippy` and `cargo test`. `./scripts/lint` and `./scripts/test` also run without the default features.
- `tests/resources` needs the mock server. With `SKIP_MOCK_TESTS=true`, its tests return at once and check nothing. Everything else in `tests/` needs nothing running.
- The README's examples compile as doc tests, and so do the ones in doc comments.
- The oldest compiler is `rust-version` in `Cargo.toml`. CI builds with it.

### Public API

- Anything with a public path from the crate root is public. New things start as `pub(crate)`.
- Public structs and enums are `#[non_exhaustive]`, or have private fields, so that a new field, variant or enum value is no break. An enum or a union keeps what it doesn't know in `Unknown` (`Other` where the spec allows any text).
- A reply is checked when it is read, since a plain field can't say that nothing came. For the generated types this takes the place of the shared rule against rejecting a response; helpers add no checks of their own, and a long-running one reads leniently. A field that the spec makes required on a released type goes in `kept_optional`.
- A type that requires two or more values has a `builder()`, which sets each by name, and no `new()`. A type whose only value is a boolean, a date or nullable has no `new()` either. A tagged union that callers send has a function for each variant that takes at most four values, no two of one type, such as `ContentBlockParam::text("Hi")`. The spec's `x-stainless-rust-positional-constructor` makes exceptions. `new()` takes what is required, as `impl Into<…>`, in the spec's order. JSON beside another value is exact. What is optional is a chained setter, which usually takes an `Option` too. A number or boolean that is sent takes its exact type, because `true` converts into a number. A method takes one argument, its params, so that an optional parameter can be added later.
- A public type is `Debug`, and `Clone`, `Send` and `Sync` where it can be. A future that a method returns is `Send`. `src/lib.rs` asserts the ones callers rely on.
- A method takes `impl IntoParams<Params>` and does not clone params that it only reads. One whose body is not JSON, such as an upload, takes `Params` or `impl Into<Params>`.
- Deprecate with `#[deprecated(note = "use …")]`.
- Types from another crate in the public API tie our major version to theirs. Add one only on purpose.

### Errors

- Library code doesn't panic on what the API, the network or the environment gives it.
- A message says what happened in lower case, without a full stop.
- `Debug` and `Display` never show a credential.

### Style notes

- A module with child modules is `foo/mod.rs`, not `foo.rs` beside `foo/`.
- One `use` for each crate, in examples too. `./scripts/format` combines them in code; a plain `cargo fmt` does not.
- `json!` is laid out like JSON: `json!({ "a": 1 })` on one line if it fits, else one key a line. rustfmt leaves it alone.
- In the library, `unsafe` is forbidden and `clippy::pedantic` is on. The crate's exceptions are in `src/lib.rs`, each with its reason. Another `allow` goes on the one item it is for.
- Public items have a doc comment whose first line stands alone, because an editor's hover shows it first. `# Errors` names what can go wrong.
- Doc links are written `` [`Type`] ``, so that rustdoc checks them.
- Examples use `?`, not `unwrap`.
- A value from a set that we know is an enum, not a string that code compares.
- Write a message where it is printed or returned, not in a `const`.
