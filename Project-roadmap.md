Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

The list is initially made by main project contributor (@atauenis) as a "To Do" list and note storage. However the project accepts interesting ideas through [GitHub Discussions](https://github.com/atauenis/webone/discussions), and even any code support (via [pull requests](https://github.com/atauenis/webone/pulls) or [patch discussions](https://github.com/atauenis/webone/discussions/categories/website-patches)). If you want to help development, it is great. :+1:

## TODO v0.16 Alpha, Beta 1/2/3
✔️ Released.

## TODO v0.16.0 
* ✔️ Released.
* 🐞 Known that length-less files are not always properly downloading. [#103]

## TODO v0.16.1
* ✔️ Released.
* 🐞 #103 still present.

## TODO v0.16.2
* ✔️ Fixed SVG converting for Netscape Navigator, MSIE 1-3.
* 🕒 Think about flexbox support for some Mozillas. Even Firefox 2 have support for `display: -moz-flex` which is a bit similar to modern flexbox (but have some differences). Gecko 1.7 also have some `-moz-box-flex` CSS options.
* 🕒 Fix 🐞[103](https://github.com/atauenis/webone/issues/103). ⚠️
  - Add chunked transfer support. At least for downloads.
  - May be difficult to do.
* 🕒 ❔ Think about NINA.chat Yahoo Messenger support?

## TODO v0.16.3 (?)
* 🕒 Add configuring hash mode of site certificates: MD5/SHA1/SHA256 [#93]. ❔ 
  - May be too difficult to implement. Need community help!
  - `SslSiteCertGenerator` may be replacement for this. But I'm not so skilled with OpenSSL/NSS apps.

## TODO (v0.17?):
* Add support for de-SSL-ize traffic via CONNECT.
* Add setting code page locales by webone.conf or even by User-Agent string.
* Add support for customize status page.
* Add support for HTML code cleanup (remove CSS, JS for some browsers).
* New YouTube player with navigation.
* Add Microsoft.com/ISAPI link database?

## TODO (v0.18?):
* ❓ Expand Edit Set work to internal pages too.
* ❓ Modernize Converter support on analogy with WebVideoConverter.cs.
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
* Other protocol support: POP3, SMTP, IMAP, FTP, GOPHER, etc (fantasies :) )