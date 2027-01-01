<!-- SPDX-License-Identifier: MIT -->
# The emulator family

This page explains how the emulators at [github.com/alewman](https://github.com/alewman) are named
and how they fit together. There is no code here.

## In short

Every chip and every machine is its own repository, and most exist several times: first in Python, to
be read, then in Rust, to be fast. The ending of the name says which one you are looking at.

| Name | What it is for | What it is checked against |
| --- | --- | --- |
| `x-python` | The specification. Written to be read; slow is fine. What the hardware does is decided here. | The hardware, as far as evidence reaches: documents, test programs, chip studies |
| `x-rust` | The same thing in Rust, line by line, with the same names and the same order. | `x-python`: every access to the bus, at the same moment |
| `x-rust-fast` | Faster, without changing anything a single clock cycle could show. | `x-rust`, the same way |
| `x-rust-turbo` | Faster still. It may skip work nobody can see, and falls back to the fast version's way when somebody could. | `x-rust-fast`: everything a game or a player can see or hear |

Not every project has all four. A step is made when something needs it.

## Chips and machines

- A **chip** has its own repository: a processor ([z80-python](https://github.com/alewman/z80-python),
  [6502-python](https://github.com/alewman/6502-python)), a sound chip
  ([ay8910-python](https://github.com/alewman/ay8910-python)), a video chip
  ([huc6270-python](https://github.com/alewman/huc6270-python)).
- A **machine** joins chips as the circuit board does: the Game Boy
  ([gameboy-python](https://github.com/alewman/gameboy-python)), the Famicom and NES
  ([famicom-python](https://github.com/alewman/famicom-python)), the PC Engine
  ([pcengine-python](https://github.com/alewman/pcengine-python)).

A machine names the exact commit of each chip it uses, so an old version can always be built again. The
chip's own repository does not know which machines use it.

One line, from left to right:

```
6502-python  ->  6502-rust  ->  6502-rust-fast
     |               |                |
famicom-python -> famicom-rust -> famicom-rust-fast -> famicom-rust-turbo
```

The Python package has underscores and ends in `_python` (`famicom_python`). The Rust crate usually has
the name without the ending.

## How a mistake is mended

Always at the left end. A wrong behaviour found in the fast version is shown in a small test, mended in
the Python version, and carried to the right, one step at a time. So the readable version is never
behind the fast one in what it knows.

## How sure we are

Two sentences that are easily mixed up:

- "The Rust version does the same as the Python version." A program can check that, and does.
- "The Python version does the same as the hardware." That needs evidence, and it is never complete.

So each rule in a specification says where it comes from:

| Tag | Meaning |
| --- | --- |
| `MEASURED` | measured on hardware, or on a simulation of the chip, which is then named |
| `DIE` | read from the chip itself, or from a model made from it |
| `TEST ROM` | a test program whose results are known from real machines |
| `DOC` | a document, named, with the page where possible |
| `OBSERVED` | what another emulator does, seen from outside |
| `FITTED` | a value chosen because it makes named tests pass |
| `HYPOTHESIS` | a reasoned guess, and what would settle it |

What is not known is written down where it matters, not hidden. Each project keeps its numbers, with
dates and commits, in `docs/status.md` and `docs/validation.md`.

The checks are checked too: small mistakes are put into the code on purpose, and the tests have to find
them.

## Licences

The family is under the MIT licence, and every file says so. Nothing is copied or translated from
emulators under the GPL; where one is used for comparison, it is run as a separate program. Each
project names its sources in `docs/provenance.md`. Console makers' firmware and games are never
included.

## Where to begin

- To read how a chip works: a `-python` repository, `README.md` first, then `docs/start-here.md` if
  there is one.
- To use a chip or a machine in a Rust program: the rightmost version there is.
- To report a mistake: the `-python` repository of the chip or machine, with the smallest program that
  shows it.
