Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.


## ~~TODO~~ (v0.10.8):
**None**. Concentrate on 0.11 dev.


## ~~TODO~~ (v0.11.0):
**Released.**


## ~~TODO~~ (v0.11.1):
**Released.**

## TODO (v0.11.2):
* :warning: Add hints for popular error messages. Like "server not found" or SSL errors (https://github.com/atauenis/webone/issues/43#issuecomment-860034946).
* :warning: Add support for partial header editing.
* :warning: Rewrite dump save code to store both original request/response and real. Probably list of applied edit sets should be too in dump.
  - May be made equal to `?operation.RequestHeaders` && `?new StreamReader(operation.RequestStream).ReadToEnd()` in VS interpretation prompt on debug time. But it will be better if dump will show difference between sent and unpatched headers.
* :warning: fix VK log-in. https://github.com/atauenis/webone/issues/35
* :warning: fix log in onto Atari-Forum via local mode. https://github.com/atauenis/webone/issues/21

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