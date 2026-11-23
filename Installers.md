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

Build on a matching native Windows host from PowerShell at the repository root. Prerequisites, the Node, pnpm, and Rust setup, Tesseract language data, and troubleshooting are in [Windows native build](Windows-Native-Build).

Run one command matching the host architecture:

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

Build diagnostic Windows NSIS installers from the native Linux ARM64 Dev Container. CPU emulation and Linux x64 hosts are not supported. The build needs LLVM, CMake, Ninja, NSIS, `cargo-xwin`, and Tauri's NSIS Restart Manager include.

Run setup in an interactive terminal. It installs `cargo-xwin` if needed, then shows the Microsoft SDK/CRT license link. Review the license and type `ACCEPT` to allow downloading the pinned Windows SDK package `10.0.26100` and Visual C++ toolset component `14.44.17.14`. This acceptance gates only that download, not the `cargo-xwin` installation. The interactive path is for local setup; GitHub Actions uses the separate `--ci` path only when `EPIKRISE_WINDOWS_SDK_LICENSE_APPROVED=true`, and the manual setup path is not used in CI.

```sh
pnpm windows:setup
```

Then explicitly opt in for the current shell and build one architecture or both:

```sh
export EPIKRISE_ALLOW_LINUX_WINDOWS_CROSS_BUILD=true
pnpm windows:build:x64
pnpm windows:build:arm64
pnpm windows:build
```

This path is limited to unsigned diagnostic NSIS builds. The scripts reject CI, unsupported hosts, release mode, MSI/MSIX, and other non-NSIS package selections before downloading assets or compiling. Release builds, generic `pnpm tauri build`, and GitHub Actions never cross-compile; they remain native. See [Cross-platform Actions builds](Cross-Platform-Builds) for the Actions path.

The installers are written under `src-tauri/target/host-<host-triple>/<target>/release/bundle/nsis/`. Each includes the offline WebView2 installer, adding about 127 MB. The first build downloads and verifies the host-matched LLVM-MinGW archive, Tesseract and its dependencies, and PDFium after the setup license gate; later builds reuse isolated host/target caches. Tesseract's CMake TIFF capability probe gets an explicit cross-build result, so no Windows executable runs on Linux. The app's OCR path passes PNG images, so TIFF input is not needed.

A successful cross-build does not verify installation or runtime behavior. For runtime validation, use a native host for each target you intend to support: install and launch the package, verify PDFium loading, run synthetic German and English OCR, check credentials and clipboard, then uninstall. The NSIS installer is configured for offline WebView2 installation in `src-tauri/tauri.windows.conf.json`, so a separate install test without WebView2 is not required. macOS Intel runtime support remains explicitly unverified and deferred.

### Uninstall

To uninstall an installed Windows build, use **Settings > Apps > Installed apps > Epikrise > Uninstall**. The NSIS setup executable's same-version maintenance page runs the uninstaller and then continues into setup when its Uninstall option is chosen, so that option does not complete an uninstall.
