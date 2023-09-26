WebOne have **experimental** support for Apple macOS. If you have problems with running WebOne on macOS, first try to follow steps for manual [[Linux installation]], then if they won't help, try older versions of WebOne. The [project bug tracker](https://github.com/atauenis/webone/issues) is a good place to report about problems or errors.

See also: [[Linux installation]] | [[Windows installation]].

## Prerequisites

1. An actual installation of macOS. [Supported versions](https://github.com/dotnet/core/blob/main/release-notes/6.0/supported-os.md#macos).
    - macOS 10.14 also work without problems.
1. [Download and install the **.NET 6.0 Runtime** from Microsoft](https://dotnet.microsoft.com/download/dotnet/6.0).
    - Note: Using the Installer will simplify the macOS permissions. [Hint](https://ibb.co/XVBbYk0).
1. [Download and unzip the **WebOne for Mac**](https://github.com/atauenis/webone/releases).
    - Make sure that .NET Runtime have same architecture as WebOne (Intel Core x64 vs Apple M1 Arm64)
1. To allow picture file converting, install [**ImageMagick for Mac**](https://imagemagick.org/script/download.php#macosx).
1. To allow online video converting, install [**FFmpeg**](https://ffmpeg.org/download.html#build-mac) and [**YT-dlp**](https://github.com/yt-dlp/yt-dlp#release-files).

There are no specific requirements for clients.

## Running

1. Open a new **Terminal**.
1. Ensure the correct .NET version is installed by typing `dotnet --list-runtimes`.
    - If it returns an error or a version other than `6.0.xxx`, see the prerequisite section.
1. Change to the extracted directory.
    - Example: `cd ~/Downloads/WebOne.0.16.0.mac-intel/`
1. Execute: 
    - `./webone`
    - The first time you execute WebOne from Finder window, you're likely to get a security prompt from macOS, saying "_WebOne cannot be opened because the developer cannot be verified._" Open your **Security & Privacy** settings in the **System Preferences** and click "**Allow Anyway**". Or use Terminal.
1. Your WebOne environment is now running and ready for incoming connections.
1. To exit: `Control + C` or close Terminal tab.

To configure options (_optional_): 
1. Stop WebOne by pressing `Control + C`.
1. Create personal configuration file: `touch my.conf` (the name may be any).
   - Later you can use this file to store your WebOne settings and rules.
1. Open the created file in TextEdit or other editor.
1. [Configuration guide](https://github.com/atauenis/webone/wiki/Configuration-file).
   - Example and default configuration is in the downloaded `webone.conf`.
1. Restart WebOne.

## Autorun

_Caution: Daemon mode on macOS is currently not fully tested by developer._

There is a known way to start WebOne on system launch time:
 
1. Create `local.dotnet.webone.api.plist` in `/Library/LaunchDaemons/`:
```XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
        <key>GroupName</key>
        <string>_www</string>
        <key>InitGroups</key>
        <true/>
        <key>KeepAlive</key>
        <true/>
        <key>Label</key>
        <string>local.dotnet.webone.api</string>
        <key>ProgramArguments</key>
        <array>
                <string>/usr/local/share/dotnet/dotnet</string>
                <string>/home/USER/Downloads/WebOne.0.13.0.osx-x64/webone.dll</string>
                <string>/home/USER/Downloads/WebOne.0.13.0.osx-x64/webone.conf</string>
                <string>--daemon</string>
        </array>
        <key>RunAtLoad</key>
        <true/>
        <key>StandardErrorPath</key>
        <string>/tmp/dotnet-api-sterr.log</string>
        <key>StandardOutPath</key>
        <string>/tmp/dotnet-api-stdout.log</string>
        <key>UserName</key>
        <string>_www</string>
        <key>WorkingDirectory</key>
        <string>/home/USER/Downloads/WebOne.0.13.0.osx-x64/</string>
</dict>
</plist>
```
2. Then run `sudo launchctl -w load local.dotnet.webone.api` from the `LaunchDaemons` directory (`unload` stops it).

To view the server log, you may look in **Applications/Utilities** for the **Console** application, then select `~/Library/Logs` folder and `webone.log` file. The display is live, so it is not need to reload log to view new messages.

:heavy_check_mark: Thanks to tweedy7736 @ MacRumors for initial version of the script. [:link:](https://forums.macrumors.com/threads/webone-proxy-for-old-browsers-to-make-them-web-2-0-capable.2195386/post-28572487)