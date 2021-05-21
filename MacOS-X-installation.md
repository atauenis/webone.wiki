WebOne has some **experimental** support for Apple macOS. The project maintainer currently have no possibility to run macOS, so all builds are untested. If you have problems with running WebOne on MacOS, first try to follow steps for [[Linux installation]], then if they won't help, try older versions of WebOne. The [project bug tracker](https://github.com/atauenis/webone/issues) is a good place to report about problems or errors.

See also: [[Linux installation]] | [[Windows installation]].

## Prerequisites

1. A 64-bit macOS installation. [Supported versions](https://github.com/dotnet/core/blob/master/release-notes/3.1/3.1-supported-os.md#macos).
1. [Download and unzip the **.NET Core 3.1 Runtime** from Microsoft](https://dotnet.microsoft.com/download/dotnet-core/3.1).
    - Note: Using the installer will simplify the Mac OS permissions .
1. [Download and unzip the WebOne for Mac](https://github.com/atauenis/webone/releases).

## Running

1. Open a new Terminal.
1. Ensure the correct dotnet version is installed by typing `dotnet --version`.
    - If it returns an error or a version other than `3.1.xxx`, see the prerequisite section.
1. Change to the extracted directory.
    - Example: `cd ~/Downloads/WebOne.0.10.5.osx-x64/`
1. Make the download executable. 
    - `chmod +x webone`
1. Execute: 
    - `./webone`
    - The first time you execute WebOne you're likely to get a security prompt from macOS that "WebOne cannot be opened because the developer cannot be verified." Open your **Security & Privacy** settings in the **System Preferences** and click "**Allow Anyway**".
1. Your WebOne environment is now running.

    Additional notes:
    - To exit: `ctrl + c`.
    - [Configuration guide](https://github.com/atauenis/webone/wiki/Configuration-file).
    - Example configuration is in the downloaded `webone.conf`.
    - Configuration files may be moved to these locations:
       - webone.conf -> /etc/webone.conf
       - codepage.conf -> /etc/webone.conf.d/codepage.conf