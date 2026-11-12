# Contribute

Thank you for helping Namevane. By taking part you agree to the [code of conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct.html) shipped with the repository as `CODE_OF_CONDUCT.md`.

Build the app first, on the system you will test:

- [macOS](Build-on-macOS)
- [Windows](Build-on-Windows)
- [Linux](Build-on-Linux)

Namevane is one desktop app in one repository. The default branch is `master`. Pull requests target `master`.

## Make a change

```bash
git checkout master
git pull
git checkout -b my-change
```

Keep the change focused. A pin affects the whole computer it is applied on, and no other computer. The browser keeps the website name and still checks the certificate. The hosts file is the mechanism.

Do not add a browser extension, a local DNS server, remote rule lists, profiles, telemetry, an account, a silent updater, or a resident administrator service. A newer release is installed only after the person presses the button. Do not add React or a component library. Rust tests that touch a hosts file use a fixture. They do not write the real hosts file.

## Test

```bash
npm run build
npm test
```

Run `npm run tauri dev` when the window changed, and confirm it opens and closes. Say which operating system you ran. If you did not run a check, say so in the pull request.

## Commit

Use a conventional commit subject: `feat`, `fix`, `chore`, `docs`, `refactor`, or `test`.

```bash
git add the-files-you-changed
git commit -m "feat: describe why this change exists"
git push -u origin my-change
```

`package-lock.json` and `src-tauri/Cargo.lock` belong in the commit when they change. Do not commit `wiki/`, `.ai/`, `.cursor/`, `.vscode/`, secrets, `node_modules/`, or `target/`.

Open a pull request into `master`. Include a short summary and a test plan:

- `npm run build`
- `npm test`
- the window opens and closes, and on which system

## Versions

`v0.1.0` waits until the macOS apply and explanation checks pass. A beta tag may be published before that. Do not tag a release from a pull-request branch.

## Reports

Use the issue templates for bugs and feature requests. Security reports stay private. The address is in `SECURITY.md` in the repository. Do not open a public issue for an undisclosed vulnerability.

Remote rule lists, a local DNS server, and hiding certificate warnings are outside the product.
