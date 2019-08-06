WebOne is designed to work in Microsoft .NET Framework v4.6. It is using .NET 4.0 Runtime that is included in .NET FW 4.0-4.7 and most of fresh Mono (mono-complete) versions. But any runtimes before MS .NET FW 4.6 have very bad support for TLS cryptography and are not fully compatible with WebOne. So you must have .NET Framework v4.6 or newer been installed.

The recommended platform for WebOne is Windows 7/2008R2 SP1 or newer with .NET Framework 4.6 or newer. Antivirus software may slow down the proxy (due to traffic scanning) and may be disabled by hand to enlarge speed of WebOne.

|OS|Framework|Notes|
|---|---|---|
|Win7x64 SP1|.NET 4.6.1|Working perfectly|
|WinXP SP3|.NET 4.0|No access to SSL sites|
|Ubuntu 18.04 amd64|Mono|No access to SSL sites|
|Debian 9|Mono|No access to SSL sites|
|Linux|mono-runtime|Can't run; use mono-complete package|



All browsers that support HTTP Proxy servers are supported to be used with WebOne. Known problems and workarounds are below:

|Browser|Version|Оценка|Notes
|---|---|---|---|
|MS IE|1.5|Okay|  |
|MS IE|2.0|Okay|  |
|MS IE|5.0|Okay|  |
|Win2k WebFolders|IE 5.01 SP4|Usable|Read-only access to English-named files, some errors on Russian-named files|
|Opera|12.18|Usable|User must turn off HSTS after installing of Opera|
|Netscape|3.04 Gold|Okay|Working without problems|
|Firefox|1.5|Okay||
|Firefox|3.6.0|Okay||