## macOS Gatekeeper note

On macOS, copy `Epikrise.app` from the mounted image to `/Applications` first. If Gatekeeper then reports that the app is damaged and refuses to open, and you trust the artifact's source (verify its published SHA-256 checksum when available), remove the quarantine attribute from this app bundle:

```sh
xattr -dr com.apple.quarantine /Applications/Epikrise.app
```

This removes download quarantine only from Epikrise; it does not disable Gatekeeper globally. Only use this workaround for an artifact you trust.

## GitHub CLI and Git credentials

`gh auth login` signs the GitHub CLI in to GitHub. If you accept its prompt to authenticate Git over HTTPS, it configures Git too. If you skipped that prompt, or Git's credential helper configuration was lost, a `git fetch` or `git push` over HTTPS can fail with `unable to get password from user` even when `gh auth status` reports a valid login.

To set up or repair Git's credential helper, run this in the dev container:

```bash
gh auth setup-git
```

The command registers GitHub CLI as Git's credential helper for each authenticated host. Run it again after logging in to a new host, or if the container's Git configuration has been reset.

To check the setup without printing tokens:

```bash
gh auth status
git config --get-all credential.https://github.com.helper
git ls-remote origin HEAD
```

`gh auth status` masks the token by default; do not add `--show-token`. The `git config` command should print the GitHub CLI helper. `git ls-remote` reads the remote without changing it, but this repository is public, so it succeeds without credentials and only shows that the remote is reachable. To confirm that Git can authenticate, run `git push --dry-run` on a branch you can push to, or run `git ls-remote` against a private repository you can access.

## Linux credential storage

Epikrise stores provider credentials in the desktop's Secret Service keyring. Some lightweight desktop installations, including Lubuntu, may not include a keyring service by default. On Debian or Ubuntu, install GNOME Keyring and Seahorse if needed:

```sh
sudo apt install gnome-keyring seahorse
```

GNOME Keyring provides the Secret Service backend; Seahorse is the graphical tool for managing its stored passwords. Make sure the keyring service starts with your desktop session before using credential storage in Epikrise.
