The one of WebOne features is character encoding converting support. Currently all Internet is using UTF-8 text encoding, which is common for all languages (including emoji). But in 1990s Web browsers & Web sites were used older character sets (code pages) for each language and system. WebOne can convert UTF-8 to such code pages.

To view content in your language using a retro Web browser, you need:
1. Fonts with language support (consider use an localized OS).
2. A browser with particular code page support (or UTF-8 support).
   - For all Latin, Greek or Cyrillic languages, most browsers from 1990s have proper support.
   - Chinese/Japan/Korean and Middle-East languages are also somewhere supported.
3. Properly configured WebOne.

Hint: Microsoft Windows 3.1 "for Central and Eastern Europe", Windows 95 "Pan European" and English Windows 98/2000+ have support for Cyrillic and Eastern-Europe languages if installed with proper locale selected.

Hint: Apple MacOS 9 is providing proper multi-language support via [Language Kits](https://www.nisus.com/NisusWriter/Support/Tips/LanguageKitsOS9.php). If you still see incorrect characters, try run Language Register from Utilities folder, and register correct language for web browser application file. Also make sure that common fonts like Arial and Times New Roman are not overwritten with English-only versions (Microsoft Office 98, 2001 installers are overwriting them).

## When WebOne is converting the character encoding?
By default, WebOne is serving clients with the encoding, used on source Web server. Just not changes it. The exception is older browsers like listed below, for which it returns content in system code page:
* NCSA Mosaic (Windows): 1251-1258.
* NCSA Mosaic (Macintosh): 10000-10082.
* Netscape Navigator 3 and earlier, MS Internet Explorer 3 and earlier (Windows): 1251-1258.
* Netscape Navigator 3 and earlier, MS Internet Explorer 3 and earlier (Macintosh): 10000-10082.
* Netscape Navigator 3 and earlier (OS/2 Warp): 850/851/866/etc.
* IBM WebExplorer (OS/2 Warp Connect 3 & OS/2 Warp 4): 28591-28599 (a.k.a. ISO 8859-x).
* All MS-DOS web-browsers, like DosLynx and xChaos Arachne: 850/851/866/etc.

Microsoft Internet Explorer 4 (and newer), Netscape Communicator 4 (and newer), Mozilla, Opera, etc does support UTF-8, so they are serving with source encoding disregarding which is it.

## How to check server OS support for the language?
Open http://localhost:8080/!codepages/, and scroll to the bottom. You should see something:

![Code pages CYR](https://user-images.githubusercontent.com/4800266/225126532-da83f4f0-e67b-493c-9b7b-fca877f69d01.png)

The example is related to Russia, Ukraine, Belarus and partially Bulgaria, Serbia, North Macedonia (they also use CP1251, but not CP866).

If code page names are valid for your language, the language support is probably correct. You should be able to read web sites without code-page problems. In some cases you'll be need to manually select correct encoding via browser's menu (if automatic detection fails).

## What if I see incorrect code pages here?
This means that the server OS is incorrectly configured for locale. The most widespread situation is an unlocalized "English" configuration of system, which results in these default encodings:

![Code pages Europe](https://github.com/user-attachments/assets/bfa38f68-40e6-4417-a1f7-a81bf8ca56331)

It is valid for browsing sites on Western European languages (English, French, German, Spain, etc), and only. To add support for other languages, it's need to configure WebOne. In most cases it is enough to specify [`CodepageCulture`](https://github.com/atauenis/webone/wiki/Configuration-file#traffic-editing-options) option in `[Server]` section of configuration file. Set two-character name of language here.

Also you can override automatical-detected code page numbers. Example below is for CIS Cyrillic conditions:

```INI
[Server]
CodepageCulture=ru
CodepageANSI=1251
CodepageASCII=866
CodepageMac=10007
;or CodepageMac=10017
CodepageISO=28595
```