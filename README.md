# comb

A parser combinator library built in Rust, following Bodil Stokke's
[*Learn Parser Combinators With Rust*](https://bodil.lol/parser-combinators/).

## Goal

Understand how parser combinators work from first principles — no third-party
parsing libraries, just functions that compose.

## What's here

- A `Parser` trait generic over output type, with combinator methods (`map`, `pred`, `and_then`)
- Core combinators: `pair`, `left`, `right`, `either`, `one_or_more`, `zero_or_more`
- A working XML parser built entirely from those primitives
- Tests covering each combinator and the full XML parser

## Next steps

- Extend beyond XML — try parsing a simple expression grammar or a config format
- Better error messages (currently just returns the unparsed input on failure)
- Extract into a reusable library crate
