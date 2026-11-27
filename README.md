<div align="center">

# Fps Booster For Windows: Performance Optimization Utility for Windows 10 & 11

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://mo7amedma7moud1.github.io/fps-booster-for-windows/)

[![OS](https://img.shields.io/badge/OS-WINDOWS_11-14b8a6?style=flat-square&labelColor=0d1117)]() [![release](https://img.shields.io/badge/RELEASE-VERIFIED-2ea44f?style=flat-square&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-4.7%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-5%2B-2dd4bf?style=flat-square&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/LICENCE-LGPL--2.1-0d9488?style=flat-square&labelColor=0d1117)]()

<div align="center">
<h3>Support my work</h3>
<p><strong>ETH</strong>:&nbsp;<code>0xa15475Fa73130E767d4BC187E9629D11DFe338C6</code></p>
</div>

</div>

---

Fps Booster For Windows is a native desktop utility engineered to optimize system resource allocation and elevate frame rates in real time. It dynamically prioritizes foreground game processes, trims background overhead, and tunes thread scheduling to reduce frame-time variance and stutter. The application exposes granular control over CPU affinity, process priority, and memory management, allowing users to tailor performance profiles per executable. Lightweight and self-contained, it integrates directly with the Windows scheduler to deliver measurable gains without kernel-level modifications. Built for enthusiasts and competitive players alike, it combines low-level tuning with a streamlined, responsive interface.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Process Priority Optimization**: Dynamically elevates the scheduling priority of the foreground game process, ensuring the Windows scheduler allocates CPU time slices to the active application ahead of background services and utility processes.

- **Background Service Throttling**: Detects and temporarily suspends non-essential system services and scheduled tasks during active gameplay sessions, reducing contention for CPU, disk I/O, and memory bandwidth.

- **Real-Time Resource Monitoring**: Continuously samples per-process CPU, GPU, and memory utilization at configurable intervals, feeding live telemetry into the optimization engine so adjustments respond to actual system load rather than fixed heuristics.

- **GPU Scheduling Tuning**: Applies supported graphics driver and Windows-level scheduling adjustments to reduce render queue latency and improve frame pacing consistency, with automatic rollback if instability is detected.

- **Configurable Game Profiles**: Supports per-title profiles that store individual optimization parameters, allowing different priority levels, service sets, and monitoring thresholds to be applied automatically when a specific executable is launched.

- **Memory Working Set Management**: Trims and compacts working sets of idle background processes to free physical memory for the active game, reducing paging pressure on systems with limited RAM.

- **Automated Session Lifecycle**: Activates optimizations on game launch and restores all modified system settings to their original state on exit, including priority values, service states, and scheduling parameters, ensuring no persistent configuration drift.

- **Optimization Logging and Diagnostics**: Records every applied change with timestamps and before/after values, enabling auditability and troubleshooting; logs can be exported for offline analysis.

- **Lightweight Resident Footprint**: Runs as a low-overhead background agent with a minimal CPU and memory footprint, ensuring the booster itself does not measurably impact the performance it is designed to improve.

- **Manual and Automatic Modes**: Offers a fully automatic mode for hands-off operation as well as a manual mode exposing individual optimization toggles for users who require granular control over each subsystem adjustment.

## How it works

Fps Booster For Windows operates through a layered optimization pipeline that reallocates system resources toward the active game process and reduces overhead across the operating system. On launch, the application enumerates running processes and identifies foreground full-screen or borderless-window applications, then applies a configurable priority profile that elevates CPU scheduling and I/O priority for the detected game while deprioritizing background services.

The core engine performs several concurrent operations. A scheduler module adjusts thread priority and affinity masks for the target process, distributing workloads across available cores to reduce contention. A memory manager trims working sets of non-essential background processes and releases standby memory, lowering pressure on the paging file and reducing latency spikes during asset streaming. A background service controller temporarily suspends or throttles non-critical services and scheduled tasks that compete for disk and CPU time during gameplay.

Rendering-related optimizations are applied through safe, reversible registry and runtime adjustments. The application tunes the Windows graphics scheduler, disables unnecessary visual effects for the duration of the session, and configures GPU power management to favor sustained performance over power savings. Frame pacing is monitored in real time, and the engine applies adaptive adjustments when frame-time variance exceeds a defined threshold.

All modifications are journaled before being applied. When the game session ends or the application is closed, the engine restores the original system state from the journal, ensuring no permanent changes persist. A live telemetry panel reports CPU, GPU, memory, and frame-time metrics throughout the session so users can observe the effect of each optimization in real time. Profiles can be saved per application, allowing different optimization sets to be applied automatically when specific games are detected.

## Modules and Settings

### Profile Manager
Handles the selection and storage of game-specific profiles within fps-booster-for-windows. The Profile Manager ties together the tweaks, notes and presets that belong to a given title.
- Supported game selector that determines which settings the booster applies for that title.
- Profile creation and saving so each game keeps its own set of adjustments.
- Active profile indicator so the user can confirm which configuration is loaded before playing.

### Process Manager
Gives the user control over what runs in the background before and during a game session. This module feeds the process list into the boost session and the overview panel.
- Background process listing with resource usage to help decide what to pause or close.
- Pause and close actions for selected processes, with the result visible as a shorter active background list.
- Exempt markings that keep chosen processes untouched by the booster.

### Tweak Controller
Manages individual power and system setting adjustments presented as separate toggles. Each tweak here is recorded by the Restore Center and shown in the Configuration Overview.
- Toggle for the high-performance power plan and other gaming-related system tweaks.
- Short description attached to each toggle explaining what it changes.
- Current-state display for every setting so applied and unapplied tweaks are distinguishable.

### Boost Session
Provides a temporary session that applies the selected profile's active tweaks and ends cleanly when the user stops it. Sessions are a distinct mode from normal operation and are visible in the overview panel.
- Start and stop controls that bracket gameplay with a clear boosted state.
- Active adjustment display during the session so the user knows what is currently in effect.
- Immediate session termination that returns the system to its previous state.

### Game Launch Helper
Connects a game executable to a profile so settings are applied and the title starts in one action. This module draws on the Profile Manager and Boost Session to keep each launch consistent.
- Executable association per game profile.
- Direct launch from the booster that applies the profile first and then starts the game.
- Launch-time application of the profile's settings so the same configuration is used each time.

### Restore Center
Records every applied change and provides reverting actions. It works alongside the Tweak Controller and Boost Session to keep all adjustments reversible.
- Change history that allows individual tweaks to be reverted.
- Full restore action that returns all settings to prior values.
- Confirmation summary that shows what will be reverted before the restore proceeds.

### Additional Settings
Optional controls that support the main modules without changing their scope.
- Per-game notes attached to profiles to remember which tweaks worked for a title.
- Reusable presets that can be saved and applied across multiple profiles.
- Overview panel refresh behavior that keeps the displayed profile, tweaks, paused processes and session status in sync.
- Exempt process list editing available outside a session.
- Restore point preference letting the user choose whether a summary is shown before every revert.

## Usage Scenarios

### Tuning a Single Competitive Title Before a Session
**Goal:** A player wants a consistent set of adjustments for one competitive game and a clear way to switch back to normal operation afterward.
**Steps:**
1. Open the Profile Manager, select the game from the supported game selector, and save a new profile for it.
2. In the Tweak Controller, enable the high-performance power plan and other gaming-related toggles, reading each short description to confirm what changes.
3. Review the Background Process Review list and pause or close unneeded tasks, marking essential ones such as voice chat as exempt.
4. Open the Configuration Overview Panel to confirm the active profile, enabled tweaks and paused processes.
5. Start a boost session before playing, then stop it after the match.
**Expected result:** The player sees the game profile marked active, a shorter list of background tasks, and each toggle showing its applied state. Ending the session returns the system to its previous state, with the overview panel confirming that no tweaks remain in effect.

### Preparing Several Games with Shared Presets
**Goal:** A user plays several titles and wants to reuse one combination of tweaks across them without reconfiguring each profile.
**Steps:**
1. Configure tweaks in the Tweak Controller for a first game profile and save the combination as a reusable preset.
2. Create profiles for the other games in the Profile Manager and apply the saved preset to each.
3. Attach a short per-game note to each profile recording anything title-specific.
4. Use the Game Launch Helper to associate each game executable with its profile.
5. Launch a title directly from the booster to apply its profile and start the game in one step.
**Expected result:** The profile list shows each game with its associated preset and note, and every launch through the booster applies the same tweak combination. The Configuration Overview Panel displays the current profile and its active adjustments before the game starts.

### Undoing a Change That Caused Problems
**Goal:** After applying tweaks, a user notices an unwanted side effect and wants to revert settings without manually reconstructing the previous configuration.
**Steps:**
1. Stop any active boost session so the system returns to normal operation.
2. Open the Restore Center and review the change history of applied tweaks.
3. Select the individual tweak to revert, or choose the full restore action.
4. Read the confirmation summary showing what will be reverted before proceeding.
5. Check the Configuration Overview Panel to confirm the updated state.
**Expected result:** The selected tweak or all settings return to their prior values, and the overview panel reflects the change. The change history shows the revert, and toggles in the Tweak Controller display their restored states so the user can see exactly what is no longer applied.

## Compatibility

Fps Booster For Windows is designed for desktop and laptop systems running 64-bit versions of Windows 10 and Windows 11. It operates at the user level and does not require kernel-mode drivers, allowing it to function across a broad range of hardware configurations without modifying system firmware or low-level components.

The application is compatible with systems equipped with Intel, AMD, or hybrid integrated/discrete graphics solutions. It supports both single-GPU and multi-GPU setups, and its optimization routines adapt to the detected hardware profile at runtime. No specific graphics vendor or driver version is mandated, though current vendor drivers are recommended for consistent behavior.

Fps Booster For Windows runs alongside most game launchers, anti-gameplay enhancement systems, and overlay tools without requiring exclusions or special configuration. It is compatible with both windowed and fullscreen rendering modes and does not hook or inject into game processes, which preserves compatibility with titles that restrict third-party interference.

Resource requirements are modest: the application runs as a lightweight background process with a small memory footprint and negligible CPU overhead when idle. Administrative privileges are required only for the optional system-level optimization routines; core features operate under a standard user account.

Compatibility notes:

- Requires a 64-bit Windows 10 or Windows 11 installation with current cumulative updates applied.
- Supports DirectX 9 through DirectX 12 and Vulkan-based titles through system-level optimization rather than API interception.
- Functions on systems with 8 GB of RAM or more; 16 GB or higher is recommended for demanding titles.
- Coexists with virtualization-based security and standard Windows Defender configurations.
- Not intended for Windows Server editions, ARM-based Windows installations, or 32-bit operating systems.

## FAQ

**Does Fps Booster For Windows modify game files or install components into individual titles?**  
No. The application operates as an external optimization layer. It does not patch, inject into, or alter game executables, assets, or configuration files belonging to individual titles. All adjustments are applied at the operating system and runtime level and can be reverted through the application interface.

**Which Windows versions are supported?**  
Fps Booster For Windows targets 64-bit editions of Windows 10 and Windows 11. Administrative privileges are required for several optimization routines, including process priority management and background service handling.

**How does the application determine which processes to optimize?**  
The application enumerates active processes and applies configurable rules based on process type, resource usage, and user-defined profiles. Foreground applications can receive elevated scheduling priority, while non-essential background processes can be deprioritized or suspended according to the selected profile.

**Can I revert changes made by the application?**  
Yes. Every optimization action is tracked, and the application provides a restore function that returns modified settings to their pre-optimization state. A baseline snapshot is captured before any changes are applied, enabling full rollback.

**Does the application require a persistent background service?**  
A lightweight background component is used to monitor system state and apply profile rules in real time. This component can be disabled, in which case optimizations are applied only during manual activation sessions.

**What metrics are available for verifying performance impact?**  
The application includes an integrated telemetry panel reporting frame time consistency, process CPU and memory allocation, and background activity deltas. These metrics are collected locally and are not transmitted externally.

**Is the application compatible with anti-gameplay enhancement and kernel-level protection systems?**  
Fps Booster For Windows does not perform memory injection, driver installation, or hooking of game processes, which minimizes interaction with anti-gameplay enhancement systems. Compatibility depends on the specific protection implementation, and users should verify per-title requirements.

**How does the application handle multiple simultaneous user profiles?**  
Profiles are stored independently and can be switched at runtime. Each profile defines its own process rules, priority mappings, and background service policies, allowing separate configurations for different workloads or titles.

**What are the baseline system requirements?**  
A 64-bit Windows 10 or Windows 11 installation, administrative access, and sufficient free disk space for the application and its local telemetry logs. No additional runtime dependencies are required beyond the components bundled with the application.

## Disclaimer

This software is provided on an "as is" basis, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement. Fps Booster For Windows is a system-level performance tuning utility that modifies process priorities, thread scheduling behavior, and selected runtime parameters. While these adjustments are reversible and designed to operate within documented Windows APIs, they interact directly with the operating system's scheduler and resource management subsystems, and results will vary depending on hardware configuration, driver versions, background workload, and the specific applications in use.

No guarantee is made regarding measurable frame-rate gains, latency reduction, or stability improvements on any particular system. Performance outcomes are inherently workload-dependent, and the utility does not alter, patch, or inject code into third-party applications or game binaries. Users are solely responsible for evaluating whether the applied tuning profile is appropriate for their environment, for maintaining current system backups, and for verifying system stability after configuration changes. The authors and maintainers of Fps Booster For Windows accept no liability for data loss, system instability, hardware wear, voided warranties, or any direct, indirect, incidental, or consequential damages arising from the installation, configuration, or use of this software. By installing or running this software, you acknowledge that you have read and understood these terms and assume full responsibility for its deployment.