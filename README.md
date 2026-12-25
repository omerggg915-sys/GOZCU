# GÖZCÜ — PC Status Dashboard

A customizable Windows hardware monitoring dashboard. Its animated HTML interface runs in a WebView2 window, while telemetry and hardware operations are handled by the included C# services. This package includes source code, build scripts, and open-source notices.

## Installation and launch

Run `Gozcu-Setup.exe` from the GitHub release. The installer installs the app for the current Windows account under `%LocalAppData%\Programs\Gozcu`, adds a Start menu shortcut, and creates a desktop shortcut by default. The install location and desktop shortcut can be changed in the installer.

The installer includes the app, hardware libraries, logos, the game overlay tool, the CPU runtime for local AI, the PawnIO sensor driver, and PawnIO modules required for active RAM CL readings. It also installs the web interface and WebView2 bridge files. If the WebView2 Evergreen Runtime is unavailable, the app falls back to its native WinForms interface. The runtime may already be present with Microsoft Edge or can be installed separately. AI model weights are not bundled; choose and download a model from Settings. Windows requests administrator approval when PawnIO is installed. GÖZCÜ also requests administrator privileges when launched. Windows 10/11 and .NET Framework 4.7.2 or later are required. The .NET Framework installer is not bundled.

Use Setup.exe for a complete installation. Running `Gozcu.exe` directly does not install the PawnIO driver. For a portable launch, keep the `lib`, `assets`, `tools`, and `ui` folders and the WebView2 DLL files beside the executable. **Start with Windows** is optional in Settings. **Minimize to system tray on close** is enabled by default, so closing the window does not exit the app.

If Windows shows a permission prompt, select **Yes**. If the prompt does not appear or the app does not open, right-click the executable and try **Run as administrator**.

## Build from source

In Windows PowerShell, run `build.ps1` to build the app. Run `build-release.ps1` to build the installer and GitHub ZIP package. The release script creates a `release` folder; pass `-OutputDirectory` to choose another output folder. Builds use the Windows .NET Framework C# compiler and the components included in this package.

## Hardware, graphics, and storage

- CPU, GPU, memory, storage, network, temperature, power, and clock readings come from Windows and the sensors exposed by LibreHardwareMonitor.
- Active RAM command rate (CL) is read from MCHBAR on supported Intel processors and from the memory controller on AMD Zen 1–5 processors. Supported Intel layouts include Skylake, Kaby/Coffee/Comet Lake, Ice Lake, Alder/Raptor Lake, and Arrow Lake. Reading requires PawnIO and administrator privileges. GÖZCÜ does not estimate CL from SPD/XMP profiles or write timing registers. Unsupported hardware access or processor layouts are reported. The reader was adapted from the clean-room CPU ZeeZ implementation under the MIT license with attribution; CPU-Z code and SDK are not included.
- The interface uses Windows Forms high-DPI support and a dashboard layout that adapts to the window size. Resize it from the window edge. On smaller screens, cards use narrower columns and the content can scroll. Per-monitor DPI improvements require Windows 10 Creators Update (version 1703) or later.
- The animated interface loads from `ui/gozcu_dashboard_motion.html`. Sensor and system data arrive from the C# telemetry layer through WebView2 messages; the dashboard does not use a random-data loop. WebView2 is shown after its first page load, and its loading background matches the app theme.
- Themes are available in Settings: Obsidian, Night, Crimson, Amethyst, and Dark Gray. The selected theme is saved with app preferences.
- Manufacturer detection uses brand and model names. The matching list covers CPU, GPU/AIB, motherboard, memory, drives, and computer manufacturers. Logos load locally from `assets/brands`, without an internet connection. If an image is unavailable, the app shows a brand abbreviation. Logo sources and attributions are listed in `assets/brands/NOTICE.txt`.
- Storage uses Windows volume-to-disk mapping. Volumes such as C: and D: appear under their physical drive. This is a display grouping and does not change partitions or data.
- Windows volume information appears first; physical drive and partition mapping completes in the background. C: and D: volumes remain visible if WMI is slow or unavailable.
- **End task** on the running programs page closes the selected Windows process. Unsaved work in that program may be lost.
- **Disk health** reads SMART data using DiskInfoToolkit. A health percentage is shown only when the drive reports one. Click a drive to view temperature, power-on hours, and available SMART attributes. Some USB enclosures and drives do not pass SMART data to Windows; the app reports when data is unavailable.
- The former sensor history page is now **Startup apps**. It lists user and machine startup entries from the Windows registry. Disabled entries are backed up in GÖZCÜ settings and can be restored.
- **Displays** lets you adjust resolution, refresh rate, scaling, and X/Y monitor placement. Windows display modes (PC screen only, duplicate, extend, and second screen only) are also available. Changes revert if not confirmed within 15 seconds. Some Windows display drivers do not expose scaling control.
- System information also shows the GPU driver, active resolution and refresh rate for connected displays, and audio devices reported by Windows.
- **Analyze system** on the Overview evaluates live CPU/GPU temperatures, load, and RAM usage against local thresholds and shows a short notification. It does not require chat or an AI model.
- The **Overclock** page lists supported NVIDIA and AMD cards individually. It provides core, memory, and, where exposed by the driver, voltage sliders. A live GPU panel shows core/memory clocks, temperature, hotspot, voltage, power, load, fan, and VRAM when the hardware and driver expose those sensors. NVIDIA uses the offset limits reported by the driver; AMD uses ADL Overdrive N levels and ranges. Support depends on the card and driver, and not every card exposes every control. NVIDIA uses the undocumented NVAPI Pstates20 write interface, which some drivers may reject. AMD uses the graphics driver’s `atiadlxx.dll` when Overdrive N version 7 is available. GÖZCÜ does not require users to install another tuning app or OC driver. The +300/+1000 MHz values linked for RTX 5060 are results published for that specific test card only. **Use recommendation** fills the sliders; values are sent to the card only after the user clicks **Apply**. For other models, the button opens a model-specific Google search; results are not imported automatically. The thermal warning at the bottom flashes when the NVIDIA NVAPI or AMD ADL driver reports a thermal-limit flag. If the driver does not expose a status flag, the app says so. When Windows notifications are enabled, a thermal event also triggers an in-app and system-tray notification.

## In-game performance overlay

In Cooling and Drives > **Game Overlay**, choose FPS, low FPS, frame time, CPU/GPU usage, and supported temperature, clock, power, fan, VRAM/RAM, and network values. Configure position, row layout and count, font and size, labels, accent color and border, corner radius, row spacing, text/background colors, and opacity. **Ctrl + Shift + O** toggles the overlay. Change the shortcut by selecting **Overlay shortcut** on the same settings page and pressing a new key combination. Choose another combination if a different app already uses it. The shortcut also works while GÖZCÜ is in the system tray. FPS measurement starts for the foreground game when the overlay is enabled. Settings are saved for the current Windows account.

Game measurements come from PresentMon 2.6.0. CSV rows are read in memory and are not saved to disk. FPS, low FPS, and frame time are calculated from PresentMon frame intervals; availability depends on the game and driver providing frame data. The overlay runs in borderless windowed mode. Some anti-cheat systems and exclusive full-screen games may hide third-party overlays.

While the overlay is active, the **Game Overlay** page shows the live or most recent session summary: average and minimum FPS, 1% and 0.1% low FPS, frame spikes over 50 ms, long stutters over 100 ms, the longest frame time, and session duration. Counts use frame samples supplied by PresentMon; values are unavailable when the game or driver does not provide frame data.

## Fans and laptop support

Fan RPM readings reflect the values reported by the sensors. Fan control is enabled only for controllers that LibreHardwareMonitor exposes as writable and that can be reliably matched to a CPU/GPU fan sensor by name or channel. Unmatched or empty fan headers are not presented as working controls, and profiles are sent only to filtered channels.

Some desktop motherboards require PawnIO 2.2 or later for CPU fan control. Laptop fan control depends on the manufacturer’s EC/BIOS interface. GÖZCÜ only shows channels that the Windows driver exposes as safe and writable. On portable systems with one or two channels that map directly to RPM sensors, the actual control channel is shown even when the fan is at 0 RPM. There is no universal fan-control interface for all laptops, so unsupported devices will not show a fan slider. LibreHardwareMonitor provides sensor readings; fan write support varies by hardware and driver.

**Note:** Fan settings send real commands to the hardware. **Auto** returns the controller to the hardware’s default curve. After a command, the app monitors the RPM response and reports it in the control row.

## Local AI chat

AI Chat uses local AI only. Optionally download and select a 0.8B or 2B GGUF model under **Settings > Local AI model and power usage**. An internet connection is required to download a model. Downloaded models are stored under `%LocalAppData%\Gozcu\models`. Responses and PC measurements are processed on this computer; chat is not sent elsewhere. CPU thread usage can be set from 1 to 4 and defaults to 1. The model starts only while generating a response and closes when finished. Automatic selection recommends the 2B model with 12 GB RAM or more and the 0.8B model below that. If no model is downloaded, chat uses a lightweight local helper with live measurements.

You can set fan speed in chat with a clear command such as “set fan speed to 100%.” The chat processor recognizes the command locally. Only fan controllers that GÖZCÜ exposes as writable are changed. The reply reports whether the command was accepted and the currently measured RPM. The app does not claim success when hardware or driver support is unavailable.

## Open-source components

Preserve license terms and attributions in `LICENSES.md`, `licenses/`, `drivers/pawnio-modules/COPYING`, and `assets/brands/NOTICE.txt`. Major components include LibreHardwareMonitor, DiskInfoToolkit, HidSharp, RAMSPDToolkit-NDD, BlackSharp.Core, the PawnIO installer, and separate PawnIO modules used for active CL readings. The modules’ LGPL license and source files are included in the installation and GitHub package. LibreHardwareMonitor is licensed under MPL-2.0; licenses for other bundled libraries are listed in their respective notices.

Source code is in `Gozcu.cs`, `WebDashboard.cs`, `PerformanceOverlay.cs`, `MemoryTimingReader.cs`, and `LocalAiRuntime.cs`. The package keeps binaries, source, license notices, and required runtime components in separate folders.
