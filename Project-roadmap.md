Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

This list is for anyone who want to contribute some code or help in debugging. To ask questions about future features, use [Discussions](https://github.com/atauenis/webone/discussions). Talk is open. If you want to help development, it is great. :+1:


## TODO (v0.12.3):
**RELEASED.**
* :heavy_check_mark: Fixed crash with `Unhandled exception. System.ArgumentException` message on some bad formed requests (like when browsing local disks via buggy MSIE 3.0).
* :heavy_check_mark: Fixed displaying of some archived pages, when they're retrieving via automatical redirect to Web Archive.
* :heavy_check_mark: Traffic dumps now can be used to debug edit sets (and they're stable creating when enabled).
* :heavy_check_mark: Added Windows XP, Vista and Windows Media Player 8, 10, 11 internal URLs redirection:
    - "Use the Web service to find the appropriate program" for unknown extensions, "Add network place" cloud service list, Windows Marketplace, Windows Live Essentials (Vista).
    - Windows Media Guide, Radio Tuner, Online Services.

## TODO (v0.13?):
Very long list. May be split between 0.13 & 0.14 if @atauenis will have small amount of time.
* Auto-detection of proxy server IP on Linux at `DefaultHostName=%HostName%`.
  - May be some like `DefaultHostName=%ProxyIP%`.
  - Hint: HTTPServer.cs, `req.LocalEndPoint`. HttpListenerRequest contains correct server's IP.
* Docker package? If I'll be success in testing it on Linux test machine.
* Web-FTP client (to read FTP directories and download files from FTP via browsers without FTP support, like MSIE 1.x and Firefox 88+).
  - Think about support for re-using its backend later for full FTP proxy (PASV->PORT) mode? Always need to write it from scratch (Microsoft FtpWebClient is deprecated).
* Add HTML/CSS cleanup support for simplifying pages for very slow PCs (or with small RAM).
* Custom error and status page support.
* Custom PAC or ability to configure PAC with proxy bypassing on some sites.
* Add ability to set custom arguments for converters.
  - May be run via urls like `http://proxyhost:8080/!ytdl?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DsSylIVfeRA8&vcodec=mp2&acodec=mp3`?
* Support for cascaded proxies. So allow WebOne work through other proxies.
  - Set .NET SocketsHttpHandler.Proxy options manually via webone.conf. They are override system MSIE options.
* :grey_question: Add new easier syntax for setting headers:
  ```INI
  [Edit:http://example.com]
  Request.upgrade-insecure-requests=1
  Response.Access-Control-Allow-Origin=http://%UrlDomain%
  ```
* :grey_question:  Add `Access-Control-Allow-Origin` everywhere it is need by browsers from 2010s (to completely bypass CORS).
* :warning: fix VK.COM log-in. https://github.com/atauenis/webone/issues/35
* :warning: fix log in onto Atari-Forum via local mode. https://github.com/atauenis/webone/issues/21

Last 2 bugs listed are currently too difficult for me (@atauenis). **Need help!**


## TODO (v0.14?):
* :grey_question: Add support for patching HTTP headers: `Request.Cookie.Replace="Tchaikovsky","Rammstein"` & `Response.Set-Cookie.Replace="classic","rock"`?
* :grey_question: Add support for creating variables. So this will be useful to save videos from yt.bat with right `Content-Disposition` header:
  ```INI
  [Edit:^(http://www\.|http://)youtube.com/watch?v=(.*)]
  AddConvert=yt.bat
  Response.Content-Type=video/MP2T
  Response.Content-Disposition=attachment; filename="%URL.$2%.M2TS"
* :grey_question: AdBlock Plus rule import support (https://github.com/atauenis/webone/issues/34)
* Allow some scripting in Edit Sets.
* Rewrite dump save code to store both original request/response and real. Probably list of applied edit sets should be too in dump.
  - May be made equal to `?operation.RequestHeaders` && `?new StreamReader(operation.RequestStream).ReadToEnd()` in VS interpretation prompt on debug time. But it will be better if dump will show difference between sent and unpatched headers.
* Some web-GUI for configuring? At least for Web Archive options (or not only).
* :grey_question: Cookie storage for browsers without cookie support. E.g. store cookies on proxy side for each client.

## TODO (v??.??):
* Docker package
* HTTPS/TLS proxy mode a-la https://github.com/wheever/ProxHTTPSProxyMII & https://bitbucket.org/ValdikSS/oldssl-proxy
* GUI?
* macOS package
* Android version
* Other protocol support: POP3, SMTP, IMAP, FTP, GOPHER, MSN, ICQ, etc (fantasies :) )
* Alternative HTTP server code which will support connecting clients w/o `Host:` header and proxy support. See WebOne 0.1-0.8 code for ideas?