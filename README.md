# Symbion

Symbion is a small open-source symbolic mathematics engine. It parses
expressions, simplifies them with rewrite rules, differentiates them, and
checks every claimed transformation with numerical sampling.

The idea is simple: a symbolic rewrite can be wrong in a way that is hard
to see. Symbion does not trust its own rules. It evaluates both sides on
fixed and random points, skips points outside the domain, and reports how
many points agreed. A failing check is evidence of a bug. A passing check
is strong evidence, not a proof.

## Quick start

```bash
pip install -e .

symbion simplify "sin(x)^2 + cos(x)^2 + x + x"
# 2*x + 1

symbion simplify "sin(x)^2 + cos(x)^2 + x + x" --audit
# original: sin(x)^2 + cos(x)^2 + x + x
# step 1: sin(x)^2 + cos(x)^2 + x + x  ->  2*x + 1
#   verified: 64 of 64 points agree, max error 2.22e-16, backend rust
# result: 2*x + 1
# all passes verified

symbion diff "x^3 + 2*x"
# 3*x^2 + 2

symbion verify "sin(x)^2 + cos(x)^2" "1"
# verified: 200 of 200 points agree, max error ..., backend rust

symbion eval "x^2 + 1" x=3
# 10
```

Without installing, use `PYTHONPATH=src python3 -m symbion ...`.

## What it does

* **Parse** numbers, variables, constants (`pi`, `e`, `tau`), the operators
  `+ - * / ^ **`, implicit multiplication (`2x`, `3(x + 1)`), brackets,
  and the functions `sin cos tan asin acos atan sinh cosh tanh exp log
  log10 sqrt abs`.
* **Simplify** in a bottom-up, fixed-point loop: flatten sums and products,
  fold numbers, combine like terms, merge equal factors into powers, cancel
  `x/x`, reduce nested powers, distribute integer powers over products,
  apply `sin(u)^2 + cos(u)^2 = 1`, and fold exact function values.
* **Differentiate** sums, products, powers (including `x^x`) and functions
  with the chain rule.
* **Verify** any two expressions numerically, and audit a full
  simplification pass by pass.
* **Use the Rust core** for fast sampling. The Python package finds the
  binary automatically and falls back to Python when it is not built.

## Architecture

```
src/symbion/
  expr.py         immutable tree nodes, printing, builders
  parser.py       tokenizer and recursive-descent parser
  simplify.py     rewrite rules and fixed-point loop
  diff.py         differentiation rules
  eval.py         real-valued evaluator (None outside the domain)
  verify.py       sampling, reports, verified simplification steps
  rust_backend.py line-protocol bridge to the Rust core
  cli.py          command line interface
rust/
  src/lib.rs      tree, evaluator, xorshift sampler, tests
  src/main.rs     stdin/stdout bridge
tests/            unittest suite
```

The Rust core has no third-party crates. Python sends a request per check:

```
CHECK <nvars> <lo> <hi> <samples> <seed> <lhs tokens> <rhs tokens>
```

Trees use prefix tokens (`N` number, `V` variable, `A`/`M` n-ary sum or
product, `P` power, `F` function). The core answers
`checked skipped mismatches max_error`. Both evaluators agree on domain
rules: complex results become "skipped", never a mismatch or a pass.

## Build the Rust core

```bash
cargo build --release --manifest-path rust/Cargo.toml
cargo test --manifest-path rust/Cargo.toml
```

The Python bridge looks for `rust/target/release/symbion-core`, then
`rust/target/debug/symbion-core`, then `symbion-core` on `PATH`. Set
`SYMBION_CORE` to use another binary.

## Run the tests

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

## Limits

* Real numbers only; complex values are treated as outside the domain.
* Simplification does not expand products. It rewrites, it does not
  normalize to a polynomial.
* Verification samples a finite range (default `-5` to `5`). A narrow
  mismatch outside that range is not found. Change `--range` to search
  elsewhere.
* `sin^2 + cos^2` folding needs unit coefficients; `2*sin(x)^2 +
  2*cos(x)^2` is not folded.
* Standard conventions apply: `0^0 = 1`, and `x/x = 1` even at `x = 0`.

## License

MIT
