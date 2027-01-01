# Digital Contraption Labs' Godot

Godot with a faster mobile renderer for standalone headsets such as the Quest 3 and the Steam Frame. Only the export
templates differ, the Android library and the Linux ARM64 program: projects keep using the official editor of the same
version.

| Branch | What |
|---|---|
| `master` | Godot's own, unchanged |
| `dcl/4.8` | `4.8-stable` and our commits, one for each change |

## What is on `dcl/4.8`

Twenty-six changes of our own, and seventeen of Godot's that `4.8-stable` does not have. The numbers are pull requests of
godotengine/godot.

| Change | From | Godot has it |
|---|---|---|
| Mobile renderer: draw straight into the XR render target | ours | no |
| OpenXR on Android: ask for plain sRGB swapchain images | ours | no |
| Mobile renderer: send instance data in push constants | ours | no |
| Mobile renderer: more specialized shader versions | ours | no |
| OpenXR: move a density map of Godot's own by how far the eyes look from its focus, not from the middle of the view | ours | no |
| Occlusion culling with two eyes: cast the rays from where the eyes' joined view starts, not from the head | ours | no |
| Vulkan: give a density map memory of its own, as Mesa's driver crashes when anything that shares it is unmapped | ours | no |
| XR: make Godot's own density map again only when it changes, not every frame | ours | no |
| Shadows: draw a light's again only when something in them changes, by its `shadow_caster_mask` | ours | no |
| Mobile renderer: leave out the lights that cannot light a pixel, and the reflections of a surface that has none | ours | no |
| Mobile renderer: look up the sky only where no reflection probe covers it | ours | no |
| Mobile renderer: a setting to draw opaque geometry from near to far | ours | no |
| Mobile renderer: keep the surfaces of what baked light falls on, instead of making them again every frame | ours | no |
| Shaders: don't wait for jobs that no thread is left to do | ours | no |
| Pipelines: a thread that has to draw with one that no thread has begun makes it itself, instead of waiting for all before it | ours | no |
| Mobile renderer: make pipelines ahead of time only for the kinds of view that are drawn | ours | no |
| Mobile renderer: a setting to make pipelines in the background, without holding up the loading of a mesh | ours | no |
| Jolt Physics: settings to split a physics step for fewer threads, and to run it on one while few bodies are awake | ours | no |
| RenderingDevice: draw into a view in the view's own format | ours | no |
| Mobile renderer: direct output in the target's format, with Vulkan only | ours | no |
| Mobile renderer: compile what a headset draws with ahead of time | ours | no |
| OpenXR on Android: antialiasing and debanding with plain sRGB images | ours | no |
| XR: show what SMAA and FSR 1 draw | ours | no: issue 123443 is open |
| Jolt Physics: don't stop the main thread while the worker threads are busy | ours | no |
| OpenXR with Vulkan: submit frames and hand them over on a thread of their own | ours | no |
| OpenXR: a least size for the picture with dynamic resolution | ours | no |
| Fix foveated rendering on Steam Frame | 124811 | no: open |
| Don't store discardable attachments in pipeline-only render passes | 125686 | no: closed, as it was written with AI |
| Mobile: Do not give alpha scissor surfaces a blending pipeline | 125558 | yes, for 4.9 |
| Unlink a Dependency from its trackers in release builds too | 125562 | yes, for 4.9 |
| Resize Vulkan pipeline cache array to the actual reported size | 125598 | yes, for 4.9 |
| Avoid excessive copies of re-SPIRV data during shader creation | 126623 | yes, for 4.9 |
| Fix get_cull_mode_from_cull_variant constructing an on-stack table | 126456 | yes, for 4.9 |
| Fix Vulkan validation error when creating 3D textures | 125636 | yes, for 4.9 |
| Fix oversized staging allocation for compressed textures | 126335 | yes, for 4.9 |
| use correct mesh lod for shadows when scale 3d is used | 125806 | yes, for 4.9 |
| Fix some Vulkan allocation issues | 125434 | yes, for 4.9 |
| Avoid calling `particles_is_inactive` in GPUParticles3D to avoid RenderingServer stalls | 126047 | yes, for 4.9 |
| Fix bugs and mismatches in object/draw call accounting | 126462 | yes, for 4.9 |
| Fix positional shadows redrawing every frame when no better atlas slot is free | 125577 | no: open |
| Take RenderingDevice ownership back after the render thread exits | 126350 | yes, for 4.9 |
| Queue `RenderingServer::tick()` and `pre_draw()` to the render thread | 125355 | yes, for 4.9 |
| Move rendering server thread loop to its own thread instead of using a pump task | 126599 | yes, for 4.9 |

## Building the Android library

Needs what [Godot's guide](https://docs.godotengine.org/en/4.8/engine_details/development/compiling/compiling_for_android.html) asks for.

    scons platform=android target=template_release arch=arm64 production=yes swappy=no

The result is `platform/android/java/lib/libs/release/arm64-v8a/libgodot_android.so`. To use it in a project that has Godot's
Android build template installed, put it in place of `jni/arm64-v8a/libgodot_android.so` in
`android/build/libs/release/godot-lib.template_release.aar` (a zip file), and export again.

## Building the Linux ARM64 export template

For the Steam Frame, which runs Linux builds on its ARM64 processor. It is built on Linux, x86-64, and WSL will do. With
what Godot's own are built with, the result is Godot's own template to within a few kilobytes:

- Godot's toolchain: `aarch64-godot-linux-gnu_sdk-buildroot.tar.bz2` of
  [godot-2026.05.x-1](https://github.com/godotengine/buildroot/releases/tag/godot-2026.05.x-1), unpacked, with
  `./relocate-sdk.sh` run in it once. Its `bin` goes first in `PATH`.
- SCons 4.10.1, and AccessKit: `python misc/scripts/install_accesskit.py`.
- `make`. GCC runs the link-time optimization through it, and on one core without it: over half an hour for four minutes.
- `wayland-scanner` (`libwayland-bin` on Ubuntu). Without it the build has no Wayland, and says so in one line.

    BUILD_NAME=dcl scons platform=linuxbsd arch=arm64 target=template_release production=yes

The result is `bin/godot.linuxbsd.template_release.arm64`: about ten minutes on 20 cores the first time, and five after a
change. A project uses it as the custom release template of a Linux preset for arm64, or in place of the program of a
build whose pack is beside it. `BUILD_NAME` is in the first line of a game's log, "Godot Engine v4.8.stable.dcl.<commit>",
and tells a build of ours from Godot's own.

**Build it with the tag's commit as its own, while projects are exported by the official editor:**

    git checkout 4.8-stable
    git diff 4.8-stable dcl/4.8 | git apply
    BUILD_NAME=dcl scons platform=linuxbsd arch=arm64 target=template_release production=yes

A game's baked shaders are found by the commit of the engine that baked them: the key of each has that commit's hash in
it, beside the shader's source. A template built from `dcl/4.8` as it is committed finds none of what the official editor
baked, and compiles every shader on the headset the first time the game runs. Built as above it finds all of them but
those whose source this branch changes, which is the mobile renderer's scene shader: that one is compiled on the headset,
once. Nothing is compiled there once the editor is built from this branch
too, and exports the game.

## What to know

- Drawing straight into the headset's image needs Vulkan, MSAA, and no tonemapping, glow, adjustments or debanding. With
  them Godot's usual way is used. The project setting `rendering/mobile_renderer/direct_output` turns it off.
- With direct output on, debanding on Android in XR has to be on in the project settings too. Turned on by a script it does
  nothing there, and says so.
- Drawing opaque geometry from near to far is off until a project asks for it, with the size of a step in meters. The official
  editor does not know the setting, so it goes into `project.godot` by hand: `mobile_renderer/near_to_far_step=0.5` under
  `[rendering]`. In one game on a Steam Frame, steps of 0.25 and 1 took as long as 0.5.
- Making pipelines in the background is off until a project asks for it, in the same way:
  `mobile_renderer/pipelines_in_background=true` under `[rendering]`.
- A physics step is split for all threads until a project asks for less, in the same way: `jolt_physics_3d/limits/max_threads`
  and `jolt_physics_3d/limits/single_thread_max_active_bodies` under `[physics]`.
- With Vulkan and OpenXR a thread of its own closes each frame's commands, submits them and calls `xrEndFrame`, while the
  thread that drew the frame goes on with the next one. On a Quest 3 this gave back 1.6 of its 11.1 ms, in a game whose
  scripts and drawing share one thread, and the picture came no later: the runtime's prediction stayed at 35 ms. Frames with
  composition layers or a foveated inset, or that are also shown in a window, are ended by the thread that drew them, as in
  Godot. The project setting `xr/openxr/end_frames_on_thread` turns it off.
- The shaders of a material that is made while the game runs are compiled on the headset, unless they are in its cache.
  The first picture that shows it waits for that. Make such materials while a level loads.
- A headset with dynamic resolution lowers the picture's resolution after frames that came late for any reason, also when
  only the processor was busy. On a Quest 3, two seconds of slow frames while a level loads are enough for half the
  recommended width and height, and text cannot be read then. `xr/openxr/minimum_render_region_scale` is the least that is
  drawn, as a part of what the game asked for in each direction: 0.8 until a project says otherwise, 1 for always all of it,
  and 0 for whatever the headset wants, as in Godot. The official editor does not know the setting either:
  `openxr/minimum_render_region_scale=0.9` under `[xr]`. With a higher one, a scene that really is too much for the graphics
  chip misses frames instead of getting softer.
- That least size counts where the vendors plugin sets the picture's size by `XR_META_recommended_layer_resolution`: on a Quest,
  and with SteamVR, so on a Steam Frame and on PC headsets too. Android XR changes the recommended size itself, and is left as
  it was. A game can set another value for each platform with a feature tag (`openxr/minimum_render_region_scale.android`), or
  while it runs: `ProjectSettings.set_setting("xr/openxr/minimum_render_region_scale", 0.9)`.
- The last seven changes of our own in the table were tried on a Quest 3, and on a simulated headset
  ([Monado](https://monado.freedesktop.org) on Linux, x86-64) with Vulkan's validation layers: the mobile renderer with each
  kind of antialiasing, scaling and post effect, and Forward+ with some. The others were tried on a Steam Frame, but for the
  change to the shaders' jobs, which was tried on a Quest 3 only. Pipelines are made ahead of time by what both sides
  brought: with a headset for the formats that are really drawn into, and otherwise for the kinds of view that are drawn.
- A new Godot version gets a new branch from its stable tag. Our commits are carried over, without those Godot no longer needs:
  the table above says which those are.
- On a Steam Frame, foveated rendering saves time only with 124811 and 125686 and the headset's own map together: the
  project settings `xr/openxr/foveation_level` above 0 and `xr/openxr/foveation_with_subsampled_images` off. With either
  alone a frame takes longer than with neither. Measured in one game at MSAA 2x and 1728 pixels an eye, with the map at its
  highest level and not following the eyes, as the graphics chip's median time for a frame: 8.4 ms with Godot's own
  template, 6.9 ms with those two changes, and 6.3 ms with all of this branch.
- The map has to follow the eyes there (`xr/openxr/foveation_eye_tracked`, on by default). At its highest level it is
  plainly seen when it does not, and not seen when it does.

## Sending changes to Godot

Our own commits on `dcl/4.8` were written with AI. Godot's
[rules](https://contributing.godotengine.org/en/latest/development/contribution_rules.html) do not accept such code, so they
must not be sent as pull requests. A commit made with AI ends with "Authored with Assistance from AI"; one without that line
was written by a person. A commit taken from Godot's own repository keeps its author, and says which commit and which pull
request it is.
