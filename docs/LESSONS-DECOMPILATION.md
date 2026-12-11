# Lessons learned: rebuilding Ultima III byte for byte

This repository rebuilds the four files of the PC *Ultima III: Exodus* (ULTIMA.COM, BOOTUP.BIN,
EXODUS.BIN and the DUNGEON.DAT overlay) identical to the GOG files, from hand-edited MASM
sources, with MASM 4.00 (or 3.00) and LINK 3.05 in a headless DOSBox. Like Ultima II, the game
is hand-written 8086 assembly, so there was no C to match. This file collects what the work
taught: what was new compared with Ultima II, what the tools did wrong, and what is still open.

It is the "why". The how-to is elsewhere and is linked, not repeated:
- [PLAN.md](PLAN.md) section 1: the twelve lessons carried over from Ultima I and II, and how
  each was applied here;
- [HANDOFF.md](HANDOFF.md): the toolchain facts, the shared library, the relocation work, the
  modules and the naming pass, in detail;
- [NAMING.md](NAMING.md) and [BRIEF-naming.md](BRIEF-naming.md): naming conventions and the
  workers' brief;
- [ENGINE.md](ENGINE.md): how the programs work;
- [../c/README.md](../c/README.md): the C reading and what its checks can and cannot show.

## 1. What carried over, and what mattered most

PLAN.md section 1 lists twelve lessons from Ultima I and II. Three decided how this project went:
- **Find out what the code is first** (PLAN lesson 2). U3 is hand-written assembly, so it took
  Ultima II's path: symbol recovery and readability, no C matching.
- **Generate, then edit by hand** (lessons 1 and 3). `tools/gen.py` and `tools/regen.py` produced
  sources that rebuild identically, and then `src/` was frozen. This time no line needed to be
  forced to `db` by the generator.
- **The same code in several files is the main lever** (lesson 7). It is what made the library
  one source (section 2).

## 2. What was new

- **Three programs, each loading the next over itself.** No EXE header and no protection
  envelope (PLAN lesson 10 expected an envelope; there was none). Each program reads the next
  file into 0100 through an FCB and falls into it through a planted `int 21h`. So the contracts
  *between* programs matter as much as the code: BOOTUP enters EXODUS through the word at
  1328h, which must stay where it is (HANDOFF, "Relocatable").
- **A COM build from LINK.** LINK writes an EXE whose image starts with the 0100h bytes left by
  `ORG 100h`; the build keeps the image from 0100, as EXE2BIN would. PSP fields are labels placed
  with `ORG` before `ORG 100h`.
- **One library, linked three times.** All three programs carry the same library module (screen,
  text, keyboard, files, sound, random numbers). Comparing the copies word by word, aligned,
  showed every word that differs is an address, and whether it points into the library or into
  the program (`tools/genlib.py`). The result is one `src/LIB.INC` with two `IFDEF PROG_EXODUS`
  blocks. The paragraph alignment of the library module even reproduces the zero bytes before
  it in each file.
- **The copy protection is a stub that returns 0.** The track-9 check is still in the library
  but nobody reaches it; whether Origin or GOG made that change needs an original disk.

## 3. The assembler and its traps

- Few `EB xx 90` (1, 2 and 6 in the three programs): forward jumps were written SHORT almost
  everywhere. That still fits MASM, so no other assembler was needed (PLAN 2.4 had worried
  about it).
- MASM runs out of memory on EXODUS as one module, and MASM 4.00 **dies silently** where MASM
  3.00 at least says "Out of Memory". Modules of about 9 KB are fine.
- MASM puts the first operand of `xchg r1,r2` in the reg field and capstone prints the other one
  first, so the generator has to swap them (43 places). capstone also names `cbw`/`cwd` as
  `cwde`/`cdq` in 16-bit code.
- A 16-bit displacement on a small offset survives only if the operand is a relocatable symbol,
  and a relocatable immediate always gets 16 bits, as in the originals.
- A LINK given a missing object waits for input forever; the build guards it with `IF EXIST`.
  Never kill every DOSBox process: other projects' sessions may be running their own.

## 4. Relocatable is a separate proof

- `tools/shift.py` pads every module (several paddings), rebuilds and checks that only
  addresses moved. It passes for all four files.
- What it cannot see, an address still written as a number, had to be found by hand: immediates
  that are addresses, tables of data pointers (`tools/cands.py`, `tools/ptrtabs.py`), four
  routines where DS points at video memory so their operands are screen offsets, and constants
  shared between programs. Every candidate was checked against its use (HANDOFF,
  "Relocatable").
- **A shifted build has never been played.** That play test is what would catch what the
  surveys missed. Writing ENGINE.md turned up two likely misses (ENGINE.md section 17): four
  flash routines that read the screen segment from a fixed address, and DUNGEON.DAT reading
  EXODUS's scan-line table at a fixed 132Ah, which shift.py's padding after the entry vector
  moves. Both are inferred, not tested.

## 5. Splitting, naming and reading

- **Split at routine entries that no 8-bit branch crosses**, since MASM cannot make a short jump
  to an external label. Data stays in the module where the original source had it, even where
  another module uses it; that is still a hand job (HANDOFF, "Modules").
- **Parallel naming worked again**: 147 core names first, then eight workers on disjoint files,
  about 1,240 local renames, and 710 proposals for shared names applied centrally. Integration
  corrected earlier names the code contradicted (the "moon gate" variables are the whirlpool;
  TRANSACT is really the H command, now HAND). `tools/lint.py --code-unchanged` proves a pass
  touched only names and comments.
- **Reading every routine as C finds bugs.** The C reading in `c/` (all 309 routines) turned up
  six more bugs in FINDINGS.md while it was written, such as the temple healing the dead. Its
  checker (`tools/ccheck.py`) checks anchors, strings, calls and tables, not logic.
- **Docs drift fast.** Writing ENGINE.md found module names, label styles and file names in
  HANDOFF, MAP.md and FORMATS.md that later passes had changed (ENGINE.md section 17). A naming
  or module pass should end with a search of the docs for the old names.

## 6. What is still open

- **Play the shifted build**, and check the two likely relocation misses above.
- **Whether Origin or GOG removed the copy protection**: needs an original disk.
- **The character record against a real save** (HANDOFF "Next steps" 2).
- **About a dozen mechanics questions** that need play (MECHANICS.md section 16), and the
  FINDINGS.md items marked unverified.
- **Add to this file as work goes on**: a lesson belongs here when it would change how the next
  decompilation is planned.
