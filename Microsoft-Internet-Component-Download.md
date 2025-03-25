# Inspecting Microsoft Internet Component Download technology

This is a technology, used by some Microsoft software to install or update their components and plug-ins for them via Internet. It is mostly known by automatic installing of ActiveX plug-ins when opening particular web sites via Internet Explorer (from 3.0 to 11.0). Also the known scenarios are in Windows Media Player: automatic codec installation and player automatic update feature.

MSDN article: https://web.archive.org/web/20000420214227/http://msdn.microsoft.com/workshop/delivery/download/overview/entry.asp

# ActiveX installation

ActiveX Controls are loading from HTML pages via such HTML code:

```HTML
<OBJECT ID="AgentControl" width=0 height=0
CLASSID="CLSID:D45FD31B-5C6E-11D1-9EC1-00C04FD7081F"
CODEBASE="http://activex.microsoft.com/activex/controls/agent2/MSagent.exe#VERSION=2,0,0,0">
</OBJECT>
```

The `OBJECT` tag contains `CLASSID` (identifier of the ActiveX control) and `CODEBASE` (where it can be downloaded). The Class Identifier is required parameter, and Code Base is optional. If `CODEBASE` is not specified, in case of lack of required ActiveX Control only an error can be displayed \*. To solve the situation, web page author may specify the Code Base of the Control. In example above, MSIE will install Microsoft Agent from specified link. The installer also will be called even if the control is already installed, but its version older than `2.0.0.0`. So the ICD also can act as automatic update service.

Downloaded ActiveX Controls are saving in `C:\WINDOWS\Downloaded Program Files\` folder (`C:\WINNT\Downloaded Program Files\` on Windows NT 4.0 & 2000; `C:\WINDOWS\occache` or `C:\WINNT\occache` if MSIE 3.0 is used). It's possible to launch their uninstallation via this folder (there is an BHO to manipulate ActiveX components when this folder is open in Windows Explorer, available when MSIE is installed).

\* - Really, if the Code Base is not specified, MSIE will call Microsoft's simple search engine to find the code base.

## Suitable file types for codebase

ICD-distributable components [can be](https://web.archive.org/web/20000309003418/http://msdn.microsoft.com/workshop/delivery/download/overview/method.asp) distributed in these formats: .ocx, .exe (application/x-pe-win32-x86), .inf (application/x-setupscript) or .cab archive (application/x-cabinet-win32-x86) with some such content. If .cab format is used, it should contain an .inf or .xml installation script and the binary files.


## Automatic codebase search

In case of unspecified `CODEBASE` parameter, MSIE (or other software that uses ICD) is [calling](https://web.archive.org/web/20070622233548/http://msdn2.microsoft.com/en-us/library/Aa741211.aspx) to Microsoft's special search engines. They also known as "URL-to-object index server", "object store" or "Internet Explorer Component Gallery". Path to the search servers and access order are [specified](https://web.archive.org/web/20051215070627/http://support.microsoft.com/kb/323207/) via `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\CodeBaseSearchPath` registry key. Its default value is `CODEBASE;<http://activex.microsoft.com/objects/ocget.dll>;<http://codecs.microsoft.com/isapi/ocget.dll>`, meaning first try CODEBASE path specified by creator, and only in case of lack of success look via registry-specified search engines in sequiencial order. There also `http://codecs.microsoft.com:80/isapi/mpupgrade.dll` server, doing similar thing, but only for Windows Media Player 6.x (`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\MediaPlayer\PlayerUpgrade\UpgradeServer`).

**WebOne since v0.17.5 can emulate the codebase search engine. Information about the emulation will update during WebOne development.**

An request to codebase search engine looks as a `POST` HTTP request with `GUID` or `mimetype` parameter, and sometimes `version` parameter.

```
CLSID={class id}
Version=a,b,c,d
MIMETYPE=mimetype
```

If the requested component is found, the server returns the downloadable code cabinet file (.cab), setup script (.inf), or portable executable (.exe, .dll, .ocx) file, or makes a 302 redirect to it. If search is unsuccessful, server returns a 404 error. The `mimetype` parameter is used instead of `GUID` in case when it is need to view a file in MSIE.

If `version` is specified, the search engine should reply 404 in case when the specified version is equal than known latest version or newer than it. This is used to automatic update outdated components in case when they became old.

Backend part of the URL-to-object index server (`Microsoft Internet Component Download ISAPI Dll`) [has been leaked](https://web.archive.org/web/20010609131648if_/http://activex.microsoft.com:80/objects/ocget.dll) in 2001. Sadly, without its database. However, it can help with reconstruction of its algorithms. Interesting that it probably does not see into `Accept` (MIME type) and `Accept-Language` headers of HTTP request, however MSDN recommends to do this.


In March, 2025, the `http://activex.microsoft.com/objects/ocget.dll` server is replying 403 in most of cases, but sometimes replying with correct 302 redirects (sometimes to dead addresses).

# Windows Media codecs automatic installation

ICD is used to fetch decompressors (codecs) by Windows Media Player 5.2 and newer. When opening a ASF or WMV/WMA media file and some codec used in it is not installed on the machine, WMP is looking to the search engine for codebase of codec.

Many well-known codecs have own [CLSIDs](https://learn.microsoft.com/en-us/windows/win32/wmformat/media-type-identifiers). At this moment known that at least MPEG4, WMV7, WMV8 and WMA decompressors are distributed online in such way. However, ASF format supports specifying another sources for codecs.

Codecs installed in such way in some cases are appearing in `C:\WINDOWS\Downloaded Program Files\` folder as ActiveX controls.

# Active Channels software update

Active Channels with OSD data inside CDF files are working as Software Update Channels if MSIE 4/5/6 is installed. They're utilizing ICD to track and install updates.

Do not confuse with Windows Media Player automatic upgrade which is made a bit different, but in 6.0-6.4 versions is also using ICD.