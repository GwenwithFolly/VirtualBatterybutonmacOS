# VirtualBattery but on macOS

> This project was inspired by: https://www.lab-z.com/zvb/

Want a MacBook-style battery experience on your Mac desktop? VirtualBattery brings it to macOS.

Inspired by a Windows battery simulation application I used for months, VirtualBattery recreates the MacBook-style battery experience with a controllable simulated battery in your menu bar and its own application window.

VirtualBattery is a **simulator**. It is a closed-source, native Intel & Apple Silicon macOS app. This page hosts the downloads and the safety notes.

## Application Preview

> **Important:** These screenshots were captured on Golden Gate M3 MacBook Pro. This is not the default application experience. Your installation will retain its own macOS appearance and interface (Tahoe is the focus target under Golden Gate.)
> 
### Main Application (beta.2.1 quick-fix released)

<p align="center">
  <img src="virtualawawa.png" alt="VirtualBattery main application" width="750">
</p>

### Default Popover View

<p align="center">
  <img src="virtualdefaultpopview.png" alt="VirtualBattery default menu bar popover" width="500">
</p>

### Hide Controls Popover View (Not-So Secret Button)

<p align="center">
  <img src="virtaulmenubarpop.png" alt="VirtualBattery alternate menu bar popover" width="500">
</p>

## Discover VirtualBattery

<a href="https://sitepatent.com/?utm_source=partner-site&utm_medium=badge" target="_blank" rel="nofollow noopener noreferrer">
  <img src="https://sitepatent.com/api/badge?style=classic" alt="Listed on SitePatent" height="54" />
</a>

## Beta Cycle

VirtualBattery is in beta 2.0(up to 5.0). The source code will be published after the beta cycle. Until then, this repository holds only the downloads, the safety notes, and the license.

## Download and install

1. Open the [Releases](../../releases/latest) page and download the newest `VirtualBattery-x.y.z.dmg`.
2. Open the DMG.
3. Drag VirtualBattery into the Applications folder.
4. Open VirtualBattery from Applications.

The app checks the release page every 3 hours. When a newer version is out, it shows a notice and a **Download** button. To upgrade, quit the app, replace the old copy in Applications, and open it again.

### First launch: “cannot verify the developer”

The app is not signed with an Apple Developer ID, so macOS may block the first launch. This is expected.

1. In Finder, open Applications.
2. Control-click (or right-click) VirtualBattery and choose **Open**.
3. Click **Open** in the dialog.

If macOS still blocks it, open **System Settings → Privacy & Security**, scroll down to the message about VirtualBattery, and click **Open Anyway**.

## Safety

- **It does not touch your real battery.** It does not read, charge, drain, or change your real battery or power adapter.
- **It does not change macOS or firmware.** It never touches ACPI, SMC, EFI, NVRAM, OpenCore, SIP, Gatekeeper, or macOS power settings. It does not run `pmset` or `launchctl`, and it never asks for an administrator password.
- **It is not Apple's battery menu.** The menu bar icon belongs to this app and is marked as simulated. macOS and other apps cannot see this battery as a power source.
- 
## Features

- **Menu bar battery:** the fill grows with the simulated level, turns red at 20% or lower with a warning sign, and light green at 90% or higher. A bolt shows while simulated charging is on.
- **Battery page:** large liquid gauge, live status, quick actions, time remaining, capacity, and health.
- **Simulation page:** manual level control, AC or battery power, charging and discharging toggles, rates, and a low-battery threshold.
- **Battery Health page:** design capacity, maximum capacity, health, cycle count, and condition.
- **Advanced page:** launch at login, menu bar toggle, update interval, read-only native status check, diagnostics export, updates, and reset.
- **Persistence and recovery:** the simulation keeps running with the window closed and catches up on time passed while the app was closed.

## Requirements

- macOS 26.7.3 Tahoe & macOS 27.1 rest untested (macOS 15 is not our target at least not with UI)
- Built for Intel (x86_64) Macs and Apple Silicon Macs. (if not, please report it in this repo.)

## Generative-AI usage

- I did indeed used AI for the heavy stuff(Parts I couldn't figure out to code I'm not advanced). But I was making sure everything works every single time to provide no-issue experience.

## Data collection

- The app does not have a remote logging system that I can monitor from my own Mac. The Diagnostics section is entirely local, and diagnostic files must be manually submitted through an issue in this repository.

## License

Closed source. All rights reserved. See `LICENSE` in this repository.
