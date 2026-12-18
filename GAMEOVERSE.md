# MakeUp Ultra Fast (Gameoverse fork)

Upstream: `github.com/javiergcim/MakeUpUltraFast` (LGPL-3.0), released on Modrinth as
`makeup-ultra-fast-shaders`. `origin` fetches upstream; its push URL is deliberately invalid.
Branch `gameoverse`, based on upstream `dba8392` ("Version 9.6b", rebased 2026-12-17 with no conflicts; upstream's
9.6a/9.6b touch 14 files: Voxy GLSL type fixes, Iris TAA uniform, block.properties typos, translations; the 9.6-based
branch is kept as `backup-9.6-gameoverse`. Zip name stays `MakeUp-UltraFast-9.6.zip` so selections carry over. Before
that `fed6d05` ("Version 9.6", rebased 2026-10-24; 9.6 reorganised the option
screens, so our `GO_MOD_*` settings were re-added to its Compatibility screen; the 9.5g-based branch is kept as
`backup-9.5g-gameoverse`). Before that `ad2d932` ("Version 9.5g", rebased 2026-10-04 from `f10f8e0` "Version 9.5f"; before that, 2026-09-27, from
`e0c2e06` "Version 9.5e", which was identical file for file to the 9.5e zip we shipped before
this fork; the pre-rebase branch is kept as `backup-9.5e-gameoverse`).

## Change

Spyglass Astronomy's stars are drawn by Cosmos, which `gameoverse-sky-sync` registers with
Iris as `SKY_TEXTURED`, so MakeUp draws them in `gbuffers_skytextured` alongside the sun and
moon. There they showed as bright squares: the 3x3 star sprite's faint edge texels, times
MakeUp's night `sky_luma_correction` boost, under Cosmos's additive blend (`SRC_ALPHA ONE`).

`common/skytextured_fragment.glsl`: for mod stars, take the sprite alpha to the 4th power
(squared still left a visible cross), skip the luma boost and scale by `GO_MOD_SKY_BRIGHTNESS`
(default 0.15). Mod pipelines never change `renderStage`, and Cosmos draws right after the
moon, so its stars arrive tagged `MOON` (found with a colour-coded build: red/green/blue per
branch). The vertex shader tells them apart by geometry instead: Cosmos stars sit on a
100-block sphere (corners under 100.5 from the origin), the sun and moon quads well beyond.

`common/skytextured_vertex.glsl`: Cosmos's twinkle (its own vertex shader is replaced by
the pack), on `frameTimeCounter`, and that radius test. `lib/config.glsl`: the
`GAMEOVERSE_MOD_SKY` switch and the brightness option, shown as "Spyglass Stars Brightness"
on the Compatibility screen. Same approach as `../eclipse-shader-gameoverse`.

Planets and constellation lines (Spyglass Astronomy's untextured `sga_objects` pipeline) go
through `gbuffers_skybasic`, which MakeUp repaints with its own sky colour, keeping only grey
(vanilla star) vertices, so coloured planets vanished. `common/skybasic_*.glsl`: the same
100-block-sphere radius test picks them out (the sky disc, void plane and sunset fan rim are
all much further out) and draws their own colour at `GO_MOD_SKY_OBJECT_BRIGHTNESS` (0.3,
"Planets and Lines Brightness"). Stars are also pulled 75% toward white (Cosmos's pale tints
read as blue once dimmed) at `GO_MOD_SKY_BRIGHTNESS` 0.1. Approved in game 2026-09-26.

Sky-disc fix (2026-10-05): the planet test was "any vertex within 100.5 blocks", which on 26.1 also caught
vanilla's sky disc and void disc. They were painted opaque: the disc's rim showed as a straight polygonal edge across
the volumetric clouds (no clouds below it), the void as a navy band below the horizon wherever no terrain covered it
(a thin strip at the far edge with Voxy on, everything past the render distance with Voxy off). Found with colour-coded
builds (sky geometry red/blue by side of the horizon, then green for the void) and stock 9.5g, which had neither.
`common/skybasic_vertex.glsl` now flags a vertex as on the 100-block sphere (`goOnSphere`, within 1 block); interpolated,
only triangles with every corner on it keep 1, and the fragment shader paints those only (`> 0.99`). Approved in game:
clear sky and clouds to the horizon by day with Voxy on, no navy at night. Pushed to `wasabi` the same day (the
10-04 9.5g rebase had never been pushed; the old 9.5f-based branch is kept there as `backup-9.5f-gameoverse`).

## Build

    ./build.sh   # MakeUp-UltraFast-9.6.zip, same layout and name as the release zip

Copy it to `fabric 26.1/automodpack/host-modpack/main/shaderpacks/`. Keeping the release file
name keeps players' selected pack and saved settings.

## Updating

`scripts/check_mod_updates.py` reports a new Modrinth release under "Upstream watch".
Then: `git fetch origin`, find the commit named after the release on `origin/master`, rebase
`gameoverse` onto it, rename the zip in `build.sh` if the version changed (and the settings
`.txt` in host-modpack with it, and the zip's filename key in the server's `scripts/generate_modlist.py`
`FILE_OVERRIDES`), rebuild, check the night sky in game.
