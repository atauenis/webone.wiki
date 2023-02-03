Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

This list is for anyone who want to contribute some code or help in debugging. To ask questions about future features, use [Discussions](https://github.com/atauenis/webone/discussions). Talk is open. If you want to help development, it is great. :+1:

## TODO (v0.15):
May be split to v0.14.1 & 0.15.0.
* :heavy_check_mark: Added support for HTTP/2 remote connections (Linux, macOS, Windows 10+ only).
* :heavy_check_mark: Added support for HTTP/3 remote connections (disabled by default).
* :heavy_check_mark: Added support for multiple HTTP/2 connections. This may bump performance, but violates protocol. Configurable via `MultipleHttp2Connections` option.
* :heavy_check_mark: Added `RemoteHttpVersion` option, which allows select HTTP version (up to HTTP/3) and version policy (exact `=`, at least `>`, not greater than `<`).
* :heavy_check_mark: Added automatic converting of WebP pictures for Mozilla Gecko 1.x and Firefox 1.0-64.0.
* :heavy_check_mark: Added stable support for installing Microsoft Internet Explorer 5.0, 5.01 (RTM/SP1/SP2), 5.5 (RTM/SP1/SP2) and 6.0 SP1 using online installers for all (I hope) languages.
* :heavy_check_mark: Added new online video download support. Use http://localhost:8080/!webvideo/ page to get YouTube videos in preferred codecs.
  - It is possible to use most of `youtube-dl` and `ffmpeg` options in URL of this page.
  - Default `youtube-dl` and `ffmpeg` options are stored in `WebVideoOptions` section of configuration file.
  - This adds support for lightweight environments without script interpreter (like Docker).
* :heavy_check_mark: Added support for viewing YouTube videos via web browser. Currently the support is limited to MSIE 2.0-11.0, but probably other browsers will work via plug-ins. Use http://localhost:8080/!player/ page.
  - Or `http://youtube.com/watch?v=ABCDE12345&play=link` with default settings
  - :memo: Update wiki!
    - Add about codecs, avi/asf/mts recommendation, ogg/webm/swf issues, about required plugins for each tab
    - Embed=??? plugins, Mplayer2=WMP 6.4+, WinMedia=WMP 8+ (AX), NetShow=WMP 2+ (AX), DynImg=IE 2-6
    - Raw Windows NT4-XP supports only h263 and MS Video1.
    - NetShow 2.0 (nscore.exe) + IE3.0 + NT = OK, but codec problems.
    - NetShow 6.0 (IE5.01) + IE 5.01 + NT = OK, even WMV7 works.
    - NetShow 12 (Win8.1) + IE 11 + W8.1 = OK, even MPEGTS+H264+MP3 works.
    - Shockwave Flash 3.0 + Netscape 4.08 / IE 5.01 = OK
    - DynImg requires format & codec, understandable by MCI/VfW (old Win3.1 media player), not DirectShow/WMP/NS.
    - AVI playback on Netscape - too.
    - Read C# code comments for links & useful details.
    - Win32  notes:
      - Full = master + [ffmpeg win32](https://github.com/sudo-nautilus/FFmpeg-Builds-Win32/releases/tag/latest) + [youtube-dl](https://github.com/ytdl-org/youtube-dl/releases/latest)
  - 🕒Test with WMP NPAPI plugin & Firefox, Opera.
  - 🕒Test with VLC NPAPI plugin.
* :heavy_check_mark: Updated bundled versions of FFmpeg and Youtube-Dl in Windows builds.
* :heavy_check_mark: Fixed display of FTP symbolic links.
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
* FTP: full support for symbolic links.
  - probably need to `ls` over link target.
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