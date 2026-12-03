# Burrito Grinch (Ultimatum) player model

The dancing Grinch from PilotRedSun's *The Grinch's Ultimatum* (1:30): leather jacket,
white tee, yellow-green neck ruff, belt and jeans, as a Garry's Mod player model with
matching first-person hands. In game: `act dance`.

![dance](workshop/icon.gif)

Original video: [Grinch's Ultimatum by PilotRedSun](https://www.youtube.com/watch?v=BuKft9LpL_0&t=90s) (1:30).

![compare](docs/compare.png)

- Player model: `models/player/burrito/grinch_ultimatum.mdl`, "Burrito Grinch (Ultimatum)"
  in the player model picker (`lua/autorun/burrito_grinch.lua`).
- Rig: the stock ValveBiped skeleton (bone for bone the citizen's), so every GMod
  animation, taunt and ragdoll works; ragdoll limits are the citizen's.
- Hands: `models/weapons/burrito/c_arms_grinch.mdl`.
- Look: flat colours with cartoon outlines (inverted hull), like the video.

## Install

Subscribe on the Steam Workshop:
[Burrito Grinch (Ultimatum) Playermodel](https://steamcommunity.com/sharedfiles/filedetails/?id=3815641976)
(item 3815641976). Or copy this repository's `lua/`, `materials/` and `models/` into
`garrysmod/addons/burrito_grinch/`. Then pick "Burrito Grinch (Ultimatum)" in the player
model picker (or set it on your server) and type `act dance` in console.

The compiled model ships in `models/`, so nothing needs building to use it.

## Rebuild

`tools/build.sh`: Blender builds the mesh around `source/data/skeleton.json`, writes
SMD/QC, and GMod's own studiomdl (Windows, under wine) compiles it; `tools/build_hands.sh`
(run by it) does the same for the first-person hands. It needs:

- **Blender 4.2.3** (Linux x64): `BLENDER`, default `~/sdk/blender/blender-4.2.3-linux-x64/blender`
- **wine** and **GMod's Windows build** (Steam depot 4002, which has `bin/studiomdl.exe`):
  `STUDIOMDL_BIN`, default `~/sdk/gmod-win/bin`, and `STUDIOMDL_GAME`, a garrysmod folder
  with `gameinfo.txt`, default `~/sdk/gmod-win/garrysmod`
- **python3**

`python3 -m unittest discover tests` checks the files, the skeleton, the materials and
that every picker entry has its picture.

### source/data: taken from GMod's male_07

These files are not original work: they are read out of Garry's Mod's stock models so
the Grinch fits GMod's animations bone for bone. They are kept in the repository because
no tool here extracts them from a GMod install.

- `skeleton.json`: the bind-pose skeleton of GMod's male_07 player model (ValveBiped),
  read with `source/scripts/mdlbones.py`.
- `carms_skeleton.json`: the skeleton of GMod's stock first-person hands (c_arms), the
  same way.
- `ref_male07.phy`: male_07's ragdoll collision, reused for the Grinch's ragdoll.
- `meta.json`: male_07's eye position, hull, hitboxes and attachments
  (`source/scripts/mdlmeta.py`).

## Rights

- **The Grinch** is a character of Dr. Seuss Enterprises, L.P.
- **The design** (the leather jacket, tee and jeans of *The Grinch's Ultimatum*) is
  PilotRedSun's.
- This is a **non-commercial fan work**. Neither the character nor the design is
  licensed by this repository, and the MIT licence does not cover them.
- **male_07** and the data derived from it (`source/data/`) are Valve's.
- The MIT licence ([LICENSE](LICENSE)) covers the original code, tools and build
  scripts here (`lua/`, `source/scripts/`, `tools/`, `tests/`).
