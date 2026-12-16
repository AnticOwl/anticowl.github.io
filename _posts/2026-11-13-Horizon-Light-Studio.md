---
layout: post
title: "Horizon Light Studio and Poses"
date: 2026-11-27 00:00:00 +0100
image: HLS_POST.jpg
permalink: /horizon-light-studio/
tags: Screenshooting
---

Horizon Light Studio and Poses **0.77** adds a lighting and posing studio to both Horizon games. Place spotlights and omnidirectional lights, move back to frame the portrait, and leave each light exactly where you put it. Pose the body and face, set the exposure and control the sun and moon. In Forbidden West you can also pose any character, inside or outside photo mode.

This guide was updated on **16 December 2026** for the 0.77 prototype.

### New in 0.77

- **Zero Dawn Remastered catches up:** the **Directional light** tab now works there too. Turn the sun and moon, change their color and make their shadows sharper. See [Sun and moon](#sun).
- **Hero lights and texture detail** are now in the **Misc** tab of both games. See [Hero lights and textures](#misc).

### New in 0.75 and 0.76

- **Pose any character** in Forbidden West, not only Aloy, and up to 16 at once. Their weapons move with them. See [Choose a character](#characters) and [Pose a group](#group).
- **Pose outside photo mode** in Forbidden West, and freeze the characters around you.
- **Directional light** tab for the sun and moon, with sharper and longer shadows.
- **Misc** tab with exposure, hero lights and texture detail.
- **Simpler panel:** one list for all lights, move and rotate handles shown together, and a bone tree that starts fully open.
- **Better posing:** after you move a hand or foot, its rings turn it the way they show. You can also reset a bone together with everything below it.
- **Changed:** **F10** now hides the gizmos and bones together with the panel, so there is nothing to switch off before a screenshot.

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

### What works where

<div class="horizon-table" role="region" aria-label="Features per game table" tabindex="0">
<table>
<thead><tr><th scope="col">Feature</th><th scope="col">Zero Dawn Remastered</th><th scope="col">Forbidden West</th></tr></thead>
<tbody>
<tr><td>Lights</td><td>Photo mode</td><td>Photo mode</td></tr>
<tr><td>Exposure</td><td>Photo mode</td><td>Photo mode</td></tr>
<tr><td>Poses and face</td><td>Aloy, in photo mode</td><td>Any character, inside and outside photo mode</td></tr>
<tr><td>Sun and moon</td><td>Inside and outside photo mode</td><td>Inside and outside photo mode</td></tr>
<tr><td>Hero lights and texture detail</td><td>Inside and outside photo mode</td><td>Inside and outside photo mode</td></tr>
</tbody>
</table>
</div>

**Prototype note:** this tool is still in development. The sun, moon, shadow, hero light and texture options have been tested in both games.

**Start:** [Set up the tool](#setup) · [Controls](#controls)

**Light:** [Your first portrait](#portrait) · [Position a light](#position) · [Exposure](#exposure) · [Light settings](#settings) · [Sun and moon](#sun) · [Hero lights and textures](#misc)

**Pose:** [Choose a character](#characters) · [Pose a group](#group) · [Body](#poses) · [Hands and feet](#ik) · [Bone colors and resets](#bone-colors) · [Animations](#animations) · [Face](#face) · [Save and load](#save-poses)

**Help:** [Finish or troubleshoot](#finish) · [Credits](#credits)

<a id="setup"></a>
## Set up the tool

**Download the tool [HERE](https://anticowl.github.io/files/Horizon_LightStudio_and_Poses_0.77.zip)**

1. Extract the **Horizon Light Studio and Poses 0.77** archive to a folder of your choice. Keep `HorizonLightStudio.exe`, `HorizonLightOverlay.dll` and `HorizonLightsRuntime.dll` together. If you have saved poses, copy your old **poses** folder into it.
2. Start the game and load a save. If an earlier version of Light Studio is already loaded, restart the game first.
3. Enter photo mode. You can skip this step if you only want to change the sun and moon, or to pose in Forbidden West.
4. Run `HorizonLightStudio.exe` and return to the game window. The panel appears. Its header shows the game and the tool version.
5. To use lights, open the **Lights** tab and look for **Ready** at the bottom. If the panel is waiting for a camera update, give the game focus and move the photo-mode camera slightly.

If you use the HFW Directional Light ReShade addon in Forbidden West, remove it first. The **Directional light** tab replaces it, and neither that tab nor the hero light and texture options in **Misc** work while the addon is loaded.

<a id="controls"></a>
### Controls

<div class="horizon-table" role="region" aria-label="Controls table" tabindex="0">
<table>
<thead><tr><th scope="col">Input</th><th scope="col">What it does</th></tr></thead>
<tbody>
<tr><td><strong>F10</strong></td><td>Shows or hides the panel, the gizmos and the bones.</td></tr>
<tr><td><strong>Alt</strong> + drag</td><td>Fine adjustment of sliders, number fields and gizmos.</td></tr>
<tr><td><strong>Ctrl</strong> + click</td><td>Lets you type an exact number in a field.</td></tr>
<tr><td><strong>Esc</strong></td><td>Cancels <strong>Pick in scene</strong>.</td></tr>
<tr><td><strong>Insert</strong></td><td>Always reaches external camera tools.</td></tr>
</tbody>
</table>
</div>

Drag the title bar to move the panel and its borders to resize it. Open **Interface** to set **Text size** from 100% to 200%. Hover over a **(?)** for a short explanation of that control.

The game's own photo-mode camera is enough. If you use Frans Bouma’s camera tools, you can keep using them to frame the shot. While the panel is open, it receives the mouse; hide it with **F10** to move the camera again.

<a id="portrait"></a>
## Light your first portrait

1. **Choose the lighting angle.** Move the photo-mode camera slightly above and to one side of Aloy. Aim at her cheek. This is where the lamp will stand.
2. **Create the key light.** Click **+ Spot**. The spot starts at the camera and points along its view. Rename it `Key` in **Light settings** so it is easy to pick out later.
3. **Move back to your shooting position.** The spot stays in the scene. Toggle **Enabled** off and on to see exactly what it adds. If the face is dark in both views, check the aim and **Far range** before increasing **Intensity**.
4. **Shape the beam.** Adjust **Cone angle (deg)** until the beam covers the face. Adjust **Hotspot angle (deg)** to change how much of that beam forms the bright central region. Switch on **Shadows** beside **Intensity** and inspect the nose and jaw.
5. **Add fill if needed.** Move near the shadow side of the face and click **+ Omni**. An omni spreads light in every direction. Set **Radius** large enough to reach the face, then bring up **Intensity** until the shadow retains the detail you want.
6. **Take the shot.** Return to your composition and press **F10**. This hides the panel and the gizmos; your lights stay enabled. Use the game’s photo-mode control to hide its own HUD separately.

<a id="position"></a>
## Select, move and aim a light

Use the list beside **+ Spot** and **+ Omni** to select an existing light. It contains both types, with **(Spot)** or **(Omni)** behind the name and **[Off]** in front of a disabled light. The **Name** field identifies the light currently being edited. You can create up to **32 lights**. **Duplicate** creates a copy you can reposition. **Enabled** lets you compare a light on and off while retaining its settings.

<div class="horizon-table" role="region" aria-label="Control table" tabindex="0">
<table>
<thead><tr><th scope="col">Control</th><th scope="col">How to use it</th></tr></thead>
<tbody>
<tr><td><strong>Move to camera</strong></td><td>Select a light, put the camera where you want the lamp and aim at the subject. Click once to copy the camera position and orientation. The local rotation offsets reset to zero. Move the camera away again to inspect the light.</td></tr>
<tr><td><strong>XYZ</strong></td><td>Edit the light’s world position numerically. This is useful for matching a placement or moving the light along a single axis.</td></tr>
<tr><td><strong>P / Y / R</strong></td><td>Adjust pitch, yaw and roll in degrees. Pitch tilts the spot, yaw turns it sideways and roll rotates it around its aim. Roll can be hard to see on a circular beam.</td></tr>
<tr><td><strong>Gizmos</strong></td><td>Drag a colored arrow to move the selected light along a world axis, a square to move in a plane, or a ring to rotate it. All handles are shown together. Hold <strong>Alt</strong> while dragging for finer control. Move the camera away from a newly created light to see its handles.</td></tr>
<tr><td><strong>Light shape</strong></td><td>Shows the spot cone or the omni’s radius as a wireframe. Its origin stays attached to the light as you change the camera angle.</td></tr>
</tbody>
</table>
</div>

<a id="exposure"></a>
## Balance the scene with exposure

Open the **Misc** tab. The **EV** slider changes exposure across the whole image while you are in photo mode. Its range is **−32 to +32 EV**, including values below the native photo-mode limit of −4. Hold **Alt** while dragging for small adjustments.

For a dark background with a lit subject, compose the shot and enable **Disable auto exposure**. Lower **EV** until the background looks right, then return to **Lights** and adjust the key light’s **Intensity** to expose the face. This order makes it easier to see which adjustment affects the background and which affects the subject.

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

**Near fade range should normally be 0 / 0 for photography.** Other values can fade out the whole light as the camera approaches, even with Shadows disabled. New lights start at **0 / 0**. A duplicated light keeps the values of the original.

**Advanced shadows** exposes **Shadow map resolution**, **Filter size**, **Filter samples** and **Shadow depth bias**, along with distance and size thresholds. **Shadow map resolution** is a dropdown with **64, 128, 256, 512, 1024, 2048, 4096 and 8192**. Higher resolutions can improve shadow detail but use more graphics resources; choose the lowest value that gives the result you need. For a rough shadow edge, hold the camera still, enable **Shadows** and compare one setting at a time. For speckling or a shadow that seems detached from a surface, make small bias adjustments and check the contact point.

**Advanced spot** adds depth fade, far-range override, shadow near plane and caustics controls. **Advanced omni** includes shadow cone and hotspot angles, shadow near plane and a volume cone multiplier. Available fields depend on the selected light and game. Their visible effect can depend on the scene and rendering mode. Duplicate a light before experimenting and disable one copy while comparing.

### Shadow near plane is a different control

**Advanced spot → Shadow near plane** defaults to **1.350** for new spots. It controls the near clipping plane used for the shadow projection. It is **not** the camera-proximity fade. Keep these two settings distinct:

<div class="horizon-table" role="region" aria-label="Location table" tabindex="0">
<table>
<thead><tr><th scope="col">Location</th><th scope="col">Setting</th><th scope="col">Default for a new light</th></tr></thead>
<tbody>
<tr><td>Advanced</td><td>Near fade range</td><td><strong>0 / 0</strong> for spots and omnis</td></tr>
<tr><td>Advanced spot</td><td>Shadow near plane</td><td><strong>1.350</strong> for spots</td></tr>
</tbody>
</table>
</div>

The shadow near plane may need adjustment for very close light placements. Test it with Shadows enabled and inspect both self-shadowing and the projected silhouette.

Lights you create also cast shadows of moving characters such as Aloy. If a shadow still disappears when the camera is far away, check the distance and size thresholds in **Advanced shadows**.

<a id="sun"></a>
## Control the sun and moon

The **Directional light** tab changes the game's own sun and moon. It works in both games, inside and outside photo mode.

### Change the light

1. Open **Directional light** and select the sun or moon under **Directional lights**. The light that is currently lit is selected by default.
2. Tick **Override** for the group you want to change. It starts from the game's current values, so nothing jumps.
3. Adjust the values. Untick **Override** to give that group back to the game.

<div class="horizon-table" role="region" aria-label="Directional light table" tabindex="0">
<table>
<thead><tr><th scope="col">Group</th><th scope="col">What it changes</th></tr></thead>
<tbody>
<tr><td><strong>Angles</strong></td><td><strong>Horizontal angle</strong> turns the light around the scene. <strong>Vertical angle</strong> sets its height above the horizon. The sky follows.</td></tr>
<tr><td><strong>Color and intensity</strong></td><td>The color and strength of the light. Color values above 1 are normal here, for example at sunset.</td></tr>
<tr><td><strong>Shape</strong></td><td><strong>Light dimensions</strong> sets the size of the light source, which changes how soft the shadows are. <strong>Diffusion effect</strong> is also here.</td></tr>
<tr><td><strong>Volumetrics</strong></td><td>The amount, sampling and direction of the light visible in the air.</td></tr>
<tr><td><strong>Shadows</strong></td><td>Switches <strong>Cast shadows</strong> and <strong>Contact shadows</strong>, and opens the detailed settings of each shadow cascade.</td></tr>
</tbody>
</table>
</div>

**For a portrait:** override **Angles** first and turn the sun until the shadow of the nose falls where you want it. Then use your own spots and omnis for the key and fill.

### Sharper shadows

These settings apply to both the sun and moon:

- **High resolution shadow maps** doubles the shadow resolution. It uses a few hundred MB of extra video memory.
- **Sharp shadow distance** keeps shadows sharp further from the camera, from 1x to 4x. With high resolution shadow maps on, 2x keeps the game's sharpness at twice the distance. Higher values reach further but look less sharp. It does not apply to a light whose **Shadows** are set to **Override**.
- **Far shadow detail** gives distant objects, such as tree canopies, a detailed shadow. It can cost performance in dense areas.

**Switch all overrides off** gives every light and shadow setting on this tab back to the game. These settings are not saved, and they stay active when you leave photo mode.

<a id="misc"></a>
## Hero lights and textures

The **Misc** tab has two more options below the exposure:

- **Hero lights on:** the game keeps spot lights around Aloy that move with her. Untick this to remove them, so that only the sun, the scene and your own lights shape her face.
- **More detailed textures further away:** uses the sharpest textures on distant ground and rocks. It can cause shimmering when the camera moves, so compare it on and off for your shot.

Both work outside photo mode too, stay active when you leave it and are not saved. **Switch all overrides off** does not change them.

<a id="characters"></a>
## Choose a character to pose

**In Zero Dawn Remastered**, you can pose Aloy, and only while photo mode is active. Outside it, the panel displays **only available when in photo mode**. You can skip to [Pose the body and face](#poses).

**In Forbidden West**, you can pose any character, inside or outside photo mode. Nobody is selected at first, so you also pick Aloy yourself:

1. Open **Poses** and click **Pick in scene**.
2. Move the mouse over a character. Its skeleton lights up and its name appears beside the cursor. Click to start posing it, or press **Esc** to cancel. If the game has no name for someone, you see **Unnamed character**.
3. The character freezes. Its animation, movement and facial expressions stop until you release it.
4. Pick more characters in the same way, up to **16**. Use the list to switch between the ones you are posing. Characters with the same name get a number, such as **Rebel Soldier (2)**.

The weapons a character carries move along with the pose, also in photo mode. Picking works on other things with bones too, such as machines, animals, doors and weapons.

<div class="horizon-table" role="region" aria-label="Character control table" tabindex="0">
<table>
<thead><tr><th scope="col">Control</th><th scope="col">What it does</th></tr></thead>
<tbody>
<tr><td><strong>Release</strong></td><td>Stops posing the selected character. The game takes over again.</td></tr>
<tr><td><strong>Release All</strong></td><td>Does the same for every posed character, after asking for confirmation. Poses you have not saved are lost.</td></tr>
<tr><td><strong>Freeze everybody</strong></td><td>Outside photo mode, also stops the characters you are not posing, including Aloy.</td></tr>
</tbody>
</table>
</div>

**Inside or outside photo mode?** A pose you start **outside** photo mode stays when you enter or leave it, until you release the character. A pose you start **inside** photo mode is released when you leave.

<a id="group"></a>
### Walkthrough: pose a group

1. **Stop the scene.** Outside photo mode, find your characters and tick **Freeze everybody** so that nobody walks away.
2. **Pick the first character** with **Pick in scene**. Choose a starting point under **Native poses and playback**, or keep the pose they were frozen in.
3. **Place them.** Select **rootBone** and drag the arrows to move the character, or the rings to turn them.
4. **Refine the pose.** Adjust the head, arms and hands, then open the **Face** tab for the expression and the direction of the eyes.
5. **Repeat** for the others, and for Aloy if she is in the shot. Use the list to go back to someone you already posed.
6. **Save the poses you want to keep** with **Save / Load pose**. The tool does not save the scene as a whole.
7. **Enter photo mode** to frame and light the group. The poses stay because you started them outside photo mode.
8. **When you are done**, click **Release All** and untick **Freeze everybody**.

<a id="poses"></a>
## Pose the body and face

In Forbidden West, [choose a character](#characters) first. Keep the game focused while editing. Your edits are applied on top of the current pose or animation.

### Select and manipulate a bone

1. Open **Poses → Body** and keep **Bones and gizmo** ticked.
2. Select a bone in the tree or click its joint on the character. **Find bone** filters the tree while keeping the parent bones visible.
3. Drag the arrows and squares to move the bone, or the rings to rotate it. Hold **Alt** while dragging for finer control.
4. For exact values, use the fields below the tree. **Parent** selects the bone above the current one.

<div class="horizon-table" role="region" aria-label="Handle or field table" tabindex="0">
<table>
<thead><tr><th scope="col">Handle or field</th><th scope="col">Effect</th></tr></thead>
<tbody>
<tr><td>X / Y / Z arrows</td><td>Move along the selected bone&#x27;s local axes. The arrows follow its orientation, rather than staying aligned with the map.</td></tr>
<tr><td>XY / YZ / ZX squares</td><td>Move within the selected two-axis plane. A nearly edge-on handle may be hidden because it cannot be dragged reliably from that view.</td></tr>
<tr><td>Colored rings</td><td>Rotate around the selected bone&#x27;s local axes.</td></tr>
<tr><td>Position (X, Y, Z)</td><td>Enter translation offsets in meters for any bone. These stored values use the parent&#x27;s coordinate system, not absolute map coordinates.</td></tr>
<tr><td>Rotation around X / Y / Z</td><td>Enter rotation offsets in degrees using the parent&#x27;s axes. Dragging one ring can therefore change more than one number.</td></tr>
</tbody>
</table>
</div>

Children follow their parent. Select **rootBone** to move or rotate the entire pose.

The bones and gizmo are visible only while the panel is. Press **F10** to hide everything and move the camera, then press it again to continue. In Forbidden West they follow the FOV setting of the game.

<a id="ik"></a>
### Hands, feet and IK

**Moving a wrist or foot** uses inverse kinematics (IK): the arm or leg bends to reach the new spot and keeps its length. If the spot is too far away, the limb stops at full reach. **Moving an elbow or knee** turns the upper arm or thigh without stretching it.

The hand or foot keeps its own direction while the limb bends. Turn it afterwards with its rings.

To bend the forearm of a hand you already placed:

1. Select the wrist and position the hand with XYZ or the arrows.
2. Select the elbow (`L_Arm_sjnt_1` or `R_Arm_sjnt_1`).
3. Use a rotation ring to bend the forearm inward. You do not need to reset the hand first. The hand follows the forearm, so it leaves the spot where you placed it.
4. **Reset current bone** on the elbow removes its manual edits while retaining the wrist's XYZ values.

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

Moving a hand can also make the shoulder and elbow green, because they bend to reach the spot. They turn white again when you reset the hand.

<div class="horizon-table" role="region" aria-label="Reset table" tabindex="0">
<table>
<thead><tr><th scope="col">Button</th><th scope="col">What it clears</th></tr></thead>
<tbody>
<tr><td><strong>Reset current bone</strong></td><td>The position and rotation of the selected bone. On <strong>rootBone</strong>, only the movement and rotation of the whole body.</td></tr>
<tr><td><strong>Reset current bone and children</strong></td><td>The selected bone and every bone below it in the tree, for example a whole arm from the shoulder down.</td></tr>
<tr><td><strong>Reset all</strong></td><td>All body edits and a loaded pose. Facial edits stay.</td></tr>
<tr><td><strong>Reset face</strong></td><td>All facial edits, in the <strong>Face</strong> tab. The head rotation stays.</td></tr>
</tbody>
</table>
</div>

Save your pose before you release the character or leave photo mode if you want to reuse it.

<div class="horizon-table" role="region" aria-label="Zero Dawn controls table" tabindex="0">
<table>
<thead><tr><th scope="col">Zero Dawn Remastered only</th><th scope="col">What it does</th></tr></thead>
<tbody>
<tr><td><strong>Bypass Look At requirement</strong></td><td>Keeps the body updating while photo mode is paused. Leave it on if your edits do not show.</td></tr>
<tr><td><strong>Bow follows left hand</strong></td><td>Moves the bow with the left hand.</td></tr>
<tr><td><strong>Link right hand</strong></td><td>Keeps the right hand on the bow grip. Turn it off to pose the right arm on its own.</td></tr>
</tbody>
</table>
</div>

<a id="animations"></a>
### Native poses and animation playback

Under **Native poses and playback**, choose a named pose and use the time slider to select a frame. **Play**, **Reset time**, speed and **Ping-pong** control playback. Native pose names use a fixed English list in both games, independently of the game’s language.

**Combat animations** has a searchable list of available clips, including melee attacks and bow aiming. Select a clip, scrub **Clip time**, or use **Play**, **Loop** and speed. Bone offsets stay applied over the animation. **Use game pose** stops the animation and, for Aloy, gives her the original weapon back.

**For Aloy with a weapon:** draw the weapon you want *before* you enter photo mode. If you enter without one and then choose a combat animation, the weapon, bowstring or arrow can be out of place. This is still unfinished in both games.

**Other characters in Forbidden West:** both lists also work for other people. They use Aloy’s animations, adjusted to the length of the character’s bones. Weapons are switched only for Aloy, in photo mode. Animals and machines do not have these lists, but you can pose their bones by hand.

<a id="face"></a>
### Facial controls

Open **Poses → Face**. Open the sections you need; several can stay expanded together. Each slider moves a group of facial muscles together, so you rarely need the individual channels.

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

Sliders range from **−1 to 2**. Start with small changes and hold **Alt** for fine adjustment. Values above 1 exaggerate the expression and can look unnatural. On many sliders, a negative value gives the opposite movement, such as looking the other way.

**Left and right refer to the character's sides**, not the sides of the screen. Paired controls offer side-specific adjustments. In **Eyes**, **Link eyes** is enabled by default: leave it on for coordinated changes, or turn it off to expose separate left/right controls, for example to close one eyelid. In other paired categories, combined and side-specific controls are available.

**Head rotation** turns the head, the same as selecting the head bone in the **Body** tab. **Reset head** clears only that rotation.

A **Reset** gives that part of the face back to the game's current expression, which is not always neutral. If you see **Edits retained; waiting for game update**, your edits are safe; click the game window to continue.

In Zero Dawn Remastered, leaving photo mode resets the body, face and animation playback. In Forbidden West, it releases only the characters you started posing in photo mode. Your placed lights and exposure stay as they are in both games. Save a pose before leaving if you want to reuse it.

<a id="save-poses"></a>
## Save and load a pose

1. In **Poses**, open **Save / Load pose**. In Forbidden West, choose a character first; the pose is saved from and loaded onto the selected character.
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

The folders are created automatically when a valid pose is saved. The tool folder must be writable. When moving to a new release folder, copy your **poses** folder too. Pose names can contain any language, including Chinese. They cannot contain characters that Windows does not allow in file names, such as `/`, `\`, `:` or `*`.

A pose file stores the body, the face and the **rootBone** offset. Loading gives you a still pose at the character’s current place, which you can edit further. It does not store lights, camera, outfit, weapons or the animation it came from. Poses cannot be shared between the two games.

In Forbidden West you can load a pose onto another person. The tool adjusts it to their build and skips facial controls they do not have. A pose of an animal or machine fits only the same kind of skeleton.

If the saved-pose list is empty, check the folder path displayed in the panel and click **Refresh files**. If the panel asks you to wait for the live body pose, click the game window and wait until the **Body** tab shows **Live** before saving again. In Zero Dawn Remastered, photo mode must be active.

<a id="finish"></a>
## Finish a scene or troubleshoot a shot

- **Remove one light:** select it by name and click **Delete**. To remove every Light Studio light and its gizmo, click **Clear all lights**. Click **Restore** in **Misc** to return exposure control to the game.
- **Return the sun and moon to the game:** click **Switch all overrides off** in **Directional light**.
- **The weapon of a character stays behind:** this was fixed in 0.76. Check the version in the panel header, and restart the game if it shows an older one.
- **A character is called Unnamed character:** the game has no name for them. You can pose them as usual.
- **The light controls are grey:** enter native photo mode, focus the game window and wait for **Ready**. Check the game build against the table above.
- **I lost a spot:** select its name, aim the camera at a nearby surface and click **Move to camera**. Back away to inspect the cone, or toggle **Enabled** to compare the surface lighting.
- **The wireframe or bones appear in my screenshot:** press **F10** to hide the panel. The gizmos and bones disappear with it.
- **A character will not move anymore:** you are still posing it. Select it in **Poses** and click **Release**, or use **Release All**. If nobody is moving, untick **Freeze everybody**.
- **I cannot select Aloy in Forbidden West:** click **Pick in scene** and click her. She is no longer selected automatically.
- **Directional light says Not active:** check the game build against the table above, and remove the HFW Directional Light ReShade addon if you use it.
- **I want to compare two setups:** duplicate the light, give each copy a descriptive name and enable one at a time. There is no undo for a single slider.

<a id="credits"></a>
## Credits

A very big thank you to **Frans Bouma** for his huge help with this tool. He worked on the sun and moon controls, the sharper shadows, posing for every character in Forbidden West, and the new interface.

Thanks to **Horacelin** for the banner shot!
