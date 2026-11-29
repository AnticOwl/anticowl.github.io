---
layout: post
title: "Horizon Light Studio and Poses"
date: 2026-11-27 00:00:00 +0100
image: HLS_POST.jpg
permalink: /horizon-light-studio/
tags: Screenshooting
---

Horizon Light Studio and Poses **0.69** lets you place spotlights and omnidirectional lights inside Horizon’s photo mode. You can light Aloy from one camera position, move back to frame the portrait, and leave the light exactly where you placed it. The same in-game panel works in both games. Switch between **Lights** and **Poses** to adjust lighting, body bones, facial controls and animation frames. This guide was updated on **29 November 2026** for the 0.69 prototype.

<style>
.horizon-table {
    overflow: auto;
    width: 100%;
}

.horizon-table table {
    border: 1px solid #dededf;
    height: 100%;
    width: 100%;
    table-layout: fixed;
    border-collapse: collapse;
    border-spacing: 1px;
    text-align: left;
}

.horizon-table caption {
    caption-side: top;
    text-align: left;
}

.horizon-table th {
    border: 1px solid #dededf;
    background-color: #eceff1;
    color: #000000;
    padding: 5px;
}

.horizon-table td {
    border: 1px solid #dededf;
    background-color: #ffffff;
    color: #000000;
    padding: 5px;
}
.horizon-table th, .horizon-table td { vertical-align: top; overflow-wrap: anywhere; }
</style>

<div class="horizon-table" role="region" aria-label="Supported Windows game table" tabindex="0">
<table>
<thead><tr><th scope="col">Supported Windows game</th><th scope="col">Game build</th></tr></thead>
<tbody>
<tr><td>Horizon Zero Dawn Remastered</td><td>1.5.89.0</td></tr>
<tr><td>Horizon Forbidden West Complete Edition</td><td>1.5.80.0</td></tr>
</tbody>
</table>
</div>

[Set up the tool](#setup) · [Light your first portrait](#portrait) · [Position a light](#position) · [Control exposure](#exposure) · [Light settings](#settings) · [Body and face](#poses) · [Bone colors](#bone-colors) · [Facial controls](#face) · [Save and load](#save-poses) · [Finish or troubleshoot](#finish)

<a id="setup"></a>
## Set up the tool

**Download the tool [HERE](https://anticowl.github.io/files/Horizon_LightStudio_and_Poses_0.69.zip)**

1. Extract the **Horizon Light Studio and Poses 0.69** archive to a folder of your choice. Keep `HorizonLightStudio.exe`, `HorizonLightOverlay.dll` and `HorizonLightsRuntime.dll` together.
2. Launch the game, load a save and enter its native photo mode. If you already loaded an earlier version of Light Studio, restart the game once before loading the new version.
3. Run `HorizonLightStudio.exe` and return to the game window. The panel header identifies the game and tool version. **F10** shows or hides the panel.
4. Look for **Ready** at the bottom. If the panel is waiting for a camera update, give the game focus and move the photo-mode camera slightly.

Open **Interface** to adjust **Text size** from 100% to 200%. The panel can be resized and moved. In Poses, the bone tree can be widened independently or switched to **Full-width bone tree**.

The native photo-mode camera is sufficient. If you use Frans Bouma’s camera tools, you can keep using them to frame the shot. With Light Studio open, point at the settings pane to scroll it. Hide the panel with **F10** to give the camera controls the mouse again.

<a id="portrait"></a>
## Light your first portrait

1. **Choose the lighting angle.** Move the photo-mode camera slightly above and to one side of Aloy. Aim at her cheek. This is where the lamp will stand.
2. **Create the key light.** Click **+ Spot**. The spot starts at the camera and points along its view. Rename it `Key` in **Light settings** so it is easy to pick out later.
3. **Move back to your shooting position.** The spot stays in the scene. Toggle **Enabled** off and on to see exactly what it adds. If the face is dark in both views, check the aim and **Far range** before increasing **Intensity**.
4. **Shape the beam.** Adjust **Cone angle (deg)** until the beam covers the face. Adjust **Hotspot angle (deg)** to change how much of that beam forms the bright central region. Switch on **Shadows** beside **Intensity** and inspect the nose and jaw.
5. **Add fill if needed.** Move near the shadow side of the face and click **+ Omni**. An omni spreads light in every direction. Set **Radius** large enough to reach the face, then bring up **Intensity** until the shadow retains the detail you want.
6. **Take the shot.** Return to your composition, turn off **Keep gizmo visible with UI hidden**, and press **F10**. Your lights stay enabled. Use the game’s photo-mode control to hide its own HUD separately.

<a id="position"></a>
## Select, move and aim a light

Use the dropdown beside **+ Spot** or **+ Omni** to select an existing light of that type. The **Name** field identifies the light currently being edited. Both types share a pool of **32 lights**. **Duplicate** creates a copy you can reposition. **Enabled** lets you compare a light on and off while retaining its settings.

<div class="horizon-table" role="region" aria-label="Control table" tabindex="0">
<table>
<thead><tr><th scope="col">Control</th><th scope="col">How to use it</th></tr></thead>
<tbody>
<tr><td><strong>Move to camera</strong></td><td>Select a light, put the camera where you want the lamp and aim at the subject. Click once to copy the camera position and orientation. The local rotation offsets reset to zero. Move the camera away again to inspect the light.</td></tr>
<tr><td><strong>XYZ</strong></td><td>Edit the light’s world position numerically. This is useful for matching a placement or moving the light along a single axis.</td></tr>
<tr><td><strong>P / Y / R</strong></td><td>Adjust pitch, yaw and roll in degrees. Pitch tilts the spot, yaw turns it sideways and roll rotates it around its aim. Roll can be hard to see on a circular beam.</td></tr>
<tr><td><strong>Gizmos → Move / Rotate / Both</strong></td><td>Drag a colored world axis to translate the selected light, a square to move in a plane, or a ring to rotate it. <strong>Both</strong> shows the translation and rotation handles together. Hold <strong>Alt</strong> while dragging for finer control. Move the camera away from a newly created light to see its handles.</td></tr>
<tr><td><strong>Light shape</strong></td><td>Shows the spot cone or the omni’s radius as a wireframe. Its origin stays attached to the light as you change the camera angle.</td></tr>
<tr><td><strong>Keep gizmo visible with UI hidden</strong></td><td>Keeps the selected gizmo visible after F10. Useful for checking placement from another angle. Clear it for a clean capture.</td></tr>
</tbody>
</table>
</div>

<a id="exposure"></a>
## Balance the scene with exposure

The **EV** slider at the top changes exposure across the whole image. Its range is **−32 to +32 EV**, including values below the native photo-mode limit of −4. Hold **Alt** while dragging for small adjustments.

For a dark background with a lit subject, compose the shot and enable **Disable auto exposure**. Lower **EV** until the background looks right, then adjust the key light’s **Intensity** to expose the face. This order makes it easier to see which adjustment affects the background and which affects the subject.

Uncheck **Disable auto exposure** to resume automatic metering. Click **Restore** to release the manual EV override as well. Your placed lights stay available while you compare the exposures.

<a id="settings"></a>
## Light settings at a glance

<div class="horizon-table" role="region" aria-label="Setting table" tabindex="0">
<table>
<thead><tr><th scope="col">Setting</th><th scope="col">What to look for in the image</th></tr></thead>
<tbody>
<tr><td><strong>Intensity</strong></td><td>Changes the output of the selected light. Use <strong>Ctrl+click</strong> on the numeric drag field to enter a precise value. Decimal values use a point.</td></tr>
<tr><td><strong>RGB color</strong></td><td>Each channel ranges from 0 to 1. For a warmer white, keep red high and lower blue slightly. After editing the color, select a second spot or omni and click <strong>Apply previous RGB</strong>. The next color edit becomes the new remembered RGB.</td></tr>
<tr><td><strong>Cone angle / Hotspot angle</strong></td><td>The cone sets the full outer opening of a spot. The hotspot defines its inner bright region. Keep the hotspot smaller than the cone. Compare on a wall to see the transition clearly.</td></tr>
<tr><td><strong>Near range / Far range</strong></td><td>Set the working distance of a spot. If the beam points at the subject but the surface stays dark, check that the subject falls within range.</td></tr>
<tr><td><strong>Radius</strong></td><td>Sets the reach of an omni. Put it close to a surface and toggle <strong>Enabled</strong> to judge its contribution.</td></tr>
<tr><td><strong>Volume amount / Volume samples</strong></td><td>Adjust the volumetric contribution and sampling. A beam can be subtle in clear air even when its light is visible on the ground. <strong>Directionality</strong> and <strong>Camera depth bias</strong> give further control over the volume.</td></tr>
</tbody>
</table>
</div>

### Advanced controls

**Advanced** contains emitter **Dimensions**, **Diffusion**, rendering switches and fade ranges. **Dimensions** changes the emitter size. Use **Cone angle** to change the beam opening and **Far range** to change its reach. If a light fades as you move the camera, inspect **Near fade range** and **Distance fade range**. These are separate from the spot’s physical **Near range / Far range**.

**Near fade range should normally be 0 / 0 for photography.** Nonzero values can fade out the entire light as the camera approaches, even with Shadows disabled. From **0.49**, new spots and omnis use **0 / 0** in both games. Duplicating a light preserves its edited fade settings; check the values on older or duplicated lights.

**Advanced shadows** exposes **Shadow map resolution**, **Filter size**, **Filter samples** and **Shadow depth bias**, along with distance and size thresholds. **Shadow map resolution** is a dropdown in 0.49, with **64, 128, 256, 512, 1024, 2048, 4096 and 8192**. Higher resolutions can improve shadow detail but use more graphics resources; choose the lowest value that gives the result you need. The new 8192 option still needs in-game validation. For a rough shadow edge, hold the camera still, enable **Shadows** and compare one setting at a time. For speckling or a shadow that seems detached from a surface, make small bias adjustments and check the contact point.

**Advanced spot** adds depth fade, far-range override, shadow near plane and caustics controls. **Advanced omni** includes shadow cone and hotspot angles, shadow near plane and a volume cone multiplier. Available fields depend on the selected light and game. Their visible effect can depend on the scene and rendering mode. Duplicate a light before experimenting and disable one copy while comparing.

### Shadow near plane is a different control

**Advanced spot → Shadow near plane** defaults to **1.350** for new spots. It controls the near clipping plane used for the shadow projection. It is **not** the camera-proximity fade. Keep these two settings distinct:

<div class="horizon-table" role="region" aria-label="Location table" tabindex="0">
<table>
<thead><tr><th scope="col">Location</th><th scope="col">Setting</th><th scope="col">Default for a new light</th></tr></thead>
<tbody>
<tr><td>Advanced</td><td>Near fade range</td><td><strong>0 / 0</strong> for spots and omnis in 0.49</td></tr>
<tr><td>Advanced spot</td><td>Shadow near plane</td><td><strong>1.350</strong> for spots</td></tr>
</tbody>
</table>
</div>

The shadow near plane may need adjustment for very close light placements. Test it with Shadows enabled and inspect both self-shadowing and the projected silhouette.

From **0.48**, tool-created lights include dynamic objects such as Aloy in their shadow maps, instead of inheriting a static-only shadow-cache mode from a scene light. This restored Aloy’s projected shadow in the tested HFW scene. It does not guarantee that every camera-dependent shadow fade is resolved: distance and screen-size thresholds remain relevant, and the separate long-distance attenuation report is still under investigation.

<a id="poses"></a>
## Pose the body and face

Body and face editing are available **only while native photo mode is active**. Outside it, the panel displays **only available when in photo mode**. Keep the game focused while editing.

### Select and manipulate a bone

1. Open **Poses → Body**, enable **Enable pose edits**, and turn on **Bones and gizmo**.
2. Select a joint in the tree or click its node on Aloy. **Find bone** filters the tree while keeping the ancestors visible. Drag the tree's right edge to widen it, or enable **Full-width bone tree**.
3. Choose **Move**, **Rotate**, or **Both**. Both displays translation handles and rotation rings together. Hovering a rotation ring highlights it; hold **Alt** while dragging for finer control.

<div class="horizon-table" role="region" aria-label="Handle or field table" tabindex="0">
<table>
<thead><tr><th scope="col">Handle or field</th><th scope="col">Effect</th></tr></thead>
<tbody>
<tr><td>X / Y / Z arrows</td><td>Move along the selected bone&#x27;s local axes. The arrows follow its orientation, rather than staying aligned with the map.</td></tr>
<tr><td>XY / YZ / ZX squares</td><td>Move within the selected two-axis plane. A nearly edge-on handle may be hidden because it cannot be dragged reliably from that view.</td></tr>
<tr><td>Colored rings</td><td>Rotate around the selected bone&#x27;s local axes. Children follow the rotation.</td></tr>
<tr><td>Position offset X / Y / Z (m)</td><td>Enter translation offsets for any bone. These stored values use the parent&#x27;s coordinate system, not absolute map coordinates.</td></tr>
<tr><td>Rotation offset (degrees)</td><td>Enter rotation offsets using the parent&#x27;s axes. The numeric components therefore need not correspond one-to-one to the bone-local gizmo rings.</td></tr>
</tbody>
</table>
</div>

The tool converts gizmo movements into the stored offsets. During a translation drag, the chosen axes stay fixed until release; the next drag starts from the bone's current orientation. Select **rootBone** to move or rotate the entire pose. Root XYZ, rotation and reset were validated with animations active in both games in 0.51.

**Keep gizmo visible with UI hidden** lets you manipulate bones after hiding the panel with **F10**. Camera keyboard/mouse controls remain available outside a gizmo drag, including Otis's **Insert** toggle. Clear this option before capturing a clean image. Projection uses the final camera FOV, including the gameplay FOV adjustment, and the viewport aspect ratio.

### Hands, feet and IK

Moving a **wrist or foot in XYZ** uses inverse kinematics (IK): the arm or leg bends to reach the target while preserving segment lengths. Targets beyond reach are clamped. Moving an **elbow or knee in XYZ** turns the upper segment to reposition that joint without stretching it. This can rotate the upper arm or thigh; it is different from rotating the elbow or knee in place.

To bring an already positioned forearm toward the body:

1. Select the wrist and position the hand with XYZ or the Move gizmo.
2. Select the elbow (`L_Arm_sjnt_1` or `R_Arm_sjnt_1`).
3. Use a rotation ring to bend the forearm inward. In **0.69**, manual elbow rotation is applied after hand IK, so it does not require resetting the hand's XYZ edits. The hand follows the forearm and is allowed to leave the previous IK endpoint.
4. **Reset selected** on the elbow removes its manual edits while retaining the wrist's XYZ values.

The 0.69 elbow/hand combination has passed automated tests; visual validation of this new behavior in both games is still pending. It is not a fixed-hand IK lock: freely bending the elbow while keeping the shoulder, segment lengths and hand endpoint all fixed would overconstrain the arm.

<a id="bone-colors"></a>
### Bone colors and resets

<div class="horizon-table" role="region" aria-label="Color table" tabindex="0">
<table>
<thead><tr><th scope="col">Color</th><th scope="col">Meaning</th></tr></thead>
<tbody>
<tr><td>White</td><td>No detected body edit on this bone.</td></tr>
<tr><td>Green</td><td>The bone has an edit, or its local transform was changed by the loaded pose or IK.</td></tr>
<tr><td>Yellow selection marker</td><td>The currently selected joint; separate from its edited/unchanged state.</td></tr>
</tbody>
</table>
</div>

An IK hand movement can make the shoulder and elbow green even if their numeric rotation fields remain zero: the solver changed those joints to position the hand. A bone returns to white after resetting or manually restoring its values **provided no other active edit still changes it**.

**Reset selected** clears the selected bone's translation and rotation offsets. On rootBone it clears root movement and rotation while retaining other bones' edits. **Reset all** in Body clears body edits and any loaded body snapshot. Use **Reset face** separately for facial controls. Save your pose before leaving photo mode if you want to reuse it.

In **HZDR**, use **Bypass Look At requirement** if body editing does not update with the native camera’s Toggle Look At disabled or unavailable. This control bypasses the body-update requirement without moving the camera. HFW does not need this checkbox.

### Native poses and animation playback

Under **Native poses and playback**, choose a named pose and use the time slider to select a frame. **Play**, **Reset time**, speed and **Ping-pong** control playback. Native pose names use a fixed English list in both games, independently of the game’s language.

**Combat animations** provides a searchable list of available clips, including melee attacks and bow aiming. Select a clip, scrub **Clip time**, or use **Play**, **Loop** and speed. Bone offsets stay applied over the animation. **Use game pose** releases the combat animation override and requests restoration of the original weapon state.

**Weapon limitation:** entering photo mode with the relevant weapon already held gives the most reliable results. Starting without a weapon and selecting a combat clip can still produce incorrect weapon attachment, bow-string tension or arrow placement. This remains unfinished in both games; do not assume that a visible weapon is correctly attached throughout every animation.

<a id="face"></a>
### Facial controls

Open **Poses → Face** and enable **Enable facial edits**. Open the sections you need; several can stay expanded together. The grouped controls operate the facial rig without requiring you to edit its 178 channels individually.

<div class="horizon-table" role="region" aria-label="Collapsible section table" tabindex="0">
<table>
<thead><tr><th scope="col">Collapsible section</th><th scope="col">Typical adjustments</th></tr></thead>
<tbody>
<tr><td>Eyes</td><td>Gaze, eyelids, squint, eye widening and pupil controls.</td></tr>
<tr><td>Brows</td><td>Brow shapes and expressions, with left/right controls where available.</td></tr>
<tr><td>Mouth</td><td>Jaw and lip controls for opening the mouth and shaping expressions.</td></tr>
<tr><td>Cheeks / Nose / Tongue</td><td>Additional expression details, grouped by facial region.</td></tr>
<tr><td>Advanced channels</td><td>Individual native channels, with <strong>Find channel</strong> and per-channel Reset.</td></tr>
</tbody>
</table>
</div>

Sliders range from **−1 to 2**. Start with small changes and hold **Alt** for fine adjustment. Values above 1 exaggerate a control; extreme values can produce unnatural shapes. Negative values on a directional grouped control activate its opposite channel when one exists. **Advanced channels** exposes raw negative channel values; a negative grouped value is not universally the mathematical opposite of its positive expression.

**Left and right refer to Aloy's sides**, not the sides of the screen. Paired controls offer side-specific adjustments. In **Eyes**, **Link eyes** is enabled by default: leave it on for coordinated changes, or turn it off to expose separate left/right controls, for example to close one eyelid. In other paired categories, combined and side-specific controls are available.

**Head rotation** in Face edits `C_Head_sjnt_0` with pitch/yaw/roll rotation offsets. Enable **Enable body pose edits** in that section to apply it. It uses the same head edit as the Body tab. **Reset head** clears head rotation only; **Reset face** clears facial channel overrides and does not reset the head's body rotation.

Each facial **Reset** releases the affected channel overrides back to the game's current expression; it does not necessarily create a neutral face. **Reset face** releases all facial channel edits. If evaluation pauses, the panel retains the values and shows **Edits retained; waiting for game update**. Return focus to the game to resume updates.

Leaving native photo mode automatically resets pose-editor overrides, including body, face and animation playback. It does not clear your placed lights or restore exposure. Save a pose before leaving if you want to reuse it.

<a id="save-poses"></a>
## Save and load a pose

1. In **Poses**, open **Save / Load pose** after the rig is ready.
2. Enter a **Pose name**, then click **Save pose**. Confirm **Replace** only when you intend to overwrite an existing file.
3. To reuse it, click **Refresh files**, select the saved pose and click **Load pose**.

Files are stored beside the tool’s overlay DLL, normally in the same extracted folder as the launcher:

```text
Horizon Light Studio and Poses/
  HorizonLightStudio.exe
  HorizonLightOverlay.dll
  HorizonLightsRuntime.dll
  poses/
    HFW/
    HZDR/
```

The folders are created automatically when a valid pose is saved. The tool folder must be writable. When moving to a new release folder, copy your **poses** folder too. Since 0.47, paths and pose names support Unicode, including Chinese characters, regardless of Windows language. Windows filename restrictions still apply; names cannot contain characters such as `/`, `\`, `:` or `*`.

A pose file stores the captured body pose, root position offset and available facial values. Loading applies a static snapshot at Aloy’s current location; it does not resume the source animation. Saves are separated by game and do not store the lighting setup, camera, equipment or bow-string tension.

If the saved-pose list is empty, check the folder path displayed in the panel and click **Refresh files**. If Save reports that pose data is not ready, return focus to the game, enter photo mode and wait for the live rig to be available before saving again.

<a id="finish"></a>
## Finish a scene or troubleshoot a shot

- **Remove one light:** select it by name and click **Delete**. To remove every Light Studio light and its gizmo, click **Clear all lights**. Click **Restore** separately to return exposure control to the game.
- **The panel is visible but the controls are grey:** enter native photo mode, focus the game window and wait for **Ready**. Check the game build against the table above.
- **I lost a spot:** select its name, aim the camera at a nearby surface and click **Move to camera**. Back away to inspect the cone, or toggle **Enabled** to compare the surface lighting.
- **The wireframe appears in my screenshot:** open the panel, clear **Keep gizmo visible with UI hidden**, then hide the panel with **F10**.
- **I want to compare two setups:** duplicate the light, give each copy a descriptive name and enable one at a time. Light Studio and Poses 0.51 has no per-slider undo.

Thanks to Horacelin for the banner shot! 
