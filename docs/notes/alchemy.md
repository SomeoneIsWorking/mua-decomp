# The Alchemy engine in this image

Alchemy 4.0 is linked in statically. X-Men Legends II (PC) has the same engine family as separate libraries; what is
known there of its object system is in [alchemy `docs/ark.md`](https://github.com/SomeoneIsWorking/alchemy/blob/main/docs/ark.md).

## Objects

- An `igObject` starts with its table and, at `+0x4`, a word whose low 22 bits count references. `igObject_addRef`
  `0x82540AE0` and `igObject_release` `0x82563BB8` change it atomically; when the low 22 bits reach 0, release goes on to
  `igObject_internalRelease` `0x82561018`, which destroys the object.
- `igObjectRef_assign` `0x8256B0D0` counts the new object, releases the old one and stores. `igObjectRef_adopt`
  `0x8256B170` takes over the caller's reference: it releases the old one and stores, without counting.
- `igObject_isOfType` `0x82541718` asks the object for its meta object (table `+0x50`) and follows
  `igMetaObject.Parent` until it meets the wanted one. In the PC library's list of `igMetaObject` fields the parent is not
  named yet; the offset here is this image's.

## Lists and strings

- `igDataList`: count, capacity, data. `igDataList_resize` `0x8256F050` grows the capacity from 4 by doubling up to 1,024
  and by 1,024 from there. `igObjectList_append` `0x82578180` counts the object first. In the PC version the data comes
  before the count; here it is the last of the three.
- Strings are kept once, in a pool (`igStringPool_Get` `0x823715F0`, pointer at `g_igStringPool` `0x82BFB744`). A string
  reference points at the text; the 8 bytes before it hold the pool and a reference count. `igStringRef_assign`
  `0x82389FE0` finds or adds the text (`igStringPool_intern` `0x82570A48`) and lets the old one go;
  `igStringRef_release` `0x82371918` returns the text to the pool (`igStringPool_free` `0x8256B3C8`) at 0.

## Matrices

`igMatrix44f_multiply` `0x825B9288`, `igMatrix44f_copy` `0x825B35C8`, and `igMatrix44f_isNearlyEqual` `0x825B3330`, which
compares element by element against one tolerance (`0x8200B67C`).
