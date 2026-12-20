# mac-toolbox-rs.github.io

The mac-toolbox-rs website: https://mac-toolbox-rs.github.io/

Rust for the classic Mac OS, 68k and PowerPC: the history of the platform, how the
crates of [mac-toolbox-rs](https://github.com/mac-toolbox-rs/mac-toolbox-rs) turn the
Toolbox's rules into types, and how to build applications with them.

## Building

```sh
python3 -m venv .venv && .venv/bin/pip install -r .docs/requirements.txt
.venv/bin/mkdocs serve      # http://127.0.0.1:8000
.venv/bin/mkdocs build --strict
```

`.github/workflows/docs.yml` builds the site for every pull request and push, and
publishes it on GitHub Pages from `main`.

## The Run buttons

The "Try it" page (`docs/playground.md`) runs example programs in Infinite Mac. Two
kinds of files here come from the mac-toolbox-rs repository and are refreshed by its
`playground/build-examples.py`, which builds each example as the compile server does:

- `examples/*.rs`: the examples' sources, as the page shows them;
- `docs/run/<example>-<cpu>.dsk`: an 800K HFS disk with the built program, for each
  example and processor.

On this site Run uses our build of Infinite Mac at `/emulator/` (the repository
[mac-toolbox-rs/emulator](https://github.com/mac-toolbox-rs/emulator), built by
mac-toolbox-rs's `playground/build-emulator.py`). Editing needs the compile server, on
your own computer; `playground/README.md` in mac-toolbox-rs has the setup.
