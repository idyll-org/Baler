# Baler

Wrap, fill, indent and dedent text for a terminal, in
[Idyll](https://github.com/idyll-org/Idyll).

This package is a port of Rust's [`textwrap`](https://github.com/mgeisler/textwrap)
0.16.2 with its default features:

- widths come from [UnicodeWidth](https://github.com/idyll-org/UnicodeWidth),
  so wide CJK characters and emoji are measured correctly and colour codes are
  ignored;
- words end where [UnicodeLinebreak](https://github.com/idyll-org/UnicodeLinebreak)
  (UAX #14) says a line may break;
- the default algorithm is *optimal fit*, which balances line lengths across a
  whole paragraph, like TeX does, instead of filling each line greedily.

## AI disclosure

Baler is written with AI coding agents: Anthropic's Claude, through Claude Code.
Most of the code, the tests, the documentation and the commit messages in this
repository were written by an agent, under the direction of the project's
author, who decides the design and what goes in. Read it, and rely on it, with
that in mind.

## Install

In `Idyll.toml`:

```toml
[dependencies]
Baler = { git = "https://github.com/idyll-org/Baler", branch = "main" }
```

## Use

```idris
use Std.Collections.Vector (Vector)
use Baler (wrap, fill, indent, dedent, options, withInitialIndent, withSubsequentIndent, withWrapAlgorithm, FirstFit)

text : String
text = "Memory safety without garbage collection."

examples : (Vector String, String, Vector String, String)
examples =
  ( wrap (options 18) text,
    -- #["Memory safety", "without garbage", "collection."]
    fill (withSubsequentIndent "  " (withInitialIndent "* " (options 18))) text,
    -- "* Memory safety\n  without garbage\n  collection."
    wrap (withWrapAlgorithm FirstFit (options 18)) "To be, or not to be, that is the question.",
    -- #["To be, or not to", "be, that is the", "question."]
    dedent "    def f\n      body\n"
    -- "def f\n  body\n"
    )
```

`options width` gives the crate's defaults. Each field has a reader,
`optionsWidth`, `optionsLineEnding` and so on, and a function that gives the
options with that field changed, `withWidth`, `withLineEnding` and so on:

| field | default | changed with | |
|---|---|---|---|
| width | the argument | `withWidth` | the widest a line may be, in columns, indents included |
| line ending | `LF` | `withLineEnding` | `LF` or `CRLF`; used both to split the input and to join `fill`'s output |
| initial indent | `""` | `withInitialIndent` | put before the first line |
| subsequent indent | `""` | `withSubsequentIndent` | put before every other line |
| break words | `True` | `withBreakWords` | break a word that is wider than a line |
| wrap algorithm | `OptimalFit defaultPenalties` | `withWrapAlgorithm` | or `FirstFit`; the `Penalties` record tunes optimal fit |
| word separator | `UnicodeBreakProperties` | `withWordSeparator` | or `AsciiSpace`, or `CustomSeparator f` |
| word splitter | `HyphenSplitter` | `withWordSplitter` | or `NoHyphenation`, or `CustomSplitter f` |

| function | |
|---|---|
| `wrap opts text` | the lines, as a vector |
| `fill opts text` | the lines joined with the options' line ending |
| `fillInplace width text` | turns spaces into line breaks, so the result is the same length in bytes |
| `refill opts text` | fills already-filled text again, keeping its indents |
| `unfill text` | joins filled text back into one line, returning `(text, the options it was filled with)` |
| `wrapColumns n opts left middle right text` | lays text out in `n` side-by-side columns |
| `indent prefix text` | puts `prefix` before every line |
| `dedent text` | removes the whitespace that every line starts with |
| `displayWidth text` | the columns `text` takes, not counting escape sequences |

The building blocks are exported too: `findWords`, `splitWords`, `breakWords`,
`wrapFirstFit` and `wrapOptimalFit`, with `Word` (`mkWord`, `wordText`, ...)
and `Fragment` (`mkFragment`, `fragmentWidth`, ...). With them you can wrap
your own fragments.

Not ported:

- `termwidth`: `Std.Terminal`'s `size ()` gives the terminal's columns and
  rows, or `(0, 0)` where there is no terminal, and `options` takes the
  columns;
- the `hyphenation` feature, which needs dictionaries.

## How it's made

The code in `src/` is a hand translation of textwrap's source, plus the
column-minima search (SMAWK) from the `smawk` crate. The translation keeps
their order of floating-point operations and tie-breaking, because optimal fit
depends on both.

**`src/Cases.idl`** is generated test data: about 7,000 random texts and option
settings. The texts mix words, hyphens, spaces, line endings, wide
characters, emoji and terminal escapes. Each case records what the crate
returns for `wrap`, `fill`, `fillInplace`, `indent`, `dedent`, `unfill`,
`refill`, `wrapColumns` or `displayWidth`, and `idyll test` checks that this
port gives the same result for every one. Cases where the crate panics are
left out.

To regenerate, run `scripts/generate.sh`. It needs a Rust toolchain. If
textwrap or smawk changed, the generator stops so that `src/` can be updated
first.

## Licence

MIT, like textwrap and smawk. See [LICENSE](LICENSE) and [COPYRIGHT](COPYRIGHT).
