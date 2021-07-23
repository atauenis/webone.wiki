List of host software, client browsers and sites that are tested with WebOne.

# Server software
WebOne is designed to work in Microsoft .NET Core Runtime v3.1. So it is compatible with [all systems](https://github.com/dotnet/core/blob/master/release-notes/3.1/3.1-supported-os.md) which can run the Runtime. Note that it is using system network stack to connect to web sites, and rely on all updates for it.

The recommended platforms for WebOne are Windows 10 2004 and Ubuntu 20.04 LTS.

## Known issues

* Kaspersky Anti-Virus - sometimes can hardly slow down operation of Proxy due to traffic scan. If clients are losing images or some pages (due to time outs), disable HTTPS traffic scan.
* Windows Defender Firewall - need to open inbound port to allow access from other PCs. Not need to use with browsers on localhost.
* Apache, IIS, Nginx (any version) - make sure that Web server and WebOne Proxy server are working on different ports.
* MS Virtual PC - set real LAN card as Adapter 1 in Networking settings of virtual machine to access WebOne on host PC from guest.
* Oracle VirtualBox - set Network Bridge in network settings of VM to access WebOne on host PC from guest.
* Linux - don't like running as systemd dynamic user without setting $HOME variable. There is a workaround in WebOne deb/rpm packages.
* HFS (HTTP File Server) - sometimes may conflict with WebOne due to unknown [bug](https://github.com/atauenis/webone/issues/32). Solution: upgrade to latest build of Windows 10.

## Tested server OSes

* :heavy_check_mark: Windows 7 SP1 with updates, Windows 8.1 with updates, Windows Server 2012 R2 with updates.
* :heavy_check_mark: Windows 10: 1507, 1607, 2004, 20H2, 21H1, Windows 11 10.0.22000.
* :heavy_check_mark: Ubuntu 18.04, Ubuntu 20.04, Debian 10, Debian 11 (January 2021).
* :heavy_check_mark: macOS 10.14.6.

* :green_circle: Raspbian 10 (community-reported).
* :green_circle: macOS 10.15.7 (community-reported).

* :white_check_mark: Windows 7 SP1 without updates (fresh install), Windows 8.1 without updates.

* :x: Windows XP SP3, Windows Vista SP2, Windows Server 2008 SP2 with all non-ESU updates (v6.0.6003 from January 2020).
* :x: MacOS X 10.7, 10.8.

_Legend:_
_**Green** - working. **White** - runs, but have some problems. **Red** - does not work at all._

# Tested browsers

All browsers that support HTTP Proxy servers can be used with WebOne. Known problems and workarounds are below:

|Browser|Version|Score|Notes
|---|---|---|---|
|MS IE|1.5|Good|No FTP, Gopher; Don't know proxy authentication|
|MS IE|2.0|Good|No FTP, Gopher|
|MS IE|3.0|Perfect||
|MS IE|4.0|Good||
|MS IE|4.0 SP2|Perfect||
|MS IE|5.x|Perfect|Write in `%windir%/system32/drivers/etc/hosts` file `192.168.x.y wpad` line to enable automatic detection of proxy in IE 5+.|
|MS IE|6.0|Perfect|--//--|
|MS IE|6.0 SP1|Perfect|--//--|
|MS IE|6.0 SV1|Perfect|--//--|
|MS IE|8.0|Perfect|--//--|
|Win98 WebFolders|IE 5.00|Perfect|Office 2000's "Web Folders" have no problems|
|Win2k WebFolders|IE 5.01 SP4|Perfect||
|WinXP WebFolders|IE 6.0 RTM|Perfect||
|Opera|3.51|Good|Requires transliteration on Russian pages & WinNT 3.51|
|Opera|11.64|Perfect|
|Opera|12.02|Perfect|
|Opera|12.18|Usable|User must turn off HSTS after installing Opera because it's not fully disableable|
|Opera|9.64|Good|FTP, Gopher servers are not accessible|
|Netscape|3.04 Gold|Perfect|Working without problems|
|Netscape|4.75|Good|Sometimes loses connection (may be a VM or firewall bug)|
|Mozilla|0.9.9|Perfect||
|Mozilla|1.0|Perfect||
|Mozilla|1.7|Perfect||
|Firefox|1.5|Perfect||
|Firefox|2.0.0.20|Perfect||
|Firefox|3.0.18|Perfect|Use [these](http://ipic.su/img/img7/fs/FirefoxConfig.1565296996.png) settings|
|Firefox|3.6.0-yandex|Perfect||
|Firefox|3.6.28|Perfect|Can play videos via VLC + Viewtube-Webone userscript|
|Firefox CE|3.6.28 20171107|Perfect||
|K-Meleon|75.1|Perfect|Most of sites are opening & working|
|Galeon|1.2.0|Perfect||
|Google Chrome|79|Tested|Can play videos via HTML5 + Viewtube-Webone userscript|
|Android Browser|2.3.5|Good|Acid3 95/100 without proxy, 93/100 through proxy|
|Android OS|2.3.5|Good|If proxy is password-protected, first enter login&password in Internet app, then all software will work over WebOne|
|Telnet|Any|Good||
|DOSLynx|0.43b|Good|Have troubles with displaying CP866 and CP1251 content. Use transliteration or a custom build of DOSLynx.|
|Amiga IBrowse|2.4|Bad|Cannot work with image converting: [bug #13](https://github.com/atauenis/webone/issues/13) (marcoslm)|
|palmOne Web Pro|3.5|Perfect|(Palmovod @ phantom.sannata.org)|
|Blazer|4.3|Perfect|(Palmovod @ phantom.sannata.org)|
|Netfront|3.0|Perfect|(Palmovod @ phantom.sannata.org)|
|Netfront|3.5|Perfect|(Palmovod @ phantom.sannata.org)|
|WinMosaic|0.6|Bad|Don't support proxies|
|Highwire|?|Some|Work only in local mode. (Robv @ atari-forum.com)|
|MSN Messenger|Any|Bad|Don't work over HTTP gateway to Escargot, but can work with direct MSNP connection to it.|

The list does not include well-known limitations of browsers.


# Website compatibility

Notes about known issues on opening some websites via WebOne.

Name|URL|Browser|WebOne version|Notes|
|---|---|---|---|---|
|Yandex Maps|http://maps.ya.ru|K-Meleon 75.1|0.10.2|Static page, gray canvas instead of map tiles. Anything doesn't work: `Cross-Origin Request Blocked: The Same Origin Policy disallows reading the remote resource at http://yastatic.net/react/16.8.3/react-with-dom.min.js. This can be fixed by moving the resource to the same domain or enabling CORS.`. These errors are for all JSes of Yandex services.|
|Insane Pictures|http://ipic.su|Any|0.9.0|Refuses image uploading. **Fixed in 0.9.1.**|
|Old-DOS|http://old-dos.ru|IE 3|0.9.0|Can't download archives (TrustFailure). **Fixed in 0.9.1.**|
|VKontakte|http://m.vk.com|Any|0.11.0|Cannot log in, server refuses valid username/passwords. `Login failed. Please make sure that you've entered your login and password correctly.`|
|VKontakte|http://m.vk.com|FF 1.0-3.6|0.10.5|Endless reload if **JS is enabled**.|
|Google Maps|http://maps.google.com:443|Any|Any|Need this rule to open: `[FixableURL::443] Redirect=%UrlNoPort% Internal=yes`. Otherwise WebOne will try to connect to Google's only available 443rd port w/o SSL.|
|Polygon of ghosts|http://www.phantom.sannata.org|Netscape 4.75|Any|Domain must be listed in [ForceHttps] section or `<META HTTP-EQUIV=REFRESH CONTENT="0; URL=https://www.phantom.sannata.org/">` will cause endless reloading from cache and freeze.|
|Polygon of ghosts|http://www.phantom.sannata.org|Any|Any|Win7 server must have updates (at least KB2992611).|
|The Drudge Report 2020| http://www.drudgereport.com|IE 3/Netscape 3|Any|Set `UserAgent=Mozilla/4.75 [en] (Windows NT 5.0; U)` to get away `error 1010` message.|
|VOGONS|http://www.vogons.org/|Any|0.10.2|(2020) Need to remove `vogons.org` from ForceHttps list in webone.conf. **Fixed in 0.10.3.**|
|VOGONS|http://www.vogons.org/|Any|0.10.5|(2021) Need to remove `vogons.org` from webone.conf at all. **Fixed in 0.10.6pre.**|
|VOGONS|http://www.vogons.org/|K-Meleon 75.1|0.10.2|No styles. **Fixed in v0.10.5.**|
|VOGONS|http://www.vogons.org/|Any|0.11.0|Can't log in.|
|YouTube|http://www.youtube.com/watch?v=...|K-Meleon 75.1|0.10.2|No video playback: `Error: Untrusted URL: https://somedomain.googlevideo.com/videoplayback?......`|
|GitHub|http://github.com/|Chrome 88|0.10.5|Cannot log in in local mode ("What‽ Your browser did something unexpected. Please contact us if the problem persists."). Probably, GitHub detecting that there is a proxy or bot.|
|phpBB 3.3 forums|e.g. http://atari-forum.com/|Any|0.10.5|Can't log in in local mode|
|IPv6 sites|e.g. http://6.ifconfig.pro/|Any|0.10.6|Operating correctly|
|IPv6 sites by IP|e.g. http://[2604:180:f1::92]/|Any|0.10.6|Returning `Bad Request (Invalid url: http://[2604:8088/)`|