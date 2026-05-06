# libfunnel Documentation

**Original Repository:** https://github.com/hoshinolina/libfunnel

**API Documentation:** https://libfunnel.readthedocs.io/en/latest/

**Note:** Source code is from the original author (Hoshino Lina). You have cloned this repository and uploaded it to project knowledge for development reference.

## Overview

libfunnel is a library to make creating PipeWire video streams easy, using zero-copy DMA-BUF frame sharing. It's analogous to Spout2/Syphon on Windows/macOS, but for Linux.

libfunnel simplifies the raw PipeWire API, which is extremely complicated and difficult to use. It provides a high-level abstraction for:
- Sending frames to PipeWire video streams
- Zero-copy DMA-BUF frame sharing
- Graphics API integration (EGL, Vulkan, raw GBM)
- Frame synchronization and pacing
- Cross-GPU frame sharing

---

## Common Concepts

### Error Handling

Most libfunnel functions return an `int` result code following the same convention as PipeWire, the Linux kernel, and many other libraries:
- **Positive or zero:** Success
- **Negative:** errno error value

**Always check return values for errors.** Failure to do so may lead to bugs and undefined behavior. Common error codes are documented, but some functions may return additional error codes (e.g., forwarded from PipeWire).

### API Usage Rules

To safely use the API, especially when creating multiple streams or using multithreading, you must follow the API usage rules documented in the full documentation.

---

## Getting Started

### Creating a Context

To use libfunnel, first create a `funnel_ctx`. This is your connection to the PipeWire daemon and spawns a background processing thread to handle PipeWire events.

```c
struct funnel_ctx *ctx;
int ret = funnel_init(&ctx);
assert(ret == 0);
```

**Notes:**
- You typically have a single context per application, though you can have as many as you want (they're completely independent)
- If context creation fails, libfunnel was unable to connect to PipeWire
- The context spawns a background thread for PipeWire event handling

### Creating a Stream

Once you have a context, create a video stream. Streams must have a user-friendly name that uniquely identifies them within your app.

```c
struct funnel_stream *stream;
int ret = funnel_stream_create(ctx, "Funnel Test", &stream);
assert(ret == 0);
```

**Notes:**
- Neither libfunnel nor PipeWire enforce name uniqueness
- Using the same name multiple times makes it difficult for users to identify and connect to streams
- After creation, the stream is *unconfigured* and must be further initialized, configured, and started before use

---

## API Selection

After creating a stream, you must select which graphics API to use. This configures libfunnel to integrate with your graphics context to create the right kind of buffers and objects you can render to.

```c
ret = funnel_stream_init_egl(stream, egl_display);
assert(ret == 0);
```

**Important:** Although many applications use the same API context for multiple streams, libfunnel supports using a separate context for each stream. The API must be set for each stream you create and cannot be changed without destroying and re-creating the stream.

### Supported Graphics APIs

#### GBM (Raw Low-Level API)

The "raw" low-level API used internally by libfunnel for higher-level API integration. You could use this to:
- Add support for non-OpenGL and non-Vulkan APIs
- Send frames directly from hardware video capture devices to PipeWire without GPU
- Implement custom graphics integrations

**Note:** libfunnel requires driver GBM support regardless of the actual API in use. For Nvidia proprietary driver users, the nvidia-drm module must be loaded with `modeset=1` option.

**Documentation:** `funnel-gbm.h` header file

#### EGL

Modern integration layer for OpenGL on Linux. Works with X11, Wayland, headless (surfaceless), or other integrations like raw DRM devices.

**Documentation:** `funnel-egl.h` header file

**Example:** See `test-egl.c`

#### GLX (Not Currently Supported)

GLX is the legacy OpenGL integration API for X11. libfunnel does **not** currently support GLX. If using GLX, you must migrate to EGL to use libfunnel. This only affects initialization; most rendering code remains unchanged.

#### Vulkan

Modern low-level cross-platform graphics API with full libfunnel support.

**Documentation:** `funnel-vk.h` header file

**Example:** See `test-vk.c`

---

## Configuring the Stream

Before starting the stream, you must set several properties:

### Required: Frame Dimensions

```c
int ret = funnel_stream_set_size(stream, width, height);
assert(ret == 0);
```

### Required: Pixel Formats

Specify supported formats in priority order (most preferred to least preferred). PipeWire will negotiate the best format both sides support.

#### EGL Example

```c
int ret = funnel_stream_egl_add_format(stream, FUNNEL_EGL_FORMAT_RGBA8888);
assert(ret == 0);

ret = funnel_stream_egl_add_format(stream, FUNNEL_EGL_FORMAT_RGB888);
assert(ret == 0);
```

**EGL Format Options:**
- `FUNNEL_EGL_FORMAT_RGBA8888` - 8-bit RGBA with premultiplied alpha, sRGB (32bpp)
- `FUNNEL_EGL_FORMAT_RGB888` - 8-bit RGB without alpha, sRGB (32bpp with padding)

**Important:** Read the Color formats & rendering section to understand how to correctly render/format video frames (color formats, alpha, etc.).

### Optional: Frame Timing Mode

Set the frame timing mode according to how you submit frames to the stream.

```c
int ret = funnel_stream_set_mode(stream, FUNNEL_ASYNC);
assert(ret == 0);
```

**Timing Modes:**

#### FUNNEL_ASYNC (Default)

Produce frames asynchronously to the consumer. Use this if:
- Your application already renders frames at screen refresh rate or on some timer
- You intend to continue rendering on your own schedule
- You're adding stream output support to a graphical application

#### FUNNEL_DOUBLE_BUFFERED

Produce frames synchronously to the consumer with double buffering. Use this if:
- You can optionally synchronize to the frame rate of the consumer
- You're rendering video to send to OBS for streaming
- You want to avoid dropped/duplicated frames

**Warning:** Synchronizing to the consumer in graphical apps has many subtleties to avoid UI lockup. For now, if adding libfunnel to a graphical app, use `FUNNEL_ASYNC`.

#### FUNNEL_SINGLE_BUFFERED

Produce frames synchronously to the consumer with single buffering (lower latency variant).

#### FUNNEL_SYNCHRONOUS

Produce frames on-demand for pull-based frame pacing. Use this if you're just copying frames on demand (like from a Spout2 texture) with zero added latency.

### Optional: Buffer Synchronization Mode

Configure synchronization modes for explicit/implicit sync support:

```c
int ret = funnel_stream_set_sync(stream, FUNNEL_SYNC_BOTH, FUNNEL_SYNC_BOTH);
assert(ret == 0);
```

**TL;DR:** If you use OpenGL and want to support Nvidia users, use `FUNNEL_SYNC_BOTH` for both frontend and backend.

**Documentation:** Buffer synchronization section for full details.

### Optional: Frame Rate

```c
int ret = funnel_stream_set_rate(stream, 
    FUNNEL_RATE_VARIABLE,      // Default rate (variable = no specific default)
    FUNNEL_RATE_VARIABLE,      // Minimum rate
    FUNNEL_FRACTION(1000, 1)); // Maximum rate (1000 fps = variable)
assert(ret == 0);
```

**Notes:**
- In `FUNNEL_ASYNC` mode, this is mostly informational
- In other modes, this affects negotiated frame rate and actual production rate if consumer doesn't drive it
- Frame rates are specified as fractions: `FUNNEL_FRACTION(num, den)`

### Apply Configuration

Finally, apply the stream configuration. The first time you do this, the actual PipeWire stream is created:

```c
int ret = funnel_stream_configure(stream);
assert(ret == 0);
```

---

## The Streaming Loop

### Starting the Stream

```c
int ret = funnel_stream_start(stream);
assert(ret == 0);
```

**Important:** This starts the stream only from your application's point of view. The stream won't actually run and deliver frames until:
1. Connected to by a consumer
2. Stream configuration is negotiated
3. Consumer starts the stream

libfunnel handles these state changes transparently in the background.

### Core Streaming Loop

Once a stream is started, for every frame:
1. **Dequeue** an empty buffer from the stream
2. **Render** (or copy) to it
3. **Enqueue** the buffer to deliver it to the stream

```c
while (keep_streaming) {
    struct funnel_buffer *buf;
    
    // Dequeue an empty buffer to render to
    int ret = funnel_stream_dequeue(stream, &buf);
    assert(ret >= 0);
    
    if (ret != 1) {
        // No buffer is available - skip this frame
        continue;
    }
    
    // Render to the buffer here!
    // (API-specific rendering code)
    
    // Enqueue the rendered buffer
    ret = funnel_stream_enqueue(stream, buf);
    assert(ret >= 0);
}
```

### Understanding Return Values

- `funnel_stream_dequeue()` returns:
  - `>0` (typically 1): Buffer successfully dequeued
  - `0`: No buffer available, skip current frame
  - `<0`: Error

- `funnel_stream_enqueue()` returns:
  - `>0` (typically 1): Successfully enqueued
  - `0`: Stream state changed (reconfigured/stopped), buffer was automatically discarded
  - `<0`: Error

### Buffer Management Rules

**Important:**
- Once `funnel_stream_dequeue()` returns a buffer, you **must** return it to libfunnel
- If unable to render a frame, call `funnel_stream_return()` to return unused buffer (effectively drops a frame)
- Currently, you may only have one buffer dequeued at a time

### Checking Buffer Dimensions

Stream configuration changes happen asynchronously, so you might get buffers with old settings. Always check actual buffer dimensions before rendering:

```c
uint32_t actual_width, actual_height;
funnel_buffer_get_size(buf, &actual_width, &actual_height);

if (actual_width != expected_width || actual_height != expected_height) {
    // Return buffer and wait for new dimensions
    funnel_stream_return(stream, buf);
    continue;
}
```

### Stopping the Stream

```c
int ret = funnel_stream_stop(stream);
assert(ret == 0);
```

**Note:** A stopped stream cannot have buffers dequeued from it. This only applies when the stream is stopped from your application's point of view.

### Handling Blocking Calls

If your stream is set to a synchronous mode (not `FUNNEL_ASYNC`), queue functions can **block execution**. To unblock from another thread:
- Call `funnel_stream_stop()`, or
- Call `funnel_stream_skip_frame()` to skip a frame and unblock dequeue

---

## Stream Reconfiguration

Change stream configuration at runtime (e.g., dimensions, formats):

```c
int ret = funnel_stream_set_size(stream, new_width, new_height);
assert(ret == 0);

ret = funnel_stream_configure(stream);
assert(ret == 0);
```

**Important:**
- Can be done from a different thread than the streaming loop
- Only one thread can actively modify configuration at a time
- Configuration changes happen asynchronously, even from a single thread
- You might still receive buffers with old settings after reconfiguration
- Always check buffer parameters before rendering

---

## Cleanup and Shutdown

### Destroying Streams

```c
int ret = funnel_stream_destroy(stream);
```

**Requirements:**
- No other threads must be using the stream
- Any dequeued buffer not yet enqueued must be returned with `funnel_stream_return()` first
- Join other threads or synchronize with them before destroying

### Shutting Down Context

Once all streams are destroyed, shut down the libfunnel context:

```c
int ret = funnel_shutdown(ctx);
```

This disconnects from PipeWire.

---

## Rendering Buffers

After dequeuing a `funnel_buffer`, obtain API-specific handles needed to render or copy to it.

**To learn more:**
- See **Color formats & rendering section** for pixel/color format and transparency handling
- See **Buffer synchronization section** for correct GPU operation synchronization
- See API-specific headers (`funnel-egl.h`, `funnel-vk.h`) and example code (`test-egl.c`, `test-vk.c`)

---

## Color Formats & Rendering

### Premultiplied Alpha

Alpha is **always premultiplied** in libfunnel. This is what you want for correct blending. Key points:

- All color data is pre-multiplied by the alpha value
- Results in mathematically correct blending
- Handles transparency correctly without color fringing
- GPUs natively support premultiplied alpha

### sRGB Color Space

Formats use sRGB color space for correct color rendering with proper gamma correction.

### Correct Rendering Flow

1. Render to a buffer with transparent background (not black)
2. Send that to PipeWire via libfunnel
3. Composite on top of background if needed

This ensures correct alpha blending and transparency throughout the pipeline.

---

## Buffer Synchronization

### Explicit vs Implicit Sync

PipeWire supports both explicit sync (modern DRM sync objects) and implicit sync (implicit GPU synchronization). libfunnel can be configured to support:
- `FUNNEL_SYNC_IMPLICIT` - Implicit synchronization only
- `FUNNEL_SYNC_EXPLICIT` - Explicit synchronization only (PipeWire 1.2.0+)
- `FUNNEL_SYNC_BOTH` - Support both methods

### Nvidia Support

For correct Nvidia driver support, use `FUNNEL_SYNC_BOTH` to enable both explicit and implicit sync paths.

---

## Feature Status

### Implemented

- ✅ Sending frames
- ✅ Implicit sync
- ✅ Hybrid sync (explicit API, implicit stream)
- ✅ Explicit sync
- ✅ Async and multiple sync modes (with/without buffering)
- ✅ Raw GBM API
- ✅ EGL API integration
- ✅ Vulkan API integration
- ✅ Cross-GPU frame sharing for reasonable drivers
- ✅ Vulkan: Cross-GPU between Nvidia proprietary driver and other GPUs (sometimes, driver bugs)

### Not Yet Implemented

- ⏳ Receiving frames
- ⏳ Multiple synchronized streams
- ⏳ GLX API integration
- ⏳ GL: Cross-GPU between Nvidia proprietary driver and other GPUs
- ⏳ GL: Automatic optimization for cross-GPU frame sharing

### Known Issues

**Nvidia proprietary driver limitations:**
- Frame sharing between Nvidia GPU (proprietary GL driver) and non-Nvidia GPU requires special support code and extra blitting
- Will probably not be implemented until much later
- Consider using NVK (Mesa's Nvidia Vulkan driver) instead - implements missing features without workarounds
- Vulkan can have issues due to driver/interop bugs

---

## API Reference

### Core Functions

| Function | Description |
|----------|-------------|
| `funnel_init(pctx)` | Initialize a Funnel context |
| `funnel_shutdown(ctx)` | Shut down a Funnel context |
| `funnel_stream_create(ctx, name, pstream)` | Create a new stream |
| `funnel_stream_destroy(stream)` | Destroy a stream |
| `funnel_stream_configure(stream)` | Apply stream configuration |
| `funnel_stream_start(stream)` | Start running a stream |
| `funnel_stream_stop(stream)` | Stop running a stream |
| `funnel_stream_dequeue(stream, pbuf)` | Dequeue a buffer from stream |
| `funnel_stream_enqueue(stream, buf)` | Enqueue a buffer to stream |
| `funnel_stream_return(stream, buf)` | Return unused buffer to pool |
| `funnel_stream_skip_frame(stream)` | Skip a frame (unblock dequeue) |
| `funnel_stream_get_state(stream)` | Get current stream state |
| `funnel_buffer_get_size(buf, pwidth, pheight)` | Get buffer dimensions |

### Configuration Functions

| Function | Description |
|----------|-------------|
| `funnel_stream_set_size(stream, width, height)` | Set frame dimensions |
| `funnel_stream_set_mode(stream, mode)` | Configure queueing mode |
| `funnel_stream_set_sync(stream, frontend, backend)` | Configure sync modes |
| `funnel_stream_set_rate(stream, def, min, max)` | Set frame rate |

### EGL Integration

| Function | Description |
|----------|-------------|
| `funnel_stream_init_egl(stream, display)` | Set up stream for EGL |
| `funnel_stream_egl_add_format(stream, format)` | Add supported EGL format |

### Vulkan Integration

| Function | Description |
|----------|-------------|
| `funnel_stream_init_vk(stream, device, queue, queue_family)` | Set up stream for Vulkan |
| `funnel_stream_vk_add_format(stream, format)` | Add supported Vulkan format |

### Raw GBM API

See `funnel-gbm.h` for low-level GBM buffer API when implementing custom graphics integrations.

---

## Examples

### TL;DR - EGL Example

```c
struct funnel_ctx *ctx;
struct funnel_stream *stream;

funnel_init(&ctx);
funnel_stream_create(ctx, "Funnel Test", &stream);
funnel_stream_init_egl(stream, egl_display);
funnel_stream_set_size(stream, width, height);

// Frame pacing mode
funnel_stream_set_mode(stream, FUNNEL_ASYNC);

// Optional: Sync support for Nvidia
funnel_stream_set_sync(stream, FUNNEL_SYNC_BOTH, FUNNEL_SYNC_BOTH);

// Formats in priority order
funnel_stream_egl_add_format(stream, FUNNEL_EGL_FORMAT_RGBA8888);
funnel_stream_egl_add_format(stream, FUNNEL_EGL_FORMAT_RGB888);

funnel_stream_configure(stream);
funnel_stream_start(stream);

// Streaming loop
while (keep_streaming) {
    struct funnel_buffer *buf;
    
    if (funnel_stream_dequeue(stream, &buf) != 1)
        continue;
    
    // Render to buffer (EGL-specific code)
    
    funnel_stream_enqueue(stream, buf);
}

funnel_stream_stop(stream);
funnel_stream_destroy(stream);
funnel_shutdown(ctx);
```

### Vulkan Example

See `test-vk.c` in the repository for full Vulkan integration example with Wayland/xdg-shell support.

---

## Additional Resources

- **GitHub Repository:** https://github.com/hoshinolina/libfunnel
- **ReadTheDocs Documentation:** https://libfunnel.readthedocs.io
- **API Overview:** https://libfunnel.readthedocs.io/en/latest/overview.html
- **Color Formats Guide:** https://libfunnel.readthedocs.io/en/latest/colorformats.html
- **Buffer Synchronization:** https://libfunnel.readthedocs.io/en/latest/buffersync.html
- **API Usage Rules:** https://libfunnel.readthedocs.io/en/latest/usagerules.html
- **Spout2PW:** Uses libfunnel under the hood for Windows DirectX to PipeWire bridging
- **obs-pwvideo:** OBS plugin for receiving PipeWire video streams
