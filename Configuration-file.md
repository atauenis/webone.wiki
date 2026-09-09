Settings of the program are stored in configuration file(s). This article explains how to configure WebOne.

_The article contains information related to WebOne version 0.18.3._

# Common
## Location
* Windows and macOS: by default it is `webone.conf` in program installation directory, and all `*.conf` files in it.
* Linux: by default it is `/etc/webone.conf` and all `*.conf` files in `/etc/webone.conf.d` directory.
* Also you can launch the proxy server as `webone path\filename.ext` to load an other configuration file instead of regular set.

> [!TIP]
> It is better to store your configuration in `/etc/webone.conf.d` directory on Linux or program installation directory on Windows & macOS. Your custom `*.conf` configuration files will override everything from `webone.conf`, while have small size and are easier to maintain. Also these files will not be overwritten by software updates.

> [!IMPORTANT]
> Don't forget to restart WebOne after making any changes to configuration.

## Syntax
The configuration file format is similar to well-known INI format. It is splitted to many sections, which can contain options or lists of values.

Sections are starting with their names (titles), enclosed in square brackets. E.g. `[Server]` or `[Edit:jquery.min.js]`. The configuration may have multiple sections with same name. Last written section have higher priority.

Parameters are looking as `parameter=value`. The values of parameters (or options) can be a text, numbers or Boolean values. Boolean (binary) parameters can be set to 1/0, y/n, yes/no, on/off, enable/disable or true/false.

Lines starting with semicolon (`;`) are ignored, so may be used to store comments.

The file is case sensitive, so be aware on all parameter names and values.

If any parameter is not written in real configuration file or if the file cannot be loaded, default values are used. All lists are empty by default.

Default pre-installed configuration file is containing optimal settings for most of users. Note that some options in it is not strictly default (that's if they wouldn't typed in configuration file at all).

# Proxy server configuration

## [Server] options
The section configures common proxy server settings.

### Local server options
* **Port** - TCP port where the server should be run. Default: **80**. Port can be overriden by starting server as `webone PORT` or `webone PORT CONFIGFILE`.
* **Authenticate** - HTTP Proxy authentication credentials. See [below](https://github.com/atauenis/webone/wiki/Configuration-file/#authenticate-options) for details. Default: **empty** (no authentication).
* **DefaultHostName** - proxy host's name. It may be either `%HostName%` placeholder (will be set to system host name), a DNS name of the server, a real server IP, or a Microsoft Network computer name. This is used in client autoconfig scripts (PAC/WPAD) and for local mode. If the option is not set over default value, WebOne will use server's IP for autoconfig script and system host name for other things. Default: **`%HostName%`**.
* **UseMsHttpApi** - enable legacy traffic processing code. Useful to solve problems with communicating with the proxy if any (but this option will also disable SSL&FTP support) Default: **no**.

### Remote connections options
* **SecurityProtocols** - enables or disables particular security protocols for retrieving content. Set one or few types from [SecurityProtocolType Enum](https://docs.microsoft.com/en-us/dotnet/api/system.net.securityprotocoltype?view=net-6.0). Sometimes can be used as workaround for TLS errors if WebOne can communicate with client, but can't with Internet. Default: **SystemDefault** or `Tls, Tls11, Tls12, Tls13`, depending on OS version and SChannel/OpenSSL settings.
  - ℹ️ For client-to-proxy SSL/TLS connection options, see [SecureProxy](#secureproxy-section) section.
* **ValidateCertificates** - enable or disable TLS certificate validation. May be useful if the server have incorrect date and time or if you need to browse websites with incorrect certificates. Default: **enable**.
* **RemoteHttpVersion** - set version of HTTP(S) protocol, used to communicate with web servers. Format of the option is `xY.Z` where `Y.Z` is HTTP version, and `x` is version policy. The policy can be `=` (use only the specified version), `<` (use the version or earlier) or `>` (use the version or newer). Also `auto` value can be used, which meaning use of HTTP/1.x and prefer HTTP/2 on systems with HTTP/2 support (so no Win7/8 support here). Set to `<3.0` or `=3.0` to enable experimental HTTP/3 QUIC support. Default: **auto**.
* **MultipleHttp2Connections** - make HTTP/2 communication faster by enabling multiple TCP/IP connections to HTTP servers. This violates the protocol, can overload some networks, but speeds up the communication. Default: **disable**.
* **AllowHttpCompression** - allow or disallow compression of HTTP(S) traffic with remote servers. This is a regular part of HTTP protocol in modern days, but sometimes may cause errors. For troubleshooting, you may disallow the HTTP compression. Default: **yes**.
* **UserAgent** - user-agent string which servers will see on attempts to get something via this proxy. Default: **`%Original% WebOne/%WOVer%`**.
* **UpperProxy** - another upper proxy server (if any) or `no` to don't use any upper proxies. If value is not set, system-wide proxy settings will be used. Default: **use system proxy settings**.
  - ℹ️ Setting `UpperProxy=no` may be useful to prevent connection loop in case of running WebOne as local proxy for MSIE 11 (or Chrome, Edge, etc on Windows) and specifying `localhost:8080` proxy in Internet Properties control panel.
* **ConnectionTimeout** - specify timeout for connections to remote servers. Default: **100** sec.

### Internet Archive options
* **SearchInArchive** - allow searching of archived copies of unavailable content via Internet Archive [[Wayback Machine]]. Default: **no**.
* **HideArchiveRedirect** - return archived pages just as they are still live. Default: **no**.
* **ArchiveUrlSuffix** - may be `fw_` to hide archive.org toolbar, `id_` to keep original links or empty to return default archive.org pages. Default: **empty** (no suffix).
* **ShortenArchiveErrors** - because very old browser can't correctly display Archive.org error pages, WebOne can show internal error pages that are friendly to retro browsers. They can be enabled by this parameter. Default: **no**.
* **ArchiveDateLimit** - upper date limit for Archive.org page snapshots (YYYYMMDD). Default: **0** (no limit/current date).

### Traffic editing options
* **OutputEncoding** - encoding (code page) of output content. WebOne can convert text-based content from source encoding to any set in this parameter. This may allow browsing non-English sites on MS-DOS/Unix machines or via non-Unicode-aware browser. Here you may set any code page number, `Windows` (to auto-detect `ANSI` code page for server's locale), `DOS` (to auto-detect `OEM` code page), `EBCDIC` (to auto-detect `IBM` code page) or `Mac` (to auto-detect `Apple` code page for server's locale). Or to do not touch the code page set it to `AsIs`. Default: **AsIs**.
  - ℹ️ [FAQ](https://github.com/atauenis/webone/wiki/Troubleshooting-language-support) about content encodings.

### Program options
* **TemporaryDirectory** - folder where WebOne should store temporary files (e.g. used by format converters, etc). It may be set to default system temporary directory by using `%TEMP%` or `$TEMP` mask. Default: **current directory**.
* **LogFile** - path to file which should contain log of operations through the proxy. Default: **no log file**. LogFile can be overriden by starting server as `webone --log LOGFILENAME` or `webone --log no`.
* **AppendLogFile** - similar to LogFile, but the log file will be appended rather than erased on start time. Default: **no log file**.
* **HideClientErrors** - hide any client's errors in WebOne log. If browser rejects packages from proxy (if user has clicked "Stop" button, closed the tab, the browser doesn't like format of the file, etc) WebOne begins to be sad. Because empty tears are not need to be logged, they may be ignored by this parameter. Default: **no** (errors will be shown).
* **ContentDirectory** - path to directory where all internal pages (error, status, ROVP) are stored, as well as CSS/JS/GIF/PNG content. Default: **`/html`**.
* **DisplayStatusPage** - configures content of proxy server status page (http://localhost:port/). It can be a `short` status page, `full` (with some debug information), or the page should `no` have content (to disable the status page). Also you may specify any other HTML file from Content Directory. Default: **full**.
* **PageStyleHtml** - style of internal pages (HTML 3.2, not CSS). This allows set custom colors for internal pages (text/bgcolor/link/vlink/alink="#RRGGBB") even in browsers without CSS support. Default: **empty**. See [[note|Configuration file#removed-sections]].
* **EnableWebFtp** - enable built-in [FTP client](https://github.com/atauenis/webone/wiki/Using-with-FTP-servers). Default: **enable**.
* **EnableManualConverting** - enable or disable the http://proxy:port/!convert/ utility page. This option does not affects work of converters run from Edit Sets. Consider disable it for security purposes. Default: **enable**.

## [HostNames] list
List of alternate server host names. If WebOne is running on a public VPS or via NAT with port forwarding, enter here all its public names, like `mydomain.com`, `140.82.121.4`, `vps-140821214.panel.hosting.net.za`. By default, this list contains only `DefaultHostName`, all local IPs, `127.0.0.1`, `[::1]` and `localhost`.

> [!NOTE]
> If you're running WebOne on non-public server or have no compatibility/performance issues, you don't need to use this section.

## [PAC] section
The [[Proxy Automatic Configuration]] script, used by clients to set proxy configuration. This is the file, which can be requested by http://proxyhost:port/auto.pac URL.

:information_source: **See full article about the [[PAC/WPAD|Proxy Automatic Configuration]] scripts.**

## [Http10Only] section
Some antique browsers does not support HTTP 1.1 replies, and thus incorrectly interpreting complex content type information (`text/html; charset=windows-1252`), sent by modern servers. Add parts of User Agent strings of such browsers in the list. Browsers listed in this section will receive HTTP 0.9/1.0-style content type strings (e.g. `text/html`). By default the list is empty, and default webone.conf contains IBM WebExplorer (part of IBM Internet Connection for OS/2 Warp) User Agent string.

## [PageStyleCss] section
This section defines style sheet for all internal pages. This is similar to `PageStyleHtml` option, but intended for browsers with CSS support. These styles are not applied to Internet pages, and only used on WebOne internal error, status and information pages. By default it is empty (no CSS styles at all), but webone.conf contains some light style.

See [[note|Configuration file#removed-sections]].

# HTTP traffic processing configuration

## [ForceHttps] list
WebOne can automatically convert HTTP traffic to HTTPS. But some sites have incorrect redirection from old HTTP to new and secure HTTPS. The example is phantom.sannata.org where (on January, 2021) still used a Meta-Refresh tag to redirect clients which is not a good practice. Those sites (domain names) should be added to the ForceHttps list. It's some looking like [[HSTS]] list in modern browsers so it also can be used for security purposes.

Note that all sites with automatic HTTP->HTTPS security upgrades are adding to memory-stored version of this list until close of WebOne. So you don't need to add here all sites that are want to browse, except for security paranoia purposes.

## [ForceUtf8] list
If you're using code page conversion you might encounter lost of non-English characters on some sites or pages. This is caused by incorrect detection of source encoding, WebOne thinks that the page in encoded in Windows CP however it's really a UTF-8 page. Regular expression masks of URLs of such content can be added to this list to force downloading content as UTF-8 and solve conversion problems.

## [TextTypes] list
WebOne applies edits only to text-based content, binary files are transferring as is. This section contains list of MIME types (or parts of types) that are corresponding to content which should be edited. By default it's **"text/", "javascript"** (means text/* and *javascript).

## [Edit:] sections
All changes to WWW traffic, doing by the proxy, are stored in [[Sets of edits]]. They describe edits applied to HTTP headers, requests, responses, page bodies and file contents. Edit Sets replaced old [FixableURL], [FixableType] and [ContentPatch] sections known from WebOne 0.3.x-0.9.x. 

The Set can contain detection rules (determining when the Set should be used) and edition rules (what should be edited to make the web site usable in particular browser).

:information_source: **See full article about the [[Sets of edits]].**

## [Edit] sections
See above.

## [Converters] list
White list of file format converters that can be used inside WebOne as a equivalent to online converter(s). The converters are local executable files (on Windows - EXE, COM, BAT, CMD and such) that can get 2-4 arguments. Converter entry should contain converter executable file name and masks for all arguments (see below). The default converter is ImageMagick's `convert`, running as `convert %SRC% %ARG1% %DEST% %ARG2%` (`convert.exe SOURCE.EXT -ARGUMENT1 VALUE1 DESTINATION.EXT -ARGUMENT2 VALUE2`).

The converter entry can contain following masks:
* **%SRC%** - source file name
* **%ARG1%** - first argument(s)
* **%DEST%** - destination file name
* or **%DESTEXT%** - destination file extension
* **%ARG2%** - second argument(s)
* **%SRCURL%** - source file's URL

If the converter does not know argument by **%DEST%** mask, WebOne thinks that it gives result to STDOUT. E.g. ImageMagick can return _source.ext_ picture converted to _GIF_ format through STDOUT when called as `magick source.ext gif:-`. This is faster that traditional temporary file for conversion result, especially on large files and for video streams. Similar is for **%SRC%** mask, skipping of it meaning that the converter want to get input data via STDIN stream.

If the converter have **%SRCURL%** mask instead of **%SRC%** WebOne will not download the source file, thinking that the converter will download itself. It is useful in some cases like using of Youtube-dl.

All in-proxy converters can be accessed via special Edit rules (AddConvert+AddConvertDest+AddConvertArg1+etc) or through URLs (they was used in [FixableType] sections before introduction of Sets of edits):
* `http://proxyhost/!convert/?url=source url&dest=destination extension&type=destination mime type&util=converter.exe`
* or `http://proxyhost/!convert/?url=source url&dest=destination extension&type=destination mime type`
* or `http://proxyhost/!convert/?src=source local file&dest=...`
* or `...&arg=-ARGUMENT1%20VALUE1&arg2=-ARGUMENT2%20VALUE2`

By default the `dest="xbm"`, `type="image/xbitmap"` and `util="convert"`. This meaning that a short call like `http://proxyhost/!convert/?url=source url` will produce a X Bitmap file by ImageMagick.

Because any converter is an application, to be used in WebOne it must be listed in the [Converters] list for security purposes. Unlisted (disallowed) applications will not run at all.


## [Translit] section
Some browsers cannot display anything other than English letters (Code Page 437 or something). To add ability to display non-English content in such browsers, WebOne can change (transliterate) non-English letters to their equivalents from Latin alphabet. E.g. Cyrillic "Д" to Latin "D" or Greek "Σ" to Latin "S".

Transliteration rule should contain original letter on left, then a "=" character, and then the latin letter (or letters) on the right. E.g. "Д=D". Note that the section is case sensitive, so д/Д and d/D are different letters.

To solve problems with encodings, the configuration file should be saved in UTF-8 encoding and have `OutputEncoding` option set to anything other than `AsIs`.

To enable transliteration, add an Edit set with `AddTranslit=yes` editing rule.

## [ActiveXGallery] section
This section configures WebOne's emulation of [[Microsoft Internet Component Download]] Object Store server. It contains three types of options:

* **`ActiveXGalleryEmulation`** - enable Microsoft ICD Object Store server emulation. Default: **`yes`**.
* **Object Store URLs** - WebOne proxy will handle requests to these URLs via self. Default: **empty**.
* **Object IDs and their files** - database of objects which can be supplied via ICD. Default: **empty**.

:information_source: **[See more](https://github.com/atauenis/webone/wiki/Microsoft-Internet-Component-Download#webone-implementation-of-internet-components-download-service) in full article about the WebOne implementation of Internet Components Download service.**

# User access management

## [Authenticate] options
To make the proxy be protected from unwanted users, you may use HTTP Proxy Authentication. It is a good thing if the Proxy Server is accessible from Internet (have a "white" IP or similar reason). Every unprotected proxy can be used by bad guys to do something bad.

In simple case, write HTTP Proxy authentication credentials in the `[Authenticate]` section. WebOne is using _basic_ authentication with `login:password` pair. Multiple user accounts are supported. For shortness, you may use `Authenticate=login:password` setting in `[Server]` section too. It will be equivalent.

To configure username request window (shown by browser), the section also may contain options:
* **AuthenticateMessage** - message, shown in error page if user don't want to enter credentials (e.g. clicked "Cancel" button). Default: **`Hello! This Web 2.0-to-1.0 proxy server is private. Please reload this page and enter your credentials in browser's pop-up window.`**.
* **AuthenticateRealm** - authentication realm, which is used by Web browser to save credentials in password manager. Default: **`WebOne`**.
* **OpenForLocalIPs** - do not ask for login/password if client is from same LAN as the Proxy. Default: **`no`** (will ask credentials always).

Example:
```INI
[Authenticate]
AuthenticateMessage=To get user name, ask administrator by sanya@example.com or call +7-977-123-45-67.
AuthenticateRealm=PC Museum
sanya:qwerty
elonmusk:lada2101
billgates:12345
stevejobs:54321
adabyron:mysuperstrongpassword
```

> [!WARNING]
> If your log file contains a large amount of unknown user connections, adding password protection will prevent banning of your IP on popular sites and unwanted talks with Internet Service Provider support.

> [!NOTE]
> Some browsers don't well support password-protected proxies.

## [IpBanList] section
To deny some clients access to the proxy server, enter their IPs in `[IpBanList]` section. This might be useful against hacker attacks to your proxy.

## [UrlBlackList] section
If you don't want to allow access to some web sites via proxy, enter parts of their URLs in this section.

## [UrlWhiteList] section
If you want to limit access through proxy only to particular web sites, enter parts of allowed URLs in this section. Note that all other addresses will be not available to clients through the proxy.

## [IpWhiteList] section
To limit access to the proxy only for clients with particular IP addresses, enter them here. All other clients will no able to use proxy. This feature is intended for private proxies running on public servers (with "white" IP).

# HTTPS/SSL proxy and non-HTTP protocols support
According to [RFC9110, §9.3.6](https://httpwg.org/specs/rfc9110.html#rfc.section.9.3.6), HTTPS proxies are using HTTP 1.1 protocol only for initial connection establishing (the `CONNECT` method). Then the proxy is working as agent which is keeping a low-level TCP tunnel between the client and the server. As result any HTTPS proxy, such as WebOne, can transfer any TCP/IP based protocol, not limiting to HTTP/HTTPS. The traffic encryption used in HTTPS and other SSL/TLS-based protocols are identical. And some other protocols, compatible with HTTPS proxies, are not using encryption at all. WebOne is processing all "secure" protocols and downgrading used encryption algorithms.

> [!IMPORTANT]
> You may set SSL options in this section, but some of they are rely on your server OS and its tweaks.
> 
> :information_source: **See full article about the [[HTTPS and SSL]].**

## [SecureProxy] section
This section configures work of HTTPS/SSL Proxy Server.

### Root Certificate options
* **SslCertificate** - path to CA certificate file. Default: **`ssl.crt`**.
* **SslPrivateKey** - path to CA certificate private key file. Default: **`ssl.key`**.
* **SslRootValidAfter** - begin of life period of CA Certificate. Default: **1970-01-01 00:00:00+0**.
* **SslRootValidBefore** - end of life period of CA Certificate. Default: **2070-12-31 23:59:00+0**.
* **SslRootSubject** - subject string of CA certificate. Default: **`CN=WebOne Certificate Authority %number%,OU=This is not really secure connection,O=MITM Proxy,C=SU`**.

All CA Certificate options from the section are used only when generating new `.crt` and `.key` files. It's not possible to alter/update existing CA certificate without its delete and then re-creation. [How to rebuild them](https://github.com/atauenis/webone/wiki/Command-line-arguments#rebuild-root-certificate).

### Site certificates options
* **SslCertVaildBeforeNow** - begin of life period of sites certificates (relative to today). Default: **-7 days**.
* **SslCertVaildAfterNow** - end of life period of sites certificates (relative to today): **+7 days**.
* **SslSiteCerts** - path to site certificate files (if use external generator). Default: **blank, unused**.
* **SslSiteCertGenerator** - external utility which will generate site certificates and private keys. Default: **blank, unused**.

### HTTPS & SSL proxy options
* **SslEnable** - enable HTTPS proxy. Default: **yes**.
* **SslHashAlgorithm** - signature algorithm for CA certificate (MD5, SHA1 are ok for old browsers; SHA256, SHA384, SHA512 for modern). Default: **`SHA1`**. Your server OS must support specified algorithm. Some systems supporting only SHA2-based only.
* **SslProtocols** - versions of SSL/TLS protocols used to communicate with clients ([syntax](https://learn.microsoft.com/en-us/dotnet/api/system.security.authentication.sslprotocols?view=net-6.0)). Default: **`0` (let OS choice)**.
* **SslCipherSuites** - full list of SSL/TLS cipher suites used to communicate with clients ([syntax](https://learn.microsoft.com/en-us/dotnet/api/system.net.security.tlsciphersuite?view=net-6.0)). Available [only](https://learn.microsoft.com/en-us/dotnet/api/system.net.security.ciphersuitespolicy.-ctor?view=net-6.0#exceptions) if you're using Linux systems with OpenSSL 1.1.1 or higher or macOS, and rely on OpenSSL library compile-time configuration. Default: **empty (use OpenSSL run-time configuration)**. On Windows, the proxy is using system configuration only.
* **AllowNonHttpsCONNECT** - allow use HTTPS proxy tunnel (`CONNECT` method) with non-HTTPS protocols. Default: **yes**.

> [!TIP]
> If you want to use HTTPS on clients with incorrect date and time, set `SslRootValidAfter` to the earlier than client's system date, and ensure that `SslCertVaildBeforeNow` is enough (say, 10000 days or more). Note that some Web browsers are not Y2K38 compliant.
> Default `webone.conf` is configured for valid dates and times.

## [NonHttpSslServers] section
By default, WebOne is working with all remote servers on Port 443 as with HTTPS servers, and with all other as insecure plain-text servers (like Telnet, IRC, etc). To enable SSL processing with servers running on other ports (like IRCS running on port 6697), add them onto the list.

This section is working only if `AllowNonHttpsCONNECT` SecureProxy option is set to `true`.

## [NonHttpSslDecrypt] section
Some client software, such as mIRC 6.x, can use HTTP proxies for their own protocols (using `CONNECT` method). In most cases these protocols are exists in plain-text and TLS-encrypted versions, for example: IRC and IRCS. To allow decrypting, say, IRCS to IRC when connecting through WebOne, register such servers in this section. Example: `irc.libera.chat:6667=irc.libera.chat:6697` will accept connections to `irc.libera.chat:6667` (plain IRC) and establish a tunnel to `irc.libera.chat:6697` (IRC+TLS) with total remove of encryption. So legacy mIRC 6.x will appear as "secure" client for IRCS server.

This section is working only if `AllowNonHttpsCONNECT` SecureProxy option is set to `true`.

## [NonHttpConnectRedirect] sections
This is a single Edit set which is working with non-HTTP protocols. WebOne can redirect connection from a one non-HTTP server to other.

This section is working only if `AllowNonHttpsCONNECT` SecureProxy option is set to `true`.

## [ConnectPassThrough] section
To bypass any traffic altering when using `CONNECT` HTTP method (enable true proxying for it), add such servers in the list. See [Issue #183](https://github.com/atauenis/webone/issues/183) for details.

# Online video converting

## [WebVideoOptions] section
This section configures online video downloading feature of WebOne. Some options configures the proxy server, and some are for third-party applications used as video downloader (Youtube-DL or YT-DLP) and converter (FFmpeg).

### Enable
Set `Enable=yes` to enable video player, downloader and converter. Or set to `Enable=no` to disable this. May be useful on slow systems to reduce CPU/RAM/LAN load.

> [!IMPORTANT]
> If the option is not defined in configuration, converting will be disabled. However, the default `webone.conf` is set up to enable video converting.

### YouTubeDlApp, FFmpegApp
Paths to the specified programs. You may use `youtube-dl` instead of `yt-dlp`, and `avconv` instead of `ffmpeg`.

### format
_YT-DLP parameter._ Resolution of video, which will be obtained by the downloader program. By default it's `best` but can be reduced if your network is slow.

### merge-output-format
_YT-DLP parameter._ Because YouTube uses DASH format with separate picture and sound files, it is not easy to transfer film contents to converter or client. So to solve this, the downloader program should merge picture and sound streams to a single file. This option sets the container used as input stream for FFmpeg.

### f
_FFmpeg parameter._ Container for audio&video content, which will be used to serve the client. By default it's `mpegts` (MPEG Transport Stream).

### vcodec, acodec
_FFmpeg parameters._ Codecs, used for video (`vcodec`) and audio (`acodec`) in the container file. You may choose any codecs, supported by FFmpeg, or keep default value (`copy` - use YouTube's default codecs).

### Other YT-DLP and FFmpeg parameters
You may specify many other options for these programs, according to their documentation. Also all parameters (except `Enable`, `YouTubeDlApp`, `FFmpegApp`) can be overridden by client when he/she set them in [Retro Online Video Player](https://github.com/atauenis/webone/wiki/YouTube-playback) GUI.

Note that errors will be displayed only if the WebOne is started in a Terminal window, and only in it. Some YT-DLP errors are redirected to HTTP program as HTML (and gets saved to WebOne log), but not all. And any FFmpeg error will produce a 0 byte long file.

Any warnings and info messages produced by YT-DLP or FFmpeg are displaying only in Terminal window, and not saving or redirecting anywhere.

**ℹ️ Short set of cheat sheets below:**
* [yt-dlp.txt](https://github.com/atauenis/webone/blob/master/Win32-full/yt-dlp.txt) - YouTube downloader parameters.
* [ffhelp.txt](https://github.com/atauenis/webone/blob/master/Win32-full/ffhelp.txt) - common FFmpeg help.
* [ffformats.txt](https://github.com/atauenis/webone/blob/master/Win32-full/ffformats.txt) - containers.
* [ffencoders.txt](https://github.com/atauenis/webone/blob/master/Win32-full/ffencoders.txt) - audio/video codecs with encoding support.

# Web-FTP client
Some options of [built-in FTP client](https://github.com/atauenis/webone/wiki/Using-with-FTP-servers) can be configured. How to disable or re-enable it, see [above](https://github.com/atauenis/webone/wiki/Configuration-file/#server-options).

### [MimeTypes] list
Some files from FTP servers can be previewed in browser instead of full download. To use such feature, there must be a MIME Content-Type associated with file extension. And if the browser knows the specified Content-Type, it will display the file in window. The example is TXT, HTML files, JPG/PNG graphics. And in MS Internet Explorer also MS Office documents.

The list items are stored in `extension=content/type` format. E.g. `htm=text/html`, `txt=text/plain` or `doc=application/msword`.

This section also is used for content from `ContentDirectory` (so, if you want to put a specific file to it and it should return as something smarter than `application/octet-stream`, enter its MIME Content-Type here).

# Removed sections
All of them were used in early versions of WebOne. Since v0.10.0 they became obsolete (but support was kept for compatibility purposes), and in v0.11+ their support was removed. All of these sections can be rewritten to new-style [[Sets of edits]] and they will work exactly as intended.

> [!IMPORTANT]
> WebOne 0.18.3 is last version to have partial support for `PageStyleHtml` and `PageStyleCss`. These options are overridden by HTML files in content directory, and really not used by WebOne. The next version, 0.19, will not support these options. To apply own style in both v0.18.x and v0.19.x, edit HTML and CSS files in `/etc/webone.conf.d/html/`.

### [FixableURL:] sections
:x: **Support removed.** To replace some resources that are not need to be delivered to the "elderly" browser WebOne can make HTTP-302 redirections to other resources that are better in this case. Examples of such redirections ~are~ was included in default webone.conf file.

The section header should contain regular expression mask for detection of "unwanted" URL. Be careful here and don't forget to add string begin and string end anchors.

* **ValidMask** - to simplify RegExp masks after entering the section the URL checks again to contain second RegExp from this parameter. If the URL containing something from it, any processing stops and no redirections occur.
* **Redirect** - the redirection destination address. May contain [masks](Sets-of-edits#available-masks).
* **Internal** - the redirection can be hidden from browser. Enable internal redirectons to solve problems if any.

Upgrade to:
```INI
[Edit:ex title]
IgnoreUrl=ex ValidMask
AddRedirect=ex Redirect (only when no ex Internal)
AddInternalRedirect=ex Redirect (only when ex Internal=yes)
```

### [ContentPatch:] lists
:x: **Support removed.** Some text-based stuff in traffic can be edited like "Find and replace" feature of most popular text editors. This section is analog of that feature. It can edit (or "apply patches") anything in files of types listed in TextTypes list. This may be useful for patching modern JavaScript code for running in Netscape 3 or to fix Microsoft CDF files.

The section name containing Regular Expression mask and capture groups used to find blocks that should be edited.

* **Replace** - replacement mask. Use multiple RegExp capture groups to make complex [[content patches]].
* **IfURL** - apply the patch only to content with specified URL (RegExp mask). Default: **`.*`** (all pages)
* **IfType** - apply the patch only to content with specified MIME content type (RegExp mask). Default: **`.*`** (all text types)

Tip: Use RegExp debuggers to create excellent masks and shorten time of Content Patch developing. I'm recommending [RegExr](https://regexr.com/) ([Flash](http://www.regexr.com/v1/WWWRegExr.swf)) and [Regular Expressions 101](https://regex101.com/).

Upgrade to:
```INI
[Edit]
OnUrl=ex IfURL
OnContentType=ex IfType
AddFind=ex section title
AddReplace=ex Replace
```

### [FixableType:] lists
:x: **Support removed.** List of online file format converters that can be used with WebOne. They may be used, for example, to convert WebP graphics to GIF. The proxy server will redirect client on any attempt to download a file with MIME type from name of the section.

* **IfUrl** - RegExp mask of URLs where the rule should be used.
* **NotUrl** - RegExp mask of URLs wherу the rule should **not** be used.
* **Redirect** - URL of a online converter which should make the conversion. May contain [masks](Sets-of-edits#available-masks).

Upgrade to:
```INI
; identical to [FixableType:] feel, but can break CAPTCHAs:
[Edit]
OnContentType=ex section title
IgnoreUrl=ex NotUrl
AddRedirect=ex Redirect

; better way:
[Edit]
OnContentType=ex section title
IgnoreUrl=ex NotUrl
AddConvert=convert
AddConvertDest=gif
AddResponseHeader=Content-Type: image/gif
;conversion options may differ depending on task
```

### [InternalRedirectOn] list
:x: **Support removed.** WebOne before version 0.7.0 has differently processed HTTP 302 redirections. Instead of returning the code to client, v0.6.x and earlier versions of proxy interprets it inside and returns target page. In v0.7.0 this behavior was changed to correct, standard-compliant. But some sites worked better if the 302 redirection is interpreted inside proxy, not by client. This was caused by some bugs in v0.7.0, fixed few versions later. But for first time there was a feature to bring back old behavior for particular sites. Now this is not actual. Support for this lists was removed in WebOne v0.12.2.


# Cascaded file loading
## [Include:] pseudo-section
To include contents from another configuration file or a directory, add `[Include:somepath/*.conf]`, `[Include:%CUSTOMCONFIGDIR%\*.conf]`, or `[Include:mysuperconfig.txt]` directive to the configuration file. By default this is used by WebOne to load all *.conf files from special directories (listed above).

You may use environment variables as part of path.

***

> [!TIP]
> See comments in default configuration file for notes about bugs in the current version and recent changes.

***

# Change log:
* [0.18.3](https://github.com/atauenis/webone/compare/v0.18.3...v0.18.2#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.18.2](https://github.com/atauenis/webone/compare/v0.18.2...v0.18.1#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.18.1](https://github.com/atauenis/webone/compare/v0.18.1...v0.18.0#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.18.0](https://github.com/atauenis/webone/compare/v0.18.0...v0.17.6#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
* [0.17.6](https://github.com/atauenis/webone/compare/v0.17.6...v0.17.5#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.17.5](https://github.com/atauenis/webone/compare/v0.17.5...v0.17.4#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.17.4](https://github.com/atauenis/webone/compare/v0.17.4...v0.17.3#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.17.3](https://github.com/atauenis/webone/compare/v0.17.3...v0.17.2#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.17.2](https://github.com/atauenis/webone/compare/v0.17.2...v0.17.1#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.17.1](https://github.com/atauenis/webone/compare/v0.17.1...v0.17.0#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.17.0](https://github.com/atauenis/webone/compare/v0.17.0...v0.16.3#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
* [0.16.3](https://github.com/atauenis/webone/compare/v0.16.3...v0.16.2#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.16.2](https://github.com/atauenis/webone/compare/v0.16.2...v0.16.1#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.16.1](https://github.com/atauenis/webone/compare/v0.16.1...v0.16.0#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.16.0](https://github.com/atauenis/webone/compare/v0.16.0...v0.15.3#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
* [0.15.3](https://github.com/atauenis/webone/compare/v0.15.2...v0.15.3#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.15.2](https://github.com/atauenis/webone/compare/v0.15.1...v0.15.2#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) [0.15.1](https://github.com/atauenis/webone/compare/v0.15.0...v0.15.1#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.15.0](https://github.com/atauenis/webone/compare/v0.14.0...v0.15.0#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
* [0.14.0](https://github.com/atauenis/webone/compare/v0.13.0...v0.14.0#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
* [0.13.0](https://github.com/atauenis/webone/compare/v0.12.3...v0.13.0#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
* [0.12.3](https://github.com/atauenis/webone/compare/v0.12.2...v0.12.1#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.12.2](https://github.com/atauenis/webone/compare/v0.12.1...v0.12.2#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.12.1](https://github.com/atauenis/webone/compare/v0.12.0...v0.12.1#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.12.0](https://github.com/atauenis/webone/compare/v0.11.3...v0.12.0#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) 
* [0.11.3](https://github.com/atauenis/webone/compare/v0.11.2...v0.11.3#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.11.2](https://github.com/atauenis/webone/compare/v0.11.1...v0.11.2#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.11.1](https://github.com/atauenis/webone/compare/v0.11.0...v0.11.1#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.11.0](https://github.com/atauenis/webone/compare/v0.10.7...v0.11.0#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) 
* [0.10.7](https://github.com/atauenis/webone/compare/v0.10.6...v0.10.7#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.10.6](https://github.com/atauenis/webone/compare/v0.10.5...v0.10.6#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.10.5](https://github.com/atauenis/webone/compare/v0.10.4...v0.10.5#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.10.4](https://github.com/atauenis/webone/compare/v0.10.3...v0.10.4#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.10.3](https://github.com/atauenis/webone/compare/v0.10.2...v0.10.3#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.10.2](https://github.com/atauenis/webone/compare/v0.10.1...v0.10.2#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.10.1](https://github.com/atauenis/webone/compare/v0.10.0...v0.10.1#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4)
[0.10.0](https://github.com/atauenis/webone/compare/v0.9.3...v0.10.0#diff-59bdc49119303bac17d0d9a54aa87362acca720549d69b93fa0a0c8391564ed4) .