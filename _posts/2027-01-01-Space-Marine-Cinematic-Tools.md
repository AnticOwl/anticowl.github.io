---
layout: post
title: "Warhammer 40,000: Space Marine - Master Crafted Edition"
date: 2027-01-01 10:00:00 +0100
image: SM_MCE_POST.jpg
permalink: /space-marine-cinematic-tools/
tags: Screenshooting
---

Space Marine Cinematic Tools **0.8** is a photo-mode tool for Warhammer 40,000: Space Marine - Master Crafted Edition. It runs inside the game as a panel: free camera with keyboard, mouse or controller, time stop, slow motion, HUD toggle, post process, model and texture detail, sharper shadows, hotsampling, IGCS DOF support and cheats. It's free.

## Required

* **Warhammer 40,000: Space Marine - Master Crafted Edition** on PC, **Epic** version, single player.
* [Space Marine Cinematic Tools 0.8](https://anticowl.github.io/files/SpaceMarineTools_0.8.zip). Download and extract the ZIP containing **SpaceMarineToolsLauncher.exe** and **SpaceMarineTools.dll**.

## Optional

* An Xbox / XInput controller for gamepad camera control.
* ReShade with add-on support, the IGCS Connector add-on, and the IGCS DOF shader for the IGCS depth-of-field workflow.

**Start:** [Installation](#install) · [Controls](#controls)

**Shoot:** [Free camera](#camera) · [Time and HUD](#time) · [Post process](#post) · [Detail and shadows](#detail) · [Hotsampling](#hotsample) · [IGCS DOF](#igcsdof)

**More:** [Cheats](#cheats) · [Keys](#keys) · [Troubleshooting](#troubleshooting) · [Credits](#credits)

<a id="install"></a>
## Installation

1. Extract the downloaded ZIP to a folder. Keep **SpaceMarineToolsLauncher.exe** and **SpaceMarineTools.dll** together.
2. Start the game and turn **Num Lock** on.
3. Run **SpaceMarineToolsLauncher.exe**.
4. Press **F10** to show or hide the panel. Press **Insert** in a level to enable or disable the free camera.

Don't use the tool together with the Space Marine Cheat Engine table: both change the same game code. The tool only writes `SpaceMarineTools.ini` (your settings and keys), `overlay.log` and, when you ask for it, `performance.log`, all next to the DLL.

The panel has nine tabs: **Camera**, **Time and HUD**, **Post process**, **Detail**, **Hotsampling**, **IGCSDOF**, **Cheats**, **Keys** and **Log**. Open **Interface** at the top to set **Text size** from 100% to 200%. Hover over a **(?)** for a short explanation of that control. The status line at the bottom says whether the tool is ready.

<a id="controls"></a>
## Controls

<style>
.table_component {
    overflow: auto;
    width: 100%;
}

.table_component table {
    border: 1px solid #dededf;
    height: 100%;
    width: 100%;
    table-layout: fixed;
    border-collapse: collapse;
    border-spacing: 1px;
    text-align: left;
}

.table_component caption {
    caption-side: top;
    text-align: left;
}

.table_component th {
    border: 1px solid #dededf;
    background-color: #eceff1;
    color: #000000;
    padding: 5px;
}

.table_component td {
    border: 1px solid #dededf;
    background-color: #ffffff;
    color: #000000;
    padding: 5px;
}
.table_component th, .table_component td { vertical-align: top; overflow-wrap: anywhere; }
</style>

<div class="table_component" role="region" aria-label="Controls table" tabindex="0">
<table>
<thead><tr><th>Action</th><th>Keyboard / mouse</th><th>Gamepad</th></tr></thead>
<tbody>
<tr><td>Show / hide the panel</td><td><strong>F10</strong></td><td></td></tr>
<tr><td>Enable / disable free camera</td><td><strong>Insert</strong></td><td></td></tr>
<tr><td>Lock / unlock the camera</td><td><strong>Home</strong></td><td></td></tr>
<tr><td>Move forward / backward / left / right</td><td><strong>Numpad 8 / 5 / 4 / 6</strong></td><td><strong>Left stick</strong></td></tr>
<tr><td>Move up / down</td><td><strong>Numpad 7 / 9</strong></td><td><strong>RT / LT</strong></td></tr>
<tr><td>Look</td><td><strong>Arrow keys</strong>, or hold the <strong>right mouse button</strong></td><td><strong>Right stick</strong></td></tr>
<tr><td>Roll left / right, level roll</td><td><strong>Numpad 1 / 3</strong>, <strong>Numpad 2</strong></td><td><strong>LB / RB</strong>, <strong>B</strong></td></tr>
<tr><td>Zoom</td><td><strong>Numpad + / −</strong></td><td><strong>D-pad up / down</strong></td></tr>
<tr><td>Faster / slower</td><td><strong>Left Ctrl / Left Alt</strong></td><td><strong>Y / X</strong></td></tr>
<tr><td>Stop / resume game time</td><td><strong>Numpad 0</strong></td><td></td></tr>
<tr><td>Slow motion</td><td><strong>Numpad .</strong></td><td></td></tr>
<tr><td>Hide / restore HUD</td><td><strong>Delete</strong></td><td></td></tr>
<tr><td>Hotsampling on / off</td><td><strong>End</strong></td><td></td></tr>
</tbody>
</table>
</div>

Every key can be changed in the [Keys](#keys) tab. On any slider, **Alt** + drag is 100x finer and **Ctrl** + click lets you type an exact value.

<a id="camera"></a>
## Free camera

Press **Insert** in a level and the camera detaches where the game camera is. Press **Insert** again to give the camera back to the game.

* **Field of view and Roll:** sliders, plus buttons for 30, 40, 70 and 90 degrees, **Level roll** and **Portrait** (90 degree roll).
* **Lock:** **Home** holds the camera in place, so you can play Titus while the camera stays where you put it.
* **Movement:** move, turn, roll and zoom speeds, and the factors for the faster and slower keys.
* **Smoothing:** eases the camera in and out. 0 stops it immediately.
* **Mouse:** hold the right mouse button to look around. **Mouse sensitivity** and **Invert pitch** change how it feels.
* **Gamepad** and **Block game input:** use a controller for the camera, and keep Titus from reacting to your keys, mouse and controller while the camera moves.

The **Controls** header at the bottom of the Camera tab lists your current keys.

<a id="time"></a>
## Time stop, slow motion and HUD

The **Time and HUD** tab works in a level.

* **Stop time (Numpad 0):** freezes the world while the free camera still moves.
* **Slow motion (Numpad .):** plays the game at the **Game speed** slider, from 1 to 200%. The **5%**, **10%**, **25%** and **50%** buttons turn slow motion on at that speed; **Normal** turns it off.
* **Hide HUD (Delete):** removes the game's HUD. Menus stay visible.

<a id="post"></a>
## Post process

The **Post process** tab changes five effects of the game: **Bloom**, **Depth of field (game)**, **Vignette**, **Fog**, and **Ambient light and occlusion**.

1. Open an effect's header. Its sliders show what the game uses now.
2. Tick **Override** to take control. The sliders start from the game's values, so nothing jumps.
3. **Double click** a slider to put it back to the game's value.

Under Depth of field, **Disable** turns the game's own depth of field off, which you want with IGCS DOF. **Reset all** gives every effect back to the game. An effect the current scene doesn't use shows **Not used by the game yet**.

<a id="detail"></a>
## Detail and shadows

The **Detail** tab pushes models, textures and shadows beyond the game's settings. **Reset detail** puts everything back.

<div class="table_component" role="region" aria-label="Detail table" tabindex="0">
<table>
<thead><tr><th>Setting</th><th>What it does</th></tr></thead>
<tbody>
<tr><td><strong>Shadow resolution</strong></td><td>Game, 1024, 2048, 4096 or 8192 for the sun and spotlights. The game uses at most 2048. Set the shadow quality of the game to the highest too.</td></tr>
<tr><td><strong>Always use the highest detail</strong></td><td>Every object uses its most detailed model at any distance. Costs performance in large levels.</td></tr>
<tr><td><strong>Model detail (LOD)</strong></td><td>Multiplies the distance at which models get simpler.</td></tr>
<tr><td><strong>Draw distance</strong></td><td>How much further away small objects stay visible. 1 is the game.</td></tr>
<tr><td><strong>Mipmap bias</strong></td><td>Negative is sharper, positive is softer, each step is one mipmap level. Presets: Game, −0.5, −1, −2, −3.</td></tr>
<tr><td><strong>Force 16x anisotropic filtering</strong></td><td>Keeps floors and walls sharp at flat angles.</td></tr>
<tr><td><strong>Bias all textures</strong></td><td>Also applies the mipmap bias to reflections and effects.</td></tr>
</tbody>
</table>
</div>

These settings can't add detail that the game's models and textures don't have.

<a id="hotsample"></a>
## Hotsampling

Hotsampling renders the game larger than your screen, up to 16384 pixels a side, while the window keeps its size. No external tool is needed.

1. In the **Hotsampling** tab, pick a size: 1.5x to 4x your screen, a preset (**4K**, **8K**, **21:9**, **1:1**, **4:5**, **2:3**, **9:16**), or type a width and height.
2. Press **End**, or tick **Enable hotsampling**. The new size takes a moment while ReShade loads its effects again.
3. Take the screenshot with ReShade. A Windows screenshot only has the size of the window.
4. Press **End** again to go back to your screen size.

Other shapes look stretched on screen but not in the screenshot. Start an IGCS DOF session only after changing the size. Very large sizes can run out of video memory, which closes the game: go up step by step.

<a id="igcsdof"></a>
## IGCS DOF

The tool works with IGCS DOF and other depth-of-field add-ons that use the IGCS Connector. It connects by itself, and the **IGCSDOF** tab shows whether it did.

You need ReShade with add-on support, `IgcsConnector.addon64` next to `SpaceMarine.exe`, and `IgcsDof.fx` in your ReShade shaders. Don't load IGCS Relay at the same time; the tab warns you if another camera tool is loaded.

1. Enable the free camera and frame the shot.
2. Stop time, and tick **Disable** under Depth of field in the Post process tab.
3. Start a depth-of-field session in the IGCS Connector tab of ReShade.

The panel hides itself during a session, and the camera goes back to its place afterwards. If the bokeh size slider of IGCS DOF has too small or too large a range, change **Step scale** in the IGCSDOF tab.

<a id="cheats"></a>
## Cheats

The **Cheats** tab works in the campaign only. In multiplayer and Exterminatus it does nothing, and the tab says so.

<div class="table_component" role="region" aria-label="Cheats table" tabindex="0">
<table>
<thead><tr><th>Cheat</th><th>What it does</th></tr></thead>
<tbody>
<tr><td><strong>God mode</strong></td><td>Titus takes no damage. Deaths the story forces, such as falling out of the level, still happen.</td></tr>
<tr><td><strong>Infinite ammo</strong></td><td>Titus's weapons and grenades never run out, including the magazine.</td></tr>
<tr><td><strong>Infinite Fury</strong></td><td>The Fury bar stays full, once the story has unlocked Fury.</td></tr>
<tr><td><strong>One-hit kills</strong></td><td>Every hit kills an enemy, bosses included. Allies aren't affected.</td></tr>
</tbody>
</table>
</div>

**Turn all off** switches every cheat off at once. The cheats have no hotkeys.

<a id="keys"></a>
## Keys

The **Keys** tab lists every hotkey and camera key, the panel key included.

1. Click the key of an action.
2. Press the new key. **Esc** cancels.

Right-click a key to remove it (the panel key always keeps one). A key used by two actions shows in red. **Default keys** restores the keys of the [Controls](#controls) table. Your keys, the text size and the other settings are saved in `SpaceMarineTools.ini` next to the DLL and load at the next start.

<a id="troubleshooting"></a>
## Log and troubleshooting

* **The panel doesn't appear:** check that `SpaceMarineTools.dll` is next to the launcher. `overlay.log` says what happened.
* **Load a level to use the camera:** the camera, time and cheats only work in a level, not in menus.
* **The camera keys do nothing:** turn **Num Lock** on, or change the keys in the Keys tab.
* **IGCS Connector add-on not found:** use ReShade with add-on support and put `IgcsConnector.addon64` next to `SpaceMarine.exe`.
* **The game closes at a large hotsampling size:** the video memory ran out. Use a smaller size.
* **The frame rate drops:** run the speed test in the **Log** tab and send me `performance.log`.

The **Log** tab writes `performance.log` next to the DLL. **Run speed test (1 minute)** compares the frame rate with and without the hooks of the tool; the panel closes until it's done. **Record** writes one entry per second while you play, for up to 10 minutes.

<a id="credits"></a>
## Credits

One3rd: the banner shot and the Cheat Engine table.

Dear ImGui (Omar Cornut), MinHook (Tsuda Kageyu).

IGCS Connector (Frans Bouma).
