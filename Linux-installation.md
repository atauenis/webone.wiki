WebOne since version 0.10 can work on Linux servers. It is supporting all distrubutions that can run [.NET Core 3.1](https://github.com/dotnet/core/blob/master/release-notes/3.1/3.1-supported-os.md).

The project is providing some experimental packages for Debian/Ubuntu (.deb) and CentOS/Fedora (.rpm) for amd64/armhf architectures. Windows binaries provided in [release archive](https://github.com/atauenis/webone/releases) are built for i386, but also can be started through .NET Core on Linux i386/amd64.

## Common things
WebOne configuration file can be in few places: `./webone.conf`, `installation_dir/webone.conf`, `~/.config/WebOne/webone.conf` or `/etc/WebOne/webone.conf`. By default it is in the last directory (like does Apache, logrotate and other similar apps).

The HTTP Proxy protocol requires that the Proxy Server must be accessible by clients. By default, WebOne calls itself in network packets as local server host name. But this may not work in most of cases, so need to enter a correct host name in `DefaultHostName` section in webone.conf. It should be a local IP address, a public IP address or a DNS domain name of the Proxy. Example:
```
[Server]
...
DefaultHostName=192.168.0.5
...
```

It will be used in Proxy Auto Configuration script and in all redirects to in-proxy services through HTTP.

## List of required packages
Basically, WebOne requiring only one package to be installed. It is `dotnet-runtime-3.1` from Microsoft repository. But file format converting is using external software:
* image file converting (_convert_): `imagemagick-6.q16` (OR`graphicsmagick-imagemagick-compat`)
* audio and video converting (_ffmpeg_): `ffmpeg` (OR `avconv` with a symlink to `ffmpeg`)

So for full work of WebOne there are need only 3 packages (and all of their dependentions).

## Install on Ubuntu 18.04 LTS (Bionic)
1. Download DEB package of WebOne.
2. Install .NET Core Runtime:
   ```
   $ cd place_of_archive_from_github
   $ wget http://packages.microsoft.com/config/ubuntu/18.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
   $ sudo dpkg -i packages-microsoft-prod.deb
   $ sudo apt-get update
   $ sudo apt-get install dotnet-runtime-3.1
   ```
3. Install WebOne:
   ```
   $ sudo dpkg -i WebOne.VER.linux-ARCH.deb
   ```
4. Set configuration in `/etc/WebOne/webone.conf` file as you want.
5. Run the proxy server.
   ```
   $ WebOne
   or
   $ sudo WebOne
   or
   $ WebOne 8080
   or
   $ WebOne /home/test/myproxyconfig.conf
   ```

Root rights are need only if the port number is less than 1024. By default it is 80, so to run WebOne with user rights, change `Port=80` to another in the configuration file or command line arguments.

Running WebOne as a daemon (service) is not currently implemented. However, on attempt to remove or update WebOne from package, all running instances will be automatically killed. Yes, WebOne can be launched multiple times on different ports.

## Install on Ubuntu 20.04 LTS (Focal)
At the time of writing of this article, installation of .NET Core 3.1 on latest Ubuntu release is a little difficult. Microsoft Corp. were not provided `dotnet-runtime-3.1` package for Ubuntu 20.04 and a .deb provided for Ubuntu 18.xx/19.xx doesn't installing on 20.04. But the real compatibility is not broken, and .NET Core still can be used with Ubuntu Focal.

1. First go to [.Net Core Downloads](https://dotnet.microsoft.com/download/dotnet-core/3.1) and look for Linux x64 binaries of the Runtime. Then download the tar.gz archive with it.
2. Unpack binaries:
   ```
   $ mkdir -p $HOME/dotnet && tar zxf dotnet-runtime-3.1.3-linux-x64.tar.gz -C $HOME/dotnet
   ```
   Note that the listed version 3.1.3 may be some different than your.

3. Add to `~/.bashrc` these lines:
   ```
   $ export DOTNET_ROOT=$HOME/dotnet
   $ export PATH=$PATH:$HOME/dotnet
   ```
4. Download WebOne binaries for Windows.
5. Unpack them.
6. Configure and run WebOne:
   ```
   $ nano webone.conf
   $ dotnet WebOne.dll
           or
   $ sudo dotnet WebOne.dll
   ```

These steps also can be used on all 32-bit Debian/Ubuntu systems.

## Install on other distributions
Steps for installing on other distributions are similar to Ubuntu, but it is better to follow Microsoft recommendations: 
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-ubuntu-1910
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-debian10
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-fedora31
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-centos7
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-rhel8
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-opensuse15
* https://docs.microsoft.com/en-gb/dotnet/core/install/linux-package-manager-sles15

The WebOne project is providing __untested__ RPM packages. They probably should install on all latest rpm-distributions like CentOS/Fedora/RHEL. If they aren't installing, try steps for Ubuntu 20.04 and file a bug report in [Issues](https://github.com/atauenis/webone/issues).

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