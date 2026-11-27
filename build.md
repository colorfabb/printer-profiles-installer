# Build / release (dev)

This repo builds a Windows **single-file** installer EXE (PyInstaller onefile).

macOS and Linux builds are also supported, but must be built on their respective platforms.

## Build (local)

```powershell
# Check if the logo exists
Test-Path .\logo\cF_Logo.png   # True

# Clean build (include logo)
taskkill /IM "colorFabbInstaller_v*.exe" /F 2>$null
Remove-Item -Recurse -Force .\dist, .\build -ErrorAction SilentlyContinue

# Build a single EXE via the (custom) .spec
# This keeps the output as one file, while allowing us to exclude unused Qt/PySide6
# components to reduce size.
# Windows "File version" / "Product version" are set automatically based on VERSION in main.py.

# (Optional) UPX compression: set UPX_DIR to the folder containing upx.exe
# $env:UPX_DIR = "C:\Tools\upx"

# (Optional) Extra size trims (still 1 EXE)
# - CF_EXCLUDE_QJPEG=1          -> removes Qt JPEG plugin (only if you never need JPG)
# - CF_EXCLUDE_OPENGL_SW=1      -> removes Qt software OpenGL fallback (big win, but may cause
#                                 rendering issues on some PCs / remote desktop setups)
# Example:
# $env:CF_EXCLUDE_OPENGL_SW = "1"
# $env:CF_EXCLUDE_QJPEG = "1"

python -m PyInstaller --noconfirm --clean ".\colorFabb Filament Installer.spec"
```

## Build on Linux (Ubuntu)

On Linux, use the helper script:

```bash
bash ./build-linux.sh
```

This creates:
- a Linux PyInstaller binary in `dist/`
- a stable Linux binary at `dist/colorFabbInstaller`
- a versioned AppImage in `dist/`
- a stable `colorFabbInstaller-x86_64.AppImage`
- matching `sha256` files for each artifact

Linux installer targets:
- Native/AppImage-style slicer configs in `~/.config/...`
- Flatpak slicer configs in `~/.var/app/.../config/...`

## Release build (recommended)

`build-release.ps1`:
- builds the EXE
- writes a SHA256 checksum file next to the EXE
- (optional) code-signs the EXE with a PFX

```powershell
./build-release.ps1
```

### Download self-test (without installing)

Useful to verify HTTPS download + ZIP validation inside the packaged EXE.

```powershell
$exe = Get-ChildItem .\dist\colorFabbInstaller_v*.exe | Select-Object -First 1
& $exe.FullName --check-download
```

## GitHub Releases (EXE as an asset)

Push a tag to trigger a release build:

```powershell
git tag v1.6.3
git push origin v1.6.3
```

The GitHub Actions workflow builds and uploads:
- `dist\colorFabbInstaller_vX.Y.Z.exe`
- `dist\colorFabbInstaller_vX.Y.Z.sha256.txt`
- `dist/colorFabbInstaller_vX.Y.Z.dmg`
- `dist/colorFabbInstaller_vX.Y.Z.dmg.sha256.txt`
- `dist/colorFabbInstaller_vX.Y.Z-x86_64.AppImage`
- `dist/colorFabbInstaller_vX.Y.Z-x86_64.AppImage.sha256.txt`
- `dist/colorFabbInstaller`
- `dist/colorFabbInstaller.sha256.txt`
- `dist/colorFabbInstaller-x86_64.AppImage`
- `dist/colorFabbInstaller-x86_64.AppImage.sha256.txt`

## Code signing

Requires: a code signing certificate (usually PFX) + `signtool.exe` (Windows SDK).

```powershell
$pw = Read-Host -AsSecureString "PFX password"
./build-release.ps1 -Sign -PfxPath "C:\path\to\colorfabb.pfx" -PfxPassword $pw
```

Or using `PSCredential`:

```powershell
$cred = Get-Credential -Message "Enter PFX password" -UserName "ignored"
./build-release.ps1 -Sign -PfxPath "C:\path\to\colorfabb.pfx" -PfxCredential $cred
```

### Code signing in GitHub Actions (optional)

Set these repo secrets to enable signing in CI:
- `CODESIGN_PFX_BASE64` (base64 of your `.pfx`)
- `CODESIGN_PFX_PASSWORD` (password)

Without these secrets the workflow will produce unsigned builds.

## Verification checklist (after release)

```powershell
# 1) Download the .exe and .sha256.txt from GitHub Releases.
# 2) Verify the hash locally:
$sha = Get-Content .\colorFabbInstaller_vX.Y.Z.sha256.txt
$local = (Get-FileHash -Algorithm SHA256 .\colorFabbInstaller_vX.Y.Z.exe).Hash.ToLowerInvariant()
$sha -match $local
```

## macOS build (.app) + DMG

### Important limitation

- You must build the macOS `.app` on a macOS machine (local Mac or a CI runner like GitHub Actions `macos-*`).
- Use a universal2 Python from python.org. If `.venv` was created with a single-architecture Python, remove and recreate that environment with the universal2 interpreter first.
- The macOS build targets both Intel (`x86_64`) and Apple Silicon (`arm64`). The release workflow checks both architectures and runs a startup smoke test on each native runner. Test the GUI on both Mac types before release.

### Build the .app

On macOS:

```bash
./build-macos.sh
```

This runs the existing PyInstaller spec and outputs a `.app` under `dist/`.

### Create a .dmg

On macOS:

```bash
APP="dist/colorFabbInstaller_vX.Y.Z.app"
STAGING="dist/dmg-staging"

rm -rf "$STAGING"
mkdir -p "$STAGING"

cp -R "$APP" "$STAGING/"
ln -sf /Applications "$STAGING/Applications"

hdiutil create \
	-volname "colorFabb Filament Installer" \
	-srcfolder "$STAGING" \
	-ov -format UDZO \
	"dist/colorFabbInstaller_vX.Y.Z.dmg"
```

### Signing / notarization (recommended for real users)

Unsigned macOS apps will typically show Gatekeeper warnings.

- Code-sign the `.app` with a **Developer ID Application** certificate (`codesign`)
- Notarize the distribution (`xcrun notarytool submit ... --wait`)
- Staple the ticket (`xcrun stapler staple ...`)

Exact signing/notarization details depend on how you store credentials (local keychain vs CI).
