---
paths:
  - "tests/**"
  - "scripts/tripwires"
  - "scripts/test"
  - "src/**/tripwires/**"
---

## This repository's own rules

### Tests

- Hand-written tests are one binary, `tests/helpers.rs`, with a folder for each subject. A test gets a file of its own only if it sets process-wide state. Shared fakes and fixtures are in `tests/common`.
- A tripwire is a test that fails, never a build of the library that fails. Code treats a generated variant, field or enum value that it doesn't name like an unknown one (`_`, `..`), and `src/helpers/tripwires/mod.rs` checks the lists, or a test named `tripwire_…` beside a list that is private to its module.
- A tripwire that a change of the API can set off is marked `#[ignore]`, so that it doesn't fail a pull request or a branch with an early version of the API. Its name or module contains `tripwire`. `./scripts/tripwires` runs these, and CI runs it on `synced/published` only, so run it yourself when you change a list.

## Rules every generated repository shares

### Tests

- A behavior change comes with a test that fails before it and passes after. Test both sides of a guard, and check that the setup really reaches the path in the test's name.
- Test behavior through the public API with HTTP mocked. For code that shapes a request, assert on the wire request: method, path, headers, and body.
- The generated tests for API methods only check shapes against the mock server. A behavior test for hand-written code goes in a hand-written file.
- Cover every copy of logic that exists more than once.
- Build fixtures from what the server sends. Keep keys and IDs in them obviously fake.
- In a stream fixture, leave out a key the server omits rather than setting it to `null`.
- Cases that differ only in input share one parameterized test.
- A test that changes an environment variable or other process state puts it back.
- A tripwire test asserts no behavior. It compares a hand-written list with the generated type the list was derived from, and fails when the spec changes one without the other. Its failure message or comment names the hand-written code to update.
- The compiler or type checker can be the tripwire. A list that it already checks against the generated type needs no test.
- Tripwires are a stopgap. The goal is for the generator to emit anything that depends on generated output, and each tripwire goes away once it does.

## Rust

### Tests

- Generated code is tested by generated tests, so a test of it is added in the generator. Hand-written tests are for hand-written code.
- A test of what goes on the wire starts a scripted server from `tests/support` and asserts on the request it got.
- A test that must also run without reqwest uses `transport::mock`: `MockHttpClient` for the answers, and `InstantSleep` for the waits.
