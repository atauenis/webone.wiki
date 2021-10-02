Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.


## ~~TODO~~ (v0.10.8):
**None**. Concentrate on 0.11 dev.


## ~~TODO~~ (v0.11.0):
**Released.**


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
* :heavy_check_mark:  Rewrite processing of %masks% everywhere. Probably a common function should be made instead of multiple similar functions in may places.
* :heavy_check_mark: Verify work on clean Debian 11, Ubuntu 21.04! It will be great if build also will be tested. I'm see that Git is ignoring filename case because commits are uploading from Windows. **Done - all okay, `dotnet` is case-insensitive.**
* :heavy_check_mark: ~~**Check work of %URL% mask together with RegExp groups in AddRedirect/AddInternalRedirect. There may be a regression bug.**~~ Yes, there was a bug, fixed.
* :heavy_check_mark: Replace dead pages -> web.archive.org redirection method from 302 to InternalRedirect. https://github.com/atauenis/webone/issues/48
* :heavy_check_mark: Pages from Internet Archive are now displaying without Archive.org's toolbar, which don't work in old browsers and only issuing JScript errors.
* :heavy_check_mark: fix VOGONS log-in. https://github.com/atauenis/webone/issues/35


## TODO (v0.11.2?):
* :warning: Add hints for popular error messages. Like "server not found" or SSL errors (https://github.com/atauenis/webone/issues/43#issuecomment-860034946).
* Add support for partial header editing.
* Rewrite dump save code to store both original request/response and real. Probably list of applied edit sets should be too in dump.
  - May be made equal to `?operation.RequestHeaders` && `?new StreamReader(operation.RequestStream).ReadToEnd()` in VS interpretation prompt on debug time. But it will be better if dump will show difference between sent and unpatched headers.
* fix VK log-in. https://github.com/atauenis/webone/issues/35
* fix log in onto Atari-Forum via local mode. https://github.com/atauenis/webone/issues/21

Last 2 bugs listed are currently too difficult for me (@atauenis). **Help wanted.**

## TODO (v0.12?):
* switch to .NET 6.0 LTS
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
* Cookie storage simulation for browsers without cookie support. E.g. add received cookies to all URLs as argument and resend them as headers when clicked.

## TODO (v??.??):
* Keep-Alive connection support
* Docker package
* HTTPS/TLS proxy mode a-la https://github.com/wheever/ProxHTTPSProxyMII
* GUI?
* macOS package
* Android version