---
paths:
  - "src/**"
  - "examples/**"
  - "tests/**"
---

## Rules the Claude SDKs share

### Stable and beta

- Stable and beta are parallel copies: the generated types, and the hand-written helpers over them. When you change one, check whether its stable or beta twin needs the same change.
- The ways to create a message are copies too. Behavior added to `create` usually belongs on the streaming, parsing, and tool-runner entry points.

### Headers

- The headers that hold a list are `anthropic-beta` and `x-stainless-helper`, both comma-joined. Merge `x-stainless-helper` through the existing helper.
- A method for a beta API adds that API's `anthropic-beta` value by default, joined with the caller's betas. A helper that needs a beta adds it the same way. It doesn't ask the caller to add it.
- The `x-stainless-helper` values are shared with the other SDKs, and telemetry matches on them, so don't rename one.
- Matching the other SDKs also covers header semantics, model-visible strings, and helper shapes such as the accumulated stream returning the non-streaming `Message`. Where this SDK has them, it covers client-side policies such as the non-streaming `max_tokens`/timeout guard too.

### Errors

- An error body has `error.type`, `error.message`, and `error.details`, and `error.details.error_code` names the specific failure. Every error for an API response exposes all four, whichever class it is.
- An `error` event in a stream arrives after a 200 response, so it never gets the class for a status or a code. Tell those failures apart by the `error.type` in the event.

### Models

- Examples use a current model ID, or the generated constant for one. Bedrock examples use an inference-profile model ID (a `global.` prefix, or a regional one such as `us.`).

### Platform clients

- Protocol translation for a platform (`model` into the URL, `anthropic_version` and `anthropic_beta` into the body) is mapping, not rewriting the request.
- A platform client never sends a first-party credential (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, a profile) to the platform's host.
- A resource a platform doesn't serve is left off the client's type, or fails with an error that says so.
- The platform clients each resolve credentials and translate requests, so they are copies as well.

### Streaming and tools

- The accumulators copy the `message_delta` fields by hand, and a missed field is dropped quietly, so that list needs a tripwire test. When codegen adds a field, handle it for stable and for beta, then update the tripwire.
- Apply a `message_delta` field only when it is present. An omitted key keeps the earlier value, and a present one replaces it, even an empty list. A `null` usage counter counts as omitted.
- Not every block has deltas. Some arrive complete in `content_block_start` (`redacted_thinking`, server-tool and MCP tool results), others as a placeholder plus one delta (compaction), and new block types keep appearing. So default to passing a whole block through.
- A failure inside a tool isn't an SDK failure. The tool runner sends it to the model as an `is_error` tool result.
