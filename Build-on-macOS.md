# Build on macOS

This is how you run Namevane from source on a Mac, try it, change it, and send the change back. You need the source, Node.js, and Rust. A person who only installs a finished release does not need those tools. That install path is [Install on macOS](Install-on-macOS), and there is no release yet.

The window you build here shows **Custom addresses**. **Apply** writes the saved addresses into `/etc/hosts` and asks for an administrator password. **Turn all off** removes that block.

## Install the tools

Install the Xcode Command Line Tools, then Rust, then Node.js LTS:

```bash
xcode-select --install
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Install Node.js LTS from [nodejs.org](https://nodejs.org/), or with Homebrew if you already use it:

```bash
brew install node
```

Open a new terminal so `cargo` is on your `PATH`. Check the tools:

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

If the project folder is already on this Mac, use that folder and stay on `master`.

## Run

```bash
npm install
npm run tauri dev
```

A window titled **Namevane by RumenX** opens. The screen says **Custom addresses**. The window loads a Vite dev server on port 1420. With **Keep running in the background** on, closing the window leaves Namevane in the menu bar. Quit from that icon. If port 1420 is already in use, quit the other Namevane window first.

## Install the app

This produces an application you open like any other Mac app. It does not need Node or Rust.

```bash
script/install-macos.sh
```

The script builds Namevane and copies it to `/Applications/Namevane.app`. The same app is at `src-tauri/target/release/bundle/macos/Namevane.app`. It is ad-hoc signed, so the first open is Control-click, then Open.

Turn on **Open at login** from the installed app.

## Test

```bash
npm run build
npm test
```

`npm run build` typechecks the window and builds the frontend. `npm test` runs the Rust tests. Those tests must not write `/etc/hosts`. After a change to the window, run `npm run tauri dev` again and confirm the window still opens and closes.

What you can confirm today:

- The window title is Namevane by RumenX.
- The screen says Custom addresses.
- Add, edit, and remove a name. Turn it on or off.
- Apply, approve the password, and confirm `/etc/hosts` has one Namevane block. Turn all off and confirm that block is gone.
- Quit and open the app again. The list is still there.
- `npm run build` and `npm test` succeed. The tests do not write `/etc/hosts`.

## Change and contribute

Create a branch from `master`, make the change, and run the checks above. Sending it back is described in [Contribute](Contribute).

```bash
git checkout master
git pull
git checkout -b my-change
```

Do not commit `wiki/`, `.ai/`, `.cursor/`, or `.vscode/`. Those stay on your machine.
