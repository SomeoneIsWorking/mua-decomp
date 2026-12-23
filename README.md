# Marvel: Ultimate Alliance decomp

Reverse engineering of **Marvel: Ultimate Alliance**, Gold Edition, for the Xbox 360: the disc's `default.xex`. It holds
the pinned image, a symbol map and structure layouts from our own work, and notes on how the game does things. The image
splits into assembly and object files that equal it byte for byte; no source is matched yet.

The PC port [mua](https://github.com/SomeoneIsWorking/mua) uses this repository as a submodule.

## Bring your own copy of the game

No game file, and nothing made from one, is in this repository. Take `default.xex` from your own disc.

## Progress

<!-- progress -->
| image | functions | C | C (bytes) | named | noted |
|---|---:|---:|---:|---:|---:|
| mua | 30868 | 0.0 % | 0.0 % | 0.3 % | 0.3 % |
| **all** | **30868** | **0.0 %** | **0.0 %** | **0.3 %** | **0.3 %** |

As of 2026-12-23.
<!-- /progress -->

## Splitting

1. Get [jeff](https://github.com/rjkiv/jeff/releases/tag/v0.5.2) 0.5.2, the Xbox 360 fork of decomp-toolkit.
2. Get [re-harness](https://github.com/SomeoneIsWorking/re-harness), which holds the tool that runs it.
3. From this repository's root:

```
python3 <re-harness>/tools/xex_split.py . <default.xex> --jeff <jeff>
```

It refuses any other `default.xex`, gives jeff the names from the symbol map, writes the assembly to `asm/mua/` and the
object files to `build/xex/out/obj/` (both ignored by git), and then compares every code word and every object byte with
the image. Only relocated fields and the import table, which a loader fills in, may differ.

jeff also names what the image itself tells: 1,122 virtual function tables from the compiler's class records, the
strings, the imports and the C runtime.

## Layout

| path | what |
|---|---|
| `config/images.toml` | the image: size, SHA-256, sections |
| `config/symbols/mua.txt` | the symbol map (`Name = 0xADDR; // type:func`) |
| `config/layouts/mua.txt` | structures and their field offsets |
| `docs/notes/` | the image, the game's classes, the Alchemy engine, Direct3D |
| `docs/re-frontier.md` | what is read and what comes next |
| `docs/prior-art.md` | other work on this image |
| `docs/our-names.md` | how names are chosen, and where the port uses others |

## Licence

MIT (`LICENSE`), for this repository's own files only. Marvel: Ultimate Alliance is © Activision and Marvel; nothing of it
is distributed here.

Built with AI assistance (Claude and other LLMs).
