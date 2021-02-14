
## Prerequisites

1. Reminder: Mac OS support is still experimental.
1. A 64-bit Mac OS X installation
1. [Download and unzip the .NET 3.1 SDK from Microsoft](https://dotnet.microsoft.com/download/dotnet-core/3.1)
    - Note: Using the installer will simplify the Mac OS permissions 
1. [Download and unzip the WebOne mac runtime](https://github.com/atauenis/webone/releases)

## Running

1. Open a new Terminal 
1. Ensure the correct dotnet version is installed by typing `dotnet --version`
    - If it returns an error or a version other than `3.1.xxx`, see the prerequisite section
1. Type `dotnet ` 
    - Be sure to end with a space and do not hit "return"
1. Drag the download "WebOne.dll" executable to the terminal 
    - The completed command should look like `dotnet /Users/YourAccountName/Downloads/WebOne.0.10.5.osx-x64/WebOne.dll`
    - The first time you execute WebOne you're likely to get a security prompt from Mac OS that "WebOne cannot be opened because the developer cannot be verified." Open your "Security & Privacy" settings in the System Preferences and click "Allow Anyway". 
1. Your WebOne environment is now running; additional notes:
    - To exit: `ctrl + c`
    - [Configuration guide](https://github.com/atauenis/webone/wiki/Configuration-file)
    - Example configuration in the downloaded `/etc/WebOne/webone.conf`