# Motion Capture System (Unreal Engine)

> Captures body and face motion from video and retargets it to an Unreal Engine character in real time.

This is the full version of the webcam motion-capture project and includes the MediaPipe4U and GStreamer plugin files.

## How it works

Webcam or video → GStreamer → MediaPipe4U pose and face tracking → Live Link / Control Rig → character

## Files

- `mediapipeline4u.uproject` - Unreal project
- `Content/level/` - project levels, including `openworld` and `csv_animation`
- `Source/mediapipeline4u/` - C++ module
- `Config/` - project settings
- `Plugins/MediaPipe4U/` - core MediaPipe integration
- `Plugins/MediaPipe4UMotion/` - motion solving
- `Plugins/MediaPipe4ULiveLink/` - Live Link facial data
- `Plugins/MediaPipe4UBVH/` - BVH motion files
- `Plugins/MediaPipe4UNvAR/` - NVIDIA AR support
- `Plugins/GStreamer/`, `Plugins/MediaPipe4UGStreamer/` - video input

## Getting started

```bash
git clone --depth 1 https://github.com/DURKESH-KUMAR/Motion-Capture-System-using-Unreal-Engine.git
cd Motion-Capture-System-using-Unreal-Engine
```

The repository is large (about 1.9 GB), so `--depth 1` skips the older history.

1. Install Unreal Engine **5.5** and Visual Studio 2022 with the **Game development with C++** workload.
2. Right-click `mediapipeline4u.uproject` and choose **Generate Visual Studio project files**.
3. Open `mediapipeline4u.uproject`, let Unreal build the `mediapipeline4u` module when asked, then press **Play**.

Install the GStreamer runtime for video input. MediaPipe4U is a third-party plugin with its own licence terms.

## Related project

[Motion-Capture-System-Unreal-Engine](https://github.com/DURKESH-KUMAR/Motion-Capture-System-Unreal-Engine) - the same project without plugins

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
