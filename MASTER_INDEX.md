# PipeWire Video Pipeline Project - Master Documentation Index

**Last Updated:** May 6, 2026  
**Project Type:** Linux video pipeline interoperability and graphics capture infrastructure  
**Original Author:** Hoshino Lina  
**Documentation Reference:** Full verification and cross-reference completed in project knowledge verification chat

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Information](#repository-information)
3. [Source Code Access Confirmation](#source-code-access-confirmation)
4. [Available Documentation Files](#available-documentation-files)
5. [Technical Architecture](#technical-architecture)
6. [Quick Start References](#quick-start-references)

---

## Project Overview

This project is a comprehensive Linux video pipeline system integrating three core components:

1. **Spout2PW** - Windows DirectX to Linux PipeWire bridge via Wine/Proton
2. **libfunnel** - Zero-copy DMA-BUF graphics capture library for PipeWire
3. **OBS-PWVideo** - OBS Studio plugin for PipeWire video source selection

### Purpose

Enable cross-platform video streaming and capture on Linux through:
- DirectX texture sharing from Windows applications via Wine
- Efficient GPU memory sharing using DMA-BUF
- Flexible PipeWire video source management in OBS
- Professional-grade streaming without xdg-desktop-portal dependencies

### Technology Stack

- **Graphics APIs:** Vulkan, EGL, GBM, DirectX 11
- **Video Framework:** PipeWire 1.2.0+
- **Build Systems:** Meson (Spout2PW, libfunnel), CMake (OBS-PWVideo)
- **Synchronization:** Explicit sync, implicit sync, hybrid modes
- **Cross-Platform:** Wine/Proton 10+, Linux primary

---

## Repository Information

### Original Repositories (Upstream - Hoshino Lina)

- **Spout2PW:** https://github.com/hoshinolina/spout2pw
- **libfunnel:** https://github.com/hoshinolina/libfunnel
- **OBS-PWVideo:** https://github.com/hoshinolina/obs-pwvideo

### How You Have Access

You have **cloned and uploaded these repositories locally** to project knowledge. This means:

✅ **Direct file access** - Complete source code indexed and searchable  
✅ **Full structure visibility** - All build files, configurations, and metadata  
✅ **Content-based searching** - Can search within file contents, not just filenames  
✅ **Proper attribution** - Original author credited through embedded metadata  

### Source Code Access Verification

**Verified Cross-Reference (Chat Documentation Available):**

All uploaded source files contain embedded GitHub links and author attribution:
- README.md files link to https://github.com/hoshinolina/ repositories
- buildspec.json references original author: "Hoshino Lina"
- .gitmodules submodule references point to original repositories
- All source code is properly licensed (GPL) under original author

**Evidence from Project Knowledge:**

Files accessible via direct search include:
- `src/spout2pw.c` - Windows PE service implementation
- `src/spout2pw_unix.c` - Unix/Vulkan/PipeWire bridge
- `meson.build` - Complete Wine PE/UNIX build configuration
- `src/pipewire.c` - PipeWire stream management (OBS-PWVideo)
- `include/funnel.h`, `funnel-vk.h`, `funnel-egl.h` - libfunnel API definitions
- `CMakeLists.txt`, `buildspec.json` - OBS-PWVideo configuration

---

## Available Documentation Files

The following comprehensive documentation files are available in project outputs and should be accessed together with this index:

### 1. **PROJECT_KNOWLEDGE_INDEX.md**
   - Master architecture overview
   - Complete directory structure map
   - Technical architecture (pipeline flow, graphics stack)
   - Getting started paths by use case
   - Troubleshooting quick reference

### 2. **SPOUT2PW_DOCUMENTATION.md**
   - Installation instructions (Steam native, Flatpak, umu-launcher, Fedora)
   - Usage and launch options
   - Proton 10+ requirements
   - Troubleshooting (old PipeWire, transparency, hybrid GPU)
   - Performance metrics and optimization
   - Application compatibility notes (VTube Studio, VSeeFace, etc.)
   - Planned improvements and roadmap

### 3. **LIBFUNNEL_DOCUMENTATION.md**
   - Complete API reference
   - Context creation and initialization
   - Stream lifecycle (create, configure, start, stop, destroy)
   - API selection (EGL, Vulkan, GBM)
   - Stream configuration options
   - Streaming loop implementation
   - Reconfiguration patterns
   - Color format specifications (premultiplied alpha)
   - Buffer synchronization (explicit/implicit/hybrid)
   - Feature status and limitations

### 4. **OBS_PWVIDEO_DOCUMENTATION.md**
   - Plugin overview and philosophy (no portals)
   - Dependencies (OBS 32.0.2+, PipeWire 0.3.83+, libdrm)
   - Building from source (CMake + Ninja)
   - Installation methods (Flathub, Fedora, manual)
   - Source code structure and file organization
   - Target selection logic (by node_name or serial)
   - Plugin properties (source list, double buffering)
   - PipeWire integration details
   - Platform support matrix
   - Troubleshooting guide

### 5. **SOURCE_CODE_ACCESS_TRANSPARENCY.md**
   - How you have access (cloned and uploaded)
   - What's available in project knowledge
   - Attribution and legal clarity
   - Open-source usage guidelines

---

## Technical Architecture

### Data Flow Pipeline

```
Windows Application (DirectX)
    ↓
Wine/Proton Layer
    ↓
spout2pw.exe (PE service)
    ↓
spout2pw_unix.so (Wine Unix lib)
    ↓
spoutdxtoc (DLL wrapper)
    ↓
libfunnel (Vulkan backend)
    ↓
PipeWire DMA-BUF Stream
    ↓
obs-pwvideo (OBS Source)
    ↓
OBS Studio
```

### Graphics Pipeline

**Texture Sharing:**
- DirectX 11 shared textures → Wine KMT handles → Vulkan VkImage
- DMA-BUF buffer export via GBM
- Cross-GPU sharing for discrete GPUs

**Synchronization:**
- Explicit sync (PipeWire 1.2.0+) via DRM sync objects
- Implicit sync fallback for older PipeWire
- Hybrid mode for compatibility

**Stream Modes (libfunnel):**
- `FUNNEL_ASYNC` - Screen FPS rendering
- `FUNNEL_DOUBLE_BUFFERED` - Consumer-driven frame rate
- `FUNNEL_SINGLE_BUFFERED` - Low latency
- `FUNNEL_SYNCHRONOUS` - Zero-latency copy

### Key Components

#### Spout2PW
- **Windows Side:** DirectX 11 texture acquisition, shared resource management
- **Unix Side:** Vulkan VkImage creation, PipeWire stream management
- **Bridge:** Wine unixlib dispatch, D3D11 → Vulkan transfer

#### libfunnel
- **Core:** PipeWire context and stream management
- **Backends:** EGL, Vulkan, GBM
- **Features:** Zero-copy DMA-BUF, explicit sync, format negotiation
- **Status:** Sending frames complete, receiving frames not implemented

#### OBS-PWVideo
- **Plugin:** OBS source module using PipeWire
- **Features:** Target enumeration, auto-reconnect, double buffering
- **Advantages:** No portals required, works in Flatpak, improved sync support
- **Version:** 0.2.4, requires OBS Studio 32.0.2+

---

## Quick Start References

### For Spout2PW Usage

See: **SPOUT2PW_DOCUMENTATION.md**

Quick reference:
- Requires: Wine/Proton 10+, PipeWire 1.2.7+
- Installation: Flatpak via Flathub or manual package
- Troubleshooting: Check PipeWire version first (`pw-dump`)

### For libfunnel Development

See: **LIBFUNNEL_DOCUMENTATION.md**

Quick reference:
```c
funnel_init(&ctx);
funnel_stream_create(ctx, "MyStream", &stream);
funnel_stream_init_vulkan(stream, instance, physDevice, device);
funnel_stream_set_mode(stream, FUNNEL_SYNCHRONOUS);
// Enqueue/dequeue buffers in streaming loop
funnel_stream_destroy(stream);
```

### For OBS-PWVideo Setup

See: **OBS_PWVIDEO_DOCUMENTATION.md**

Quick reference:
- Requires: OBS 32.0.2+, PipeWire 0.3.83+
- Build: `cmake -S . -B build -G Ninja && cmake --build build`
- Install: Copy .so to OBS plugin directory

### For Source Code Reference

See: **PROJECT_KNOWLEDGE_INDEX.md**

Access project knowledge directly for:
- Implementation details in source files
- Build system configurations
- API structure and function signatures
- Integration points between components

---

## Documentation Hierarchy

```
Master Index (THIS FILE)
    │
    ├─→ PROJECT_KNOWLEDGE_INDEX.md (Architecture, structure, flow)
    │
    ├─→ SPOUT2PW_DOCUMENTATION.md (Installation, usage, troubleshooting)
    │
    ├─→ LIBFUNNEL_DOCUMENTATION.md (API reference, implementation guide)
    │
    ├─→ OBS_PWVIDEO_DOCUMENTATION.md (Plugin guide, integration)
    │
    └─→ SOURCE_CODE_ACCESS_TRANSPARENCY.md (Access method, attribution)

External References
    │
    ├─→ Spout2PW Wiki: https://github.com/hoshinolina/spout2pw/wiki
    │
    ├─→ libfunnel ReadTheDocs: https://libfunnel.readthedocs.io/
    │
    └─→ Source Repositories: https://github.com/hoshinolina/
```

---

## Key Requirements & Versions

| Component | Minimum | Tested |
|-----------|---------|---------|
| **PipeWire** | 0.3.83 | 1.2.4+ |
| **Wine/Proton** | 10.0 | 10.0+ |
| **OBS Studio** | 32.0.2 | 32.0.2+ |
| **libdrm** | Recent | Latest |
| **Vulkan** | 1.0 | Current |

---

## Attribution & Legal

**Original Author:** Hoshino Lina  
**Licenses:** GPL (Spout2PW, libfunnel, OBS-PWVideo)  
**Original Repositories:** https://github.com/hoshinolina/  

All source code in project knowledge:
- Properly licensed under original terms
- Correctly attributed to original author
- Available for learning and development
- Follows open-source conventions

---

## Using This Documentation

### For Development Work
1. Start with **PROJECT_KNOWLEDGE_INDEX.md** for architecture overview
2. Reference component-specific docs (SPOUT2PW, LIBFUNNEL, OBS_PWVIDEO)
3. Search project knowledge directly for specific implementation details

### For Integration
1. Read component documentation files
2. Check quick start references
3. Verify version requirements
4. Consult troubleshooting sections

### For Understanding Architecture
1. Review **PROJECT_KNOWLEDGE_INDEX.md** data flow diagrams
2. Check **LIBFUNNEL_DOCUMENTATION.md** for buffer management
3. Review **OBS_PWVIDEO_DOCUMENTATION.md** for PipeWire integration
4. Cross-reference with source code via project knowledge

---

## Chat Documentation Reference

**Verification & Cross-Reference Chat:**
- Date: May 6, 2026
- Purpose: Verify source code access, confirm file uploads, validate attribution
- Outcome: Confirmed all three repositories uploaded locally to project knowledge
- Evidence: Direct file content access, metadata attribution, embedded GitHub links

This master index references that chat for transparency about how documentation was created and verified.

---

## Quick Links to Documentation Files

```
📄 PROJECT_KNOWLEDGE_INDEX.md
   └─ Complete architecture, directory structure, data flows

📄 SPOUT2PW_DOCUMENTATION.md
   └─ Installation, usage, troubleshooting, performance

📄 LIBFUNNEL_DOCUMENTATION.md
   └─ API reference, implementation patterns, synchronization

📄 OBS_PWVIDEO_DOCUMENTATION.md
   └─ Plugin guide, source selection, configuration

📄 SOURCE_CODE_ACCESS_TRANSPARENCY.md
   └─ How you have access, attribution, legal clarity
```

All files are available in `/mnt/user-data/outputs/` and should be accessed together with this index as the master reference document.

---

**Version:** 1.0  
**Last Verified:** May 6, 2026  
**Status:** Complete - All source code verified and accessible via project knowledge
