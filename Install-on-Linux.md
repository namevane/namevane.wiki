# Install on Linux

There is no public Linux download yet. This page is the install guide for a release. Until `v0.1.0` is tagged, follow [Build on Linux](Build-on-Linux). Writing the hosts file is available on macOS, so that build does not change `/etc/hosts`.

The published Linux build is 64-bit. A finished package is meant to install the WebKit library the window needs, so you do not have to find that library yourself.

## Download

Open the GitHub release for the version you want. A pre-release contains a `.deb` and an `.AppImage`. A stable tag also contains an `.rpm`.

Also download `SHA256SUMS` and `SHA256SUMS.bundle`. Check them with [Check a download](Check-a-download) before you install. The file names inside `SHA256SUMS` are the ones to download if a name on this page and the release ever differ.

## Install a Debian package

```bash
sudo apt install ./namevane_*_amd64.deb
```

Use the file name from `SHA256SUMS`. Apt installs the WebKit package the window needs when that dependency is declared.

## Install an RPM

```bash
sudo dnf install ./namevane-*.rpm
```

## Run an AppImage

```bash
chmod +x Namevane_*.AppImage
./Namevane_*.AppImage
```

If the AppImage reports that it needs FUSE, install `libfuse2` from your distribution and start it again. If the window does not open because WebKit is missing, install WebKitGTK 4.1. On Debian and Ubuntu that package is `libwebkit2gtk-4.1-0`.

## Run and configure

Open Namevane from the application menu, or start the AppImage as above. The window title is **Namevane by RumenX**.

Add a name and an address. The list is saved on this computer. Writing `/etc/hosts` is not available yet.

The list and the hosts backups live in:

```text
~/.local/share/com.namevane.app/
```

If `XDG_DATA_HOME` is set, the folder is `$XDG_DATA_HOME/com.namevane.app/` instead.

The settings themselves are described in [Configure](Configure). Worked pins are in [Examples](Examples).

## Remove the app

This build does not write a hosts block. Uninstalling leaves the list and any backups in the app data folder.

```bash
sudo apt remove namevane
```

```bash
sudo dnf remove namevane
```

For an AppImage, delete the file.
