# Spout2PW Documentation

**Original Repository:** https://github.com/hoshinolina/spout2pw

**Wiki Documentation:** https://github.com/hoshinolina/spout2pw/wiki

**Note:** Source code is from the original author (Hoshino Lina). You have cloned this repository and uploaded it to project knowledge for development reference.

## Overview

Spout2PW is an extension for Proton/Wine that bridges Spout2 video streams into PipeWire video streams. It enables Windows apps with Spout2 support running under Proton/Wine to seamlessly convert their Spout2 streams to PipeWire streams in the native Linux world, allowing direct integration with OBS-PWVideo.

### What is Spout2PW?

Spout2 is an app-to-app video streaming technology for Windows, and PipeWire is a general audio/video streaming framework for Linux. When you run a Windows app with Spout2 support under Proton/Wine, Spout2PW takes its Spout2 streams out from the "virtual Windows world" and seamlessly converts them to PipeWire streams in the "native Linux world".

Then, you can use OBS-PWVideo to add them as a source directly in the Linux version of OBS.

---

## Installation

### System Requirements

- **Important for Linux Mint users:** Linux Mint ships an old version of PipeWire (1.0) that is problematic. See troubleshooting section for workaround.
- You need to install both Spout2PW (the Proton/Wine extension) and OBS-PWVideo (the OBS plugin).

### Installing Spout2PW

1. Grab the latest Spout2PW release (named `spout2pw-x.x.x-bin.tar.gz`) from the [releases page](https://github.com/hoshinolina/spout2pw/releases)
2. Extract it somewhere in your home directory (special considerations for Steam Flatpak apply - see below)
3. Spout2PW comes in a folder with a version number (e.g., `spout2pw-0.1.2`)
4. For easier updates, rename it to just `spout2pw`
5. Inside the folder, `spout2pw.sh` is the main launcher. Do not move or change other files.

### Installing OBS-PWVideo

#### For OBS Flatpak users

OBS-PWVideo is available on Flathub:

```bash
flatpak install com.obsproject.Studio.Plugin.OBSPWVideo
```

#### For Fedora users

```bash
sudo dnf install obs-studio-plugin-pwvideo
```

#### For other distributions

Try the binary package from the [obs-pwvideo releases page](https://github.com/hoshinolina/obs-pwvideo/releases), or build it yourself manually. A portable build is coming soon.

---

## Usage

### Supported Wine/Proton Versions

- **Proton Experimental 10** (Steam built-in)
- **GE-Proton 10-29 or newer** (umu-launcher, Flatpak extension, manual install, etc.)

**Note:** Spout2PW requires features only available in Proton 10+ and Wine 11+. Older versions will not be supported.

### Detecting Flatpak vs Native Steam

1. Launch Steam and go to Settings
2. Click on Storage
3. Look at the path above the disk usage numbers
4. If it says `.VAR/APP/COM.VALVESOFTWARE.STEAM`, you're using Flatpak
5. Otherwise, you're using native Steam

### With Steam (non-Flatpak)

1. Under the game/app you want to run, click the gear icon and select **Properties**
2. Under **Compatibility**, tick **Force the use of a specific Steam Play compatibility tool** and select one of the supported Proton versions
3. Under **General**, change the launch options to:
   ```
   /path/to/spout2pw/spout2pw.sh %command%
   ```
   Where `/path/to/spout2pw` is the path where you extracted Spout2PW

**Tip:** If Spout2PW is in your home directory, use `~/spout2pw/spout2pw.sh %command%`

**Recommendation:** Disable the Steam Overlay under General unless you plan to use it, as it can cause keyboard shortcut issues and extra load.

### With Steam (Flatpak)

**Important:** There is a bug in Steam/Proton that can cause Proton Experimental not to work with Flatpak in some cases. Spout2PW includes a workaround for this.

#### Method 1: Using the Flatpak Steam home directory

When Steam runs inside Flatpak, the home directory it sees (`~`) is actually `~/.var/app/com.valvesoftware.Steam/`. 

1. Move Spout2PW into `~/.var/app/com.valvesoftware.Steam/`
2. In Steam launch options, use: `~/spout2pw/spout2pw.sh %command%`
3. Don't forget to change the compatibility tool to a supported Proton version

#### Method 2: Adding extra Flatpak permissions

Grant Steam access to the Spout2PW directory directly:

```bash
flatpak override --user com.valvesoftware.Steam --filesystem=~/spout2pw
```

Then follow the normal non-Flatpak Steam instructions.

### With umu-launcher

Prefix the spout2pw launcher script to `umu-run`:

```bash
~/spout2pw/spout2pw.sh umu-run your-favorite-app.exe
```

You can use the usual umu-launcher environment variables.

**For VTube Studio with umu-launcher:**
```bash
~/spout2pw/spout2pw.sh umu-run "~/.local/share/Steam/steamapps/common/VTube Studio/VTube Studio.exe" -nosteam
```

### Connecting the Stream

1. Launch your app/game through Spout2PW
2. Launch OBS and add a **PipeWire Video** source to your scene
3. Use a tool such as [qpwgraph](https://github.com/rncbc/qpwgraph) to connect the stream:
   - Open qpwgraph
   - Find the video output and input nodes (teal colored)
   - Drag from the `output_1` port to the `input_1` port
   - Click the **Activated** button to make the connection persist

---

## App-Specific Tips

### VTube Studio

To make transparency work properly:
1. Use the Color Picker background
2. Set the color to fully black
3. Enable the "Transparent in capture" toggle

### VSeeFace

To make transparency work properly, add this argument:
```
--background-color '#000000'
```

---

## Troubleshooting

### The stream runs really slow, at 1 FPS

You are probably using an old version of PipeWire. Ensure you have PipeWire 1.2.4 or later (minimum build requirement is 0.3.83).

### Random problems resizing/restarting the Spout2 stream

This is known to be flaky due to Spout2 being a messy design and Proton/Wine bugs. **Avoid resizing your sources while streaming.** Spout2PW includes some workarounds, but full fixes require upstream Proton/Wine bug fixes.

### Character displays properly, but background is not transparent (blended color/haze)

**Solution:** Make sure the background in your sender app is **pure black**. This is the only way to get correct alpha blending (premultiplied alpha output).

**Important:** Do NOT use "Default" blending with the OBS Spout2 plugin if using Spout2PW. "Default" blending is mathematically incorrect and will cause:
- Subtly thicker/colored/incorrect outlines
- Extra GPU load
- Scaling edge issues

**For application developers:** Use premultiplied alpha (transparent black background). Render to a buffer with a transparent background first, send that to Spout2, then composite on top of your background if needed.

**Reading material:**
- https://www.realtimerendering.com/blog/gpus-prefer-premultiplication/
- https://amindforeverprogramming.blogspot.com/2013/07/why-alpha-premultiplied-colour-blending.html

### Issues with hybrid graphics (multiple GPUs)

Hybrid graphics isn't fully correctly supported yet. It might or might not work and will be fixed soon.

**With Nvidia proprietary driver:** Using hybrid graphics between Nvidia and another vendor's GPU causes all sorts of problems. 

**Solution:** Use the NVK driver for Nvidia instead of the proprietary driver. Otherwise, ensure both OBS and the Spout2 app run on the same GPU.

### Your PipeWire version is too old

If you're on Linux Mint with PipeWire 1.0, you need to upgrade. Use a newer version of PipeWire from a PPA or upgrade to a newer Linux Mint version.

---

## Performance Characteristics

### Comparison with OBS Spout2 Plugin

Spout2PW adds one extra buffer copy on-GPU (copies the image out of the Spout2 texture into a PipeWire buffer texture). Since all copying happens on the GPU, performance impact is minimal.

PipeWire video sharing is more efficient and better designed than Spout2, adding practically no significant overhead. In exchange, it uses more GPU memory (around 5 video frames' worth) to avoid blocking on single buffer reads/writes.

### Frame Synchronization

- **Spout2PW latency:** Zero latency (fully zero-latency synchronous mode is planned)
- **obs-pwvideo latency:** Adds ~one frame
- **Total system latency:** Should behave better than the native Spout2 plugin

When OBS renders a new frame, it requests Spout2PW to grab a Spout2 frame and send it (Spout2PW is locked to OBS frame rate). The app sending frames runs on its own clock, so skipped/duplicated frames may occur depending on timing (same as Windows).

### Idle Behavior

Unlike Spout2, PipeWire does nothing until both sides are connected and running. If you don't start OBS or don't connect the stream, Spout2PW is idle with no CPU/GPU time usage (the sending app still writes to Spout2 texture unless disabled).

---

## Planned Improvements

- Source selection in obs-pwvideo (no need to manually connect in qpwgraph)
- Proper multi-GPU/hybrid graphics support

---

## Integration with libfunnel

Spout2PW uses [libfunnel](https://github.com/hoshinolina/libfunnel/) under the hood, a library developed to make creating PipeWire video streams easy. It's analogous to the Spout2 SDK on Windows.

If you're an application developer wanting to add PipeWire video support to a native Linux build of your app, check out libfunnel! The raw PipeWire API is extremely complicated and difficult to use, so libfunnel exists to bridge that gap.

---

## Additional Resources

- **Main Website:** https://spout2pw.lina.yt/
- **GitHub Repository:** https://github.com/hoshinolina/spout2pw
- **Releases Page:** https://github.com/hoshinolina/spout2pw/releases
- **libfunnel:** https://github.com/hoshinolina/libfunnel/
- **obs-pwvideo:** https://github.com/hoshinolina/obs-pwvideo
- **qpwgraph:** https://github.com/rncbc/qpwgraph
