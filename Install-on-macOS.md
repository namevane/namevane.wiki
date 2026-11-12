# Install on macOS

There is no public macOS download yet. Until `v0.1.0` is tagged, install a local build with `script/install-macos.sh`, as described in [Build on macOS](Build-on-macOS). **Apply** in that app writes `/etc/hosts`. The steps below are for a future GitHub release.

## Download

Open the GitHub release for the version you want. The release has two disk images:

| Mac | File |
| --- | --- |
| Apple silicon | `Namevane_<version>_aarch64.dmg` |
| Intel | `Namevane_<version>_x64.dmg` |

Find your Mac with:

```bash
uname -m
```

`arm64` uses the `aarch64` image. `x86_64` uses the `x64` image. The file names inside `SHA256SUMS` are the ones to download if a name on this page and the release ever differ.

Also download `SHA256SUMS` and `SHA256SUMS.bundle`. Check them with [Check a download](Check-a-download) before you open the disk image.

## Install

1. Open the disk image.
2. Drag Namevane to the Applications folder.
3. Eject the disk image.
4. Control-click Namevane in Applications and choose Open, then Open again.

Gatekeeper warns because the app is not notarized. The first Open is the approval. Later launches can be a normal double-click.

If macOS still refuses, open System Settings, go to Privacy & Security, and allow Namevane there. Then open the app again.

## Run and configure

Open Namevane from Applications. The window title is **Namevane by RumenX**.

Add a name and an address, then press **Apply**. macOS shows its authorization dialog once. Namevane writes the marked block in `/etc/hosts` and flushes the DNS cache. Press **Turn all off** when you want the public record again.

The list and the hosts backups live in:

```text
~/Library/Application Support/com.namevane.app/
```

The settings themselves are described in [Configure](Configure). Worked pins are in [Examples](Examples).

## Remove the app

Press **Turn all off** before you drag Namevane out of Applications. That removes the marked block from `/etc/hosts` and leaves the backups in the Application Support folder.
