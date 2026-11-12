# Lists

A list is a text file of names and addresses. You publish it once. Other people add its address in Namevane and stay current when the file changes. This is for a team: one person keeps the file, and everyone else checks it.

Namevane does not come with lists. You type the address yourself.

## Add a list

1. Open **Lists**.
2. Read the warning on that page. A list can point names on this computer at the addresses in the file, including names you did not type.
3. Type the `http` or `https` address of the file. A name for the list is optional. If you leave it empty, Namevane uses the title in the file.
4. Press **Add**. Namevane downloads the file and saves it.
5. Open **Addresses** and press **Apply**. On macOS this asks for an administrator password and writes the names into the hosts file. On Windows and Linux, Apply does not write the hosts file yet.

Turn a list off to stop using it. The saved copy stays. **Remove** deletes that copy. The hosts file changes on the next **Apply**, or when you press **Turn all off**.

A name you added on the Addresses page is used instead of the same name in a list. If two lists contain the same name, the one higher on the Lists page is used.

## Check for a new version

**Check for updates** downloads every list again. **Check** on one row downloads that list. If nothing changed, Namevane says the lists are already current.

**Check for a new version** can also run while Namevane is running: every 15 minutes, every hour, every 6 hours, or once a day. The choice **Only when I press the button** is the start. A newer file is saved in the app. Press **Apply** to use it on this computer. Closing Namevane stops the checks. There is no separate service.

A failed check keeps the last saved copy.

## The file

```text
# namevane-list: 3
# title: Staging
198.51.100.20 shop.example.com
2001:db8::10 shop.example.com
203.0.113.10 api.example.com
```

`# namevane-list:` is the version. Use one word, such as `3` or `2026-11-12`. Change it when the names change. `# title:` is the name shown in the window when the person leaves the name field empty. Other `#` lines are comments.

Each other line is one address and one name. A name may have one IPv4 line and one IPv6 line. `localhost`, a wildcard, a malformed address, and a line that is not one address plus one name are refused, and that file is not saved. A list can hold up to 2000 names.

Put the file where your team can open it over `http` or `https`. A private server is a normal place. The address cannot include a username or a password.

## Who you trust

Sharing a list inside your team is what this is for. A list from someone you do not know can send your bank, your mail, or any other site to an address they control, because the hosts file is used by the whole computer.

Namevane does not review lists. The people who make Namevane are not responsible for the addresses in a list you add. Getting around blocking in a country is not what Namevane is for.

See [How to use](How-to-use) for Apply, and [Examples](Examples) for what a pin does on one computer.
