---
paths:
  - "src/helpers/**"
  - "src/platforms/**"
  - "src/credentials/**"
  - "src/**/custom*"
  - "src/lib.md"
  - "examples/**"
  - "README.md"
  - "Cargo.toml"
---

## This repository's own rules

### Overview

- These rules cover all hand-written parts of the crate.
- Anthropic's client library for the Claude API. Programs import it as `anthropic`.
- `src/helpers/`, `src/platforms/`, `src/credentials/` (but for `cache`), the `custom` modules of `src/dispatch`, `src/error` and `src/telemetry`, `src/lib.md`, `examples/` and `README.md` are hand-written. A helper adds methods to a generated type from its own file, in an `impl` block.
- A file's path is its module's path, but for the stream types in `src/helpers/messages` and their beta aliases in `src/helpers/streams.rs`, which are public in `streaming`. Helpers for what is in beta are under `helpers::beta`. One with a stable twin has the twin's name with `Beta`, as `BetaMessageStream` has. Code that several helpers share is in `src/helpers/internal/`.
- Each cloud platform is a module under `platforms` with its own `Client`, behind a cargo feature. A maintainer lists in the generator's config the methods it supports. Features are additive, and the docs show the feature that each item needs.

### Layout and formatting

- A module that has a folder is `foo/mod.rs`, never `foo.rs` beside `foo/`.
- Imports from one crate are one `use` statement (rustfmt's `imports_granularity = "Crate"`).
- What is inside `json!` is formatted as JSON: `{ "a": 1 }` on one line if it fits, else one key or item on each line.
- No `#[path]`. An `allow(dead_code)` has a reason that says when it can go.

### Names and shapes

- A value is built with `new(required…)` and setters named after the field. `tools([…])` replaces a list, and `add_tool(…)` appends to it.
- Streams (`auto_pager()` and `pages()` too) are read with `try_next().await?`, and are `Stream`s too. Dropping one cancels it.
- A helper that sends one request returns a `Call`.
- A trait that callers implement has methods that return `impl Future + Send`, so that they write `async fn`. Its inputs come in one request or context value, which can gain fields. A trait that only this crate implements is sealed.
- What cannot be right does not compile. A setter is on the struct of a variant, never on the enum, and a state that callers can see is a type or an enum, never a private flag.
- No helper for what Rust can already say: no `as_x()` or `is_x()` for a variant of a union (callers `match`), and `From`, `TryFrom` or `Into` before a name of our own.
- `TryFrom` checks, and `from_raw` is the visible way not to. `From` cannot fail and loses nothing, unless its docs list what it drops. A stable request type and its beta copy have no public conversion.
- A helper does not clean up, guess or repair, unless its docs say so: a reply goes back into a request as it came, and one that does not fit its type is an error.
- A cost is asked for at the call, as with `accumulate()`. What clones or buffers says so in its docs.
- Leave room for the next option. A positional argument is something the call can't do without; a timeout, a limit or a switch is a setter on a builder or on the future. What a caller implements or passes (a trait method, a closure) takes one request or context type of ours that can grow, and returns a type of ours where the answer may grow. No tuples for values that may gain a part, and a `bool` only as the one argument of a setter named after it.
- Stable and beta share one generic type, whose type parameter never has to be written. What cannot be generic is written out twice, a long beta copy in a `beta.rs` beside it. New code does not use a macro for this, and has no `macro_rules!` where plain code will do, because users read it.
- Time comes from `crate::time`, which also works on wasm. Waits come from the client's `AsyncSleep`.

### Errors

- A function returns the narrowest error that it can fail with, without variants that it cannot return: `CallError` if it sends a request, `StreamError` or `BodyError` if it reads a response, `ParseJsonError` if it only parses. All convert into `anthropic::Error`.
- A separate family of failures is an enum that derives `thiserror::Error`, or an opaque `…Error` with `kind()`. It converts into `Error`, as `Other` unless a variant fits.
- A log event names one of the targets in `src/lib.md`. A duration is a number in a field that ends in `_ms`.
- A message may include its cause. `source()` then skips what the message repeats (`error::source_after`), and `Error::downcast_ref` still finds it.
- An error event in a stream is an `ErrorEvent`, which has no `status()`, but `kind()` follows its code or type. This takes the place of the shared rule that such an event never gets the class for a status.

### Docs and examples

- The repo has no guides. How to use the SDK is on its page of the docs site, and what a caller must know about an item is in the item's docs, in a line or two. Every code block compiles, and wrappers are hidden lines.
- Docs, comments and messages are written for two readers: an SDK engineer who knows little Rust, and a Rust engineer who is new to this API. Use full sentences and the standard technical terms (returns, deserialize, symlink, localhost, cancel safe), as the docs of tokio or reqwest do.
- Each public item's docs stand alone, because an editor's hover shows nothing else. Name or link a product term on first use ("message batch", not "the batch"). Repeat a noun where a pronoun could mean two things. Give each case its own sentence, list three or more conditions as bullets, and say what follows from a rule: what fails, and what to do instead.
- One word for one thing: a *response* answers an HTTP request, and a *reply* is the model's message. A *call* covers all its *attempts*. A field is *missing* or *has the wrong type*. The API *rejects* a request, and a *refusal* comes from the model. Write *directory*, *symlink*, *platform*, *supports* and *queued*.
- Examples are few and short, about one for each helper. An example opens with one `//!` sentence and the command that runs it, and has an entry in `Cargo.toml`.
- A new cargo feature gets a row in `src/lib.md`.
