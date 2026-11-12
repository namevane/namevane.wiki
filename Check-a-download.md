# Check a download

There is no stable release yet. A pre-release tag may be published before `v0.1.0`. Each GitHub release contains the installers, a file named `SHA256SUMS`, and a file named `SHA256SUMS.bundle`. A pre-release has a `.deb` and an AppImage on Linux, and an NSIS installer on Windows. A stable tag also has an RPM and an MSI.

`SHA256SUMS` lists the SHA-256 digest of each installer. `SHA256SUMS.bundle` is a keyless cosign signature made by the release workflow. Check the signature first, then check the installer against the list.

Put the installer, `SHA256SUMS`, and `SHA256SUMS.bundle` in one directory. Replace `vX.Y.Z` with the tag you downloaded. The repository is `namevane/namevane`.

## Check the signature

Install [cosign](https://docs.sigstore.dev/cosign/signing/overview/), then run:

```bash
cosign verify-blob \
  --bundle SHA256SUMS.bundle \
  --certificate-identity "https://github.com/namevane/namevane/.github/workflows/release.yml@refs/tags/vX.Y.Z" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  SHA256SUMS
```

A successful check reports that the signature is verified. If it fails, delete the download and do not install it.

## Check the installer

The names in `SHA256SUMS` are the names to download. On macOS:

```bash
shasum -a 256 -c SHA256SUMS
```

On Linux, and in Git Bash on Windows:

```bash
sha256sum -c SHA256SUMS
```

On Windows PowerShell, the digest of one file is:

```powershell
Get-FileHash .\Namevane_setup.exe -Algorithm SHA256
```

Compare that value with the matching line in `SHA256SUMS`. They must be the same.

## What the bundles are

The macOS app is ad-hoc signed. It is not signed with an Apple Developer ID and it is not notarized. Gatekeeper will warn. The Windows installer is not Authenticode-signed. SmartScreen will warn. Those warnings are expected until a later signing release. The steps for each system are on the install page:

- [macOS](Install-on-macOS)
- [Windows](Install-on-Windows)
- [Linux](Install-on-Linux)
