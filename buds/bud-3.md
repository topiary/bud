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
loader crate. `topiary-core` will additionally be built and tested for
`wasm32-wasip2` and `wasm32-wasip3`, laying the groundwork for Topiary
to be offered as a WebAssembly component in future.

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
  strings) will build and run on `wasm32-unknown-unknown`,
  `wasm32-wasip2` and `wasm32-wasip3` (see [Targets](#targets)).

- `topiary-cli`, `topiary-lsp`, `topiary-resolver` and `topiary-config`
  will be native-only. `topiary-config` in particular is excluded
  because Nickel is a very large dependency, which a WASM consumer
  should not have to carry. Its existing WASM gating will be removed,
  rather than repaired.

- Updating the playground is out of scope and will follow separately.

- Offering Topiary as a WebAssembly component, with a WIT interface,
  is out of scope. This BUD ensures `topiary-core` is ready for it; the
  interface itself warrants its own proposal.

### Targets

`wasm32-unknown-unknown` has no standard host interface: the host, in
practice JavaScript via `wasm-bindgen` glue, defines everything. WASI
is a standard system interface for WebAssembly, and the
`wasm32-wasip2` and `wasm32-wasip3` targets produce *components*, whose
interfaces are described in WIT and which any component host (e.g.
wasmtime in Rust, Python or Go; jco for JavaScript) can use without
bespoke glue. The targets serve different consumers, so all are
supported:

- **`wasm32-unknown-unknown` is the primary target.** It is the direct
  route into browsers, via `wasm-bindgen`, and the only target on which
  grammars can be loaded at runtime (see below).

- **`wasm32-wasip2` and `wasm32-wasip3` are built and tested in CI.**
  Once the facade is gone, `topiary-core` needs nothing specific to
  either target, and they share all source, so the cost is a CI job
  and a test per target. In exchange, Topiary is ready to be packaged
  as a component -- usable from many languages and sandboxed by
  construction -- without further work on the library. On WASI,
  Tree-sitter and grammar scanners also link against the full
  wasi-libc rather than Tree-sitter's minimal libc subset.

  `wasm32-wasip3` became a tier 2 Rust target in Rust 1.100
  ([rust-lang/rust#161940][wasip3-tier2]) and is a superset of
  `wasm32-wasip2`. Its principal addition, native asynchronous
  interfaces, offers little to a synchronous formatter, but it is where
  the component ecosystem is heading, so a future WIT interface would
  likely target it. `wasm32-wasip2`, meanwhile, runs on a wider range
  of hosts today, and its JavaScript transpilation does not depend on
  JavaScript Promise Integration (JSPI). Both are kept for now; one can
  be dropped later if it ceases to earn its keep.

Any target distinction that remains necessary -- only in the loader
crate's `wasm-bindgen` shell -- must use `target_os` (`"unknown"`
versus `"wasi"`) rather than `target_arch`: today's
`cfg(target_arch = "wasm32")` gating is also true on WASI, which is
one reason the current WASM build cannot work there either.

### One Tree-sitter runtime on all targets

`topiary-core` will use the `tree-sitter` crate directly on every
target. On `wasm32-unknown-unknown`, its C runtime is compiled into the
same WASM module as Topiary. This was verified with Tree-sitter 0.27.3:
a module containing the runtime, a statically linked grammar and Rust
code that parses and queries has no imports at all, and produces
correct results under Node. Likewise, on both `wasm32-wasip2` and
`wasm32-wasip3`, a prototype in which `topiary-core` formats JSON with
a statically linked grammar produces correct results under wasmtime
and, after `jco transpile`, under Node.

Consequently:

- `topiary-web-tree-sitter-sys` is deleted.
- `topiary-tree-sitter-facade` is deleted. Once it has a single
  implementation, it is only a layer of passthrough wrappers; core will
  use `tree_sitter` types directly.
- The `cfg(target_arch = "wasm32")` alternatives in core (stubs and
  workarounds) are deleted. Core becomes target-agnostic.

### Providing grammars

`topiary-core` takes a `tree_sitter::Language` and is indifferent to its
origin. On `wasm32-unknown-unknown`, a consumer can provide one in
either of two ways. On the WASI targets, only static linking is
possible: a component's memory is encapsulated and WASI provides no
means of instantiating modules, so grammars must be included when the
component is built.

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
requires `js-sys` and `wasm-bindgen`, and is only built for
`wasm32-unknown-unknown`. The crate is not one of the workspace's
default members and is not a dependency of any other Topiary crate.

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
3. Add CI that builds `topiary-core` for `wasm32-unknown-unknown`,
   `wasm32-wasip2` and `wasm32-wasip3`, and runs a formatting smoke
   test with a statically linked grammar on each.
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

**Target WASI only.** `wasm32-wasip2` or `wasm32-wasip3` could replace
`wasm32-unknown-unknown` altogether. However, grammars could then never
be loaded at runtime, and browsers -- the motivating consumer -- would
depend on `jco transpile` and WASI shims, which jco describes as
experimental for browsers, rather than `wasm-bindgen`. Supporting all
three targets costs little, as `topiary-core` has no target-specific
code.

**Only one WASI target.** Either `wasm32-wasip2` or `wasm32-wasip3`
alone would halve the WASI CI cost. However, the targets serve
different hosts today (see [Targets](#targets)), and the marginal cost
of the second is small. Should the budget require it, `wasm32-wasip2`
is the one to drop.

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
  injects host-specific flags. The WASI targets additionally require
  wasi-libc headers and the target's Rust standard library.
  `wasm32-wasip3` also requires C code to be compiled with LLVM 23
  (as its ABI keeps the stack pointer in a component-model context slot
  rather than a global), and so requires Rust 1.100 or later. A
  mismatched clang fails at link time, rather than silently.

- Three WASM targets in CI rather than one. They share almost all code,
  but `wasm32-unknown-unknown` and WASI exercise different C standard
  libraries (Tree-sitter's subset versus wasi-libc), so both kinds are
  tested; the two WASI targets differ in ABI and host interfaces.

- Dynamic loading places requirements on the consumer's final
  artefact, which a library crate cannot impose: link arguments
  (`--export-table`, `--growable-table`, `--export=__stack_pointer`)
  and, if using `wasm-bindgen`, its `--keep-lld-exports` flag. The
  loader will detect their absence at runtime and say what is missing.

- A dynamically loaded grammar shares the host's memory, so a faulty
  grammar can corrupt the host. This is the same trust model as
  loading a native shared library. Memory given to a grammar is never
  reclaimed, as with native grammar loading today.

- On `wasm32-unknown-unknown`, grammars whose external scanners use C
  library functions beyond the subset Tree-sitter provides will fail to
  link or to load. Only the JSON and Bash grammars have been tried so
  far. (This does not apply on the WASI targets.)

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

- CI builds `topiary-core` for `wasm32-unknown-unknown`,
  `wasm32-wasip2` and `wasm32-wasip3`.

- A smoke test formats JSON in WASM with a statically linked grammar
  and the query from `topiary-queries`. The same test runs on all
  targets: under Node with `wasm-bindgen-test` on
  `wasm32-unknown-unknown`, and as an ordinary Rust test under wasmtime
  on the WASI targets.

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

- Topiary Book: a page on using `topiary-core` from WASM, covering the
  supported targets and when to use which, static and dynamic grammar
  provision, and toolchain requirements; an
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

- The use cases for, and shape of, a WIT interface for Topiary as a
  component (e.g. which operations to export, and which grammars to
  bundle). This is deferred to a future proposal.

- Whether to keep `wasm32-wasip2` once WASIp3 hosts are widespread, and
  which WASI version a future WIT interface should target.

<!-- References -->

[c-abi]: https://blog.rust-lang.org/2025/04/04/c-abi-changes-for-wasm32-unknown-unknown/
[playground]: https://topiary.tweag.io/playground
[wasip3-tier2]: https://github.com/rust-lang/rust/pull/161940
