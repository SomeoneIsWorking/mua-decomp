# Prior art

Other work on this exact image (title `415607DA`, media `5A20A6D4`, `config/images.toml`), with its licence, whether its
addresses fit, and what is taken from it.

| project | kind | licence | fits our image | what we take |
|---|---|---|---|---|
| [marvel-ultimate-alliance-bundle-recompiled](https://github.com/saulob/marvel-ultimate-alliance-bundle-recompiled) (fork: `Fleurat/…`) | static recompilation of the Gold Edition and its sequel to PC | none | yes: image size, code base and entry are ours, and each address in its `src/guest_map_mua1_gold.h` starts a function of the split | addresses as leads: each was read again here and named by what it does (`docs/our-names.md`); no code or text |
| [MarvelUltimateiOS](https://github.com/ibuhs/MarvelUltimateiOS) | static recompilation of the Gold Edition to iOS | none seen | not checked | nothing |
| [Xenia Canary game patches](https://github.com/xenia-canary/game-patches), `415607DA - Marvel Ultimate Alliance (Special Edition).patch.toml` | memory patches (frame rate, 1080p) | none | yes: `0x82455C1C`, `0x82455C20`, `0x82497F94` and `0x8212145C` hold what it says. Its comment cites media `26848425`, yet the bytes agree. The plain and `(TU2)` files are for other images | facts |
| [jeff](https://github.com/rjkiv/jeff) | decomp-toolkit fork for Xbox 360 | Apache-2.0 | splits it (README) | the tool |
| [xmen2-decomp](https://github.com/SomeoneIsWorking/xmen2-decomp), [alchemy](https://github.com/SomeoneIsWorking/alchemy) | X-Men Legends II (PC), same engine and much of the same game code | ours, MIT | another image: names and structure carry over, addresses do not | names |
| [sp00nznet/mua](https://github.com/sp00nznet/mua) | static recompilation of the PS3 version | MIT | no: another platform | nothing |
| [raven-formats](https://github.com/nikita488/raven-formats) | XMLB and ZSND data tools for the PC versions | MIT | no code addresses | names of file fields, once confirmed on the Gold disc |
| [OpenHeroSelect](https://github.com/TheRealPSV/OpenHeroSelect) | PC roster tool | AGPL-3.0 | no code addresses | nothing |
| [igb-blender](https://github.com/KaikoClanworth1/igb-blender) | IGB importer for Blender | none | no code addresses | facts, for `alchemy` |

Not found (searched 13 October and 23 December 2026: GitHub repositories and code, decomp.dev): a decompilation of any
version of the game, a public symbol map, a Ghidra or IDA database, or an Alchemy decompilation.

## Leads not read yet

From the recompilation, for the setters it lists in `src/d3d_state_setters_mua1_gold.h`: the render state setters lie from
`0x82484E28` to `0x824866F0` and the sampler state setters from `0x82486740` to `0x824870C0`, in the order of Direct3D's
own state tables.
