Official builds of WebOne for Microsoft Windows are available for download in [release archive](https://github.com/atauenis/webone/releases). They are provided as three ZIP archives. You need only one of them:
* WebOne._ver_.win-_arch_.zip - only the proxy server.
* WebOne._ver_.win-_arch_.full.zip - full version of proxy server with video- and YouTube-related stuff included.
* WebOne._ver_.win-_arch_.full.self-contained.zip - same as full, but with .NET Runtime been included.

See also: [[Linux installation]] | [[MacOS X installation]].

## Prerequisites
WebOne Proxy Server requires an supported version of Windows (32-bit or 64-bit or ARM64) and .NET Runtime 10.0.

The server host operating system can be:
* Windows 11, Windows 10 1903, Server 2019 or newer. (_recommended_)
* Windows 10 1507, Server 2016 or newer.
* Windows 8.1 or Server 2012 R2 with all updates until 10 January 2023 or ESU. (_see note bellow_)
* Or [[Linux|Linux installation]] / [[macOS|MacOS X installation]]. See corresponding Wiki pages about them.

_Note: Windows 8/8.1 or Server 2012/2012R2 is a minimum to start WebOne. But to made it correctly working, many standard support period updates are required on them. Windows Server 2012R2 Extended Support Updates are recommended for security purposes, but are not required._

Even if the OS version is supported, **[Microsoft .NET Runtime 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)** must be installed. It must be a regular or Desktop version of Runtime, not for ASP.NET Core. The Runtime isn't required for `x86.full.self-contained` build.

At time of writing of this article, the latest version of Runtime is 10.0.13:
* For **32-bit** (x86) versions of WebOne, the Runtime should be 32-bit: https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-10.0.13-windows-x86-installer.
* For **64-bit** (x64) versions of WebOne, the Runtime should be 64-bit: https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-10.0.13-windows-x64-installer.
* For **ARM64** versions of WebOne, the Runtime should have ARM64 architecture: https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-10.0.13-windows-arm64-installer.

Windows 7 (even with SP1 and ESU) have known problems on running .NET 8.0 applications, but sometimes may be suitable too. If you're using Windows 7, consider upgrade it to at least Windows 8.1 or newer version.

Additional components, such as Yt-Dlp, may require extra system updates or libraries to work correctly.

## Installing
The Proxy Server comes as a **zip** archive. Currently there is no **exe** or **msi** installer, but WebOne can run from any directory where the archive is unpacked.

WebOne is a console application. It can be started from Command Prompt or from a shortcut.

On all Windows-based systems it's need to allow inbound traffic on TCP port 8080 (or other used). Use "Windows Firewall with Advanced Security" management console.

The configuration file is `webone.conf` (and all `*.conf` files in program's directory). In default conditions, it's not need to edit it. The configuration file also can be moved to `%AppData%\webone.conf` or `C:\ProgramData\webone.conf` paths. These files will be used if there is no `webone.conf` file in application's directory.

The operation log file is `C:\Users\ username \AppData\Roaming\webone.log`.

## Converting "basic" build to "full"
Basic build (WebOne._ver_.win-_arch_.zip) can be converted to Full by copying [FFmpeg](https://ffmpeg.org/download.html#build-windows) [[32](https://github.com/defisym/FFmpeg-Builds-Win32/releases)/[64](https://github.com/BtbN/FFmpeg-Builds/releases)] & [Yt-dlp](https://github.com/yt-dlp/yt-dlp#release-files) binaries from their authors. But if you don't want to convert video streams on fly, they are don't need and will only waste disk space. Internal image file converter, [ImageMagick](https://imagemagick.org/script/download.php#windows), is included in all builds of WebOne.

## Troubleshooting
To test working of the Proxy Server, you can open http://localhost:8080/ in any browser on server machine.

* If the server is running, but properly-configured clients can't see the proxy (even there are no messages in console log window), open 8080 port in Windows Firewall control panel. Also this can be caused by LAN problems.

* If the server does not starting with **`'webone.exe' The code execution cannot proceed because HOSTFXR.DLL was not found. Reinstalling the program may fix this problem`** error message box, install (or reinstall) correct version of .NET Runtime. The Runtime must have same bitness as WebOne.exe. Sometimes this also can be caused by absence of important OS updates on server machine.

* If you see error message box says **`'convert.exe' The code execution cannot proceed because VCOMP140.DLL was not found. Reinstalling the program may fix this problem`**, install [Visual C++ Redistributable 2015-2022](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version) package.

* If the server does not starting and saying that **`access is denied`**, run it with administrator rights.

* If the server does not starting and displaying a **`Address already in use. Typically, only one usage of each socket address (protocol/IP address/port) is permitted`** or **`Failed to listen on prefix 'http://*:8080' because it conflicts`** [message](https://ibb.co/wLdk88Z), unload any software that is using specified port or change the `Port` setting in `webone.conf`. This means that the Port 8080 (default for HTTP Proxies) is busy in local machine, and an other port should be used instead. Note that if the port is changed to a custom, it should be used in all requests. Even the status page will be at custom port (e.g. http://localhost:80/ or http://localhost:1234/). Also this may be caused by attempt to run multiple instances of WebOne on same time.

* A **`The SSL connection could not be established, see inner exception`** error on particular websites are displaying when WebOne cannot connect via Windows TLS stack to the website. Most likely this is caused by absence of Windows Updates related to schannel.dll/rsaenh.dll libraries. This can be checked via IE 11, which using same libraries as WebOne. If IE can open the site, set `SecurityProtocols=4032` in `webone.conf`.

* A **`SSL Handshake failed: 
The client and server cannot communicate, because they do not possess a common algorithm`** error message on attempt to open a website using HTTPS protocol may mean misconfiguration of Windows SChannel component. See article about [[HTTPS and SSL]] for details on Windows reconfiguration to enable legacy SSL ciphers and non-SHA2 certificates. Also you may open any HTTPS web site using plain HTTP protocol and bypass the error.

* If there are other problems, make sure that you're using the [latest version](https://github.com/atauenis/webone/releases) of WebOne. If upgrading does not help, find or get help in [VOGONS thread](http://www.vogons.org/viewtopic.php?f=24&t=67165) (English) or in [Polygon Of Ghosts thread](https://phantom.sannata.org/viewtopic.php?f=16&t=33291) (Russian).

## How to run without admin privileges
Because Windows (since Vista) by default don't like running HTTP servers with user rights, it is need to execute two commands from CMD.EXE with Administrator rights:

```
C:\Windows\system32>netsh http add urlacl url=http://*:8080/ user=USERNAME 
C:\Windows\system32>netsh advfirewall firewall add rule name=HTTP dir=in action=allow protocol=TCP localport=8080
```
Where: _USERNAME_ is the local user name (or "Everyone" in your OS language); _8080_ is the port on which you want to use WebOne.

Then WebOne will work even with user rights and will be accessible from LAN.

By default, WebOne will try to run these commands (with UAC prompt) on first run without Administrator rights. It does not running them if started with Administrator rights.

To remove these rules (bring system back to original state), run these reverse commands:

```
netsh http delete urlacl url=http://*:8080/
netsh advfirewall firewall delete rule name=HTTP
```

Note: adding HTTP URL ACL rule is necessary only if using WebOne with `UseMsHttpApi` option enabled. If the option is disabled (default value), WebOne will work without the rule.

## Building from sources
Source code of WebOne is available in Release Archive. Also you may clone git repository to get latest code. `Master` branch is containing latest released version, and `dev` is the vanguard of development.

To build WebOne from source code, it's need to have Microsoft .NET SDK v10.0 or Microsoft Visual Studio installed. With such environment, just run included `build.bat` file. It will produce release builds. To made debug builds, use `dotnet publish -c Debug` command or Visual Studio GUI.

"Full" builds are building manually by adding necessary files to zips (see `Win32-full` directory).

### Debugging
You may use Microsoft Visual Studio 2026 Community Edition or Microsoft Visual Studio Code to debug WebOne. All its features are suitable for you. Note: WebOne won't run under online Visual Studio Code inside GitHub because it does not support running .NET applications in cloud. But you may explore and edit WebOne source code via cloud editor.

### Generating help files
To create help files for multimedia utilities, run these commands:
```CMD
cd Win32-full
yt-dlp --version > yt-dlp.txt
yt-dlp --help >> yt-dlp.txt
ffmpeg -decoders > ffdecoders.txt
ffmpeg -encoders > ffencoders.txt
ffmpeg -formats > ffformats.txt
ffmpeg -version 1> ffhelp.txt
ffmpeg -help >> ffhelp.txt
```

### Building for Windows 7
You may change `TargetFramework` in the `WebOne.csproj` file to `net6.0`, and compile WebOne for Windows 7 using `build.bat`. Note that such builds are not officially supported, but are working. You must have all updates for Windows 7 (Server 2008 R2) been installed, including ESU ones.

### Building for armv6
You may change `TargetFramework` in the `WebOne.csproj` file to `net8.0`, and compile WebOne for ARMv6 Linux using WSL with Docker.

## WebOne Legacy
Older versions of WebOne are built via other Microsoft .NET versions, so they require separate Runtime versions to run:
|WebOne         |.NET|
|---------------|----|
|0.1.0 - 0.9.3  |Framework 4.0|
|0.10.0 - 0.11.3|.NET Core 3.1|
|0.12.0 - 0.17.6|.NET 6|
|0.18.0 - 0.18.3|.NET 8|
|_latest_|.NET 10|

* WebOne 0.9.3 worked on Windows XP SP3 (POSReady) and Windows Server 2003 SP2, as well as on Windows Vista (and via Mono on 32-bit Linux). But NT5's SChannel.dll have no enough TLS support, making these systems unsuitable for WebOne, so I have decided to migrate the project to .NET Core on release 0.10.0.
* WebOne 0.17.6 is last version to support Windows 7 (SP1+ESU), Windows Server 2008 R2, as well as Debian 9, Ubuntu 16.04/18.04, Fedora 33.