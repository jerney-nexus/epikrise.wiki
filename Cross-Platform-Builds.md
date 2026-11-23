# Cross-Platform Builds

This page covers the manual **Desktop builds** GitHub Actions workflow, which produces installers for all six desktop targets, and the Microsoft Store `.msixbundle`.

## Actions builds

`pnpm build:all` dispatches the manual **Desktop builds** GitHub Actions workflow for the current pushed commit from either an ARM64 or x64 dev container. It builds Linux ARM64/x64 (`.deb`, `.rpm`, AppImage), macOS ARM64/x64 (`.dmg`), and Windows ARM64/x64 (NSIS `.exe` with offline WebView2) in six isolated jobs on matching native runners. Each Windows job also uploads a separate unsigned, architecture-specific MSIX artifact for manual Partner Center submission. The workflow must be enabled on GitHub, and the commit must contain the workflow. It never commits or pushes changes.

The command requires a clean worktree, the current branch or tag pushed to `origin` at exactly `HEAD`, the GitHub CLI authenticated with Actions dispatch and artifact-read permissions, and network access to GitHub Actions. It waits for all six jobs, then verifies the request ID, commit, version, target, package completeness and SHA-256 values. Windows NSIS and Store MSIX artifacts are downloaded and verified as separate package families, with manifests binding each package to its runner architecture and Rust target. Verified manifests and packages are written to `.artifacts/desktop-builds/<request-id>/`; partial, stale, wrong-target or modified artifacts are rejected. Each artifact expires after 14 days.

Windows jobs use native Windows runners; the human-only Linux cross-build setup is rejected in CI. The CI builds are unsigned and unnotarized: Windows SmartScreen and macOS Gatekeeper may warn or block installation. This workflow does not publish releases or use the separate direct-release updater configuration. The MSIX artifact uses the reserved `JerneyNexus.Epikrise` identity and the `year.month.patch.0` Store package version. It is unsigned and intended for Partner Center submission, not local installation or direct sideloading; the Store package does not bundle the WebView2 Evergreen Runtime. Use the NSIS `.exe` for local installation, since it includes the offline WebView2 installer. For the Store submission process, see [Releasing](Releasing#microsoft-store-submission).

### macOS Gatekeeper note

On macOS, copy `Epikrise.app` from the mounted image to `/Applications` first. If Gatekeeper then reports that the app is damaged and refuses to open, and you trust the artifact's source (verify its published SHA-256 checksum when available), remove the quarantine attribute from this app bundle:

```sh
xattr -dr com.apple.quarantine /Applications/Epikrise.app
```

This removes download quarantine only from Epikrise; it does not disable Gatekeeper globally. Only use this workaround for an artifact you trust.

## Contributor details

The manual **Desktop builds** workflow produces six target-specific packages: Linux x64 and ARM64 (`.deb`, `.rpm`, AppImage), macOS x64 and ARM64 (`.dmg`), and Windows x64 and ARM64 (NSIS `.exe` with offline WebView2). Linux and macOS use native GitHub-hosted runners. Windows jobs run on Windows GitHub-hosted runners and use the native Windows build wrapper described in [Installers](Installers#windows-installers); they do not use the Dev Container or `cargo-xwin`. OCR sidecars are built from pinned source archives, and downloaded source/PDFium files are checksum-verified. Native Linux OCR is statically linked; macOS OCR links its third-party dependencies statically and checks that remaining dynamic libraries are provided by macOS.

Run `pnpm build:all` only after the workflow is present and enabled on GitHub. The worktree must be clean, and `HEAD` must be the exact commit pushed to the current `origin` branch or tag. The command does not commit or push. `gh` authentication must permit workflow dispatch and artifact download; the container and Actions runners need network access. Six isolated jobs can run in parallel. Completed outputs and their manifests are downloaded to `.artifacts/desktop-builds/<request-id>/`, which is Git-ignored; the command rejects missing jobs, wrong SHAs/versions/targets, incomplete packages, and manifest or SHA-256 mismatches. Windows NSIS and Store MSIX packages are downloaded and verified separately; their manifests bind the request, commit, version, runner architecture, and Rust target. GitHub retains the uploaded artifacts for 14 days.

Windows jobs in this workflow use native Windows runners; the manual Linux cross-build setup is not available in Actions and never accepts the SDK/CRT license on a user's behalf.

Separately from the NSIS installers, the reusable `store-msix` job (called by both Desktop builds and the signed release) builds an unsigned, architecture-specific MSIX for each Windows architecture. These MSIX files are for Partner Center submission only, use the reserved Store identity, are versioned as `year.month.patch.0`, and are not the local installation path. The upload, listing sync, and certification steps are in [Releasing](Releasing#microsoft-store-submission). The Store upload does not depend on the six-target NSIS build matrix. When dispatching Desktop builds directly, provide `previous_store_version` if a prior Store submission exists so the build rejects a non-advancing version. To package the x64 and ARM64 MSIX files for Partner Center, see [Building the Store `.msixbundle`](#building-the-store-msixbundle).

Build artifacts are unsigned and macOS packages are not notarized. Expect SmartScreen/Gatekeeper warnings or installation restrictions; do not distribute them into a clinical environment as trusted installers. The workflow creates diagnostic artifacts; it does not publish releases or configure updates.

### Building the Store `.msixbundle`

Partner Center accepts one `.msixbundle` that contains the x64 and ARM64 Store packages. The Store packages are built by the shared `store-msix.yml` workflow, which the signed release and manual Desktop builds call. It builds the bundle automatically with `scripts/package-store-msixbundle.ps1` on a Windows runner. The manual steps below are for reproducing or repairing a bundle on Windows after both architecture-specific MSIX packages for the same release are downloaded and verified. Use a Windows 10/11 machine with the Windows SDK installed, and run the commands in a Developer PowerShell (or call `makeappx.exe` by its full path).

1. Download the `Epikrise_<version>_x64.msix` and `Epikrise_<version>_arm64.msix` files, with their `.msix.manifest.json` files, from the GitHub Release for the tagged version. The Store submission workflow attaches them after a successful tagged signed release. Check each package against its manifest. If the release is not yet published, use the `epikrise-store-msix-x64` and `epikrise-store-msix-arm64` artifacts from the same Desktop builds run instead. Each contains the package under `files/` and a single root `manifest.json` with its SHA-256; there are no per-package `.msix.manifest.json` files in the artifacts.
2. Create an empty folder, for example `C:\StoreBundle`, and copy only the two `Epikrise_<version>_<arch>.msix` files into it. `makeappx` bundles only packages that share the same identity and version, so the folder must not contain anything else.
3. Run `makeappx` from the SDK, replacing the folder and output paths. `<version>` is the four-part version shared by both packages (`year.month.patch.0`). Pass it with `/bv`; without it, MakeAppx stamps the bundle with the current date-time instead.

   ```powershell
   makeappx.exe bundle /d C:\StoreBundle /p C:\StoreBundle\Epikrise_<version>.msixbundle /bv <version>
   ```

   If `makeappx.exe` is not on `PATH`, call it by its full SDK path with PowerShell's call operator, for example `& "C:\Program Files (x86)\Windows Kits\10\bin\<sdk-version>\x64\makeappx.exe" bundle /d C:\StoreBundle /p C:\StoreBundle\Epikrise_<version>.msixbundle /bv <version>`. The script `scripts/package-store-msix.ps1` searches the same SDK location and prefers the newest version.

4. Confirm the output file exists. The bundle is unsigned. Microsoft signs submitted Store packages, as described above.

The `store-msix.yml` bundle job attaches a GitHub build provenance attestation to the `.msixbundle`. The release's Store publish job verifies it with `gh attestation verify` before attaching the bundle. To verify a downloaded copy, run `gh attestation verify Epikrise_<version>_bundle.msixbundle --repo jerney-nexus/epikrise`.

Keep the bundle and its inputs out of the repository and out of any clinical environment. Upload the bundle to Partner Center manually.
