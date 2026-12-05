# CBM-II 8088 coprocessor card for MAME

The Commodore CBM-II business machines could take an 8088 card that runs MS-DOS
beside the 6509. MAME had the card but it did not work. With this patch a
`bx256hp` boots MS-DOS 1.25 to the `A>` prompt, `DIR` lists the disk and the
full screen editor's function key bar appears on row 24.

The same patch also makes the Pleban replica card work.

## What was wrong

Most of it is in the 6525 TPI, the chip that carries the handshake between the
two processors, and in how the driver wires the card to the bus. The details are
in the patch; the part worth knowing is below, because it is not a driver bug at
all.

## The bad dump, and why nothing booted at first

The MAME software list carries `msdos disk.d80`, CRC `0cb75b48`, and **it is a
bad dump**. Sector T3 S0, at offset 0x3A00, holds an exact duplicate of T2 S7, a
BIOS console sector, where the 8088 kernel's bytes 0x100 to 0x1FF should be.

What that does: `int21` function 0F, opening the FCB for `A:COMMAND COM`, calls
into the duplicated bytes, derails with garbage registers, builds a fake drive
parameter block, and asks the INT 13 shim for track 992. Truncated to eight bits
that becomes a CBM error 66, repeated 155 times, and then a jump into unbacked
memory above 256 KB, which on a `bx256hp` reads as zeros. The machine looks like
it hangs for no reason.

The fix is one 256 byte sector taken from the good copy at
`zimmers.net/pub/cbm/b/os/MS-DOS-v125.d80.gz`. Everything else in the two dumps
differs only in file data. Reported as
[mame#15708](https://github.com/mamedev/mame/issues/15708). No disk image is
included here.

## Layout

    patches/cbm2-8088.patch   the card and the TPI fixes, against MAME 0.288

Against 0.289, 27 of its 28 hunks still apply; the one in `cbm2.cpp` around line
3372 has moved and needs placing by hand.

## Building

    cd <mame>
    patch -p1 < <this>/patches/cbm2-8088.patch
    make SUBTARGET=cbm2 SOURCES=src/mame/commodore/cbm2.cpp

## Running

    mame bx256hp -flop1 msdos-fixed.d80

then `dload"bootms"` and `RUN`, and answer the date and time prompts with
Return twice to reach `A>`.

## License

BSD-3-Clause, the same as the MAME source it is built against. See LICENSE.

## AI assistance

Written with the help of Claude (Anthropic).
