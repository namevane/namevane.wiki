# How to use Namevane

A pin is one website name and one or two addresses. The address is the one you were given for that server. After you apply the pin, this computer treats that name as that address. Mail, browsers, and any other program on this computer follow it. People using other computers still follow the public DNS record.

The browser asks for `https://` plus the name, and the server must present a certificate for that name. Namevane does not install a certificate authority and does not hide a browser warning. If the certificate does not match, the browser shows its own warning. You can still save the pin. An HTTP service is a real case.

## What you do

1. Open Namevane.
2. Add a name and an address. A name may have an IPv4 address, an IPv6 address, or both.
3. On macOS, press **Apply**. macOS asks for an administrator password once. Namevane writes one marked block into `/etc/hosts` and leaves every other line alone. On Windows and Linux, **Apply** does not write the hosts file yet.
4. Reload the site. If the browser still shows the old address, restart that browser.
5. Turn all off when you are finished. The password is asked once. The block leaves the hosts file. The list of pins stays in the app.

The buttons are **Add**, **Edit**, **Remove**, **Apply**, and **Turn all off**.

Edits made after the last Apply stay on the saved list. Until the next Apply, this computer is still using the last applied list.

The menu-bar icon is present while Namevane is running. Its menu can open the window and quit.

## What the current build does

Add, edit, and remove names, and turn each one on or off. A name points to an IPv4 address, an IPv6 address, or both. On macOS, **Apply** writes those addresses into `/etc/hosts` and asks for an administrator password once. **Turn all off** removes that block. On Windows and Linux the list is saved and the hosts file is left unchanged. Use [Examples](Examples) to see the shape of a pin.

## What it will not do

- It will not change anyone else's computer.
- It will not download a list on its own. A list is fetched only from an address you add. See [Lists](Lists).
- It will not install a local DNS server or a browser extension.
- It will not keep an administrator service running after Apply or Turn all off.

Two worked examples are on the [Examples](Examples) page. Day-to-day settings are on the [Configure](Configure) page.
