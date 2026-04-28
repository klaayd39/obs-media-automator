# OBS Media Automator

A specialized Python toolkit for OBS Studio that automates the configuration, scaling, and audio routing of Media Sources as they are added to your scenes. 

This repository contains two versions of the logic:
1. **Basic Auto-Fit:** Automatically scales new media to screen and enables hardware decoding.
2. **Pro Manager:** Adds advanced logic for audio monitoring, mono-forcing, and conditional "Restart on Activate" behavior for nested scenes.

## 🚀 Core Features

### 1. Automatic Scaling & Positioning
Whenever a media source is added to a tracked scene, the script:
*   Sets the Bounding Box to **Fit to Screen** (maintaining aspect ratio).
*   Centers the source and resets its position to `0,0`.

### 2. Standardized Media Settings
Applies production-ready defaults to any new `ffmpeg_source`:
*   Enables **Hardware Decoding** to save CPU.
*   Enables **Close file when inactive** to free up system resources.
*   Enables **Looping** for graphic overlays.

### 3. Advanced Audio Routing (Pro Version)
Specifically for scenes labeled `AC / VC / Clips with Audio`:
*   Forces the source to **Mono**.
*   Sets volume to exactly **-10.0 dB**.
*   Configures Monitoring to **Monitor and Output**.

### 4. Smart Restart Logic (Graphics - 3)
Prevents visual glitches in nested scene setups. The "Restart on Activate" setting is dynamically toggled **off** only when `Graphics - 3` is visible within a parent `Graphics - Out` scene, and re-enabled when switching away.

---

## 🛠️ Installation

1.  **Requirement:** Ensure you have [Python installed](https://obsproject.com/wiki/Scripting-Guide#python-installation) and linked to OBS Studio (**Tools > Scripts > Python Settings**).
2.  **Download:** Save the desired `.py` script from this repo to your local machine.
3.  **Add Script:** In OBS, go to **Tools > Scripts**, click the **+** button, and select the file.
4.  **Scene Naming:** By default, the script looks for these exact scene names:
    *   `Graphics - 1`, `Graphics - 2`, `Graphics - 3`
    *   `AC / VC / Clips with Audio`
    *   `Graphics - Out` (Parent Scene)
