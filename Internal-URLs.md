WebOne Proxy Server also includes a small HTTP Server (running on same port as the proxy) which enables access to built-in internal pages. They are useful help for the Proxy.

This is a list of them. Some pages have multiple URLs for easier access.

## Status page
* http://localhost:8080/
* http://localhost:8080/!
* http://localhost:8080/!/

This page contains information about the server, its current load and debug information. The page look can be configured via `DisplayStatusPage` setting in webone.conf:

### `short`
A short status page, displaying only basic information. The default value for fresh installation.

### `full`
A full status page, useful for debugging and configuring purposes. It is displaying TLS client options, server aliases (all IP addresses of the machine and domain names on which WebOne should respond, including `DefaultHostName` option value), and nearly full list of all internal pages.

### `no`
Just the placeholder status page containing only WebOne version and nothing more. For those who don't want to show any other information.

###  Custom start page
It is also possible to specify any HTML file from WebOne [content directory](https://github.com/atauenis/webone/wiki/Internal-URLs/#other-content).

## FTP client
* http://localhost:8080/!ftp/

Main article: [[Using with FTP servers]]. Available since v0.14.0.

## Online video player
* http://localhost:8080/!player/

Main article: [[YouTube playback]]. Available since v0.15.0.

## Online video downloader-converter
* http://localhost:8080/!webvideo/

Backend of [[Online video player|Internal URLs#Online video player]]. Manual use parameters:

* **url** - Address of the video (e.g. https://www.youtube.com/watch?v=fPnO26CwqYU or similar)
* **f** - Target format of the file (e.g. avi)
* **vcodec** - Codec for video (e.g. mpeg4)
* **acodec** - Codec for audio (e.g. mp3)
* **content-type** - override default MIME content type for the file (optional).
* Also you can use many yt-dlp and ffmpeg options like **aspect**, **b**, **no-mark-watched** and other.
* Default parameter values are stored in configuration file.
* Available since v0.15.0.

## File format converter
* http://localhost:8080/!convert/

WebOne can launch external programs (like ImageMagick, FFmpeg, etc) to perform converting file formats. They are used to convert images (e.g. from WebP to GIF) and to convert or download videos (e.g. to watch YouTube in VLC on slow machines by [[ViewTube|Using with ViewTube]]).

Required arguments:
* **url=** - remote file URL. It will be downloaded and then converted.
* _or_ **src=** - the path to the local file which should be converted. This option may be deprecated in future releases for security purposes.

Optional arguments:
* **util=** - the converter utility which should be used. Default if omitted: `convert` (ImageMagick).
* **dest=** - destination file extension. Default if omitted: `xbm`.
* **type=** - destination file MIME content-type. Default if omitted: `image/x-xbitmap`.
* **arg=** - first argument for converter program.
* **arg2=** - second argument for converter program.

The converters are set up in [Converters](Configuration-file#converters-list) list in configuration file.

Available since v0.9.0. Since WebOne v0.16.2 the page can be disabled by `EnableManualConverting` option of configuration file.

## Image conversion test
* http://localhost:8080/!img-test/ - Available since v0.9.0.
* http://localhost:8080/!imagemagicktest.gif - Available since v0.16.2.

This page can be used to verify if the ImageMagick picture converter is working.

## Clear temporary files
* http://localhost:8080/!clear/

Some converters are producing temporary files. They are not used again at all, and can be removed by opening this page. Available since v0.9.0.

## Code page list
* http://localhost:8080/!codepages/

List of supported content encodings (code pages). The list is host OS specific, and can be viewed on this page. Main article: [[Troubleshooting language support]].

Available since v0.2.1.

## Proxy Automatic Configuration script
* http://localhost:8080/!pac/
* http://localhost:8080/auto/
* http://localhost:8080/auto
* http://localhost:8080/auto.pac
* http://localhost:8080/wpad.dat
* http://localhost:8080/wpad.da

To allow automatic configuration in browsers, WebOne hosts a [[PAC|Proxy Automatic Configuration]] script (WPAD in Microsoft terminology). WebOne also can handle bug in IE 6.0 SP2, which is looking for `wpad.da` file instead of `wpad.dat`. Available since v0.9.0.

## Robots.txt
* http://localhost:8080/robots.txt

Because the proxy also can act in "alternate mode" (used to browse the Web via browsers that don't support proxies), it is need to hide it from Web Spiders. So Google will not index your proxy if it have a public-accessible IP and someone linked it on its website.

## Root Certificate
* http://localhost:8080/!ca - default format
* http://localhost:8080/!ca/ - default format
* http://localhost:8080/weboneca.crt - default format
* http://localhost:8080/weboneca.cer - default format
* http://localhost:8080/weboneca.der - DER format (binary)
* http://localhost:8080/weboneca.pem - PEM format (BASE64-encoded)
* http://localhost:8080/weboneca.txt - PEM format (BASE64-encoded)

Main article: [[Installing the Root Certificate]].

Available since v0.16.0 (at least the `/!ca` URL; other are added in later versions).

## Redirection processor
* http://localhost:8080/!redirect/

Some web sites are handling external links via own redirection pages. These pages are designed to track user clicks, and on modern browsers are working properly (user don't easily see them). But older browsers are displaying them as blank pages or as "Redirection warning" message. WebOne can give correct redirection, and bypass such deep tracking by redirecting client via own special internal page.

Parameters:
* **OriginalString** - part of URL of original redirection page.
* **RegExMask** - regular expressions mask that detects target URL.
* **RegExGroup** - number of regular expressions mask group that contains target URL.

Available since v0.17.6.

## Other content
WebOne v0.17.0 and up is serving local files from content directory (and limited to it), like a regular HTTP/1.1 server. The directory is specified in `ContentDirectory` server configuration option, and MIME content-types are set up via `[MimeTypes]` section of configuration.

By default, the content directory is `/etc/webone.conf.d/html/` on Linux and `.\html\` on Windows.

Available since v0.17.0.

# Deprecated pages
## WebOne.conf display
* http://localhost:8080/!webone.conf/

Initially there was an idea to open a public accessible proxy server. But some people don't like this idea as they don't know server's configuration. They think that it can be configured to sniff passwords&cookies. I'm deiced to make the configuration file public accessible. This can be enabled/disabled via `AllowConfigFileDisplay` option in the webone.conf. Later, since v0.11.0 WebOne got support for multiple configuration files, which required full rewrite of code for this page, and also the page wasn't became popular. So I had removed it at all.

## Local file server
* http://localhost:8080/!file/

WebOne before v0.10.3 contained an simple file server, which allowed users to download files from the server PC. It was a security hole, and I'm deiced to remove the feature at all.

WebOne v0.17.0 and up is again serving local files from content directory (and limited to it), now like a regular HTTP/1.1 server.