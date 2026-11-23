# Troubleshooting

## macOS Gatekeeper note

On macOS, copy `Epikrise.app` from the mounted image to `/Applications` first. If Gatekeeper then reports that the app is damaged and refuses to open, and you trust the artifact's source (verify its published SHA-256 checksum when available), remove the quarantine attribute from this app bundle:

```sh
xattr -dr com.apple.quarantine /Applications/Epikrise.app
```

This removes download quarantine only from Epikrise; it does not disable Gatekeeper globally. Only use this workaround for an artifact you trust.

## Linux credential storage

Epikrise stores provider credentials in the desktop's Secret Service keyring. Some lightweight desktop installations, including Lubuntu, may not include a keyring service by default. On Debian or Ubuntu, install GNOME Keyring and Seahorse if needed:

```sh
sudo apt install gnome-keyring seahorse
```

GNOME Keyring provides the Secret Service backend; Seahorse is the graphical tool for managing its stored passwords. Make sure the keyring service starts with your desktop session before using credential storage in Epikrise.
