Each release publishes signed `.deb` and `.rpm` packages to static apt and dnf repositories at `https://packages.jerney.nexus/`. The signing public key is at `https://packages.jerney.nexus/jerney-archive-keyring.asc`.

Packages are published after the release itself is published, so a new version can appear a short time after its GitHub release. The repositories are maintained by the central publisher described in the [linux-repositories](https://github.com/jerney-nexus/linux-repositories#readme) repository.

## Debian and Ubuntu

Download the key to the path named in `Signed-By`, then add the source:

```text
Types: deb
URIs: https://packages.jerney.nexus/apt
Suites: stable
Components: main
Architectures: amd64 arm64
Signed-By: /usr/share/keyrings/jerney-archive-keyring.asc
```

Save it as `/etc/apt/sources.list.d/epikrise.sources`. Download the key to `/usr/share/keyrings/jerney-archive-keyring.asc` before running `apt update`.

## Fedora and RHEL-compatible systems

Save this as `/etc/yum.repos.d/epikrise.repo`:

```ini
[epikrise]
name=Epikrise
baseurl=https://packages.jerney.nexus/rpm/$basearch
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.jerney.nexus/jerney-archive-keyring.asc
```

Download the key to `/etc/pki/rpm-gpg/jerney-archive-keyring.asc` before installing from dnf.
