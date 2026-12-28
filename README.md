# Galaco's Hammer

**Galaco's custom Hammer IDE for Source engine games, for macOS, Windows and Linux.**

![Hammer with ze_bioshock_v6 open](docs/editor.png)

I've been mapping for years and Hammer is a pain in the ass. Not really Valve's 
fault but all the community tools that have come up over the years of varying
complexity become a pain to juggle.

This is even worse when you don't have a Windows machine (like me). Galaco's 
Hammer is my own personal Hammer implementation that I use daily. 
To summarize it simply; this build of Hammer is a near comprehensive IDE for 
Source Engine mapping. It covers extensive additions and QoL to Hammer, and
the compile tools. It's goddamn fast, runs anywhere, has no dependencies.

Was this vibecoded? You're goddamn right (although maybe 10% was my original code). I want to map not spend 1000s of 
hours building tooling. [I do infact know what I am doing though](https://github.com/Galaco/lambda).
For me, the art is the map and choosing to suffer with out-of-date tooling
that doesn't even support my platform does not make that more impressive. 
If I wasn't bound to a Mac this project probably wouldn't exist (well, maybe the VVIS and VRAD optimizations).

## Key features

- **Native on macOS, Windows and Linux** for Hammer and all the compile tools
- **Integrated texture, model and sound viewers.** Browse every material,
  model and sound in the game and project. Models play animations, and audio and
  soundscapes can be played in editor.
- **Integrated Material Editor.** Edit VMTs with syntax colours, completion
  of shaders, parameters, textures and proxies, problems shown as you type,
  and a preview of the texture (preview is an approximation not a simulation).
- **Particle viewer and editor.** Particle systems play in a live preview
  that moves like the game, collides with the world and can sit on a model.
- **Projects.** A project folder holds your map and all of its custom
  content. The editor mounts it, picks up files as they change, and tells
  you what is missing, what overrides the game and what is unused. To be clear on this,
  this is very tailored to *my* workflow over the years; it basically reformats a project
  directory into how I structure things.
- **Import assets in the editor.** Turn images into textures and materials,
  and SMD, DMX, OBJ, glTF or GLB files into models.
- **Compiling built in.** Run Map has compile profiles with every option of
  every tool. Problems in the compile log are explained and link to the
  object in the map. Packing takes only the files your map uses.
- **Entity logic as a graph.** The Logical view shows entities and their
  inputs and outputs as a node graph you can edit. I use for visualizing complex 
  interations in larger entity systems.
- **Better building tools.** Extrude, Carve and Split Brushes. Arches,
  cylinders, spheres, stairs, domes, pipes and tori with a live preview you
  can change while drawing. The UI behaves more like Affinity; you select the shape from the
  sidebar. Also supports hotkeys and previews for increasing/decreasing things like arch segments
- **Pickers for entity keys:** colours, angles, names, classes, positions,
  and Browse… for models, materials, sounds and particles.
- **Realtime lighting preview.** The 3D view lights the map on the GPU and
  keeps up as you work: drag a light and its light moves with it, change a
  light's settings and see them before Apply. This is an approximation only.
- **Sky Generator.** Make a sky from sliders (time of day, air, haze, clouds,
  moon, stars), save it as a skybox, and set the map's sky and its
  `light_environment` from it.
- **Script Editor for VScript** (Team Fortress 2, Left 4 Dead 2). Checks
  scripts as you type, completes from the game's API, and goes to
  definitions. Entity keys list scripts, script functions and scenes. 
- **Drop files on the window to import them:** maps, images, meshes, or
  another project's assets with everything they use.
- **Transform gizmo** in the 3D view: move, rotate and scale with handles;l similar to 3DSMax
- **Outliner and Visgroups** you can rearrange by dragging: group objects,
  tie solids to entities, nest visgroups.
- **Animated materials** Material proxies play in the 3D view.
- **Redesigned interface** Better on my eyes (which unfortunately suck). Supports light and dark of course.
- **A lot of the ++ tools command line args** I got used to them so kept them.

## The compile tools

Galaco's Hammer ships its own compile tools. The times below
compile the same map with the same options on the same machine, with the
stock tools that come with the game and with the ones in Galaco's Hammer. 

Each cell is stock → Galaco's Hammer.

| Map | `vbsp` | `vvis` | `vrad` | `bspzip` |
|---|---|---|---|---|
| ze_bioshock_v6 | 63.3 s → **3.0 s** | 2.7 s → **0.2 s** | 47 min 47 s → **13.5 s** | 2.8 s → **0.04 s** |
| zs_lolas_gas_station_v4 | 32.8 s → **2.3 s** | 6 min 11 s → **3 min 0 s** | 17 min 53 s → **19.6 s** | 3.8 s → **0.04 s** |
| ze_illya_v1 | 15.7 s → **4.8 s** | 5.0 s → **3.6 s** | 35 min 16 s → **1 min 4 s** | 1.1 s → **0.04 s** |
| sdk_d1_trainstation_01 | 5.8 s → **0.76 s** | 1.6 s → **0.74 s** | 13 min 2 s → **10.4 s** | 1.4 s → **0.02 s** |
| sdk_d1_town_03 | 4.2 s → **0.39 s** | 21.8 s → **5.9 s** | 2 min 49 s → **2.6 s** | 0.9 s → **0.02 s** |
| sdk_d3_c17_13 | 4.5 s → **0.56 s** | 1 min 22 s → **11.0 s** | 18 min 26 s → **8.9 s** | 1.9 s → **0.03 s** |
| cs_militia | 9.2 s → **1.2 s** | 4 min 35 s → **32.4 s** | 13 min 46 s → **12.0 s** | 1.0 s → **0.02 s** |
| sdk_de_cbble | 3.9 s → **0.70 s** | 40.3 s → **29.8 s** | 5 min 6 s → **5.9 s** | 0.8 s → **0.03 s** |
| sdk_dm_lockdown | 4.2 s → **0.53 s** | 2.2 s → **2.2 s** | 2 min 18 s → **11.2 s** | 1.0 s → **0.03 s** |
| ttt_traps | 2.6 s → **0.12 s** | 2.0 s → **0.12 s** | 3.6 s → **0.32 s** | 1.9 s → **0.03 s** |
| ttt_traitorcheck | 3.3 s → **0.11 s** | 2.4 s → **0.07 s** | 4.0 s → **0.25 s** | 2.4 s → **0.02 s** |
| ttt_weaponcheck | 3.1 s → **0.09 s** | 2.3 s → **0.06 s** | 4.9 s → **0.22 s** | 2.7 s → **0.03 s** |

How these were measured:

- Apple M4 Pro (14 cores), 48 GB. The stock tools are Garry's Mod's 64-bit
  Windows tools, run under CrossOver (Wine and Rosetta 2); the new ones run
  natively. Emulation slows the stock tools, so on a Windows PC the gap is
  smaller. About 0.8 s of each stock time is Wine starting up.
- `vrad -both -final -StaticPropLighting -StaticPropPolys -textureshadows`,
  on the GPU. With `-cpu`, the new `vrad` takes 3 min 33 s on
  ze_bioshock_v6 and 1 min 48 s on zs_lolas_gas_station_v4.
- `bspzip -repack`. Wall-clock time of a single run of each tool.

What's new in each tool, beyond speed:

| Tool | New |
|---|---|
| `vbsp` | Brushes are clipped in double precision. Collision models come from a newer hull builder. More `func_detail` variants and options. |
| `vvis` | The same result whatever the number of threads. Visibility can be limited to the fog distance (radial vis). |
| `vrad` | Lights on the GPU (Metal, Vulkan or DirectX 12), with `-cpu` for the CPU. Per-texel static prop lighting and soft area lights. |
| `bsppack` | New. Works out which of your project's files a compiled map uses (materials, models, sounds, particles, soundscapes, scenes), packs only those and reports anything missing. |
| `bspzip` | The same commands as the original. |
| `studiomdl` | Reads SMD, DMX, OBJ and VTA. Collision models use the same hull builder as `vbsp`. |
| `mapc` | New. Runs a whole compile in one command, with a summary of what went wrong and how to fix it, incremental compiles, and a watch mode that recompiles on save. |

### How did you get these gains compared to other compilers?

I was researching this for a while before anything was vibecoded actually, but that sure helped with finishing the implementation:
* VVIS: A ton of time is spend on threads building the tree waiting for other threads that hit the same leafs. this implementation skips the wait and speculatively executes on the guess result of another thread; if it's right then great, if it's wrong then it's discarded once the actual result is obtained.
* VRAD: Speculation here, but I believe that other GPU-based VRAD tools would only parallelize the light bounce pass on the GPU. By also utilizing the GPU for the first direct light pass we get additional significant savings. Also like 40% of the CPU time on stock VRAD was in 1 function that was suboptimal, so those 2 things alone are most of the gain


## Tested with

Maps compiled with this have been checked in:

- Garry's Mod
- Counter-Strike: Source
- Team Fortress 2
- Half-Life 2
- Left 4 Dead 2

Other Source games can be chosen in the editor, marked as not yet confirmed.
This project reads game content (materials, models, sounds) from your own game
install. None of that content ships with it.

This project is developed on macOS. The Windows and Linux builds pass the same
automated tests, including GPU lighting on software renderers (WARP on
Windows, lavapipe on Linux), but have seen less use on real machines.
Reports from those platforms are especially welcome.

## What's in a release

| | |
|---|---|
| `hammer` | The editor |
| `vbsp`, `vvis`, `vrad` | Compile a VMF into a playable BSP: geometry, visibility, lighting |
| `bspzip`, `bsppack` | Pack custom content into a BSP |
| `studiomdl` | Compile models |
| `mapc` | Run a whole compile in one command |
| `docs` | The documentation: Help › Galaco's Hammer Help (F1) in the editor opens it. On macOS it is inside the app. |
| `dxcompiler.dll` | Windows only: Microsoft's DirectX shader compiler, which `vrad` uses to light on the GPU. Keep it next to `vrad.exe`. |

The editor's Run Map dialog uses the compile tools next to it, so they work
out of the box.

`vrad` lights on the GPU: Metal on macOS, DirectX 12 (or Vulkan) on Windows,
Vulkan on Linux. Without a suitable GPU it says so and lights on the CPU
instead, more slowly.

## Download

Get the archive for your platform from
[Releases](../../releases). `SHA256SUMS.txt` there has their checksums.

- **macOS** (Apple silicon and Intel): `galacos-hammer-<version>-macos-universal.zip`.
  Unzip it and move `Hammer.app` to Applications. The compile tools are inside
  the app, in `Hammer.app/Contents/MacOS/`. If macOS says the app can't be
  checked for malicious software, right-click it, choose Open, then Open
  again (only needed the first time).
- **Windows** (64-bit): `galacos-hammer-<version>-windows-x86_64.zip`. Unzip it
  anywhere and run `hammer.exe`. If SmartScreen warns about an unrecognised
  app, choose More info, then Run anyway.
- **Linux** (x86_64): `galacos-hammer-<version>-linux-x86_64.tar.gz`. Unpack it and
  run `./hammer`. It needs a Vulkan driver and these libraries, which most
  desktops already have: libxkbcommon, libwayland-client or libX11/libxcb,
  ALSA (libasound) and fontconfig.

## First run

Galaco's Hammer looks for Source games in your Steam libraries (on macOS, also in
CrossOver bottles) and lists them in the game selector on the toolbar.
Choose one and it sets it up: its FGDs, its content and the compile
tools. Games it can't find can be added in Options > Game Configurations.

## Licences

`THIRD-PARTY-NOTICES.txt` in each archive lists the open-source libraries
Galaco's Hammer is built with and their licences.


## Disclaimer
This is an unofficial community project. It is not made, endorsed or
supported by Valve. Source and Hammer are trademarks of their owners.

No support for this project whatsoever. It can change at any time based on my whims. 
Opened issues will *probably* be ignored.
