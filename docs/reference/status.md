# Status

mac-toolbox-rs is work in progress. This page says what is known not to work and what has not been tried.

## Where things are

Everything this site describes is on `main` of [mac-toolbox-rs](https://github.com/mac-toolbox-rs/mac-toolbox-rs): the facade crate, the GUI library, async, the `std` feature, the thread rules, the handle locks and pins, and the early-Mac support. The published [toolchain](https://github.com/mac-toolbox-rs/toolchain) (`nightly-2026-12-20` and later) builds it; its Rust standard library runs threads as Multiprocessing Services tasks on Mac OS 8.6 and 9 PowerPC, and as Thread Manager threads elsewhere.

## Known problems

- **The 68k clock:** on a Quadra 800 the `Microseconds` trap now and then reads 83 ms ahead and then back. The C library in the toolchain filters it, so `Instant` never goes backwards; a program linked against an older C library still sees it.
- **The std port's own tests:** 129 of 132 pass. One test program (`hello160`) does not link for 68k, and the thread stack overflow test (`ovfthread`) fails on Mac OS 9 PowerPC.
- **Async on Mac OS 9 PowerPC:** in 2 of 5 runs of `async_many`, eight reads of data already there took 223 to 651 ms (2 ms in the others), with no oversleep of `WaitNextEvent` counted. Cause not found; not seen on 68k.
- **Async costs:** spawning costs a `NewPtr` each; a `join_all` of 1,000 sleeps takes about 3.5 s on a Macintosh Plus (each pass still visits the group); `spawn_blocking` runs at most four threads at once and queues the rest.
- **Modal dialog loops** (`DialogManager::modal`, `run_dialog!`) do not redraw the console window.

## Not done yet

**The GUI library:**

- `Image` and `Picture` items have not been run on a Mac.
- A slider's arrows and page areas do nothing: the Dialog Manager tracks only the thumb.
- An application has one window (itself) and its modal dialogs.
- A window larger than the screen is not reported.
- No Apple events, so System 7's Finder cannot ask the program to quit.

**The framework:**

- No AppleTalk API (the bindings are there).
- No Navigation Services on 68k; no Apple events, no scripting.
- The framework's networking (`net`) and `std::net` never meet in one program: with `std`, `net` is hidden.

**The toolchain:**

- No cross-crate LTO on PowerPC.
- The 68k target name is provisional.
- No toolchain for macOS on Intel or for Windows.

## Not tried

- **Real hardware.** Everything reported on this site ran in Snow or QEMU.
- System 6 or 7 with MacTCP on 68k; Open Transport on 68k System 7.5 or 7.6.
- Virtual memory, AppleShare volumes, and completion routines deferred by VM.
- A program's menus chosen with the mouse in QEMU (the runner cannot click there; it runs the menu's code on a timer instead).
