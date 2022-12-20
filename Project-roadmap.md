Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

This list is for anyone who want to contribute some code or help in debugging. To ask questions about future features, use [Discussions](https://github.com/atauenis/webone/discussions). Talk is open. If you want to help development, it is great. :+1:



## TODO (v0.14):
* :heavy_check_mark: Added Web-FTP client. Now it's possible to view directories and download files from FTP servers through web browser. Also this enables FTP support in browsers without it, like MSIE 1.0/1.5 and Firefox 88+, Chrome 81+. Use http://localhost:8080/!ftp/.
  - :memo: Update wiki.
  - :clock3: Add cleanup of unused Web-FTP client backends by time or connection close.
* :heavy_check_mark: Added some "http://ftp://example.com/file.txt" URL-scheme support. Full support for "all-protocol" proxy mode is postponed to later releases.
* :heavy_check_mark: Fixed `On-fly converter error: An error occurred trying to start process '/usr/share/webone/yt.sh' with working directory '/'. Exec format error` on Linux (bug [#78](https://github.com/atauenis/webone/issues/78)).
* :heavy_check_mark: Fixed `'utf8' is not a supported encoding name. For information on defining a custom encoding, see the documentation for the
Encoding.RegisterProvider method. (Parameter 'name')` guru meditation on some pages.
* :clock3: Internal page theming (skinning).
  - Internally need to at least rewrite all internal pages to SendInfoPage function.
* :grey_question: :clock3: Add ability to set multiple custom arguments for converters.
  - May be run via urls like `http://proxyhost:8080/!ytdl?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DsSylIVfeRA8&vcodec=mp2&acodec=mp3`?
  - May be new webone.conf sections for such converter definitions.
  - If will be long work, postpone to v0.15.
* :grey_question: :clock3: Then add Web-GUI for YouTube downloading with convert.
  - Hmm, if NetShow ActiveX control can work with ffmpeg output like HTML5 <video>, it will be nice. :)
  - If will be long work, postpone to v0.15.
* :clock3: Ability to set HTTP requests version: auto/1.0/1.1/2.0. It's a time to fully implement HTTP/2. :)
  - If will be long work, postpone to v0.15.
* :grey_question: Add `Access-Control-Allow-Origin` everywhere it is need by browsers from 2010s (to completely bypass CORS).
* :clock3: Probably fix some bugs from Issues tracker. :)

## TODO (v0.15? / v0.16?):
Very long list, will be split because implementation will take a lot of time.
* Windows Update support (may be a `Range` header support need?). Investigate need.
* Half HTTP/1.1 return mode support.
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
* :grey_question: Cookie storage for browsers without cookie support. E.g. store cookies on proxy side for each client.
* Docker package? If I'll be success in testing it on Linux test machine.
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