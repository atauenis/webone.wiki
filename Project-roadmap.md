Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

This list is for anyone who want to contribute some code or help in debugging. To ask questions about future features, use [Discussions](https://github.com/atauenis/webone/discussions). Talk is open. If you want to help development, it is great. :+1:



## TODO (v0.14):
**RELEASED.**

- :heavy_check_mark: :memo: Update wiki!


* :heavy_check_mark: Added Web-FTP client. Now it's possible to view directories and download files from FTP servers through web browser. Also this enables FTP support in browsers without it, like MSIE 1.0/1.5 and Firefox 88+, Chrome 81+. Use http://localhost:8080/!ftp/.
  - :heavy_check_mark: Update wiki.
  - :heavy_check_mark: Add cleanup of unused Web-FTP client backends by time or connection close.
* :heavy_check_mark: Added some "http://ftp://example.com/file.txt" URL-scheme support. Full support for "all-protocol" proxy mode is postponed to later releases.
* :heavy_check_mark: Added support for setting custom colors on internal pages. Or, simpler, apply skins to error pages.
* :heavy_check_mark: Fixed `On-fly converter error: An error occurred trying to start process '/usr/share/webone/yt.sh' with working directory '/'. Exec format error` on Linux (bug [#78](https://github.com/atauenis/webone/issues/78)).
* :heavy_check_mark: Fixed `'utf8' is not a supported encoding name. For information on defining a custom encoding, see the documentation for the
Encoding.RegisterProvider method. (Parameter 'name')` guru meditation on some pages.

## TODO (v0.15):
* :heavy_check_mark: Added support for HTTP/2.0 connections to servers.
  - Requires Windows 10/Srv2019 v1903 at least. On older - falls back to HTTP/1.1.
* :heavy_check_mark: Added support for multiple HTTP/2 connections. This may bump performance, but violates protocol. Configurable via `MultipleHttp2Connections` option.
* :heavy_check_mark: :clock3: Support for FTP symbolic links.
  - okay, 10.01.23 -> set italic font for them, but how next? there is no way to differ links to dirs and to files (not counting an `ls` command over link target).
  - https://github.com/atauenis/webone/wiki/Using-with-FTP-servers#notes
* :heavy_check_mark: Added automatic converting of WebP pictures for Mozilla Gecko 1.x and Firefox 1.0-64.0.
* :clock3: Replace yt.bat/yt.sh with in-proxy C# code. So remove Bash/Batch script and made piping `youtube-dl` -> `ffmpeg` inside WebOne.
  - Need to made configurable.
  - May needs a new `[Converters]` section syntax & parser.
* :clock3: Add ability to set multiple custom arguments for converters.
  - May be run via urls like `http://proxyhost:8080/!ytdl?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DsSylIVfeRA8&vcodec=mp2&acodec=mp3`?
  - May be new webone.conf sections for such converter definitions.
* :clock3: Then add Web-GUI for YouTube downloading with convert.
  - Hmm, if NetShow ActiveX control can work with ffmpeg output like HTML5 <video>, it will be nice. :)
  - Support for HTML5 <video> has been tested previously in 2019 via "ViewTube with WebOne support".
* :grey_question: Add `Access-Control-Allow-Origin` everywhere it is need by browsers from 2010s (to completely bypass CORS).
* :clock3: Probably fix some bugs from Issues tracker. :)

:information_source: Support for Windows 7/8.1 and 2008 R2/2012 R2 hosts is kept. It will be dropped after .NET discontinue building binaries for Win7. I don't know if it will be a .NET 6 update or in .NET 8.0 only.

## TODO (v0.16? / v0.17? / 0.18?):
Very long list, will be split because implementation will take **a lot** of time.
* Windows Update support (may be a `Range` header support need?). Investigate need.
* Half HTTP/1.1 return mode support.
* FTP: add clickable address-bar (so track directory hierarchy).
* FTP: add bookmark support.
* FTP: add quick preview support for some file types, not only for TXT.
* FTP: think something about multiline server responses (or reset network buffer on every command somehow).
* Custom error and status page support.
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
* Docker package? If I'll be success in testing it on Linux test machine.
  - 01 Jan 23 - not successful. But way5 made great package, may need to refer it in README.
* Add HTML/CSS cleanup support for simplifying pages for very slow PCs (or with small RAM).
* :grey_question: Add new easier syntax for setting headers:
  ```INI
  [Edit:http://example.com]
  Request.upgrade-insecure-requests=1
  Response.Access-Control-Allow-Origin=http://%UrlDomain%
  ```

## TODO (v??.??):
* Docker package
* HTTPS/TLS proxy mode a-la https://github.com/wheever/ProxHTTPSProxyMII & https://bitbucket.org/ValdikSS/oldssl-proxy
* GUI?
* macOS package
* Android version
* Other protocol support: POP3, SMTP, IMAP, FTP, GOPHER, MSN, ICQ, etc (fantasies :) )
* Alternative HTTP server code which will support connecting clients w/o `Host:` header and proxy support. See WebOne 0.1-0.8 code for ideas?