# ADB Helper

A Flutter desktop app for macOS and Windows that gives you a clean GUI on top of ADB (Android Debug Bridge). Connect Android devices, browse installed apps, run shell commands, and manage packages — all without touching a terminal.

## Download

**macOS** — [Download ADB Helper v1.0.1](https://github.com/Molterous/ADB_Helper/releases/tag/v1.0.1), open the `.dmg`, and drag **ADB Helper** to your Applications folder.

---

## Features

### Devices
- Lists all connected Android devices and emulators (`adb devices -l`)
- Shows device model, serial ID, and connection state
- Auto-selects the first online device on launch
- Offline/unauthorized devices are shown but not selectable

### Shell
- Runs any `adb shell` command on the selected device
- Resizable output area with selectable, monospace text
- Command history (up to 50 entries) — click any past command to re-run it
- Separate stdout / stderr display with exit code

### Apps
- Lists installed packages via `pm list packages`
- Toggle between **third-party only** (default) and all packages including system apps
- Filter packages by name in real time
- Per-package actions via a context menu:
  - **Clear cache** — removes temporary files only
  - **Clear data** — wipes all app data (logins, settings)
  - **Uninstall** — removes the app entirely (with confirmation)
- Friendly display names derived from package identifiers

### System Tray (macOS / Windows)
- Runs in the background after the window is closed; lives in the menu/system tray
- Tray menu mirrors the app:
  - **Devices** submenu — switch active device without opening the window
  - **Apps** submenu — clear cache, clear data, or uninstall any of the first 30 apps directly from the tray
  - **Refresh** — reloads devices and packages
  - **Open ADB Helper** — brings the window back
  - **Quit** — exits the app and removes the tray icon
- Closing the window hides it (does not quit); use **Quit** from the tray to exit fully

### Settings
- Configure the path to the `adb` binary (defaults to `adb` on PATH)
- **Auto-detection**: if the bare `adb` name can't be resolved (GUI apps don't always inherit shell PATH), the app automatically tries:
  1. Your login shell (`~/.zshrc` / `~/.bash_profile` via `which adb`)
  2. `~/Library/Android/sdk/platform-tools/adb` (Android Studio default)
  3. Common Homebrew / manual install locations (`/opt/homebrew/bin/adb`, `/usr/local/bin/adb`)
- **Validate & save** button confirms the binary is reachable before saving
- Link to the official Android Platform Tools download page

---

## Requirements

| Platform | Minimum OS |
|----------|-----------|
| macOS    | 10.14 Mojave |
| Windows  | Windows 10 |

**ADB must be installed separately.** Download [Android Platform Tools](https://developer.android.com/studio/releases/platform-tools) and either add `platform-tools` to your PATH or point Settings to the full binary path.

---

## Build from Source

```bash
# Prerequisites: Flutter SDK ≥ 3.4.4, Dart SDK ≥ 3.4.4

flutter pub get

# macOS
flutter build macos --release

# Windows
flutter build windows --release
```

Output is in `build/macos/Build/Products/Release/` or `build/windows/x64/runner/Release/`.

---

## Tech Stack

| Package | Purpose |
|---------|---------|
| `provider` | State management (`AppState` / `ChangeNotifier`) |
| `shared_preferences` | Persisting ADB path across sessions |
| `tray_manager` | System tray icon and context menu |
| `window_manager` | Hide-on-close, window focus, title |
| `url_launcher` | Opening external links (Platform Tools download) |

---

## Project Structure

```
lib/
├── main.dart               # Entry point; tray init, theme, provider setup
├── models/
│   └── device.dart         # Device model (id, state, model name)
├── screens/
│   ├── splash_screen.dart  # 2-second splash with app icon
│   ├── main_layout.dart    # NavigationRail shell; wires tray callbacks
│   ├── devices_screen.dart # Device list UI
│   ├── shell_screen.dart   # Shell input, resizable output, history
│   ├── apps_screen.dart    # Package list, filter, per-app actions
│   └── settings_screen.dart# ADB path config, validation, about
├── services/
│   ├── adb_service.dart    # All ADB subprocess calls
│   ├── settings_service.dart # shared_preferences wrapper
│   └── tray_service.dart   # Tray icon, menu building, window hide/show
├── state/
│   └── app_state.dart      # Single ChangeNotifier; devices, shell, packages
└── widgets/
    ├── confirm_dialog.dart  # Reusable destructive-action dialog
    └── help_panel.dart      # Collapsible contextual help panels
```
