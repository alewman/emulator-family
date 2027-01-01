<!-- SPDX-License-Identifier: MIT -->
# The family in pictures

Four views of the same projects. Only public projects are drawn. An arrow means "is used by" in the
first view and "came before" in the last one.

## 1. Which chip is in which machine

The Python versions. In Rust the same chips meet in the same machines, but not always at the same step:
view 2 shows two examples.

```mermaid
flowchart LR
  c6502[6502] --> famicom([famicom: Famicom and NES])
  ay[ay8910] -->|a cartridge chip| famicom
  opll[ym2413] -->|a cartridge chip| famicom
  z80[z80] -->|PlayChoice-10| famicom
  z80 --> galemu([galemu: Galaxian])
  sm83[sm83] --> gameboy([gameboy: Game Boy and Color])
  gbapu[gb-apu] --> gameboy
  huc6280[huc6280] --> pcengine([pcengine: PC Engine and TurboGrafx-16])
  psg[huc6280-psg] --> pcengine
  vdc[huc6270] --> pcengine
  pcengine --> pcecd([pcenginecd: the CD-ROM unit])
  pcengine --> sgx([supergrafx: SuperGrafx])
  vr4300[vr4300] --> n64([n64: Nintendo 64])
  rsp[rsp] --> n64
  classDef sound fill:#e3f4e3,stroke:#5a9a5a,color:#223322
  classDef video fill:#fdeccf,stroke:#c08a30,color:#332a10
  class ay,opll,gbapu,psg sound
  class vdc video
```

Green is a sound chip, orange a video chip, the other square boxes are processors. Round boxes are
machines.

Six chips are in no public machine yet: the processors `i8080`, `m6800`, `m68000`, `sh2` and
`arm7tdmi`, and the sound chip `sn76489`.

## 2. Two machines, every step

First the PC Engine. A thin arrow means "is used by". A thick one leads to the next step, which is
checked against the one before it. In Rust the sound chip is part of the machine, without a repository of
its own.

```mermaid
flowchart LR
  subgraph python [python: to be read]
    cpu1[huc6280-python]
    vdc1[huc6270-python]
    psg1[huc6280-psg-python]
    pce1([pcengine-python])
    cpu1 --> pce1
    vdc1 --> pce1
    psg1 --> pce1
  end
  subgraph rust [rust: the same, line by line]
    cpu2[huc6280-rust]
    vdc2[huc6270-rust]
    pce2([pcengine-rust])
    cpu2 --> pce2
    vdc2 --> pce2
  end
  subgraph fast [rust-fast: the same to the clock cycle]
    cpu3[huc6280-rust-fast]
    vdc3[huc6270-rust-fast]
    pce3([pcengine-rust-fast])
    cpu3 --> pce3
    vdc3 --> pce3
  end
  pce1 ==>|the next step| pce2
  pce2 ==>|the next step| pce3
```

The Famicom takes the plain version of a chip where no fast one exists, or where nobody has shown that it
pays. Two of its four chips, to keep the picture small:

```mermaid
flowchart LR
  c1[6502-python] ==> c2[6502-rust] ==> c3[6502-rust-fast]
  s1[ym2413-python] ==> s2[ym2413-rust] ==> s3[ym2413-rust-fast]
  m1([famicom-python]) ==> m2([famicom-rust]) ==> m3([famicom-rust-fast]) ==> m4([famicom-rust-turbo])
  c1 --> m1
  s1 --> m1
  c2 --> m2
  s2 --> m2
  c2 --> m3
  s2 --> m3
  c3 --> m4
  s3 --> m4
```

## 3. How far each one has come

| Chip or machine | python | rust | rust-fast | rust-turbo |
| --- | :---: | :---: | :---: | :---: |
| `6502` | [yes](https://github.com/alewman/6502-python) | [yes](https://github.com/alewman/6502-rust) | [yes](https://github.com/alewman/6502-rust-fast) | - |
| `arm7tdmi` | [yes](https://github.com/alewman/arm7tdmi-python) | - | - | - |
| `ay8910` | [yes](https://github.com/alewman/ay8910-python) | [yes](https://github.com/alewman/ay8910-rust) | - | - |
| `gb-apu` | [yes](https://github.com/alewman/gb-apu-python) | [yes](https://github.com/alewman/gb-apu-rust) | - | - |
| `huc6270` | [yes](https://github.com/alewman/huc6270-python) | [yes](https://github.com/alewman/huc6270-rust) | [yes](https://github.com/alewman/huc6270-rust-fast) | - |
| `huc6280` | [yes](https://github.com/alewman/huc6280-python) | [yes](https://github.com/alewman/huc6280-rust) | [yes](https://github.com/alewman/huc6280-rust-fast) | - |
| `huc6280-psg` | [yes](https://github.com/alewman/huc6280-psg-python) | - | - | - |
| `i8080` | [yes](https://github.com/alewman/i8080-python) | - | - | - |
| `m6800` | [yes](https://github.com/alewman/m6800-python) | - | - | - |
| `m68000` | [yes](https://github.com/alewman/m68000-python) | [yes](https://github.com/alewman/m68000-rust) | [yes](https://github.com/alewman/m68000-rust-fast) | - |
| `rsp` | [yes](https://github.com/alewman/rsp-python) | - | - | - |
| `sh2` | [yes](https://github.com/alewman/sh2-python) | [yes](https://github.com/alewman/sh2-rust) | - | - |
| `sm83` | [yes](https://github.com/alewman/sm83-python) | [yes](https://github.com/alewman/sm83-rust) | - | - |
| `sn76489` | [yes](https://github.com/alewman/sn76489-python) | [yes](https://github.com/alewman/sn76489-rust) | - | - |
| `vr4300` | [yes](https://github.com/alewman/vr4300-python) | - | - | - |
| `ym2413` | [yes](https://github.com/alewman/ym2413-python) | [yes](https://github.com/alewman/ym2413-rust) | [yes](https://github.com/alewman/ym2413-rust-fast) | - |
| `z80` | [yes](https://github.com/alewman/z80-python) | [yes](https://github.com/alewman/z80-rust) | [yes](https://github.com/alewman/z80-rust-fast) | - |
| `famicom` | [yes](https://github.com/alewman/famicom-python) | [yes](https://github.com/alewman/famicom-rust) | [yes](https://github.com/alewman/famicom-rust-fast) | [yes](https://github.com/alewman/famicom-rust-turbo) |
| `gameboy` | [yes](https://github.com/alewman/gameboy-python) | [yes](https://github.com/alewman/gameboy-rust) | - | - |
| `pcengine` | [yes](https://github.com/alewman/pcengine-python) | [yes](https://github.com/alewman/pcengine-rust) | [yes](https://github.com/alewman/pcengine-rust-fast) | - |
| `pcenginecd` | [yes](https://github.com/alewman/pcenginecd-python) | [yes](https://github.com/alewman/pcenginecd-rust) | - | - |
| `supergrafx` | [yes](https://github.com/alewman/supergrafx-python) | [yes](https://github.com/alewman/supergrafx-rust) | - | - |
| `n64` | [yes](https://github.com/alewman/n64-python) | - | - | - |

A dash means that there is no public version, not that there will never be one.

## 4. How the chips themselves are related

This is the history of the hardware, not of our code. A dotted line means "strongly influenced by". Grey
chips have no public project here.

```mermaid
flowchart LR
  i8008[Intel 8008]:::other --> i8080
  i8080[Intel 8080] --> z80[Zilog Z80]
  i8080 --> sm83[Sharp SM83: Game Boy]
  z80 -.-> sm83
  m6800[Motorola 6800] -.-> c6502[MOS 6502]
  c6502 --> c65c02[65C02]:::other
  c65c02 --> huc6280[Hudson HuC6280: PC Engine]
  m68000[Motorola 68000: Mega Drive, arcades]
  sh1[Hitachi SH-1]:::other --> sh2[Hitachi SH-2: 32X, Saturn]
  r4000[MIPS R4000]:::other --> vr4300[NEC VR4300: Nintendo 64]
  r4000 -.-> rsp[RSP: Nintendo 64]
  armv3[ARM6]:::other --> arm7[ARM7TDMI: Game Boy Advance]
  classDef other fill:#ddd,stroke:#999,color:#555
```
