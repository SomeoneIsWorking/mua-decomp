# The game's own objects

Read in the disassembly. A singleton is reached through a `…_Get` function that builds it on first use, or returns a
static one; a class's calls mostly go through its virtual function table, whose offsets are given as `+0x..`.

| class | get | object | notes |
|---|---|---|---|
| `CMenuMgr` | `MenuMgr_Get` `0x82420268` | pointer at `g_MenuMgr` `0x82B75DB0` | 1,200 callers |
| `CNetPlayManager` | `NetPlayManager_Get` `0x8246EFD0` | `g_NetPlayManager` `0x82BDE448` | |
| `CStrings` | `Strings_Get` `0x8225DF10` | `g_Strings` `0x829CCD58` | `+0x08` returns the text of a string number |
| `CInput` | `Input_Get` `0x823508A0` | `g_Input` `0x82A0547C` | |
| `CMultiplayer` | `Multiplayer_Get` `0x821F8688` | `g_Multiplayer` `0x82982B38` | who plays on which pad |
| `CCommand` | `Command_Get` `0x82359770` | `g_Command` `0x82A09424` | |
| `CClock` | `Clock_Get` `0x82357AA0` | `g_Clock` `0x82A093E0` | |
| `CProfileInfo` | `ProfileInfo_Get` `0x8236ABB8` | `g_ProfileInfo` `0x828AF730`, static | |
| `CConfigSystem` | `ConfigSystem_Get` `0x82359E48` | `g_ConfigSystem` `0x82A0A828` | |
| `CXenonNotifications` | `XenonNotifications_Get` `0x8236BBB0` | `g_XenonNotifications` `0x828AFBEC`, static | |

## Start and frame

- `Client_RegisterOptions` `0x821212A8` (`CClient +0x00`) registers the programmer variables (`debugPriority`,
  `netPrintMask`, …) with the configuration system.
- `Client_UpdateIntro` `0x82121898` runs the start-up sequence off the clock: it opens the `ESRB_warning` screen and
  goes on as time passes.
- `Game_Update` `0x821BAE40` (`CGame +0x1BC`) takes the frame's length from the clock (`+0x34`), keeps it in seconds in
  `Game.FrameSeconds` and replaces a value that is not above its minimum.

## Text commands

`Command_Execute` `0x82358780` takes a line of commands separated by `;` or a line end, looks each name up in a table and
calls the handler found there. `Command_Queue` `0x82359080` copies up to 127 characters for later; it refuses an empty
line and does nothing while `Command.QueueState` is 2.

A name kept as a `handle_str` is a number: `HandleStr_GetText` `0x823A5948` turns it into text through the string pool
(`StringPool_Get` `0x8245C710`), and 0 is the empty string.

## Menus

- `MenuMgr_Open` `0x82424738` takes a screen's name. It treats `loading`, `movie`, `image_viewer`, `blank` and names
  holding `legal` or `ESRB_warning` apart from ordinary screens.
- `Menu_CreateItem` `0x823E5290` (`CMenu +0xA4`) makes an item from its description's `name` and `type`
  (`MENU_ITEM_TEXT` and the like).
- `MenuItem_Use` `0x823F1F78` (`CMenuItem +0x44`) queues the item's command line, if it has one. The main menu's is
  `mainmenuexit 3`.
- `MenuMovie_Update` `0x8240B8B8` (`CMenuMovie +0x88`) drives a film. `MenuMgr_IsMoviePlaying` `0x82418C50`
  (`+0x314`) reads the top bit of the byte at `+0x2610C`; `MenuMgr_StopMovie` `0x8241A600` (`+0x300`) ends the film.

## Pads and profiles

- `Input_IsPadConnected` `0x8234F090` (`CInput +0x58`) maps a player to a pad and asks that pad's device object.
- `Multiplayer_SetController` `0x821FA2C8` (`CMultiplayer +0x40`) makes a pad the one that plays; -1 calls
  `Multiplayer_RefreshControllers` `0x821F7D28` (`+0x44`) instead, which goes over all pads.
- `Strings_GetPlayerName` `0x821FB9F8` returns strings `0x4CE` to `0x4D1`, one per player.
- `ProfileInfo` holds four `Profile` records `0x98` apart. The sign-in state is 0 for nobody, 2 for online
  (`ProfileInfo_IsSignedIn`, `ProfileInfo_IsOnline`). `ProfileInfo_QueryAll` and `ProfileInfo_ResetAll` do one step for
  each of the four; `ProfileInfo_RefreshPad` `0x8236ABC8` does it for one pad.
- The signed-in player's name goes to `NetPlayManager_SetPlayerName` `0x8246C4C8` (31 characters), and flag `0x20` of
  `NetPlayManager.Flags` is set or cleared with the online state.

## Saves

The game reaches the system through the XDK's wrappers: `XContentCreate` `0x8247EDF0`, `XContentClose` `0x8247EE58`,
`XContentCreateEnumerator` `0x8247EE60`, `XShowDeviceSelectorUI` `0x8247F6C8`, `XUserReadProfileSettings` `0x824CB818` and
`XUserWriteProfileSettings` `0x824CB880`. The save's format is not read.

## Sound

`XAudioDriver_SubmitFrame` `0x824AF110` has a frame mixed (`+0x20` of the driver) and hands it to the kernel's
`XAudioSubmitRenderDriverFrame`.
