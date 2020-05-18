There are official builds of WebOne for Microsoft Windows.

_Currently (for v0.10.1) only 32-bit builds of WebOne are provided for Windows. 64-bit and ARM builds for Windows will be released later. However, 64-bit systems can use 32-bit builds as well._

## Prerequisites
WebOne Proxy Server requires an supported version of Windows (32 or 64 bit) and .NET Core Runtime 3.1.

The server host operating system can be:
* Windows 7 SP1 with all latest updates (until 14 January 2020). __*__
* Windows Server 2008 R2 SP1 with all latest updates (until 14 January 2020). __*__
* Windows 8.1 with latest updates. __*__
* Windows Server 2012 R2 with latest updates. __*__
* Windows 10 1607+ or Windows Server 2019+ (_recommended version_).
* Or [Linux](https://github.com/atauenis/webone/wiki/Linux-installation)/[macOS](https://github.com/atauenis/webone/wiki/MacOS-X-installation). See corresponding Wiki pages about them.

__*__ - Probably if all web sites can be opened correctly in Internet Explorer 11, all required updates are already installed.

Even if the OS version is supported, there is **[Microsoft .NET Core Runtime 3.1](https://dotnet.microsoft.com/download/dotnet-core/3.1)** must be installed. It must be a console or desktop version, not for ASP.NET Core.

At time of writing of this article, the latest version of Runtime is 3.1.4:
* For **32-bit** (x86) versions of WebOne, the Runtime should be 32-bit: https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-3.1.4-windows-x86-installer .
* For **64-bit** (x64) versions of WebOne, the Runtime should be 64-bit: https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-3.1.4-windows-x64-installer (_see note above!_) .
* For **ARM** (Windows IoT Core) the Runtime should have ARM32 architecture: https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-3.1.4-windows-arm32-binaries (_see note above!_).

## Installing
The Proxy Server comes as a **zip** archive. Currently there is no **exe** or **msi** installer, but WebOne can run from any directory where the archive is unpacked.

There is two versions are provided: `Win32` and `Win32-Full`. First archive is containing only the WebOne executable and ImageMagick converter. It can be used to connect old clients (web browsers) to modern web. However, it cannot convert video files and streams. Converting of video content can be done through FFmpeg application and corresponding stuff. It is available separately on developers' websites, but for easier installing, the **Full** version of WebOne with all video-related stuff included is available too.

Configuration file is `webone.conf`. It is not need to edit it to use your server with Windows-based clients. If any clients are planned to be not only Windows-based (or if the server is not visible in "My Network Places"/"Network Neighborhood" folder on clients), it is need to set IP address of server machine in `DefaultHostName` section of configuration file.

The configuration file also can be moved to `%AppData%\webone.conf` or `C:\ProgramData\webone.conf` paths. These files will be used if there is no `webone.conf` file in application's directory.

WebOne is a console application which requires administrator rights to run. So run it from Command Prompt or simply right click the `WebOne.exe` icon, then click "Run as Administrator" and confirm this action.

## Troubleshooting
To test working of the Proxy Server, you can open http://localhost/ in any browser on server machine.

* If the server is running, but properly-configured clients aren't seeing the proxy (even there are no messages in console log window), open 80 port in Windows Firewall control panel.

* If the server does not starting and saying that `access is denied`, run it with administrator rights.

* If the server does not starting because cannot find `hostfxr.dll` library, install (or reinstall) correct version of .NET Core Runtime. The Runtime must have same bitness as WebOne.exe.

* If the server does not starting and displaying a `Failed to listen on prefix 'http://*:80' because it conflicts` [message](https://ibb.co/wLdk88Z), unload any software that is using specified port or change the `Port` setting in `webone.conf`. This means that Port 80 (default for HTTP & HTTP Proxies) is busy in local machine, and an other port should be used instead. Note that if the port is changed to a custom, it should be used in all requests. Even the status page will be at custom port (e.g. http://localhost:8080/ or http://localhost:1234/)

* If there are other problems, make sure that you're using the [latest version](https://github.com/atauenis/webone/releases) of WebOne. If upgrading does not help, find or get help in [VOGONS thread](http://www.vogons.org/viewtopic.php?f=24&t=67165) (English) or in [Polygon Of Ghosts thread](https://phantom.sannata.org/viewtopic.php?f=16&t=33291) (Russian).