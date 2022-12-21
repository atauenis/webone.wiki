WebOne can be started on GNU/Linux servers. It is supporting all distributions that can run [.NET 6.0](https://github.com/dotnet/core/blob/main/release-notes/6.0/supported-os.md#linux).

The project is providing official packages for Debian/Ubuntu (**.deb**) and Fedora/CentOS (**.rpm**) for **amd64**, **armhf**/ARMv7 and **arm64** architectures in [release archive](https://github.com/atauenis/webone/releases).

See also: [[Windows installation]] | [[MacOS X installation]].

## Common things
WebOne [[configuration file]] is placed at `/etc/webone.conf` or `./webone.conf`. By default, WebOne also loads all `*.conf` files from `/etc/webone.conf.d/` directory, overriding any options stored in main file. It is better to store user configuration in `/etc/webone.conf.d/`, as these files will not be overwritten by software updates.

By default, WebOne runs as systemd service. It can be enabled or disabled using standard systemd commands: `sudo systemctl enable webone`, `sudo systemctl disable webone`. Don't forget to restart the service after any configuration file(s) changes (`sudo service webone restart`), or them will be ignored by running instance.

Also it can be started as regular console application (if the daemon is disabled). To start WebOne simply open it in a Terminal, to stop press Ctrl+C or kill the `webone` process. Information about [[command line arguments]] is in separate article.

By default WebOne is running on TCP Port **8080**. If your network is using a firewall, you need to open this port in it. To use an other port, go to configuration file and change `Port` number in `[Server]` section. Or run WebOne as `$ webone 1234` (for Port 1234). Note that to use ports less than 1024 a `root` privileges are required.

## List of required packages
WebOne runs with Microsoft .NET Runtime 6.0. On amd64 architecture it is `dotnet-runtime-6.0` package, available from Ubuntu/Fedora/CentOS or Microsoft repositories. The Runtime is included in ARM packages of WebOne (so this is why the packages are so fat). For file format converting WebOne is using external software:
* image file converting: **ImageMagick** (`convert`) _Dependency_
* audio and video converting: **FFmpeg** (`ffmpeg`) or **AVconv** (with a symlink from `/usr/bin/ffmpeg` to `avconv`) _Optional_
* YouTube video processing: **youtube-dl** _Optional_

## Install on Ubuntu, Debian
There are DEB packages for Ubuntu 16.04, 18.04, 20.04, 22.04 (Xenial/Bionic/Focal/Jammy) and Debian 9/10/11 (stretch/buster/bullseye). They also should work in all actual non-LTS releases of Ubuntu and in forks of these distributions (like Linux Mint, Kali or Astra).

### Ubuntu 22.04, 22.10
~~Ubuntu 22.04 and up [have](https://ubuntu.com/blog/install-dotnet-on-ubuntu) all required packaged in repositories.~~

:warning: :hot_pepper: **Temporary note (21 December 2022):** However Canonical has added custom .NET 6.0 Runtime packages to Ubuntu repositories, the **`6.0.111`** version, available in Ubuntu 22.xx default repositories, currently have a [bug](https://github.com/atauenis/webone/issues/76), which breaks all dotnet software, including WebOne. So it is need to use official Microsoft packages on Ubuntu 22.xx too. The correct Microsoft packages have `6.0.xx-y` version format, don't confuse with Canonical ones (`6.0.1xx`). Ubuntu 16.04/18.04/20.04/21.10 are not affected by this bug.

1. Install working version of .NET Runtime:
   ```
   sudo apt purge dotnet-*-6.0 dotnet-host packages-microsoft-prod
   sudo apt unhold dotnet*
   wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
   sudo dpkg -i packages-microsoft-prod.deb
   rm packages-microsoft-prod.deb
   sudo apt update
   sudo apt install dotnet-runtime-deps-6.0=6.0.12-1 dotnet-host=6.0.12-1 dotnet-hostfxr-6.0=6.0.12-1 dotnet-runtime-6.0=6.0.12-1
   sudo apt-mark hold dotnet-runtime-deps-6.0=6.0.12-1 dotnet-host=6.0.12-1 dotnet-hostfxr-6.0=6.0.12-1 dotnet-runtime-6.0=6.0.12-1
   ```
   - When a corrected `6.0.1xx` update from Canonical will be available, it will be possible to unhold dotnet packages versions.
   - The `packages-microsoft-prod` package installs `/etc/apt/sources.list.d/microsoft-prod.list` file, which configures APT to download .NET packages from Microsoft repository. It will be not need when use Canonical repository (when they fix the broken packages).
   - Compatibility with .NET 7.0 apps is not guaranteed (use Ubuntu 20.04 or Debian for them).
   - Ubuntu Lunar with `6.0.112` package was not tested by developer. Maybe the bug is fixed in it? But somewhy Jammy/Kinetic contains old `6.0.111`.
1. Download and install WebOne package.
   ```
   $ sudo apt update
   $ wget https://github.com/atauenis/webone/releases/download/v0.14.0/webone.0.14.0.linux-amd64.deb
   $ sudo apt install ./webone.0.14.0.linux-amd64.deb
   ```
   :bulb: If installation seems to be very huge, install package with `--no-install-recommends` argument. The `ffmpeg` and `youtube-dl` packages are need only for video transcoding and YouTube download support.
2. (Optional) Set configuration as you want.
   ```
   $ sudo touch /etc/webone.conf.d/my.conf
   $ sudo nano /etc/webone.conf.d/my.conf
   ```
   The file name `my.conf` is given as example. It may have any name.
3. Restart the proxy server
   ```
   $ sudo service webone restart
   ```

### Ubuntu pre-22.04, Debian and other distributions

1. Download and install .NET Runtime and WebOne:
   ```
   $ wget https://packages.microsoft.com/config/ubuntu/18.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
   $ sudo dpkg -i packages-microsoft-prod.deb
   $ sudo apt update
   $ wget https://github.com/atauenis/webone/releases/download/v0.14.0/webone.0.14.0.linux-amd64.deb
   $ sudo apt install ./webone.0.14.0.linux-amd64.deb
   ```
   For other versions of Ubuntu or Debian, change **`ubuntu/18.04`** to your distribution name and version. WebOne version and architecture (**`0.14.0`**&**`amd64`**) also may be different. If installation seems to be very huge, install package with `--no-install-recommends` argument.
2. (Optional) Set configuration as you want.
   ```
   $ sudo touch /etc/webone.conf.d/my.conf
   $ sudo nano /etc/webone.conf.d/my.conf
   ```
   The file name `my.conf` is given as example. It may have any name.
3. Restart the proxy server
   ```
   $ sudo service webone restart
   ```

To disable systemd service, run `$ sudo systemctl disable webone`. To enable: `$ sudo systemctl enable webone; sudo systemctl start webone`.

## Install on Fedora
There are RPM packages for Fedora 33 and newer. They also should work with forks of these distributions (like CentOS 7+, CentOS Stream and RHEL 7+).

1. Add Microsoft repository to your OS:
   * CentOS 8, CentOS Stream 9, Fedora:
      Nothing need, it is included out-of-box.
   * CentOS 7:
     ```
     $ sudo rpm -Uvh https://packages.microsoft.com/config/centos/7/packages-microsoft-prod.rpm
     ```
2. Install WebOne:
   ```
   $ sudo dnf -y install https://github.com/atauenis/webone/releases/download/v0.14.0/webone.0.14.0.linux-amd64.rpm
   ```
   All depends will be installed automatically. Note that **`0.14.0`** version and **`amd64`** architecture are given as example.
3. (Optional) Set configuration as you want.
   ```
   $ sudo touch /etc/webone.conf.d/my.conf
   $ sudo nano /etc/webone.conf.d/my.conf
   ```
   The file name `my.conf` is given as example. It may have any name.
4. Restart the proxy server daemon.
   ```
   $ sudo systemctl restart webone
   ```

If a removal will be need, uninstall the package and remove `/etc/webone.conf` and `/etc/webone.conf.d/` manually.

To disable systemd service, run `$ sudo systemctl disable webone`. To enable: `$ sudo systemctl enable webone; sudo systemctl start webone`.

## Install manually
Some distributions (like Ubuntu 20.04 LTS in first few months after its release) have no official packages for Microsoft .NET Runtime. However, WebOne still can be run on them.

1. First go to [.NET Downloads](https://dotnet.microsoft.com/en-us/download/dotnet/6.0) and look for Linux binaries of the .NET Runtime. Then download the tar.gz archive with it.
2. Unpack binaries:
   ```
   $ mkdir -p $HOME/dotnet && tar zxf dotnet-runtime-6.0.11-linux-x64.tar.gz -C $HOME/dotnet
   ```
   Note that the listed version `6.0.11` may be some different than your.
   Also the architecture may be other than `x64` if need.

3. Add to `~/.bashrc` these lines:
   ```
   $ export DOTNET_ROOT=$HOME/dotnet
   $ export PATH=$PATH:$HOME/dotnet
   ```
4. Download WebOne binary packages or archives for same-architecture Linux, macOS or Windows.
5. Unpack them manually.

   Hint: On Debian/Ubuntu machines you can unpack DEB package with this command: `dpkg -x webone.0.12.3.linux-armhf.deb ~/WebOneDeb`.
6. Configure and run WebOne:
   ```
   $ nano webone.conf
          then
   $ dotnet webone.dll
           or
   $ sudo dotnet webone.dll
   ```

Steps 3-6 can be used if the .NET Runtime is built from sources even on an unsupported OS (like Linux i386, FreeBSD). The `webone.dll` file is cross-platform CoreCLR binary which using Microsoft IL pseudo-code.

Included `webone.service` file can be used as template to start WebOne as systemd service. See systemd manuals about how to add a service.

If WebOne still doesn't run, install [.NET dependencies](https://github.com/dotnet/core/blob/main/release-notes/6.0/linux-packages.md#linux-package-dependencies).

## Install on other distributions
Steps for installing on other distributions are similar to Ubuntu, but it is better to follow Microsoft recommendations: 

* https://learn.microsoft.com/en-gb/dotnet/core/install/linux-alpine
* https://learn.microsoft.com/en-gb/dotnet/core/install/linux-rhel
* https://learn.microsoft.com/en-gb/dotnet/core/install/linux-opensuse
* https://learn.microsoft.com/en-gb/dotnet/core/install/linux-sles
* https://learn.microsoft.com/en-gb/dotnet/core/install/linux-snap
* https://learn.microsoft.com/en-gb/dotnet/core/install/linux-scripted-manual

## Install on ARM devices
WebOne [should](https://github.com/dotnet/core/blob/master/samples/RaspberryPiInstructions.md) also run on all Linux ARMv7 devices like Raspberry Pi. However this is not fully tested as the author have no such board, and can only rely on feedback on forums.

For Raspbian 10 try to use `webone.version.linux-armhf.deb` package, for latest Pidoras try `webone.version.linux-armhf.rpm`.

On Armbian 22.02.01 it is need to install [libssl1.1 DEB package](https://packages.debian.org/bullseye/armhf/libssl1.1/download) from Debian 11/armhf by hand. Then official WebOne package for armhf architecture can be installed.

Theoretically, ARM-version of WebOne can be run on rooted Android 5.0+ devices (but this is not checked at all). Use [steps above](#install-manually) for ARM-32/64 architectures. Note that you need a terminal emulator and a text editor to use WebOne.


## Run in Docker
The project currently does not providing Docker packages, however there are third-party Docker images with WebOne.

* https://github.com/way5/docker-webone - Better
* https://gist.github.com/hb9fxq/312001b0f220f6241a6e63361c3d7914 - Obsolete
* Talk: https://github.com/atauenis/webone/issues/15


## Manual run
To use Windows builds of WebOne on Linux or macOS, it is possible to run them even if there are no native executable file:
```
$ dotnet webone.dll
```

## Compiling from sources or debug
To build WebOne from sources or debug, install `dotnet-sdk-6.0` package. Also you will need `dotnet-zip`, `dotnet-deb`, `dotnet-rpm` tools (installing via .NET SDK CLI or NuGet).

## Older WebOne versions
* WebOne 0.9.3 also can be launched on Linux through `mono-complete` (not `mono-runtime`) but Mono have some bugs on HTTPS/TLS processing, so it is not usable. This is a reason why I've moved the project from .NET Framework/Mono to .NET Core.
* Linux packages for WebOne 0.10.0 were removed because WebOne used configuration file in installation directory, which is not a good practice in *nix. Version 0.10.1 has fixed this architecture mistake.
* WebOne 0.10.x used `WebOne` package and executable file name case, and single `/etc/WebOne/webone.conf` configuration file.
* WebOne <0.10.1 used STDOUT pipe instead of log file. WebOne <0.10.3 hadn't support for systemd service mode.
* Support for ARM64 was introduced in WebOne 0.11.2.
* WebOne 0.10.x and 0.11.x used .NET Core 3.1 runtime instead of .NET 6.0, used since version 0.12.