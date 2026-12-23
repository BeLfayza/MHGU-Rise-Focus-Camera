# Rise Focus Camera

A **Forge 2.0.0** plugin (`.nro`) for **Monster Hunter Generations Ultimate 1.4.0** — on MHGURecomp,
gu-native, Ryujinx, Eden and Switch hardware — that turns the classic MHGU Target Cam into a
**Monster Hunter Rise-style Focus Camera** with a **body-part lock**.

## Features

- **Toggle lock-on with the right stick click** — PS: **R3**, Xbox: **RS**. Tap once to lock the
  hunt camera onto the monster the game's **Target Cam** has selected, tap again to release.
  The lock only works on a selected target: with no monster selected (no Target Cam pick) the lock
  cannot be turned on, and when the game drops its selection the lock turns itself off.
- **Rise-style Focus Camera** — while locked, the camera softly follows the target's current part
  (yaw and pitch) every frame. Turning the camera yourself (right stick / mouse / d-pad / L) pauses
  the follow for a moment, then it smoothly resumes — it never fights your camera.
- **Body-part focus** — while locked, flick the **right stick left/right** to switch the focus
  between **Head → Body → Tail**: the **head centre**, the **body centre** and the **tail tip**
  (absolute points on the monster, from the monster models; monsters without a tail skip Tail).
- **Red crosshair** — a red lock marker (the same look as the game's own red target reticle that
  shows while L is held) is drawn over the locked part every frame while the lock is on.
- **Switch monster while locked** — press your **Target Cam button** (R2 / ZR in the default
  layout; whatever your Control Type uses for the Target Cam) while locked: the game's Target Cam
  moves to the next monster and the lock follows it, with no unlock / re-lock.
- **Target choice** — the lock uses only the monster the game's own **Target Cam** has selected
  (alive and in your area). There is no "nearest monster" fallback: select a monster with the game's
  Target Cam first, then R3 locks it.
- **Safe by default** — pauses during special/cinematic cameras, aiming (gun quick aim, scope, bow
  aim), while the Forge menu is open, and when the target is right under the hunter (no 180° whip).
- **Settings in the game's own menu (Purple-lib)** — **Options → Mod Options → Rise Focus Camera**,
  with its own help screen. Without Purple-lib the same settings are in Forge's menu (**Insert**).
  Settings are saved to `risefocus.ini` next to your save.

## Controls

| Action | Input |
| --- | --- |
| Lock on / release (needs a Target Cam selection) | Right stick click (**R3 / RS**) |
| Switch focus part (Head centre / Body centre / Tail tip) | Flick the **right stick left / right** while locked (or d-pad left/right if you turn the stick switch off) |
| Switch to the next monster while locked | Press your **Target Cam button** (R2 / ZR in the default layout) |
| Pause the follow for a moment | Turn the camera yourself (right stick, d-pad, mouse, L) |

## Requirements

- **MHGU 1.4.0** (build `FB08F1D20FD1204F`).
- **Forge 2.0.0** plugin loader: built into current **MHGURecomp** (0.21.5+) and **gu-native**, or
  [Fexty's Forge 2.0.0](https://github.com/Fexty12573/forge/releases) on emulators / Switch.
- Recommended: **[Purple-lib](https://gamebanana.com/mods/740376)** r21+ for the settings page in
  the game's own menu (Options > Mod Options). Optional: without it the Forge menu holds the same
  settings.

## Install

Copy the `RiseFocusCamera` folder (from `dist/RiseFocusCamera/`, or the release zip) into your mods
folder, so that the plugin ends up at:

```
mods/RiseFocusCamera/romfs/nativeNX/plugins/rise_focus_camera.nro
```

- **MHGURecomp / gu-native**: `<game folder>/mods/`
- **Ryujinx**: right click MHGU → *Open Mods Directory* (content folder `.../0100770008DD8000/`)
- **Eden**: `~/.local/share/eden/load/0100770008DD8000/`
- **Switch (Atmosphere)**: `atmosphere/contents/0100770008DD8000/romfs/`

Then start the game (restart the emulator/port after copying the mod). In the game log you should
see `Rise Focus Camera: loaded` and, on the first frame of a quest,
`Rise Focus Camera: camera hook at …`. With Purple-lib installed, find the settings under
**Options → Mod Options → Rise Focus Camera**; without it, press **Insert** and find
**Rise Focus Camera** under *Plugin UI*.

## Settings — in the game's own menu (Purple-lib)

With **[Purple-lib](https://gamebanana.com/mods/740376)** (r21+, API 4) installed, the settings are
in the game's own Options window:

**Start menu → Options → Mod Options → Rise Focus Camera**

The page has its own help screen: press **(−)** while it is open. Changes apply at once; the page's
last row, **Restore defaults**, puts everything back.

| Row | Default | Effect |
| --- | --- | --- |
| Enable | On | Master switch for the mod |
| Body parts | On | Follow the Head, Body or Tail; switch with a right stick left / right flick while locked |
| Track pitch | On | Also tilt the camera up / down toward the part. Off: only the heading |
| Release when lost | On | Turn the lock off by itself when the monster dies, is captured or leaves your area |
| Part switch input | Right stick | Right stick flick, or D-pad left / right |
| Follow speed | 9 | How quickly the camera eases toward the target (1–25) |
| Max turn speed | 320 deg/s | Hard cap on how fast the camera may turn (60–720) |
| Turn pause | 450 ms | How long the follow waits after you turned the camera yourself (0–2000) |
| Near distance | 140 | Closer than this to the part the heading follow fades out (no spin under the monster) |
| Max distance | 6500 | Beyond this the target is dropped |
| Release lock | — | Releases the current lock right now (same as a right stick click) |
| Restore defaults | — | Puts every setting back to its default |

**Without Purple-lib** the same settings are in Forge's menu: press **Insert** → **Rise Focus
Camera**. (When Purple-lib is installed, that Forge panel only shows the lock status and where the
settings are, so the two never show the same settings at once.)

**Saving.** Changes are stored in `risefocus.ini` next to the game's save
(`save_0/risefocus.ini`), written shortly after the last change (and when the Mod Options window
closes). The file is a plain text file you can also edit while the game is closed:

```ini
; Rise Focus Camera: 1 is on, 0 is off.
enable = 1
body_parts = 1
track_pitch = 1
release_when_lost = 1
switch_with_right_stick = 1
follow_speed = 9
max_turn_speed = 320
turn_pause_ms = 450
near_distance = 140
max_distance = 6500
```

## How it works

The plugin hooks `uQuestCamera`'s right-stick handler (`main + 0x255CC`, MHGU 1.4.0, build
`FB08F1D20FD1204F`). That handler is the only code that adds the right stick's turn to the camera's
heading, and the game calls it every frame while the player may turn the camera. The hook runs the
original handler first (so your stick and the game's own logic always work), then, when the lock is
held:

- detects the target: only the game's Target Cam choice (camera `+0xA6C` / `+0xA8E` / `+0xA70`) is
  used; it must be a live large monster in the hunter's map zone and within range, otherwise the lock
  stays off / turns off. The monster list is the `sEnemy` global (`main + 0x1851FE0`, +0x1C ten
  slots), and the hunter comes from the `sGameControl` / `sPlayer` globals (`main + 0x188CA48` /
  `main + 0x1885B58`); all three are read as **`main text base + offset`** (main text is 0x200000 on
  MHGU 1.4.0);
- resolves the focused part as an absolute world position: the tail tip, the body centre or the
  head centre. Each is a skeleton joint (`+0x490` count, `+0x494` array, 0xA0 bytes each, world
  translation at `+0x40`, parent at `+0x91`), looked up by the model's **global joint id** through
  the joint map **pointer** at `+0x498` (a byte array: gid → joint index, `0xFF` = none), plus a
  small offset in the joint's own
  frame (`+0x10` world matrix), from the monster models' rest pose (see "Lock points" below);
- draws the red crosshair from the locked point projected with the render camera's own matrices
  (`sCamera` global at `main + 0x2126504`, view at `+0xE0`, projection at `+0x120`, 1280x720 HUD
  canvas) through Forge's foreground draw list;
- switches monster while locked: watches the game's Target Cam choice (`+0xA6C` / `+0xA8E` /
  `+0xA70`) and follows it when it changes, so the Target Cam button moves the lock too; with no
  selection the lock turns off;
- reads the hunter's point from the camera's target point (`+0x60`) and eases the camera's
  heading fields `+0x9E8` (pitch to) / `+0x9EC` (yaw to), plus the smoothed `+0x9E0` / `+0x9E4`, by
  an exponential step with a turn-speed cap. The pitch sign and yaw convention (`yaw` looks along
  `(-sin, -cos)`) are the ones measured by the community's MHGU camera work (gu-native
  `mousecam.c`, MHGURecomp `mousecam.c`).
- Pauses on the camera's own "not now" flags (`+0x4F8/+0x4F9` cinematic lock, `+0x470` special
  camera, `+0xACC` scope / bow aim, `+0xA98` quick aim) and whenever the right-stick handler
  changed yaw/pitch itself (a manual turn, or the game's L / Target Cam snap), for
  `Manual turn pause` seconds.

No game files are changed and no code is patched: only the camera's own angle fields are written,
so it is compatible with other visual mods. The red lock crosshair is drawn by the plugin itself
(Forge's ImGui overlay); the game's own HUD padlock / Target Cam icon still works as usual.

### If the lock does not turn on

The lock needs a target selected in the game: press the Target Cam button (R2 / ZR in the default
layout) on a monster first, then R3. Check `log.txt` (next to the game/recomp executable) for the
plugin's lines:

- `Rise Focus Camera: loaded` and `Rise Focus Camera: camera hook at ...` — the plugin is running.
- `Rise Focus Camera: lock on -> 0x...` — a target was found and locked.
- `Rise Focus Camera: lock needs a target selected (game's Target Cam), lock stays off` followed by
  a `probe base=... sEnemy=...` block: the game's Target Cam choice was empty at that moment. The
  probe lists what the game's globals held (pointer values, the ten monster slots with their `id`,
  `small`, `em`, `var`, `state`, `hp`, `zone`, place and `alive`). Please share those lines when
  reporting a problem.
- `Rise Focus Camera: target not selected, lock off` — the game dropped its Target Cam selection
  while the lock was on, so the lock turned itself off (by design).

### Lock points

There is no per-monster part-name table in the game's files, so the table in `src/table.rs` was
generated from the monster models' rest-pose data: the **head** is the centroid of the head / face
/ horn meshes (relative to the joint that carries them), the **body** is the centroid of the whole
model (relative to the root joint, gid 0), and the **tail** is the farthest vertex of the tail
chain rooted at global joint 140 (relative to its joint). Offsets are in game units (0.01 m) and
are rotated by the joint's world rotation, so the points are absolute on the monster: the tail
tip, the centre of the body, the centre of the head. Each monster is keyed by `variant << 8 | em`
(from `+0xB5F5` / `+0xB5F4`). A monster without a matching entry uses its root joint for Body and
Head and has no Tail point.

## Build

Requirements: Rust **nightly** with `rust-src` (the `rust-toolchain.toml` asks for it) and
`cargo-mhgu-forge` 2.x (`cargo install cargo-mhgu-forge`). No ARM GCC needed: the target spec links
with `rust-lld`.

```sh
cargo forge build --release
```

Output: `rise_focus_camera.nro` in the project folder. Copy it to
`RiseFocusCamera/romfs/nativeNX/plugins/`.

## Credits

- Forge plugin API: [MHGU Forge](https://github.com/Fexty12573/forge) and
  [forge-rs](https://github.com/Fexty12573/forge-rs) (MIT).
- MHGU 1.4.0 offsets and camera layout: [gu-native](https://github.com/khorne-hub/gu-native) and
  [MHGURecomp](https://github.com/morerokk/MHGURecomp) `mousecam.c` / `huntaids.c` (community
  research).
- Monster skeleton data used to derive the part table:
  [mhgu-monster-viewer](https://github.com/ArmoredRaven17/mhgu-monster-viewer).

## License

MIT.
