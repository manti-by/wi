---
title: 'Split the page-not-found state from the traversal rejection'
date: '2026-11-30'
type: implementation
status: resolved
session_id: ses_dd3d5d6c6ffeaMbWkO5dgp2WQ1
services: [tools, error, page]
branch: opencode/feature/distinguish-page-not-found
tickets: []
tags: [mcp, errors, tooling, not-found, path-resolution]
related: [2026-10-14-differential-testing-parity.md, 2026-10-14-wi-mcp-server.md]
---

# Split the page-not-found state from the traversal rejection

## TL;DR

`wiki_get_page` used to answer an absent page and a rejected escape attempt with
the same fused message, `Error: page not found or path outside wiki directory:
<name>`, because `resolve_page` returned `Option<PathBuf>` and lost the reason.
It now returns `Result<PathBuf, ResolveError>` and the tool reports `Error: page
not found: <name>` or `Error: path outside wiki directory: <name>`, so the
special not-found state is visible on its own. The Python reference still emits
the fused message and needs the same change.

---

## Overview

The fused message is not cosmetic. An agent that passes `README.md` (a real file
at `wiki/README.md`, not in `wiki/pages/`) and an agent that passes
`../../etc/passwd` received identical text, so neither the caller nor a human
reading the logs could tell "the wiki does not contain that page" from "the name
was rejected". In Demetra's recorded sessions, 19 `wiki_get_page` calls failed
this way — `README.md` (10), `QUESTIONS.md` (5), renamed or archived pages (4) —
and every one was a genuine missing page, not a traversal attempt. The fused
message made those look like a server fault.

## Step 1 — The resolver keeps the reason

**File:** `src/page.rs`

`resolve_page` returned `Option<PathBuf>`, so both branches collapsed to `None`.
It now returns `Result<PathBuf, ResolveError>` with two reasons:

```rust
pub enum ResolveError {
    OutsideRoot,
    NotFound,
}
```

Containment is still checked, but in two passes, and the order is the fix:

1. A lexical pass folds `..` and `CurDir` and rejects any path that leaves the
   root. It has to run first because a non-existent target cannot be
   canonicalized: `../secret.md` must report an escape even when `secret.md` is
   absent.
2. The canonicalized pass keeps the original security guarantee, catching a
   symlink inside the root that points out of it.

## Step 2 — The tool errors are distinct

**File:** `src/error.rs`

`ToolError::PageNotFound` no longer covers both cases; a second variant carries
the escape:

```rust
#[error("Error: page not found: {0}")]
PageNotFound(String),

#[error("Error: path outside wiki directory: {0}")]
PageOutsideRoot(String),
```

**File:** `src/tools.rs`

`get_page` maps `ResolveError` onto those variants:

```rust
let path = match resolve_page(&self.root, name) {
    Ok(path) => path,
    Err(ResolveError::OutsideRoot) => return Err(ToolError::PageOutsideRoot(name.clone())),
    Err(ResolveError::NotFound) => return Err(ToolError::PageNotFound(name.clone())),
};
```

## Test Results

```console
make ci      cargo fmt --check + clippy --all-targets + 81 tests passed
make smoke   stdio and HTTP sessions passed, including traversal rejection
```

New coverage: a missing page is `PageNotFound` with the exact new text, an
escaping name is `PageOutsideRoot` with its own text, traversal through a
non-existent target is still an escape, an absolute path is an escape, and an
empty name is a missing page.

## Follow-ups

- **The Python reference still fuses the message.** `manti-by/odin`
  `mcp_server/tools/wiki.py` returns `None` from `resolve_page` and cannot
  distinguish the cases, so a parity diff on this error will fail until it gets
  the same split.

## References

- Related: [[2026-10-14-differential-testing-parity]]
- Related: [[2026-10-14-wi-mcp-server]]
