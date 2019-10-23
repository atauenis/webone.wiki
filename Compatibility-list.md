List of host software, browsers and sites that are tested with WebOne.

# Server operating systems
WebOne is designed to work in Microsoft .NET Framework v4.6 or newer. Also it can be started on .NET Framework 4.0/4.5.x and all recent Mono (`mono-complete`) versions too, but any .NET versions before 4.6.0 have very bad support for TLS cryptography and are not fully compatible with WebOne. So you must have .NET Framework v4.6 or newer been installed to have troubleless working.

The recommended platform for WebOne is Windows 7/2008R2 SP1 or newer with .NET Framework 4.6.0 or newer. Antivirus software may slow down the proxy (due to traffic scanning) and may be disabled by hand to enlarge speed of WebOne.

|OS|Framework|Notes|
|---|---|---|
|Win7 SP1|.NET 4.6.1|Working perfectly|
|Win10 1507|.NET 4.6.0|Working perfectly|
|Win8.1|.NET 4.7.2|Working perfectly|
|Win8.1|.NET 4.5.1|No access to SSL sites (too old .NET)|
|Win7 SP1|.NET 4.0.0|No access to SSL sites (too old .NET)|
|WinXP SP3|.NET 4.0.0|No access to SSL sites. Executable file is edited by hand to run on NT <6.0|
|Ubuntu 18.04|Mono 4.6.2.7|No access to SSL sites|
|Debian 9|Mono 3.2.8|No access to SSL sites|
|Linux|mono-runtime|Can't run; use mono-complete package|


# Browser compatibility

All browsers that support HTTP Proxy servers are supported to be used with WebOne. Known problems and workarounds are below:

|Browser|Version|Score|Notes
|---|---|---|---|
|MS IE|1.5|Good|FTP, Gopher servers are not accessible|
|MS IE|2.0|Good|FTP, Gopher servers are not accessible|
|MS IE|3.0|Perfect||
|MS IE|4.0|Good|Active Channels still are dead|
|MS IE|5.x|Perfect||
|MS IE|6.0|Perfect||
|MS IE|6.0 SP1|Okay|  |
|MS IE|8.0|Okay|   |
|Win98 WebFolders|IE 5.00|Perfect|Office 2000's "Web Folders" have no problems|
|Win2k WebFolders|IE 5.01 SP4|Usable|Read-only access to English-named files, some errors on Russian-named files|
|WinXP WebFolders|IE 6.0 RTM|Usable|Read-only access|
|Opera|12.18|Usable|User must turn off HSTS after installing Opera because it's not fully disableable|
|Opera|9.64|Good|FTP, Gopher servers are not accessible|
|Netscape|3.04 Gold|Perfect|Working without problems|
|Netscape|4.75|Perfect|
|Mozilla|1.0|Good|POST requests are not working|
|Mozilla|1.7|Good||
|Firefox|1.5|Perfect||
|Firefox|3.0.18|Perfect|Use [these](http://ipic.su/img/img7/fs/FirefoxConfig.1565296996.png) settings|
|Firefox|3.6.0-yandex|Perfect||
|Firefox CE|3.6.28 20171107|Perfect||
|K-Meleon|75.1|Perfect|Most of sites are opening & working|
|Telnet|Any|Bad|Does not work at all, as the server does not find the end of request|


# Website compatibility

Currently WebOne has some bugs or feature lack on some websites. All other places on the Web are working correctly or didn't tested.

Name|URL|Browser|WebOne version|Notes|
|---|---|---|---|---|
|Yandex Maps|http://maps.ya.ru|K-Meleon 75.1 rus|0.8.0|Static page, gray canvas instead of map tiles. Anything doesn't work: `Предупреждение: Запрос из постороннего источника заблокирован: Политика одного источника запрещает чтение удаленного ресурса на http://yastatic.net/react/16.8.3/react-with-dom.min.js. Это может быть исправлено путем перемещения ресурса в тот же домен или включением CORS. Исходный файл: http://yastatic.net/react/16.8.3/react-with-dom.min.js`. These errors are for all JSes of the Yandex.Maps. The errors says "can't get file due to same-origin policies, it must be on same domain or enabled by CORS".
|Google Maps|http://google.com/maps/|K-Meleon 75.1|0.8.0|Doesn't work due to redirection to port 433. **Probably fixed in 0.8.1.**
|MSFN|http://msfn.org/board/login/|Mozilla 1.7.13|0.8.1|`A error has been catched: System.ArgumentOutOfRangeException`. Caused by invalid TCP sequence recognition (few TCP packets aren't built to single HTTP request, only first used and all other are dropped). **Probably fixed in 0.8.5.**