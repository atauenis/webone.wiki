Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

This list is for anyone who want to contribute some code or help in debugging. To ask questions about future features, use [Discussions](https://github.com/atauenis/webone/discussions). Talk is open. If you want to help development, it is great. :+1:


## TODO (v0.12.2):
:heavy_check_mark: **Released.**
* ~:heavy_check_mark:  Rewrite HTTPC.cs from HttpWebRequest to static HttpClient class. This should improve performance, and implement stable HTTP `keep-alive` support~
  - ~Initially, HttpWebRequest has been choosed because it is available in .NET 4.0 (used by WebOne 0.8.5 when the code was written). Now there is .NET 6, and we can use all its power.~
  - ~:heavy_check_mark: Do complete testing after rewrite! Get, Post, Webdav, cookies, edit set processing, MSN Gateway, etc...~

## TODO (v0.12.3):
* :warning: Fix traffic dump saving.
* :warning: Fix crash when opening `http://%appdata%/` via MSIE 3.0. It's a bug of IE, but crashes the proxy too.
* :warning: Add WinXP Eng, WinXP Rus, WMP 10 URLs to default webone.conf.
  - Think about all WMP 6-11 URLs. And WinVista too. Web Archive have not all localized pages, so need to try both English and non-English systems.
  - :heavy_check_mark: Added Windows XP, Vista and Windows Media Player 8, 10, 11 internal URLs redirection:
    - "Use the Web service to find the appropriate program" for unknown extensions, "Add network place" cloud service list, Windows Marketplace, Windows Live Essentials (Vista).
    - Windows Media Guide, Radio Tuner, Online Services.
* :warning: :grey_question:  Add `Access-Control-Allow-Origin` everywhere it is need by browsers from 2010s (to completely bypass CORS).
* :warning: fix VK.COM log-in. https://github.com/atauenis/webone/issues/35
* :warning: fix log in onto Atari-Forum via local mode. https://github.com/atauenis/webone/issues/21

Last 2 bugs listed are currently too difficult for me (@atauenis). **Need help!**

## TODO (v0.13):
* Auto-detection of proxy server IP on Linux at `DefaultHostName=%HostName%`.
  - May be some like `DefaultHostName=%ProxyIP%`.
* Docker package? If I'll be success in testing it on Linux test machine.
* Web-FTP client (to read FTP directories and download files from FTP via browsers without FTP support, like MSIE 1.x and Firefox 88+).
* Add HTML/CSS cleanup support for simplifying pages for very slow PCs (or with small RAM).
* Custom error and status page support.
* :grey_question: Add new easier syntax for setting headers:
  ```INI
  [Edit:http://example.com]
  Request.upgrade-insecure-requests=1
  Response.Access-Control-Allow-Origin=http://%UrlDomain%
  ```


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