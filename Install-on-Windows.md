# Install on Windows

There is no public Windows download yet. This page is the install guide for a release. Until `v0.1.0` is tagged, follow [Build on Windows](Build-on-Windows). Writing the hosts file is available on macOS, so that build does not change the Windows hosts file.

The published Windows build is 64-bit.

## Download

Open the GitHub release for the version you want. A pre-release has the NSIS installer, `Namevane_<version>_x64-setup.exe`. A stable tag also has an `.msi`.

Also download `SHA256SUMS` and `SHA256SUMS.bundle`. Check them with [Check a download](Check-a-download) before you run the installer. The file names inside `SHA256SUMS` are the ones to download if a name on this page and the release ever differ.

## Install

1. Run the installer.
2. If SmartScreen says the publisher is unknown, choose More info, then Run anyway.

That warning is expected. The installer is not Authenticode-signed. Finish the installer and leave the destination on the default folder unless you have a reason to change it.

## Run and configure

Open Namevane from the Start menu. The window title is **Namevane by RumenX**.

Add a name and an address. The list is saved on this computer. Writing the Windows hosts file is not available yet.

The list and the hosts backups live in:

```text
%APPDATA%\com.namevane.app\
```

The settings themselves are described in [Configure](Configure). Worked pins are in [Examples](Examples).

## Remove the app

This build does not write a hosts block. Uninstall Namevane from Settings, Apps. The list and any backups stay in the app data folder.
