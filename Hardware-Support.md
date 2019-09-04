In time, Orion should support multiple hardware platforms, based on both x86, and PowerPC, using a combination of existing code, inherited from the L4Ka::Pistachio project, new code, and code ported from other projects. 

Because the codebase is old, in places, and undergoing renovation, not every hardware target that we intend to support is either functional, or capable of compiling, right now.

## PowerPC
The codebase has vestigial support for 32-bit, and 64-bit PowerPC machines (at least for G5/PPC970, POWER3, and POWER4, PPC440/750/604, 44X Embedded, BlueGene/P, and AMCC Ebony), as provided, but at present, not all of these targets can build, and it's unknown as to if they'd even still be functional, if they do. Open Firmware support is also present.

Ideally, we would fix up as many of these, as possible, at least to make them compile, but we can't easily obtain every piece of hardware that was supported by upstream Pistachio.

The ambition of this project is to add at least support for new POWER8, and POWER9 machines (e.g. pSeries (we have access to QEMU's emulation, and [MiniCloud](https://minicloud.parqtec.unicamp.br/)), and Raptor Talos II), Cell (e.g. the Sony PlayStation 3 - the project already has a CECHL03 "fat NOR" model, running Rebug), and Broadway (Nintendo Wii - the project currently has one), and likely PowerPC Macintosh, and Amiga machines. 

The XBox 360's Xenon CPU could also be an interesting target, although it's necessary to do hardware modifications, in order to boot unsigned code on it, which makes it less desirable as a porting/build target.

If possible, we should be able to build Orion on any system running Linux (the project has been built on Debian/Ubuntu, and Fedora, at least), or FreeBSD.

## Intel x86

Orion has a basic level of support for 32-bit x86 machines (the [Enryo project](https://github.com/vmlemon/pistachio) (a predecessor, also based on Pistachio) could actually boot into a userland application), if the kernel is built with an old compiler, and an old version of GRUB is used, to boot it; and, the 64-bit version will at least build, although there are problems with MultiBoot, that prevents it from successfully booting into userland.

A handful of hardware peripherals (serial, and RTC) are known to be working, and Enryo had a rudimentary, polling-based keyboard driver, in its libio, which might be useful, for Orion. That project also had a working malloc implementation, based on liballoc. 

(For Orion, the plan is to to use nedmalloc, which exposes a similar API, and implementation hooks, but has a more efficient implementation - but, we could pull in Enryo's malloc implementation, as an interim measure).

There is also a little code related to EFI, in the repository, but it is unknown if this even works, since it never gets built, and the build system isn't connected to it, at present. 

