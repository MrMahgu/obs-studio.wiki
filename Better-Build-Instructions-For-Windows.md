## Prerequisites
* Windows 10 1909+ (or Windows 11)
* Visual Studio 2022 (at least Community Edition)
  * Windows 10 SDK (minimum 10.0.20348.0)
  * C++ ATL for latest v143 build tools (x86 & x64)
* Git for Windows
* CMake 3.24 or newer

## Configure Build Project

1. Clone the repository including **submodules**:

    `git clone --recursive https://github.com/obsproject/obs-studio.git`

2. Set current directory to `obs-studio`
3. Check available CMake presets: `cmake --list-presets`
4. Select the `windows-x64` preset: `cmake --preset windows-x64`
    - Available and supported architectures are: `x64`
      - x86 (32-bit) builds of obs-studio are no longer supported
    - Any other CMake variables can be provided as usual and can also override variables set by the preset if necessary

## Build obs-studio

1. Open the Visual Studio solution file in the generated build directory (`build_x64\obs-studio.sln`)
    1. Alternatively, open from command line `start build_x64\obs-studio.sln`
2. Select the build configuration that you want to build (Debug, MinSizeRel, Release, RelWithDebInfo)
3. Press `<Control>+<Shift>+<B>` to build the solution (Build -> Build Solution)
   1. Alternatively, press `<F5>` to build and run it (Debug -> Start Debugging)

Alternatively the project can also be built on the command line (cmd/powershell):

1. Make sure the current directory is set to the `obs-studio` source code directory (if you continued from "Configuring Build Project" above, you are already there)
2. Run `cmake --build --preset windows-x64`
   1. Set build type `cmake --build --preset windows-x64 --config <Debug|Release|RelWithDebInfo|MinSizeRel>`
3. Change into build target directory via `cd build_x64\rundir\<Debug|Release|RelWithDebInfo|MinSizeRel>\bin\64bit\`
3. Run the app via `obs64.exe`

### Complete `Release` configure and build and run example
```
cmake --preset windows-x64
cmake --build --preset windows-x64 --config Release --parallel
cd build_x64\rundir\Release\bin\64bit\
obs64.exe
```

## Custom Build Options

Custom build options can be provided to CMake. You can either:

* Specify them directly as cache variables
  * From command line when Configuring Build Project: `cmake --preset windows-x64 -DENABLE_BROWSER:BOOL=OFF`)
  * In the CMake GUI 
* Override them in a CMake User Preset specified in your local CMakeUserPresets.json

### OBS Build Options

| Variable  | Description | Default | OS  |
|-----------|-------------|---------|-----|
| ENABLE_UI | Enable building with UI (main OBS application) | `ON` | All |
| ENABLE_SCRIPTING | Enable scripting functionality (Lua and/or Python) | `ON` | All |
| OBS_VERSION_OVERRIDE | Specify OBS version for configured build | Most recent Git tag | All |
| OBS_BUILD_NUMBER | Continuous build number for configured build | Automatically incremented on local builds | All |
| ENABLE_CCACHE | Enable compiler acceleration with ccache | `OFF` | All |
| ENABLE_SPARKLE_UPDATER | Enable updater | `ON` | All |


### OBS Feature Options

| Variable  | Description | Default | OS  |
|-----------|-------------|---------|-----|
| ENABLE_PLUGINS | Enable building with plugins | `ON` | All |
| ENABLE_WHATSNEWS | Enable WhatsNew dialog | `ON` | All |

### OBS Module Options

| Variable  | Description | Default | OS  |
|-----------|-------------|---------|-----|
| ENABLE_AJA | Enable building with AJA NTV2 support | `ON` | All |
| ENABLE_COREAUDIO_ENCODER | Enable support for CoreAudio encoder | `ON` | Windows (cannot be disabled on macOS) |
| ENABLE_DECKLINK | Enable building with Decklink support | `ON` | All |
| VIRTUALCAM_GUID | Specify global unique identifier (GUID) for Virtual Camera Plugin | None | Windows |
| ENABLE_BROWSER | Enable buidling Browser Source plugin | `ON` | All |
| ENABLE_BROWSER_SHARED_TEXTURE | Enable building Browser Source plugin with shared texture support | `ON` | Windows and macOS |
| ENABLE_BROWSER_PANELS | Enable building Browser source plugin with support for browser panels | `ON` | All |
| ENABLE_FFMPEG_LOGGING | Enable more verbose logging for FFmpeg-based operations | `OFF` | All |
| ENABLE_NEW_MPEGTS_OUTPUT | Use native SRT/RIST mpegts output | `ON` | All |
| ENABLE_SPEEXDSP | Enable noise suppression using SpeexDSP | `ON` | All |
| ENABLE_RNNOISE | Enable noise suppression using RNNoise | `ON` | All |
| ENABLE_NVAFX | Enable noise supporession using NVidia Audio Effects SDK | `ON` | Windows |
| ENABLE_LIBFDK | Enable building support for Fraunhofer AAC codec | `OFF` | All |
| ENABLE_RTMPS | Enable support for TLS-based RTMP connections | `AUTO` | All |
| NABLE_SERVICE_UPDATES | Checks for service updates | `ON` | All |
| ENABLE_VST | Enable VST plugin support | `ON` | All |
| ENABLE_VST_BUNDLED_HEADERS | Enable building VST plugin with bundled headers | `ON` | All |
| ENABLE_SERVICE_UPDATES | Enable automatic streaming service updates | `OFF` | All |
| ENABLE_VLC | Enable support for VLC-based sources | `ON` | All |
| ENABLE_D3D12_HOOK | Enable capture hook for Direct3D 12-based games | `OFF` | Windows |
| ENABLE_IVCAM | Enable support for Realsense camera | `OFF` | Windows |
| ENABLE_VIRTUALCAM | Enable building support for OBS Virtual camera | `ON` | Windows |
| ENABLE_QSV11 | Enable building support for QSV11 | `ON` | All |
| ENABLE_WEBRTC | Enable building support for WebRTC | `ON` | All |
| ENABLE_HVEC | Enable building support for HVEC encoders | `ON` | All |
| ENABLE_NATIVE_NVENC | Use native NVENC implementation | `ON` | All |
| ENABLE_COMPAT_UPDATES | Checks for capture compatibility data updates | `ON` | All |

### Complete custom build options configure example
```
cmake --preset windows-x64 -DENABLE_DECKLINK:BOOL=OFF -DENABLE_AJA:BOOL=OFF -DENABLE_QSV11:BOOL=OFF
```

## Install the Virtual Camera

If you want to use the Virtual Camera created by this build, you will have to run its install script and also remove the Virtual Camera from a standard OBS installation first:

* To uninstall the OBS Virtual Camera
    1. Close any applications that were using the OBS Virtual Camera.
    2. In the OBS Studio installation directory, run `data\obs-plugins\win-dshow\virtualcam-uninstall.bat` as administrator.

* To install an OBS Virtual Camera:

    1. In the OBS Studio artifact directory (for Visual Studio builds, this is `<BUILD DIRECTORY>/rundir/<CONFIG>`), run `data\obs-plugins\win-dshow\virtualcam-install.bat` as administrator.

**Don't forget to uninstall your build's virtual camera before cleaning/deleting your build files.**

## Integrating clang-format into Visual Studio

Use of `clang-format` is required for pull requests, and OBS targets the version shipped with Visual Studio 2022 17.9, `clang-format 17.0.3`. If you are using Visual Studio 2022 17.9, it should automatically format code for you.
