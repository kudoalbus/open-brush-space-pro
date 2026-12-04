# Open Brush for PICO Space Pro

[简体中文](README.zh-CN.md) · [Upstream Open Brush](https://github.com/icosa-foundation/open-brush/tree/3dc499ad392bdb5df13f62d5da2af6b87911b4c1)

This community build keeps the Unity painting application and uses Android OpenXR on PICO Space Pro. In **Extras → Environment → Passthrough**, the headset composites the room behind your strokes. The app uses the system passthrough layer and does not request raw camera frames for this feature.

## Downloads and validation

The release includes two ARM64 APKs. The Gamma build (`OpenBrush-SpacePro-OpenXR.apk`) was tested on a Space Pro. The tester confirmed startup and passthrough and reported washed-out virtual content in both opaque and passthrough environments. The Linear build (`OpenBrush-SpacePro-OpenXR-Linear.apk`) addresses that report as a comparison build. Its visual result still needs headset verification. Controller and hand bindings were reviewed in source. No new input bindings were added.

Both APKs use the same local Android debug signing certificate and package ID, `foundation.icosa.openbrush`. To update between these builds, run `adb install -r OpenBrush-SpacePro-OpenXR-Linear.apk`. An official installation signed by a different certificate can prevent an in-place update. Export your sketches before uninstalling any existing installation.

## Changes from upstream

- The Android OpenXR build explicitly enables the existing FB passthrough feature and Unity composition layers. The environment panel and its prefab retain their upstream behavior.
- The runtime checks that OpenXR enabled `XR_FB_passthrough` before selecting its passthrough layer. The existing environment-blend fallback remains available.
- The Linear revision changes the Unity project color space from Gamma to Linear, with linear light intensity recorded in the graphics settings. This is project-wide and can affect lighting and brush appearance. The change does not adjust headset brightness or camera exposure.

In upstream [release 2.32.0](https://github.com/icosa-foundation/open-brush/releases/tag/2.32.0), the Pico APK selected the PXR loader and OpenGL ES 3, while the OpenXR APK selected the Unity OpenXR loader. The tester reported that only the OpenXR build launched on Space Pro. The precise failure point in the older Pico APK has not been verified. [Historical build code](https://github.com/icosa-foundation/open-brush/blob/2.32.0/Assets/Editor/BuildTiltBrush.cs)

## Build on Windows

Install Unity **6000.6.0f1** with Android Build Support, OpenJDK, the SDK and NDK. Install Android SDK Platform 35 in the SDK used by Gradle. From the repository root in PowerShell, run the following with the desired revision checked out. The branch tip builds Linear. Its preceding passthrough commit builds Gamma.

```powershell
$editor = 'C:\Program Files\Unity\Hub\Editor\6000.6.0f1\Editor\Unity.exe'
& $editor -batchmode -quit -projectPath $PWD.Path -buildTarget Android -logFile "$PWD/build-space-pro.log" -executeMethod BuildTiltBrush.CommandLine -btb-target Android -btb-display OpenXR -btb-out "$PWD/OpenBrush-SpacePro.apk" -btb-il2cpp
```

See the [upstream README](../../README.md), [authors](../../AUTHORS) and [Apache License 2.0](../../LICENSE). Third-party components retain their respective notices and licenses.
