Ideas and plans for future versions.

Implementation status shown here may be outdated. See Git [commit log](https://github.com/atauenis/webone/commits/master) in **master** branch since last tag (stable release) for actual information.

This list is for anyone who want to contribute some code or help in debugging. To ask questions about future features, use [Discussions](https://github.com/atauenis/webone/discussions). Talk is open. If you want to help development, it is great. :+1:


## TODO (v0.13):
:heavy_check_mark: **RELEASED.**
* :heavy_check_mark: Added auto-detection of proxy server IP even if it is not set in `DefaultHostName`.
  - :warning: Test PAC, local mode! Probably, need to check over NAT too.
    - :heavy_check_mark: :lady_beetle: ~Firefox 3.6 connects over IPv6, but don't accepting IPv6 in PAC!~ :heavy_check_mark: Fixed - using old DefaultHostName when connect via IPv6.
  - :memo: Remove from wiki notification for Linux users. Now WebOne is working correctly even when `DefaultHostName` is not set. Except systems with public DNS name (they [have](https://github.com/atauenis/webone/wiki/Configuration-file#hostnames-section) solution).
  - :heavy_check_mark: Update readme.md!
* :heavy_check_mark: Added support to using values of HTTP headers in [[edit sets|Sets of Edits]]. Use `%Request.User-Agent%`, `%Response.Location%`, `%Response.HttpStatusCode%` and similar in redirect rules or content find/replace rules. This probably can be useful for reanimating some dead HTTP-based protocols in future.
  - :heavy_check_mark: Update wiki.
* :heavy_check_mark: Added support for cascaded proxies. Now WebOne also can work over other proxies.
  - :memo: Update wiki.
  - ~~Set .NET SocketsHttpHandler.Proxy options manually via webone.conf. They are override system MSIE options.~~
  - ~~MSDN: [1](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.socketshttphandler.proxy?view=net-6.0), [2](https://learn.microsoft.com/en-us/dotnet/api/system.net.webproxy?view=net-6.0).~~
* :heavy_check_mark: Added support for forwarding traffic from MSIE 8/9/11 and early MS Edge on the local machine too. Set `UpperProxy=no` in WebOne configuration, and then connection through `localhost:8080` proxy in Windows Internet Control Panel (IE Settings).
   - :memo: Must be in FAQ:
     ```
     The requested server or page is not found and a Web Archive error occured.
     The proxy tunnel request to proxy 'http://localhost:8080/' failed with status code '400'."
     ```
     This appears when loop connection due to `UpperProxy=no` in webone.conf is forget.

* :heavy_check_mark: : Custom PAC or ability to configure PAC with proxy bypassing on some sites.
* :heavy_check_mark: Fixed "guru meditation" on some connection timeouts. ~~Catch exception on timeouts:~~
```
27.11.2022 21:36:10.618+500248243	 ============GURU MEDITATION:
System.Threading.Tasks.TaskCanceledException: The request was canceled due to the configured HttpClient.Timeout of 100 seconds elapsing.
 ---> System.TimeoutException: A task was canceled.
 ---> System.Threading.Tasks.TaskCanceledException: A task was canceled.
   at ...
   at System.Net.Http.HttpClient.Send(HttpRequestMessage request, HttpCompletionOption completionOption, CancellationToken cancellationToken)
   at WebOne.HttpOperation.SendRequest()
   at WebOne.Transit.SendRequest(HttpOperation HTTPO)
   at WebOne.Transit..ctor(HttpListenerRequest ClientRequest, HttpListenerResponse ClientResponse, LogWriter Log)
```
* ~~:grey_question:  Add `Access-Control-Allow-Origin` everywhere it is need by browsers from 2010s (to completely bypass CORS).~~
* ~~:clock3: Probably fix some bugs from Issues tracker. :)~~

## TODO (v0.14?):
* :clock3: Ability to set HTTP requests version: auto/1.0/1.1/2.0. It's a time to fully implement HTTP/2. :)
* :clock3: Add ability to set custom arguments for converters.
  - May be run via urls like `http://proxyhost:8080/!ytdl?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DsSylIVfeRA8&vcodec=mp2&acodec=mp3`?
* :clock3: Web-FTP client (to read FTP directories and download files from FTP via browsers without FTP support, like MSIE 1.x and Firefox 88+).
  - Think about support for re-using its backend later for full FTP proxy (PASV->PORT) mode? Always need to write it from scratch (Microsoft FtpWebClient is deprecated).

## TODO (v0.15? / v0.16?):
Very long list, will be split because implementation will take a lot of time.
* Custom error and status page support.
* :grey_question: Add support for patching HTTP headers: `Request.Cookie.Replace="Tchaikovsky","Rammstein"` & `Response.Set-Cookie.Replace="classic","rock"`?
* :grey_question: Add support for creating variables. So this will be useful to save videos from yt.bat with right `Content-Disposition` header:
  ```INI
  [Edit:^(http://www\.|http://)youtube.com/watch?v=(.*)]
  AddConvert=yt.bat
  Response.Content-Type=video/MP2T
  Response.Content-Disposition=attachment; filename="%URL.$2%.M2TS"
* :grey_question: AdBlock Plus rule import support (https://github.com/atauenis/webone/issues/34)
* Allow some scripting in Edit Sets.
* Rewrite dump save code to store both original request/response and real. Probably list of applied edit sets should be too in dump.
  - May be made equal to `?operation.RequestHeaders` && `?new StreamReader(operation.RequestStream).ReadToEnd()` in VS interpretation prompt on debug time. But it will be better if dump will show difference between sent and unpatched headers.
* Some web-GUI for configuring? At least for Web Archive options (or not only).
* :grey_question: Cookie storage for browsers without cookie support. E.g. store cookies on proxy side for each client.
* Docker package? If I'll be success in testing it on Linux test machine.
* Web-FTP client (to read FTP directories and download files from FTP via browsers without FTP support, like MSIE 1.x and Firefox 88+).
  - Think about support for re-using its backend later for full FTP proxy (PASV->PORT) mode? Always need to write it from scratch (Microsoft FtpWebClient is deprecated).
* Add HTML/CSS cleanup support for simplifying pages for very slow PCs (or with small RAM).
* Custom error and status page support.
* Custom PAC or ability to configure PAC with proxy bypassing on some sites.
* Add ability to set custom arguments for converters.
  - May be run via urls like `http://proxyhost:8080/!ytdl?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DsSylIVfeRA8&vcodec=mp2&acodec=mp3`?
* :grey_question: Add new easier syntax for setting headers:
  ```INI
  [Edit:http://example.com]
  Request.upgrade-insecure-requests=1
  Response.Access-Control-Allow-Origin=http://%UrlDomain%
  ```

## TODO (v??.??):
* Docker package
* HTTPS/TLS proxy mode a-la https://github.com/wheever/ProxHTTPSProxyMII & https://bitbucket.org/ValdikSS/oldssl-proxy
* GUI?
* macOS package
* Android version
* Other protocol support: POP3, SMTP, IMAP, FTP, GOPHER, MSN, ICQ, etc (fantasies :) )
* Alternative HTTP server code which will support connecting clients w/o `Host:` header and proxy support. See WebOne 0.1-0.8 code for ideas?