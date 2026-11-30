# Changelog

All notable changes to this project will be documented in this file.

The format is based on *Keep a Changelog*, and this project follows *Semantic Versioning*.

## [Unreleased]

## [1.6.28] - 2026-11-30
### Fixed
- macOS installer now includes both Intel and Apple Silicon architectures.

## [1.6.27] - 2026-08-13
### Fixed
- Loading/splash screen now uses `QSplashScreen` instead of the PyInstaller Tcl/Tk splash, which caused the splash to remain visible or not close at all on many PCs.
- Splash background is now always the colorFabb yellow (`#FFC400`) with the logo — no more inconsistent white background on other PCs.
- Splash timing is now correct: closed by Qt via `splash.finish(w)` only after the installer window is fully painted, eliminating the gap where neither splash nor window was visible.
- Removed Tcl/Tk and its runtime dependencies from the bundled EXE, reducing size.

## [1.6.26] - 2026-08-12
### Fixed
- Splash screen no longer blocks the installer window on slow machines; PyInstaller splash is now closed synchronously instead of via a deferred QTimer.
- Welcome page now shows a **Cancel** button so the installer can always be closed, even before the disclaimer checkbox is accepted.
- Disabled "Get started" button now shows a tooltip explaining the checkbox requirement.
- Fixed a brief race window that allowed a double-click to trigger two concurrent install runs when transitioning from step 3 to step 4.
- Fixed a typo (`componse`) in `make_yellow_icon` that left a stray variable in every icon build loop.

## [1.6.25] - 2026-04-24
### Fixed
- GitHub Releases now publish the Linux native binary alongside the Linux AppImage and checksum files.

## [1.6.24] - 2026-04-24
### Added
- Ubuntu Linux support: native config detection and installation for supported slicers under `~/.config/...`.
- Flatpak config detection and installation for supported slicers under `~/.var/app/.../config/...`.
- Linux build and release artifacts: native binary, AppImage, and SHA256 checksum files.

### Changed
- UI: slicer detection on Linux now reports installed slicers based on config roots and shows slicer-specific paths.
- Packaging: PyInstaller splash screen is now Windows-only so Linux builds do not depend on tkinter/Tcl-Tk.

## [1.6.23] - 2026-03-17
### Added
- Snapmaker Orca support: installs filament and process profiles into `%APPDATA%\Snapmaker_Orca\user\<id>\` for all detected numeric user folders, with fallback to `user\default`.

## [1.6.22] - 2026-03-09
### Fixed
- UI: Final "Done" screen now shows a `Close` button (instead of leaving the bottom-right button as `Install`).
- UI: Back navigation is disabled on the final screen to prevent returning to the install step after completion.

## [1.6.21] - 2026-03-09
### Added
- QIDI Studio support: installs filament and process profiles into `%APPDATA%\QIDIStudio\user\<id>\` for all detected numeric user folders, with fallback to `user\default`.

### Changed
- UI: clicking `Install` on step 3 now opens step 4 and starts the installation immediately.

## [1.6.20] - 2026-02-05
### Added
- AnyCubicSlicer support: installs filament and process profiles into `%APPDATA%\AnycubicSlicerNext\user\<id>\` (all numeric user folders; falls back to `user\default` if no numeric folders exist).

## [1.6.11] - 2025-12-23
### Added
- macOS DMG release support: GitHub Actions now automatically builds and releases DMG installers alongside Windows EXE.
- Version probe script (`_version_probe.py`) for automated version extraction during CI builds.

### Changed
- GitHub Actions workflow now builds for both Windows and macOS platforms.
- Release artifacts include both `.exe` (Windows) and `.dmg` (macOS) with SHA256 checksums.
- BambuStudio: stricter account detection — only install/remove in numeric `%APPDATA%\\BambuStudio\\user\\<id>` folders; use `user\\default` only when no numeric folders exist.

## [1.6.10] - 2025-12-18
### Changed
- BambuStudio: if multiple per-account folders exist under `%APPDATA%\BambuStudio\user\<id>`, install/remove profiles in all detected folders (supports multiple active accounts).

## [1.6.9] - 2025-12-18
### Fixed
- BambuStudio: detect per-account numeric folder under `%APPDATA%\BambuStudio\user\<id>` and install profiles into the active folder instead of always using `user\default`.

## [1.6.8] - 2025-12-16
### Changed
- CI signing: releases no longer fail if the certificate chain is not trusted on the runner (still requires the EXE to be signed).

## [1.6.7] - 2025-12-16
### Fixed
- CI code signing: surface the actual `signtool` error output (and avoid ambiguous exit code 1).

## [1.6.6] - 2025-12-16
### Fixed
- GitHub Actions: harden code signing step (sanitize base64 secret and validate PFX/password) to prevent signing failures.

## [1.6.4] - 2025-12-16
### Fixed
- GitHub Actions: fixed workflow validation error so release builds can run again.

### Changed
- Docs: user README and build instructions are now English-only.

## [1.6.3] - 2025-12-16
### Fixed
- CI/GitHub Releases build: remove hard-coded local paths and venv dependency so the Windows build works on GitHub Actions.

## [1.6.2] - 2025-12-16
### Added
- `--check-download` CLI mode to validate HTTPS download + ZIP integrity/extraction without running the GUI.

### Changed
- UI: Step 4 install flow uses a single install action (no duplicate install button).
- UI: Bottom navigation buttons have consistent spacing/margins on all steps.

### Fixed
- Packaging: kept required SSL/OpenSSL runtime dependencies so HTTPS downloads work in the packaged EXE.
- UI: Step 4 crash after removing the duplicate install button.
