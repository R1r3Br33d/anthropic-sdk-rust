---
paths:
  - "src/**"
  - "tests/**"
  - "scripts/**"
  - ".github/**"
  - "Cargo.*"
  - "*.md"
---

## Rules every generated repository shares

### Generated and hand-written code

- Most of this repository is generated from the OpenAPI spec, and hand-written code sits on top. Generated files carry no marker comment, and hand-written methods, imports, and whole blocks sit inside many of them. So a file's location doesn't tell you who owns a given line.
- Check whether a line is generated before you change it. A commit the generator produced carries a `Stainless-Generated-From: <sha>` trailer, and a hand-written commit has none. The SHA is the generator's own output for that commit, with no hand-written code in it. Find the latest one with `git log -1 --grep='^Stainless-Generated-From: ' --format='%(trailers:key=Stainless-Generated-From,valueonly)'`, fetch it with `git fetch origin <sha>`, and diff a file against it with `git diff <sha> -- <path>`. Lines that appear only on your side are hand-written. If the line you want to change is in the generated commit, the fix probably belongs in the generator.
- New generator output is merged with hand edits, so an edit to a generated file survives regeneration but can conflict with it. What matters is where the lines go, not how many there are. Changing lines the generator writes, such as a method's parameters or how it builds the request, is likely to conflict the next time the spec changes. Adding lines of your own, such as a new file, a new method, or a block in a method body, is usually fine, even a large one.
- When you resolve a conflict with a codegen push, don't bring back code the generator removed.
- Fix generator-owned behavior in the generator or the spec. If a local patch has to land first, say in the PR that the real fix is upstream. A real response the generated types can't represent (a missing field, an unknown enum member, a nullability mismatch) is a spec bug. Broken generated plumbing (request building, retries, SSE decoding, serialization) is a generator bug.
- The generator also writes `REVIEW.md`, and every rule in `.claude/` except those under "This repository's own rules".
- The generator writes workflows under `.github/workflows` as well. Avoid editing one, because a change tends to conflict with the next codegen push.
- Don't add a comment that marks code as hand-written or as generated. Remove one from a block you are already editing.
- Don't commit `.stats.yml`, `scripts/mock-spec.json.gz`, or any other file only the generator writes. They conflict with the next codegen push.

### Design

- Ask how the repository already does it. A new sibling follows the shape of the existing ones. Extend a shared helper rather than writing a copy in a feature's folder.
- Inline a helper that has one caller. When you extract a helper, move every existing caller to it in the same PR.
- Prefer generated types to hand-written copies. Where this language generates constants, use them instead of string literals.
- Prefer code that passes through what it doesn't handle, so that it needs no complete list of generated fields, variants, or names. A list needs a tripwire test (see Tests) only where a missed member would cause a bug, such as a new field dropped quietly.
- Add a cache only for a cost you have measured, and give the number in the PR.
- Type safety comes first. Going around the type system is occasionally necessary, but it is usually a sign that something should be restructured.
- Name things for what they mean, not how they are built.
- Order a file by importance. What a reader came for goes at the top, and small internal helpers go at the bottom.

### Comments and docs

- Write no comment by default. When one is needed, keep it to a line or two that states a non-obvious why. Prefer a clearer name to a comment.
- Never restate the code, narrate its history, record tracked work, or note what another SDK does.
- Public API gets a doc comment. Update it, and any Markdown guide that covers the feature, when the behavior changes.
- Don't add documentation to `README.md`, or links to individual docs pages or to Markdown guides in the repository. Its only documentation link is the one to the docs site, and documentation goes there.
- Check a claim such as "the API rejects X" against the official API docs before you write it in a comment, an error message, or a PR. A third-party page or a bug report isn't a source.
