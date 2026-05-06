# Project Knowledge Index

## Three Main Topics

This project knowledge is organized into three main topics corresponding to three complementary repositories in the video pipeline interoperability ecosystem.

---

## 1. **SPOUT2PW** - Windows DirectX to Linux PipeWire Bridge

**File:** `SPOUT2PW_DOCUMENTATION.md`

**GitHub:** https://github.com/hoshinolina/spout2pw

**Purpose:** Bridges Spout2 video streams (Windows DirectX) into PipeWire streams (Linux native), enabling Windows apps running in Proton/Wine to send video directly to Linux OBS.

### Key Topics Covered

- **Installation & Setup** - How to install on various Linux distributions and setup with Steam/umu-launcher
- **Usage Modes** - Steam (Flatpak & native), umu-launcher, Proton version requirements
- **Configuration** - Launch options, Flatpak permissions, compatibility settings
- **Troubleshooting** - Common issues (slow FPS, transparency problems, GPU conflicts)
- **App-Specific Tips** - VTube Studio, VSeeFace configuration for transparency
- **Performance** - Latency characteristics, GPU memory usage, frame synchronization
- **Integration** - How it uses libfunnel internally for PipeWire stream creation

### Use Cases

- Stream Spout2 output from Windows apps directly to Linux OBS
- Avoid green screens and UI overlays in streaming setups
- Enable professional streaming workflows with Windows applications on Linux

---

## 2. **LIBFUNNEL** - PipeWire Video Stream Library

**File:** `LIBFUNNEL_DOCUMENTATION.md`

**GitHub:** https://github.com/hoshinolina/libfunnel

**Purpose:** High-level C library that simplifies creating PipeWire video streams with zero-copy DMA-BUF frame sharing. Analogous to Spout2 SDK (Windows) or Syphon (macOS) but for Linux.

### Key Topics Covered

- **Core Concepts** - Context creation, stream lifecycle, error handling
- **API Selection** - Graphics API integration (EGL, Vulkan, GBM, not GLX)
- **Stream Configuration** - Dimensions, formats, frame pacing modes, synchronization
- **Streaming Loop** - Dequeue/enqueue buffers, frame management, blocking behavior
- **Reconfiguration** - Runtime changes to stream properties, asynchronous behavior
- **Color Formats** - Premultiplied alpha, sRGB color space, correct rendering
- **Buffer Synchronization** - Explicit vs implicit sync, Nvidia support
- **API Reference** - Complete function documentation

### Frame Pacing Modes

1. **FUNNEL_ASYNC** (default) - Produce frames asynchronously to consumer
2. **FUNNEL_DOUBLE_BUFFERED** - Synchronous with double buffering
3. **FUNNEL_SINGLE_BUFFERED** - Synchronous with single buffering
4. **FUNNEL_SYNCHRONOUS** - On-demand pull-based frame pacing

### Use Cases

- Add PipeWire video output to native Linux applications
- Create zero-copy GPU frame sharing between graphics applications
- Implement professional video capture and streaming workflows
- Support multiple synchronized video streams

---

## 3. **OBS-PWVIDEO** - OBS Studio PipeWire Video Source Plugin

**File:** `OBS_PWVIDEO_DOCUMENTATION.md`

**GitHub:** https://github.com/hoshinolina/obs-pwvideo

**Purpose:** OBS Studio plugin that receives and displays PipeWire video streams. Works with any PipeWire producer (Spout2PW, libfunnel apps, etc.).

### Key Topics Covered

- **Installation** - Flathub, Fedora packages, building from source
- **Source Code Structure** - Plugin implementation, build system (CMake), configuration files
- **Target Selection** - How the plugin discovers and connects to PipeWire sources
- **Plugin Properties** - Source selection, double buffering configuration
- **PipeWire Integration** - Node creation, format negotiation, synchronization
- **Color Formats** - Supported formats, premultiplied alpha, color space
- **Building from Source** - CMake build process, platform-specific presets
- **Troubleshooting** - No sources available, choppy frames, connection loss
- **Platform Support** - Linux (primary), macOS, Windows

### Key Features

- ✅ No portal dependency (works in Flatpak with direct PipeWire permissions)
- ✅ Improved PipeWire video support (bugfixes, double buffering, lazy mode)
- ✅ Automatic source selection and reconnection
- ✅ Cross-platform build support (Linux, macOS, Windows)

### Use Cases

- Capture Spout2 video from Windows apps running via Spout2PW
- Receive video from native Linux apps using libfunnel
- Generic PipeWire video source capture in OBS
- Professional streaming with zero-copy GPU frame sharing

---

## Architecture & Data Flow

### Complete Pipeline

```
Windows App (DirectX/Spout2)
    ↓
Spout2PW (Wine/Proton bridge)
    ↓
libfunnel (PipeWire stream creation)
    ↓
PipeWire (Linux native audio/video server)
    ↓
OBS-PWVideo (OBS source plugin)
    ↓
OBS Studio (streaming/recording)
```

### Alternative Pipelines

**Native Linux Apps:**
```
Linux App (using libfunnel)
    ↓
PipeWire
    ↓
OBS-PWVideo
    ↓
OBS Studio
```

**Direct PipeWire Producers:**
```
Custom PipeWire Producer
    ↓
PipeWire
    ↓
OBS-PWVideo
    ↓
OBS Studio
```

---

## Key Concepts Across Topics

### Zero-Copy Frame Sharing

All three components work together to achieve zero-copy GPU frame sharing:
- **Spout2PW** - Extracts frames from Spout2 DirectX textures
- **libfunnel** - Manages DMA-BUF GPU buffers for efficient sharing
- **OBS-PWVideo** - Receives frames via DMA-BUF without CPU memory copies

### Premultiplied Alpha

Consistent handling of transparency:
- **Spout2PW** - Converts Spout2 alpha (often premultiplied) correctly
- **libfunnel** - Always uses premultiplied alpha
- **OBS-PWVideo** - Handles premultiplied alpha in all color formats

### PipeWire Registry

All components interact with PipeWire's registry:
- **Spout2PW** - Creates PipeWire video nodes from Spout2 streams
- **libfunnel** - Registers streams in PipeWire registry
- **OBS-PWVideo** - Enumerates and connects to registry nodes

### Frame Synchronization

Multiple synchronization strategies:
- **Async mode** - Producer-driven (used by Spout2PW with libfunnel)
- **Sync modes** - Consumer-driven (OBS controls frame rate)
- **Explicit sync** - Modern DRM sync objects (PipeWire 1.2.0+)
- **Implicit sync** - Traditional GPU synchronization

---

## Dependencies & Version Requirements

### Spout2PW
- **Wine/Proton:** 10+ (features only in Proton 10+)
- **PipeWire:** 1.2.7+ (recommended), 1.2.0+ (minimum for explicit sync)
- **libfunnel:** Included as subproject

### libfunnel
- **PipeWire:** 0.3.83+ (minimum for build), 1.2.0+ (for explicit sync)
- **libdrm:** For DMA-BUF support
- **Graphics SDK:** EGL or Vulkan depending on API choice

### OBS-PWVideo
- **OBS Studio:** 32.0.2+
- **PipeWire:** 0.3.83+ (tested with 1.2.4+)
- **libdrm:** For DMA-BUF support
- **Explicit sync:** PipeWire 1.2.0+ (preliminary), 1.6.0+ (full support)

---

## Getting Started Paths

### Path 1: Stream Windows Apps to Linux OBS

1. Install **Spout2PW** (see `SPOUT2PW_DOCUMENTATION.md`)
2. Install **OBS-PWVideo** plugin (see `OBS_PWVIDEO_DOCUMENTATION.md`)
3. Run Windows app with Spout2 output through Spout2PW
4. Add PipeWire Video source in OBS
5. Select the Spout2PW stream from the source list

### Path 2: Create Native Linux PipeWire Video Apps

1. Learn **libfunnel** API (see `LIBFUNNEL_DOCUMENTATION.md`)
2. Integrate libfunnel into your application
3. Create and configure video streams
4. Implement dequeue/enqueue frame loops
5. Capture video in OBS with OBS-PWVideo

### Path 3: Build OBS-PWVideo from Source

1. Clone OBS-PWVideo repository
2. Follow build instructions in `OBS_PWVIDEO_DOCUMENTATION.md`
3. Install to OBS plugin directory
4. Use like any other OBS-PWVideo installation

---

## Troubleshooting Quick Reference

### No video sources appearing in OBS-PWVideo

**Check:**
1. PipeWire daemon running: `systemctl --user status pipewire`
2. Producer app is running (Spout2PW or libfunnel app)
3. Producer node properties: `pw-cli list | grep Video`
4. OBS-PWVideo plugin installed correctly

### Video is choppy/dropping frames

**Try:**
1. Enable double buffering in OBS-PWVideo source properties
2. Verify frame rates match between producer and OBS
3. Update graphics drivers
4. Check for CPU/GPU bottlenecks

### Application crashes when using libfunnel

**Check:**
1. PipeWire daemon is running
2. Following API usage rules (threading, buffer management)
3. Always checking return codes for errors
4. Proper cleanup (destroy streams before context)

### Spout2PW not finding Proton

**Verify:**
1. Proton version is 10+ (check in Steam)
2. Launch option path is correct
3. Steam compatibility tool is set to Proton 10+
4. Flatpak-specific setup if using Flatpak Steam

---

## Additional Resources

### Repositories

**Original Author: Hoshino Lina**
- **Spout2PW:** https://github.com/hoshinolina/spout2pw
- **libfunnel:** https://github.com/hoshinolina/libfunnel
- **OBS-PWVideo:** https://github.com/hoshinolina/obs-pwvideo

**Note:** You have cloned these repositories locally and uploaded them to project knowledge for development reference. The source code in project knowledge is from the original author's repositories.

### Official Documentation

- **Spout2PW Wiki:** https://github.com/hoshinolina/spout2pw/wiki
- **libfunnel Docs:** https://libfunnel.readthedocs.io
- **OBS Studio:** https://obsproject.com

### External Projects

- **PipeWire:** https://pipewire.org
- **OBS Studio:** https://obsproject.com
- **Wine/Proton:** https://www.protondb.com
- **qpwgraph:** https://github.com/rncbc/qpwgraph (for manual stream connections)
- **GE-Proton:** https://github.com/GloriousEggroll/proton-ge-custom

### Related Standards

- **Spout2:** https://spout.zeal.co/
- **PipeWire Protocol:** https://pipewire.org/
- **DMA-BUF:** Linux kernel GPU memory sharing
- **DRM Sync Objects:** Explicit GPU synchronization

---

## Document Structure Summary

```
Project Knowledge
├── SPOUT2PW_DOCUMENTATION.md
│   ├── Installation (Steam, Flatpak, Linux Mint)
│   ├── Usage (Steam native/Flatpak, umu-launcher)
│   ├── Configuration (Launch options, Permissions)
│   ├── Troubleshooting (FPS, Transparency, GPU)
│   ├── Performance (Latency, Memory, Sync)
│   └── Integration (libfunnel under the hood)
│
├── LIBFUNNEL_DOCUMENTATION.md
│   ├── Core Concepts (Context, Streams, Error Handling)
│   ├── API Selection (EGL, Vulkan, GBM)
│   ├── Configuration (Dimensions, Formats, Modes)
│   ├── Streaming Loop (Dequeue/Enqueue, Blocking)
│   ├── Reconfiguration (Runtime Changes, Async Behavior)
│   ├── Color Formats (Premultiplied Alpha, sRGB)
│   ├── Synchronization (Explicit vs Implicit, Nvidia)
│   └── API Reference (Complete Function Documentation)
│
├── OBS_PWVIDEO_DOCUMENTATION.md
│   ├── Overview (Features, Differences from Built-in)
│   ├── Installation (Flatpak, Fedora, Building)
│   ├── Source Code (Structure, CMake, Build System)
│   ├── Target Selection (Enumeration, Uniqueness, Connection)
│   ├── Plugin Properties (Source List, Double Buffering)
│   ├── PipeWire Integration (Nodes, Formats, Sync)
│   ├── Color Formats (Supported, Premultiplied, Color Space)
│   ├── Troubleshooting (No Sources, Choppy, Connection Loss)
│   └── Platform Support (Linux, macOS, Windows)
│
└── PROJECT_KNOWLEDGE_INDEX.md (this file)
    ├── Three Main Topics Overview
    ├── Architecture & Data Flow
    ├── Key Concepts Across Topics
    ├── Dependencies & Version Requirements
    ├── Getting Started Paths
    └── Troubleshooting Quick Reference
```

---

## Maintenance Notes

These documentation files capture the state of the projects as of May 2026. Updates should be made when:

1. **New features** are added to any component
2. **API changes** occur in libfunnel or Spout2PW
3. **Version requirements** change (OBS, PipeWire, Proton)
4. **Build system changes** (CMake, Meson configurations)
5. **Troubleshooting solutions** are discovered
6. **Platform support** changes or improves

Each documentation file should be updated independently when its corresponding project changes.
