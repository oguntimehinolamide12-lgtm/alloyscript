# AlloyScript

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A small scripting language with a **zero-dependency Rust interpreter** — lexer, Pratt parser, and tree-walking evaluator in a single crate with no external dependencies.

AlloyScript was built to write [Photon](https://github.com/oguntimehinolamide12-lgtm/photon) apps, plugins, and workflows: programs run inside the Photon daemon with a capability-scoped `photon.*` host API (AI provider sessions, browser search/fetch, SQLite reads), strict resource limits (fuel, call depth, wall-clock deadline), and clean errors instead of hangs or panics.

## Quickstart

```sh
git clone https://github.com/oguntimehinolamide12-lgtm/alloyscript.git
cd alloyscript
cargo run --release -p alloyscript-cli -- run examples/fib.as
cargo test --workspace
```

`alloyscript-cli` provides `run`, `check`, and a persistent REPL:

```sh
alloyscript run examples/loops.as
alloyscript check examples/fib.as
alloyscript            # REPL
```

Release builds are deliberately tiny (fat LTO, stripped): the CLI is ~400 KB.

## The language

Dynamically typed, expression-oriented:

- Integers, floats, strings (with interpolation), booleans, `null`
- Arrays and records (`{x: 1}`), destructuring, first-class closures
- Pipe operator (`|>`), ranges, `match`, `try`/`catch`, spread/variadic calls
- Rich stdlib: `map`/`filter`/`sort_by`, JSON parse/stringify, base64/hex, printf-style `format`, FNV `hash`
- Core graphics: canvas drawing + PNG, mesh primitives + OBJ/STL export
- Safety: exactly 1,000,000 fuel steps, depth and 30 s wall-clock limits — runaway programs error cleanly, never hang

Full semantics: [alloyscript/SPEC.md](alloyscript/SPEC.md). Crate docs: [alloyscript/README.md](alloyscript/README.md).

```alloyscript
let fib = fn(x) {
    if (x < 2) { x } else { fib(x - 1) + fib(x - 2) }
};
print(fib(20));
```

## Usage as a library

```toml
[dependencies]
alloyscript = { path = "alloyscript" }
```

```rust
let (result, output) = alloyscript::eval_source("1 + 2").unwrap();
```

Host functions (`photon.*`) are injected by the embedding host via `eval_source_with_host`; outside a host they error cleanly.

## Status

v0.1.0 — tree-walking interpreter behind a conformance test suite (`alloyscript/tests/`). A bytecode VM behind the same corpus is the planned next step.

## License

MIT — see [LICENSE](LICENSE).
