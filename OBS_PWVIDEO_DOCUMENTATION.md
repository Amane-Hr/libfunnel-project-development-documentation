# OBS-PWVideo Documentation

**Original Repository:** https://github.com/hoshinolina/obs-pwvideo

**Project Knowledge:** Source code indexed from the original author's repository

**Note:** Source code is from the original author (Hoshino Lina). You have cloned this repository and uploaded it to project knowledge for development reference.

## Overview

OBS-PWVideo is a fork of the upstream OBS PipeWire video code, modified to work as a generic video source. It functions as the video counterpart to the JACK audio source and serves a similar purpose to Spout2 (Windows) and Syphon (macOS) sources on Linux.

It is designed to work with apps that can send video using PipeWire, such as those using libfunnel or Spout2PW.

### Key Features

- **No portals required** - Works in Flatpak with direct PipeWire permissions
- **Improved PipeWire video support** - Bugfixes, double buffering support, lazy mode for pull-based frame pacing
- **Arbitrary PipeWire source selection** - Select any PipeWire video source and auto-reconnect without user action
- **Cross-platform** - Supports Linux, macOS, and Windows builds

### Differences from Built-in OBS PipeWire Support

1. **No portal dependency** - This still works in Flatpak as Flatpak already has PipeWire permissions for JACK source
2. **Improved video support** - Bugfixes, double buffering support, lazy mode for pull-based frame pacing
3. **Source selection** - Support for selecting arbitrary PipeWire video sources and auto-reconnect

### Why Not Portals?

While portals are a great concept, xdg-desktop-portal doesn't currently support this use case well. It would require:
1. Implementation of App-to-App Media Sharing
2. Session resume refactoring for robustness and reliability
3. Support for coarse-permissioned "user-managed" mode for power users managing connections manually (e.g., with qpwgraph)

When these features land in xdg-desktop-portal, this plugin will be archived.

---

## Dependencies

### Minimum Requirements

- **OBS Studio:** 32.0.2+
- **PipeWire:** 0.3.83+ (tested with 1.2.4+)
- **libdrm:** For DMA-BUF buffer support

### Explicit Sync Support

- **Preliminary explicit sync:** Requires PipeWire 1.2.0+
- **Full explicit sync:** Requires PipeWire 1.6.0+ (not yet released nor implemented)

---

## Building from Source

### Quick Start

```bash
# Configure with Ninja
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo

# Build
cmake --build build -j

# Install manually
mkdir -p ~/.config/obs-studio/plugins/obs-pwvideo/bin/64bit
mkdir -p ~/.config/obs-studio/obs-pwvideo/data
cp build/obs-pwvideo.so ~/.config/obs-studio/plugins/obs-pwvideo/bin/64bit/
cp data/* ~/.config/obs-studio/obs-pwvideo/data/
```

### Build System

- **Primary:** CMake (>=3.28)
- **Secondary:** Meson (for subprojects like libfunnel)

### Build Presets

Available CMake presets for different platforms:
- `macos`
- `windows-x64`
- `ubuntu-x86_64`

### Dependencies to Install

**Ubuntu/Debian:**
```bash
apt install cmake ninja-build pkg-config libobs-dev libpipewire-0.3-dev libdrm-dev
```

**Fedora:**
```bash
dnf install cmake ninja-build pkg-config libobs-devel pipewire-devel libdrm-devel
```

---

## Installation

### OBS Flatpak

OBS-PWVideo is available on Flathub:

```bash
flatpak install com.obsproject.Studio.Plugin.OBSPWVideo
```

Or search for **OBSPWVideo** in your software manager.

### Fedora

```bash
sudo dnf install obs-studio-plugin-pwvideo
```

### Other Distributions

- Try the binary package from [obs-pwvideo releases page](https://github.com/hoshinolina/obs-pwvideo/releases)
- Or build it yourself (see Building from Source section)
- A portable build is coming soon

---

## Source Code Structure

### Main Implementation Files

#### Plugin Core
- **`src/plugin-main.c`** - OBS source registration, target enumeration, PipeWire registry callbacks
  - Defines `pipewire_video_capture` structure
  - Implements source lifecycle (create, destroy, update, properties)
  - Target enumeration and selection logic
  - PipeWire registry event handlers
  - Double-buffering option

- **`src/pipewire.c`** - PipeWire stream handling
  - Stream lifecycle and initialization
  - Buffer management and frame processing
  - Format negotiation and capabilities querying
  - DMA-BUF support with explicit/implicit sync
  - Synchronization with consumer

- **`src/pipewire.h`** - Stream API declarations
  - `obs_pipewire` - PipeWire connection context
  - `obs_pipewire_stream` - Video stream instance
  - Stream lifecycle functions
  - Format information structures

- **`src/formats.c` & `src/formats.h`** - Format support
  - Color format definitions
  - Format negotiation helpers
  - SPA format definitions

### Build Configuration

#### CMake Files
- **`CMakeLists.txt`** - Main build configuration
  - Requires OBS Studio 32.0.2+
  - Requires PipeWire 0.3.83+
  - Finds and links libdrm
  - Targets Linux, macOS, Windows

- **`cmake/common/bootstrap.cmake`** - Plugin initialization
  - Reads `buildspec.json`
  - Sets `PLUGIN_*` variables
  - Defines plugin metadata

- **`cmake/common/compiler_common.cmake`** - Compiler settings
  - C17/C++17 standards
  - Clang warning flags
  - Compiler-specific optimizations

- **`cmake/linux/defaults.cmake`** - Linux defaults
  - GNUInstallDirs
  - DEB packaging configuration
  - libobs discovery

- **`cmake/linux/helpers.cmake`** - Linux build helpers
  - Target installation
  - Resource handling
  - Plugin directory setup

- **`cmake/macos/defaults.cmake`** & **`helpers.cmake`** - macOS build support
  - Code signing configuration
  - RPATH handling
  - Bundle creation
  - Installation paths

- **`cmake/windows/defaults.cmake`** & **`helpers.cmake`** - Windows build support
  - Plugin installation for OBS
  - PDB file handling
  - Compiler-specific settings

#### Other Build Files
- **`buildspec.json`** - Plugin metadata
  - Plugin name: `obs-pwvideo`
  - Version: 0.2.4
  - Author: Hoshino Lina
  - Dependencies: OBS Studio 32.0.2

- **`CMakePresets.json`** - Cross-platform build presets
  - Presets for macOS, Windows (x64), Ubuntu (x86_64)
  - Configures build type, compiler, architecture

### Resource Files

- **`data/`** - OBS plugin resource files
  - Localization strings
  - UI resources
  - Plugin metadata

### CI/CD

- **`.github/workflows/build-project.yaml`** - GitHub Actions CI/CD
  - Runs on Ubuntu 24.04
  - Builds for multiple platforms
  - Publishes releases

- **`.github/scripts/package-ubuntu`** - Ubuntu packaging script
  - Creates DEB packages
  - Generates source tarballs
  - Archives build artifacts

---

## Plugin Configuration

### Target Selection

The plugin implements a sophisticated target selection system that enumerates PipeWire nodes and allows manual source selection.

#### Target Enumeration

The plugin discovers targets by requiring:
- `media.type == "Video"`
- `media.class == "Stream/Output/Video"`
- `media.role == "Production"` or unset (backwards compatibility)

This filters out physical devices and desktop capture streams.

#### Target Identification

Each target is identified by:
1. **Unique targets:** By node name (`node.name`)
2. **Duplicate targets:** By serial number (`node.serial`) to distinguish between multiple streams with the same name

The plugin automatically handles:
- Target uniqueness tracking
- Serial number assignment
- Duplicate detection and suffix numbering
- Target state changes (removed/reappeared)

#### Connection Modes

When a target changes status:
- **Unique target removed:** Marked as "gone" but kept in list if currently selected
- **Duplicate target removed:** If only one duplicate remains, it becomes unique
- **Target reappears:** Automatically restored to previous list position if it was unique

### Double Buffering

An optional setting in source properties for improved frame pacing:
- **Enabled:** Uses double buffering for smoother frame delivery
- **Disabled:** Single buffer mode for lower latency

---

## Plugin Properties

### Source Settings

When you add an OBS-PWVideo source, the properties panel includes:

1. **Source Selection List** - Dropdown showing all available PipeWire video sources
   - "No autoconnect" option to disable automatic connection
   - Friendly names for user identification
   - Serial numbers shown for duplicate names
   - Automatic migration to unique identifiers when duplicates are resolved

2. **Double Buffering** - Toggle for frame buffering mode
   - Improves smoothness with consumer rate fluctuations
   - Adds latency (one frame)
   - Useful when consumer frame rate isn't constant

---

## PipeWire Integration

### Stream Properties

The plugin creates PipeWire nodes with:
- **Node name:** `obs_pwvideo.<uuid>` (unique per source instance)
- **Media type:** `Video`
- **Media category:** `Capture`
- **Media role:** `Production`
- **Request support:** Enabled for advanced sync negotiation

### Format Negotiation

The plugin negotiates formats with producers based on:
- Source capabilities
- Consumer output flags (async vs. sync)
- Available color formats
- DMA-BUF support and modifiers
- Graphics backend capabilities (Vulkan, OpenGL, software)

### Synchronization Modes

#### Async (Video Input Mode)

Default mode for sources that render asynchronously. The plugin:
- Accepts frames as they arrive
- Doesn't block producer
- May skip frames if consumer can't keep up
- Minimal latency

#### Synchronous (Pull Mode)

For pull-based frame pacing:
- Consumer (OBS) controls frame delivery rate
- Producer waits for consumer request
- Zero dropped/duplicated frames
- Eliminates async timing issues

### Buffer Management

The plugin manages:
- Multiple video buffers to avoid blocking
- DMA-BUF for zero-copy GPU frame sharing
- Shared memory buffers for CPU-side rendering
- Explicit and implicit synchronization

---

## Color Formats and Rendering

### Supported Formats

The plugin supports formats based on:
- Source capabilities
- Consumer requirements
- Graphics API available to renderer

**Important:** Alpha is always premultiplied. This ensures correct blending and transparency throughout the pipeline.

### Color Space

Formats use appropriate color spaces:
- **sRGB:** For standard color rendering with gamma correction
- **Linear:** For linear color spaces where applicable

---

## Troubleshooting

### No Sources Available

**Symptom:** Source list is empty

**Causes:**
1. No PipeWire producer is running
2. PipeWire daemon not running
3. Producer not configured with correct node properties

**Solution:**
1. Ensure PipeWire daemon is running: `systemctl --user status pipewire`
2. Launch your producer app (e.g., Spout2PW + Windows app)
3. Check producer node properties with `pw-cli list | grep "Video"`

### Choppy/Dropped Frames

**Symptom:** Video stutters or frames are dropped

**Causes:**
1. Consumer/producer frame rate mismatch
2. Double buffering disabled when needed
3. Graphics backend issue

**Solutions:**
1. Enable double buffering in source properties
2. Check frame rates match between producer and OBS
3. Verify graphics drivers are up to date

### Connection Loss

**Symptom:** Source disconnects randomly

**Causes:**
1. Producer crashes or restarts
2. PipeWire daemon crash
3. Network-related issues (unlikely on local machine)

**Solutions:**
1. Auto-reconnect should handle producer restarts
2. Restart PipeWire daemon: `systemctl --user restart pipewire`
3. Check system logs for errors

### Wrong Color/Format

**Symptom:** Colors are incorrect or inverted

**Causes:**
1. Incorrect color space negotiation
2. Wrong color format selected
3. Producer sending wrong format

**Solutions:**
1. Try different format if possible (may require plugin changes)
2. Verify producer is sending correct color format
3. Check producer color space settings

---

## Integration Examples

### With Spout2PW

1. Launch Windows app with Spout2 output under Spout2PW
2. In OBS, add PipeWire Video source
3. Select the Spout2PW stream from the source list
4. Adjust double buffering as needed
5. Configure video settings (size, format)

### With libfunnel-based Apps

1. Launch native Linux app using libfunnel to send video
2. In OBS, add PipeWire Video source
3. Select the app's stream from the list
4. Video should appear with automatic format negotiation

### With Custom PipeWire Producers

Any application that:
- Creates PipeWire video nodes
- Sets `media.type="Video"`, `media.class="Stream/Output/Video"`
- Optionally sets `media.role="Production"`

Can be captured with OBS-PWVideo.

---

## Performance Characteristics

### Zero-Copy Benefits

- Uses DMA-BUF for GPU-to-GPU frame sharing
- No CPU memory copies for GPU-resident frames
- Minimal latency for frame delivery

### Latency

- **Typical:** ~one frame (depends on double buffering setting)
- **With sync mode:** Near real-time when consumer drives frame rate
- **Best case:** Zero latency possible with perfect sync and no buffering

### CPU Usage

- Minimal CPU overhead (mainly event processing)
- Most work happens on GPU via DMA-BUF
- Async mode has lower CPU usage than sync modes

### GPU Memory

Uses multiple buffers to avoid blocking:
- Typical: 3-5 frames worth of GPU memory
- Configurable via stream mode settings
- More than pure software capture but enables zero-copy

---

## Platform Support

### Linux (Primary)

- ✅ Full support
- ✅ All features (async, sync, DMA-BUF, explicit sync)
- ✅ Both Wayland and X11
- ✅ Flatpak support via direct PipeWire permissions

### macOS

- ✅ CMake build support
- ✅ Xcode project generation
- ✅ Code signing and bundling
- ⚠️ PipeWire support limited (experimental)

### Windows

- ✅ CMake build support
- ✅ Visual Studio project generation
- ✅ MSVC compiler support
- ⚠️ PipeWire on Windows limited (requires special setup)

---

## Credits

The PipeWire code is based on the upstream OBS source code. Contributors include:
- Georges Basile Stavracas Neto
- tytan652
- columbarius
- Kurt Kartaltepe
- Wim Taymans
- PatTheMav
- Ivan Molodetskikh
- And many others
- **Current maintainer:** Hoshino Lina

---

## Additional Resources

- **GitHub Repository:** https://github.com/hoshinolina/obs-pwvideo
- **OBS Studio:** https://obsproject.com
- **PipeWire:** https://pipewire.org
- **Spout2PW:** https://github.com/hoshinolina/spout2pw
- **libfunnel:** https://github.com/hoshinolina/libfunnel
- **Flathub:** https://flathub.org/apps/com.obsproject.Studio.Plugin.OBSPWVideo
