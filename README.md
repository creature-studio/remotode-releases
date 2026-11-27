# Remotode downloads

Binary distribution repository for Remotode Server and Node. The application source and development history are not hosted here.

- [Stable releases](https://github.com/creature-studio/remotode-releases/releases/latest)
- [Nightly builds](https://github.com/creature-studio/remotode-releases/releases/tag/nightly)

## Quick install (Linux / WSL)

Nightly is currently available. No GitHub login or sudo is required. The installer detects Linux AMD64 / ARM64, downloads the selected binary, and verifies SHA256 before installing to `~/.local/bin`.

### Server

```bash
curl -fsSL https://github.com/creature-studio/remotode-releases/releases/download/nightly/install.sh | REMOTODE_RELEASE_CHANNEL=nightly bash
```

### Node

```bash
curl -fsSL https://github.com/creature-studio/remotode-releases/releases/download/nightly/install.sh | REMOTODE_PACKAGE=remotode-node REMOTODE_RELEASE_CHANNEL=nightly bash
```

After installation, connect the Node to your own trusted Remotode Server:

```bash
remotode-node connect https://remotode.example.com
```

Replace the example URL with your actual Server address. The bootstrap does not enroll or start a Node automatically. If necessary, add `~/.local/bin` to your PATH. Nightly is intended for testing; stable installation instructions will apply once a stable release is published. For additional assurance, download and inspect the installer and verify it against `checksums.txt` before running it.

## Release assets

Assets: Linux AMD64 / ARM64, Server (`remotode`) and Node (`remotode-node`), `release-manifest.json`, `checksums.txt`, and `install.sh`.

Download the appropriate binary and `checksums.txt` from the same release. Verify the checksum before running the binary. Nightly builds are mutable development builds; retry if checksums do not match during an update. Stable versions are not overwritten.

The links become available when the first corresponding release is published. No GitHub login is required for public release assets.
