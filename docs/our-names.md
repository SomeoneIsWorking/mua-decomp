# Our names

No community symbol map with names of its own exists for this image. The names in `config/symbols/mua.txt` are ours, by
these rules:

- **The game's classes** carry the compiler's own class records, so each virtual function table has its real class name
  (`CMenuMgr`, `CProfileInfo`). A function or global of a class is named `<Class>_<What>` without the `C`, the form
  [xmen2-decomp](https://github.com/SomeoneIsWorking/xmen2-decomp) uses: `MenuMgr_Get` is the same function in both games.
  What follows the class is our word for what the code does.
- **The Alchemy engine** (`Gap::Core`, `Gap::Sg`) uses the names its own libraries export in X-Men Legends II:
  `igObject_release`, `igMatrix44f_multiply`.
- **Direct3D, XAPI, XAM and the C runtime** follow the XDK's public names. `D3D_` marks an internal function; those that
  Gears of War also has carry the name [gears1-decomp](https://github.com/SomeoneIsWorking/gears1-decomp) gives them.

The port names one guest function, the entry `0x824806D8` (`mainCRTStartup` here), as `entry` in `config/mua.toml`. There
is no conflict.

The community's guest map (`docs/prior-art.md`) names some functions for what its patches do with them. Where the class
records say what they are, the map follows the records:

| address | in the map | there |
|---|---|---|
| `0x821F8688` | `Multiplayer_Get` | user manager |
| `0x8246EFD0` | `NetPlayManager_Get` | input manager |
| `0x823508A0` | `Input_Get` | pad manager |
| `0x82359770` | `Command_Get` | console |
| `0x82358780` | `Command_Execute` | script dispatch |
| `0x8236BBB0` | `XenonNotifications_Get` | sign-in pump |
