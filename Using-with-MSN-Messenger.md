The **MSN Messenger** (also known as **Windows Live Messenger** and **.NET Messenger Service**) is an instant messaging service created by Microsoft in 1999. It was the most used IM service in some countries in 2000s, but in 2010s lost its popularity, and in 2017 all servers were shut down.

Nowadays there is a few alternate servers for Windows Live Messenger, allowing to chat using old MSN clients. They are not related to MSN, and requiring reconfiguring of client side (or client's local network) and use of separate user account (not related to .NET Passport/Live ID/Microsoft Account). WebOne Proxy Server can be used to redirect traffic from Messenger application to alternate servers.

## Alternate servers

* The most well-done alternate server is **[Escargot](https://escargot.chat/)**. It is made by a group of developers, and supporting most of MSN Messenger features via almost all versions of Messenger client application. The daily contingent of users is near 1000 persons connected.
* Another alternate server is **[OMessenger](https://www.omsgr.com/)**. It have less support for client application versions, and is less popular.

## How to connect to Escargot
To use Windows Live Messenger application for chat with other people using Escargot server, there is a configuration file included in WebOne. The configuration is disabled by default, but it is not a difficult to rename **`escargot.conf.example`** file to **`escargot.conf`**. It is located in same folder with WebOne on Windows/macOS or in **`/etc/webone.conf.d/`** directory on Linux. Then restart your WebOne server.

At this moment, only a valid e-mail address is required to [create](https://escargot.chat/register/) a Escargot account. Then you'll get an equivalent of ".NET Passport" in `user@escargot.chat` username format.

Escargot project supports both original Windows Live Messenger client applications (with a Windows registry edit or a MITM proxy server to redirect the traffic to Escargot servers instead of original) and patched editions (MSN Messenger 5.0+ requiring this because they are ignoring the registry edit and still trying to connect to servers, hardcoded in EXE file).

### Supported clients
1. All patched versions are working through both a direct Internet connection and a WebOne proxy.
1. Most of original versions can work via WebOne as it includes proper redirect, but some versions are still requiring Escargot's EXE file patch for unknown reasons (original editions does not work). They are marked with ✏️.
1. MSN/Windows Live Messenger 4.7 and up are requiring Windows XP SP3 or up to work due to limitations of SSL/TLS features of WebOne. This is related to both original and patched editions.
1. MSN/Windows Live Messenger 6.0 and up are requiring to set WebOne proxy in Internet Properties control panel (MSIE options). Just setting HTTP proxy in Messenger options is not enough due to some bug of the application.

|Version|Status|
|-------|------|
|MSN Messenger 1.0|✔️ Supported. MSN 1 do not use secure login, so Escargot provides ability to specify separate password. Also `@hotmail.com` is equivalent to `@escargot.chat` here.|
|MSN Messenger 2.x|✔️ Supported|
|MSN Messenger 3.x|✔️ Supported|
|Windows Messenger 4.0|✔️ Supported|
|Windows Messenger 4.5|✔️ Supported|
|Windows Messenger 4.6|✔️ Supported|
|Windows Messenger 4.7|✔️ Supported ✏️ |
|MSN Messenger 5.x|✔️ Supported ✏️ |
|MSN Messenger 6.x|✔️ Supported ✏️ |
|MSN Messenger 7.x|✔️ Supported. MSN 7 supports receiving offline messages (OIMs), but can't send them to others. ✏️ |
|MSN Messenger 7.5|✔️ Supported|
|Windows Live Messenger 8.1/2007|✔️ Supported|
|Windows Live Messenger 8.5/2008|✔️ Supported|
|Windows Live Messenger '09|✔️ Supported|
|Windows Live Messenger '11|❌  Not yet|
|Windows Live Messenger '12|❌ Not yet|
|Messaging (Win8)|❌ Not yet|
|Microsoft Skype|❌ Not yet|

## How to connect to OMessenger
This section to be written.