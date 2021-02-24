Cascaded Style Sheets are used to define web pages look. They replaced design-related HTML attributes for most of tags in 1996.

This page contains links to content about changes in CSS support in popular browsers.

Good article to read: https://www.smashingmagazine.com/2008/11/15-helpful-in-browser-web-development-tools/

# Microsoft Internet Explorer
This engine also used in almost all Windows applications that displaying HTML content or web pages (except alternate browsers).

## Support (partial/full):
|CSS 1.0|CSS 2.0|CSS 2.1|CSS 3|
|-------|-------|-------|-----|
|3.0/4  |4/5.0  |5.0/6  |7/11 |

Links:

1. http://msdn.microsoft.com/en-us/library/cc351024(VS.85).aspx ([archived](http://web.archive.org/web/20130110180430/http://msdn.microsoft.com/en-us/library/cc351024(VS.85).aspx) / [older archived version](http://web.archive.org/web/20080508154319/http://msdn.microsoft.com/en-us/library/cc351024(VS.85).aspx)).
2. https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/platform-apis/ms532849(v=vs.85)

IE 9/10 and early versions of IE 11 likes most of CSS3 stuff only with `-ms-` prefix. Some color-related parts of CSS3 have their analogs in IE 5.5-9 as DXImageTransform. Probably also should work in IE 4/5 too ([rtfm](https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/platform-apis/ms532847(v=vs.85)#downlevel-support-and-internet-explorer-40-filters)).

IE 4-6 have non-standard CSS implementation and needs own stylesheets, not same as for other browsers.

## Debug tools
* Internet Explorer Web Developer Toolbar (IE 6/7)
* Microsoft F12 Developer Tools (IE 8+)
* Microsoft FrontPage (on local pages) (IE 4+)
* Web Accessibility Toolbar (IE6?+)

# Netscape
## Support:
|CSS 1.0|CSS 2.0|CSS 2.1  |CSS 3|
|-------|-------|---------|-----|
|3.0    |  4.0  |(Mozilla)|(Mozilla)|

Netscape 6-9 are rebranded Mozilla Suite 0.8-1.7 or Firefox 1.0/2.0. Netscape 5.0 uses a early alpha of Mozilla Gecko, which was very limited.

## Debug tools
Only the proxy?

# Mozilla
Gecko is a engine used in Mozilla Suite, Firefox, SeaMonkey browser, Netscape Navigator 6+, Netscape Browser 8+ and many other.

## Support (partial/full):
|CSS 1.0|CSS 2.0|CSS 2.1|CSS 3|
|-------|-------|-------|-----|
|0.x    |0.x    |1.x    |1.7/?|

Most of CSS3 stuff is introduced in Gecko 1.7-1.9.2 with `-moz-` prefix. Release-by-release the amount of supported things is enlarging. Firefox 39 and later does not requires prefixes.

Information source: https://developer.mozilla.org/en-US/docs/Web/CSS

## Debug tools
* Firebug
* Web Developer toolbar
* Live HTTP Headers

# Opera
Opera from 1.0 to 12.18 used Presto rendering engine.

To be written.

Use `-o-` prefix for CSS3 stuff.

Rendering in Opera <9.5 is similar to Gecko with some hacks for IE 5.5 stylesheet support.

## Debug tools
* Opera Dragonfly. How to run after 2016 (Russian article): https://habr.com/ru/post/392947/.

# WebKit
The rendering engine is common in Apple Safari (WebKit), Google Chromium-based browsers (Blink) and Android programs with web browser control. Also used in Opera since 15th version

To be written.

Use `-webkit-` prefix for CSS3 stuff. WebKit was the engine that introduced most of CSS3 things firstest.

## Debug tools
* Web Inspector (Safari)
* Developer Tools (Chrome)