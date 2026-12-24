---
layout: post
title: "Brütal Legend — Brutal_Cam"
date: 2026-12-24 10:00:00 +0100
image:  BRUTAL_POST.jpg
tags: Screenshooting
---

Brütal Legend is an action-adventure from Double Fine set in a world inspired by heavy metal album covers. You play Eddie Riggs, a roadie who must fight his way through a land of demons, hot rods and rock gods. Brutal_Cam adds a free camera that works while the game is paused, with keyboard or controller, plus HUD removal, roll, FOV, depth of field, high-detail rendering, 4× supersampling and IGCS Connector support.

## Required

* **Brütal Legend** on PC (Steam, 32-bit build).
* [Brutal_Cam 1.3.0](https://anticowl.github.io/files/Brutal_Cam_1.3.0.zip). Download and extract the ZIP containing **BrutalCamInjector.exe** and **BrutalCam.dll**.

## Optional

* An Xbox / XInput controller for gamepad camera control.
* [SRWE (Simple Runtime Window Editor)](https://github.com/dtgDTGdtg/SRWE) for hotsampling (custom render sizes and aspect ratios).
* ReShade with full add-on support, the **32-bit** IGCS Connector add-on and the IGCS DOF shader for the IGCS depth-of-field workflow.
* DXVK or dgVoodoo work with Brutal_Cam. The menu is drawn through their Direct3D 9 interface.

## Installation

1. Extract the downloaded ZIP to any folder outside the game folder. Keep **BrutalCamInjector.exe** and **BrutalCam.dll** together. Nothing is copied into the game folder, and no `.lua` file is needed.
2. Run **BrutalCamInjector.exe**. You can start it before or after the game: it waits for **BrutalLegend.exe** and handles Steam's relaunch of the game.
3. Load a save and enter gameplay.
4. Press **F8** to show or hide the menu. Press **Insert** to turn the free camera on or off.

The DLL checks the game executable before patching anything and disables itself on an unsupported build. Inject once per game session. To change to another version of the DLL, close the game first, replace the file, then start again. Do not use another camera hook, or an old `dinput8.dll` version of the camera, at the same time.

Settings are saved to `BrutalCam.ini` next to the DLL. Every action and its result is written to `BrutalCam.log` in the same folder. Look there first if something does not work.

## Controls

Enable **Num Lock**. With the menu closed and the game focused:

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
</style>

<div class="table_component" role="region" tabindex="0">
<table>
<thead><tr><th>Action</th><th>Keyboard</th></tr></thead>
<tbody>
<tr><td>Show / hide the menu</td><td><strong>F8</strong></td></tr>
<tr><td>Free camera on / off (pauses the game, resumes it on exit)</td><td><strong>Insert</strong></td></tr>
<tr><td>Move forward / backward</td><td><strong>Numpad 8 / 5</strong> (or <strong>Numpad 2</strong>)</td></tr>
<tr><td>Move left / right</td><td><strong>Numpad 4 / 6</strong></td></tr>
<tr><td>Move down / up</td><td><strong>Numpad 7 / 9</strong></td></tr>
<tr><td>Look up / down / left / right</td><td><strong>Arrow keys</strong>, or hold the <strong>right mouse button</strong> and move the mouse</td></tr>
<tr><td>Roll left / right</td><td><strong>Numpad 1 / 3</strong></td></tr>
<tr><td>Zoom in / out (FOV)</td><td><strong>Numpad + / −</strong></td></tr>
<tr><td>Reset zoom and roll</td><td><strong>Numpad .</strong></td></tr>
<tr><td>Move faster / slower (hold)</td><td><strong>Ctrl / Alt</strong></td></tr>
<tr><td>Pause / resume the game</td><td><strong>Numpad 0</strong></td></tr>
<tr><td>Hide / restore the HUD</td><td><strong>Delete</strong></td></tr>
<tr><td>4× supersampling on / off</td><td><strong>F7</strong></td></tr>
<tr><td>High detail on / off</td><td><strong>F10</strong></td></tr>
<tr><td>Game depth of field on / off</td><td><strong>F11</strong></td></tr>
<tr><td>Write the game's camera, HUD, pause and render functions to the log</td><td><strong>F9</strong></td></tr>
</tbody>
</table>
</div>

By default the camera moves at 8 units per second (about metres). **Ctrl** multiplies the speed by 6 and **Alt** by 0.15. Both multipliers can be changed in the menu. While the menu is open, the camera keys are ignored, the game does not react to the mouse, keyboard or controller, and the menu has its own mouse cursor.

### Controller

Choose **Camera input** in the menu's Camera tab before turning the free camera on: **Keyboard + mouse** (the default) or **Controller**. With **Controller** selected, the first connected XInput controller drives the camera and the keyboard movement keys and mouse look are off. **Insert**, **Delete**, **Numpad 0**, **F8** and the other F keys still work. While the controller drives the free camera, the game does not see the controller, so its buttons do not open game menus. With **Keyboard + mouse** selected, the controller is ignored. The choice is saved in `BrutalCam.ini`.

<div class="table_component" role="region" tabindex="0">
<table>
<thead><tr><th>Action</th><th>Controller</th></tr></thead>
<tbody>
<tr><td>Free camera on / off</td><td><strong>Back + A</strong></td></tr>
<tr><td>Hide / restore the HUD</td><td><strong>Back + B</strong></td></tr>
<tr><td>Pause / resume the game</td><td><strong>Back + X</strong></td></tr>
<tr><td>Move forward / backward and left / right</td><td><strong>Left stick</strong></td></tr>
<tr><td>Look</td><td><strong>Right stick</strong></td></tr>
<tr><td>Move up / down</td><td><strong>LT / RT</strong></td></tr>
<tr><td>Roll left / right</td><td><strong>D-pad left / right</strong></td></tr>
<tr><td>Zoom in / out (FOV)</td><td><strong>D-pad up / down</strong></td></tr>
<tr><td>Move faster / slower (hold)</td><td><strong>Y / X</strong></td></tr>
<tr><td>Reset zoom and roll</td><td><strong>B</strong></td></tr>
</tbody>
</table>
</div>

**Y** and **X** use the same multipliers as **Ctrl** and **Alt**. The right-stick look speed and an **Invert controller Y** option are in the menu's Settings tab, and the Camera tab shows whether a controller is connected.

Brutal_Cam's keys never reach the game: **F7** to **F11**, **Insert**, **Delete** and **Numpad 0** always, and the numpad, arrow keys, **Ctrl** and **Alt** while the free camera is on. This keeps the game on controller controls when you use the keyboard hotkeys while playing with a controller.

The free camera starts from the current game view. Turning it off returns the view and FOV to where they were.

## Menu

Press **F8**. The window title shows the Brutal_Cam version.

* **Camera**: the camera input choice (**Keyboard + mouse** or **Controller**), live status (free camera, pause, position, pitch, yaw, roll and FOV), whether the IGCS Connector is connected, and buttons for **Free camera**, **Pause**, **HUD**, **High detail**, **Depth of field**, **Supersampling 4x** and **Reset FOV + roll**. An option shows a small status line while the menu is closed.
* **Settings**: movement speed, the Ctrl and Alt multipliers, arrow-key look speed, mouse sensitivity, roll speed and zoom speed. There are also **Invert mouse Y**, **Invert strafe** and **Invert yaw** options, and the colour theme: one base colour set by hue, lightness and saturation, with **Brutal red**, **Steel** and **Gold** presets.
* **Settings** also has **Keep the game running on Alt+Tab (no pause menu)**, on by default. The game is not told that it lost focus, so it does not open its pause menu when you switch to another window, and the mouse is released while the other window is in front.
* **Keys**: every control.

## Image quality

* **Supersampling 4x (F7)** uses the engine's built-in supersampling (2×2 samples per pixel). It gives cleaner edges and finer detail but costs a lot of GPU time. Turning it on or off rebuilds the render targets, so the image can flicker for one frame.
* **High detail (F10)** forces full-resolution textures, draws small detail objects much further away, and doubles the shadow scale.
* **Depth of field (F11)** turns the game's own depth of field off for a sharp image, or back on.

The game's mesh and shader LOD levels are read only when the game starts. Brutal_Cam does not change them while the game runs, because doing so causes broken geometry.

## IGCS DOF with ReShade

1. Install **ReShade with full add-on support** for `BrutalLegend.exe`.
2. Put the **32-bit** IGCS Connector add-on next to the game executable (Brütal Legend is a 32-bit game), and install the IGCS DOF shader.
3. Start the game with Brutal_Cam and check in the F8 menu that the IGCS Connector shows as connected.
4. Turn the free camera on with **Insert**, frame your shot, then start IGCS DOF from the ReShade overlay.

While a session runs, the camera is locked and the camera keys are ignored. Brutal_Cam moves the camera for each sample. Multishot sessions (IGCS DOF, lightfield) are supported. Panorama sessions are reported as not available.

## Hotsampling with SRWE

Brütal Legend must run in **windowed** mode for SRWE resizing.

1. In SRWE, note the game window's current client width and height so you can restore it afterwards.
2. Pause the game and frame your shot with the free camera.
3. In SRWE, select the Brütal Legend window and set the client-area **Width** and **Height** you want, for example **3840 × 2160** (16:9) or **2160 × 3840** (portrait 9:16).
4. Apply the new size. The game renders at that size. Use SRWE's positioning controls if the window goes past the edge of the screen.
5. Take the screenshot of the complete game window, for example with ReShade's screenshot key.
6. Restore the original size in SRWE.

Supersampling and high detail can be combined with hotsampling, but very large sizes with 4× supersampling need a lot of video memory.

## Troubleshooting

* **The pause menu opens on Alt+Tab.** Check that **Keep the game running on Alt+Tab** is on in the Settings tab. The option needs the F8 menu to be working.

* **The menu does not appear with F8.** Open `BrutalCam.log` and look for the `menu overlay` line. Make sure the first line says `Brutal_Cam 1.3.0` (or later). If an older version is listed, the game is still using an old DLL. Close the game, replace the DLL and start again.
* **The camera does not move.** The free camera only holds its position while the game is paused. **Insert** pauses the game automatically. Check that Num Lock is on.
* **Nothing happens after injection.** The log says whether the game build is supported. Only the Steam 32-bit build is supported.

## Credits
* Banner image by **AnticOwl**
* Camera connector: **IGCS Connector** by Frans Bouma.
* Menu: **Dear ImGui** by Omar Cornut (MIT licence).
