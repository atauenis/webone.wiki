WebOne have **experimental** support for Apple macOS. If you have problems with running WebOne on macOS, first try to follow steps for manual [[Linux installation]], then if they won't help, try older versions of WebOne. The [project bug tracker](https://github.com/atauenis/webone/issues) is a good place to report about problems or errors.

See also: [[Linux installation]] | [[Windows installation]].

## Step-by-step manual
1. Make sure that you are use an actual version of macOS. [Supported versions](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md#macos). If you have an older macOS, [rebuild](https://github.com/atauenis/webone/wiki/MacOS-X-installation/#running-on-older-macos-versions) WebOne from sources for it.
1. Download and install the [**.NET 10.0 Runtime**](https://dotnet.microsoft.com/download/dotnet/10.0) from Microsoft.
    - [Hint](https://ibb.co/XVBbYk0).
    - Or install it via Homebrew.
      ```bash
      brew tap junian/homebrew-dotnet
      brew install dotnet-sdk@10.0
      ```
    - Ensure the correct .NET version is installed by entering `dotnet --list-runtimes` in Terminal.
1. Download and unzip the [**WebOne**](https://github.com/atauenis/webone/releases/latest).
    - Make sure that .NET Runtime have same architecture as WebOne (Intel x64 vs Apple M1 Arm64)
1. To allow picture file converting, install [**ImageMagick**](https://imagemagick.org/script/download.php#macosx).
1. To allow online video converting, install [**FFmpeg**](https://ffmpeg.org/download.html#build-mac) and [**YT-dlp**](https://github.com/yt-dlp/yt-dlp#release-files).
1. Open a new **Terminal** window, and go to the downloads folder: 
   `cd ~/Downloads/WebOne.0.19.1.mac-intel/` or `cd ~/Downloads/WebOne.0.19.1.mac-m/`
1. Mark the program file as executable, remove Apple's security barriers (the application have no digital signature, so macOS 10.15+ systems probably may require applying a developer signature):
    ```
    chmod +x webone
    xattr -d com.apple.quarantine webone
    codesign --force --deep -s - ./webone
    ```
1. Execute: 
    - `./webone`
    - Note: If the first time you execute WebOne from Finder window, you're likely to get a security prompt from macOS, saying "_WebOne cannot be opened because the developer cannot be verified._" Open your **Security & Privacy** settings in the **System Preferences** and click "**Allow Anyway**".
1. Your WebOne environment is now running and ready for incoming connections.
1. To exit: `Control + C` or close Terminal tab.

To view the server log, you may look in **Applications/Utilities** for the **Console** application, then select `~/Library/Logs` folder and `webone.log` file. The display is live, so it is not need to reload log to view new messages.

### Note about SSL/TLS/HTTPS:
If you are experiencing problems with incoming HTTPS connections from retro clients, run `export OPENSSL_CONF=/Users/your-user-name-here/Downloads/WebOne.0.19.1.mac-intel/openssl_webone.cnf` in Terminal before `webone` command.

## Configuring your proxy server
1. Stop WebOne by pressing `Control + C`.
1. Create personal configuration file: `touch my.conf` (the name may be any).
   - Later you can use this file to store your WebOne settings and rules.
1. Open the created file in TextEdit or other editor.
1. [Configuration guide](https://github.com/atauenis/webone/wiki/Configuration-file).
   - Example and default configuration is in the downloaded `webone.conf`.
1. Restart WebOne.

## Autorun

There is a known way to start WebOne on system launch time: [:link:](https://forums.macrumors.com/threads/webone-proxy-for-old-browsers-to-make-them-web-2-0-capable.2195386/post-28572487)

> [!WARNING]
> That instruction is outdated. WebOne is now running via direct `webone` executable, not `dotnet webone.dll`. Also the daemon mode on macOS is currently not fully tested by developer.

## Running on older macOS versions
You may change `TargetFramework` in the `WebOne.csproj` file to `net6.0`, and compile WebOne for macOS 10.14+ using `build.sh` and [.NET 6.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/6.0). Note that such builds are not officially supported, but are working. The .NET documentation says that the sixth SDK requires macOS 10.15, really it is working on macOS 10.14 too (WebOne 0.17.6 confirms this - it is last .NET6-based official release). And for macOS 12.0 consider use .NET SDK 8.0.