Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.


## ~~TODO~~ (v0.10.8):
None. Concentrate on 0.11 dev.


## ~~TODO~~ (v0.11.0):
**Released.**
* :heavy_check_mark: Multiple webone.conf: `[Include:path/filename.ext]`.
* :heavy_check_mark: New configuration file parser, which will like extra spaces and tabs, and which can register any errors on every line with its number.
* :heavy_check_mark: `WebOne.dll` -> `webone.dll` (tip from VOGONS).
* :heavy_check_mark: `/etc/WebOne/webone.conf` -> `/etc/webone.conf`, `/etc/webone.conf.d/*.conf`
* :heavy_check_mark: `AddOutputEncoding`, `AddTranslit`
* :heavy_check_mark: `AuthenticateMessage`, `AuthenticateRealm` 
* :heavy_check_mark: fix 407 on PAC if proxy password is set.
* :heavy_check_mark: ~~**Regression bug.** Fix~~ Fixed `<!--Content-Security-Policy meta isn't need through WebOne-->="X-UA-Compatible" content="IE=edge">` instead of `<meta http-equiv="X-UA-Compatible" content="IE=edge">` because of bug in:
```
; Remove CSP (mostly due to 'upgrade-insecure-requests')
[Edit]
IgnoreUrl=webdav
AddFind=<meta http-equiv="Content-Security-Policy"[a-zA-Z\ 0-9\'\"\-\=\;\*\:]*>
AddReplace=<!--Content-Security-Policy meta isn't need through WebOne-->
```
* :heavy_check_mark: Add ~`AuthenticateFile=/etc/webone.conf.d/passwd` (#41) or~ multiple `Authenticate=login:password` lines in config file (better, I think, as allow multiple passwd files).
* :heavy_check_mark: Fix slow exiting by Ctrl+C or window close.
* :heavy_check_mark: Add `AddRequestHeaderFind`, `AddRequestHeaderReplace`, `AddResponseHeaderFind`, `AddResponseHeaderReplace`.
* :heavy_check_mark: Rewrite processing of Edit Set rules (from raw string processing in Transit to some object-oriented).
* :heavy_check_mark: Add username to log (if proxy is password protected).
* :heavy_check_mark: Rename deb/rpm packages: x64->amd64, arm->armhf. Need to read `dotnet-packaging` issues to find hints (someone already do this successfully AFAIR).
* :heavy_check_mark: Fix `<META CHARSET="">` on 407 pages and/or fix code page on them. Currently `AuthenticateMessage` displaying as Latin-1, but should be in a `OutputEncoding` or other what's need.
* :heavy_check_mark: Update docs at wiki!


## TODO (v0.11.1)
* :heavy_check_mark: Switch comments in webone.conf (**forgotten at v0.11.0 dev time**):
  ```
  LogFile=%SYSLOGDIR%/webone.log
  ;AppendLogFile=%SYSLOGDIR%/webone.log
  ```
* :heavy_check_mark: Fixed installation on Linux if there is no `systemd` (bug #45) and/or `killall`.
* :heavy_check_mark: Fix processing of "`~`" in paths on Linux, macOS. Should be a "home directory", not a regular character. But not on Windows!
* :heavy_check_mark: Fix or make workaround for `Cannot use log file /var/log/webone.log: Access to the path '/var/log/webone.log' is denied.` on macOS.
  - Move to `~/Library/Logs/webone.log` on OSX?
* :grey_question: Think something about `chmod +x webone` in macOS tarball. ~~Probably it is possible on build time.~~
  - May be go again to `zip` and build it directly on OSX?
* :warning: :heavy_check_mark:  **(Half done)** Rewrite processing of %masks% everywhere. Probably a common function should be made instead of multiple similar functions in may places.
* :warning: Add hints for popular error messages. Like "server not found" or SSL errors (https://github.com/atauenis/webone/issues/43#issuecomment-860034946).
* :warning: **Verify work on clean Debian 11, Ubuntu 21.04!** It will be great if build also will be tested. I'm see that Git is ignoring filename case because commits are uploading from Windows.
* :warning: **Check work of %URL% mask together with RegExp groups in AddRedirect/AddInternalRedirect. There may be a regression bug.**
* :warning: Replace dead pages -> web.archive.org redirection method from 302 to InternalRedirect. https://github.com/atauenis/webone/issues/48
* :heavy_check_mark: Pages from Internet Archive are now displaying without Archive.org's toolbar, which don't work in old browsers and only issuing JScript errors.
* :warning: fix VOGONS & VK log-in. https://github.com/atauenis/webone/issues/35
* :grey_question: fix log in onto Atari-Forum via local mode. https://github.com/atauenis/webone/issues/21

Last 2 bugs listed are currently too difficult for me (@atauenis). Help wanted.


## TODO (v0.11.2?):
* Add support for partial header editing.
* Rewrite dump save code to store both original request/response and real. Probably list of applied edit sets should be too in dump.
  - May be made equal to `?operation.RequestHeaders` && `?new StreamReader(operation.RequestStream).ReadToEnd()` in VS interpretation prompt on debug time. But it will be better if dump will show difference between sent and unpatched headers.

## TODO (v0.12?):
* switch to .NET 5.0 (6.0 LTS?)
* Add URL whitelist for limited access (https://github.com/atauenis/webone/discussions/47).
* URL banlist?
* client banlist?
* Allow some scripting in Edit Sets.
  - ```INI
    ; Idea
    [Edit:^http://example.com]
    SetCondition=EXAMPLE

    [Edit]
    OnCondition=EXAMPLE
    AddRedirect=http://foo.bar/%URL%
    ```
* AdBlock Plus rule support (#34)
* webone.conf: allow comments from "!" as in ABP syntax

## TODO (v??.??):
* Keep-Alive connection support
* Docker package
* HTTPS/TLS proxy mode a-la https://github.com/wheever/ProxHTTPSProxyMII
* GUI?
* macOS package
* Android version