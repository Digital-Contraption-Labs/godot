# Digital Contraption Labs' Godot

Godot with a faster mobile renderer for standalone headsets such as the Quest 3. Only the Android library differs: projects
keep using the official editor of the same version.

| Branch | What |
|---|---|
| `master` | Godot's own, unchanged |
| `dcl/4.8` | `4.8-stable` and our commits, one for each change |

## Building the Android library

Needs what [Godot's guide](https://docs.godotengine.org/en/4.8/engine_details/development/compiling/compiling_for_android.html) asks for.

    scons platform=android target=template_release arch=arm64 production=yes swappy=no

The result is `platform/android/java/lib/libs/release/arm64-v8a/libgodot_android.so`. To use it in a project that has Godot's
Android build template installed, put it in place of `jni/arm64-v8a/libgodot_android.so` in
`android/build/libs/release/godot-lib.template_release.aar` (a zip file), and export again.

## What to know

- Drawing straight into the headset's image needs MSAA and no tonemapping, glow or adjustments. With them Godot's usual way is
  used. The project setting `rendering/mobile_renderer/direct_output` turns it off.
- The branch was tried as a whole, on Quest 3.
- A new Godot version gets a new branch from its stable tag. Our commits are carried over, without those Godot no longer needs.

## Sending changes to Godot

The commits on `dcl/4.8` were written with AI. Godot's
[rules](https://contributing.godotengine.org/en/latest/development/contribution_rules.html) do not accept such code, so they
must not be sent as pull requests. A commit made with AI ends with "Authored with Assistance from AI"; one without that line
was written by a person.
