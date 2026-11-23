This page covers the manual **Desktop builds** GitHub Actions workflow, which produces installers for all six desktop targets, and the Microsoft Store `.msixbundle`.

## Actions builds

`pnpm build:all` dispatches the manual **Desktop builds** GitHub Actions workflow for the current pushed commit from either an ARM64 or x64 dev container. It builds Linux ARM64/x64 (`.deb`, `.rpm`, AppImage), macOS ARM64/x64 (`.dmg`), and Windows ARM64/x64 (NSIS `.exe` with offline WebView2) in six isolated jobs on matching native runners. Each Windows job also uploads a separate unsigned, architecture-specific MSIX artifact for manual Partner Center submission. The workflow must be enabled on GitHub, and the commit must contain the workflow. It never commits or pushes changes.

The command requires a clean worktree, the current branch or tag pushed to `origin` at exactly `HEAD`, the GitHub CLI authenticated with Actions dispatch and artifact-read permissions, and network access to GitHub Actions. It waits for all six jobs, then verifies the request ID, commit, version, target, package completeness and SHA-256 values. Windows NSIS and Store MSIX artifacts are downloaded and verified as separate package families, with manifests binding each package to its runner architecture and Rust target. Verified manifests and packages are written to `.artifacts/desktop-builds/<request-id>/` (Git-ignored); partial, stale, wrong-target or modified artifacts are rejected. Each artifact expires after 14 days.

Windows jobs use native Windows runners and the [native Windows build wrapper](Installers#windows-installers), not the Dev Container or `cargo-xwin`. The human-only Linux cross-build setup is rejected in CI and never accepts the SDK/CRT license on a user's behalf. OCR sidecars are built from pinned, checksum-verified sources; native Linux OCR is statically linked, and macOS OCR links its third-party dependencies statically. The CI builds are unsigned and unnotarized: Windows SmartScreen and macOS Gatekeeper may warn or block installation (see [Troubleshooting](Troubleshooting#macos-gatekeeper-note)); do not distribute them into a clinical environment as trusted installers. The workflow does not publish releases or use the direct-release updater configuration.

The MSIX artifact uses the reserved `JerneyNexus.Epikrise` identity and the `year.month.patch.0` Store package version. It is unsigned and intended for Partner Center submission, not local installation or direct sideloading; the Store package does not bundle the WebView2 Evergreen Runtime. Use the NSIS `.exe` for local installation, since it includes the offline WebView2 installer. For the Store submission process, see [Releasing](Releasing#microsoft-store-submission).

The reusable `store-msix` job (called by both Desktop builds and the signed release) builds these same MSIX packages, and the upload, listing sync, and certification steps are in [Releasing](Releasing#microsoft-store-submission). The Store upload does not depend on the six-target NSIS build matrix. When dispatching Desktop builds directly, provide `previous_store_version` if a prior Store submission exists so the build rejects a non-advancing version. To package the x64 and ARM64 MSIX files for Partner Center, see [Manually building the Store `.msixbundle`](#manually-building-the-store-msixbundle).

### Manually building the Store `.msixbundle`

Partner Center accepts one `.msixbundle` that contains the x64 and ARM64 Store packages. The Store packages are built by the shared `store-msix.yml` workflow, which the signed release and manual Desktop builds call. It builds the bundle automatically with `scripts/package-store-msixbundle.ps1` on a Windows runner. The manual steps below are for reproducing or repairing a bundle on Windows after both architecture-specific MSIX packages for the same release are downloaded and verified. Use a Windows 10/11 machine with the Windows SDK installed, and run the commands in a Developer PowerShell (or call `makeappx.exe` by its full path).

1. Download the `Epikrise_<version>_x64.msix` and `Epikrise_<version>_arm64.msix` files, with their `.msix.manifest.json` files, from the GitHub Release for the tagged version. The Store submission workflow attaches them after a successful tagged signed release. Check each package against its manifest. If the release is not yet published, use the `epikrise-store-msix-x64` and `epikrise-store-msix-arm64` artifacts from the same Desktop builds run instead. Each contains the package under `files/` and a single root `manifest.json` with its SHA-256; there are no per-package `.msix.manifest.json` files in the artifacts.
2. Create an empty folder, for example `C:\StoreBundle`, and copy only the two `Epikrise_<version>_<arch>.msix` files into it. `makeappx` bundles only packages that share the same identity and version, so the folder must not contain anything else.
3. Run `makeappx` from the SDK, replacing the folder and output paths. `<version>` is the four-part version shared by both packages (`year.month.patch.0`). Pass it with `/bv`; without it, MakeAppx stamps the bundle with the current date-time instead.

   ```powershell
   makeappx.exe bundle /d C:\StoreBundle /p C:\StoreBundle\Epikrise_<version>.msixbundle /bv <version>
   ```

   If `makeappx.exe` is not on `PATH`, call it by its full SDK path with PowerShell's call operator:

   ```powershell
   & "C:\Program Files (x86)\Windows Kits\10\bin\<sdk-version>\x64\makeappx.exe" bundle /d C:\StoreBundle /p C:\StoreBundle\Epikrise_<version>.msixbundle /bv <version>
   ```

   The script `scripts/package-store-msixbundle.ps1` searches the same SDK location and prefers the newest version.

4. Confirm the output file exists. The bundle is unsigned. Microsoft signs submitted Store packages, as described above.

The `store-msix.yml` bundle job attaches a GitHub build provenance attestation to the `.msixbundle`. The release's Store publish job verifies it with `gh attestation verify` before attaching the bundle. To verify a downloaded copy, run `gh attestation verify Epikrise_<version>_bundle.msixbundle --repo jerney-nexus/epikrise`.

Keep the bundle and its inputs out of the repository and out of any clinical environment. Upload the bundle to Partner Center manually.
