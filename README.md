# AlloyScript

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

AlloyScript is a small dynamically typed scripting language with an interpreter written in Rust. The lexer, Pratt parser and tree-walking evaluator live in one crate with no external dependencies.

It was built for [Photon](https://github.com/oguntimehinolamide12-lgtm/photon) apps, plugins and workflows. Inside the Photon daemon, programs get a capability-scoped `photon.*` host API (agent sessions, browser search and fetch, SQLite reads) and hard limits on fuel, call depth and wall-clock time.

## Quickstart

```sh
git clone https://github.com/oguntimehinolamide12-lgtm/alloyscript.git
cd alloyscript
cargo run --release -p alloyscript-cli -- run examples/fib.as
cargo test --workspace
```

`alloyscript-cli` has `run`, `check` and a persistent REPL:

```sh
alloyscript run examples/loops.as
alloyscript check examples/fib.as
alloyscript            # REPL
```

Release builds use fat LTO and strip symbols. The CLI is about 400 KB.

## Language

- integers, floats, strings with interpolation, booleans and `null`
- arrays and records, destructuring, first-class closures
- pipe operator (`|>`), ranges, `match`, `try`/`catch`, spread and variadic calls
- standard library: `map`, `filter`, `sort_by`, JSON, base64, hex, `format`, FNV `hash`
- graphics: canvas drawing, PNG output, mesh primitives, OBJ and STL export
- limits: 1,000,000 fuel steps, a call-depth cap and a 30 second deadline. Runaway programs error instead of hanging.

Semantics: [alloyscript/SPEC.md](alloyscript/SPEC.md). Crate docs: [alloyscript/README.md](alloyscript/README.md).

```alloyscript
let fib = fn(x) {
    if (x < 2) { x } else { fib(x - 1) + fib(x - 2) }
};
print(fib(20));
```

## Use as a library

```toml
[dependencies]
alloyscript = { path = "alloyscript" }
```

```rust
let (result, output) = alloyscript::eval_source("1 + 2").unwrap();
```

The embedding host injects host functions (`photon.*`) through `eval_source_with_host`. Without a host they return an error.

## Status

v0.1.0. The tree-walking interpreter passes the conformance suite in `alloyscript/tests/`. A bytecode VM behind the same tests is the next step.

## How this was built

I build with AI coding agents. A model drafts code; I review the result, fix what is broken, run the tests, and decide what ships. The public history is squashed because the repo was extracted from Photon after it was working.

## License

MIT. See [LICENSE](LICENSE).
