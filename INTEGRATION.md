# GA144 toolchain integration

This checkout is the Python GA144 assembler and loader.  It also preserves two
historical research components that are useful reference material but are not
runtime dependencies of the Python command-line tool.

## Component boundaries

| Component | What it provides | Supported interface | Status |
| --- | --- | --- | --- |
| `ga`, `ga_tools/` | Assembly, disassembly, bootstreams, JSON output, and serial loading | Python 3; `ga FILE.ga` | Primary toolchain in this repository |
| `examples/` | Source and libraries for the primary toolchain | `.ga` input to `ga` | Primary examples |
| `legacy-ga144tools/` | Earlier `ga144tools` experiments, including flash, VGA, CCPU, PDP-11, and EHC work | Individual scripts and Makefiles | Preserved archive; not imported into `ga_tools` |
| `legacy-chlorophyll/` | Chlorophyll: C-like spatial-language compiler, partitioner, layout, and code generator | Racket, Rosette, Z3, and the external F18A superoptimizer | Preserved archive; optional research tool |
| `../ga144-aforth-cli` | Independent Racket aForth compiler, simulator, bootstream generator, and loader | Its `ga`, `ga-load`, and `make check` commands | Companion repository; never a dependency of this checkout |

All bundled components are GPLv3-licensed.  Their implementations are not
merged because they use incompatible source languages and assembly pipelines:
the primary tool accepts `.ga`, Chlorophyll accepts `.cll` and generates
arrayForth, and the companion CLI accepts `.aforth`.

## Recommended workflow

1. Use this repository's `ga` command for direct GA144 assembly and hardware
   loading.  Start with `examples/fibonacci.ga` or the other documented
   examples.
2. Use `../ga144-aforth-cli` when you need its Racket simulator, breakpoint
   tooling, or `.aforth` workflow.  Keep changes and tests in that repository.
3. Treat `legacy-ga144tools/` as a source archive.  Promote an experiment only by
   porting it into `examples/` or `ga_tools/`, adding a focused test under
   `tests/`, and documenting its supported hardware requirements.
4. Run Chlorophyll from `legacy-chlorophyll/` only in a dedicated legacy Racket
   environment.  Its setup script is Python 2-era and expects Rosette, Z3,
   and an external `aforth-optimizer` package; it must not be invoked from the
   top-level build.

## Interoperation contract

The components exchange source and generated artifacts manually; no top-level
build invokes another component.  This avoids silently loading the wrong
bootstream or mixing incompatible assemblers.  A program should record:

- source dialect (`.ga`, `.aforth`, or `.cll`);
- compiler and revision used;
- bootstream type (`708`/`async`, `708-300`/`target`, or `300`/`2wire`);
- intended chip topology and serial port.

When migrating a program between toolchains, compare its assembled node RAM
image and bootstream in addition to its source text.  Syntax that resembles
aForth is not automatically compatible across the three toolchains.
