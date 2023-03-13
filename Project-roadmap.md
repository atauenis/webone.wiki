Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

The list is initially made by main project contributor (@atauenis) as a "To Do" list and note storage. However the project accepts interesting ideas through [GitHub Discussions](https://github.com/atauenis/webone/discussions), and even any code support (via pull requests or [patch discussions](https://github.com/atauenis/webone/discussions/categories/website-patches)). If you want to help development, it is great. :+1:

## TODO (v0.15):
:heavy_check_mark:Released. ~~:memo:Update wiki!~~

~~⚠️ 06.02.2023 14:10 MSK - cannot upload all binaries, GitHub is under ddos? So will be published some later.~~
✔️ 06.02.2023 16:00 MSK - complete.

* :heavy_check_mark: Added support for HTTP/2 remote connections (Linux, macOS, Windows 10+ only).
* :heavy_check_mark: Added support for HTTP/3 remote connections (disabled by default).
* :heavy_check_mark: Added support for multiple HTTP/2 connections. This may bump performance, but violates protocol. Configurable via `MultipleHttp2Connections` option.
* :heavy_check_mark: Added `RemoteHttpVersion` option, which allows select HTTP version (up to HTTP/3) and version policy (exact `=`, at least `>`, not greater than `<`).
* :heavy_check_mark: Added automatic converting of WebP pictures for Mozilla Gecko 1.x and Firefox 1.0-64.0.
* :heavy_check_mark: Added stable support for installing Microsoft Internet Explorer 5.0, 5.01 (RTM/SP1/SP2), 5.5 (RTM/SP1/SP2) and 6.0 SP1 using online installers for all (I'm hope) languages.
* ✔️ Added new online video download support.
  - Use http://localhost:8080/!webvideo/ page to download YouTube (and not only) videos in preferred codecs.
  - It is possible to use most of `youtube-dl` and `ffmpeg` options in URL of this page.
  - Default `youtube-dl` and `ffmpeg` options are stored in `WebVideoOptions` section of configuration file.
  - This adds support for lightweight environments without script interpreter (like Docker).
* ✔️ Added support for playing online videos via web browser (using WMP/VLC/Flash/AVI plug-ins or HTML5 player).
  - Use `http://localhost:8080/!player/` or `http://youtube.com/watch?v=ABCDE12345&play=link` to watch a video.
  - Or `http://youtube.com/watch?v=ABCDE12345&play=link` with default settings.
* :heavy_check_mark: Updated bundled versions of [FFmpeg](https://github.com/sudo-nautilus/FFmpeg-Builds-Win32/releases/tag/latest) and [Youtube-DL](https://github.com/ytdl-org/youtube-dl/releases/latest) in Windows builds.
* :heavy_check_mark: Fixed display of FTP symbolic links.

:information_source: Support for Windows 7/8.1 and 2008 R2/2012 R2 hosts is kept. Probably it will be continued until move to .NET 8.0 LTS in far future.

## TODO (v0.15.1):
✔️ Released.
* ✔️ Fixed 80200011, 80244008, 80072f76 errors when using with LegacyUpdate.net or Windows Server Update Services.
  - By default, the fix of `80244008: Unknown error` is disabled. To allow work of Legacy Update, set `AllowHttpCompression=no` in `[Server]` section of WebOne configuration. The fix may some slow down the proxy, so this is why it's disabled by default.
* ✔️ Fixed `text-transform` CSS declarations in Firefox <15.0.
* ✔️ Fixed `idle process youtube-dl killed` error on long videos.
* ✔️ Added support to get only video metadata via WebOne+Youtube-DL. Use `dump-json=yes` parameter of `/!webvideo/` for download.
* ✔️ Removed old `yt.bat` and `yt.sh` scripts (`/!webvideo/` and `/!player/` pages are quite nice now).

## TODO (v0.15.2):
* ✔️ Added converting of SVG pictures for Mozilla 1.x, Firefox <4.0, MSIE <9, Opera <10.0.
* ✔️ Added converting of WebP pictures for Opera <11.5, MS Internet Explorer.
* ✔️ Fixed opening of Mozilla and Mozilla Firefox default start page for non-English locales (real http://start.mozilla.org/ is now available only in US English).
* ✔️ Fixed installing XPI Mozilla add-ons from Forum.Mozilla-Russia.org via single click.
* ✔️ Fixed opening of mozdev.org links (like "Add search engine" in Firefox 1.0).
* ✔️ Fixed correct character encoding for Netscape 1-3 on OS/2 Warp.
* ✔️ Added clickable address bar in Web-FTP client.
* ✔️ Added ability to save link to a FTP directory (opened via WebOne FTP client) in bookmarks.
* ✔️ Fixed work of Web-FTP client in multi-tab browsers. All links now are absolute, not relative.
* ✔️ Added correct preview of some file types from FTP servers in Web browsers. Not only `.TXT` files are now supported.
  - Common file types are pre-defined in webone.conf.
  - Set any extra file types via `[MimeTypes]` in configuration.
  - 📝 Add to [Wiki](https://github.com/atauenis/webone/wiki/Using-with-FTP-servers) about this.
* ✔️ Added support to disable built-in FTP client via `EnableWebFtp` option in `[Server]` of configuration file.
* ✔️ Improved stability of systemd service on Linux.
  - Thanks to @way5!
* ✔️ Fixed loading of custom configuration files from custom directories.
  - Thanks to @way5!
* ✔️ Added support to load configuration from `/Library/Application Support/WebOne/webone.conf` (and `~/Library/Application Support/WebOne/webone.conf`) on macOS.
* 🕒 Add support for disable Web Archive requests for particular URLs or errors.
  - Try to attach a file to VK Messenger (m.vk.com) - an 404 will return and confuse WebOne. But 404 is not a true error here, it's by design of VKontakte and means "successful upload".

## TODO (v0.15.3?):
* ❓ Windows Update -> LegacyUpdate.net redirect.
  - Add~~ed~~ redirect of broken Windows Update v6 web pages to LegacyUpdate.net ones.
  - Add catching WU Agent HTTP requests.
    - 📝 Add to Wiki about `proxycfg -p webonehost:8080` (available since WinXP, work in Win2k too).
    - 📝 Don't work with older Windows Update Agents (v5.4 from 2KSP4 at least).
* Think about CSS3 fixes for WebKit browsers by analogy with Firefox 3.6/4.0?
  - They support a lot with `-webkit-` prefix.
  - `AppleWebKit/537.36` is Chrome 28+, Safari 6.1 and iOS 6.0 Mobile Safari.
  - Fixes are need for WebKit builds earlier than 537.
* Think about CSS3 fixes for Opera 9.6/10.xx/11.xx/12.00 browsers?
  - Opera support a lot with `-o-` prefix.
  - Opera 12.1 (?) became prefix-free.
* FTP: think something about multiline server responses (or reset network buffer on every command somehow).
* FTP: full support for symbolic links.
  - probably need to `ls` over link target.

## TODO (v0.16):
* **[0.16 Alpha]** Replace HttpListener with TcpListener and own HTTP decoding code.
  - Ideas for code: https://www.codeproject.com/Articles/93301/Implementing-a-Multithreaded-HTTP-HTTPS-Debugging
  - Solves [#82](https://github.com/atauenis/webone/issues/82) and opens space for CERN proxy (FTP, GOPHER, WAIS), HTTPS proxy, etc ([#30](https://github.com/atauenis/webone/issues/30)).
  - Don't forget about all HTTP compression algorithms: gzip, deflate, br and proprietary xpress (LZ77/LZ77+Huffman), used by WSUS & other Microsoft servers. Or wait for .NET 8 and not include xpress support?
  - Don't forget about keep-alive.
* **[0.16 Alpha]** Add CERN-compatible Proxy mode (at least for FTP).
* **[0.16 Beta]** Add support for true HTTPS proxying (with TLS -> SSL 2.0 downgrade support instead of plain HTTP mode).
  - Need to discovery how about SSL 2.0/3.0 support in SslStream of current .NET 6.
  - Need to discovery how about makecert.exe equivalent on Linux, macOS.
* ❓ Load most of in-proxy HTML contents from files, not from hardcoded strings.
* ❓ Find why MSN Messenger is not stable over Proxy.
* ❓ Modernize Converter support on analogy with WebVideoConverter.cs.
* ❓ Use yt-dlp instead of youtube-dl.
  - 🕒 Wait until Debian 10 EOL. [No yt-dlp in Debian 10](https://packages.debian.org/search?keywords=yt-dlp&searchon=names&suite=all&section=all)/Ubuntu 18.04.
* ❓ Think about ARM macOS binaries.

## TODO (v0.xx):
Very long list, will be split because implementation will take **a lot** of time.
* :grey_question: Add `Access-Control-Allow-Origin` everywhere it is need by browsers from 2010s (to completely bypass CORS).
* :clock3: Probably fix some bugs from Issues tracker. :)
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