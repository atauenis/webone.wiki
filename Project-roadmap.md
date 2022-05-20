Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

This list is for anyone who want to contribute some code or help in debugging. To ask questions about future features, use [Discussions](https://github.com/atauenis/webone/discussions). If you want to help development, it is great. :+1:


## TODO (v0.11.3?):
* :heavy_check_mark: Fixed `Warning: Converter "yt.bat" in Edit Set at webone.conf, line 212 is not present in lists of converters.`.
* :heavy_check_mark: Update yt.bat and webone.conf lines to fix inconsistence with both.
* :warning: :grey_question: Made yt.bat clone for Linux?
* :heavy_check_mark: Include edit sets for all IE4 Active Channels based on URLs from CHL??_??.CAB files from IE4 distribution.
* :heavy_check_mark: ~Test creating of `netsh` rules on Windows! At least 1 time found that webone crashes after creating of netsh rules, but restart helps. By the idea, webone should not require manual restart after `netsh` rules creation. But only if the procedure was success.~ Fixed.
* :warning: fix VK.COM log-in. https://github.com/atauenis/webone/issues/35
* :warning: fix log in onto Atari-Forum via local mode. https://github.com/atauenis/webone/issues/21

Last 2 bugs listed are currently too difficult for me (@atauenis). **Help is need.**

## TODO (v0.12):
* switch to .NET 6.0 LTS
  * Probably release v0.12 Beta based on .NET Core 3.1 too?
  * _@atauenis: Do this while .NET 3.1 is still supported. :)_
* Add support for patching HTTP headers: `AddHeaderFind`, `AddHeaderReplace`.
  - or made syntax like `Request.Cookie.Replace="Tchaikovsky","Rammstein"` & `Response.Set-Cookie.Replace="classic","rock"`?
* Add support for creating variables. So this will be useful to save videos from yt.bat with right `Content-Disposition` header:
  ```INI
  [Edit:^(http://www\.|http://)youtube.com/watch?v=(.*)]
  AddConvert=yt.bat
  Response.Content-Type=video/MP2T
  Response.Content-Disposition=attachment; filename="%$2%.M2TS"
  ```
* Server hostname list (for VPS and similar proxy hosts).
* URL whitelist for limited access (https://github.com/atauenis/webone/discussions/47).
* URL ban list.
* client IP ban list.
* client IP white list mode.

## TODO (v0.13):
* Web-FTP client (to read FTP directories and download files from FTP via browsers without FTP support, like MSIE 1.x and Firefox 88+).
* AdBlock Plus rule import support (https://github.com/atauenis/webone/issues/34)
* Allow some scripting in Edit Sets.
* Rewrite dump save code to store both original request/response and real. Probably list of applied edit sets should be too in dump.
  - May be made equal to `?operation.RequestHeaders` && `?new StreamReader(operation.RequestStream).ReadToEnd()` in VS interpretation prompt on debug time. But it will be better if dump will show difference between sent and unpatched headers.
* Add HTML/CSS cleanup support for simplifying pages for very slow PCs (or with small RAM).
* Cookie storage simulation for browsers without cookie support. E.g. store cookies on proxy side for each client.
* Some web-GUI for configuring? At least for Web Archive options (or not only).

## TODO (v??.??):
* Keep-Alive connection support
* Docker package
* HTTPS/TLS proxy mode a-la https://github.com/wheever/ProxHTTPSProxyMII
* GUI?
* macOS package
* Android version
* Other protocol support: POP3, SMTP, IMAP, FTP, GOPHER, MSN, ICQ, etc (fantasies :) )
* Alternative HTTP server code which will support connecting clients w/o `Host:` header and proxy support. See WebOne 0.1-0.8 code for ideas?