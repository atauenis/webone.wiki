Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

The list is initially made by main project contributor (@atauenis) as a "To Do" list and note storage. However the project accepts interesting ideas through [GitHub Discussions](https://github.com/atauenis/webone/discussions), and even any code support (via [pull requests](https://github.com/atauenis/webone/pulls) or [patch discussions](https://github.com/atauenis/webone/discussions/categories/website-patches)). If you want to help development, it is great. :+1:

## TODO (v0.15):
:heavy_check_mark:Released. ~~:memo:Update wiki!~~

~~⚠️ 06.02.2023 14:10 MSK - cannot upload all binaries, GitHub is under DDoS? So will be published some later.~~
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
:heavy_check_mark:Released. ~~:memo:Update wiki!~~

* ✔️ Added converting of SVG pictures for Mozilla 1.x, Firefox <4.0, MSIE <9, Opera <10.0.
* ✔️ Added converting of WebP pictures for Opera <11.5, MS Internet Explorer.
* ✔️ Fixed opening of Mozilla and Mozilla Firefox default start page for non-English locales (real http://start.mozilla.org/ is now available only in US English).
* ✔️ Fixed installing XPI Mozilla add-ons from Forum.Mozilla-Russia.org via single click.
* ✔️ Fixed opening of mozdev.org links (like "Add search engine" in Firefox 1.0).
* ✔️ Fixed correct character encoding for Netscape 1-3 on OS/2 Warp.
* ✔️ Fixed incorrect lookup to Internet Archive on attempts to upload a photo via VK Messenger (m.vk.com).
* ✔️ Added clickable address bar in Web-FTP client.
* ✔️ Added ability to save link to a FTP directory (opened via WebOne FTP client) in bookmarks.
* ✔️ Fixed work of Web-FTP client in multi-tab browsers. All links now are absolute, not relative.
* ✔️ Added correct preview of some file types from FTP servers in Web browsers. Not only `.TXT` files are now supported.
  - Common file types are pre-defined in webone.conf.
  - Set any extra file types via `[MimeTypes]` in configuration.
  - ✔️📝 Add to [Wiki](https://github.com/atauenis/webone/wiki/Using-with-FTP-servers) about this.
* ✔️ Added support to disable built-in FTP client via `EnableWebFtp` option in `[Server]` of configuration file.
* ✔️ Improved stability of systemd service on Linux.
  - Thanks to @way5!
* ✔️ Fixed loading of custom configuration files from custom directories.
  - Thanks to @way5!
* ✔️ Added support to load configuration from `/Library/Application Support/WebOne/webone.conf` (and `~/Library/Application Support/WebOne/webone.conf`) on macOS.

## TODO (v0.15.3):
* ✔️ Fixed crash on some non-interactive Linux terminals.
* ✔️ Fixed work with multi-line FTP responses. The Web-FTP client is now working with most of known servers.
* ~~:bug: Fix not see of custom *.conf files from unzip directory on macos!~~ Need to run via Terminal, not via Finder.
* ✔️ Added CSS patches for old WebKit browsers like Safari <6, Chrome <28, Android <5, iOS <6 (WebKit 536 and earlier).
* 🕒 Think about CSS3 fixes for Opera 9.6/10.xx/11.xx/12.00 browsers?
  - Opera support a lot with `-o-` prefix.
  - Opera 12.1 (?) became prefix-free.
* ✔️ Added support for setting ISO 8859-1...8859-15 code page depending on system locale (now `ISO` alias is available).
  - ⚠️ TEST HARDER ON LINUX & MACOS BEFORE RELEASE.
  - :warning: :bug: NullReference on attempt to open /!codepages/ on OS 10.14 English.
  - 📦 🐧 deb amd64: [webone.0.15.3pre.linux-amd64.deb.zip](https://github.com/atauenis/webone/files/11220366/webone.0.15.3pre.linux-amd64.deb.zip)
  - 📦 🍎 macos amd64: [WebOne.0.15.3pre.osx-x64.zip](https://github.com/atauenis/webone/files/11220384/WebOne.0.15.3pre.osx-x64.zip)
  - 📦 🍎 macos amd64: [WebOne.0.15.3pre.osx-x64.debug.zip](https://github.com/atauenis/webone/files/11221569/WebOne.0.15.3pre.osx-x64.debug.zip)
  - 📦 🍎 macos amd64: [WebOne.0.15.3pre.osx-x64.debug2.zip](https://github.com/atauenis/webone/files/11221680/WebOne.0.15.3pre.osx-x64.debug2.zip) - commented Transit.cs/line 222, variant 1.
  - 📦 🍎 macos amd64: [WebOne.0.15.3pre.osx-x64.debug3.zip](https://github.com/atauenis/webone/files/11221743/WebOne.0.15.3pre.osx-x64.debug3.zip) - commented Transit.cs/line 222, variant 2.
  - 📦 🍎 macos amd64: [WebOne.0.15.3pre.osx-x64.debug4.zip](https://github.com/atauenis/webone/files/11241843/WebOne.0.15.3pre.osx-x64.debug4.zip) - bugfix, variant 3 (split line & null check).
  - 📦 🍎 macos amd64: [WebOne.0.15.3pre.osx-x64.debug5.zip](https://github.com/atauenis/webone/files/11241869/WebOne.0.15.3pre.osx-x64.debug5.zip) - bugfix, variant 4 (null check on iso cp && print all).
  - 📦 🍎 macos amd64: [WebOne.0.15.3pre.osx-x64.debug6.zip](https://github.com/atauenis/webone/files/11242010/WebOne.0.15.3pre.osx-x64.debug6.zip) - bugfix, variant 5 (git published @ 16.04.2023).
  - (Sorry, virtualizing a MacOS in Windows requires some intermediate file wastebasket, as no VBox guest additions for it)
* ✔️ Added automatic converting of text encoding for IBM WebExplorer (it accepts content encoded with ISO-8859-x code pages).
* ✔️ Added experimental build for Apple M1/M2 macOS systems.
  - Untested. I have no hardware able to run or emulate ARM Macintosh.
  - 📦 🍎 macos silicon: [WebOne.0.15.3pre.osx-arm64.zip](https://github.com/atauenis/webone/files/11220392/WebOne.0.15.3pre.osx-arm64.zip) - OLD BUILD!


## TODO (v0.16):
* **[0.16 Alpha]** Replace HttpListener with TcpListener and own HTTP decoding code.
  - Ideas for code: https://www.codeproject.com/Articles/93301/Implementing-a-Multithreaded-HTTP-HTTPS-Debugging
  - Solves [#82](https://github.com/atauenis/webone/issues/82) and opens space for CERN proxy (FTP, GOPHER, WAIS), HTTPS proxy, etc ([#30](https://github.com/atauenis/webone/issues/30)).
  - Don't forget about all HTTP compression algorithms: gzip, deflate, br and proprietary xpress (LZ77/LZ77+Huffman), used by WSUS & other Microsoft servers. Or wait for .NET 8 and not include xpress support?
  - Don't forget about keep-alive.
  - ❓ How about keeping old HttpListener as alternative server class? At least until full & well-stable HTTP 1.1 implementation in new server.
* **[0.16 Alpha]** Add CERN-compatible Proxy mode (at least for FTP).
* **[0.16 Beta]** Add support for true HTTPS proxying (with TLS 1.3 -> SSL 2.0 downgrade support instead of plain HTTP mode).
  - Need to discovery how about SSL 2.0/3.0 support in SslStream of current .NET 6.
  - Need to discovery how about makecert.exe equivalent on Linux, macOS.
  - Will be a-la https://github.com/wheever/ProxHTTPSProxyMII & https://bitbucket.org/ValdikSS/oldssl-proxy
* **[0.16.0]** Made hiding internal pages's CSS for browsers by user-agent string. For example, IBM WebExplorer shows it as plain text (unwanted condition).
* **[0.16.0]** Add setting code page locales by webone.conf or even by User-Agent string.
* ❓ Rename `osx-x64` to `mac-x64`, `osx-arm64` to `mac-m`.
* ❓ Expand Edit Set work to internal pages too.
* ❓ Find why MSN Messenger is not stable over Proxy.
* ❓ Modernize Converter support on analogy with WebVideoConverter.cs.
* ❓ Use yt-dlp instead of youtube-dl.
  - 🕒 Wait until Debian 10 EOL. [No yt-dlp in Debian 10](https://packages.debian.org/search?keywords=yt-dlp&searchon=names&suite=all&section=all)/[Ubuntu 18.04](https://packages.ubuntu.com/search?keywords=yt-dlp&searchon=names&suite=all&section=all).
* ❓ Windows Update -> LegacyUpdate.net redirect.
  - Add~~ed~~ redirect of broken Windows Update v6 web pages to LegacyUpdate.net ones.
  - Add catching WU Agent HTTP requests.
    - 📝 Add to Wiki about `proxycfg -p webonehost:8080` (available since WinXP, work in Win2k too).
    - 📝 Don't work with older Windows Update Agents (v5.4 from 2KSP4 at least).

## TODO (all):
* :clock3: Probably fix some bugs from Issues tracker. :)

## TODO (v??.??):
* Bypass CORS for modern browsers
  - Via `Access-Control-Allow-Origin`?
* HTML/CSS cleanup for slow clients
* Cache
* macOS package
* GUI
* Android version
* Other protocol support: POP3, SMTP, IMAP, FTP, GOPHER, MSN, ICQ, etc (fantasies :) )