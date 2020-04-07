List of host software, browsers and sites that are tested with WebOne.

# Server operating systems
WebOne is designed to work in Microsoft .NET Framework v4.6 or newer. Also it can be started on .NET Framework 4.0/4.5.x and all recent Mono (`mono-complete`) versions too, but any .NET versions before 4.6.0 have very bad support for TLS cryptography and are not fully compatible with WebOne. So you must have .NET Framework v4.6 or newer been installed to have troubleless working (and at least Windows 7/2008R2 SP1 system with security updates).

**Breaking news:** WebOne 0.10.0 will use .NET Core 3.1 instead of .NET Framework 4. So support for Windows XP/2003/Vista will be dropped in favor of good Linux/macOS X [support](https://github.com/dotnet/core/blob/master/release-notes/3.1/3.1-supported-os.md). The current latest stable version, 0.9.3, is last that can be run on Windows before 7 SP1.

The recommended platform for WebOne is Windows 10. Antivirus software may slow down the proxy (due to traffic scanning) and may be disabled by hand to enlarge speed of WebOne.

|OS|Framework|Notes|
|---|---|---|
|Win7 SP1|.NET 4.6.1|Working perfectly*|
|Win10 1507|.NET 4.6.0|Working perfectly*|
|Win10 1607|.NET 4.6.2|Working perfectly*|
|Win10 1903|.NET 4.8.0|Working perfectly*|
|Win8.1|.NET 4.7.2|Working perfectly*|
|Win8.1|.NET 4.5.1|No access to SSL sites (too old .NET)*|
|Win7 SP1|.NET 4.0.0|No access to SSL sites (too old .NET)*|
|WinXP SP3|.NET 4.0.0|No access to SSL sites. Executable file is edited by hand to run on NT <6.0|
|WinPOS 2009|.NET 4.0.0|Can't run, requires .NET 4.6. Probably need to tweak .NET to make it like XP Pro|
|Ubuntu 18.04|Mono 4.6.2.7|No access to SSL sites|
|Debian 9|Mono 3.2.8|No access to SSL sites|
|Linux|mono-runtime|Can't run; use mono-complete package|

*-On all Windows-based systems it's need to allow inbound traffic on port 80 (or other used) for `system` process (allowing only WebOne.exe is not enough as it using http.sys for network tasks, which is a hidden NT service running in kernel).

# Browser compatibility

All browsers that support HTTP Proxy servers are supported to be used with WebOne. Known problems and workarounds are below (excluding old known browsers limitations):

|Browser|Version|Score|Notes
|---|---|---|---|
|MS IE|1.5|Good|No FTP, Gopher; Don't know proxy authentication|
|MS IE|2.0|Good|No FTP, Gopher|
|MS IE|3.0|Perfect||
|MS IE|4.0|Good||
|MS IE|5.x|Perfect|Write in `%windir%/system32/drivers/etc/hosts` file `192.168.x.y wpad` line to enable automatic detection of proxy in IE 5+.|
|MS IE|6.0|Perfect|--//--|
|MS IE|6.0 SP1|Perfect|--//--|
|MS IE|6.0 SV1|Perfect|--//--|
|MS IE|8.0|Perfect|--//--|
|Win98 WebFolders|IE 5.00|Perfect|Office 2000's "Web Folders" have no problems|
|Win2k WebFolders|IE 5.01 SP4|Usable|Read-only access to English-named files, some errors on Russian-named files|
|WinXP WebFolders|IE 6.0 RTM|Usable|Read-only access|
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
|Firefox|3.0.18|Perfect|Use [these](http://ipic.su/img/img7/fs/FirefoxConfig.1565296996.png) settings|
|Firefox|3.6.0-yandex|Perfect||
|Firefox CE|3.6.28 20171107|Perfect||
|K-Meleon|75.1|Perfect|Most of sites are opening & working|
|Galeon|1.2.0|Perfect||
|Telnet|Any|Good||
|DOSLynx|0.43b|Good|Have troubles with displaying CP866 and CP1251 content (Win95B/i09_1251 russificators).|
|Google Chrome|79|Tested|Can play videos via HTML5 + Viewtube-Webone userscript|


# Website compatibility

Notes about known issues on opening some websites via WebOne.

Name|URL|Browser|WebOne version|Notes|
|---|---|---|---|---|
|Yandex Maps|http://maps.ya.ru|K-Meleon 75.1 rus|0.9.1|Static page, gray canvas instead of map tiles. Anything doesn't work: `Предупреждение: Запрос из постороннего источника заблокирован: Политика одного источника запрещает чтение удаленного ресурса на http://yastatic.net/react/16.8.3/react-with-dom.min.js. Это может быть исправлено путем перемещения ресурса в тот же домен или включением CORS. Исходный файл: http://yastatic.net/react/16.8.3/react-with-dom.min.js`. These errors are for all JSes of Yandex services. The errors says "Won't get file due to same-origin policies, it must be on same domain or enabled by CORS".|
|Insane Pictures|http://ipic.su|Any|0.9.0|Refuses image uploading. **Fixed in 0.9.1.**|
|Old-DOS|http://old-dos.ru|IE 3|0.9.0|Can't download archives (TrustFailure). **Fixed in 0.9.1.**|
|VKontakte|http://m.vk.com|Any|0.9.1|Cannot log in, server refuses valid username/passwords.|
|VKontakte|http://m.vk.com|FF 1.0|0.10a1|Endless reload.|
|Google Maps|http://maps.google.com:443|Any|Any|Need this rule to open: `[FixableURL::443] Redirect=%UrlNoPort% Internal=yes`. Otherwise WebOne will try to connect to Google's only available 443rd port w/o SSL.|
|Polygon of ghosts|http://www.phantom.sannata.org|Netscape 4.75|Any|Domain must be listed in [ForceHttps] section or `<META HTTP-EQUIV=REFRESH CONTENT="0; URL=https://www.phantom.sannata.org/">` will cause endless reloading from cache and freeze.|
|Polygon of ghosts|http://www.phantom.sannata.org|Any|Any|With Win7 need to install updates (at least KB2992611).|
|The Drudge Report 2020| http://www.drudgereport.com|IE 3/Netscape 3|0.9.3|Set `UserAgent=Mozilla/4.75 [en] (Windows NT 5.0; U)` to get away `error 1010` message.|