# Direct3D in this image

Direct3D is linked in (XDK 2.0.4929). It is a close relative of the one in Gears of War
([its notes](https://github.com/SomeoneIsWorking/gears1-decomp/blob/main/docs/notes/d3d.md), XDK 2.0.3529); the device's
fields sit at other offsets. Offsets are in `config/layouts/mua.txt`.

- A state setter writes a shadow register in the device and sets a bit in `DirtyMask`; the next draw sends the dirty ones:
  registers by `D3D_WriteRegisters` `0x8249FC30`, textures and streams by `D3D_WriteFetchConstants` `0x8249FE70`, shader
  constants by `D3D_WriteAluConstants` `0x8249FFD0`, all through the command buffer between `CommandCursor` and
  `CommandEnd`. `D3D_WritePackets` `0x8249F5F8` writes what does not fit at once, piece by piece.
- `D3D_RollCommandStorage` `0x8248B578` moves on to fresh command storage and returns the new cursor.
- Setting a vertex or pixel shader, a texture, a stream or the vertex declaration (`D3DDevice_SetVertexShader`
  `0x8248F160`, `…SetPixelShader` `0x8248EE60`, `…SetTexture` `0x8248A0A0`, `…SetStreamSource` `0x82487220`,
  `…SetVertexDeclaration` `0x8248F378`) also marks the resource that is let go with the device's current fence, so that it
  is not freed while the GPU still reads it. The declaration alone is only stored.
- `D3DResource_Release` `0x82494898` counts down, passes the release on to the parent for a surface of a texture, and calls
  `D3DResource_Destroy` `0x824942F8` at 0.

## Waiting for the GPU

`D3D_BeginGpuWait` `0x824844C0` fills a `GpuWaitState` with the GPU's progress and the tick; `D3D_GpuWaitPoll`
`0x82484670` pauses briefly and returns 1 as long as waiting makes sense. It starts its count again whenever the GPU has
moved. After 5,000 ms without progress it calls `D3D_ReportGpuHang` `0x8248C338`, which prints "The GPU is hung!", sets
bits 0 and 1 of `WaitFlags` and writes the fence as if it had been reached. It is called from three waits: at
`0x8248AFB8` for a fence, and at `0x8248A2E8` and `0x8248A38C` for room in the command ring.

## Presenting

`D3DDevice_Swap` `0x82498340` counts `SwapCount` and queues the front buffer. `D3D_SwapCallback` `0x82497D00` runs when the
GPU gets there; its argument holds the swap interval in bits 8 to 11 and, in the low byte, how far into the refresh a late
picture may still be shown, in percent. `0x82455C1C` is where the game chooses 1280x720, and `0x82497F94` where the
interval's default of 1 is loaded.
