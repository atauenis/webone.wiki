WebOne Proxy Server have support to download files from FTP servers and view directory contents. This is the only way to download files from FTP servers when a retro-PC is isolated from Internet (when only the proxy server have connection to both the Internet and the retro-PC). Also this enables ability to navigate over FTP servers via modern Web browsers which lacked FTP support.

# How to use
To use FTP, open http://localhost:8080/!ftp/ in your Internet browser. This may be either an legacy browser or an modern browser (without FTP support at all). You'll see FTP client web page.

In the connection page you may specify FTP server name (e.g. `ftp.distributed.net`), user name and password (by default - anonymous access). Or an link address (URI), which is looking like `ftp://ftp.distributed.net/centos/dostools/md5sum.exe`.

![FTP](https://user-images.githubusercontent.com/4800266/210751749-fc0a16c3-9310-4bcb-ba27-530a3dd13efe.png)
![FTP 2](https://user-images.githubusercontent.com/4800266/210751799-5c37b05d-a9fd-4679-b61f-a71760915e83.png)

## Quick way 1
FTP connections can be established by opening `http://localhost:8080/!ftp/?client=-1&uri=ftp%3A%2F%2Fftp.distributed.net%2Fcentos%2Fdostools%2Fmd5sum.exe`, where `uri` argument is URL-encoded FTP file or directory address.

## Quick way 2
You may open addresses like `http://localhost:8080/ftp://ftp.mirror.anlx.net/` if your browser is configured to work via proxy.

# Configure quick preview for custom file types
When attempting to open a file from FTP server, in some cases it will be displayed in the browser instead of initiating a download to disk. The supported file types include HTML, TXT, GIF, PNG files, and some other. If you want to use a browser plug-in to display a file from server, but instead you're see browser's file download dialog box, it's need to reconfigure your WebOne server.

The `[MimeTypes]` section of [[WebOne configuration|Configuration file]] contains known file extensions and their MIME content types, used to report to browser how it should parse the file (download or display). Add the extension you need and its MIME type to list (e.g. `dwg=application/acad`) and restart the proxy server. Then browser will know which plugin is need to display such files. Note that you need the particular Netscape/ActiveX plug-in to do this.

To download such file without previewing, right-click on its name, and choose "Save link as...".

# Notes
The FTP support is experimental, and is not always stable. Make sure you're running latest version of WebOne as correction updates for FTP functionality are releasing frequently.

Known bugs (v0.15.2):
* "Quick way 2" is working only when the browser is configured to work via proxy. And sometimes breaking at all.
* FTP servers, which are returning more that 1 line of status messages, in most cases, are not work with WebOne. This is a violation of FTP protocol, but is widespread.