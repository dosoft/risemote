# Changelog

## [Unreleased]

## [2.0.5] - 2026-12-11

### Fixed

- Tooltips from the hidden main window no longer appear over the movement popup.

## [2.0.4] - 2026-12-11

### Added

- RiseMote performs the required Bluetooth pairing automatically when connecting to a desk. If automatic pairing fails, the app explains how to pair the desk in Windows Settings.

### Fixed

- Transient Windows Bluetooth pairing and connection failures are retried automatically.
- Auto-connect no longer starts while Find desk is open.
- Find desk shows Bluetooth availability and scan errors.
- Desks saved by earlier versions are recognized and reconnected correctly.
- Changing the minimum or maximum height while connected no longer corrupts height decoding and movement.
- Height fields accept a decimal point in Windows locales that normally use a comma.

## [2.0.3] - 2026-12-08

### Changed

- Reduced background CPU usage while RiseMote is idle.
- Reduced repeated work and memory use during Bluetooth searches.

## [2.0.2] - 2026-12-08

### Added

- A dialog offers to install a pending update the next time the main window opens.
- The tray update item shows the target version.

## [2.0.1] - 2026-12-07

### Fixed

- Removed the gray border around the tray movement popup.
- Settings, Bluetooth scan, and the preset editor share one taskbar button with the main window and block interaction with it while open.
- Esc now closes Settings and the preset editor.
- The preset editor opens with the name field focused.
- Diagnostics opens File Explorer with the exported report or latest log selected. Settings displays export and log-folder errors.

## [1.2.5] - 2026-12-07

### Changed

- RiseMote 2.0 uses a new installer that the 1.2.x updater cannot run directly. Version 1.2.5 lets you upgrade from within the app while keeping your settings, presets, shortcuts, and selected desk.

## [2.0.0] - 2026-12-06

### Changed

- Cut idle memory use by about 45% and reduced the installer from 33 MB to 4.4 MB.
- The new installer supports in-app updates for 2.x.

### Fixed

- Upgrades from 1.2.4 or earlier repair the Windows startup entry and remove obsolete Start menu and uninstall entries.

### Upgrade notes

- On 1.2.x, update to 1.2.5 first or run `RiseMote-win-Setup.exe` directly. Both paths preserve settings and presets.

## [1.2.4] - 2026-11-06

### Fixed

- Settings and Bluetooth device windows can now be moved by dragging their title bars.

## [1.2.3] - 2026-11-02

### Fixed

- Enabling **Start with Windows** in RiseMote restores the startup entry if it was disabled in Windows.

## [1.2.2] - 2026-10-22

### Fixed

- Connecting to the desk now takes about one second instead of 30 seconds.
- RiseMote retries lost desk connections for up to ten minutes.
- Reconnect attempts time out sooner when Windows reports the desk is unreachable.
- A lost Bluetooth connection no longer causes long delays when disconnecting or pressing **Stop**.

## [1.2.1] - 2026-09-27

### Fixed

- Corrected the position of the notification window.

## [1.2.0] - 2026-09-26

### Changed

- Cut memory use by about 60%, roughly halved startup time, and reduced the installer download to about one-third of its previous size.

## [1.1.2] - 2026-08-27

### Fixed

- New presets default to the configured minimum height when the desk is disconnected.
- A failed move no longer blocks later moves or the **Stop** command.
- The tray movement popup closes when you restore the main window during a move.
- Settings reports missing preset names and identifies invalid preset height fields.

### Changed

- Updated the website icon to match the app and reduced the logo download size.

## [1.1.1] - 2026-08-27

### Changed

- Checking for updates from the tray shows a notification if the app is up to date. If an update is available, the tray menu offers **Update**.
- Updated the app icon throughout Windows and RiseMote.

## [1.1.0] - 2026-08-26

### Added

- Added **Check for updates** to the tray menu.
- Added Stream Deck setup instructions and a sample desk-control layout.

### Changed

- The Bluetooth window shows the connected desk and lets you disconnect while scanning.
- The Bluetooth window is wider, aligns device details in columns, highlights likely compatible desks, and closes with Esc.
- Tray menus and movement notifications switch languages immediately.

### Fixed

- The main window no longer flashes when RiseMote starts minimized.
- The Bluetooth device list keeps its selection while refreshing.
- RiseMote reconnects faster to previously paired desks when Windows has cached their Bluetooth services.

## [1.0.3] - 2026-08-25

### Fixed

- Fixed a missing tray icon when RiseMote starts minimized.

## [1.0.2] - 2026-08-25

### Changed

- The update dialog explains that restarting installs the downloaded update.

### Fixed

- When RiseMote starts minimized, the tray icon appears immediately while the desk reconnects.

## [1.0.1] - 2026-08-25

### Changed

- Errors appear as temporary notifications at the bottom of the main window.

### Fixed

- Launching RiseMote again restores the window if the app is already running in the tray.

## [1.0.0] - 2026-08-25

### Added

- Bluetooth discovery, connection, and automatic reconnection for IKEA IDÅSEN and compatible LINAK DPG desks.
- Live desk height, press-and-hold controls, target-height movement, and an immediate **Stop** command.
- Height presets with optional global shortcuts.
- Configurable minimum and maximum desk heights.
- English and Russian interfaces with light, dark, and system themes.
- Tray controls, connection status, movement progress, and a connection notification when starting minimized.
- Separate options for minimizing to the tray, closing to the tray, and starting with Windows.
- In-app updates and per-user installation without administrator rights.
