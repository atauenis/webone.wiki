The **MSN Messenger** (also known as **Windows Live Messenger** and **.NET Messenger Service**) is an instant messaging service created by Microsoft in 1999. It was the most used IM service in some countries in 2000s, but in 2010s lost its popularity, and in 2017 all servers were shut down.

Nowadays there are a few alternate servers for Windows Live Messenger, allowing to chat using old MSN clients. WebOne Proxy Server can be used to redirect traffic from Messenger application to alternate servers.

## Alternate servers

* **[Escargot](https://escargot.chat/)** is the most well-done alternate server. It is made by a group of developers, and supporting most of MSN Messenger features via almost all versions of client application. The daily contingent of users is near 1000 persons connected. WebOne 0.16.1 and up by default will connect Messenger client applications to Escargot servers.
* **[OMessenger](https://www.omsgr.com/)** is another alternate server. It have less support for client application versions, and is less popular.
* **[CrossTalk](https://crosstalk.im/)** is also an alternate server for WLM/YIM/AIM, which also supports cross-application chatting. A user on MSN Messenger can speak to someone using Yahoo! Messenger, and that same person can also be speaking to someone that's using AOL Instant Messenger. It is used by nearly 100 persons connected daily.

⚠️ WebOne is not affiliated with owners of any of these services in any kind.

## How to connect to Escargot
To use Windows Live Messenger application for chat with other people using Escargot server, all is included in WebOne. Just set your WebOne proxy server IP address in Windows Internet Properties control panel. Or set it in MSN Messenger settings window (pre-4.7 versions only).

At moment of write of this article, only a valid e-mail address is required to [create](https://escargot.chat/register/) a Escargot account. After register you'll get an equivalent of ".NET Passport" in `user@escargot.chat` username format.

### Supported clients
|Version          |Status|Protocol|Minimum OS|
|-----------------|------|--------|----------|
|MSN Messenger 1.0|🟢¹    |TCP only²|Windows 95|
|MSN Messenger 2.0|🟢     |TCP only²|Windows 95|
|MSN Messenger 3.0|🟢     |TCP only²|Windows 95 (ME)|
|MSN Messenger 3.5|✔️     |TCP,HTTP|Windows 95|
|MSN Messenger 3.6|✔️     |TCP,HTTP|Windows 95|
|MSN Messenger 4.x|✔️     |TCP,HTTP|Windows 95|
|MSN Messenger 4.7|✔️     |TCP,HTTPS³|Windows 95|
|Windows Messenger 4.0|✔️     |TCP,HTTP|Windows 95 (XP RTM)|
|Windows Messenger 4.6|✔️     |TCP,HTTP|Windows 95 (XP SP1)|
|Windows Messenger 4.7|✔️     |TCP,HTTPS³|Windows XP (XP SP2)|
|Windows Messenger 5.x|✔️     |TCP,HTTPS³|Windows XP|
|MSN Messenger 5.x|✔️     |TCP,HTTPS³|Windows 95|
|MSN Messenger 6.x|✔️     |TCP,HTTPS³|Windows 98|
|MSN Messenger 7.x|✔️     |TCP,HTTPS³|Windows 98⁴|
|MSN Messenger 7.5|✔️     |TCP,HTTPS³|Windows XP⁴|
|Windows Live Messenger 8.1|✔️     |TCP,HTTPS³|Windows XP|
|Windows Live Messenger 8.5/2008|✔️     |TCP,HTTPS³|Windows XP SP2 or Windows Vista|
|Windows Live Messenger 2009|✔️⁵     |TCP,HTTPS³|Windows XP SP3 or Windows Vista|
|Windows Live Messenger 2011|❌     |TCP,HTTPS|Windows Vista SP2 or Windows 7|
|Windows Live Messenger 2012|❌     |TCP,HTTPS|Windows 7|
|Messaging|❌     |?|Windows 8|
|Microsoft Skype 8.x|❌     |?|Windows 7 SP1|

🟢 - Supported by Escargot, but does not work via WebOne.\
✔️ - Supported by both Escargot and WebOne.\
❌ - Not supported by services.\
\
¹ - For compatibility purposes, `@hotmail.com` in usernames is equivalent to `@escargot.chat`.\
² - Early versions of MSN Messenger have no support for HTTP gateways, so they won't work via WebOne. Use [connection guide](https://escargot.chat/connect/guides/) to configure them to use Escargot via direct connection.\
³ - These versions require configuring WebOne as proxy server in Internet Properties control panel of Windows. Also they requires [[WebOne CA Root Certificate|Installing the Root Certificate]] in Windows and correct work of HTTPS protocol in MS IE browser via the proxy.\
⁴ - Have limited support for offline messages. MSN Messenger 7.5 can be started on Windows 2000 by copying the application folder from an installed copy.\
⁵ - Apps from Windows Live Essentials 2009, such as Photo Gallery, will also successfully log on using Escargot credentials. But none of Internet features, except nice avatar icon at the toolbar, will work. At this moment Escargot does not providing support for photo or video sharing.


##### Escargot Patcher and patched builds notes
Escargot project supports both original Windows Live Messenger client application and own patched editions. Patched versions are working even without proxy server(s) or any reconfiguration out of box. Original Microsoft versions are requiring some tricks to connect: Messenger up to version 4.6 are requiring a registry edit (or a proxy), and unpatched versions 4.7 and up will work only via proxy.

Patched builds are requiring at least Windows XP SP2 to launch, and at least Windows 7 SP1 to connect. WebOne can solve connection problems on XP/Vista.

##### Troubleshooting log-in failure with 80072f0d error
If you see this message (it can appear only on Messenger 4.7 and up), it means that SSL connection to log-in server cannot be established. First, try to [install the Root Certificate](https://github.com/atauenis/webone/wiki/Installing-the-Root-Certificate). If this doesn't helps, see full article about the [HTTPS and SSL](https://github.com/atauenis/webone/wiki/HTTPS-and-SSL). The main thing is that Microsoft Internet Explorer must correctly open `https://escargot.chat` link via HTTPS. Then Messenger probably should work too. If you're seeing "Internet Explorer cannot display the page" error or a certificate warning, Messenger will not work via your proxy server, it's need to reconfigure client or server (or both).

#### MSN Messenger for Mac

|Version|Status|Minimum OS|
|-------|------|----------|
|MSN Messenger 1.0|🟢 Supported by Escargot, but doesn't support HTTP proxies.⁵ ¹ For compatibility, `@hotmail.com` is equivalent to `@escargot.chat`.|MacOS 8.6|
|MSN Messenger for Mac 2.0|🟢 Supported by Escargot, but doesn't support HTTP proxies.|MacOS 8.6|
|MSN Messenger for Mac 2.1|🟢 Supported by Escargot, but doesn't support HTTP proxies.|MacOS 8.6|
|MSN Messenger for Mac 2.5.1|🟢 Supported by Escargot, but doesn't support HTTP proxies.|MacOS 9.2|
|MSN Messenger for Mac 2.5.1|🟢 Supported by Escargot, but doesn't support HTTP proxies.|MacOS X|
|MSN Messenger for Mac 3.0|🟢 Supported by Escargot, but doesn't support HTTP proxies.|MacOS X|
|MSN Messenger for Mac 3.5|Should work, but really have some troubles.|MacOS X|
|MSN Messenger for Mac 4.0|Should work, but really have some troubles.|MacOS X|
|Microsoft Messenger Mac 5.1|Should work, but really have some troubles.|MacOS X|

Some versions of MSN Messenger for Macintosh are compatible with Escargot, but do not support working via HTTP(S) Proxy Servers. They includes at least 1.0, 2.0, 2.1, 2.5, and 3.0 versions of Messenger for Mac.

It is possible to connect them to Escargot via direct Internet connection with a some MacOS system tweak:
- Download the version of MSN Messenger which you want, and run its installer.
- To make the application use the Escargot servers you have to modify the hosts file, which is not very easy in Classic MacOS. First, open SimpleText and create a text file containing the following:
  ```
  messenger.hotmail.com A 143.198.4.104
  ```
- Open the TCP/IP control panel. From the menu bar select Edit->User Mode. Select Advanced and press OK. On the control panel press the “Select Hosts File…” button on the top right. Browse and select the text file you just created.
- Congratulations, you're able to chat with everyone via ![2024-07-29_16-06-14](https://github.com/user-attachments/assets/3450f976-8d3f-4279-9231-37f46a5689e0).
- [🔗](https://wink.messengergeek.com/t/msn-messenger-2-0-on-macos-9-2/13627)

Note: MSN Messenger 1.0 uses _username@hotmail.com_ log-in names, identical to _username@escargot.chat_ in this case.

On MacOS X use `/etc/hosts` file. Hint: use `sudo /Applications/TextEdit.app/Contents/MacOS/TextEdit /etc/hosts` via Terminal to open the file for edit. Add the line to it, and save the file:
```
143.198.4.104 messenger.hotmail.com
```

The methodic said here is enough for Messenger versions that do not utilize SSL Nexus API to log-in. Nexus support were introduced in Messenger:mac 3.5. The Nexus emulation requires HTTPS Proxy support. However, at time of testing, there were found unknown problems with connections from MSN 3.5+ via WebOne. You may test a luck with trying to get it working.

#### Download the Messenger application:
* **MSN Messenger** and **Windows Live Messenger** applications, both original (compatible with WebOne & Escargot) and Escargot-patched versions, are available to download from Escargot Web Site:
  - [Windows versions](https://escargot.chat/download/msn/).
  - Patched versions are requiring Windows XP SP2 or newer to run. And on Windows 7 and up they can work without proxy.
* **MSN Messenger for Macintosh** (original, Escargot compatible) is preserved at Internet Archive Wayback Machine:
  - 1.0: [🇺🇸.bin](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/1.0/macos/en-us/MSN_Messenger_Installer.bin) [🇺🇸.hqx](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/1.0/macos/en-us/MSN_Messenger_Installer.hqx)
  - 2.0: [2.0](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/2.0/macos/en-us/macmsgs2.bin) [2.0c](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/2.0/macos/en-us/macmsgs2c.bin) [2.0r44](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/2.0/macos/en-us/messmac20r44.bin) (all English)
  - 2.1: [🇩🇪](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/2.1/macos/de/macmsgs.bin) [🇺🇸](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/2.1/macos/en-us/macmsgs.bin) [🇪🇸](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/2.1/macos/es/macmsgs.bin) [🇫🇷](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/2.1/macos/fr/macmsgs.bin) [🇯🇵](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/2.1/macos/ja/macmsgs.bin) [🇸🇪](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/install/2.1/macos/sv/macmsgs.bin)
  - 2.5.1: [🇩🇪 🇺🇸 🇪🇸 🇫🇷 🇯🇵 🇸🇪](https://web.archive.org/web/20080818141500/http://download.microsoft.com/download/c/3/0/c3060e6f-f745-4e21-842c-e1266b5362d8/macmsgs.bin) or in Microsoft Office v.X
  - 3.0: [🇺🇸](http://web.archive.org/web/0/http://download.microsoft.com:80/download/msnmessenger/Install/3.0/MacOS/EN-US/macmsgs.bin)
  - 3.5.1: [🇩🇪 🇺🇸 🇪🇸 🇫🇷 🇯🇵 🇸🇪](https://web.archive.org/web/20081210160044/http://download.microsoft.com/download/4/f/0/4f0432a1-8460-42ef-a667-bd406fc7a843/macmsgs.bin)
  - Other versions are available elsewhere. [MacTopia archive](https://web.archive.org/web/20060317163701/http://www.microsoft.com/mac/default.aspx?pid=msnmessenger).
  - Maximum supported: OS 8.6 - v2.1. OS 9.2 - v2.5. OSX 10.1.3 - v3.5. OSX 10.2.8 - v4.0. OSX 10.3 - v5.1. OSX 10.4 - v7.0. OSX 10.5 - v8.0.

### Applications that don't work:
#### Pocket MSN and mobile Windows Live Messenger
Pocket MSN Messenger (shipping with Microsoft Windows Mobile 5.0) and mobile version of Windows Live Messenger 10.6 are using a different network APIs, which is not currently supported by Escargot. However it is HTTPS based and WebOne is making a redirect of the traffic to Escargot servers, the project does not support API requests from these client applications at this moment.

## How to connect to OMessenger or CrossTalk
To allow connecting MSN Messenger clients to OMessenger or CrossTalk server, remove or clear `escargot.conf` file in WebOne installation directory or `/etc/webone.conf.d/`. Then reconfigure using latest manuals for the service.

CrossTalk project is also providing a WebOne configuration file [`crosstalk.conf`](http://storage.ugnet.gay/crosstalk-dist/client/all/patching/webone/crosstalk.conf), which is a replacement for `escargot.conf` in case of using CrossTalk.