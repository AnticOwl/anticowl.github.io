---
layout: post
title:  "BAK Tweaks"
date:   2026-12-14 08:30:00 +0200
image:  BAKTWEAK_POST.jpg
tags:   Screenshooting
---

**This guide covers BAK Tweaks v6.20** for **Batman: Arkham Knight** (Steam).

**BAK Tweaks** is an in-game tool for virtual photography, cinematic captures and experimentation. It brings character posing, animation, facial expressions, the cape, weather, lightning, detail levels, runtime lights and the game's developer console together in one compact interface.

The idea is simple: give you useful controls and let you experiment. There are no fixed recipes and no single "correct" setup. Different locations, characters and materials react very differently, so the fun is in trying things.

## Installation

[Download BAK Tweaks v6.20](https://anticowl.github.io/files/BAKTweaks_v6.20.zip)

1. Start **Batman: Arkham Knight** and load into gameplay.
2. Extract the ZIP and run `BAKInjector.exe` with `BAKTweaks.dll` beside it, or inject `BAKTweaks.dll` with your preferred DLL injector.
3. Press **F10** to show or hide the interface.

Inject once per game session. BAK Tweaks is not compatible with BmSDK.

The interface also works while the **Otis camera** is active.

BAK Tweaks writes a few files next to the DLL:

* `BAKTweaks.log`: diagnostic information. It is reset each time BAK Tweaks starts, so it only covers the current session.
* `BAKTweaks.ini`: your shortcuts, console keys and display options.

## Shortcuts

BAK Tweaks can be used without keeping the interface open.

| Key | Action |
| --- | --- |
| **F10** | Open / close the BAK Tweaks interface |
| **F9** | Show / hide the bone gizmos in the viewport |
| **F6** | Trigger a **Small Lightning** salvo |
| **F7** | Trigger a **Vertical / Big Lightning** salvo |
| *(not set)* | **Back to game animation** |
| *(not set)* | **Look at camera** on / off |

Every shortcut can be changed in **Settings**, including key combos such as **Ctrl + F9**.

## The interface

The tabs are grouped by workflow: the character first (**Character**, **Bones**, **Animation**, **Face**, **Cape**), then the scene (**Environment**, **BatLit**), then **Console**, **Settings** and **About**.

At the top of the window:

* **UI Scale** makes the whole interface bigger or smaller.
* **Disable all** turns off everything BAK Tweaks changed on the character and in the scene. It asks first, then stops the animation preview, unfreezes the character, removes all bone edits, IK targets and pins, hides the skeleton, deletes all BatLit lights, turns the face override off and puts the character back where it was. Deleted lights and removed bone edits can't be brought back, so **save a pose first** if you want to keep it.
* **Reset Global** puts the cape back to the game's values.

Hiding the interface with **F10** also hides the skeleton and the light gizmos, so you can frame the shot cleanly.

## Character

* **Switch character**: pick any installed playable character (Batman, Robin, Nightwing, Catwoman, Azrael, the DLC characters and more) and switch to them live, without reloading. Position and rotation are kept; physics and velocity are not.
* **Refresh skeleton**: reloads the rig if the character changed.
* **Move character**: change the character's world position (**Character XYZ**) and rotation (pitch / yaw / roll). **Reset position** and **Reset rotation** put them back where they were before you changed them.
* **Freeze character meshes**: holds the character and everything attached to them (cape, whip, props) in their current pose. This is the starting point for posing: freeze, then edit the bones.
* **Back to game animation**: unfreezes the character and hands them back to the game. It stops the animation preview and turns **Freeze**, **Apply bone pose** and **Look at camera** off. Unlike **Disable all**, it keeps your bone edits, pins and lights: turn **Apply bone pose** back on to get the pose back.

### Look at camera

**Look at camera** turns the character's head, neck and eyes toward the camera, also while frozen or posed, and with a free camera.

* **Head and neck** and **Eyes** choose what turns. With the eyes alone, they stop at their limit when the camera is far to the side; the status line says so.
* **Head turn limit** and **Eye turn limit** set how far they can turn. The head limit is measured from the direction the head had when you switched Look at camera on; **Recenter** takes that direction again.
* **Neck share** is how much of the turn the neck does.
* **Follow speed** is how fast the head catches up with the camera (0 = instantly).
* **Eyes left / right** and **Eyes up / down** fine-tune the eye aim if they look slightly past the camera.

Look at camera turns on **Apply bone pose**. It pauses while an animation preview plays.

Tips: Ctrl+click any slider to type an exact value. Right-click any slider to reset it.

## Bones

The **Bones** tab is where poses are built.

### Skeleton and hierarchy

Tick **Show skeleton in viewport** to draw the skeleton over the character. **Opacity** controls how strongly it is drawn.

The hierarchy on the left is a real tree: every bone sits under its parent. You can search by name, filter by category (Body, Leg L, Face, …), **Expand all** / **Collapse all**, and use **Show selected** to jump to the selected bone. **Select head branch** selects the head and everything under it.

Select a bone by clicking it in the tree or clicking its joint in the viewport.

### Editing a bone

The selected bone's editor works along the bone's **own axes**, just like the gizmo:

* **Rotate**: pitch / yaw / roll in degrees, relative to the parent bone.
* **Move**: offset from the parent along the bone's X / Y / Z axes.
* **Scale**: uniform scale. With **Move descendants with this bone** on, the whole branch scales; otherwise only that part of the mesh.

Drag a field left or right to change it. Hold **Shift** to go faster, **Alt** to go finer, and double-click or Ctrl+click to type a value.

Other options:

* **Move descendants with this bone**: children follow the bone you move.
* **Use IK when moving bones**: moving a hand, foot, elbow, knee or the pelvis bends the arm or leg so it reaches the new spot while keeping its lengths. With IK off, the bone itself moves away from its parent.
* **Apply bone pose**: turns your bone edits on or off.
* **Reset bone**, **Reset bone + children**, **Reset all bones**: remove edits. **Reset all bones** returns the skeleton to the animation, or to the frozen pose when Freeze is on.
* **Pair Eye_L / Eye_R edits**: edits one eye and the other follows, so both look in the same direction.

### Viewport gizmo

The gizmo on the selected joint lets you pose directly in the viewport:

* Drag an **arrow** to move along one axis.
* Drag a **square** to move on a plane (XY, YZ, ZX).
* Drag a **ring** to rotate (pitch, yaw, roll).
* Drag the **center dot** to move the bone freely.

Dragging turns on **Freeze** and **Apply bone pose** for you. Press **F9** to hide the gizmos when you want a clean view without closing the interface.

### Pins

A pinned bone stays where it is while you edit the rest of the body. Its parent and grandparent rotate to hold it in place. For example, pin both feet and lower the pelvis to make the character crouch.

* **Shift+click** a joint in the viewport, or right-click a bone in the tree, to pin or unpin it. Pinned bones show a pink square.
* **Pin rotation** also keeps the bone's orientation, so a foot stays flat on the floor.
* A pin that can't be held (out of reach, or pulled by another pin in the same chain) turns **red**.
* **Clear pins** removes them all.

### Save and load poses

**Save Pose** writes every bone of the character as it is right now, including a playing animation, to a `.bakpose` file. **Load Pose** applies it again later, so you can build a library of poses and come back to a shot.

### Catwoman's whip

When playing as **Catwoman**, a **Whip** section appears in the Bones tab. Her whip is a separate mesh, and BAK Tweaks keeps it attached to the skeleton while you pose: move the leg or the arm and the whip follows.

* **Whip in hand**: puts the whip handle in her hand. The whole whip moves with the hand.
* **Whip on leg**: puts the whip back in its holster on the thigh, where it follows the leg.
* **Restore game attachment**: hands the whip back to the game, which chooses hand or leg by itself. **Use it before playing animations.**
* **Whip rotation P/Y/R**: turns the whole whip around its handle, for example to make the coil hang from the hand or to move it away from the leg. **Reset** sets it back to 0.

**Whip in hand** and **Whip on leg** need **Freeze character meshes** and **Apply bone pose** on. The line above the buttons shows where the whip currently is.

Tip: the whip keeps the shape it had when you froze the character. For a whip held mid-action, freeze on a frame of a whip animation first (see **Animation**), then pose around it.

## Animation

The **Animation** tab previews any full animation (**AnimSequence**) the current character has.

* Search the list by name and select an animation.
* **Play full animation** plays it; **Pause / Resume** and **Stop preview** control playback.
* **Speed** plays the animation slower or faster (0.02x to 2x), also while it plays. Right-click it to go back to 1x.
* Drag the **Timeline** to scrub to an exact frame.
* **Back to game animation** stops the preview and unfreezes the character (see **Character**).

Scrubbing jumps the animation, so hair, breasts and cloth can jiggle oddly. To pick a frame with the physics settled, play the animation slowly and press **Pause** on the frame you want.

A good posing workflow: find an animation close to what you want, play it slowly and pause on the right frame (or scrub to it), turn on **Freeze character meshes**, then refine the pose in **Bones**.

## Face

The **Face** tab has a slider for every control of the character's face rig: blinks, jaw, brows, lips and so on.

* Tick **Override face animation** to drive the face with the sliders. The game's own facial animation (expressions, eye movement, face motion from body animations) is held while it is on. This also works on a frozen character.
* With it off, the game animates the face again. Your slider values are kept for next time.
* Double-click a slider to set it back to 0. **Reset all** clears every slider.

## Cape

The **Cape** tab exposes the parameters of Batman's cape simulation:

* **Wind Direction X / Y / Z**: overrides the wind direction on the cape.
* **Minimum / Maximum Wind Speed** and **Upward Wind Scale**.
* **Force Strength**, **Maximum Force**, **Minimum Chain Force** and **Chain Force Along Cape**.
* **Overstretch Distance**.

**Reset Cape** returns to the values captured when BAK Tweaks started.

The result depends heavily on the current animation, movement and environment, so treat these controls as another creative tool rather than a recipe.

## Environment

### Weather

* **Rain Amount**, **Rain Spread** and **Street Wetness** apply live to the game's rain.

BAK Tweaks finds the rain in the current level by itself in the background. The status line shows when it's ready.

### Character / Building Detail

* **Character Detail** and **Building Detail** raise the level of detail of characters and buildings, so distant geometry stays sharp in wide shots.
* **Scan / Refresh Components** rescans the buildings after you move to another part of the city.

### Area Detail (experimental)

Far buildings in Arkham Knight are a coarse model of the whole island. **Area Detail** streams in the full-detail buildings of more city areas around the camera.

* **Full-detail distance** sets how far around the camera areas are loaded; **Off** unloads them. Areas load a few at a time, so a large distance takes a moment.
* The game can only hold a limited number of objects, so only so many extra areas fit. Areas in view load first.
* **Keep free for the game** keeps room for the game's own streaming. Lowering it loads more areas but risks a crash while moving through the city. It's safest to lower it only while the player is standing still.
* **Unload all added areas** removes everything Area Detail added.

This is experimental: **save your game first**.

### Lightning

BAK Tweaks exposes both **Small Lightning** and **Vertical / Big Lightning**, each with its own timing, distance and salvo controls:

* **Duration**: how long each lightning instance remains active.
* **Distance**: how far in front of the camera the strike is placed.
* **Instances**: how many lightning particles each strike produces. Higher values make a strike feel denser or more chaotic.
* **Salvo Count**: how many strikes are fired in sequence.
* **Salvo Interval**: the delay between strikes in the same salvo.
* **Clusters**: divides a salvo between several screen areas instead of concentrating every strike in one place.
* **Cluster Spread**: how tightly repeated strikes stay grouped around each cluster.

With **Randomize Screen Position** on, each salvo can be spread across the frame with **Horizontal Spread**, **Vertical Spread** and **Distance Variation**, so repeated strikes aren't all at the same spot or depth.

Use **Trigger Small Salvo** / **Trigger Vertical Salvo** to test them. Once the setup feels right, close the interface with **F10** and use **F6** or **F7** to fire the configured lightning while framing the shot. Each key press fires one salvo; holding the key down doesn't keep firing.

### Misc

Quick toggles for effects used by the game:

* Radio Mode Eyes
* Gauntlet Light
* Vehicles
* Vehicles On Fire
* Combat VFX

## BatLit

**BatLit** creates runtime lights directly in the game, so you can add shape, separation or atmosphere to a scene.

* **Create Spot** / **Create Point** adds a light. Each light gets its own record in the list with **Enabled**, **Gizmo**, **Edit** and **Delete**.
* In the editor: **Color**, **Intensity**, **Radius** and **Light Bulb Radius**; world position and rotation (**X / Y / Z**, **Pitch / Yaw / Roll**); and for Spot lights, **Inner Cone** and **Outer Cone**.
* **Move to Camera** places the light where the camera is, looking where the camera looks. This is the quickest way to aim a light.

### Light shafts

Spot lights can render **light shafts**, with **Bloom Scale**, **Bloom Threshold**, **Bloom Screen Blend**, **Radial Blur Percent** and **Occlusion Mask Darkness**.

Alternatively, **NVIDIA Screen-Space Shafts** gives volumetric shafts with their own intensity, quality, phase function, scatter and absorption. The two kinds of shafts can't be used at the same time. The NVIDIA cone follows the light's **Outer Cone**.

### Light gizmos

Each light has its own **Gizmo** checkbox, so you decide exactly which helpers stay visible. You can also choose to show the **Radius**, **Axis** and **Cone** of each light:

* **White**: light position
* **Gray**: Point light radius
* **Red**: Spot light direction
* **Blue**: Spot light cone

Several gizmos can be shown at once, which helps when working with a small lighting setup.

### Exposure

**Lock Exposure Base Offset** lets you set the level's exposure yourself with **Exposure Base Offset**. **Restore Game Exposure** hands it back to the game. This is especially useful after adding lights, since the same light can look very different depending on exposure. Small changes are often enough.

Spawned lights belong to the current level. When the level is restarted or changed, BAK Tweaks clears them instead of carrying them into the next scene.

## Examples

The images below are examples of what can be explored with BAK Tweaks. They are **not presets** and there is no recipe to reproduce them exactly.

### Lightning + Rain

Lightning can become a major part of the composition rather than just a background effect.

Combined with rain and a dark exposure, the flashes can create hard silhouettes, rim lighting and very high-contrast scenes.

<div style="width:65%; margin:auto;">
<img src="/images/BAKTWEAK_02.jpg" alt="BAK Tweaks lightning and rain example" style="box-shadow: 3px 3px 3px gray;">
</div>
<div> </div>

### Lightning As Backlight

A slightly different framing can completely change how the same effect reads.

Here the lightning acts almost like a giant backlight behind the subject, while the rest of the scene stays deliberately dark.

<div style="width:65%; margin:auto;">
<img src="/images/BAKTWEAK_03.jpg" alt="BAK Tweaks lightning backlight example" style="box-shadow: 3px 3px 3px gray;">
</div>
<div> </div>

### Spot Lights + Heavier Rain

A few Spot lights can be enough to reshape a scene without replacing the original lighting.

In this example, additional Spot lights add separation and color around the subject, while a little more rain helps catch and reveal the light in the air.

<div style="width:85%; margin:auto;">
<img src="/images/BAKTWEAK_04.jpg" alt="BAK Tweaks Spot Lights and rain example" style="box-shadow: 3px 3px 3px gray;">
</div>
<div> </div>

These examples are intentionally left without exact values. Move the lights, change their direction, cone and intensity, mix them with weather and exposure, and see how the scene reacts.

## Console

Arkham Knight ships with Unreal Engine's developer console, but never switches it on. The **Console** tab does.

* **Enable the game's developer console**: with BAK Tweaks hidden, press the **console key** (default `Tilde`) for the full console or the **type key** (default `Quote`) for a one-line prompt. Both keys can be changed; use Unreal key names such as `Tilde`, `Tab`, `F11`, `Insert` or `Quote`, then **Apply keys**.
* **Enable cheat commands**: makes about 320 debug commands available, such as Slomo, God, Ghost, Fly, Walk, Teleport and DebugCamera.
* **Restore stripped commands**: brings back a few commands that were disabled in the released game.
* **Dump all commands to file** writes `BAKTweaks_ConsoleCommands.txt` next to the DLL, with every command and its help text.

You can also type commands straight into the tab and see their output, with **Up / Down** for history. The **BAK Tweaks log** sub-tab shows the log live.

In the game console, **Up / Down** moves through the suggestions and **Tab** completes the highlighted command.

## Settings

* **Shortcuts**: click **Change**, then press a key, or hold **Ctrl**, **Shift** or **Alt** and press a key for a combo (**Ctrl + F9**). A plain key still works while a modifier is held, unless a combo uses that key with that modifier. **Clear** removes an optional shortcut. BAK Tweaks warns you if two actions use the same shortcut.
* **Render resolution follows the window size** (windowed mode only): when the game window is resized, also by an external tool, the game renders at the window's new size and aspect ratio instead of snapping back. Useful for hotsampling. The window can be larger than the screen, and the resolution in the game's own options doesn't change.

Settings are saved automatically to `BAKTweaks.ini`.

## Notes

* BAK Tweaks changes game systems at runtime and is meant for screenshots and cinematic captures, not regular play.
* It is **not compatible with BmSDK**.
* It is made for the **Steam** version of the game. Some features, such as keeping Catwoman's whip on the skeleton while posing, check the game version and stay off on other builds.
* Some environment effects depend on the current map, game state or loaded assets, so their result varies between locations.
* If something behaves oddly, `BAKTweaks.log` next to the DLL usually says why.

Most importantly: **experiment**. BAK Tweaks is meant to provide tools, not recipes.

## Credits

Thanks to **Frans Bouma** for his help.
