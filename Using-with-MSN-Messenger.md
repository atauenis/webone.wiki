The **MSN Messenger** (also known as **Windows Live Messenger** and **.NET Messenger Service**) is an instant messaging service created by Microsoft in 1999. It was the most used IM service in some countries in 2000s, but in 2010s lost its popularity, and in 2017 all servers were shut down.

Nowadays there are a few alternate servers for Windows Live Messenger, allowing to chat using old MSN clients. WebOne Proxy Server can be used to redirect traffic from Messenger application to alternate servers.

## Alternate servers

* The most well-done alternate server is **[Escargot](https://escargot.chat/)**. It is made by a group of developers, and supporting most of MSN Messenger features via almost all versions of client application. The daily contingent of users is near 1000 persons connected. WebOne 0.16.1 and up by default will connect Messenger client applications to Escargot servers.
* Another alternate server is **[OMessenger](https://www.omsgr.com/)**. It have less support for client application versions, and is less popular.

WebOne is not affiliated with owners of any of these services in any kind.

## How to connect to Escargot
To use Windows Live Messenger application for chat with other people using Escargot server, all is included in WebOne. Just set your WebOne proxy server IP address in Windows Internet Properties control panel. Or set in MSN Messenger settings window.

At moment of write of this article, only a valid e-mail address is required to [create](https://escargot.chat/register/) a Escargot account. After register you'll get an equivalent of ".NET Passport" in `user@escargot.chat` username format.

Escargot project supports both original Windows Live Messenger client application and own patched editions. Patched versions are working even without proxy server(s) or any reconfiguration out of box, and original versions are requiring some operations to connect. MSN Messenger and Windows Messenger up to version 4.6 are requiring a registry edit (or a proxy), and unpatched versions 4.7 and up will work only via proxy.

### Supported clients
|Version|Status|
|-------|------|
|MSN Messenger 1.0|✔️ Supported. For compatibility, `@hotmail.com` is equivalent to `@escargot.chat`. Also you may specify separate password, as MSN 1 protocol is less secure.|
|MSN Messenger 2.x|✔️ Supported|
|MSN Messenger 3.x|✔️ Supported|
|MSN Messenger 4.x|✔️ Supported. Recommended for Windows 98/ME/2000 clients.|
|Windows Messenger 4.x|✔️ Supported|
|Windows Messenger 4.7|✔️ Supported ¹|
|Windows Messenger 5.x|✔️ Supported ¹|
|MSN Messenger 5.x|✔️ Supported ¹|
|MSN Messenger 6.x|✔️ Supported ¹|
|MSN Messenger 7.x|✔️ Supported.¹ MSN 7 supports receiving offline messages (OIMs), but can't send them to others. |
|MSN Messenger 7.5|✔️ Supported ¹|
|Windows Live Messenger 8.1|✔️ Supported ¹|
|Windows Live Messenger 8.5/2008|✔️ Supported ¹|
|Windows Live Messenger 2009|✔️ Supported ¹|
|Windows Live Messenger 2011|❌  Not yet|
|Windows Live Messenger 2012|❌ Not yet|
|Messaging (Win8)|❌ Not yet|
|Microsoft Skype|❌ Not yet|

1. Messenger versions 4.7 and up are requiring Windows XP SP3 or up to successful connect due to limitations of SSL/TLS features of WebOne. This is related to both original and patched editions (patched editions also won't run on anything earlier than XP SP2).

1. Messenger versions 4.7 and up are ignoring own HTTP proxy setting, and needs to set WebOne proxy in Internet Properties control panel (MSIE options). Just setting HTTP proxy in Messenger options is not enough due to some bug of the application. Or use Escargot patched versions where the bug is fixed.

1. Apps from Windows Live Essentials 2009, such as Photo Gallery, will also successfully log on using Escargot credentials. But none of Internet features, except nice avatar icon at the toolbar, will work. At this moment Escargot does not providing support for photo or video sharing.

1. There is no support for Pocket MSN at this moment due to lack of SHA256 certificates support in Windows Mobile / Pocket PC.

1. MSN Messenger for Mac _probably_ would work, but haven't tested at this moment.

## How to connect to OMessenger
This section to be written.

To allow connecting MSN Messenger clients to OMessenger server, remove or rename `escargot.conf` file in WebOne installation directory or `/etc/webone.conf.d/`. Then reconfigure using latest manuals for OMessenger.