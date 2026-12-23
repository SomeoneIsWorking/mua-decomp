# RE frontier

The ordered chain of what is read from the binary and what must come next, tracked with re-harness's
`tools/re_frontier.py` from this root. What the port can do is in its own `docs/project-state.md`.

## image

### identity — Exact image and its layout
- status: re-verified
- deps:
- evidence: every byte of the split equals the pinned default.xex; .pdata prologues; docs/notes/image.md
- where: config/images.toml; docs/notes/image.md
- gap:
- notes: The plain edition and Title Update 2 are other images; nothing here applies to them.

### split — Function boundaries and relocations
- status: re-partial
- deps: identity
- evidence: jeff 0.5.2 finds 30,868 functions; 23,967 of them are given by .pdata
- where: config/symbols/mua.txt; asm/ (made locally)
- gap: One object file per section. The boundaries between the game's source files are not known, so nothing can be compiled and matched yet.
- notes: The compiler is the XDK's (2.0.4929).

## engine

### alchemy-objects — References, types, lists and the string pool
- status: re-partial
- deps: split
- evidence: read whole at the addresses in docs/notes/alchemy.md
- where: docs/notes/alchemy.md; config/layouts/mua.txt
- gap: How classes register their fields (ARK) is not read here; which class owns the unnamed tables is not known.
- notes: X-Men Legends II's libraries export names for the same code.

### alchemy-draw — The engine's visual context over Direct3D
- status: todo
- deps: alchemy-objects, d3d
- evidence:
- where:
- gap: The Xbox 360 visual context class and its table are not found.
- notes:

## system

### d3d — State, resources, waiting and the swap
- status: re-partial
- deps: split
- evidence: docs/notes/d3d.md
- where: docs/notes/d3d.md; config/layouts/mua.txt
- gap: The draw calls, the resolve, device creation and tiling are not named.
- notes:

### content — Saves and profile settings
- status: re-partial
- deps: split
- evidence: the wrappers' imports; docs/notes/game.md
- where: docs/notes/game.md
- gap: The callers and the save file's format are not read.
- notes:

## game

### singletons — The game's managers
- status: re-partial
- deps: split
- evidence: class records, constructors and the functions in docs/notes/game.md
- where: docs/notes/game.md
- gap: Ten managers of several dozen; nearly all table entries have no name.
- notes:

### main-loop — From main to a frame
- status: todo
- deps: singletons
- evidence: main 0x82123BB8 and Game_Update 0x821BAE40 are found
- where: docs/notes/game.md
- gap: What runs between them, in which order and on which thread, is not read.
- notes:
