WebOne since version 0.10 can work on Linux servers. It is supporting all distrubutions that can run [.NET Core 3.1](https://docs.microsoft.com/ru-ru/dotnet/core/install/dependencies?tabs=netcore31&pivots=os-linux).

The project is providing some experimental packages for Debian/Ubuntu (.deb) and Fedora/CentOS (.rpm) for amd64 and armhf architectures in [release archive](https://github.com/atauenis/webone/releases).

See also: [[Windows installation]] | [[MacOS X installation]].

## Common things
WebOne configuration file can be in few places: `./webone.conf`, `installation_dir/webone.conf`, `~/.config/WebOne/webone.conf` or `/etc/WebOne/webone.conf`. By default it is in /etc/WebOne/ (like does Apache, logrotate and other similar apps).

The HTTP Proxy protocol requires that the Proxy Server must be accessible by clients. By default, WebOne calls itself in network packets as local server host name. But this may not work in most of cases, so need to enter a correct host name in `DefaultHostName` section in webone.conf. It should be a local IP address, a public IP address or a DNS domain name of the Proxy. Example:
```
[Server]
...
DefaultHostName=192.168.0.5
...
```

It will be used in Proxy Auto Configuration script and in all redirects to in-proxy services through HTTP.

WebOne is a console application, which starts inside terminal. Currently there are no GUI, but really it is not need. To start WebOne simply open it in Terminal, to stop press Ctrl+C or kill the `WebOne` process.

By default WebOne is running on TCP Port 80, so it needs `root` privileges to start (or a `sudo`). If you don't want to run the app as `root`, go to webone.conf and change `Port` number to another. Or run WebOne as `$ WebOne 8080`.

Running WebOne as a daemon (service) is not currently implemented. However, on attempt to remove or update WebOne from package, all running instances will be automatically killed. Yes, WebOne can be launched multiple times on different ports.

## List of required packages
Basically, WebOne requiring only one package to be installed. It is `dotnet-runtime-3.1` from Microsoft repository. But file format converting is using external software:
* image file converting (`convert`): ImageMagick
* audio and video converting (`ffmpeg`): FFmpeg (OR AVconv with a symlink to `ffmpeg`)

So for full work of WebOne there are need only 3 packages (and all of their dependentions).

To build WebOne from sources or debug, install `dotnet-sdk-3.1` package too.

## Install on Ubuntu, Debian
There are DEB packages for Ubuntu 16.04 LTS (Xenial), 18.04 LTS (Bionic), 20.04 LTS (Focal) and Debian 9 (stretch), 10 (buster). They also should work in all actual non-LTS releases of Ubuntu and in forks of these distributions (like Linux Mint or Kali).
1. Download DEB package of WebOne.
2. Install .NET Core Runtime and WebOne:
   ```
   $ wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
   $ sudo dpkg -i packages-microsoft-prod.deb
   $ sudo apt update
   $ sudo apt install ./WebOne.VER.linux-ARCH.deb
   ```
   For other versions of Ubuntu or Debian, change `ubuntu/20.04` to your distribution name and version.
3. Set configuration in `/etc/WebOne/webone.conf` file as you want.
   ```
   $ sudo nano /etc/WebOne/webone.conf
   ```
4. Run the proxy server.
   ```
   $ WebOne
   or
   $ sudo WebOne
   or
   $ WebOne 8080
   or
   $ WebOne /home/test/myproxyconfig.conf
   ```

## Install on Fedora
There are RPM packages for Fedora 30 and newer. They also should work with forks of these distributions (like CentOS 7+ and RHEL 7+).

1. Add RpmFusion repository to your OS:
   ```
   $ sudo dnf -y install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
   $ sudo dnf -y install https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
   ```
2. Install WebOne:
   ```
   $ sudo dnf -y install https://github.com/atauenis/webone/releases/download/v0.10.2/WebOne.0.10.2.linux-x64.rpm
   ```
   All depends will be installed automatically. Version `0.10.2` can be replaced with other versions (for 0.10.1 see [bug #11](https://github.com/atauenis/webone/issues/11)).
3. Set configuration in `/etc/WebOne/webone.conf` file as you want.
   ```
   $ sudo nano /etc/WebOne/webone.conf
   ```
4. Run the proxy server.
   ```
   $ WebOne
   or
   $ sudo WebOne
   or
   $ WebOne 8080
   or
   $ WebOne /home/test/myproxyconfig.conf
   ```

If a removal will be need, uninstall the package and remove `/etc/WebOne/webone.conf` manually.

## Install manually
Some distributions (like Ubuntu 20.04 LTS in first few months after release) have no official packages for Microsoft .NET Core Runtime. However, WebOne still can be run on them.

1. First go to [.NET Core Downloads](https://dotnet.microsoft.com/download/dotnet-core/3.1) and look for Linux binaries of the .NET Core Runtime. Then download the tar.gz archive with it.
2. Unpack binaries:
   ```
   $ mkdir -p $HOME/dotnet && tar zxf dotnet-runtime-3.1.10-linux-x64.tar.gz -C $HOME/dotnet
   ```
   Note that the listed version `3.1.10` may be some different than your.
   Also the architecture may be other than `x64` if need.

3. Add to `~/.bashrc` these lines:
   ```
   $ export DOTNET_ROOT=$HOME/dotnet
   $ export PATH=$PATH:$HOME/dotnet
   ```
4. Download WebOne binary packages or archives for same-architecture Linux, macOS or Windows.
5. Unpack them manually.

   Hint: On Debian/Ubuntu machines you can unpack DEB package with this command: `dpkg -x WebOne.0.10.2.linux-arm.deb ~/WebOneDeb`.
6. Configure and run WebOne:
   ```
   $ nano webone.conf
   $ dotnet WebOne.dll
           or
   $ sudo dotnet WebOne.dll
   ```

Steps 3-6 can be used if the .NET Core Runtime is built from sources even on an unsupported OS (like Linux i386, FreeBSD). The `webone.dll` file is cross-platform CoreCLR binary which using Microsoft IL pseudo-code.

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
WebOne [should](https://github.com/dotnet/core/blob/master/samples/RaspberryPiInstructions.md) also run on all Linux ARM devices like Raspberry Pi. However this is not checked as the author have no such board, and can only rely on feedback on forums.

For Raspbian 10 try to use `WebOne.version.linux-arm.deb` package, for latest Pidoras try `WebOne.version.linux-arm.rpm`.

Also I haven't checked, but on rooted 32-bit Android devices ARM-version of WebOne can be used too. Use [steps above](#install-manually) for ARM-32 architecture. ARM-64 builds of WebOne will be provided soon if need. Note that you need a terminal emulator and a text editor to use WebOne.


## Start as systemd Service
1. In `/etc/WebOne/webone.conf`, section `[Server]`:
   - Change the `Port` to something above 1024, e.g. 8080
   - Comment out the line startwing with `LogFile`
2. Create file `/etc/systemd/system/webone.service` with the following content:
   ```
   [Unit]
   Description=WebOne Proxy
   Requires=network-online.target
   After=network-online.target

   [Service]
   Type=simple
   DynamicUser=yes
   ExecStart=/usr/local/bin/WebOne
   # For some reason WebOne needs access to a real TTY, otherwise it continuously eats 100% CPU.
   # TTY /dev/tty20 is usually unused so we connect to this.
   StandardInput=tty-force
   TTYPath=/dev/tty20
   StandardOutput=journal

   [Install]
   WantedBy=default.target
   ```
3. Refresh systemd:
   `systemctl daemon-reload`
4. Start WebOne now, and also automatically after reboots:
   `systemctl enable --now webone`

## Manual run
To use Windows builds of WebOne on Linux or macOS, it is possible to run them even if there are no native executable file:
```
$ sudo dotnet WebOne.dll
```

## Older WebOne versions
WebOne 0.9.3 also can be launched on Linux through `mono-complete` (not `mono-runtime`) but Mono have some bugs related to HTTPS (exactly, TLS 1.2/1.3) decoding so it is not usable. This is a reason why I've moved the project from .NET Framework/Mono to .NET Core.

Linux packages for WebOne 0.10.0 was removed because WebOne used configuration file in installation directory, which is not a good practice in *nix. Version 0.10.1 has fixed this architecture mistake.