Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

The list is initially made by main project contributor (@atauenis) as a "To Do" list and note storage. However the project accepts interesting ideas through [GitHub Discussions](https://github.com/atauenis/webone/discussions), and even any code support (via [pull requests](https://github.com/atauenis/webone/pulls) or [patch discussions](https://github.com/atauenis/webone/discussions/categories/website-patches)). If you want to help development, it is great. :+1:

## TODO (v0.16):
### v0.16 Alpha
✔️ Ok. ℹ️ Decided to don't release it as binary. Beta will be published.
* **[0.16 Alpha 1]** ✔️ 🕒 Replace HttpListener with TcpListener and own HTTP decoding code.
  - Ideas for code: https://www.codeproject.com/Articles/93301/Implementing-a-Multithreaded-HTTP-HTTPS-Debugging
  - Solves [#82](https://github.com/atauenis/webone/issues/82) and opens space for CERN proxy (FTP, GOPHER, WAIS), HTTPS proxy, etc ([#30](https://github.com/atauenis/webone/issues/30)).
  - 🕒 Don't forget about all HTTP compression algorithms: gzip, deflate, br ~~and proprietary xpress (LZ77/LZ77+Huffman), used by WSUS & other Microsoft servers. Or wait for .NET 8 and not include xpress support?~~
    - Skipped at this moment.
  - ✔️ Don't forget about keep-alive.
  - ✔️ Must not crash or freeze known web browsers. :)
  - ℹ️ By this time, both servers are available: old at Port 8080, new at Port 8081.
* **[0.16 Alpha 2]** ✔️ Added CERN-compatible Proxy mode for access to FTP servers via WWW browsers.
    - It's not yet stable & functional, but some working.

### v0.16 Beta 1
✔️ Released.
* ℹ️ Still have two servers working in parallel.
* **[0.16 Beta]** ✔️ Add support for true HTTPS proxying (with TLS 1.3 -> SSL 2.0 downgrade support instead of plain HTTP mode).
  - A-la https://github.com/wheever/ProxHTTPSProxyMII & https://bitbucket.org/ValdikSS/oldssl-proxy
* **[0.16 Beta]** ✔️ Add URL correcting depending on protocol (remove hardcoded "http://" strings).
* **[0.16 Beta]** ✔️ Add configuring of SSL versions & certificate options.

```
Ciphers used:
* Ssl2 with Rc4 128-bit, Md5 128-bit
* Ssl3 with TripleDes 168-bit, Sha1 160-bit
* Tls with Aes256 256-bit, Sha1 160-bit
* Tls12 with Aes256 256-bit, Sha1 160-bit
```

:memo: Add in Wiki in future:
* Not compatible with Export versions of web browsers, released before 1999:
  - ✖️ Netscape 4 "n32e408.exe":
    
    ![SSL 40bit error](https://github.com/atauenis/webone/assets/4800266/fa3e0aa1-1dce-440f-8997-22c4f4dd0811)
  - ✔️ Netscape 4 "n32d408.exe": all works
  - ✖️IE 5.01 56-bit/NT4: "Server not found"
  - ✔️IE 5.01 128-bit/NT4 ("ie501dom.exe"): ~~all works~~ can't import CA but working
  - ✔️IE 5.5 128-bit/2KSP4: ~~all works~~ can't import CA but working
* If you see error that says `The certificate is not trusted because the issuer certificate is unknown. (Error code: sec_error_unknown_issuer)`, install CA root certificate.
* If you see error `Peer's certificate has an invalid signature. (Error code: sec_error_bad_signature)` after reinstall of WebOne, remove from browser the CA root certificate and install it again.

🔗 Release notes: https://github.com/atauenis/webone/blob/master/README-0.16-BETA.md

### v0.16 Beta 2
✔️ Released.
* **[0.16 Beta 2]** 🕒 ✔️ Fix #93. 
  - ✔️ Add configuring lifetime period of CA and sites certificates.
  - ✔️ Add configuring CA certificate name.
  - ✔️ Add check for CA certificate date, time and validness.
  - ✔️ Add configuring hash mode of CA certificate: MD5/SHA1/SHA256.
    - A.k.a. "fixed import of root certificate to Windows NT, 2000, pre-SP3 XP".
* **[0.16 Beta 2]** ✔️ Fixed huge memory leak: https://github.com/atauenis/webone/issues/94
* **[0.16 Beta 2]** ✔️ Revert to single-port mode (8080). Choose HttpServer1 or HttpServer2 by webone.conf ~~(or command line arguments)~~.
  - 📝 Set `UseMsHttpApi=yes` to use old HttpServer1 instead of HttpServer2 if have problems or to compare 0.15 vs 0.16.
* **[0.16 Beta 2]** ✔️ Reverted log messages format to similar to used in v0.15.3. TinyCore Linux build is working again.

🔗 Release notes: https://github.com/atauenis/webone/blob/master/README-0.16-BETA.md

### v0.16 Beta 3
✔️ Released.
* Seems to be enough stable.
* **[0.16 Beta 3]** ✔️ Fixed `Error while loading configuration: String '31.12.2070 23:59 +0' was not recognized as a valid DateTime.` (https://github.com/atauenis/webone/issues/97).
* **[0.16 Beta 3]** ✔️ Fixed `/etc/systemd/system/webone.service` and `/etc/logrotate.d/webone` file mode, now `644`. The bug first appear in version 0.10.x.
* **[0.16 Beta 3]** ✔️ Fixed unwanted `unknown/unknown` Content-Type header [#99].
* **[0.16 Beta 3]** ✔️ Fixed guru meditation `'"utf-8"' is not a supported encoding name.`
* **[0.16 Beta 3]** ✔️ Fixed log entry look for responses without valid `Content-Length` header
* **[0.16 Beta 3]** ✔️ Using latest `yt-dlp` instead of obsolete `youtube-dl`.
* **[0.16 Beta 3]** ✔️ Added automatic build of PAC script, depending on WebOne settings.
* **[0.16 Beta 3]** ✔️ Added support for non-HTTPS protocols over `CONNECT` method. Now it's possible to use IRC (and not only) over WebOne.
* **[0.16 Beta 3]** 🕒 Add support to load site certificates from external files.
* **[0.16 Beta 3]** ✔️ Rename `osx-x64` to `mac-intel`, `osx-arm64` to `mac-m`.

🔗 Release notes: https://github.com/atauenis/webone/blob/master/README-0.16-BETA.md

### v0.16 RC or RTM
* Plans may be shortened if implementing will take too much time.
* **[0.16.0]** 🕒 https://github.com/atauenis/webone/discussions/47
* **[0.16.0]** 🕒 Add redirect for CONNECT method for some domains. This will bring back MSN Messenger to work with Escargot without .exe patch.
* **[0.16.0]** ✔️ Fixed work of links in status page and FTP client in NCSA/Netscape Mosaic 0.7, 0.9.
* **[0.16.0]** ✔️ Fixed work of FTP:// links processing via Netscape Mosaic 0.9.
* **[0.16.0]** ✔️ Added `AllowNonHttpsCONNECT` option which allows enable/disable support for protocols like MSNP, IRC, POP3, SMTP over HTTPS proxy.
* **[0.16.0]** ✔️ Fixed `System.Net.Sockets.TcpListener.TcpListener(int)' is obsolete: '"This method has been deprecated. Please use TcpListener(IPAddress localaddr, int port) instead.` compiler warning.
* **[0.16.0]** 🕒 Add domain name instead of `[SSL]` in log entries.
* **[0.16.?]** Fix IBM OS/2 WebExplorer content type parsing bug. Strip Content-Type header value until semicolon for this browser.
  - Check all versions of WE. May be only first are affected? I'm tested on Warp 3, but not tested on Warp 4.x.
  - Sometimes MS IE 3.0 also understand such HTMLs as "unknown type" files.
* **[0.16.?]** 🕒 Add configuring hash mode of site certificates: MD5/SHA1/SHA256 [#93]. ❔ 
  - May be too difficult to implement. Need community help!
  - `SslSiteCertGenerator` may be replacement for this. But I'm not so skilled with OpenSSL/NSS apps.
* **[0.16.?]** 🕒 Add chunked transfer support. At least for downloads. ❔ 
  - ROVP is using content-length-less stream, and videos are downloading incomplete without well-formatted chunks.
  - Support for processing chunked uploads is not a first order task, only download is important.
  - Also may be difficult.
* **[0.16.0]** 🕒 Fix HTTP/HTTPS-related problems found in Beta 1, Beta 2, Beta 3. If they will be found.
* 🐞 🔍 ⚠️ ⚠️ ⚠️ **Important HttpServer2 & SecureFtpServer tests:** ⚠️ ⚠️ ⚠️ 
* ⚠️ Test file uploading. Check that Webdav or some strange browsers do not use chunks - it's not supported currently. But if chunked transfer for POST is used, it's need to implement it.
  - Firefox 👍, IE 6 👍, Opera 7 👍.
* ⚠️ Test content-length-less downloads. HttpServer2 at this moment don't support managing chunked transfers. ~~But, may be, it's not need?~~ **NEED.**

## TODO (v0.17):
* Add support for de-SSL-ize traffic via CONNECT.
* Add setting code page locales by webone.conf or even by User-Agent string.
* Made hiding internal pages's CSS for browsers by user-agent string. For example, IBM WebExplorer shows it as plain text (unwanted condition).
* Add support for customize status page.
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
* Other protocol support: POP3, SMTP, IMAP, FTP, GOPHER, MSN, ICQ, etc (fantasies :) )