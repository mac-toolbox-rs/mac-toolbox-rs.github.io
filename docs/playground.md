# Try it

Press **Run** to start an example on an emulated Macintosh, in this page: the program was built with this project's toolchain when the site was, and a Mac starts with it on a disk.

The emulator is [Infinite Mac](https://infinitemac.org/) by Mihai Parparita, in a build of our own at [`emulator/`](../emulator/) on this site. Booting takes a few seconds, and the first boot downloads about 30 MB (68k) or 40 MB (PowerPC) of the system disk. Click in the Mac's screen to use the program.

!!! note "Editing needs your own computer"
    On this site the examples run as they were built. Served on your own computer with the compile server running (`playground/README.md` in the mac-toolbox-rs repository has how), an **Edit** button appears: change the program, and Run compiles your version and starts it.

The 68k programs run on a Quadra 650, the PowerPC ones on a Power Macintosh 9500, both with System 7.5.3. Either kind runs on the Power Mac, a 68k program in the system's 68k emulator, so choose PowerPC to see the native one.

## Counter

The smallest application of `mac-toolbox-gui` ([The GUI library](building/gui.md)): a window, buttons, a check box and a menu bar. With **Edit**: add a button that counts down, or misspell a field name and read the compiler's message.

<div class="mtb-playground" data-example="counter" data-title="Counter" data-cpu="m68k" markdown>

```rust
--8<-- "examples/counter.rs"
```

</div>

## Silly Balls

Apple's Color QuickDraw demonstration, written on `mac-toolbox-core` without the application framework: colored balls at random places until the mouse button is pressed. With **Edit**: change the size of the balls or their colors.

<div class="mtb-playground" data-example="silly_balls" data-title="Silly Balls" data-cpu="ppc" markdown>

```rust
--8<-- "examples/silly_balls.rs"
```

</div>

## What happens when you press Run

1. Without editing: the page starts the emulator with the example's disk, `run/<example>-<cpu>.dsk` on this site, built when the site was (mac-toolbox-rs's `playground/build-examples.py`).
2. After editing: the page sends your source to the compile server, which writes it to a template crate that depends on the framework and builds it as `just build-gui-example` does. The framework's crates stay compiled between builds, so a build compiles only your program: about a second. The server puts the application on an 800K HFS disk named "Run" and answers with the disk's address, or with rustc's messages when the build failed.
3. The emulator boots System 7.5.3 with the "Run" disk in the floppy drive. In the system disk's Startup Items is the Run Launcher, an 828-byte 68k program written in C and built with clang-retro, which waits for the disk "Run" and starts the first application on it.
