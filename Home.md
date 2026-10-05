# Ariadne Wiki

Ariadne runs a binary in an emulator with real Windows DLLs and reasons about it
symbolically. You can watch what it does, find the input it wants, run a single
function in isolation, and unwrap VM-obfuscated code.

Every example assumes the engine is running (`scripts/engine.sh up`) and the
target sits in the emulation root as `c:/target.exe`. Run scripts with the engine
or inside the container. See [Install](Install.md) for the three ways to set that
up.

## Capabilities

- [Observe](Observe.md): watch calls, registers, memory, reads and writes, the
  call stack, imports, and unpacked code.
- [Locate input](Locate-Input.md): measure where and how a program takes input.
- [Recover and solve](Recover-and-Solve.md): find an input that passes a check.
- [Probe functions](Probe-Functions.md): call one function, characterise it, and
  recover byte mappings.
- [Devirtualize](Devirtualize.md): recover the logic and shape of VM-obfuscated
  functions.

## Building blocks

The pieces the capabilities are built from, for custom work.

- [Engine](Engine.md): the concolic engine, scope, branches, symbolic bytes.
- [Core types](Core-Types.md): Target, Session, argument markers, result objects.
- [Constraints](Constraints.md): shape the solver answer (ranges, alphabets,
  templates).
- [Inputs](Inputs.md): feed stdin or a buffer and choose where symbols start.
- [Stitch](Stitch.md): checksummed and encoded inputs.
- [Tracing and diffing](Tracing.md): record runs, find divergence, diff memory.
- [Stealth](Stealth.md): answer anti-analysis checks.

