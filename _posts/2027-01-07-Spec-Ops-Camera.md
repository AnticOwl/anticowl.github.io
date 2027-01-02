---
layout: post
title: "Spec Ops Camera — Spec Ops: The Line"
date: 2027-01-07 08:00:00 +0100
image: SOTLNEW_POST.jpg
permalink: /spec-ops-camera/
tags: Screenshooting
---

Spec Ops Camera **0.20** is a camera and lighting tool for Spec Ops: The Line. It runs inside the game as a panel: free camera with keyboard or controller, time stop, slow motion, HUD and black bar removal, your own lights and light rigs, post process with real exposure, detail, supersampling, hotsampling and IGCS DOF support. It's free.

It replaces the edited config file of my [first Spec Ops: The Line guide](https://anticowl.github.io/2024/08/11/Spec-Ops-The-Line/). You don't need to change any game file for it.

## Required

* **Spec Ops: The Line** on PC, **Steam** version.
* [Spec Ops Camera 0.20](https://anticowl.github.io/files/SpecOpsCamera_0.20.zip). Download and extract the ZIP containing **SpecOpsInjector.exe** and **SpecOpsCamera.dll**.

## Optional

* An Xbox / XInput controller for gamepad camera control.
* **32-bit** ReShade with add-on support, the **32-bit** IGCS Connector add-on, and the IGCS DOF shader for the IGCS depth-of-field workflow.

**Start:** [Installation](#install) · [Controls](#controls)

**Shoot:** [Free camera](#camera) · [Time and HUD](#time) · [Lights](#lights) · [Post process](#post) · [Detail](#detail) · [Hotsampling](#hotsample) · [IGCS DOF](#igcsdof)

**More:** [Keys](#keys) · [Troubleshooting](#troubleshooting) · [Credits](#credits)

<a id="install"></a>
## Installation

1. Extract the downloaded ZIP to a folder. Keep **SpecOpsInjector.exe** and **SpecOpsCamera.dll** together.
2. Start the game and turn **Num Lock** on.
3. Run **SpecOpsInjector.exe**.
4. Press **F10** to show or hide the panel. Press **Insert** in a level to enable or disable the free camera.

The panel has five tabs: **Camera**, **Lights**, **Detail**, **Post process** and **Settings**. Hover over a **(?)** for a short explanation of that control. While the panel is open, the mouse and keyboard belong to it: press **F10** to give them back to the game.

The game no longer pauses when you switch to another window. The tool keeps its settings, rigs, presets and log in its own folder, next to the DLL.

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
<thead><tr><th>Action</th><th>Keyboard</th><th>Gamepad</th></tr></thead>
<tbody>
<tr><td>Show / hide the panel</td><td><strong>F10</strong></td><td></td></tr>
<tr><td>Enable / disable free camera</td><td><strong>Insert</strong></td><td></td></tr>
<tr><td>Stop / resume game time</td><td><strong>Numpad 0</strong></td><td></td></tr>
<tr><td>Hide / restore HUD</td><td><strong>Delete</strong></td><td></td></tr>
<tr><td>Move forward / backward / left / right</td><td><strong>Numpad 8 / 5 / 4 / 6</strong></td><td><strong>Left stick</strong></td></tr>
<tr><td>Move up / down</td><td><strong>Numpad 7 / 9</strong></td><td><strong>RT / LT</strong></td></tr>
<tr><td>Look</td><td><strong>Arrow keys</strong></td><td><strong>Right stick</strong></td></tr>
<tr><td>Roll left / right</td><td><strong>Numpad 1 / 3</strong></td><td><strong>LB / RB</strong></td></tr>
<tr><td>Level roll</td><td></td><td><strong>B</strong></td></tr>
<tr><td>Zoom in / out (FOV)</td><td><strong>Numpad + / −</strong></td><td><strong>D-pad up / down</strong></td></tr>
<tr><td>Faster / slower (hold)</td><td><strong>Left Ctrl / Left Alt</strong></td><td><strong>Y / X</strong></td></tr>
<tr><td>Hotsampling, slow motion</td><td>Not set</td><td></td></tr>
</tbody>
</table>
</div>

Every key can be changed in the [Settings](#keys) tab.

<a id="camera"></a>
## Free camera

Press **Insert** in a level and the camera detaches where the game camera is. Press **Insert** again to give the camera back to the game. The game gets no keyboard, mouse or controller input while you fly, so Walker stays where he is.

* **X / Y / Z** and **P / Y / R:** the position, and pitch, yaw and roll in degrees. Click a number, type a new one and press **Enter**, or drag it left and right. **Z** is the height.
* **FOV:** a slider from 1 to 170 degrees. **Ctrl** + click lets you type it.
* **Movement:** speeds for moving, looking, rolling and FOV.
* **Smooth movement:** the camera speeds up and slows down gradually. Off by default.
* **Controller** and **Invert look up / down:** use a gamepad for the camera.

<a id="time"></a>
## Time stop, slow motion and HUD

These are in the **Camera** tab too.

* **Time stop (Numpad 0):** freezes the game while the free camera still moves, without the pause menu or the red pause bars. It isn't available while the game's own menu is open.
* **Slow motion:** the **Speed** slider goes from x0.01 to x4. **Reset** goes back to normal.
* **Hide HUD (Delete):** removes the game's HUD. It hides the pause menu too, so show the HUD again if the menu doesn't appear.
* **No black bars:** fills the whole window when a cinematic, or a window shape other than 16:9, puts bars around the picture.

<a id="lights"></a>
## Lights

The **Lights** tab adds up to 64 lights of your own, with real shadows.

### Place a light

1. Frame your shot with the free camera and stop time.
2. Click **+ Spot** or **+ Omni**.
3. Move the light with the arrows and rings in the picture (**Move**, **Rotate** or **Both**), type its position, or use **Move to camera** and **Aim at character**.
4. Set the **Intensity**, **Color** or **Temperature**, and the **Range**. A spot also has an **Outer** and **Inner angle**.

<div class="table_component" role="region" aria-label="Light settings table" tabindex="0">
<table>
<thead><tr><th>Setting</th><th>What it does</th></tr></thead>
<tbody>
<tr><td><strong>Light the scene / the characters</strong></td><td>What the light reaches.</td></tr>
<tr><td><strong>Form</strong></td><td>Single point, line (tube), panel (softbox) or ring. The larger forms wrap around a face and give softer shadows, but each of their sources costs as much as a light of its own.</td></tr>
<tr><td><strong>Effect</strong></td><td>Pulse, candle or fire, faulty lamp, or strobe. Effects hold still while time is stopped.</td></tr>
<tr><td><strong>Pattern</strong></td><td>A shape thrown by the light, such as a fan or leaves, if the level has one.</td></tr>
<tr><td><strong>Shadow</strong></td><td>Strength, color, resolution, and hard, medium or soft edges.</td></tr>
<tr><td><strong>Light shaft</strong></td><td>A visible beam, as in fog or smoke, with its own length, dust, tint and shadows.</td></tr>
</tbody>
</table>
</div>

### Ready-made rigs

Open **Ready-made rigs** and click one to light a character at once. There are 38, grouped as portrait, soft light, cinema, colour, light shafts and alive (fire, candle, broken lamp). Choose **The player** or **Middle of the picture** under **Character** first. A rig switches the game's own character light off until your last light is gone.

Under **Whole rig**, **Turn**, **Height**, **Distance** and **All lights** change every light together. **Follow** keeps the rig around the character or the camera while it moves.

### Save a rig

Lights belong to the level: they are gone when another level loads. Type a name under **Saved rigs** and click **Save** to keep them. **Place at the camera** puts a saved rig around the camera, so you can use it in another level.

If a wall or floor doesn't react to your lights, tick **Light all walls and floors**. **Walls and objects cast shadows** makes everything in range cast a shadow, which can cost a lot of speed.

<a id="post"></a>
## Post process

The **Post process** tab changes the game's own effects: **Color**, **Depth of field**, **Bloom**, **Motion blur**, **Ambient occlusion**, **Fog** and **Light shafts**.

1. Open an effect's header and tick **Override**. The sliders start from the game's values, so nothing jumps.
2. Change the sliders. **Double click** one to put it back to the value it had before.

* **Exposure:** from −5 to +5 EV, applied before the game's tone curve, so highlights roll off instead of clipping.
* **Game effects:** **No tone curve**, **No color grading**, and **No screen effects**, which hides the low health effect and the sand over the picture.
* **Presets:** save the effects you changed under a name, and load them later.

**Show the original picture** compares with the game. **Reset all** gives every effect back.

<a id="detail"></a>
## Detail

<div class="table_component" role="region" aria-label="Detail table" tabindex="0">
<table>
<thead><tr><th>Setting</th><th>What it does</th></tr></thead>
<tbody>
<tr><td><strong>Detail distance</strong></td><td>How far objects stay visible and keep their better model. x1 is the game, x50 is the highest.</td></tr>
<tr><td><strong>Render scale</strong></td><td>Supersampling: renders the scene larger and shrinks it for smooth edges. 200% renders 4 times the pixels.</td></tr>
<tr><td><strong>Best models (LOD 0)</strong></td><td>Characters, weapons and vehicles always use their best model.</td></tr>
<tr><td><strong>Shadow detail / Shadow softness</strong></td><td>Sharper or softer character and object shadows.</td></tr>
</tbody>
</table>
</div>

**Best detail** sets everything for a screenshot, **Game values** puts it back. Right-click a slider for the game's value.

**Note:** the game's details are already at their highest, so these settings often change little or nothing. There is no guarantee that they work in every area of the game.

<a id="hotsample"></a>
## Hotsampling

Hotsampling renders the game larger than your screen. It's in the **Camera** tab and needs no external tool.

1. Switch the game to **windowed** mode.
2. Pick a size: **4K**, **5K**, **6K**, **8K**, **21:9**, **4:5** or **9:16**, or type a width and height.
3. Click **Hotsample**. The line below shows the size the game renders at.
4. Take the screenshot with ReShade, then click **Back to normal**.

[SRWE](https://github.com/dtgDTGdtg/SRWE) works too. If you use Marty's Mods add-ons, turn them off in ReShade's Add-ons tab first: they can hang the game when the size changes. Large sizes together with a 200% render scale need a lot of video memory, so go up step by step.

<a id="igcsdof"></a>
## IGCS DOF

Spec Ops: The Line is a 32-bit game, so you need the 32-bit ReShade with add-on support and the 32-bit IGCS Connector (`.addon32`). See the [IGCS DOF instructions](https://opm.fransbouma.com/igcsdof.htm) for the add-on and the shader. The **Camera** tab shows whether the tool is connected.

1. Turn on the free camera, frame the shot and stop time.
2. Switch the game's own **Depth of field** off in the Post process tab.
3. Start a depth-of-field session in the IGCS Connector tab of ReShade.

Start the session only after changing the hotsampling size.

<a id="keys"></a>
## Keys and settings

The **Settings** tab lists every key.

1. Click the key of an action.
2. Press the new key. **Esc** cancels, **Backspace** leaves the action without a key.

Right-click a key for its default, or click **Default keys** for all of them. A key used twice shows in red. **Text size** makes the panel larger, up to 200%. **Give everything back to the game** turns off everything the tool changed and removes your lights.

<a id="troubleshooting"></a>
## Log and troubleshooting

* **The panel doesn't appear:** start the game before the injector, and check that `SpecOpsCamera.dll` is next to `SpecOpsInjector.exe`. `SpecOpsInjector.log` says what happened.
* **Cannot access SpecOpsTheLine.exe:** if the game runs as administrator, run the injector as administrator too.
* **The camera keys do nothing:** turn **Num Lock** on, or change the keys in the Settings tab.
* **The game doesn't react to the mouse or keyboard:** hide the panel with **F10** and turn off the free camera.
* **The pause menu is invisible:** the HUD is hidden. Press **Delete**.
* **My lights are gone:** another level was loaded. Save a rig to keep them.

If something else goes wrong, close the game and send me `SpecOpsCamera.log`, next to the DLL, with a short description of the problem.

<a id="credits"></a>
## Credits

Banner image by **VAIN**.

Dear ImGui (Omar Cornut), MinHook (Tsuda Kageyu).

IGCS Connector (Frans Bouma).
