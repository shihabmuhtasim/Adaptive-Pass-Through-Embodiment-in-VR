# Pass-Through Embodiment on Meta Quest 3

**Godot 4.7.2 · GDScript · OpenXR**

Pick up a book, carry it across a virtual living room and draw on a whiteboard while seeing your own hands. This project explores how the edges of a real hand and the colour of the light on it affect how naturally it fits into a virtual scene.

![Neutral room with a bookcase, fireplace, reading chair and whiteboard](media/neutral.jpg)

| Warm | Cool |
| --- | --- |
| ![Warm amber light across the room](media/warm.jpg) | ![Cool blue light across the room](media/cool.jpg) |

These desktop renders show the same Godot scene from a fixed viewpoint. The headset reveals the live hand and upper-body cutouts.

## Research and team contributions

Our AR/VR course project builds on Waldow, Fuhrmann and Roth's [*Seeing the Real Me — Experiencing Real-Body Pass-Through Embodiment and Interaction*](https://doi.org/10.1109/VRW70859.2026.00375) (IEEE VR Workshops, 2026). The central idea is to show parts of the wearer's real body inside a virtual world. Our Quest implementation uses [tracked hand meshes](scripts/xr/hand_mesh_passthrough.gd) and [approximate upper-body shapes](scripts/xr/upper_body_mask.gd) to open windows onto the headset's live passthrough layer. The fit depends on tracking quality and how closely these shapes follow the body.

The [team project](https://github.com/bennaaym/pte-xr-project) combines room design, object interaction, body masks, three edge treatments and benchmarking tools. **Shihab Muhtasim's contribution** focused on [adaptive passthrough colour correction](https://github.com/bennaaym/pte-xr-project/pull/4). The goal was to address a visible mismatch when the virtual room changes colour but the physical room illuminating the user's hands stays the same.

Related research covers [presence and performance in VR](https://doi.org/10.1109/TVCG.2025.3549891) and [cutout rendering techniques using a virtual mirror](https://doi.org/10.1109/TVCG.2026.3680579).

## Try the interaction

1. On Quest, press **A** on the right controller to switch between the controller-only view and pass-through embodiment (PTE). Check the mode indicator.
2. In each mode, bring a book to the table, draw on the board and change the room lighting using the wall switches.
3. With PTE active, keep the lighting fixed and move your hand across the same background in each cutout mode. **Hard** gives a sharp outline. **Soft** blends the edge gradually. **Dithered** varies the density of tiny dots across that edge.
4. Hold your hands still and switch between **Neutral**, **Warm** and **Cool**. Then move towards the fireplace under Neutral to see how nearby light affects the tint.

## How adaptive lighting works

Imagine standing next to the fireplace in a cool room. The fire should soften the blue tint on your hands while the room still looks cool. The controller handles that trade-off in four steps.

1. **Estimate local colour.** About 10 times a second, the [lighting controller](scripts/lighting/room_lighting_controller.gd) averages ambient light with the key, fill, fireplace and reading lamp colours at each sampled point. A light's weight is its energy multiplied by a smooth range fade, divided by `0.25 + distance²`. A light outside its range contributes nothing.
2. **Estimate what the wearer sees.** The [passthrough controller](scripts/xr/passthrough_color_controller.gd) samples the palms, wrists and bases of three fingers. The red–blue difference gives a warm or cool value, with a small neutral band. Nearer points and points away from the screen edges count more. When no hand points are visible, it samples the expected hand area below and in front of the camera.
3. **Blend with the wall setting.** Cool, Neutral and Warm start at −1, 0 and +1. By default, local light contributes 65% and the preset contributes 35%. A small minimum keeps Warm and Cool from reversing near an opposing light. Tint Strength scales the result by 0.65. Neutral can still take on colour from nearby sources.
4. **Ease into the new colour.** Exponential smoothing closes about 95% of the gap in 0.35 seconds. The controller sends changes up to 30 times per second using two cached colour lookup tables. Near zero, it disables the filter.

The Quest compositor applies one shared tint to the visible passthrough layer. Both hands influence that tint, so the system cannot independently light each hand or recreate individual shadows.

## Evaluation

The [benchmark tools](benchmarks/README.md) compare three conditions on Quest 3S — PTE off, PTE with uncorrected colour, and PTE with adaptive colour. The repository includes analysis scripts. Device captures and measurement files remain local.

## Desktop setup

Install **Godot 4.7.2**, import `project.godot`, and press **F5**. No headset is required.

## Meta Quest 3 setup

For headset deployment, you also need OpenJDK 17, the Android SDK with Platform Tools, and a USB data cable. On Windows, install the Meta ADB driver.

1. In Godot, set the Java and Android SDK paths under **Editor Settings → Export → Android**.
2. Install the Godot 4.7.2 export templates under **Editor → Manage Export Templates**.
3. Select **Project → Install Android Build Template**.
4. Enable Developer Mode on the Quest, connect it via USB, and accept the USB debugging prompt.
5. In Godot, select **Remote Deploy** and choose your Quest 3.
