WebOne since version 0.10 can work on Linux servers. It is supporting all distrubutions that can run [.NET Core 3.1](https://github.com/dotnet/core/blob/master/release-notes/3.1/3.1-supported-os.md).

Binaries provided in [release archive](https://github.com/atauenis/webone/releases) are built for i386. There also a some experimental packages for Debian/Ubuntu (.deb) and CentOS/Fedora (.rpm) for amd64/arm architectures.

## Common things
WebOne can redirect some requests to special internal server, which can convert sent content, or return a auto-configuration script. By default, WebOne names itself in network replies as local computer name. But these names are working only if both client and server are Windows machines, and they are in same Microsoft workgroup/domain. To make the proxy accessible by other clients or if the server is not running on Windows, the proxy should name itself in some another good format. Like an IP address or DNS host name.

To set the "self name", set the `DefaultHostName` section in webone.conf to real proxy server IP or DNS host name:
```
DefaultHostName=192.168.0.5
```

It will be used in Proxy Auto Configuration script and in redirects to local in-proxy HTTP server.

## List of required packages
Basically, WebOne requiring only one package to be installed. It is `dotnet-runtime-3.1` from Microsoft repository. But file format converting is using external software:
* image file converting (_convert_): `imagemagick-6.q16` or`graphicsmagick-imagemagick-compat`
* audio and video converting (_ffmpeg_): `ffmpeg` (OR `avconv` with a symlink to `ffmpeg`)

Windows version of _convert_ utility from ImageMagick (`convert.exe`) is not usable in Linux. I haven't checked how it working through Wine, but it's better to use native _convert_ from the distro.

So for full work of WebOne there are need only 3 packages (and all of their dependentions).

## Install on Ubuntu 18.04 LTS (Bionic)
1. Download DEB package of WebOne.
2. Install .NET Core Runtime.
```
$ cd place_of_archive_from_github
$ wget http://packages.microsoft.com/config/ubuntu/18.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
$ sudo dpkg -i packages-microsoft-prod.deb
$ sudo apt-get update
$ sudo apt-get install dotnet-runtime-3.1
```
3. Install WebOne.
```
$ sudo dpkg -i WebOne.0.10.0.linux-x64.deb
```
4. Set configuration in `/usr/share/WebOne/webone.conf` file as you want.
5. Run the proxy server.
```
$ sudo WebOne
```

Currently all deb/rpm packages of WebOne are experimental, and may not work on all machines. If you have any troubles, use the method for Ubuntu 20.04, except that .NET Core Runtime can be installed via Microsoft's `dotnet-runtime-3.1` package.

## Install on Ubuntu 20.04 LTS (Focal)
At the time of writing of this article, installation of .NET Core 3.1 on latest Ubuntu release is a little difficult. Microsoft Corp. were not provided `dotnet-runtime-3.1` package for Ubuntu 20.04 and a .deb provided for Ubuntu 18.xx/19.xx doesn't installing on 20.04. But the real compatibility is not broken, and .NET Core still can be used with Ubuntu Focal.

1. First go to [.Net Core Downloads](https://dotnet.microsoft.com/download/dotnet-core/3.1) and look for Linux x64 binaries of the Runtime. Then download the tar.gz archive with it.
2. Unpack binaries.
```
$ mkdir -p $HOME/dotnet && tar zxf dotnet-runtime-3.1.3-linux-x64.tar.gz -C $HOME/dotnet
```
Note that the listed version 3.1.3 may be some different that your.
3. Add to `~/.bashrc` these lines:
```
$ export DOTNET_ROOT=$HOME/dotnet
$ export PATH=$PATH:$HOME/dotnet
```
4. Download WebOne binaries.
5. Unpack them.
6. Run WebOne.
```
$ sudo dotnet WebOne.dll
```

## Install on other distributions
Steps for installing on other distributions are similar to Ubuntu, but it is better to follow Microsoft recommendations: 
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-ubuntu-1910
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-debian10
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-fedora31
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-centos7
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-rhel8
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-opensuse15
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-sles15

## Install on ARM devices
WebOne [should](https://github.com/dotnet/core/blob/master/samples/RaspberryPiInstructions.md) also run on all Linux ARM devices like Raspberry Pi. Currently there are no reports about successful or non-successful starts on ARM.

For Raspbian 10 try to use `WebOne.version.linux-arm.deb` package, for latest Pidoras try `WebOne.version.linux-arm.rpm`.

## Manual run
To use Windows builds of WebOne on Linux or macOS, it is possible to run them even if there are no "WebOne" executable file:
```
$ sudo dotnet WebOne.dll
```

## Older WebOne versions
WebOne 0.9.3 also can be launched on Linux through `mono-complete` (not `mono-runtime`) but Mono have some bugs related to HTTPS (exactly, TLS 1.2/1.3) decoding so it is not usable. This is a reason why I've moved the project from .NET Framework/Mono to .NET Core.