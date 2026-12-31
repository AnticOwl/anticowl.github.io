---
layout: post
title: "Horizon Light Studio and Poses"
date: 2026-11-27 00:00:00 +0100
image: HLS_POST.jpg
permalink: /horizon-light-studio/
tags: Screenshooting
---

Horizon Light Studio and Poses **0.81** adds a lighting and posing studio to both Horizon games. Place spotlights and omnidirectional lights and leave each one exactly where you put it. Pose anyone in the scene, body and face, inside or outside photo mode. Change the sun and moon, the weather, the sky and fog, and the look of the final picture. It's free.

This guide was updated on **31 December 2026** for version 0.81 (build 116). Build 116 fixes Aloy's appearance editing, which wasn't available in some situations.

### New in 0.81

- **Animations tab** (both games): all of Aloy's full body animations instead of only the attacks, bow and aim, about 3000 in Forbidden West. Pick a category such as climbing, jumping or combat, or search by name. See [Animations](#animations).
- **Weapons follow the animation:** an animation that needs a weapon puts it in Aloy's hands. In Forbidden West inside and outside photo mode: it comes off her back at the same moment as in the game, the bow and slingshot string follows her hand, and the weapon has its real size. In Zero Dawn Remastered in photo mode, for every weapon she can own. See [Animations](#animations).
- **Photo mode expressions on anyone** (both games): the expressions of the photo mode as sliders, 40 in Forbidden West and 6 in Zero Dawn Remastered, for every character with a face, inside and outside photo mode. See [Facial controls](#face).
- **Save your own expressions** (both games): save a face as an expression with its own slider, and use it on anybody.
- **Opacity** for the bones and gizmo, so you can see the character through them.
- **Native poses** are now a plain list of still poses.
- **Machine and animal animations** (both games): the Animations tab lists the selected machine's or animal's own animations, for example about 190 for a Charger in Forbidden West. See [Animations](#animations).
- **Hair, brow and eye colors** (both games): Aloy's hair in colors of your own (roots, tips and brightness), and the color of her skin, brows and eyes. In Forbidden West also for other people, with another hair color of the game. See [Head and colors](#head).
- **Aloy's look presets** (both games): save her skin tone and her hair, brow and eye colors, and load them again. See [Misc](#misc).
- **Full-size textures** (both games): hair, head, body and clothes at full size, also outside photo mode, where the game normally loads Aloy's at half size.
- **Armor colors** (Forbidden West): the 8 dye colors of Aloy's outfit, a color for leather, linen, metal and the other materials, and hiding the worn spots, with presets of their own. See [Misc](#misc).
- **Clothes, hair and muscles** (Zero Dawn Remastered): pose them as in Forbidden West. **Move the whole piece** makes a cape or a strap move like an arm instead of stretching. Clothes, braids and the loose parts of weapons stand still on a posed character in both games. See [Clothes, hair and muscles](#layers).
- **Tone** (Zero Dawn Remastered): black point, highlight boost, highlight roll-off and gamma, as in Forbidden West. See [Post process](#post).
- **Keep bone lengths for people** (Forbidden West): the spine, neck, shoulders, fingers and toes bend instead of stretching, as they already did in Zero Dawn Remastered. See [Body](#poses).
- **Allow hotsample** (both games): the picture fills a window of any shape, also a portrait one such as 4:5 or 9:16, without black bars. See [Hotsampling](#hotsample).

### New in 0.80

This is the biggest update so far. Zero Dawn Remastered now has nearly everything Forbidden West has, and Forbidden West gets new tabs and new face and head tools.

**Both games**

- **Post process** tab: bloom, lens ghosts and flares, depth of field, exposure, white balance, color grading and balance, vignette, film grain, light shafts, radial and motion blur, and ambient occlusion. In Forbidden West also **Tone** and **Sharpness**. See [Post process](#post).
- **Atmospherics** tab: the sky, sunlight, haze and fog, the aurora, the clouds, and how bright glowing things such as fire and machines are. See [Atmosphere and clouds](#atmos).
- **Weather** tab: choose any weather of the game and keep it, then change the rain or snow, temperature, wetness, wind and the clouds. See [Weather](#weather).
- **Presets** for these three tabs, so you can save a look and load it again later.
- **Indirect lighting** on the **Directional light** tab: the light from the sky and the light the surroundings bounce back.
- **Text size** now scales the whole panel, including popups and tooltips.

**Zero Dawn Remastered**

- **Pose anyone**, not only Aloy, inside and outside photo mode, up to 16 at once. See [Choose a character](#characters).
- **Freeze everybody** outside photo mode, and posing while a camera tool has paused the game.
- Weapons and things in people's hands follow the pose, and cloth falls into place.
- Faces, native poses and animations work on everybody.
- The spine, neck and fingers bend instead of stretching.

**Forbidden West**

- **Clothes, hair and muscles** can be posed, and they stand still on a posed character. See [Clothes, hair and muscles](#layers).
- **Head swap**, **skin tone** and the **cinematic head**, the detailed face the game normally keeps for cutscenes. See [Head, colors and cinematic head](#head).
- **Neutral face** button, and face controls that go from −2 to 2.
- **Better IK** for machines and animals: legs, wings, necks and tails bend instead of stretching.
- A bone can be moved in photo mode without rotating it first.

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
<tr><td>Lights</td><td>Inside and outside photo mode</td><td>Inside and outside photo mode</td></tr>
<tr><td>Manual exposure (EV)</td><td>Photo mode, <strong>Misc</strong> tab</td><td>Use <strong>Auto exposure</strong> on the Post process tab</td></tr>
<tr><td>Poses and face</td><td>Any character, inside and outside photo mode</td><td>Any character, inside and outside photo mode</td></tr>
<tr><td>Animations tab</td><td>Yes; Aloy gets the right weapon in photo mode</td><td>Yes; Aloy gets the right weapon, inside and outside photo mode</td></tr>
<tr><td>Clothes, hair and muscles</td><td>Yes, with Move the whole piece</td><td>Yes</td></tr>
<tr><td>Head swap, cinematic head</td><td>No</td><td>Yes</td></tr>
<tr><td>Skin tone, hair, brow and eye colors, look presets, full-size textures</td><td>Aloy</td><td>Aloy and other people</td></tr>
<tr><td>Armor colors</td><td>No</td><td>Aloy</td></tr>
<tr><td>Animations for machines and animals</td><td>Yes, their own animations</td><td>Yes, their own animations</td></tr>
<tr><td>Sun, moon and indirect lighting</td><td>Inside and outside photo mode</td><td>Inside and outside photo mode</td></tr>
<tr><td>Atmospherics and weather</td><td>Inside and outside photo mode</td><td>Inside and outside photo mode</td></tr>
<tr><td>Post process</td><td>Inside and outside photo mode, with Tone</td><td>Inside and outside photo mode, with Tone and Sharpness</td></tr>
<tr><td>Hero lights and texture detail</td><td>Inside and outside photo mode</td><td>Inside and outside photo mode</td></tr>
<tr><td>Allow hotsample (portrait windows)</td><td>Yes</td><td>Yes</td></tr>
</tbody>
</table>
</div>

**Start:** [Set up the tool](#setup) · [Controls](#controls)

**Light:** [Your first portrait](#portrait) · [Position a light](#position) · [Exposure](#exposure) · [Light settings](#settings) · [Sun and moon](#sun)

**Look:** [Atmosphere and clouds](#atmos) · [Weather](#weather) · [Post process](#post) · [Presets](#presets) · [Misc](#misc) · [Hotsampling](#hotsample)

**Pose:** [Choose a character](#characters) · [Pose a group](#group) · [Body](#poses) · [Hands and feet](#ik) · [Machines and animals](#machines) · [Clothes, hair and muscles](#layers) · [Bone colors and resets](#bone-colors) · [Animations](#animations) · [Face](#face) · [Head and colors](#head) · [Save and load](#save-poses)

**Help:** [Finish or troubleshoot](#finish) · [Credits](#credits)

<a id="setup"></a>
## Set up the tool

**Download the tool [HERE](https://anticowl.github.io/files/Horizon_LightStudio_and_Poses_0.81.zip)**

1. Extract the **Horizon Light Studio and Poses 0.81** archive to a folder of your choice. Keep `HorizonLightStudio.exe`, `HorizonLightOverlay.dll` and `HorizonLightsRuntime.dll` together. If you have saved poses or presets, copy your old **poses**, **expressions**, **atmospherics**, **weather**, **postprocess**, **looks** and **armor** folders into it.
2. Start the game and load a save. If an earlier version of Light Studio is already loaded, restart the game first.
3. Enter photo mode if you like. You only need it for the manual exposure in Zero Dawn Remastered. Lights, posing, the sun and moon, the weather, the atmosphere and the post process work outside photo mode too.
4. Run `HorizonLightStudio.exe` and return to the game window. The panel appears. Its header shows the game, the tool version and the build number.
5. To use lights, open the **Lights** tab and look for **Ready** at the bottom. If the panel is waiting for a camera update, give the game focus and move the camera slightly.

The panel has seven tabs: **Lights**, **Poses**, **Directional light**, **Atmospherics**, **Weather**, **Post process** and **Misc**. Sections start closed: open the ones you need.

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
<tr><td><strong>Double click</strong> a slider</td><td>On the Atmospherics, Weather and Post process tabs: goes back to the value from before you ticked <strong>Override</strong>.</td></tr>
</tbody>
</table>
</div>

Drag the title bar to move the panel and its borders to resize it. Open **Interface** to set **Text size** from 100% to 200%. It scales everything, including popups and tooltips. Hover over a **(?)** for a short explanation of that control.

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
<tr><td><strong>X / Y / Z</strong></td><td>Edit the light’s world position numerically. This is useful for matching a placement or moving the light along a single axis.</td></tr>
<tr><td><strong>P / Y / R</strong></td><td>Adjust pitch, yaw and roll in degrees. Pitch tilts the spot, yaw turns it sideways and roll rotates it around its aim. Roll can be hard to see on a circular beam.</td></tr>
<tr><td><strong>Gizmos</strong></td><td>Drag a colored arrow to move the selected light along a world axis, a square to move in a plane, or a ring to rotate it. All handles are shown together. Hold <strong>Alt</strong> while dragging for finer control. Move the camera away from a newly created light to see its handles.</td></tr>
<tr><td><strong>Light shape</strong></td><td>Shows the spot cone or the omni’s radius as a wireframe. Its origin stays attached to the light as you change the camera angle.</td></tr>
</tbody>
</table>
</div>

<a id="exposure"></a>
## Balance the scene with exposure

**In Zero Dawn Remastered**, open the **Misc** tab. The **EV** slider changes exposure across the whole image while you are in photo mode. Its range is **−32 to +32 EV**, including values below the native photo-mode limit of −4. Hold **Alt** while dragging for small adjustments.

For a dark background with a lit subject, compose the shot and enable **Disable auto exposure**. Lower **EV** until the background looks right, then return to **Lights** and adjust the key light’s **Intensity** to expose the face. This order makes it easier to see which adjustment affects the background and which affects the subject.

Uncheck **Disable auto exposure** to resume automatic metering. Click **Restore** to release the manual EV override as well. Your placed lights stay available while you compare the exposures.

**In Forbidden West**, use **Auto exposure** on the [Post process](#post) tab. It sets how the game turns the measured light into an exposure, how fast it adapts and which part of the picture it measures. It also works in Zero Dawn Remastered, and outside photo mode.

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

The **Directional light** tab changes the game's own sun and moon, and the other directional lights the game creates in some places. It works in both games, inside and outside photo mode.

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

### Indirect lighting

**Indirect lighting** changes the light that comes from the sky and the light the surroundings bounce back onto your subject. Lower it for deeper shadows and more contrast, raise it to open up the shadows without adding a lamp. Like the other groups, tick **Override** to start from the game's current values.

**Switch all overrides off** gives every light and shadow setting on this tab back to the game. These settings are not saved, and they stay active when you leave photo mode.

<a id="atmos"></a>
## Atmosphere and clouds

The **Atmospherics** tab changes the sky, the air and the clouds, inside and outside photo mode. Open a section and tick **Override** to change it. It starts from the game's current values, so nothing jumps, and unticking gives the values back to the game.

<div class="horizon-table" role="region" aria-label="Atmospherics table" tabindex="0">
<table>
<thead><tr><th scope="col">Section</th><th scope="col">What it changes</th></tr></thead>
<tbody>
<tr><td><strong>Atmosphere</strong></td><td>The sky, the sunlight and the glow around the sun, haze and fog, and in Forbidden West the water. The fog is made of fog that follows the terrain and global fog, which share their color and lighting. Lower the <strong>Attenuation</strong> for denser fog.</td></tr>
<tr><td><strong>Aurora</strong></td><td>Inside Atmosphere. The world of Forbidden West has none, so raise the <strong>Intensity</strong> to see one. You can change its colors and how it moves.</td></tr>
<tr><td><strong>Clouds</strong></td><td>Brightness, saturation and how light is scattered in each type of cloud. What you see depends on which types are in the sky at that moment.</td></tr>
<tr><td><strong>Global render variables</strong></td><td>How bright fire, machines, holograms, lamps and other glowing things are. In Zero Dawn Remastered they have the game's own names. Each one only affects what uses it, so most do nothing in a given place.</td></tr>
</tbody>
</table>
</div>

**For a moody portrait:** override **Atmosphere**, lower the fog **Attenuation** a little, and lower the sun's glow. Then light the face with your own spot so it stands out from the haze.

**Switch all overrides off** gives everything on this tab back to the game. Indirect lighting is on the [Directional light](#sun) tab.

<a id="weather"></a>
## Weather

The **Weather** tab changes the weather, inside and outside photo mode.

1. Under **Weather**, choose one of the game's weathers from the list, or go through them with **Previous** and **Next**. Hover over one to see its precipitation, wind and temperatures.
2. The chosen weather stays wherever you go, until you choose **The game's weather** again. **Keep this weather** stops the game from changing to another one.
3. To fine-tune it, open a section and tick **Override**.

<div class="horizon-table" role="region" aria-label="Weather table" tabindex="0">
<table>
<thead><tr><th scope="col">Section</th><th scope="col">What it changes</th></tr></thead>
<tbody>
<tr><td><strong>Precipitation</strong></td><td>How much rain or snow falls. Below about 0.1 degrees it falls as snow.</td></tr>
<tr><td><strong>Temperature</strong></td><td>The temperature of the scene.</td></tr>
<tr><td><strong>Wetness</strong></td><td>How wet surfaces look. Above 1, pools appear.</td></tr>
<tr><td><strong>Wind</strong></td><td>The strength of the wind.</td></tr>
<tr><td><strong>Amount and height of the clouds</strong></td><td>How many clouds there are, between which heights, of which type, and how often their pattern repeats. The same for the high, thin clouds. A few weathers use clouds from a picture; these settings do nothing for those.</td></tr>
<tr><td><strong>Shape of the clouds</strong></td><td>Density, speed, softness and how far the clouds lean over.</td></tr>
</tbody>
</table>
</div>

**Set rain and snow before you open photo mode.** Falling rain and snow only change while the game runs. The weather names in Forbidden West were made up for the tool, because the game has none. In Zero Dawn Remastered they are numbered, and the list tells you whether one is dry or wet once you have seen it.

If a camera tool also changes the temperature or wetness, the two compete: use one of them.

<a id="post"></a>
## Post process

The **Post process** tab changes the effects the game puts on the final picture. Every effect has its own **Override** checkbox, which starts from the game's current values. Unticking gives that effect back to the game. It works inside and outside photo mode, and stays when you leave it.

<div class="horizon-table" role="region" aria-label="Post process table" tabindex="0">
<table>
<thead><tr><th scope="col">Effect</th><th scope="col">What it changes</th></tr></thead>
<tbody>
<tr><td><strong>Ambient occlusion</strong></td><td>The soft shadows in corners and creases: intensity, radius and how much it comes from one direction.</td></tr>
<tr><td><strong>Auto exposure</strong></td><td>How the game turns the measured light into an exposure, how fast it adapts, and which part of the picture it measures.</td></tr>
<tr><td><strong>Auto white balance</strong></td><td>Strength, maximum correction and target color.</td></tr>
<tr><td><strong>Color grading</strong></td><td>The strength of the game's color grading and of the photo mode filters, the color of smoke and other transparent effects, and the depth bias of reflections.</td></tr>
<tr><td><strong>Color balance</strong></td><td>Colder or warmer, greener or more magenta, without changing the brightness.</td></tr>
<tr><td><strong>Tone</strong></td><td>Black point, highlight boost, highlight roll-off and gamma. A higher black point with some highlight boost gives more contrast.</td></tr>
<tr><td><strong>Sharpness</strong> (Forbidden West)</td><td>The sharpening of the final picture. It replaces the sharpness from the graphics settings while it's overridden, without changing that setting.</td></tr>
<tr><td><strong>Bloom</strong></td><td>Strength, where it starts (<strong>Threshold</strong>, lower gives more bloom) and where it's at full strength (<strong>White point</strong>). Bloom must be on in the game's graphics settings.</td></tr>
<tr><td><strong>Lens ghosts</strong></td><td>The soft and sharp colored reflections of bright lights. They exist in the game but are switched off; the override switches them on. Each ghost has its own color and scale. Needs bloom.</td></tr>
<tr><td><strong>Lens flares</strong></td><td>Strength and tint of the flares in view, and in Forbidden West their saturation. It does not create flares.</td></tr>
<tr><td><strong>Light shafts</strong></td><td>Intensity, color and shape of the light shafts the game draws, their blend color and direction, and a switch to turn them on or off.</td></tr>
<tr><td><strong>Depth of field</strong></td><td>The four distances between which the picture goes from blurred to sharp and back, the amount of blur near and far, and the quality. It replaces the depth of field of the photo mode.</td></tr>
<tr><td><strong>Chromatic aberration</strong></td><td>On or off. The game has no strength for it.</td></tr>
<tr><td><strong>Vignette</strong></td><td>Strength, inner and outer radius, and color.</td></tr>
<tr><td><strong>Film grain</strong></td><td>Size and strength of the grain.</td></tr>
<tr><td><strong>Radial blur</strong></td><td>Strength, radius and center. It's part of the game's motion blur, so that must be on.</td></tr>
<tr><td><strong>Motion blur</strong></td><td>Strength inside an inner radius and outside an outer radius, and the center. Motion blur must be on in the graphics settings.</td></tr>
</tbody>
</table>
</div>

Tick **Show the original picture** to switch everything off for a moment and compare. **Reset all** removes every override on the tab.

**Tip:** the depth of field here gives you full control over where the picture is sharp. For a portrait with a soft background, put the sharp range around the face and raise the far blur.

<a id="presets"></a>
## Save a look as a preset

The **Atmospherics**, **Weather** and **Post process** tabs each have a **Presets** section. Save a look under a name, and load it again later, also in another session.

- **Atmospherics** and **Weather** presets store all values on the tab as they are when you save, including the ones you didn't change. So you can save what the game shows at that moment and change it later. Loading one overrides everything on the tab; the values no longer follow the time of day and the weather until you switch the overrides off.
- A **Post process** preset stores only the effects you overrode. Loading it gives the other effects back to the game.

Presets are kept beside the tool, in the folders **atmospherics**, **weather** and **postprocess**, with a separate folder for each game. When you move to a new version, copy these folders along with **poses**, **expressions**, **looks** and **armor**. Settings that aren't in a preset are lost when the game closes.

<a id="misc"></a>
## Misc: hero lights, textures and Aloy

The **Misc** tab has these options:

- **Hero lights on:** the game keeps spot lights around Aloy that move with her. Untick this to remove them, so that only the sun, the scene and your own lights shape her face.
- **More detailed textures further away:** uses the sharpest textures on distant ground and rocks. It can cause shimmering when the camera moves, so compare it on and off for your shot.
- **Skin tone** (Forbidden West): changes Aloy's skin without posing her. She keeps it during the game until you reset it or close the game.
- **Cinematic head** (Forbidden West): always shows Aloy's most detailed face, which the game normally only uses in cutscenes.
- **Other hair color**, **Brow color** and the **eye colors** (Forbidden West): Aloy's colors, the same as on the [Face tab](#head).
- **Full-size textures** (Forbidden West): loads Aloy's textures at full size, also outside photo mode. It's on by default for her.
- **Presets** (Forbidden West): save Aloy's look and load it again: her skin tone and the colors of her hair, brows and eyes. A preset only keeps what you changed; loading one gives her everything else back as her own. What isn't in a preset is lost when the game closes.
- **Armor colors** (Forbidden West): the colors of what Aloy wears. **Dye colors** are the 8 colors of the parts that can be dyed; **Test colors** shows which part has which color, as that depends on the outfit. **Hide worn spots** shows leather, cloth and metal as new. **Materials** gives leather, linen, metal and so on a color of their own, also what can't be dyed: the game multiplies it with the dye or with a color of the outfit, so a dark part can't become light. She keeps the colors with another outfit too, until you switch them off or close the game. The **Presets** in Armor colors are separate from her look presets, so you can combine any armor with any look.
- **Aloy** (Zero Dawn Remastered): her **Skin tone**, **Other hair color** (roots, tips and brightness), **Brow color**, the **eye colors** and **Full-size textures**, with **Presets** for her look. She keeps them with every face paint, until you reset them or close the game.

In Zero Dawn Remastered the manual [exposure](#exposure) is here too. These options work outside photo mode, stay active when you leave it and are not saved. **Switch all overrides off** on the Directional light tab does not change them.

<a id="hotsample"></a>
### Hotsampling: portrait and other window shapes

Both games draw a square picture with black bars above and below it when the window is taller than it is wide. Wide windows, up to 32:9 and beyond, already fill the window.

1. In the game's **Settings > Display**, set **Aspect Ratio** to **Auto**. The fixed ratios there (4:3, 16:9, 21:9 and so on) overrule this option.
2. On the **Misc** tab, under **Hotsampling**, tick **Allow hotsample**.
3. Resize the window once. The game only picks up the change when the window size changes.

The picture then follows the window, from 1:4 to very wide, without stretching. Use your usual hotsampling tool to set the window size for the shot. The option is off each time you start the game; untick it to get the game's own behavior back at the next resize.

<a id="characters"></a>
## Choose a character to pose

You can pose any character in both games, inside or outside photo mode. Nobody is selected at first, so you also pick Aloy yourself:

1. Open **Poses** and click **Pick in scene**.
2. Move the mouse over a character. Its skeleton lights up and its name appears beside the cursor. Click to start posing it, or press **Esc** to cancel. If the game has no name for someone, you see **Unnamed character**.
3. The character freezes. Its animation, movement and facial expressions stop until you release it. Its clothes, hair and the loose parts of its weapons stand still too.
4. Pick more characters in the same way, up to **16**. Use the list to switch between the ones you are posing. Characters with the same name get a number, such as **Rebel Soldier (2)**.

The weapons and other things a character holds move along with the pose, also in photo mode, and in Zero Dawn Remastered cloth falls into place after you pose someone. Picking works on other things with bones too, such as machines, animals, doors and weapons.

<div class="horizon-table" role="region" aria-label="Character control table" tabindex="0">
<table>
<thead><tr><th scope="col">Control</th><th scope="col">What it does</th></tr></thead>
<tbody>
<tr><td><strong>Release</strong></td><td>Stops posing the selected character. The game takes over again.</td></tr>
<tr><td><strong>Release All</strong></td><td>Does the same for every posed character, after asking for confirmation. Poses you have not saved are lost.</td></tr>
<tr><td><strong>Freeze everybody</strong></td><td>Outside photo mode, also stops the characters you are not posing, including Aloy. Frozen people stay where they are, however far the game wants to move them.</td></tr>
</tbody>
</table>
</div>

**Inside or outside photo mode?** A pose you start **outside** photo mode stays when you enter or leave it, until you release the character. A pose you start **inside** photo mode is released when you leave.

**With a camera tool:** posing outside photo mode also works while a camera tool, such as Frans Bouma's, has paused the game.

<a id="group"></a>
### Walkthrough: pose a group

1. **Stop the scene.** Outside photo mode, find your characters and tick **Freeze everybody** so that nobody walks away.
2. **Pick the first character** with **Pick in scene**. Choose a starting point under **Native poses**, or keep the pose they were frozen in.
3. **Place them.** Select **rootBone** and drag the arrows to move the character, or the rings to turn them.
4. **Refine the pose.** Adjust the head, arms and hands, then open the **Face** tab for the expression and the direction of the eyes.
5. **Repeat** for the others, and for Aloy if she is in the shot. In Forbidden West, give someone another head or skin tone if the scene needs it. Use the list to go back to someone you already posed.
6. **Save the poses you want to keep** with **Save / Load pose**. The tool does not save the scene as a whole.
7. **Enter photo mode** to frame and light the group. The poses stay because you started them outside photo mode.
8. **When you are done**, click **Release All** and untick **Freeze everybody**.

<a id="poses"></a>
## Pose the body and face

[Choose a character](#characters) first. Keep the game focused while editing. Your edits are applied on top of the current pose or animation.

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

**Opacity:** the slider next to **Bones and gizmo** makes the bones and the gizmo see-through, so you can judge the pose underneath them. The tool remembers it.

**Keep bone lengths:** moving a bone of the spine, neck, a shoulder, a finger or a toe bends the body towards it instead of stretching it. Untick it to move a bone away from the body on purpose.

<a id="ik"></a>
### Hands, feet and IK

**Moving a wrist or foot** uses inverse kinematics (IK): the arm or leg bends to reach the new spot and keeps its length. If the spot is too far away, the limb stops at full reach. **Moving an elbow or knee** turns the upper arm or thigh without stretching it.

The hand or foot keeps its own direction while the limb bends. Turn it afterwards with its rings.

To bend the forearm of a hand you already placed:

1. Select the wrist and position the hand with X / Y / Z or the arrows.
2. Select the elbow (`L_Arm_sjnt_1` or `R_Arm_sjnt_1`).
3. Use a rotation ring to bend the forearm inward. You do not need to reset the hand first. The hand follows the forearm, so it leaves the spot where you placed it.
4. **Reset current bone** on the elbow removes its manual edits while retaining the wrist's X / Y / Z values.

<a id="machines"></a>
### Machines and animals

Nearly all bones of machines and animals use IK. Moving a bone bends the part it belongs to: a leg, wing, neck, spine or tail. A neck stops at the chest, so the body stays where it is. Bones that hang on such a part, like a jaw, ear, horn or plate, move with it.

The first bones after the hips, such as the start of a rear leg or the tail, have nothing above them that can bend: they swing around the hips at the same distance. Untick **Keep bone lengths** to move these away from the body. The help of **Position** tells you what the selected bone does.

<a id="layers"></a>
### Clothes, hair and muscles

The list above **Bones and gizmo** chooses which bones you see and edit:

- **Body:** the bones the animations use (82 for people).
- **Clothes and hair:** the bones of capes, skirts, straps, bags, ropes and hair. On machines and other things this is **Loose parts**.
- **Muscles and helpers:** the bones the game uses to shape muscles and joints. On machines this is **Helpers**.

Each group keeps its own edits, which stay active when you switch to another group. A group with edits is green in the list. **Pose the body first:** when you move it, the other groups follow and your edits are added on top.

Clothes and hair have no hierarchy. The lines only show which bones belong to the same piece; moving one doesn't move the others. People of the same tribe share one skeleton with the clothes and hair of all of them, so many of these bones do nothing on a given character: use **Find bone**, or click a joint on the character.

While you edit, the clothes follow the body and stand still again about 1.5 seconds after your last change. Aloy's own hair and braids have no bones, so they can't be posed, but they stand still while she's posed. These edits are not saved with a pose.

**Move the whole piece** (Zero Dawn Remastered): moving one point of a cape, skirt or strap takes the rest of that piece along, like lifting a hand moves the whole arm, instead of stretching it. The piece keeps its length. Untick it to move single points.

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
<thead><tr><th scope="col">Zero Dawn Remastered, Aloy only</th><th scope="col">What it does</th></tr></thead>
<tbody>
<tr><td><strong>Bypass Look At requirement</strong></td><td>Keeps the body updating while photo mode is paused. Leave it on if your edits do not show.</td></tr>
<tr><td><strong>Bow follows left hand</strong></td><td>Moves the bow with the left hand.</td></tr>
<tr><td><strong>Link right hand</strong></td><td>Keeps the right hand on the bow grip. Turn it off to pose the right arm on its own.</td></tr>
</tbody>
</table>
</div>

<a id="animations"></a>
### Native poses and animations

Under **Native poses**, choose one of the game's photo mode poses. They are still poses. Native pose names use a fixed English list in both games, independently of the game’s language.

Aloy's animations are on their own tab: open **Poses → Animations**. It lists all her full body animations, about 3000 in Forbidden West.

1. Choose a **Category**, such as **Climb**, **Jump** or **On_Ground|Combat**, or keep **All**. With All, the name of each category is shown on the right of its first clip.
2. Type part of a name in **Find animation** to narrow the list down. Hover over a clip to see where it sits in the game and how long it lasts.
3. Select a clip, scrub **Clip time**, or use **Play**, **Loop** and speed. Some clips are a single pose.

Bone offsets from the Body tab stay applied over the animation. **Use game pose** stops the animation and gives Aloy her own weapon back.

**Weapons in Forbidden West:** an animation that needs a weapon puts it in Aloy's hands, inside and outside photo mode, if she has it with her: spear, bows, slingshot, tripwire, rope gun, heavy crossbow, javelin, boomerang, gauntlet or pull tool. In an animation that draws a weapon, it goes from her back to her hand at the same moment as in the game, and it has its real size in her hands. The string of a bow or slingshot follows her hand in animations that draw or hold it, and is released right after the start of one that fires. Weapons she doesn't have aren't shown, and outside photo mode the game decides whether there is an arrow on the bow.

**Weapons in Zero Dawn Remastered:** in photo mode, an animation that needs a weapon puts it in Aloy's hands, if she has it: bows, Blast Sling, Tripcaster, Ropecaster, Rattler, Tearblaster, Icerail, Forgefire, Stormslinger or spear. The name of the animation says which one, for example `slingshot` for the Blast Sling or `sonicblaster` for the Tearblaster. Animations for heavy weapons, the ones she picks up, give no weapon. If the bowstring or the arrow is out of place, draw the bow before you enter photo mode.

**Other characters:** in both games, the native poses and the animations also work for other people. They use Aloy's animations, adjusted to the length of the character's bones. Weapons are switched only for Aloy.

**Machines and animals:** in Forbidden West, the Animations tab lists the selected machine's or animal's own animations instead, for example about 190 for a Charger. They play on the machine itself, which stays in place. Animations whose name can't be found in the game are in the category **Unnamed**. In Zero Dawn Remastered they work the same, with the names of the game.

<a id="face"></a>
### Facial controls

Open **Poses → Face**. At the top are **Reset face**, **Neutral face** and the head rotation. Below them are two tabs, **Expressions** and **Base channels**, which work together.

**Reset face** clears all facial edits, so the face has its own expression again. **Neutral face** sets everything to 0, and from then on **Reset** on a single control sets it to 0 too, until you click **Reset face**. **Head rotation** turns the head, the same as selecting the head bone in the **Body** tab; **Reset head** clears only that rotation.

#### Expressions

- **Photo mode:** a slider for each expression of the photo mode, 40 in Forbidden West, such as Focused, Amused, Wonder or Determined, and 6 in Zero Dawn Remastered. Open photo mode once so the tool can read them. They work for everybody with a face, inside and outside photo mode. At 1 the face has exactly that expression; below 1 part of its own expression stays. Several sliders can be used at the same time.
- **Saved:** your own expressions. Click **Save expression** to save the face as it is now, with all its channels, as an expression with a slider of its own. Your edits are replaced by that slider at 1, so the face looks the same. Saved expressions work for everybody with a face, in both games.

Saved expressions are `.hlexpr` files in `expressions/HFW` or `expressions/HZDR` beside the tool. Every file in the folder gets a slider: delete a file to remove its expression. Keep the **expressions** folder when you update.

#### Base channels

The single controls, grouped by part of the face. Each slider moves a group of facial muscles together, so you rarely need the individual channels.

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

The controls show what the face has, with the expressions included. What you change here stays on top of the expressions: more than they give is added to them, less becomes a part of what they give and follows their sliders.

Sliders range from **−2 to 2** in Forbidden West and from **−1 to 1** in Zero Dawn Remastered. Start with small changes and hold **Alt** for fine adjustment. The game itself uses 0 to 1: values beyond that exaggerate the expression and can look unnatural. On many sliders, a negative value gives the opposite movement, such as looking the other way.

**Left and right refer to the character's sides**, not the sides of the screen. **Sync both sides** edits left and right together: leave it on for coordinated changes, or turn it off for separate left and right controls, for example to close one eyelid.

If you see **Edits retained; waiting for game update**, your edits are safe; click the game window to continue.

<a id="head"></a>
### Head, colors and cinematic head (Forbidden West)

These are on the **Face** tab, for the selected character, under **Head specifics** (closed at first, click it to open):

- **Head** gives the character the head of somebody else nearby. The list is split into female and male, and each head is named after the characters who have it. Facial edits are kept. Hair and headgear can belong to the body, so they don't always change along.
- **Skin tone** changes the skin of the face and body together. Face paint and tattoos stay. **Reset** gives the character its own tone back.
- **Hair color** gives the hair of somebody other than Aloy another of the game's colors. It's only shown for people whose hair can change. Eyebrows and facial hair can belong to the head, so they don't always change along.
- **Other hair color** (Aloy, when she's posed) gives her hair colors of your own: one for the **Roots**, one for the **Tips**, and the **Hair brightness**. No game files are changed, so it also works with a hair color mod. A few other people use the same hair textures and can change along.
- **Brow color** changes the eyebrows and the eyelashes together: the game has one color for both.
- **Inner eye color** and **Outer eye color** change the irises.
- **Cinematic head** shows the most detailed version of the face, which the game normally keeps for cutscenes. Other characters then also show their body, hair and clothes in full detail.
- **Full-size textures** loads the character's hair, head, body and clothes at full size. It's off by default for others and ends when they're released. It needs more video memory for every character.

**Reset** gives a character its own color back, and so does releasing the character. None of these are saved with a pose. For Aloy, skin tone, the cinematic head and her hair, brow and eye colors are also on the [Misc](#misc) tab, where they work without posing her; she keeps them until you change them back or close the game. In Zero Dawn Remastered, Aloy's skin tone and colors are on the Misc tab only.

Leaving photo mode releases only the characters you started posing in photo mode. In Zero Dawn Remastered it also resets Aloy's body, face and animation playback if you posed her there. Your placed lights and exposure stay as they are in both games. Save a pose before leaving if you want to reuse it.

<a id="save-poses"></a>
## Save and load a pose

1. In **Poses**, open **Save / Load pose**. Choose a character first; the pose is saved from and loaded onto the selected character.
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
  atmospherics/
  weather/
  postprocess/
  expressions/
    HFW/
    HZDR/
```

The folders are created automatically when a valid pose is saved. The tool folder must be writable. When moving to a new release folder, copy your **poses**, **expressions**, **atmospherics**, **weather** and **postprocess** folders too. Pose names can contain any language, including Chinese. They cannot contain characters that Windows does not allow in file names, such as `/`, `\`, `:` or `*`.

A pose file stores the body, the face and the **rootBone** offset. Loading gives you a still pose at the character’s current place, which you can edit further. It stores the resulting value of every face channel, not the expression sliders. It does not store edits of clothes, hair and muscles, the head or skin tone, lights, camera, outfit, weapons or the animation it came from. Poses cannot be shared between the two games.

In Forbidden West you can load a pose onto another person. The tool adjusts it to their build and skips facial controls they do not have. A pose of an animal or machine fits only the same kind of skeleton.

If the saved-pose list is empty, check the folder path displayed in the panel and click **Refresh files**. If the panel asks you to wait for the live body pose, click the game window and wait until the **Body** tab shows **Live** before saving again.

<a id="finish"></a>
## Finish a scene or troubleshoot a shot

- **Remove one light:** select it by name and click **Delete**. To remove every Light Studio light and its gizmo, click **Clear all lights**. Click **Restore** in **Misc** to return exposure control to the game.
- **Return the sun and moon to the game:** click **Switch all overrides off** in **Directional light**.
- **The panel shows an older version:** an earlier version was still loaded. Restart the game and run the new launcher.
- **Return the weather, sky and picture to the game:** click **Switch all overrides off** on the Atmospherics and Weather tabs, and **Reset all** on the Post process tab.
- **Rain or snow doesn't change in photo mode:** it only changes while the game runs. Set it before you open photo mode.
- **Bloom, lens ghosts or motion blur do nothing:** switch the effect on in the game's graphics settings first.
- **A character is called Unnamed character:** the game has no name for them. You can pose them as usual.
- **The light controls are grey:** focus the game window and wait for **Ready**. Check the game build against the table above.
- **I lost a spot:** select its name, aim the camera at a nearby surface and click **Move to camera**. Back away to inspect the cone, or toggle **Enabled** to compare the surface lighting.
- **The wireframe or bones appear in my screenshot:** press **F10** to hide the panel. The gizmos and bones disappear with it.
- **A character will not move anymore:** you are still posing it. Select it in **Poses** and click **Release**, or use **Release All**. If nobody is moving, untick **Freeze everybody**.
- **I cannot select Aloy:** click **Pick in scene** and click her. She is not selected automatically.
- **Editing a cape or strap does nothing:** that bone may belong to an outfit the character doesn't wear. Click a joint on the character itself instead of picking from the list.
- **A tab says Not active:** check the game build against the table above, and remove the HFW Directional Light ReShade addon if you use it.
- **I want to compare two setups:** duplicate the light, give each copy a descriptive name and enable one at a time. There is no undo for a single slider.

<a id="credits"></a>
## Credits

A very big thank you to **Frans Bouma** for his huge help with this tool, and for all the additions and fixes. He worked on the sun and moon controls, the sharper shadows, posing for every character in Forbidden West and the new interface. In 0.80 he added the post process, atmospherics and weather tabs in Forbidden West, the presets, the head swap, skin tone and cinematic head, the clothes, hair and muscles, the better IK, and many fixes. In 0.81 he added the Animations tab, the weapons that follow the animations, the animations for machines and animals, the hair, brow and eye colors, Aloy's look presets, the full-size textures, the armor colors and the IK for people in Forbidden West.

Thanks to **Spectral Lens** for testing, for the help and for the video.

Thanks to **Horacelin** for the banner shot!
