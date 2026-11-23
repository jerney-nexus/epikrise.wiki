# Installers

Build each installer on the matching host platform. Local builds are unsigned unless noted otherwise.

## macOS Installers

Build on macOS after installing the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) and Tesseract with German, English, French, Italian, and Spanish language data. See [Local native setup](https://github.com/jerney-nexus/epikrise/blob/main/CONTRIBUTING.md#local-native-setup) for OCR setup details:

```sh
pnpm tauri build
```

This creates the macOS app and disk image in `src-tauri/target/host-<host-triple>/release/bundle/`.

macOS Intel runtime support is unverified. On Catalina 10.15.7, the app opened to a gray window without rendering; Intel runtime testing remains deferred. A successful build does not establish runtime compatibility.

## Linux Installers

Build on Linux after installing the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/), Tesseract, and German, English, French, Italian, and Spanish language data. The dev container includes these dependencies. Run:

```sh
pnpm tauri build
```

This creates AppImage, Debian (`.deb`), and RPM packages under `src-tauri/target/host-<host-triple>/release/bundle/`.

### Linux Credential Storage

Epikrise stores provider credentials in the desktop's Secret Service keyring. Some lightweight desktop installations, including Lubuntu, may not include a keyring service by default. On Debian or Ubuntu, install GNOME Keyring and Seahorse if needed:

```sh
sudo apt install gnome-keyring seahorse
```

GNOME Keyring provides the Secret Service backend; Seahorse is the graphical tool for managing its stored passwords. Make sure the keyring service starts with your desktop session before using credential storage in Epikrise.

## Windows Installers

### Local Windows build

Build on a matching native Windows host. Full prerequisites, Tesseract language data setup, and troubleshooting are in [Windows native build](Windows-Native-Build).

From the repository root in PowerShell:

```powershell
$pnpmShimDir = Join-Path $env:LOCALAPPDATA 'Epikrise\corepack'
New-Item -ItemType Directory -Path $pnpmShimDir -Force | Out-Null
corepack.cmd enable --install-directory $pnpmShimDir pnpm
$env:Path = "$pnpmShimDir;$env:Path"

node --version
pnpm.cmd --version
rustc -vV
pnpm.cmd install --frozen-lockfile
$env:EPIKRISE_TESSDATA_DIR = 'C:\Program Files\Tesseract-OCR\tessdata'
Test-Path (Join-Path $env:EPIKRISE_TESSDATA_DIR 'deu.traineddata')
Test-Path (Join-Path $env:EPIKRISE_TESSDATA_DIR 'eng.traineddata')
Test-Path (Join-Path $env:EPIKRISE_TESSDATA_DIR 'fra.traineddata')
Test-Path (Join-Path $env:EPIKRISE_TESSDATA_DIR 'ita.traineddata')
Test-Path (Join-Path $env:EPIKRISE_TESSDATA_DIR 'spa.traineddata')
```

The version commands should report Node 22 and pnpm 12.15.0. All five `Test-Path` commands must print `True`. Then run one command matching the host architecture.

Windows ARM64:

```powershell
.\scripts\build-native-windows.cmd arm64 diagnostic
```

Windows x64:

```powershell
.\scripts\build-native-windows.cmd x64 diagnostic
```

The command produces an unsigned diagnostic installer under `src-tauri/target/host-<host-triple>/<target>/release/bundle/`. The first build needs network access to download and verify OCR sources and PDFium.

### Dev Container cross-build

From the native Linux ARM64 Dev Container (not Linux x64 or CPU emulation), run `pnpm windows:setup` interactively. The setup script installs `cargo-xwin` if needed, then prompts you to review the Microsoft SDK/CRT license. Typing `ACCEPT` gates downloading the pinned SDK/CRT; it is not required to install `cargo-xwin`. The manual setup path is for local interactive use, not CI; the approved CI setup path is described in [Cross-platform Actions builds](Cross-Platform-Builds).

Then explicitly opt in for the current shell and build diagnostic NSIS installers:

```sh
export EPIKRISE_ALLOW_LINUX_WINDOWS_CROSS_BUILD=true
pnpm windows:build:x64
pnpm windows:build:arm64
pnpm windows:build
```

This exception is limited to unsigned diagnostic NSIS builds. Release builds, MSI/MSIX, other package selections, generic `pnpm tauri build`, and Actions cross-builds are not supported; normal and release builds remain native. The installers are written under `src-tauri/target/host-<host-triple>/<target>/release/bundle/nsis/`. Each includes the offline WebView2 installer, adding about 127 MB. Initial tool and asset downloads require network access after the opt-in and setup license gate. See [Windows native build](Windows-Native-Build#manual-linux-arm64-cross-build) for details.

Local `pnpm tauri build` compiles Epikrise and OCR for the physical host OS and architecture; native host/target mismatches fail closed. The only cross-build exception is an explicit human Linux x64/ARM64 Windows NSIS build. GitHub Actions and release builds never cross-compile.

### Uninstall

To uninstall an installed Windows build, use **Settings > Apps > Installed apps > Epikrise > Uninstall**. The NSIS setup executable's same-version maintenance page runs the uninstaller and then continues into setup when its Uninstall option is chosen, so that option does not complete an uninstall.
