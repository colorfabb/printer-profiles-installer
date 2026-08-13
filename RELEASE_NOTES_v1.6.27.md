# Release notes — v1.6.27

Date: 2026-08-13

## Fixed

- Loading/splash screen now uses `QSplashScreen` instead of the PyInstaller Tcl/Tk splash, which caused the splash to remain visible or not close at all on many PCs.
- Splash background is now always the colorFabb yellow (`#FFC400`) with the logo — no more inconsistent white background on other PCs.
- Splash timing is now correct: closed by Qt via `splash.finish(w)` only after the installer window is fully painted, eliminating the gap where neither splash nor window was visible.
- Removed Tcl/Tk and its runtime dependencies from the bundled EXE, reducing size.
