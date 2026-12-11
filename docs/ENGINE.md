# Engine breakdown: Ultima III: Exodus (MS-DOS, PC version by James R. Van Artsdalen, GOG release)

How the four files of the PC Ultima III work as software: the build and the images, the chain
of programs that load each other, the loops and their timing, memory, the screen, keyboard,
sound, files, talk, creature movement and the random numbers. The source is hand-written 8086
assembly in `src/`, one shared library (`src/LIB.INC`) and 25 program modules that rebuild
ULTIMA.COM, BOOTUP.BIN, EXODUS.BIN and DUNGEON.DAT byte for byte ([../README.md](../README.md),
[HANDOFF.md](HANDOFF.md)). The rules of the game (formulas, odds, prices, quests) are in
[MECHANICS.md](MECHANICS.md), the bugs in [FINDINGS.md](FINDINGS.md), the file layouts in
[FORMATS.md](FORMATS.md) and the module and routine list in [MAP.md](MAP.md). They are linked
here, not repeated.

**Nothing in this document was checked in the running game.** HANDOFF.md says that the
identical rebuild is proven by sha1 and that the relocation test (`tools/shift.py`) ran, but
that the shifted build has **not yet been played** (HANDOFF "Relocatable (phase 3)" and
"Next steps" 1). FINDINGS.md marks nothing as tried in DOSBox. Everything below is read from
the source.

Conventions:
- A citation is `MODULE.ASM` `Routine` with the original address from the line's `;@addr`
  tag (`LOOP.ASM` `MainLoop` @1BD5). Library routines are cited as `LIB.INC` `Routine` with
  the address the tag gives, which is **BOOTUP numbering** (`tools/syms.py` docstring: "Library
  addresses are BOOTUP.BIN's"). In EXODUS the library sits 0B50h higher (it starts at 2990
  instead of 1E40; `Random` @4601 is EXODUS 5151, `ScreenSeg` @43E9 is EXODUS 4F39).
  `python3 tools/syms.py SCOPE NAME|ADDR` maps names to addresses and back.
- **(inferred)** marks a conclusion drawn from the code but not stated in it or in the
  repository's docs. **(outside knowledge)** marks a claim that rests on facts outside this
  repository; it is rare.
- `c/` is a reading aid: every routine read as C, not byte-matching and never run against the
  game ([../c/README.md](../c/README.md)). Where it and the assembly differ, the assembly is
  right. There is no C test harness in this repository.
- Hex numbers end in `h` or are written with four digits, as in the source. "Shape" is a tile
  number (0-79); a map byte is the shape times 4 ([FORMATS.md](FORMATS.md) 3).

---

## 1. Program structure & build

### Build chain

| step | tool | what it does | evidence |
|---|---|---|---|
| assemble | MASM 4.00 (`ASM=MASM3` for MASM 3.00: same bytes) | one object per module listed in `src/TARGET/NAME.lnk` | `tools/build.py` docstring, [../README.md](../README.md) "Toolchain" |
| link | Microsoft LINK 3.05 | an EXE whose load image starts with the 0100h bytes that `ORG 100h` leaves free; "no STACK segment" warning, harmless | HANDOFF "Toolchain facts" |
| image | `tools/build.py` | writes the image from offset 0100 (what EXE2BIN would write) and checks its sha1 against the GOG file | `tools/build.py` docstring |

MASM cannot hold EXODUS as one module ("Out of Memory" in MASM 3, a silent death in MASM 4), so
the generator cut it into modules of about 9 KB at routine entries that no short branch
crosses (HANDOFF "Toolchain facts").

### The four images

| file | bytes | modules in link order | loaded at | what |
|---|---|---|---|---|
| ULTIMA.COM | 36692 | UDATA, INTRO, LIB | 0100 by DOS | intro animation, then chain-loads BOOTUP.BIN |
| BOOTUP.BIN | 19572 | BDATA, TITLE, ORGANIZE, CREATE, LIB | 0100 over ULTIMA | title, main menu, roster, character creation, then chain-loads EXODUS.BIN |
| EXODUS.BIN | 44234 | EXDATA, LOOP, WORLD, VIEW, LIB, ITEMS, MAGIC, SHRINE, PARTY, ACTIONS, HAND, EQUIP, DUNMOVE, CMDTAB, COMBAT, DUNEVENT, TEXT, ENDING, TOWNS | 0100 over BOOTUP | the game |
| DUNGEON.DAT | 1866 | DUNGEON | 0100 inside EXODUS, over the map buffer | the 3D dungeon view, a code overlay |

Sizes from [../README.md](../README.md); link order from the four `.lnk` files. All four are
COM-style images: one segment, `CS = DS = ES = SS`, code and data mixed, every module
`CODE SEGMENT ... PUBLIC` with `ASSUME CS/DS/ES/SS:CODE` (HANDOFF "Toolchain facts").

### The library as a module

`src/LIB.INC` is one source for the library in ULTIMA, BOOTUP and EXODUS. Each program's
`LIB.ASM` is three lines: define `PROG_ULTIMA`, `PROG_BOOTUP` or `PROG_EXODUS`, include
`LIB.INC` (`src/exodus/LIB.ASM`). The library segment is `CODE SEGMENT PARA PUBLIC` while the
program modules are `BYTE`, so LINK pads with zeros up to a paragraph before it (BOOTUP
1E34-1E40, ULTIMA 6113-6120, EXODUS 298E-2990; HANDOFF "Toolchain facts"). PLAN 2.2 concludes
that the same library source was assembled at a different origin in each program, not copied
as binary.

EXODUS's copy differs in two `IFDEF PROG_EXODUS` blocks (`LIB.INC` header and the blocks
themselves):

- `DiskCheckStub` (@44B0): EXODUS's patched copy starts `mov al, 0FFh / ret`, the others
  `mov al, 0 / ret`; EXODUS's dead remainder is 6 bytes shorter and ends in `popf` with no
  `ret`. Both are written as `db` because the copies differ.
- Ten bytes of zero padding before `SoundOn` (@4B76) exist in BOOTUP and ULTIMA only.

So EXODUS's library is 16 bytes shorter. The library needs seven symbols from each program:
`CombatPlayer`, `ViewTiles`, `CombatPartyX/Y`, `CombatUnderTile`, `CombatPartyTile` and
`Location` (`LIB.INC` EXTRN list). ULTIMA and BOOTUP, which have no combat, still define them
(BOOTUP in BDATA; `BDATA.ASM` header).

### The source as a relocatable listing

Every address is a symbol and every label has a name, so code can be added or removed;
`tools/shift.py` inserts odd amounts of NOPs into each program module, rebuilds, and checks
that only addresses moved ([../README.md](../README.md), `tools/shift.py` docstring). Its own
docstring names its blind spot: "an address the source still writes as a number keeps its
value in both builds". Two such numbers are listed in section 18 (items 13 and 14). Memory
with two meanings carries labels for both (section 4).

---

## 2. Boot & initialization

### Three programs, each loading the next over itself

The PC game is a chain: DOS runs ULTIMA.COM; ULTIMA reads BOOTUP.BIN over itself; BOOTUP reads
EXODUS.BIN over itself. No program uses DOS EXEC (no `int 21h` AH=4Bh anywhere; section 13).
The trick is the same both times:

1. Set the DTA to 0100 (`int 21h` AH=1Ah).
2. Parse the next file name into the FCB at PSP:5Ch (AH=29h) and open it (AH=0Fh).
3. Copy the FCB's file size into its record size, so one record is the whole file, and zero
   the current block and record.
4. Plant `int 21h` (CD 21) just below 0100, set SP to the planted bytes, put AH=14h
   (sequential read) and jump there.
5. DOS reads the whole file to 0100, over the code that asked for it, and the `iret` returns
   to the byte after the planted `int 21h`.

| | ULTIMA -> BOOTUP | BOOTUP -> EXODUS |
|---|---|---|
| routine | `INTRO.ASM` `StartUp_ChainLoad` @5E18-5E54 | `TITLE.ASM` `JourneyOnward` @144D-1491 |
| planted bytes | `int 21h` at PSP:00FE | `int 21h` at 00FA, `jmp word ptr [1328h]` (FF 26 28 13) at 00FC |
| SP | 00FE (`lea sp, ChainInt21` @5E50) | 00FA (`lea sp, ChainInt21` @148D, then `jmp sp`) |
| after the read | falls into 0100: BOOTUP's `jmp StartUp` (120A) | the planted `jmp` goes through EXODUS's entry vector at 1328 (`dw StartUp` = 24C4) |
| open fails | `jmp near ptr PspInt20` @5E57: back to DOS | not checked (`JourneyOnward` comment) |

The entry vector is why EXODUS's map buffer (0100-1327) must stay exactly 1228h bytes:
`EXDATA.ASM` @1328 and the `tools/shift.py` docstring both say BOOTUP's jump relies on it.

### ULTIMA.COM `StartUp` (@5CE0)

In order (`INTRO.ASM` `StartUp`):

1. SP to the top of the library's 256-byte `StackArea` (`lea sp, StackArea / add sp, 100h`).
2. Write the int 23h vector (Ctrl-Break) to `BreakHandler` (an `iret`, @5CDF) and int 24h
   (critical error) to `CritErrRetry` (`mov al, 1 / iret`, @5CDD), directly into 0000:008C
   and 0000:0090.
3. Turn DOS Ctrl-Break checking off (`int 21h` AH=33h AL=1 DL=0, @5D0C). Only ULTIMA does this.
4. `SetGraphicsMode` (@607E): CGA mode 4, palette 1 (section 6).
5. `Location = 1`, so the library's `KeyReady` animates nothing (@5D13).
6. Seed `RandState` from the DOS time and date (@5D18-5D3C; section 14).
7. Load BLANK.IBM (4000h bytes) and copy it straight to the screen; build `RowTbl`, the CGA
   offset of each of the 200 scan lines, at run time (@5D5D-5D6F).
8. Load EXOD.IBM into `PictureBuf`, NAME.DAT into `NamePoints`, call the copy-protection stub
   (`DiskCheckStub`, @5D8D; section 15), load ANIMATE.DAT into `AnimFrames`.
9. Run the title pieces with `Delay` between them: `DissolveExodus`, `DissolveUltima`,
   `DrawBy`, `DrawSignature`, `DrawCopyright`, `AnimateParty`, `DrawDragonFire`, a roar of
   speaker noise (@5DE9-5E03), `DrawDragonAlone`. A key press shortens each step.
10. Empty the keyboard and chain-load BOOTUP.BIN.

### BOOTUP.BIN `StartUp` (@120A) and the menu

`TITLE.ASM` `StartUp` sets SP and the same two vectors (int 24h to `CritErrRetry` @1207 at the
end of BDATA, int 23h to `BreakHandler` @1209), sets `Location = 1`, and loads CHARSET.ULT,
SHAPES.ULT, DEMO.ULT, MOVES.ULT, ROSTER.ULT and PARTY.ULT. It calls `AskScenarioDisk`, which is
a single `ret` (section 15). It does **not** seed the random generator (`LIB.INC` comment at
`RandState`: "BOOTUP leaves it at zero"). It does not set a video mode: it inherits mode 4
from ULTIMA (inferred: no `int 10h` AH=0 outside ULTIMA; section 6).

`TitleLoop` (@12B7) plays the MOVES.ULT script on the DEMO.ULT landscape until a key, then
`RunMainMenu` (@13A0). `JourneyOnward` (@1437) refuses without a party, with a "strange disk",
or with no active player, and otherwise chain-loads EXODUS.BIN. It does not write PARTY.ULT
itself; forming or dispersing a party does (`ORGANIZE.ASM` `FormParty` @1792,
`DisperseParty` @18DF). See section 18 item 2 for MAP.md's different account.

### EXODUS.BIN `StartUp` (@24C4)

`WORLD.ASM` `StartUp` runs once:

1. SP to the top of `StackArea`; int 23h to `CtrlBreakHandler` (@24C3, an `iret`), int 24h to
   `CritErrHandler` (@24C1, `mov al, 1`: retry).
2. `DrawFrame` (the screen frame), load CHARSET.ULT into `CharGfx`, draw the player numbers,
   `WindUpdate`, load PARTY.ULT at `PartyTile` (14BA, 112h bytes), `StatusLine`, load
   SOSARIA.ULT into `MapBuf` (0100, 1228h bytes), `AdvanceMoons`, load SHAPES.ULT into
   `TileGfx`.
3. Restore `PlayerXY` from the saved `PartyXY`, `MapWraps = 0FFh`, `SoundOn = 0FFh`,
   `WhirlpoolTick = 1`, `TimeStop = 0`, `LightOn = 0`, `FlushKeys`.
4. Seed `RandState` from the DOS time and date (@2554-2578).
5. `ScrollMsg` and `jmp ReadCommand` (@257F). It never returns: the start-up code becomes a
   buffer (section 4).

It always loads SOSARIA.ULT, whatever `Location` PARTY.ULT holds. That works because every save
writes `Location = 0` (section 9).

---

## 3. Main loop & timing

### Loop structure

There is no single "main loop" routine. EXODUS's turn is a ring of jumps, and every command
handler ends with `jmp MainLoop`:

```
ReadCommand (EXDATA @1B77)        BuildView, then
ReadCommandNoView (@1B7A)         CheckAllOut; prompt; wait for a key or 5 s (Space = Pass);
                                  look the key word up in SurfaceKeys; SI = its prompt;
   |                              jmp through SurfaceCmds
   v
Cmd... handler (LOOP, ACTIONS, EQUIP, ...)
   |  jmp MainLoop
   v
MainLoop (LOOP @1BD5)
   |-- Location = 80h -> jmp PlayerTurnEnd   (COMBAT @8BFC)
   |-- Location = 1   -> jmp DungeonTurnEnd  (DUNMOVE @838D)
   |-- else: AddMoves; leave a town at its edge; PartyUpkeep; moon gates;
   |         AdvanceMoons; whirlpool; the fire inside Exodus's castle
   v
MonTurn (WORLD @226C)             MoveMonsters, SpawnMonster (unless frozen or skipped),
   |                              BuildView
   v
jmp ReadCommandNoView (@22A2)
```

`MainLoop` is the end of a turn, not the key loop (`LOOP.ASM` header). Because combat and the
dungeon also end their commands in `jmp MainLoop`, a shared handler such as Volume or the
"What?" exit spends a turn in whichever mode is active (`COMBAT.ASM` header).

### Command dispatch

Each mode has a table of 33 key words, a parallel table of prompt pointers and a parallel jump
table. The key word is the BIOS word (scan code in AH, character in AL), lower case turned to
upper case first; `repne scasw` finds it and the index selects prompt and handler
(`EXDATA.ASM` `ReadCommand_Find` @1BB5; `DUNMOVE.ASM` `DungeonLoop_Find` @836D).

| mode | keys | prompts | handlers | loop |
|---|---|---|---|---|
| surface and towns | `SurfaceKeys` 1887 | `SurfacePrompts` 18C9 | `SurfaceCmds` 190B | `ReadCommand` |
| dungeon | `DungeonKeys` 7708 | `DungeonPrompts` 778C | `DungeonCmds` 774A | `DungeonLoop` |
| combat | `CombatKeys` 8579 | | `CombatCmds` 85BB | `PlayerTurn` |

A key not in the table goes to `MsgWhat` ("<-What?", sound, `FlushKeys`, `jmp MainLoop`;
`EQUIP.ASM` @7DBA). Other jump tables dispatch spells (`WizardSpellCmds` 594B,
`ClericSpellCmds` 596B), dungeon events (`DungeonEventCmds` 76F8), shops (`ShopCmds` 77CE)
and fountains; [MAP.md](MAP.md) "The command tables" lists them.

### The dungeon loop

`CmdEnter` (@1D69) on a dungeon entrance loads the dungeon file to `DungeonMap` (0900, 890h
bytes) and DUNGEON.DAT to `MapBuf` (0100, 800h bytes), then `jmp EnterDungeon` (@1E3A-1E52).
`EnterDungeon` (@8314) clears `LightOn`, sets level 0 and jumps to `DungeonLoop` (@8327):
`CheckAllOut`, "It's dark!" without a light, a 5-second key wait, dispatch through
`DungeonCmds`. Every dungeon command ends in `jmp MainLoop`, which sends it on to
`DungeonTurnEnd` (@838D): moves, food (`PartyUpkeep`), one turn of light, the level header,
the 3D view (`DrawDungeon` @83A4), then a wandering monster or the cell's event.

### The combat loop

`StartCombat` (@88EA) loads a CNFLCT map over `StartUp`, saves `Location` in `SavedLocation`
and sets `Location = 80h`. Then `CombatRound` (@8B52) -> `PlayerTurn` (@8B5A) for each player,
each command ending through `MainLoop` in `PlayerTurnEnd` (@8BFC), then `FoesTurn` (@914F),
which ends in `jmp CombatRound`. `Victory` (@8FB6) restores `Location` from `SavedLocation`,
rebuilds the surface view unless in a dungeon, and jumps to `MainLoop`
(`COMBAT.ASM` header and routines).

### Other loops

ULTIMA's intro is a straight sequence; BOOTUP loops in `TitleLoop` (@12B7) and its menus
(`RunMainMenu`, `RunOrganizeMenu`, the library's `AskChoice` @4918). Three loops never end:
`Hang` (`PARTY.ASM` @7252, `jmp Hang`), `SetGraphicsMode_Hang` (`INTRO.ASM` @6111) and the
file-error hangs in `LoadFile` and `SaveFile`; a fourth, `StartUp_WaitDisk` (@5DD1), would
spin on 0FFh but never does.

### What drives time

| clock | source | used for |
|---|---|---|
| the 5-second turn timeout | DOS time, seconds (`int 21h` AH=2Ch) | `ReadCommand` @1B82, `DungeonLoop` @833D, `PlayerTurn` @8B96: no key in 5 s is a Space (Pass, key word 3920h) |
| turns | commands | moves, food, moons, creatures, light, combat rounds |
| keyboard polls | every `KeyReady` call | the wind, tile animation, figure frames, combat blink, the whirlpool |
| busy loops | instruction counts | sounds, `Delay` (ULTIMA), `CheckTerrain`'s pauses, `ReadKey`'s 80-poll cursor cycle |

The 5-second wait computes "seconds + 5, modulo 60" and polls until the DOS seconds value equals
it (`ReadCommand` @1B86-1BA1). The game's turn counter is the move count, increased by the
party size each turn (`AddMoves` @7E02, called from `MainLoop` @1BEC and `DungeonTurnEnd`
@8390).

### CPU-speed dependencies

`KeyReady` calls `Animate` on every poll unless `Location = 1` (`LIB.INC` `KeyReady` @47EA).
`Animate` (@47C7) runs `WindUpdate` (not in combat or a shrine), `AnimScroll`, `AnimFlags`,
`BlinkPlayer`, `SwapFrames` and `DrawView`. Each of those counts calls, not time: the wind may
change every 25 calls (`WindUpdate` @4B34), the figures switch frames every 10 (`FrameCount`),
water scrolls every 3 calls (`WaterCount`). `ReadCommand` also calls `MoveWhirlpool` on every
pass of its wait loop, and the whirlpool moves every 4th call (`EXDATA.ASM` @1B93,
`PARTY.ASM` `MoveWhirlpool` header). So on a faster machine all of these run faster, as
FINDINGS "Speed" says.

Because `Animate` ends in `DrawView`, every poll redraws the whole 11 x 11 map window. That
redraw probably dominates the cost of one poll, which limits how fast these effects run on a
given CPU (inferred). Sounds, `Delay` ("AX x 65536 turns of a loop", `INTRO.ASM` @5E5A) and the
pauses in `CheckTerrain` (2000h-iteration loops near @728A and @7299) are plain instruction
counts. No program reads the BIOS tick count or programs the timer (no `int 1Ah`, no port 40h
to 43h in the sources).

### The stack

Each program sets SP once to the top of the library's 256 bytes (`LIB.INC` `StackArea` @1E40).
EXODUS never resets it after `StartUp`: the turn ring is made of jumps, so it stays balanced
as long as every path returns what it pushed. One path drops frames on purpose:
`MoveMonsters` keeps `bp` and does `lea sp, [bp+4]` before `jmp FightCreature`, dropping its
saved registers and the return to `MonTurn` (`WORLD.ASM` @23CB). FINDINGS "Bugs" says the shared
error exits jump to `MainLoop` without resetting SP, and that one path of Hand Equipment leaks
18 bytes each time, unchecked against the 256-byte stack.

---

## 4. Core data structures & memory layout

### EXODUS memory map

| range | name | what | source |
|---|---|---|---|
| 0080-00AC | `Ofs80h`, `CmbMonY` ... `CmbPlrTile` | PSP labels used only as offsets into the combat buffer | `EXDATA.ASM` header |
| 0100-10FF | `MapBuf` | the 64 x 64 map (Sosaria, Ambrosia or a town); in a dungeon DUNGEON.DAT (0100-084A) | [FORMATS.md](FORMATS.md) 3, 9 |
| 0900-1189 | `DungeonMap` | the dungeon file (8 levels of 16 x 16, then messages), in a dungeon only | [FORMATS.md](FORMATS.md) 4 |
| 1100-127F | `MapText` | town speeches (same memory as the dungeon messages) | `EXDATA.ASM` @1100 |
| 1280-131F | `MonTile`, `MonUnder`, `MonX`, `MonY`, `MonTalk` | 32 creature slots, 32 bytes per field | `EXDATA.ASM` |
| 1320-1323 | `WhirlpoolX/Y/DX/DY` | the whirlpool | `EXDATA.ASM` |
| 1324-1327 | `Moon1Phase` ... `Moon2Count` | the moons | `EXDATA.ASM` |
| 1328 | (entry vector) | `dw StartUp` | `EXDATA.ASM` @1328 |
| 132A | `ScreenRowTbl` | 200 words: CGA offset of each scan line, stored in the file | `EXDATA.ASM` @132A |
| 14BA-15CB | `PartyTile` ... `Players` | PARTY.ULT: an 18-byte header and four 64-byte records | [FORMATS.md](FORMATS.md) 6 |
| 15CC-15D2 | `PlayerXY`, `LightOn`, `DungeonLevel`, `TimeStop`, `RideToggle`, `LastKey` | run-time state | `EXDATA.ASM` |
| 15D4 on | file names, `MapFileNames` 16BB, `MapPosTbl` 16E1, command tables, strings | data | `EXDATA.ASM` |
| 1BD5-2990 | LOOP, WORLD, VIEW | code; `StartUp` at 24C4-2581 | MAP.md |
| 2990-58B4 | library | stack, cursor, wind, `RandState`, `TileGfx` (1400h), `CharGfx`, `ScreenSeg`, routines | `LIB.INC` |
| 58B4 on | ITEMS ... TOWNS | code and data to the end of the file | MAP.md |

`Location` (14BC) is the mode switch for the whole program: 0 Sosaria, 1 dungeon, 2 town,
3 castle, 4 shrine, 80h combat, 0FFh Ambrosia (`LIB.INC` header; `CmdEnter` @1DB8-1DF7).

### Player records and the party header

Four 64-byte records at `Players` (14CC), indexed by `bx = Players + n * 40h`
(`PARTY.ASM` `CheckAllOut` @6C2D-6C39). Field layout: [FORMATS.md](FORMATS.md) 6. Most
visible numbers are packed BCD (section 12). BOOTUP keeps the same header in `PartyBuf`
(01BC) and the 20-record roster at `Roster` (02CE, 500h bytes) (`TITLE.ASM` @1271-12AD).

### Creature slots

A creature is five bytes spread over five 32-byte arrays. `MonTile` is the map byte of the
creature (0 = free slot), `MonUnder` the map byte it stands on, `MonTalk` its movement bits
(two high bits) and speech number (low six) (`WORLD.ASM` header and `MoveMonsters`;
`EQUIP.ASM` `CmdTransact` @804B). The creature is also written into the map itself: a move
puts `MonUnder` back in the old cell, keeps the new cell's byte in `MonUnder` and writes
`MonTile` there (`MoveMon_Go` @2469-2495). So the map buffer always shows the creatures, and
the view needs no separate overlay. `FindMonster` (@7F96) searches the slots for a cell.

The slots are part of the map file (`MapBuf + 1180h`), so saving SOSARIA.ULT saves the
creatures, and loading a town brings its people (inferred from the layout and the 1228h load
size).

### Combat arrays

A CNFLCT file (0B0h bytes) is loaded over `StartUp`: 121 bytes of 11 x 11 map, then the foes'
x (+80h), y (+88h), tile underneath (+90h), hit points (+98h), and the players' x (+A0h),
y (+A4h), tile underneath (+A8h) and own tile (+ACh) (`COMBAT.ASM` header). The library's
`ReadKey` reaches the same arrays as `ViewTiles[bx] + 0A0h` and so on (`LIB.INC` @482C-4838).

### Memory with two uses

| memory | first use | later use | source |
|---|---|---|---|
| 0100-084A | map | DUNGEON.DAT code (dungeon only) | `LOOP.ASM` @1E44-1E4F |
| 1100-127F | town speeches | dungeon messages | [FORMATS.md](FORMATS.md) 9 |
| 24C4-2581 | `StartUp` code | `ViewTiles` (11 x 11 view), combat maps (0B0h), pictures (79h) | `WORLD.ASM` header |
| `TileGfx` | SHAPES.ULT as loaded | animated in place (rows rotated, frames swapped) | `LIB.INC` `ScrollTile`, `SwapFrames` |
| PSP:00FA-00FF | DOS PSP | planted chain-load instructions | section 2 |

`BuildView` uses three start-up instructions as view cells (`ViewCell31` @24F5 for the cell
north of the party, `ViewCell3B` @24FF for west, the party and east, `ViewCell45` @2509 for
south) and saves the neighbours into `TileEast` ... `TileHere` (2599-259D) (`WORLD.ASM`
header, `VIEW.ASM` `BuildView`). The library's `CombatPartyX`, `CombatPartyY`,
`CombatUnderTile` and `CombatPartyTile` are likewise labels on start-up instructions
(@2564-2570), valid once a combat map is loaded there.

### BOOTUP and ULTIMA

BOOTUP: library tables space 0103-01B8, `DiskCheckResult`, `PartyBuf` 01BC, `Roster` 02CE,
`DemoTiles` 07D2, `MovesCells` 0844, chain-load cells `ChainInt21` 00FA, `ChainJmp` 00FC,
`ChainJmpAddr` 00FE (`BDATA.ASM`). ULTIMA: `Location` 0105, `PictureBuf` 0115 (4000h),
`VideoSeg` 4115, `NamePoints` 4117, `DiskCheckResult` 432C, `AnimFrames` 432D, `RowTbl` 5A62
(`UDATA.ASM`). ULTIMA puts the library's program symbols at 0000 and in the PSP command tail
(00A0-00AC), since it has no combat (`UDATA.ASM`).

---

## 5. World representation

### Maps

Sosaria, Ambrosia, the towns and the castles are all 64 x 64 bytes, row by row, loaded into the
same `MapBuf`. A cell is read by `MapCellAddr` (`VIEW.ASM` @28DF): `BX = MapBuf + y*64 + x`,
`AL` = the byte, the shape times 4. `MapWraps` (24C0) decides the edges: 0FFh on Sosaria and
Ambrosia (coordinates wrap), 0 in towns and castles, where a cell outside shows grass
(`VIEW.ASM` `BuildView` header; `CmdEnter` @1DE2, @1DFF; `ExitToSosaria` @6463). A town is
left by reaching x 0 or y 0 (`MainLoop` @1BF6-1C04).

Entering is a table lookup: `CmdEnter` searches `MapPosTbl` (19 x, y words) for the party's
position with `repne scasw`, takes the file name from `MapFileNames` with the same index, saves
Sosaria and the party, sets `Location` from the tile (5 dungeon, 6 towne, 7 castle) and loads
the file over `MapBuf` (@1D8E-1E37). Entering keeps the moon phases across the load
(`push word ptr Moon1Phase` @1E25). Leaving (`SHRINE.ASM` `ExitToSosaria` @6458) reloads
SOSARIA.ULT from disk.

### Dungeons

Eight levels of 16 x 16 bytes at `DungeonMap` (0900); `DungeonCell` (@28F2) gives
`DungeonMap + level*256 + y*16 + x`. A byte of 80h and up is wall-like (80-BF wall, C0-FF a
wall with a door), below 80h bit 10h is a ladder up, 20h a ladder down, 40h a chest, and the
low nibble an event 1-8 (`DUNGEON.ASM` header; [FORMATS.md](FORMATS.md) 4). The party's facing
is `Facing` (58CC).

### Small maps

Combat maps and the four pictures (shrine, fountain, brand, time) are 11 x 11 shape maps loaded
straight into the view buffer at `StartUp` and drawn by `DrawView` (`COMBAT.ASM` @89BD-89C4;
`DUNEVENT.ASM` @9421-942F, @9457-9465, @9550-955E; `SHRINE.ASM` @6387-6395).

The moons, the moon gate, the town of Dawn and the whirlpool are map state in the same file,
changed by `AdvanceMoons` (`WORLD.ASM` @20AE) each turn and `MoveWhirlpool` (`PARTY.ASM` @7347)
on polls ([FORMATS.md](FORMATS.md) 3).

---

## 6. Rendering

### Video mode

Only ULTIMA sets the mode: `SetGraphicsMode` (`INTRO.ASM` @607E) reads the current mode, and if
it is 7 (monochrome) tests that B800:0000 answers to three patterns and that the BIOS
equipment word agrees with `int 11h`, then marks colour as the initial display. It sets mode 4
(320 x 200, 4 colours), background black and palette 1 (cyan, magenta, white) with `int 10h`
AH=0Bh. On failure it prints "Unable to access graphics display." through BIOS teletype and
hangs. BOOTUP and EXODUS write to B800 without setting a mode (inferred from the absence of
`int 10h` AH=0 in their sources; the only `int 10h` calls there are window scrolls).

All drawing writes CGA memory directly through `ScreenSeg` (B800h, `LIB.INC` @43E9). Even scan
lines are at 0000, odd lines at 2000h; a text cell row is 140h bytes in each bank
(`LIB.INC` header; `VIEW.ASM` `DrawFrame` header). ULTIMA builds its own `RowTbl` at run time;
EXODUS carries `ScreenRowTbl` as data, which DUNGEON.DAT also reads (section 4).

### Screen layout (EXODUS)

| area | cells | drawn by |
|---|---|---|
| frame | magenta pattern 2222h: edges, a divider at column 23, lines at rows 0, 4, 8, 12, 16 on the right | `VIEW.ASM` `DrawFrame` @2716 |
| map window | 11 x 11 tiles of 16 x 16 pixels at pixel (8, 8), text cells 1-22 | `LIB.INC` `DrawView` @4AEA |
| status boxes | four players on the right, rows 0-16 | `PARTY.ASM` `StatusLine` @6CC3 |
| moons | row 0, column 8 | `WORLD.ASM` `AdvanceMoons` |
| wind | row 17h, column 6 | `LIB.INC` `WindUpdate` @4B50 |
| message window | rows 11h-17h, columns 18h-27h | `VIEW.ASM` `PrintMsg` @26A9 |
| file errors | row 18h | `LIB.INC` `LoadFile`, `OpenFile` |

### Text

Text is 40 x 25 cells of 8 x 8 pixels. `PutChar` (@440C) draws one character at the cursor with
`DrawChar` (@4440) from `CharGfx` (CHARSET.ULT: 128 characters of 16 bytes, 4 even lines then 4
odd) and advances; past column 39 it wraps, and there is no scrolling in the library
(`LIB.INC` header). The cursor is one word `CursorCol`/`CursorRow`, swapped with DX by
`SwapCursor` to print somewhere and come back.

EXODUS's messages go through `PrintMsg` (`VIEW.ASM` @26A9): a NUL-ended string at SI, 0Ah for a
new line; a new line or a character past column 27h scrolls the message window up with BIOS
`int 10h` AH=06h (`ScrollMsg` @26F4) and continues at column 18h of row 17h. Strings live in
data and are passed by pointer (`lea si, Msg...`), never inline after the call. The source
quotes them above their labels with "/" for 0Ah and "|" for the NUL (`TEXT.ASM` header).

### Tiles and the map window

A tile is 64 bytes: 8 even lines then 8 odd lines of 4 bytes (`LIB.INC` `TileGfx`). 
`DrawTileBlock` (@4528) draws a block of AL x AH tiles from a byte list at BX using the tile
graphics at BP to screen offset DI; `DrawView` calls it with 11 x 11, `ViewTiles`, `TileGfx`
and offset 142h (row 1, pixel 8). BOOTUP uses the same routine for its 19 x 6 demonstration
landscape (`TITLE.ASM` @1290-129F).

`BuildView` (`VIEW.ASM` @27CD) fills `ViewTiles` with the 121 shape numbers around the party,
wrapping or filling with grass as `MapWraps` says, stores the neighbours in `TileEast` ...
`TileHere`, puts `PartyTile` in the centre (cell 3Ch), hides every cell whose line to the
centre passes forest, mountains, wall or void by setting it to void (24h), using the step
tables `SightStep` and `SightRowStep` (@27B7, @27C2), and calls `DrawView`. `ViewTileAt`
(@4B05) addresses one cell by view row and column; effects such as fire bolts write a tile
there, redraw, and put the old tile back (`WORLD.ASM` `MonShoot` @2388-238E).

### Animation

Animation edits the tile graphics, then the next `DrawView` shows them. `ScrollTile` (@463A)
scrolls a tile down one pixel line (water, lava, force fields, moon gates; `AnimScroll` @4660),
`AnimFlags` (@46AF) moves the flags of towns, castles and ships, `SwapFrames` (@4727) exchanges the figures' two
frames in `TileGfx`, and `BlinkPlayer` (@4768) alternates the active combat member's tile with
the tile under it. All run from `Animate`, so only while the program polls the keyboard and
`Location` is not 1. ULTIMA and BOOTUP keep `Location = 1` so none of this runs there; BOOTUP
animates its demonstration with its own `AnimateDemo` (`CREATE.ASM` @1D71).

### Flashes

Four EXODUS routines point DS at the screen to invert areas: three in `PARTY.ASM` (from @717C,
@71C6 `FlashView`, @71F0) and one in `ENDING.ASM` (@A496), each `mov ds, word ptr ds:[4F39h]`.
`FlashView` inverts the 176 x 176-pixel map window and is called in pairs around a sound
(`PARTY.ASM` @71C1 header). The address is written as a number; see section 18 item 13.

### The 3D dungeon view

`DUNEVENT.ASM` `DrawDungeon` (@9630) clears the map window (`ClearView`, a BIOS scroll of rows
1-22, columns 1-22), and if `LightOn` is not 0 loads AL = facing, AH = level, BX = party x, y
and does `call near ptr MapBuf` (@9648): the call reaches DUNGEON.DAT's first instruction,
`jmp DrawDungeonView` at 0100, whose code starts at 0447 (`DUNGEON.ASM`).

`DrawDungeonView` looks at up to 32 "view slots" (cells up to three ahead and three to each
side, near to far, from `SlotDXTbl`/`SlotDYTbl`, rotated to the facing by `DrawSlot` @0533),
stops a line of sight at the first wall and draws each cell's wall face, door, ladders and
chest. Everything is white ORed into CGA memory: walls are vertical stripes every second pixel
(`DrawFace` @05B5), a door fills the gaps, ladders are lines (`DrawLine` @06D5), a chest a box
(`DrawChest` @0758). Each step away halves the size (front faces 80h, 40h, 20h, 10h wide). The
view has its own coordinates 0-80h; screen = view + 20h. The overlay reads the dungeon at
`DMAP EQU 900h` and the row table at `ROWTAB EQU 132Ah`, fixed addresses in EXODUS
(`DUNGEON.ASM` header).

### Gem maps and intro graphics

`ShowGemMap` (`VIEW.ASM` @259E) draws the whole 64 x 64 map at 2 x 2 pixels a cell with a pattern
by shape and flashes the party until a key. `ShowDungeonMap` (@2909) prints the current level
as 16 x 16 characters and flashes a `*` at the party. ULTIMA copies BLANK.IBM to the screen whole, then builds the title from scan-line pieces of
EXOD.IBM (`CopyPicture` @5F6C, with a static dissolve), plots the signature point by point from
NAME.DAT (`DrawSignature` @5E68, `PlotPixel` @5F41) and draws the party's walk from ANIMATE.DAT
(`DrawAnimFrame` @6024) (`INTRO.ASM` header).

---

## 7. Input

### The keyboard routines

| routine | what | source |
|---|---|---|
| `KeyReady` | BIOS `int 16h` AH=1; ZF set = no key; runs `Animate` unless `Location = 1` | `LIB.INC` @47EA |
| `ReadKey` | shows cursor glyph 1Eh, polls 80 times, calls the empty `IdleNop`, repeats; erases the cursor; in combat redraws the active member and restarts the blink; BIOS `int 16h` AH=0; AH = scan code, AL = character | `LIB.INC` @47FD |
| `ReadLine`, `ReadNumber`, `ParseNumber`, `AskChoice` | line input, numbers, menu choice by a key list | `LIB.INC` @45B3, @498F, @488E, @4918 |
| `ReadAmount` | up to 4 BCD digits | `EQUIP.ASM` @7D1A |
| `AskDirection` | a direction key -> a step | `HAND.ASM` @7AEA |
| `FlushKeys` | sets `Location = 1` (no animation), then `sti` / three `nop` / `cli` / `KeyReady` / `ReadKey` until empty; restores `Location` and the flags | `PARTY.ASM` @6C53 |

Only the BIOS is used for keys: two `int 16h` sites, both in the library. Commands compare
the whole key word, so arrows work by scan code (inferred from the key words in the tables
and `MonTurn`'s `ArrowKeys` comparison at @2279). The idle hook `IdleNop` (@45B2) is a bare
`ret`.

### Timeout as input

When no key arrives in 5 seconds the loops substitute 3920h (Space), so the turn passes as if
the player had pressed Space (section 3). Error exits call `FlushKeys` so type-ahead does not
run on after "What?" or "Invalid Move!" (`EQUIP.ASM` `MsgNoneLeft` ... `MsgIncapacitated`
@7DA8-7DF0).

Ctrl-Break does nothing (int 23h is an `iret` in every program) and int 24h answers "retry"
(section 2).

---

## 8. Sound

All sound is the PC speaker driven through bit 1 of port 61h in timed loops; nothing programs
the timer, so pitch and length depend on CPU speed (`LIB.INC` `Sound` header). `Sound`
(@4B99) does nothing when `SoundOn` is 0 or AL is below 0F4h, else calls `SoundTbl[NOT AL * 2]`:

| code | routine | caller supplies | source |
|---|---|---|---|
| FF | `SndBuzz` | | @4BB9 |
| FE | `SndBeep` | | @4BDB |
| FD | `SndWarble` | BL, BH | @4BFD |
| FC | `SndNoise` | BL | @4C56 |
| FB | `SndFall` | | @4C7F |
| FA | `SndRise` | | @4C9A |
| F9 | `SndWarbleE0` | | @4CB8 |
| F8 | `SndNoiseRise` | | @4CC2 |
| F7 | `SndHit` | | @4CE8 |
| F6 | `SndTick` | | @4CF2 |
| F5 | `SndTrill` | DL | @4D1E |
| F4 | `SndSlowFall` | | @4D4E |

The Volume command toggles `SoundOn` (`LOOP.ASM` `CmdVolume` @2018; combat `CCmdVolume`
@8CEA). Callers that pass warble parameters include `Victory` (BL 80h/60h, BH 10h/40h, @8FC5-
8FD8) and Lord British's level-up (BL 80h, BH 40h, `EQUIP.ASM` @80AC-80B2). ULTIMA's dragon roar
does not go through `Sound`: it toggles port 61h itself 400h times at random intervals
(`INTRO.ASM` @5DE9-5E03).

---

## 9. File I/O, data formats & saving

### FCB I/O

All file access is DOS FCB calls on the FCB at PSP:5Ch, one record per file
(`LIB.INC` header):

| routine | calls | on error | source |
|---|---|---|---|
| `LoadFile` (BX buffer, CX size, DX name) | 1Ah DTA = BX; 29h parse; `OpenFile`; record size CX; 14h read; 10h close | file size 0: "Unable to read file" at row 18h, then hang; read errors are not checked | `LIB.INC` @4A30 |
| `SaveFile` | same, 15h write | "Unable to write file", hang | `LIB.INC` @49E0 |
| `OpenFile` | 0Fh open | "Wrong Diskette!" at row 18h, a beep, wait for a key, retry for ever | `LIB.INC` @4A83 |

The file name was meant to follow the error message, but `SI` has been overwritten by then, so
15 spaces (`MsgBlankLine`) print instead (`LIB.INC` comment at `MsgUnableRead`). The DOS calls
in the whole game are 0Fh, 10h, 14h, 15h, 1Ah, 29h, 2Ah, 2Ch and 33h (a count of the `mov ah`
before each `int 21h`).

### Who reads what

The full table, sizes and load addresses are in [FORMATS.md](FORMATS.md) 1. Only two
programs write: BOOTUP writes ROSTER.ULT and PARTY.ULT (`ORGANIZE.ASM` @1865, @1873, @1917,
@1925; `CREATE.ASM` @1A38, @1B2E), EXODUS writes SOSARIA.ULT and PARTY.ULT.

### Saving

| routine | writes | when | source |
|---|---|---|---|
| `SaveParty` | PARTY.ULT, 112h bytes from `PartyTile` | from the others; `ExitToSosaria` | `WORLD.ASM` @2097 |
| `SaveSosaria` | SOSARIA.ULT (1228h bytes of `MapBuf`, with creatures and moons), then `SaveParty` | entering a town or dungeon (`CmdEnter` @1E11), Quit (`CmdQuit` @1F3F), the whirlpool (@21AD) | `WORLD.ASM` @207D |
| `SaveGame` | PARTY.ULT, plus SOSARIA.ULT when on the surface (also in a surface fight); `Location` is set to 0 while writing | a death, all out, the end | `PARTY.ASM` @6B91 |

`CmdEnter` saves before it changes `Location` and sets `PartyXY` to the entrance first, so the
saved party always stands on Sosaria at a known position (`LOOP.ASM` @1DA4-1E14). Quit &
Save works only on Sosaria and the game goes on afterwards (`CmdQuit` @1F25). Nothing ever
writes a town or dungeon file: towns reload fresh from disk each visit (inferred: no
`SaveFile` with a town name in the sources).

### Data formats

Character records, PARTY.ULT, the maps, dungeons, combat maps, graphics and the intro files:
[FORMATS.md](FORMATS.md). `tools/u3fmt.py` reads and renders them.

---

## 10. Conversation

Talking is the T command, `CmdTransact` (`EQUIP.ASM` @7FC6). It asks a player and a direction,
then:

1. `FindMonster` on the cell. If a creature is there:
   - Lord British (tile 4Ch): the level-up check (rules in [MECHANICS.md](MECHANICS.md)),
     `FlashView`, a warble, `FlashView` (@807B-80B8).
   - Otherwise its `MonTalk` byte: 0C0h prints "Eat Death Scum!", a low-six-bit value of 0
     "Good day!", any other n prints speech n-1 (@8043-8067).
2. No creature but a counter (map bytes 94h-0E4h) with a merchant (40h) one cell further: a
   shop. West-facing counters are the horse seller; otherwise the shop is chosen by the
   player's y AND 7 through `ShopCmds` (77CE) (@7FEF-802A).
3. Otherwise "Not Here!".

A speech is found through a word table at the start of `MapText` (1100): `si = MapText[2 *
(n-1)]`, then `lea si, MapText[si]` and `PrintMsg` (@8056-8064). The speeches come with the
town file, since `MapText` is inside the 1228h-byte load. There is no keyword parser: one
creature has one fixed text. A leftover `shr al, cl` with CL = 0 sits in the path and does
nothing (@804D-8050, its own comment). Shops, Radrion's verses and the pub are menus driven by
`AskChoice` over tables in TEXT and ACTIONS (`TEXT.ASM` header, `TOWNS.ASM` header).

---

## 11. Creature movement / AI

### On the map

`MonTurn` (`WORLD.ASM` @226C) runs after every surface or town command. On horseback or in a
ship it skips every other arrow-key move (`RideToggle` flips 1, -1; any non-arrow command
resets it), and while Negate Time runs (`TimeStop`) it only counts down. Otherwise it calls
`MoveMonsters` and `SpawnMonster`, then `BuildView`.

`MoveMonsters` (@23A5) walks the slots from 31 down to 0:

| where / `MonTalk` high bits | behaviour |
|---|---|
| Sosaria (any) | step towards the party (`MonStepToPlayer`, `SHRINE.ASM` @633B); a step onto the party starts a fight (`lea sp, [bp+4]`, `jmp FightCreature`, @23CB-23D0) |
| town, 0 | stands |
| town, 1 | half the time a random step of -1/0/+1 in x and y (`SignStep`); never onto x 0 or y 0 |
| town, 2 | steps towards the party, never onto it (no attack) |
| town, 3 | as on Sosaria |

A step is tried diagonally, then vertically, then horizontally; `MonCanEnter` (@2228) allows
water for sea creatures and grass and the like for the others, and no other creature. Dragons
(74h) and pirates (3Ch) also fire (`MonShoot` @232F): half the time, if inside the view, a fire
bolt flies up to three cells towards the party through the view buffer and hurts the party if
it reaches the centre.

`SpawnMonster` (@22A5), on Sosaria only, fills a free slot with a kind from `SpawnTiles`
(1965), chosen as `rnd(13) AND rnd(13)`, at a random cell outside the party's row and column,
only on its own ground (grass or water), hostile (`MonTalk` 0C0h). The odds: MECHANICS 12 and
section 18 item 10.

### In combat

`FoesTurn` (`COMBAT.ASM` @914F): while `TimeStop` runs the foes lose the round. Otherwise each
live foe: next to a player it attacks (`FoeAttack` @9244); a dragon may breathe fire
(`FoeBreathe` @90FD); the spell casters may strike a random player with magic; else
`FoeChooseMove` (@9020) picks the nearest player by |dx| + |dy| (ties to the later one) and a
step diagonal, vertical, then horizontal that `FoeCanEnter` (@8FEB) allows. There is no
fleeing for either side; a move off the 11 x 11 map is refused (`COMBAT.ASM` header). The odds
and damage: [MECHANICS.md](MECHANICS.md).

### In dungeons

Dungeon monsters do not walk: `DungeonTurnEnd` may start a fight on an empty cell, picks the
kind from the level, marks the cell as a chest for afterwards and calls `StartCombat`
(`DUNMOVE.ASM` `DungeonTurnEnd` header).

---

## 12. Rules-engine implementation

How the rules are coded (the rules themselves: [MECHANICS.md](MECHANICS.md)):

- **Packed BCD.** Gold, food, hit points, experience, the move count and the prices are packed
  BCD, added and subtracted with `daa`/`das`. `TransferBcd` (`EQUIP.ASM` @7D74) moves a BCD
  amount from one count to another and reports a full or short transfer; `ReadAmount` reads
  BCD digits; the library prints BCD with `PrintBcdByte`/`PrintBcdWord` (@4863, @4858) as hex
  digits. Lord British's level-up is `add al, 1 / daa` on the hundreds byte (@809C-809F).
- **Binary where needed.** Attributes are converted for most uses (MECHANICS 15.4).
- **Jump tables everywhere.** Commands, spells (16 per class; `CastSpell` @5D83 picks the
  table by class), dungeon events (by cell value), fountains (by x AND 3), shops (by y AND 7):
  the data chooses the code by index (section 3).
- **Shared exits.** Many handlers end with `jmp MsgWhat`, `MsgNotHere`, `MsgNoneLeft`,
  `MsgIncapacitated` or `MsgInvalidMove`, each a message, a sound, `FlushKeys` and
  `jmp MainLoop` (`EQUIP.ASM` @7DA8-7DF0). `MAGIC.ASM` funnels every spell through
  `Cast_Done` (`StatusLine`) or `Cast_Failed`.
- **Location tests.** Most commands start by comparing `Location` (0, 1, 80h, 0FFh) and refuse
  elsewhere (for example `SpellRepond` @5F9F, `CmdQuit` @1F28).
- **Random tests by threshold.** Odds are written as `Random(n)` compared with a constant or
  tested by `shl dl, 1` for the top bit (`SpawnMonster` @22B7, `MonShoot` @2339). Because of
  how `Random` reduces (section 14), the real odds differ from the obvious reading; MECHANICS
  conventions and section 12 work them out.

---

## 13. Memory management

There is none in the DOS sense. No program allocates, frees or resizes memory (no `int 21h`
AH=48h, 49h or 4Ah) and none uses EXEC (4Bh) or terminate (4Ch) (section 9's list of DOS
calls). Each image lives in its one 64 KB segment, as a COM program owns all memory DOS gave
it. The only exit to DOS is ULTIMA's `jmp near ptr PspInt20` when BOOTUP.BIN cannot be opened
(`INTRO.ASM` @5E57); BOOTUP never exits; EXODUS ends only in `Hang` (from `CheckAllOut`
@6C4B and the ending; `ENDING.ASM` header).

Space is managed by reuse, fixed at assembly time: the next program overwrites the current one
(section 2), the dungeon overlay overwrites the map, combat maps and pictures overwrite the
start-up code, town speeches and dungeon messages share 1100 (section 4). Nothing loads over
`StartUp` before `StartUp` has finished (it ends in `jmp ReadCommand`), and nothing loads over
0100 except a map or DUNGEON.DAT, so the overlay stays resident for the whole dungeon visit
(inferred from the `LoadFile` call sites: `LOOP.ASM` @1E30-1E4F, `WORLD.ASM` @21C9, @2209,
@24F9-252F, `SHRINE.ASM` @6392, @647F, `COMBAT.ASM` @89C4, `DUNEVENT.ASM` @942C, @9462,
@955B).

---

## 14. Random number generator

`LIB.INC` `Random` (@4601):

- **State**: `RandState`, 16 bytes (a 128-bit number, byte 0 most significant), in the library
  at @1F43 (`LIB.INC` comment).
- **Step**: for i = 14 down to 0, byte i += byte i+1 plus carry; then the number is increased
  by 1. A long additive generator over the 16 bytes.
- **Output**: DL = byte 0 reduced modulo DH by repeated subtraction. DH = 0 would never end
  (the loop has no exit for it). So `Random` with DH = 87h, for example, gives 0-86h but not
  uniformly; MECHANICS's conventions and section 12 give the exact distributions.
- **Seed**: ULTIMA (@5D18-5D3C) and EXODUS (@2554-2578) fill the eight words with the DOS time
  (AH=2Ch) and date (AH=2Ah), each value twice: +0 year, +2 month/day, +4 hour/minute,
  +6 second/hundredths, and again from +8. BOOTUP never seeds, so its random numbers start
  from zero state, but it inherits nothing either, because loading BOOTUP.BIN over ULTIMA
  replaces the library's data with the file's zeros (inferred from the chain load).

### The wind

`WindUpdate` (@4B2A) is the main consumer outside the rules: every 25th call it draws
`Random(9)`; 0-4 sets that wind (0 calm, 1 north, 2 east, 3 south, 4 west), 5-8 forces a change
to north ... west, drawing again if that equals the current wind. It prints the wind on row 17h
every call. It is called from `Animate` (polls) and once by EXODUS's `StartUp` (@24FF). Only a
frigate cares about the wind (`PARTY.ASM` @723B-7242).

---

## 15. Copy protection & platform specifics

### Copy protection

The library holds a disk check that read track 9 sectors 16 down to 1 with `int 13h` into
C000:0000; its first three bytes are overwritten with `mov al, n / ret`, so the rest is dead
and still pops what it no longer pushes (`LIB.INC` `DiskCheckStub` header; FINDINGS "The copy
protection"). Only ULTIMA calls it (@5D8D), stores AL in `DiskCheckResult` and would hang at
`StartUp_WaitDisk` (@5DD1) on 0FFh. BOOTUP's `AskScenarioDisk` (`CREATE.ASM` @1DC6) is a `ret`
written over the first byte of `mov dh, 17h`; its dead remainder would have prompted for the
scenario disk, run the check and offered drive letters, and `JourneyOnward`'s "(Strange Disk)"
can never appear. Whether Origin or GOG made these patches is open (FINDINGS).

### Platform specifics

CGA mode 4 only (section 6), BIOS keyboard (section 7), port 61h sound (section 8), DOS FCB
files (section 9), DOS time (sections 3 and 14), interrupt vectors written directly into
0000:008C-0093 (section 2). Two more:

| feature | how | source |
|---|---|---|
| stray call | `int 15h` with AH=2Ch in `MoveWhirlpool`, which is no DOS call; DH is probably unchanged (its comment calls it a bug) | `PARTY.ASM` @73F2 |
| equipment | `int 11h` and the BIOS word at 0040:0010 (ULTIMA only) | `INTRO.ASM` @608D-60D5 |

Interrupt use in live code: `int 10h` 8 times (ULTIMA 5, BOOTUP 1, EXODUS 2), `int 11h` once,
`int 15h` once, `int 16h` twice, `int 21h` throughout; `int 13h` only inside the dead
`DiskCheckStub` bytes.

---

## 16. Lineage

What the repository supports:

- The credits read "(C)-1983 By James R. Van Artsdalen and Lord British" (PLAN 2.3).
- **Not shared with Ultima II's PC program**: "Nothing is shared with ULTIMAII.EXE (checked by
  byte runs)" (PLAN 2.2). The two PC versions are separate code.
- **Shared habits with Ultima II** (MECHANICS 15.4): packed BCD for visible numbers, a 64 x 64
  map with 32 creature slots, shops chosen by position, one blow per turn. U3 departs in its
  rules (regeneration, Lord British's levels, separate tactical combat with four players).
- **Code character**: hand-written, save-all prologues, `lea` for addresses, few
  `EB xx 90` jumps (1/2/6 per image against 113 in U2), consistent with MASM and short
  jumps written by hand (PLAN 2.3, 2.4; HANDOFF "Toolchain facts").
- The same library source assembled into three programs at different origins, with small
  differences in EXODUS (PLAN 2.2).

MECHANICS 15.3 puts comparisons with the Apple II original out of scope, and so does this
document. Section 17 compares the program with Ultima II's in detail.

---

## 17. Changes since Ultima II

How the PC Ultima III program differs, as software, from the PC Ultima II program ULTIMAII.EXE.
Section 16 already says that no code is shared and names the habits the two have in common; this
section summarises that and adds the rest. The changes a player sees are in
[MECHANICS.md](MECHANICS.md) 16, and what was new for the decompilation work is in
[LESSONS-DECOMPILATION.md](LESSONS-DECOMPILATION.md) 2. **Citations**: "u2 ENGINE 9" is section 9
of the sister repository u2-decompiled's docs/ENGINE.md, and a routine after it is in that
repository's `src/`; "here" is a section of this document and a routine in this repository's
`src/`. Each line is tagged **New**, **Kept**, **Changed** or **Removed**.

### Platform and toolchain

- **Kept.** Both rebuild byte for byte with MASM 4.00 (3.00 gives the same bytes) and LINK 3.05
  (u2 ENGINE 1; here 1).
- **Changed.** U2 is one MZ EXE whose build ends with a post-link step that copies in the remains
  of a 1989 protection envelope; U3 is four COM-style images written from offset 0100, with no
  envelope (u2 ENGINE 1, `tools/postlink.py`; here 1, LESSONS-DECOMPILATION 2).
- **Changed.** U2 is a transliteration of the Apple II 6502 program (`stc; cmc; sbb` for SBC,
  "zero page" variables, page-aligned buffers); U3 is hand-written 8086 with save-all prologues
  and `lea` for addresses, credited to James R. Van Artsdalen (u2 ENGINE 16; here 16, PLAN 2.3).
  A count made for this section: `cmc` occurs on 159 lines of u2's `src/` and on none of this
  repository's.
- **Kept.** DOS 1.x style: FCB files in the current directory, BIOS keyboard, CGA only, no DOS
  memory calls, no EXEC (u2 ENGINE 13, 15; here 9, 13, 15).
- **Changed.** DOS calls: U2 uses 0Fh, 10h, 1Ah and the random block functions 27h/28h, all in
  `TEXTIO.ASM` `ReadWriteFile`; U3 uses 0Fh, 10h, 14h, 15h (sequential read and write), 1Ah, 29h
  (parse a name), 2Ah and 2Ch (date and time) and 33h (break checking) (u2 ENGINE 9, 15; here 9).
- **New.** U3 writes the Ctrl-Break and critical-error vectors itself (an `iret` and "retry")
  (here 2, `INTRO.ASM` `StartUp`). U2 sets no vector: its only `int 21h` calls are the four in
  `TEXTIO.ASM` `ReadWriteFile` (u2 ENGINE 9) **(inferred** from a search of u2's `src/`**)**.
- **Changed.** U2 never returns to DOS (u2 ENGINE 2, "Shutdown"); U3 returns only when BOOTUP.BIN
  cannot be opened (here 13, `INTRO.ASM` `StartUp_ChainLoad`). **Kept**: both end the game in an
  endless loop.

### Program structure and size

- **Changed.** One program became three plus an overlay. ULTIMAII.EXE holds title, menu,
  character creation and game, and creation restarts it with `call ProgramEntry` (u2 ENGINE 2,
  `CHARGEN.ASM` `CreateCharacter`). U3's ULTIMA.COM (intro), BOOTUP.BIN (menu, roster, creation)
  and EXODUS.BIN (game) each read the next file over themselves through a planted `int 21h`, and
  DUNGEON.DAT is a code overlay (here 1, 2, `TITLE.ASM` `JourneyOnward`).
- **Changed.** Size: U2 is code 0100-740B plus 16B0h bytes of data, in 19 modules (u2 ENGINE 1);
  U3 is 36692 + 19572 + 44234 + 1866 bytes in 25 program modules and one shared library (here 1).
- **Changed.** U2 has a CODE and a DATA segment in one group, with DS = load + 0741h and its own
  stack segment (u2 ENGINE 1, 4); U3 has one segment, CS = DS = ES = SS (here 1).
- **New.** One library source (screen, text, keyboard, files, sound, random numbers) assembled into
  three programs (here 1, `LIB.INC`). U2, a single program, has nothing to share.
- **Kept.** A turn is a ring of jumps that every command handler ends by jumping into (u2 ENGINE 3,
  `MAIN.ASM` `EndCommand`; here 3, `LOOP.ASM` `MainLoop`). **Changed**: U2's `MainLoop` resets SP
  to 100h every turn, so stray return addresses are harmless; U3 sets SP once and its shared error
  exits leave words behind (u2 ENGINE 3; here 3, "The stack"). Both have a 256-byte stack.
- **Changed.** Dispatch: U2 has one 26-entry letter table, `CmdJumpTbl`, reached by its only
  indirect branch (u2 ENGINE 3, `MAIN.ASM` `DispatchCommand`); U3 has a 33-entry table of BIOS key
  words per mode searched with `repne scasw`, and jump tables for spells, dungeon events, shops and
  fountains (here 3, 12, `EXDATA.ASM` `ReadCommand`).

### Memory and overlays

- **New.** A code overlay: DUNGEON.DAT is loaded over the map buffer in a dungeon and called with
  `call near ptr MapBuf` (here 4, 6, `DUNEVENT.ASM` `DrawDungeon`). U2 has no overlay and keeps one
  map in a fixed buffer (u2 ENGINE 13).
- **New.** Memory with two uses: the start-up code becomes the view, combat-map and picture buffer,
  and town speeches share memory with dungeon messages (here 4, `WORLD.ASM` `StartUp`). U2's
  buffers are fixed offsets after its data (u2 ENGINE 4).
- **Changed.** The layout contract: U2 depends on 256-byte-aligned map and shape buffers, an Apple
  II habit (u2 ENGINE 13); U3 depends on addresses fixed between programs, BOOTUP's jump through
  1328h and the overlay's reads of 900h and 132Ah (here 2, 18 items 13-14).
- **Kept.** Only one map is in memory; every place is reloaded into the same buffer (u2 ENGINE 13;
  here 5, 13).

### Data files and formats

- **Changed.** A place is one .ULT file (64 x 64 map, 32 creature slots, speeches, whirlpool and
  moons, loaded as 1228h bytes) instead of three files MAP, MON and TLK named by a letter, the era
  and the place type (u2 ENGINE 9, `LOAD.ASM` `LoadMapAndMonsters`, `LoadTalkFile`; here 4, 5,
  [FORMATS.md](FORMATS.md) 3).
- **Changed.** Characters: ROSTER.ULT (20 records of 64 bytes) and PARTY.ULT (an 18-byte header and
  four records) replace the single 256-byte PLAYER record (u2 ENGINE 4; here 4,
  [FORMATS.md](FORMATS.md) 6).
- **Changed.** Graphics: SHAPES.ULT (80 tiles of 64 bytes, second animation frames included) and
  a font, CHARSET.ULT, replace 64 tile records of 42h bytes in the data segment and the MONSTERS
  file of 4 x 4 blocks for the 3D view; whole screens are .IBM files instead of PIC files (u2
  ENGINE 4, 9; here 6, [FORMATS.md](FORMATS.md) 2).
- **New.** Combat maps, CNFLCT files of 0B0h bytes (an 11 x 11 map and start positions), and the
  intro's DEMO, MOVES, ANIMATE and NAME data (here 2, 4).
- **Kept.** A map byte is a tile number times 4 (u2 ENGINE 5; here 5).

### World representation

- **Kept.** 64 x 64 bytes row by row, with a flag that makes the outdoor map wrap and gives towns
  an edge of grass: U2's `OffMapTile`, U3's `MapWraps` (u2 ENGINE 5; here 5, `VIEW.ASM`
  `BuildView`).
- **Kept.** Creatures are written into the map and keep the byte under them, so the view needs no
  overlay (u2 ENGINE 4; here 4, `WORLD.ASM` `MoveMonsters`).
- **Changed.** A creature slot has five fields (tile, under, x, y, talk) instead of eight (x, y,
  hit points, tile, under, mood, two step bytes); hit points exist only in the combat arrays
  (u2 ENGINE 4; here 4).
- **Changed.** U2 builds the file name from the era and the tile, so every place of one kind in an
  era opens the same map; U3 looks the position up among 19 entrances in `MapPosTbl` (u2 ENGINE 5,
  `CMDAL.ASM` `CmdEnter`; here 5, `LOOP.ASM` `CmdEnter`).
- **Changed.** Dungeon cells: 8 levels instead of 16, and the low nibble holds an event instead of
  the low 3 bits a monster kind (u2 ENGINE 5; here 5).
- **Removed.** Space as three coordinates and a planet table (u2 ENGINE 5, `SPACE.ASM`
  `FindOrbit`). **New**: moons, moon gate, Dawn and whirlpool as state inside the outdoor map file
  (here 5, `WORLD.ASM` `AdvanceMoons`).

### Rendering and video modes

- **Kept.** CGA mode 4, palette 1, written straight into video memory (u2 ENGINE 6; here 6).
- **Changed.** U2 switches to text mode 1 for the title, menu, character creation and Ztats (u2
  ENGINE 6, `SCREEN.ASM` `SetTextMode`); U3 stays in mode 4, set once by ULTIMA (here 6,
  `INTRO.ASM` `SetGraphicsMode`).
- **Changed.** U2 prints through BIOS `int 10h` AH=9 with strings inline after the call (u2 ENGINE
  6, `TEXTIO.ASM` `PrintChar`, `PrintInline`); U3 draws its own 8 x 8 font and passes strings by
  pointer (here 6, `LIB.INC` `PutChar`, `VIEW.ASM` `PrintMsg`).
- **Changed.** U2's map window is 20 x 10 tiles with two caches so that only changed tiles are
  redrawn (u2 ENGINE 6, `MAPVIEW.ASM` `UpdateMapView`); U3's is 11 x 11, redrawn in full on every
  keyboard poll, with cells out of sight blanked (here 3, 6, `LIB.INC` `DrawView`, `VIEW.ASM`
  `BuildView`).
- **Changed.** Scan lines: a segment per line in U2 (`CgaLineSegTbl`), an offset per line in U3
  (`ScreenRowTbl`) (u2 ENGINE 6; here 6).
- **Changed.** The 3D view: U2 draws wireframe lines (Bresenham) up to depth 7 and the nearest
  monster (u2 ENGINE 6, `VIEW3D.ASM` `DrawViewLine`, `DrawViewMonster`); U3's overlay draws striped
  walls and boxes up to 3 cells, with no monsters (here 6, `DUNGEON.ASM` `DrawDungeonView`).
- **Kept.** Animation rewrites tile bitmaps in place: U2 water and force field, U3 also lava, moon
  gates, flags and two-frame figures (u2 ENGINE 4, `SCREEN.ASM` `RotateTileUp`; here 6, `LIB.INC`
  `ScrollTile`, `SwapFrames`).

### Input and timing

- **Kept.** BIOS `int 16h` only (u2 ENGINE 7; here 7).
- **Changed.** U2's `ReadKey` turns the arrows into codes 0Eh, 19h, 05h, 17h, handles Ctrl-S and the
  speed keys itself and empties the buffer after every key (u2 ENGINE 7, `TEXTIO.ASM` `ReadKey`);
  U3 compares whole key words, scan code included, and keeps type-ahead except where `FlushKeys`
  empties it (error exits, the start of a fight) (here 7, `LIB.INC` `ReadKey`, `PARTY.ASM`
  `FlushKeys`).
- **Changed.** The idle pass: 40h x 256 keyboard polls in U2, 5 seconds of DOS time in U3 (u2 ENGINE
  3, `MAIN.ASM` `MainLoop`; here 3, `EXDATA.ASM` `ReadCommand`).
- **Removed.** The saved speed setting and its delay table (u2 ENGINE 3, `START.ASM`
  `CalcDelayTbl`). U3 has only fixed busy loops (here 3) **(inferred:** no speed variable in this repository's
  source**)**. **Kept**: animation, sound and delays depend on the CPU in both.

### Sound

- **Changed.** U2 programs PIT channel 2 for square-wave tones (u2 ENGINE 8, `SOUND.ASM`
  `StartTone`); U3 toggles bit 1 of port 61h in timed loops and never touches the timer, through a
  table of 12 effects (here 8, `LIB.INC` `Sound`).
- **Changed.** Sound is toggled by the Volume command (`SoundOn`) instead of Ctrl-S inside the key
  routine (u2 ENGINE 8; here 8, `LOOP.ASM` `CmdVolume`).

### Save format

- **Changed.** U2's own data files are the save: `SaveGame` writes the Earth map, its monster file
  and PLAYER (u2 ENGINE 9, `LOAD.ASM` `SaveGame`); U3 writes SOSARIA.ULT (map, creatures, moons)
  and PARTY.ULT, and BOOTUP writes ROSTER.ULT (here 9, `WORLD.ASM` `SaveSosaria`). **Kept**: town
  and dungeon files are never written, and a save is a raw memory dump.
- **New.** A save on every death, always with `Location = 0` (here 9, `PARTY.ASM` `SaveGame`); U2's
  `PlayerDies` writes nothing (u2 MECHANICS 11.4, `MAIN.ASM` `PlayerDies`).

### Conversation

- **Kept.** No script language: one fixed line per person, chosen by a byte of its slot (u2 ENGINE
  10; here 10).
- **Changed.** U2 reads string n from a separate TLK file by counting zeros (u2 ENGINE 10,
  `SHOPS.ASM` `PrintTalkString`); U3 takes speech n from a word table at the start of `MapText`,
  part of the map file (here 10, `EQUIP.ASM` `CmdTransact`).
- **Changed.** Shops: U2 chooses by the quarter of the map and the town type (u2 ENGINE 10,
  `SHOPS.ASM` `ShopDispatch`); U3 by the party's y AND 7 through `ShopCmds`, west-facing counters
  being the horse seller (here 10).

### Creature AI

- **Kept.** Greedy movement with no pathfinding: a diagonal step, else vertical, else horizontal
  (u2 ENGINE 11, `INPUT.ASM` `MonsterStepToward`; here 11, `WORLD.ASM` `MoveMonsters`).
- **Changed.** U2's map monsters attack and cast from the map loop, and dungeon monsters walk and
  strike in the maze (u2 ENGINE 11); U3's map creatures only move, fire (dragons, pirates) or start
  a fight, a second AI runs the foes on the combat map, and the dungeon has none (here 11,
  `COMBAT.ASM` `FoesTurn`).
- **Changed.** U2 picks a spawn's kind from a rotation counter saved in PLAYER (u2 ENGINE 11,
  `MAIN.ASM` `SpawnMonster`); U3 draws it at random (here 11, `WORLD.ASM` `SpawnMonster`).

### Random number generator

- **Changed.** U2: a 6-byte lagged add-with-carry generator seeded from the low byte of the BIOS
  tick (at most 256 different games), returning a byte that callers mask (u2 ENGINE 14,
  `TEXTIO.ASM` `Random`). U3: a 128-bit additive generator seeded from the DOS date and time,
  returning its top byte modulo n (here 14, `LIB.INC` `Random`).
- **Changed.** U2 draws no random number while it waits for a key on a map (u2 ENGINE 14); U3's
  wind and whirlpool draw them during the wait, so the sequence also depends on how long the
  player waits (here 3, 14, `LIB.INC` `WindUpdate`, `PARTY.ASM` `MoveWhirlpool`) **(inferred)**.
- **Removed.** U2's second generator for the star field, `StarRnd` (u2 ENGINE 14, `SPACE.ASM`
  `StarRnd`).

### Copy protection

- **Changed.** U2 runs none; what remains is the envelope tail, never executed, and disk prompts
  jumped over by the 1989 patch (u2 ENGINE 15). U3 keeps a track-9 disk check in its library whose
  first bytes were overwritten with `mov al, n / ret`, and BOOTUP's scenario-disk prompt starts
  with a `ret` (here 15, `LIB.INC` `DiskCheckStub`, `CREATE.ASM` `AskScenarioDisk`). In both, who
  made the patch is open.

### How much carried over

- **No code.** "Nothing is shared with ULTIMAII.EXE (checked by byte runs)", and U2's symbol names
  did not transfer (PLAN 2.2; here 16). The assembler fingerprints differ too: 113 `EB xx 90`
  jumps in U2 against 1, 2 and 6 in the three U3 programs (PLAN 2.4).
- **Design habits** that both programs show: packed BCD for visible numbers (u2 ENGINE 12; here
  12), 64 x 64 maps of tile x 4 bytes with 32 creature slots written into the map (u2 ENGINE 4, 5;
  here 4, 5), shops chosen by position, towns reloaded on every visit, FCB files and CGA mode 4
  palette 1. Since no code is shared, these are carried-over design, not code **(inferred)**.

---

## 18. Open questions / unverified

Contradictions first (docs against code, or docs against each other), then open questions.

1. **The call to 0100 (HANDOFF "Findings about the program").** HANDOFF says "EXODUS 9648 calls
   0100 when the byte at 15CE is set ... What code would sit at 0100 then is open: a .ULT file
   with a code stub?". The code answers it: `DUNEVENT.ASM` `DrawDungeon` @9648 is
   `call near ptr MapBuf`, reached only when `LightOn` (15CE) is not 0 (@9636), and `MapBuf`
   holds DUNGEON.DAT in a dungeon (`LOOP.ASM` `CmdEnter` @1E44-1E4F loads it there, 800h bytes,
   just before `jmp EnterDungeon`). Its first instruction is `jmp DrawDungeonView` (0100 ->
   0447, `DUNGEON.ASM`). `DrawDungeon`'s callers are all dungeon code (`DungeonTurnEnd` @83A4,
   `DUNEVENT.ASM` @944C, @94A5, @95AD), and the only loads over 0100 are maps and DUNGEON.DAT
   (section 13), so a map is never executed (inferred). [FORMATS.md](FORMATS.md) 8, MAP.md and
   MECHANICS 8.7 already agree with the code. One soft spot: `ExitToSosaria` does not clear
   `LightOn` (`SHRINE.ASM` header comment), so `LightOn` can be nonzero on the surface; this is
   harmless only because no surface path calls `DrawDungeon` (inferred).
   **Verdict: HANDOFF outdated; the call reaches DUNGEON.DAT's `jmp DrawDungeonView`.**
2. **MAP.md "What is where", BOOTUP.** It lists `RunMainMenu` and `JourneyOnward` under ORGANIZE
   and says `JourneyOnward` does "save PARTY.ULT". Both are in `TITLE.ASM` (@13A0, @1437) and
   `JourneyOnward` writes no file; `FormParty` and `DisperseParty` do. MAP's module table also
   says CREATE ends "then load EXODUS.BIN", while CREATE's own header and the code put the
   chain load in TITLE. **Verdict: MAP.md wrong in these places.**
3. **FORMATS.md 9.** "the code ends with `call` into the main loop and does not come back":
   `StartUp` ends with `jmp ReadCommand` (`WORLD.ASM` @257F). The conclusion (it does not come
   back) holds; the instruction is a `jmp`. FORMATS 9 also names the combat arrays by old labels
   (`L2544`, `L254C`, `L2564`) and says the fix writes them as `StartUp+0A0h`; the second part
   matches the source, the first is history. HANDOFF "Data formats" still says "`L24C4+offset`".
4. **The whirlpool's pace.** FORMATS 3 says it moves "every 4th turn", and the `EXDATA.ASM`
   comment at `WhirlpoolX` says "every 4th turn" too. The code calls `MoveWhirlpool` on every
   pass of the key-wait loop (`EXDATA.ASM` @1B93) and its header says "every 4th call"; FINDINGS
   "Speed" agrees with the code (polling speed). **Verdict: "turn" is wrong; it is every 4th
   poll.**
5. **Stale source comment about FORMATS 3.** `EXDATA.ASM` at `WhirlpoolX` says "1320-1323 are the
   WHIRLPOOL, not the moon gate as FORMATS.md 3 says". FORMATS 3 now calls them the whirlpool.
6. **`Random`'s address in MECHANICS.** MECHANICS conventions say "@4601 in BOOTUP numbering";
   MECHANICS 12 says "EXODUS @4601 region". The tag is BOOTUP numbering; in EXODUS it is 5151.
7. **"No instruction is written as `db`"** (README, HANDOFF "Headline"). `DiskCheckStub`'s live
   first instructions (`mov al, 0 / ret`, `mov al, 0FFh / ret`) are written as `db` in
   `LIB.INC`, deliberately, because the copies differ. Other `db` blocks are dead code (the rest
   of the stub, `AskScenarioDisk` @1DC7-1E0B) or padding. **Verdict: true of the generated
   modules' live code apart from the stub's three bytes.**
8. **HANDOFF (dated 2026-11-12) is out of date in other places.** It names the module TRANSACT in
   its module list although its own phase-6 section says it was renamed (now `HAND.ASM`), and
   calls the first EXODUS module `EXODUS1.ASM` (now `EXDATA.ASM`); says
   library labels are `Kxxxx` (now named; the `LIB.INC` header and `tools/syms.py` docstring
   still describe `Kxxxx` too); quotes `call near ptr L0100` (now `call near ptr MapBuf`); does
   not mention the C reading in `c/` (309 of 309 routines, `ccheck.py` OK per
   [../c/README.md](../c/README.md)), MECHANICS.md, or the tools `ccheck.py`, `cdata.py`,
   `progress.py`. Its "Git: `master`, local only" disagrees with README's progress card
   "regenerated ... by a GitHub Action on every push". The repository gives no date for the C
   reading, so whether it came after 2026-11-12 cannot be checked from the files. Its play test
   ("Next steps" 1) is still not reported as done anywhere.
9. **Toolchain facts, README against HANDOFF.** They agree: MASM 4.00, MASM 3.00 the same bytes,
   LINK 3.05, image from 0100. Two small slips: README says "All three link the same library
   module" and HANDOFF "the same bytes for all three files", where there are four files (true in
   intent: DUNGEON.DAT has no library). `tools/build.py`'s docstring lists the outputs as
   ULTIMA.COM, BOOTUP.BIN, EXODUS.BIN without DUNGEON.DAT.
10. **Odds in code comments against MECHANICS.** `WORLD.ASM` `SpawnMonster` says "7 in 135" and
    `COMBAT.ASM` `FoesTurn` "one time in three"; FINDINGS says chest poison and gas traps come
    "about 1 in 256". MECHANICS (conventions, 12 and 17) computes 7/256, 1/4 and about 1 in 515
    from how `Random` reduces. MECHANICS states the disagreement itself; the source comments and
    FINDINGS were not updated.
11. **PLAN 2.1** says each program hooks int 23h/24h, "turns Ctrl-Break checking off, and seeds
    from the DOS date and time (ULTIMA)". Only ULTIMA turns checking off (@5D0C); BOOTUP and
    EXODUS do not; EXODUS also seeds.
12. **PLAN 2.3** says there is "one stray `push bp; mov bp,sp` per image". EXODUS alone has five
    `mov bp, sp` (`WORLD.ASM` @23A6, `VIEW.ASM` @285B, `HAND.ASM` @7B5D, `EQUIP.ASM` @7D27,
    `COMBAT.ASM` @902B). PLAN was written before the code was read.
13. **A library address written as a number (inferred hazard).** The four flash routines read
    the screen segment as `ds:[4F39h]` (`PARTY.ASM` @717C, @71C6, @71F0; `ENDING.ASM` @A496)
    instead of `ScreenSeg`, which `VIEW.ASM` uses. In a shifted build the library moves
    (`tools/shift.py` pads 19 bytes before it), but these operands keep 4F39h, so the flashes
    would load DS from the wrong word and write to an arbitrary segment. `tools/shift.py` cannot
    see this (its docstring). Not tested.
14. **DUNGEON.DAT's fixed addresses against a shifted EXODUS (inferred hazard).** The overlay uses
    `DMAP EQU 900h` and `ROWTAB EQU 132Ah`. `tools/shift.py` inserts EXODUS's padding right after
    the entry vector at 1328 (`prepare`), so `ScreenRowTbl` moves from 132A while DUNGEON.DAT still
    reads 132A: the 3D view would use wrong scan-line offsets. `DMAP` is inside the fixed map
    buffer and stays right. HANDOFF's list of "cross-program constants, which stay numbers and
    must not move" names only 1328h, not these two. Not tested; the play test HANDOFF asks for
    would show it.
15. **Source comments that disagree with their own code.** `SHRINE.ASM` `ExitToSosaria`'s header
    says it reloads SOSARIA.ULT and "draw[s] the moons"; the code calls `SaveParty` (@6482, its
    comment "draw the moons (?)"). The header also says "leave a dungeon", but `MainLoop` calls it
    to leave a town (@1C04).

Open questions (not answerable from the repository):

16. Who patched the copy protection, Origin or GOG (FINDINGS; PLAN 4).
17. Whether the relocated build runs: not played (HANDOFF "Next steps" 1). Items 13 and 14 are
    two concrete candidates for breakage.
18. The character record has not been checked against a real save (HANDOFF "Next steps" 2).
19. What `int 15h` AH=2Ch does on a given BIOS in `MoveWhirlpool` (@73F2), and so how the
    whirlpool's direction choice behaves in practice. The comment says DH is "probably
    unchanged".
20. Whether BOOTUP or EXODUS ever relied on a mode other than 4 (they never set one; section 6).
21. The exact distribution of `Random` over time (MECHANICS's conventions mark its uniformity as
    not tested).
22. Whether HANDOFF's earlier plan of a shared include for constants (PLAN phase 3 mentions
    `src/SHARED.INC`) was dropped on purpose; no such file exists and HANDOFF says constants stay
    numbers.
