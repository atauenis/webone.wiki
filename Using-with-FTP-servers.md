Since version 0.14.0, WebOne have support to download files from FTP servers and view directory contents.

# How to use
To use FTP, open http://localhost:8080/!ftp/ in your Internet browser. This may be either an legacy browser or an modern browser (without FTP support at all). You'll see FTP client web page.

In the connection page you may specify FTP server name (e.g. `ftp.distributed.net`), user name and password (by default - anonymous access). Or an link address (URI), which is looking like `ftp://ftp.distributed.net/centos/dostools/md5sum.exe`.

![FTP](https://user-images.githubusercontent.com/4800266/210751749-fc0a16c3-9310-4bcb-ba27-530a3dd13efe.png)
![FTP 2](https://user-images.githubusercontent.com/4800266/210751799-5c37b05d-a9fd-4679-b61f-a71760915e83.png)

## Quick way 1
FTP connections can be established by opening `http://localhost:8080/!ftp/?client=-1&uri=ftp%3A%2F%2Fftp.distributed.net%2Fcentos%2Fdostools%2Fmd5sum.exe`, where `uri` argument is URL-encoded FTP file or directory address.

## Quick way 2
You may open addresses like `http://localhost:8080/ftp://ftp.mirror.anlx.net/` if your browser is configured to work via proxy.

# Notes
The FTP support is experimental, and is not always stable.

* Back/Forward/Reload buttons and multi-tab (multi-window) feature of browser does not work as expected. This is a limitation of FTP protocol. So, use only ".." link on directory listing to go to upper directory, and don't open links in new tabs (except files).
* You don't need to close connection manually. It will be closed automatically when need.
* Bookmarks do not work as URL is dynamic changing.

Known bugs (v0.14.0):
* "Quick way 2" is working only when the browser is configured to work via proxy. And sometimes breaking at all.
* FTP symbolic links are not supported (appear as files with name "old -> new").
* FTP servers, which are returning more that 1 line of status messages, in most cases, are not work with WebOne. This is a violation of FTP protocol, but is widespread.