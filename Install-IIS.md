# 🌐 IIS in Front of the Server

For a Windows server that already runs IIS: the company's certificate, port 443 shared with other sites, a host name such as `https://cameras.example.com`, or a path under an existing site.

**The server runs as the Windows service, and IIS passes the requests on to it** (a reverse proxy). The server itself is never hosted inside IIS: an application pool stops when idle, recycles, and overlaps two processes during a recycle. Each of those stops the recordings or records everything twice.

```
browser ──https──▶ IIS (certificate, host name, port 443) ──http──▶ the service on localhost:8585
```

> 📝 These steps have not been followed on a Windows Server yet. Tell us in an [issue](https://github.com/atc-net-apps/atc-soft-video-surveillance/issues) if something differs.

## 📋 What You Need

- The server installed as a Windows service with the [server installer](Install-Video-Surveillance#-the-server-on-windows), on the same machine as IIS, answering at `http://localhost:8585`.
- IIS, with two modules from Microsoft: **[URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite)** and **[Application Request Routing (ARR)](https://www.iis.net/downloads/microsoft/application-request-routing)**.
- A certificate for the host name, in the server's certificate store.
- From the [latest release](https://github.com/atc-net-apps/atc-soft-video-surveillance/releases/latest): **`AtcSoft.Video.Surveillance.IIS.web.config`**.

## 🚀 Set It Up

**1. Install IIS.** On Windows Server: *Server Manager* → *Add Roles and Features* → **Web Server (IIS)**. On Windows 11: *Turn Windows features on or off* → **Internet Information Services**.

**2. Install URL Rewrite and ARR** from the links above.

**3. Turn on ARR's proxy.** In *IIS Manager*, select the server (the top node) → **Application Request Routing Cache** → **Server Proxy Settings** (on the right):
- tick **Enable proxy**;
- set **Response buffer threshold** to **0**, or the live events arrive in bursts instead of as they happen;
- click **Apply**.

**4. Make the site.**
- Make a folder for it, for example `C:\inetpub\surveillance`, and put the release's `AtcSoft.Video.Surveillance.IIS.web.config` in it, renamed to **`web.config`**.
- In *IIS Manager* → *Sites* → **Add Website**: that folder as the physical path, an **https** binding with your host name and certificate.
- Give the site only an https binding: the `web.config` tells the server that every request came over HTTPS.

**5. Allow the forwarded protocol.** Select the site → **URL Rewrite** → **View Server Variables** (on the right) → **Add** → `HTTP_X_FORWARDED_PROTO`. Without it, every request fails with error 500.50.

**6. Try it.** Open `https://cameras.example.com/health`: it answers `"status": "ok"`. Then `https://cameras.example.com` shows the web client. Sign in, open a live view, and check that new events show up as they happen.

**7. The desktop clients** connect to `https://cameras.example.com` too.

**Nothing to set on the server.** ARR passes the browser's address in `X-Forwarded-For`, and the server trusts it from its own machine. So the sign-in limits and the audit log see each person's own address, not IIS's. Windows authentication is not used: the server has its own users.

## 🔒 Only Through IIS

The server installer opens port 8585 in the firewall for private and domain networks, so the server is still reachable at `http://<server>:8585` without HTTPS. To allow only IIS, turn off its two firewall rules: *Windows Defender Firewall with Advanced Security* → *Inbound Rules* → **AtcSoft Video Surveillance Server (private)** and **AtcSoft Video Surveillance Server (domain)** → *Disable Rule*.

An update of the server may turn them on again: check after each update.

## 📂 Under a Path of an Existing Site

To reach the server at `https://intranet.example.com/surveillance/`:

1. Under the existing site, **Add Application** with the alias `surveillance` and the folder with the `web.config`.
2. In its `web.config`, add a line below the `HTTP_X_FORWARDED_PROTO` line:

   ```xml
   <set name="HTTP_X_FORWARDED_PREFIX" value="/surveillance" />
   ```

3. Allow that server variable too, as in step 5.

The server then writes the web client's pages, files, live streams and recordings for that path. The desktop client can't connect under a path: give it a host name of its own, or the server's own address. See [behind a reverse proxy](Server-Reference#-behind-a-reverse-proxy).

## 🩺 Troubleshooting

| What you see | What to do |
|---|---|
| Error 500.50 (URL Rewrite) | Allow `HTTP_X_FORWARDED_PROTO` (and `HTTP_X_FORWARDED_PREFIX` under a path) in the site's server variables, step 5 |
| Error 502.3 (Bad Gateway) | The service isn't running or doesn't answer at `http://localhost:8585`: check *AtcSoft Video Surveillance Server* in *Services*, and `http://localhost:8585/health` on the server |
| Live events arrive in bursts, or late | ARR's response buffer threshold isn't 0: step 3 |
| The desktop client can't connect under a path | It needs a host name of its own, see above |
