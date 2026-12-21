# Safety

VirtualBattery is a user-space simulator. It is designed to be safe to run on a working Macintosh/Hackintosh without touching the boot chain, system security, or anyone else's files.

## What VirtualBattery never does

- No kernel extensions, system extensions, DriverKit extensions, or virtual HID devices
- No EFI or OpenCore changes, no boot arguments, no ACPI/SSDT tables, no NVRAM writes
- No changes to SIP, Gatekeeper, AMFI, or any security or privacy setting
- No `sudo`, authorization prompts, privileged helpers, or system-wide installations
- No `launchctl` calls, agent bootstrapping, or background launch of a second copy while the app is running
- No writes outside the user's own home folder
- No network access, telemetry, analytics, or update checks
- No reading, editing, or deleting other apps' files, icons, or LaunchAgents
- No claims that macOS recognizes the simulated battery as a power source

## What the app does touch

### Always (inside your account)

- `~/Library/Application Support/VirtualBattery/state.json` — current simulation state and preferences, written atomically every tick and on quit
- `~/Library/Application Support/VirtualBattery/state.backup.json` — previous valid state for crash recovery
- `~/Library/Preferences/com.virtualbattery.VirtualBattery.plist` — standard app preferences (last selected section, window frame)
- macOS-managed window state

### Only when you turn on Launch at Login

- `~/Library/LaunchAgents/com.virtualbattery.VirtualBattery.agent.plist`

Safety rules around this file:

- Its `Label` is always `com.virtualbattery.VirtualBattery.agent`.
- Before writing or removing it, the app reads any existing file at that exact path. If it is unreadable or its `Label` is not ours, the app refuses and reports an error; the existing file is left untouched byte for byte.
- The app never lists, reads, or modifies any other file in `~/Library/LaunchAgents`.
- The agent runs only at login (`RunAtLoad = true`, `KeepAlive = false`, `LimitLoadToSessionType = Aqua`) and passes `--background` so no window opens.
- Turning the toggle off removes only our plist.

### Only when you ask

- Export Report writes a Markdown file to the exact location you choose in the system save panel.
- Copy Report writes the diagnostic report to the general pasteboard.
- Show State File opens Finder with `state.json` selected.

## Native integration boundary

Making macOS itself show a battery is not implemented and cannot be done from user space with public APIs. VirtualBattery does not attempt it, and no driver-level files will be created.
