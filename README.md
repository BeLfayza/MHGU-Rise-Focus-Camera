# Rise Focus Camera

A **Forge 2.0.0** plugin (`.nro`) for **Monster Hunter Generations Ultimate 1.4.0** — on MHGURecomp,
gu-native, Ryujinx, Eden and Switch hardware — that turns the classic MHGU Target Cam into a
**Monster Hunter Rise-style Focus Camera** with a **body-part lock**.

**NOT TESTED WITH KEYBOARD AND MOUSE**

<iframe width="560" height="315" src="https://www.youtube.com/embed/Oc9UH09Lkp0?si=h2zVwm1g0pUjHng7" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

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
- **Switch monster while locked** — press your **Target Cam button** (L2 / ZL in the default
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
| Switch to the next monster while locked | Press your **Target Cam button** (L2 / ZL in the default layout) |
| Pause the follow for a moment | Turn the camera yourself (right stick, d-pad) |

## Requirements

- **MHGU 1.4.0** (build `FB08F1D20FD1204F`).
- **Forge 2.0.0** plugin loader: built into current **MHGURecomp** (0.21.5+) and **gu-native**, or
  [Fexty's Forge 2.0.0](https://github.com/Fexty12573/forge/releases) on emulators / Switch.
- Recommended: **[Purple-lib](https://gamebanana.com/mods/740376)** r21+ for the settings page in
  the game's own menu (Options > Mod Options). Optional: without it the Forge menu holds the same
  settings.

## Install

Copy the `RiseFocusCamera` folder from inside [release](https://github.com/BeLfayza/MHGU-Rise-Focus-Camera/releases) zip into your mods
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

No game files are changed and no code is patched: only the camera's own angle fields are written,
so it is compatible with other visual mods. The red lock crosshair is drawn by the plugin itself
(Forge's ImGui overlay); the game's own HUD padlock / Target Cam icon still works as usual.

## Credits

- Forge plugin API: [MHGU Forge](https://github.com/Fexty12573/forge) and
  [forge-rs](https://github.com/Fexty12573/forge-rs) (MIT).
- MHGU 1.4.0 offsets and camera layout: [gu-native](https://github.com/khorne-hub/gu-native) and
  [MHGURecomp](https://github.com/morerokk/MHGURecomp) `mousecam.c` / `huntaids.c` (community
  research).
- Monster skeleton data used to derive the part table:
  [mhgu-monster-viewer](https://github.com/ArmoredRaven17/mhgu-monster-viewer).