Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/compare/master...dev) in **dev** branch since last **master** tag (stable release) for actual information.

The list is initially made by main project contributor (@atauenis) as a "To Do" list and note storage. However the project accepts interesting ideas through [GitHub Discussions](https://github.com/atauenis/webone/discussions), and even any code support (via [pull requests](https://github.com/atauenis/webone/pulls) or [patch discussions](https://github.com/atauenis/webone/discussions/categories/website-patches)). If you want to help development, it is great. :+1:

## TODO v0.18.0:
* ✔️ Released.
* Switch to .NET 8.0 SDK/Runtime. [Why?](https://github.com/atauenis/webone/wiki/Project-roadmap#net-sdkruntime-upgrade-timeline)
* Add support for de-SSL-ize traffic via CONNECT (for example, to enable access to IRCS servers by IRC-only clients).
* Add support for SSL traffic redirecting through CONNECT with proper certificate spoof.

## TODO v0.19.0:
* ✔️ Add track of status of busy sockets.
* ✔️ Add code page selection via config, not via system settings.
* ✔️ Add some kind of access control lists.
* Upgrade SDK to .NET 10.0. - Current 8.0 will EOL at November 10, 2026.
* May be some other.
* Probably enlarge system requirements to Windows 10, Ubuntu 26.xx, macOS 12 and up. DotNet 10 is win2012+ (macos 12+). Last Yt-dlp is Win10+ 1607 (win2016+). Current DotNet 8 is Win2012+ (macos 10.15+).

The content below is outdated. 👇

## TODO - vNext:
* ⏳ Add ImageMagick inside WebOne. ([Magick.NET](https://github.com/dlemstra/Magick.NET)?)
* ⏳ Think about flexbox support for some Mozillas. Even Firefox 2 have support for `display: -moz-flex` which is a bit similar to modern flexbox (but have some differences). Gecko 1.7 also have some `-moz-box-flex` CSS options.❓
* ⏳ Update ROVP to add a video meta data display, and improve look.
* ⏳ Continue enabling ability to apply skins to ROVP.
* ⏳ Modernize Converter support on analogy with WebVideoConverter.cs.

## TODO - far future:
* Move to .NET 10.
* ❓ Add Microsoft.com/ISAPI link database?
* ❓ Add Internet Archive DB (JSON API) parser to more fine lookup.
* ❓ Expand Edit Set work to internal pages too.
* ❓ Windows Update -> LegacyUpdate.net redirect.
  - Add~~ed~~ redirect of broken Windows Update v6 web pages to LegacyUpdate.net ones.
  - Add catching WU Agent HTTP requests.
    - 📝 Add to Wiki about `proxycfg -p webonehost:8080` (available since WinXP, work in Win2k too).
    - 📝 Don't work with older Windows Update Agents (v5.4 from 2KSP4 at least).
* ❓ `stunnel`-like mode.

## TODO (all):
* :clock3: Probably fix some bugs from Issues tracker. :)

## .NET SDK/Runtime upgrade timeline
According to [.NET Release Lifetime](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core#lifecycle), the 6.0 LTS version ~~will be~~ supported until ~~at least~~ **November 12, 2024**.

The good side of .NET 6 is that it's compatible with Windows 7, Debian 10, Ubuntu 16.04 hosts for both running and developing (as well as with latest Windows 11, Debian 12, Ubuntu 24.04). Short-living .NET 7 introduces [partial support of ARMv6 in SDK](https://stackoverflow.com/questions/74561337/can-i-publish-targeting-linux-armv6-runtime-in-net-core-7), but drops support of pre-Win10 systems. And .NET 8 LTS won't work on earlier Linux systems than Ubuntu 20.04 or Debian 11.

A lot of users are still running Windows 7 or 8.1, and I'm don't want to lose support for Win7 SP1 machines as long as it will be possible. For RPi 1A/1B/Zero there is a separate .NET 8-based build is available. However, nothing prevents from developing custom tweaked builds of WebOne using .NET 8 or .NET 9 SDK.

Note: .NET SDK v6.0.135 and 6.0.136 have a bug preventing correct build under Windows 8.1 + Visual Studio 2019. I'm using SDK v6.0.133 as it is latest working for me. Self-Contained builds also using this version.

P.S. It is not known when I'll upgrade my development machine to a newer OS, so probably .NET 6 will be used in near WebOne versions after 0.17.3.

## TODO (v??.??):
* Bypass CORS for modern browsers
  - Via `Access-Control-Allow-Origin`?
* Cache
* macOS package
* GUI
* Android version
* Other protocol support: POP3, SMTP, IMAP, FTP, GOPHER, etc