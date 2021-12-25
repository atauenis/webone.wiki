Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

This list is for anyone who want to contribute some code or help in debugging. To ask questions about future features, use [Discussions](https://github.com/atauenis/webone/discussions).


## TODO (v0.11.2):
* :heavy_check_mark: DEB, RPM: Move ffmpeg from deps to recommendations.
* :heavy_check_mark: New build script with dotnet-packaging auto update.
* :heavy_check_mark: Make ARM64 builds.
* :warning: Make hints for popular network errors.
  * `Status=NameResolutionFailure` -> "Server not found. Make sure that URL is correct."
  * `Status=Timeout` -> "Timeout. Suggest try an archived version: click here (link)."
  * `Status=UnknownError && exception.message contains "SSL"` -> "TLS decoding error. Make sure that your server OS have latest updates." ([#43](https://github.com/atauenis/webone/issues/43))
  * `Status=UnknownError` -> report as is?
  * `Other errors` -> link to a FAQ? Write such FAQ or report errors as is.
  * There is some code was already written for it and worked in 0.9.3, 0.10.x. But seems that it doesn't work! **Check!**
* :warning: Fix `ShortenArchiveErrors=yes`. **No longer works!** May be new changes in web.archive.org HTML. 
  * Add other error pages, not only "Hrm. The Wayback Machine has not archived that URL.".
  * As quick code review found, implementation of this feature is ugly. Probably need to rewrite from scratch and better.
* :warning: Include edit sets for all IE4 Active Channels based on URLs from CHL??_??.CAB files from IE4 distribution.
* :grey_question: Add support for partial header editing. (maybe for 0.12?)
* :grey_question: Server hostname list (for VPS and similar proxy hosts).
* :warning: fix VK log-in. https://github.com/atauenis/webone/issues/35
* :warning: fix log in onto Atari-Forum via local mode. https://github.com/atauenis/webone/issues/21

Last 2 bugs listed are currently too difficult for me (@atauenis). **Help wanted.**

## TODO (v0.12):
* switch to .NET 6.0 LTS
  * Probably release v0.12 Beta based on .NET Core 3.1 too?
  * **Blocking**: Find how to run .NET SDK 6 in Visual Studio in Windows pre-1909!
* URL whitelist for limited access (https://github.com/atauenis/webone/discussions/47).
* URL ban list.
* client IP ban list.
* client IP white list mode.
* AdBlock Plus rule import support (https://github.com/atauenis/webone/issues/34)
* Cookie storage simulation for browsers without cookie support. E.g. add received cookies to all URLs as argument and resend them as headers when clicked.
* Allow some scripting in Edit Sets.
  - ```INI
    ; Idea
    [Edit:^http://example.com]
    SetCondition=EXAMPLE

    [Edit]
    OnCondition=EXAMPLE
    AddRedirect=http://foo.bar/%URL%
    ```
* Rewrite dump save code to store both original request/response and real. Probably list of applied edit sets should be too in dump.
  - May be made equal to `?operation.RequestHeaders` && `?new StreamReader(operation.RequestStream).ReadToEnd()` in VS interpretation prompt on debug time. But it will be better if dump will show difference between sent and unpatched headers.

## TODO (v??.??):
* Keep-Alive connection support
* Docker package
* HTTPS/TLS proxy mode a-la https://github.com/wheever/ProxHTTPSProxyMII
* GUI?
* macOS package
* Android version
* Other protocol support: POP3, SMTP, IMAP, FTP, GOPHER, etc (fantasies :) )