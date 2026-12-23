# The image

`default.xex` (title `415607DA`, media `5A20A6D4`) holds a compressed PowerPC PE image, `0xD00000` bytes for load address
`0x82000000`, entry `0x824806D8` (`mainCRTStartup`, which leads to `main` `0x82123BB8`). The linker called it
`Marvel_Xenon_fnl.pe`; the XDK is 2.0.4929. Ten sections, 206 imports from `xam.xex` and `xboxkrnl.exe`: 196 functions
and ten variables.

**Every section sits at image base + its `VirtualAddress`**; the image inside the XEX is already laid out that way and is
copied flat. `.text` starts at `0x82120000`. Evidence: of 23,967 function starts in `.pdata`, 21,699 hold a usual prologue
read this way and 977 read by raw file offset.

## Class records

The game was built with run-time type information, so each class's virtual function table can be tied to its name: 1,122
tables, most of them the game's own (`CGame`, `CActor`, `CMenuMgr`, the `CMenu…` screens, `CAP…` powers, `CAI…` handlers)
and Raven's containers (`ratl`). Alchemy's classes mostly come without records; the twenty that have them are in the
namespaces `Gap::Core`, `Gap::Sg`, `Raven::SceneLib` and `Raven::XMenSharedODL`. The engine calls itself
`Intrinsic Alchemy v4.0 -0105`.
