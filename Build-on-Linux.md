# Build on Linux

This is how you run Namevane from source on Linux, try it, change it, and send the change back. You need the source, Node.js, Rust, and the WebKit and GTK libraries Tauri links against. A person who only installs a finished release does not need the compilers. That install path is [Install on Linux](Install-on-Linux), and there is no release yet.

The window you build here shows **Custom addresses**. **Apply** is in the window. Writing the hosts file is available on macOS, so this build does not change `/etc/hosts`.

## Install the libraries

Debian and Ubuntu. This is the same set the project's CI installs on Ubuntu 22.04:

```bash
sudo apt-get update
sudo apt-get install -y \
  libwebkit2gtk-4.1-dev \
  build-essential \
  curl \
  wget \
  file \
  libxdo-dev \
  libssl-dev \
  libayatana-appindicator3-dev \
  librsvg2-dev \
  patchelf
```

Fedora:

```bash
sudo dnf install webkit2gtk4.1-devel \
  openssl-devel \
  curl \
  wget \
  file \
  libappindicator-gtk3-devel \
  librsvg2-devel \
  patchelf
```

Arch Linux:

```bash
sudo pacman -S --needed webkit2gtk-4.1 base-devel curl wget file openssl \
  appmenu-gtk-module libappindicator-gtk3 librsvg xdotool
```

Then install Rust and Node.js LTS:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Install Node.js LTS from [nodejs.org](https://nodejs.org/) or from your distribution. Open a new terminal so `cargo` is on your `PATH`.

```bash
node -v
cargo --version
```

Tauri's own list is at [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/). Follow that page if a package name here has changed.

## Get the source

The default branch is `master`.

```bash
git clone git@github.com:namevane/namevane.git
cd namevane
```

If the project folder is already on this machine, use that folder and stay on `master`.

## Run

```bash
npm install
npm run tauri dev
```

A window titled **Namevane by RumenX** opens. The screen says **Custom addresses**. The window loads a Vite dev server on port 1420. Close the window to stop it. If port 1420 is already in use, close the other Namevane dev window first.

If the window fails because a library is missing, install WebKitGTK 4.1 and GTK 3 from the packages above and run `npm run tauri dev` again.

## Test

```bash
npm run build
npm test
```

`npm run build` typechecks the window and builds the frontend. `npm test` runs the Rust tests. Those tests must not write `/etc/hosts`. After a change to the window, run `npm run tauri dev` again and confirm the window still opens and closes.

## Install the app

```bash
npm run tauri build
```

Packages are under `src-tauri/target/release/bundle/`: a `.deb`, a `.rpm`, and an `.AppImage`. The installed app does not need Node or Rust. **Keep running in the background** and **Open at login** are in the window. Turn on open-at-login from the installed app.

What you can confirm today:

- The window title is Namevane by RumenX.
- The screen says Custom addresses.
- Add, edit, and remove a name. Turn it on or off.
- Quit and open the app again. The list is still there.
- `npm run build` and `npm test` succeed.
- `/etc/hosts` is unchanged.

## Change and contribute

Create a branch from `master`, make the change, and run the checks above. Sending it back is described in [Contribute](Contribute).

```bash
git checkout master
git pull
git checkout -b my-change
```

Do not commit `wiki/`, `.ai/`, `.cursor/`, or `.vscode/`. Those stay on your machine.
