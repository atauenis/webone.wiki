Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/dev) in **dev** branch since last tag (stable release) for actual information.

The list is initially made by main project contributor (@atauenis) as a "To Do" list and note storage. However the project accepts interesting ideas through [GitHub Discussions](https://github.com/atauenis/webone/discussions), and even any code support (via [pull requests](https://github.com/atauenis/webone/pulls) or [patch discussions](https://github.com/atauenis/webone/discussions/categories/website-patches)). If you want to help development, it is great. :+1:

## TODO v0.17.0:
* ✔️ Released.
* Will be last release on .NET 6.0 Runtime.

## TODO v0.17.x:
* ✔️ Improved look of internal pages.
* ✔️ Added partial support to connect Microsoft Pocket MSN Messenger clients to Escargot.
* ✔️ Add a command-line argument to rebuild SSL root certificate & private key with new parameters.
* ✔️ Fix https://github.com/atauenis/webone/issues/126.
* ⏳ Add ability to change case of header names/values (https://github.com/atauenis/webone/discussions/40#discussioncomment-9579642).
* ✔️ Implement support for caching of internal content by client browsers (reply 304 code if not modified). Will be most useful for `webone.css`.
* ⏳ New YouTube player based on `rovp.htm`.
* ✔️ Fix certificate problems (database error in Netscape 4 and lack of SAN for Firefox 52).

## TODO v0.18:
* Switch to .NET 8.0 SDK/Runtime.
* Add support for de-SSL-ize traffic via CONNECT.
* Add support for SSL traffic redirecting through CONNECT.
* Think about flexbox support for some Mozillas. Even Firefox 2 have support for `display: -moz-flex` which is a bit similar to modern flexbox (but have some differences). Gecko 1.7 also have some `-moz-box-flex` CSS options.
* Add setting code page locales by webone.conf or even by User-Agent string.
* Add Access Control Lists for user accounts❓

## TODO - future:
* ❓ Add Microsoft.com/ISAPI link database?
* ❓ Expand Edit Set work to internal pages too.
* ❓ Modernize Converter support on analogy with WebVideoConverter.cs.
* ❓ Windows Update -> LegacyUpdate.net redirect.
  - Add~~ed~~ redirect of broken Windows Update v6 web pages to LegacyUpdate.net ones.
  - Add catching WU Agent HTTP requests.
    - 📝 Add to Wiki about `proxycfg -p webonehost:8080` (available since WinXP, work in Win2k too).
    - 📝 Don't work with older Windows Update Agents (v5.4 from 2KSP4 at least).
* ❓ `stunnel`-like mode.

## TODO (all):
* :clock3: Probably fix some bugs from Issues tracker. :)

## .NET SDK/Runtime upgrade timeline
According to [.NET Release Lifetime](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core#lifecycle), the 6.0 LTS version will be supported until at least **November 12, 2024**.

The good side of .NET 6 is that it's compatible with Windows 7, Debian 10, Ubuntu 16.04 hosts for both running and developing (as well as with latest Windows 11, Debian 12, Ubuntu 23.10). Short-living .NET 7 introduces [partial support of ARMv6 in SDK](https://stackoverflow.com/questions/74561337/can-i-publish-targeting-linux-armv6-runtime-in-net-core-7), but drops support of pre-Win10 systems. And .NET 8 LTS won't work on earlier Linux systems than Ubuntu 20.04 or Debian 11.

Old netbooks with Win7*32 are more widespread than RPi 1A/1B/Zero boards, costs identical, and I'm don't want to lose support for Win7 SP1 machines as long as it will be possible. However, nothing prevents from developing custom tweaked builds of WebOne for ARMv6 devices, based on .NET 7 or 8 SDK.

## TODO (v??.??):
* Bypass CORS for modern browsers
  - Via `Access-Control-Allow-Origin`?
* Cache
* macOS package
* GUI
* Android version
* Other protocol support: POP3, SMTP, IMAP, FTP, GOPHER, etc