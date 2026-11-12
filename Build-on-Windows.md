# Build on Windows

This is how you run Namevane from source on Windows, try it, change it, and send the change back. You need the source, Node.js, Rust, and the Microsoft C++ build tools. A person who only installs a finished release does not need those tools. That install path is [Install on Windows](Install-on-Windows), and there is no release yet.

The window you build here shows **Custom addresses**. It saves the list of names and does not write the Windows hosts file.

## Install the tools

1. Install [Node.js LTS](https://nodejs.org/).
2. Install Rust from [rustup](https://rustup.rs/). When rustup asks for a host toolchain, accept the default.
3. Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with the "Desktop development with C++" workload.
4. Windows 11 already includes the WebView2 runtime. On Windows 10, install the Evergreen WebView2 runtime if Tauri says it is missing.

Open a new terminal and check the tools:

```powershell
node -v
cargo --version
```

Tauri's own list is at [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/). Follow that page if a step here has changed.

## Get the source

The default branch is `master`.

```powershell
git clone git@github.com:namevane/namevane.git
cd namevane
```

If the project folder is already on this PC, use that folder and stay on `master`.

## Run

```powershell
npm install
npm run tauri dev
```

A window titled **Namevane by RumenX** opens. The screen says **Custom addresses**. The window loads a Vite dev server on port 1420. Close the window to stop it. If port 1420 is already in use, close the other Namevane dev window first.

## Test

```powershell
npm run build
npm test
```

`npm run build` typechecks the window and builds the frontend. `npm test` runs the Rust tests. Those tests must not write `C:\Windows\System32\drivers\etc\hosts`. After a change to the window, run `npm run tauri dev` again and confirm the window still opens and closes.

## Install the app

```powershell
npm run tauri build
```

The installer is under `src-tauri\target\release\bundle\nsis\`. Run that program. The installed app does not need Node or Rust. **Keep running in the background** and **Open at login** are in the window. Turn on open-at-login from the installed app.

What you can confirm today:

- The window title is Namevane by RumenX.
- The screen says Custom addresses.
- Add, edit, and remove a name. Turn it on or off.
- Quit and open the app again. The list is still there.
- `npm run build` and `npm test` succeed.
- The hosts file is unchanged.

## Change and contribute

Create a branch from `master`, make the change, and run the checks above. Sending it back is described in [Contribute](Contribute).

```powershell
git checkout master
git pull
git checkout -b my-change
```

Do not commit `wiki/`, `.ai/`, `.cursor/`, or `.vscode/`. Those stay on your machine.
