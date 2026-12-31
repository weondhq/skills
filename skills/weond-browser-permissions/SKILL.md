---
name: weond-browser-permissions
description: Fix a browser feature that works on localhost but not on the live Weond site. Use it when camera, microphone, location, screen sharing, payment, USB, Bluetooth or serial access is refused without a prompt, on NotAllowedError or "Permissions policy violation", and when a Weond site stays empty inside an iframe.
---

# Browser features that are refused on the live site

Weond sends a `Permissions-Policy` header with every site. It switches off features that most sites never use, so that a script that got into a page cannot ask visitors for them. `localhost` has no such header, so the code works there and fails after the deployment. This is the first thing to check on Weond, before HTTPS or the code: every Weond address already has HTTPS.

## Confirm it

- The browser refuses without asking. The code gets `NotAllowedError` or `SecurityError`, and the console says `Permissions policy violation`.
- `curl -sI https://example.com | grep -i permissions-policy` shows the feature as `camera=()`.

If the browser does ask and the visitor said no, the header is not the cause.

## Allow what the site needs

Add this to `weond.json` in the root of the project and deploy again:

```json
{
  "headers": [
    {
      "source": "/:path*",
      "headers": [{ "key": "Permissions-Policy", "value": "camera=(self), microphone=(self)" }]
    }
  ]
}
```

| Name | A site needs it for |
| --- | --- |
| `camera`, `microphone` | Calls, scanning codes, recording |
| `geolocation` | Maps, delivery, store finders |
| `display-capture` | Sharing the screen |
| `payment` | The payment window of the browser, such as Google Pay |
| `usb`, `serial`, `hid`, `bluetooth` | Devices, boards, printers, controllers |
| `loopback-network`, `local-network`, `local-network-access` | Programs on this computer or devices in the network of the visitor |

- The value replaces the whole line. Everything you leave out is no longer switched off on the site's own pages, so add the others as `usb=()` if they should stay off.
- `camera=(self "https://meet.example.com")` also allows it for a page of that site in an iframe, which needs `allow="camera"` too.
- A backend can send the header itself. Weond then leaves it as it is, unless `weond.json` sets it.
- Addresses of `wec gate` always send the complete line.

## The site stays empty in an iframe

Sites are also sent with `X-Frame-Options: DENY`. Set one of these for the paths that are embedded, in the same way as above:

| Where it is shown | Header | Value |
| --- | --- | --- |
| Pages of the same address | `X-Frame-Options` | `SAMEORIGIN` |
| Certain other sites | `Content-Security-Policy` | `frame-ancestors 'self' https://partner.example` |

Allow only the sites that need it.

Details: https://docs.weond.com/routing-config.md
