# Examples

The addresses in these examples are from the ranges reserved for documentation. They show the shape of a pin. In the app you type the server address you were given. See [How to use](How-to-use).

## A new server, before public DNS moves

`carbg.com` is a site about cars. The new server is ready, and the public DNS record still points at the old one. Under the name alone, this computer opens the old site.

Pin `carbg.com` to the new server's address, open it in the browser under its real name, and turn the pin off after the public record is moved. Everyone else keeps following the public record the whole time.

```text
# >>> namevane >>>
203.0.113.10 carbg.com
# <<< namevane <<<
```

The browser requests `https://carbg.com`. The certificate check is still for `carbg.com`. The new server has to present a valid certificate for that name.

## Review the other version of a site

`Wakanda.NET` runs two versions, on two servers, for an A/B test. The public record sends visitors to one version. Pin the name to the other server and review that version under the real name.

The app stores the name in lowercase, so the pin is `wakanda.net`.

```text
# >>> namevane >>>
203.0.113.10 carbg.com
198.51.100.20 wakanda.net
# <<< namevane <<<
```

## IPv4 and IPv6 for one name

A name may have both. Both lines use the same name. Both are inside the one marked block.

```text
# >>> namevane >>>
203.0.113.10 app.example.com
2001:db8::10 app.example.com
# <<< namevane <<<
```

## After you are done

Turn all off. The marker lines and the pins between them leave the hosts file. A lookup for the name follows the public record again. The list in the app remains, so you can apply the same pins later.

Reload the browser after Apply and after Turn all off. If it still shows the previous address, restart that browser.

## Names the app refuses

`localhost` and `*.example.com` are refused. An empty field is refused. A malformed address is refused. An international name is stored as punycode and shown in Unicode. `bücher.example` is stored as `xn--bcher-kva.example`.
