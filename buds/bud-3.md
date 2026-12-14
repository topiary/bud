---
bud: 3
title: WebAssembly support for the Topiary library
author: "@Xophmeister"
pr: 11
---

# WebAssembly support for the Topiary library

## Summary

Topiary's WebAssembly (WASM) build no longer compiles and, where it did,
supported only a subset of Topiary's features. This BUD proposes
restoring WASM support for the Topiary *library* (`topiary-core`) by
compiling Tree-sitter's own C runtime to `wasm32-unknown-unknown`,
which recent Tree-sitter releases support. This lets us delete the two
vendored crates that currently bridge to the JavaScript
`web-tree-sitter` library -- `topiary-tree-sitter-facade` and
`topiary-web-tree-sitter-sys` -- and, with them, almost all
target-specific code in Topiary. Grammars can be linked statically by
the consumer or loaded at runtime from `.wasm` files, via a new, small
loader crate.

## Motivation

The WASM build exists to serve the [Topiary Playground][playground],
which now lags far behind Topiary: it pins Topiary 0.5.1, whereas the
current release is 0.8.0. It cannot simply be bumped, because the WASM
build of Topiary itself is broken:

- `topiary-core` depends on `tree-sitter` on all targets. On `wasm32`,
  `tree-sitter` 0.26 now fails to build, by design, with an error
  directing users to upgrade to 0.27.

- `topiary-config` depends on `gix`, whose transitive dependencies do
  not build for WASM, and its target gating is inconsistent.

- The WASM half of `topiary-tree-sitter-facade` has drifted from what
  `topiary-core` uses. Language injections (via
  `#set! injection.language`), query coverage checking and query
  pattern positions are either missing or `unimplemented!()` on WASM.

- `topiary-web-tree-sitter-sys` binds the pre-0.25 `web-tree-sitter`
  API, which exposed a global `window.TreeSitter`. Modern
  `web-tree-sitter` is an ES module with a different API.

These are symptoms of a structural problem: the facade maintains two
implementations of every Tree-sitter type, one of which has no
consumer in this repository and no test coverage. It has drifted every
time core gained a feature. The architecture also has inherent costs:
Topiary and `web-tree-sitter` are separate WASM modules that can only
communicate through JavaScript, so every node access crosses that
boundary.

The original reasons for that architecture no longer hold:

1. Rust's `wasm32-unknown-unknown` target used a non-standard C ABI,
   which made it unsafe to link C code compiled by clang -- such as
   Tree-sitter, which passes structs by value -- into a Rust WASM
   module. Rust 1.89 adopted the standard ABI ([announcement][c-abi]).

2. `wasm32-unknown-unknown` has no C standard library. Tree-sitter 0.27
   ships its own minimal subset for this target and forwards C
   allocation to Rust's global allocator.

The Topiary CLI, language server and configuration have no need for a
WASM target. The motivating consumer is the playground, which is to be
rebuilt as a minimal, point-and-click IDE, without Nickel
configuration. This BUD is therefore limited to the library.

## Proposed design

### Scope

- `topiary-core` (and `topiary-queries`, which is only embedded
  strings) will build and run on `wasm32-unknown-unknown`.

- `topiary-cli`, `topiary-lsp`, `topiary-resolver` and `topiary-config`
  will be native-only. `topiary-config` in particular is excluded
  because Nickel is a very large dependency, which a WASM consumer
  should not have to carry. Its existing WASM gating will be removed,
  rather than repaired.

- Updating the playground is out of scope and will follow separately.

### One Tree-sitter runtime on all targets

`topiary-core` will use the `tree-sitter` crate directly on every
target. On `wasm32-unknown-unknown`, its C runtime is compiled into the
same WASM module as Topiary. This was verified with Tree-sitter 0.27.3:
a module containing the runtime, a statically linked grammar and Rust
code that parses and queries has no imports at all, and produces
correct results under Node.

Consequently:

- `topiary-web-tree-sitter-sys` is deleted.
- `topiary-tree-sitter-facade` is deleted. Once it has a single
  implementation, it is only a layer of passthrough wrappers; core will
  use `tree_sitter` types directly.
- The `cfg(target_arch = "wasm32")` alternatives in core (stubs and
  workarounds) are deleted. Core becomes target-agnostic.

### Providing grammars

`topiary-core` takes a `tree_sitter::Language` and is indifferent to its
origin. On WASM, a consumer can provide one in either of two ways.

**Statically.** The consumer compiles grammar sources into its own
build (e.g. a `build.rs` using the `cc` crate) and obtains each
grammar's `LanguageFn`. This requires nothing from Topiary.

**Dynamically.** A new workspace crate (working name
`topiary-wasm-loader`) loads `.wasm` grammars, as produced by
`tree-sitter build --wasm`, at runtime. Such grammars are
position-independent WebAssembly "side modules": they import their
memory, function table, stack pointer and a fixed set of libc functions
from whoever loads them. The loader:

1. reads the module's `dylink.0` section for its memory and table
   requirements;
2. reserves memory with the host's `malloc` and grows the host's
   function table;
3. instantiates the grammar against the host's memory, table, stack
   pointer and exported libc functions, then applies its relocations;
4. places the grammar's `tree_sitter_<name>` function in the host's
   table. On WASM, a C function pointer is a table index, so this index
   is a valid `LanguageFn`.

This is a narrow reimplementation of what Emscripten's dynamic linker
does inside `web-tree-sitter`. It was verified with a prototype that
loaded the JSON grammar and the Bash grammar (including its external
scanner) into a Rust host, with and without `wasm-bindgen`
post-processing, and parsed correctly.

The loader is structured as a functional core and an imperative shell.
Parsing `dylink.0` and matching a module's imports against the host's
exports are pure functions, testable natively; only instantiation
requires `js-sys` and `wasm-bindgen`. The crate is not one of the
workspace's default members and is not a dependency of any other
Topiary crate.

Loading is asynchronous, as browsers restrict synchronous compilation
of all but very small modules on the main thread. The public interface
is expected to be along the lines of:

```rust
pub async fn load(bytes: &[u8], symbol: &str) -> Result<tree_sitter::Language, LoadError>
```

### Implementation outline

Each step is a separate pull request:

1. Bump Tree-sitter to 0.27 (useful independently of WASM).
2. Retire `web-tree-sitter`: remove the facade's WASM implementation,
   core's WASM stubs, `topiary-config`'s WASM gating, and
   `topiary-web-tree-sitter-sys`.
3. Add CI that builds `topiary-core` for `wasm32-unknown-unknown` and
   runs a formatting smoke test with a statically linked grammar.
4. Remove `topiary-tree-sitter-facade`.
5. Add the WASM grammar loader crate.
6. Documentation.

CI is added before the facade is removed, so that refactor is guarded
by a WASM build throughout.

## Alternatives considered

**Repair the existing bindings.** Rewrite `topiary-web-tree-sitter-sys`
against the modern `web-tree-sitter` API and complete the facade's
WASM implementation. This keeps the two-module architecture and its
JavaScript boundary, keeps two implementations of every type that must
be kept in step, and maintains roughly 4,000 lines of vendored code that
upstream abandoned. It is more work than the proposed design for a worse
result.

**Keep the facade, native-only.** After removing its WASM half, the
facade could stay as a compatibility layer. It would add no behaviour,
only indirection and a crate to publish, so it is removed instead.

**Compile Topiary to `wasm32-unknown-emscripten`.** Emscripten provides
a libc and a dynamic linker, so grammars could be loaded as
`web-tree-sitter` does. However, the Rust Emscripten target is far less
used and supported than `wasm32-unknown-unknown`, has historically been
poorly supported by `wasm-bindgen`, and would impose the Emscripten
toolchain on every consumer. Since Tree-sitter now supports
`wasm32-unknown-unknown` directly, and dynamic loading is achievable
with a small loader, this is not necessary.

**Use Tree-sitter's `wasm` feature.** Despite the name, this feature
lets the *native* runtime load `.wasm` grammars by embedding wasmtime.
It cannot run in a browser and does not address this problem. (It may
be worth considering separately for the CLI, as a portable alternative
to compiled shared libraries.)

**Static linking only.** This would avoid the loader crate entirely.
However, it forces every grammar a consumer might want to be fixed at
build time; runtime loading allows, for example, a playground to fetch
grammars on demand. As the loader is small, independent and optional,
both are offered.

## Drawbacks

- Removing the facade is a breaking change to `topiary-core`'s public
  API, which currently exposes facade types (e.g. `Language::grammar`
  and some error types).

- Building for WASM requires a C compiler targeting `wasm32`. In
  practice this is clang; on Nix, an *unwrapped* clang, as the wrapper
  injects host-specific flags.

- Dynamic loading places requirements on the consumer's final
  artefact, which a library crate cannot impose: link arguments
  (`--export-table`, `--growable-table`, `--export=__stack_pointer`)
  and, if using `wasm-bindgen`, its `--keep-lld-exports` flag. The
  loader will detect their absence at runtime and say what is missing.

- A dynamically loaded grammar shares the host's memory, so a faulty
  grammar can corrupt the host. This is the same trust model as
  loading a native shared library. Memory given to a grammar is never
  reclaimed, as with native grammar loading today.

- Grammars whose external scanners use C library functions beyond the
  subset Tree-sitter provides will fail to link or to load. Only the
  JSON and Bash grammars have been tried so far.

## Backwards compatibility

- `topiary-core`'s public API changes from facade types to `tree_sitter`
  types. Downstream users constructing `topiary_core::Language` must
  pass a `tree_sitter::Language`; this is a straightforward change, and
  `tree_sitter::Language: From<LanguageFn>` covers the common case.

- `topiary-tree-sitter-facade` and `topiary-web-tree-sitter-sys` will no
  longer be published.

- `topiary-config`'s WASM-only `Language::grammar` is removed. It only
  worked with the playground's hard-coded paths and has not built for
  some time, so it is unlikely to have any users.

- The CLI and its configuration are unaffected, aside from the
  Tree-sitter 0.27 upgrade.

## Testing strategy

- CI builds `topiary-core` for `wasm32-unknown-unknown`.

- A smoke test, run under Node with `wasm-bindgen-test`, formats JSON
  in WASM with a statically linked grammar and the query from
  `topiary-queries`.

- The loader's pure core (`dylink.0` parsing, import matching) is unit
  tested natively, including a property-based encode/decode
  round-trip.

- The loader's shell is covered by `wasm-bindgen-test` under Node,
  loading two grammars built in Nix: one without an external scanner
  (JSON) and one with (Bash).

- The existing native test suite continues to cover core's behaviour;
  because there is now a single implementation, WASM behaviour does not
  need to be tested separately beyond the above.

## Documentation impact

- Topiary Book: a page on using `topiary-core` from WASM, covering
  static and dynamic grammar provision and toolchain requirements; an
  update to the web playground page's warning.

- Crate documentation for `topiary-core`, noting WASM support, and a
  README for the loader crate documenting host requirements and the
  trust model.

- CHANGELOG entries, including the breaking change.

## Unresolved questions

- The loader crate's name.

- Whether to make a final release of `topiary-tree-sitter-facade` and
  `topiary-web-tree-sitter-sys` with a deprecation notice, or simply
  stop publishing them.

- Whether `wasm_bindgen::function_table()` removes the need for the
  `--export-table` and `--keep-lld-exports` requirements. This will be
  established during implementation.

- How consumers should obtain `.wasm` grammars. This is outside the
  library's remit, but the documentation should make a recommendation.
  (`tree-sitter build --wasm` downloads a prebuilt WASI SDK; some
  grammar repositories also publish `.wasm` builds with their
  releases.)

<!-- References -->

[c-abi]: https://blog.rust-lang.org/2025/04/04/c-abi-changes-for-wasm32-unknown-unknown/
[playground]: https://topiary.tweag.io/playground
