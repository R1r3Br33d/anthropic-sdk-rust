---
paths:
  - "src/**"
  - "examples/**"
---

## Rules every client library shares

These rules are about the design of a client library. They don't depend on the language either. A helper, below, is hand-written public code built on the generated client.

### Public API and compatibility

- Anything a user can reach without going through a private or internal name is public, documented or not. So new things start private, and are made public on purpose.
- Don't make something public unless users need it. Every public name has to be supported from then on. A helper, constant, or option stays private when only the SDK uses it, even if exposing it would be convenient.
- Runtime behavior is the contract. A runtime change users could depend on is breaking even when no signature changes, and no check sees it.
- With a new feature switched off, nothing changes: the requests, the responses, and the errors are the same as before the feature existed.
- New implicit behavior ships with a way to turn it off.
- A rename or removal keeps the old name as a deprecated alias. A behavior change users could depend on waits for a deprecation cycle or the next breaking release (a major version, or a minor one below 1.0).
- Retiring an option before a breaking release means keeping it working, marking it deprecated the way this language does, and removing it at the next one. Fail when it's passed only if the old behavior can't be honored at all.
- A deprecation names the replacement.
- Don't ship a deprecated alias for something that was never released. Rename it.
- A breaking release is rare and a maintainer's call. A small, technically breaking change doesn't warrant one. Describe the compatibility impact in the PR instead of asking for one.
- Where CI runs `detect-breaking-changes`, it checks the generated tests from a base against your branch. The base is the `breaking-change-baseline` tag when the repository has one, otherwise `main`. Where the repository also keeps a separate branch for the next release, a branch with commits of its own uses the commit where it left that branch instead, so a break that is already there doesn't fail it. If one of the branch's own commits has a `breaking-change-baseline-<name>` tag, that commit is the base. With neither a tag nor `main`, the job skips.
- Where CI runs `detect-breaking-changes`, it misses most breaks in hand-written API, and all changed defaults and newly rejected inputs. Call those out yourself.
- If your PR targets a branch other than the one for the next release and `detect-breaking-changes` fails the same way there, the break comes from that branch.
- Avoid a new runtime dependency unless it's absolutely necessary. An optional integration doesn't add its dependency for users who don't use it.
- Where an optional dependency can be missing at runtime, the code that needs it fails with an error that names the package to install.

### Options

- There is one way to do each thing. Don't add a second option or function that does what an existing one already does.
- An option name can't change after release, so get it reviewed before the helper ships.
- If two settings can contradict each other, look for one setting with more values that removes that state.
- An on/off option accepts both values, so that a caller can turn a client-level setting off for one request.
- The environment never overrides a value the caller set on purpose, unless the caller asks it to.
- The doc comment of an option that has a default says what the default is.

### Requests and responses

- Send what the caller passed. Don't hoist, merge, reorder, default, or drop parts of a request the caller built.
- Let the API validate. It rejects media types, lengths, and formats it doesn't support, and the caller gets an actionable error. A client-side check is for something the API never sees, such as the size of a local file. If the client needs a cap for its own safety, make the cap configurable.
- Parse, don't validate. Leave type checking to the language's type checker, and don't reject a response the SDK could hand to the user. Check a value's type at runtime only where the code can't go on without knowing it, such as an error code that must be a string to dispatch on. Otherwise pass the value along as-is, whether it came from the API, including a model's tool input, or from a caller whose types cover it, even in a language that doesn't enforce types. A clearer error for a value that would fail anyway isn't a reason.
- Before you add a runtime type check, such as `typeof`, `isinstance`, `is_a?`, `respond_to?`, `instanceof`, `is_string`, or a helper that takes an untyped value and narrows it, find what real input reaches it and whether the rest of the SDK checks the same value, and name both in the PR description. Being more idiomatic or more robust isn't a reason, and neither is a review bot's finding.
- The two rules above don't cover a `null` check on an optional value, a value that decides a security or permission question, a tool runner parsing a model's tool input into the tool's declared type, or reading into an error body that may not be an object, where that read would otherwise throw, though the fields it reads still pass through as-is.
- Never fail on data this version doesn't recognize. The API adds enum members, union variants, and fields, and a new one has to flow through the user's process. Handle the cases you know and pass the rest through untouched, above all in streaming and middleware code, where a failure tears down the caller's response.
- A permission or security decision is the exception. It treats an unrecognized value as a denial.
- When API output goes into a new request, carry the raw data across. Rebuilding it from typed properties drops whatever this version doesn't model.
- Don't send `null` for a value you mean to omit. Leave the key out, because the API can treat the two differently.
- An empty list is a real value. Don't treat it as absent.
- A helper never changes a list or map the caller passed. Copy it first.
- A header that holds a list is appended to and de-duplicated, not overwritten.
- A header that holds one value is replaced, not appended to, so that it is never sent twice.
- A retry loop in a helper follows the client's rules: 408, 409, 429, and 5xx are retryable, delays have jitter, and delays are capped.

### Errors

- A failure a caller may want to handle separately has a type or value they can match on, following this SDK's existing error design.
- Reuse the existing error types before you add one. A family of related failures can have its own type.
- Generated code maps a response to an error, by its HTTP status and, where the spec declares error codes, by its code. A code this version doesn't know gets the error for its status. Leave that mapping to it.
- The error for a status or a code is generated from the spec, so don't hand-write one. A new one is a spec change.
- Keep the original error as the cause.
- Error text is actionable. It names the option, where its value came from, and the fix. Each failed check has its own message, with the actual value in it unless that value is a secret.
- Two options that conflict are an error, not a warning. Rejecting an option the SDK used to ignore is a breaking change, so deprecate it first.
- Never tell failures apart by matching the text of an error. That text changes without notice.
- Keep secrets out of errors, logs, and debug output.
- Library code never prints to stdout.

### Library design

- Much of the hand-written logic exists more than once, for example once for each way to send the same request. A fix to one copy goes to the others in the same PR. Sharing the logic through an internal helper beats keeping copies in step.
- Match the other SDKs on behavior: helper and option names, defaults, wire values, retry rules, credential precedence, and environment variables. Take structure, naming style, and API shape from this language. Put a divergence in the PR description, not in a code comment.
- Something presented as immutable can't be changed by the caller. Don't hand out a reference that lets them.
- A helper that makes requests hangs off the resource it belongs to.

### Examples

- An example is a runnable program against a real backend. It uses only the public API, reads credentials and configuration from the environment, and has no debug output or workarounds.
- A new public helper usually comes with an example.
