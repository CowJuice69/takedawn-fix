# AGENTS.md — Takedawn (takedawn-fix)

Guidance for AI coding agents working in this repository. `CONTRIBUTING.md` is the authority for contribution rules — read it in full first; this file is the quick map.

## What this repository is

Takedawn is an unofficial static recompilation of the original Xbox version of *Burnout 3: Takedown*: a native program for Windows, Linux, macOS, Steam Deck and Android. Players bring their own legally obtained disc; **no game data is included or distributed**.

- Repository: `https://github.com/CowJuice69/takedawn-fix` (default branch `main`). It tracks upstream Takedawn **v0.3.1 "Sing Along Forever"** (latest commit `Takedawn 0.3.1 "Sing Along Forever"`); use it for general fixes/improvements that fit upstream Takedawn. Do not mix in the private co-op mod work — that lives in the separate `CowJuice69/takedawn` (`coop` branch) and `CowJuice69/TakedawnCoop` notes repos.
- Takedawn is two repositories in one process: **this repo** holds what is true of this game alone (`src/game/`, `config/`, installer, shader pre-build scenes), while the **xboxrecomp toolkit** (`tools/recomp`, `tools/disasm`, runtime `src/`, D3D8/kernel/audio/etc.) is a separate dependency. A change here that needs a toolkit change must name it in the commit message.

## Hard rules (from CONTRIBUTING.md)

- **Never commit generated or extracted material:** nothing from `src/game/recomp/gen/`, `build/`, `Burnout 3 Takedown/` (or any game data/disc/extracted files), `bin/`, disassembly listings, memory dumps, captured command buffers, shader key lists/caches, saves or run logs. All of it contains the game.
- **Do not edit generated C by hand** — fix the recompiler or the data in `config/`.
- **Behaviour-changing patches are opt-in**: they live in `config/patches.json`, do nothing when their setting is off, and carry a note on how the site was found.
- **No private data in commits/scripts/docs/logs:** no home paths, user/host names, real IP addresses.
- **Clean-room licences:** contributions must be your own or MIT/BSD/zlib/Apache-2.0/public-domain compatible. Never port GPL code (GPL parts of xemu, Cxbx-Reloaded, RPCS3, MAME GPL drivers, GPL recomp projects) or code from unlicensed projects. Third-party components go in `THIRD_PARTY_NOTICES.md`.
- Screenshots/recordings belong in issues/PRs; the only tracked pictures are the README's in `docs/screenshots/`. No logos, box art or title-screen art.
- Commit subjects in the imperative with the reason in the body; documents in English stating what was verified, on which machine/build and when; say what you did not test. AI-assisted changes must be understood and actually tested; you answer for them.

## Layout

| Path | Role |
| --- | --- |
| `src/game/` | Game-specific C: entry/menu/online/game code, `main.c`, `online.c`, etc. |
| `config/` | Game addresses, seeds, patch sites (`patches.json`, `seed_functions.json`, `spin_waits.json`, `mem_order.json`), disc/PAL tables, `enhance.toml.default`. |
| `tools/` | Build/packaging helpers and scripted tests: `win/` (MinGW cross/native build), `headless/` (scene drivers), `online/`, `lobby/`, `install/` (+ tests), `region/`, `release/`, `perf/`, `mix/`, `android/`, `deck/`, `glyphs/`. |
| `docs/` | `building.md`, `running.md`, `testing.md`, `online.md`, `pal.md`, `release.md`, `architecture.md`, `android.md`, … — read the relevant one before changing behaviour. |
| `android/`, `assets/`, `cmake/`, `graphics/`, `tests/` | Android project, icons/glyphs, CMake toolchain/release helpers, shader/graphics assets, unit tests. |
| `regen.sh`, `CMakeLists.txt`, `.recomp.json` | Regeneration and build entry points. |

## Build and test

- Prerequisites and full steps: `docs/building.md` (you need your own supported disc), `docs/running.md` (scripted tools, pad scripts, frame dumps, reference scenes), `docs/testing.md` (scratch profile, unit tests, built-in AI driver, headless scenes, frame pacing, package checks), `docs/pal.md` (PAL twin), `docs/online.md`.
- Windows helper scripts (`fetch-deps.sh`, `build-mingw.sh`, headless scripts) run from **Git Bash**; the toolkit checkout is expected at `../xboxrecomp` or via `XBOXRECOMP_DIR`.
- Required checks before opening a PR:
  - `python3 -m unittest discover -s tools/install/tests` for the installer driver;
  - `python3 -m tools.region.check` when adding/changing a guest address, patch site or wrapped function (the PAL twin in `docs/pal.md`);
  - the toolkit's own tests for runtime changes and the unit tests described in `docs/testing.md`;
  - run the change in at least one race and one menu path and say which modes, system and graphics backend you checked (frame-time trace with `RECOMP_TRACE=pacing=all,frametime=<file>` if touching pacing/presentation/input).
- There is no CI workflow here (only issue templates); local verification is the contract. Never leave stray `burnout3.exe` processes or extra copies running; close the game before running scripted/headless tests.
- Do not add game binaries, saves, logs or `build/` artifacts to the repo; `.gitignore` already excludes build outputs and extracted data.
