# Configure Namevane

You configure Namevane in its window. You do not edit a settings file, and you do not edit the hosts file to add a pin.

You can add, edit, and remove a name, and turn it on or off. A name points to an IPv4 address, an IPv6 address, or both. One address is enough. On macOS, **Apply** writes the enabled addresses into `/etc/hosts`. On Windows and Linux the list is saved and the hosts file is left unchanged.

## Settings

Open **Settings** in the window. **Language** is English or Bulgarian. The choice is saved on this computer.

**Running**

- **Keep running in the background** leaves Namevane available from its icon after you close the window. Quit from that icon.
- **Open at login** starts the installed app when you log in. Turn this on from the installed copy.

**Records**

- **Export** saves the list as a JSON file.
- **Import** adds names from a file you exported. Names already on the list are left as they are.

**Updates**

The page shows this version and whether GitHub has a newer release. **Install update** on macOS downloads that release, checks the SHA-256 sum, and replaces the installed app. On Windows and Linux, download the release and install it yourself.

The window title is **Namevane by RumenX**. Short messages appear only after an action, such as adding or removing a name, or saving the list.

## Lists

**Lists** is a separate page. You add the address of a shared text file, turn each list on or off, and check for a new version. The check can also run while Namevane is running. A download is saved in the app. **Apply** on Addresses writes it into the hosts file on macOS. The warning on that page is part of using a list. See [Lists](Lists).

## Add a pin

Type the website name and the address you were given.

The app stores the name in lowercase and shows international names in Unicode. `Wakanda.NET` is stored as `wakanda.net`.

These are refused, with a plain sentence:

- an empty name or an empty address
- a malformed address
- `localhost`
- a wildcard such as `*.example.com` (the hosts file does not support that on every system)

One name may have an IPv4 address, an IPv6 address, or both. A disabled pin stays on the list and is left out of the hosts file.

## Apply

Apply writes every enabled pin between these two marker lines:

```text
# >>> namevane >>>
203.0.113.10 app.example.com
2001:db8::10 app.example.com
# <<< namevane <<<
```

The addresses above are documentation addresses. Yours are the server addresses you were given.

On macOS the hosts file is `/etc/hosts`, and the password prompt is the system authorization dialog. Windows and Linux do not write their hosts files yet.

If the block is missing, Apply adds it. If it is already there, Apply replaces only the lines between the markers. A second Apply does not create a second block. Lines outside the block, including comments and entries from other tools, stay as they are.

Before the password prompt, Namevane copies the current hosts file to a timestamped backup in the app data folder. If the hosts file is unreadable, looks binary, or is unexpectedly large, Namevane stops. It does not offer to overwrite the file.

After a successful Apply, Namevane flushes the system DNS cache as part of the same privileged step. You do not run that command yourself.

## Turn all off

Turn all off removes the marked block and leaves your list in place. Cancelling the password prompt changes nothing: the hosts file and the saved list stay as they were.

## Where the list is kept

The list is `pins.json` in the app data folder. The language and the running choices are `runtime.json` in the same folder. Do not create those files by hand.

| System | Folder |
| --- | --- |
| macOS | `~/Library/Application Support/com.namevane.app/` |
| Linux | `~/.local/share/com.namevane.app/` (`$XDG_DATA_HOME` when that is set) |
| Windows | `%APPDATA%\com.namevane.app\` |

Press **Turn all off** before you remove the app. That removes the marked block and leaves the backups in that folder. There is no separate screen on the first launch.
