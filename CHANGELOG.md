# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.2] - 2026-12-12

### Fixed
- Wallpaper was no longer applied on COSMIC Epoch 1.12+: `cosmic-bg` now keeps one background config per theme mode (`com.system76.CosmicBackground.Dark` / `.Light`) and no longer shows the shared `com.system76.CosmicBackground` config the app was writing. The app (and `bing-wallpaper.sh`) now write both per-mode configs, atomically, and let `cosmic-bg` reload by itself instead of killing it; the shared config and the restart are kept for older COSMIC releases.

### Changed
- libcosmic → `6486379`; ported to the generic `cosmic::surface::Action<Message>` / `cosmic::Action::Surface` API. Other dependencies updated to their latest compatible versions.
- `just install-local` now really restarts the applet: it stops it by its 15-character process name (the full name never matched) and again after the new binary is in place.

## [0.4.1] - 2026-08-20

### Fixed
- Panel-icon popup crash (`xdg_surface` `unconfigured_buffer`, Protocol error 3) under the shipped COSMIC compositor: the applet was killed on click (and earlier on hover) and respawned by the panel, so the icon kept disappearing. Ported to libcosmic `511384f` (the revision the crash-free stock applets build from).

### Changed
- libcosmic → `511384f`, enabled the `tokio` feature, `futures-channel` → 0.3.34; ported source to the new libcosmic API (`app_popup` live-settings arg, `Subscription::run` via a process-global receiver, `style()` → `iced::theme::Style`, `iced_runtime` path moves, `cosmic::widget` builders). Popup width raised to 380px (≥ the popup container's 360px floor). Requires rustc 1.93+.

## [0.4.0] - 2026-02-06

### Changed

- **COSMIC Panel Applet**: Complete architecture conversion from system tray to native COSMIC panel applet
  - App now lives directly in the COSMIC panel as a native applet
  - Click the panel icon to open a popup with quick controls
  - Applet auto-starts with the panel — no autostart entries or lockfiles needed
  - Settings window launched via popup or `--settings` flag

- **Simplified Architecture**: Removed system tray in favor of panel-native approach
  - `applet.rs` replaces `tray.rs` — native COSMIC panel integration
  - `settings.rs` replaces `app.rs` — dedicated settings window
  - `main.rs` simplified to 3-mode dispatch: applet (default), --settings, --fetch
  - Background D-Bus service and timer run in a thread within the applet process

### Removed

- **ksni** dependency (StatusNotifierItem/system tray protocol)
- **notify** dependency (filesystem watching for theme changes)
- **image** dependency (icon generation)
- All lockfile management (COSMIC panel manages applet lifecycle)
- All autostart logic (panel applets auto-start with the panel)
- Theme file watching and dynamic icon generation (panel handles icon theming)
- `tray.rs` and `app.rs` source files

---

## [0.3.5] - 2026-02-05

### Fixed

- **Settings Menu in Flatpak**: Fixed "Settings..." menu item not opening GUI
  - Uses `flatpak-spawn --host` to launch from within sandbox
  - The `flatpak` binary isn't available inside the sandbox, so must spawn on host

- **Improved Lockfile Detection**: More robust detection of running instances
  - Added PID validation to verify process is actually running (native only)
  - Skip PID check in Flatpak since PIDs don't translate across sandbox boundary
  - Auto-cleanup of stale lockfiles when process is dead

### Changed

- **Code Cleanup**: Consolidated duplicate code and fixed clippy warnings
  - Removed unused i18n dependencies
  - Centralized `cleanup_old_wallpapers` and `extract_date_from_filename` in service.rs
  - Centralized `app_config_dir` in config.rs

---

## [0.3.4] - 2026-01-27

### Added

- **Dynamic Theme-Colored Icons**: Tray icons now use COSMIC theme accent and foreground colors
  - Icons generated dynamically at runtime using system theme colors
  - Automatically updates when theme changes

### Changed

- **Improved Theme Detection**: Added file mtime tracking for more reliable theme change detection
  - No longer relies solely on inotify events
  - Works better across suspend/resume cycles

---

## [0.3.3] - 2026-01-20

### Fixed

- **Autostart Lockfile Detection**: Fixed lockfile detection across reboots
  - Uses `/proc/stat` boot time to detect stale lockfiles from previous boots
  - Prevents app from failing to start after reboot

- **Suspend/Resume Reliability**: Fixed tray icon disappearing after suspend/resume
  - Tray now detects suspend events and restarts appropriately

- **Tray Menu Icons**: Updated to symbolic style for consistency with COSMIC design

---

## [0.3.2] - 2026-01-18

### Changed

- **COSMIC Style Settings**: Redesigned main view to match COSMIC design language
  - Region selector and Daily Update now in proper settings section
  - Uses `settings::section()` and `settings::item()` widgets
  - Timer toggle converted from button to standard COSMIC toggler
  - Clean, consistent styling matching COSMIC Settings app

---

## [0.3.1] - 2026-01-18

### Fixed

- **Flatpak Path Detection**: Fixed COSMIC theme detection in Flatpak
  - Now correctly reads from host's ~/.config/cosmic instead of sandboxed config
  - Fixes theme-aware icons not updating in Flatpak

- **Theme Detection**: Added periodic polling fallback for theme changes
  - Theme updates now happen within ~1 second instead of relying only on inotify

- **Quit/Restart Reliability**: Improved cleanup when quitting from tray menu
  - Added delay to ensure D-Bus resources are properly released
  - Lockfile now removed inside tray cleanup (not just in main)
  - Fixes issue where app wouldn't restart after quitting

---

## [0.3.0] - 2026-01-18

### Changed

- **Flatpak-Ready Architecture**: Major refactoring for Flatpak sandbox compatibility
  - Merged daemon functionality into tray process (no more separate daemon)
  - Replaced systemd timer with internal timer implementation
  - Added XDG autostart entry creation on first run
  - Removed all systemd service dependencies

- **Tray Menu Simplification**:
  - Renamed "Open Application" to "Settings ..."
  - Removed "Open Wallpaper Folder" (not useful in sandbox)

- **ksni 0.3 Compatibility**: Updated for Flatpak PID namespace handling
  - Uses `disable_dbus_name()` for unique D-Bus names in sandbox

- **Install Script Updates**:
  - Fixed APP_ID to `io.github.reality2_roycdavies.cosmic-bing-wallpaper`
  - Updated install.sh to use XDG autostart instead of D-Bus service
  - Updated install-appimage.sh to use XDG autostart instead of systemd

### Removed

- Systemd user services (`cosmic-bing-wallpaper-daemon.service`, etc.)
- Separate daemon process
- "Open Folder" button from history view
- 25 unused tray icon variants (kept only 4 24px icons)

---

## [0.1.5] - 2026-01-17

### Changed

- **Tray Icon Indicators**: Switched to colored indicators for better visibility
  - Green tick for timer enabled (auto-update ON)
  - Red cross for timer disabled (auto-update OFF)
  - White background circle behind indicator for contrast at all sizes
  - Original mountain/landscape icon design preserved
  - High-quality 24px icons scaled from 64px using LANCZOS resampling

---

## [0.1.4] - 2026-01-16

### Added

- **D-Bus Daemon Architecture**: Complete refactoring to daemon+clients model
  - New `daemon.rs` implementing `org.cosmicbing.Wallpaper1` D-Bus service
  - New `dbus_client.rs` for client-side D-Bus proxy
  - Tray now communicates with daemon via D-Bus for instant synchronization
  - D-Bus service file for automatic daemon activation

- **Theme-Aware Tray Icons**: System tray icons adapt to dark/light mode
  - Light (white) icons for dark mode panels
  - Dark (black) icons for light mode panels
  - Instant theme detection via inotify file watching (no polling)
  - Icons embedded as pixmaps to bypass COSMIC icon theme lookup issues

- **Improved Tray Toggle Feedback**: Timer on/off state now visually reflected
  - Different icons for enabled vs disabled states
  - Smooth icon transitions without tray restart

- **File System Watching**: Using `notify` crate for instant theme change detection
  - Watches COSMIC theme config file directly
  - No CPU overhead from polling

### Changed

- **Tray Service Management**: Now managed via systemd user services
  - `cosmic-bing-wallpaper-daemon.service` for background D-Bus daemon
  - `cosmic-bing-wallpaper-tray.service` for system tray
  - Proper service dependencies and restart handling

- **Installation Scripts**: Improved upgrade handling
  - Services stopped before binary update
  - Old binary removed before copying new one (avoids overwrite prompts)
  - Services automatically restarted after upgrade

### Technical Details

#### D-Bus Interface

The daemon exposes these methods via `org.cosmicbing.Wallpaper1`:

```
Methods:
  FetchWallpaper(apply: bool) -> String
  GetTimerEnabled() -> bool
  SetTimerEnabled(enabled: bool)
  GetWallpaperDir() -> String
  GetCurrentWallpaper() -> String
```

#### Theme Detection

COSMIC stores theme preference at:
```
~/.config/cosmic/com.system76.CosmicTheme.Mode/v1/is_dark
```

Values: `true` for dark mode, `false` for light mode.

#### Icon Pixmap Format

SNI protocol expects ARGB format (not RGBA):
```rust
// Convert RGBA to ARGB
for pixel in img.pixels() {
    let [r, g, b, a] = pixel.0;
    argb_data.extend_from_slice(&[a, r, g, b]);
}
```

### Dependencies Added

- `zbus = "4"` - D-Bus library for daemon/client communication
- `notify = "6"` - File system watching for theme changes
- `image = "0.24"` - PNG decoding for embedded icons

### Known Issues

- COSMIC's StatusNotifierWatcher doesn't reliably find custom icons in user directories during dynamic updates (workaround: embedded pixmaps)
- Menu labels in dbusmenu don't refresh dynamically in COSMIC (workaround: use icon changes for state indication)

---

## [0.1.3] - 2026-01-16

### Added
- Initial system tray implementation using ksni crate
- Timer toggle from tray menu
- Open application and wallpaper folder from tray

### Fixed
- Various bug fixes from code review

---

## [0.1.2] - 2026-01-15

### Added
- GUI application with libcosmic
- History browser for past wallpapers
- Region selector for 21 Bing markets
- Systemd timer integration

---

## [0.1.1] - 2026-01-15

### Added
- AppImage packaging
- Desktop entry and icons

---

## [0.1.0] - 2026-01-15

### Added
- Initial release
- Shell script for basic functionality
- Core Bing API integration
