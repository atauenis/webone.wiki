Currently a lot of graphics on websites is a norm. But initial [Tim Bernes-Lee's HTML](http://info.cern.ch/hypertext/WWW/MarkUp/Tags.html) wasn't support any graphics. It was added a few months later by developers of browsers. Different browsers used different image formats, and in time the amount of formats was enlarged from single GIF in early 90's to approx. 15 formats in 2010ths.

WebOne can convert image files between most of formats, so even very old browsers now can display graphics in all modern formats.

## GIF
_Graphics Interchange Format_ (*.gif, image/gif). The current version, GIF89a, was introduced in 1989 year and was widely used on MS-DOS machines. It can store pictures with up to 256-colours and with 1-bit alpha channel (transparency). Few pictures with same size can be merged to a single GIF file to make animations.

This format is known by most of web browsers since introduction of inline pictures (`<IMG>` tag).

## XBM
_X10 BitMap_ (*.xbm, image/x‑xbitmap). It is format of pictures in UNIX X Server since mid-1980s. This format is text-based (exactly, it's a dialect of C) and can contain black&white graphics. Because most of first web browsers were developed for UNIX-class systems, XBM was first graphics format used in the WWW.

This format is also known by most of web browsers, but even on UNIX it was marked as legacy in 1989 and support for XBM was dropped in most of modern browsers.

## JPEG
_Joint Photographic Experts Group File Interchange Format_ (.jpg or .jpeg or .jpe or .jif or .jfif or .jfi, image/jpeg or image/pjpeg). The format for professional-quality photos and pictures with lossy compression. Introduced in 1992 and shortly became de-facto standard for digital photos. Initially it wasn't widely used in networks due to large file size, too big resolution and color depth. Most of personal computers at that time was not capable to work with such files with adequate performance. However, later it was adopted in WWW too.

Most of JPEG files are `baseline`, meaning that the file is loading as is from the top scan line to the bottom. After JPEG FIF became used in Internet, an extension for JFIF was introduced. Especially for WWW some files can be made `progressive`, to begin displayed in browsers after downloading of first bytes of the file (not waiting for entire file). But first browsers (like Netscape 1.0) cannot display progressive files.

## PNG
_Portable Network Graphics_ (.png, image/png). In mid-90s GIF became "default" format for images on websites and its flaws became noticeable. They are limit to 8+1 bit color and large file size. At the end of 1996 new graphics format that intended to solve GIF flaws had been introduced - it was, of course, PNG. The format supports animations like GIF, but most of browsers cannot correctly display animated PNG (APNG) images.

Support for PNG was first appear in first betas of Microsoft Internet Explorer 4.0 and Netscape 4.04. But until middle of 2000s support for PNG was buggy in most of software. Full list of browsers with PNG support can be found [here](http://www.libpng.org/pub/png/pngapbr.html).

## WebP
_Web Picture_ (.webp, image/webp). In 2010 Google developed a replacement for PNG, which the "Corporation of goodness" seemed obsolete (and not sufficiently unified with Google's WebM/VP8 video codec). Google Chrome and Opera [got](https://caniuse.com/#feat=webp) support for WebP almost immediately after introduction of the format. Android OS included this format support since Android 4.0. But support of WebP in Firefox was added only in version 65. Safari, MS IE and older versions of Edge cannot display anything in WebP. Support in Edge still remains limited.

# Convertion
WebOne since version 0.9.0 includes image file converter based on ImageMagick. It downloads original file, runs ImageMagick on it and then returns converted file to the client. The proxy server can detect attempt to download "too modern" picture by client's browser and redirect that attempt to converter.

Conversion of particular file type can be added via a new section of WebOne.conf:

``` INI
[FixableType:ORIGINAL TYPE]
; Run a online converter on files with specific content type
; IfUrl=run the converter only if file's URL matches this regexp mask
; NotUrl=don't run the converter if URL matches this mask
; Redirect=URL of online converter
IfUrl=.*
NotUrl=webdav
Redirect=http://%ProxyHost%:%ProxyPort%/!convert/?url=%URL%&dest=EXTENSION&type=TYPE
```
Where:
* *ORIGINAL TYPE* is MIME content type of original image (e.g. `image/webp`);
* *EXTENSION* is extension of destination type (e.g. `jpg`);
* *TYPE* is MIME content type of destination type (e.g. `image/jpeg`);
* *IfUrl* = RegExp mask for URLs where the conversion should do (e.g. `.*` means all URLs);
* *NotUrl* = RegExp mask for URLs where original file should be delivered (e.g. `webdav` means not touching images in all WebDAV traffic).

Hint: if converting doesn't work, try to open `http://proxyhost:port/!img-test/`. It will test possibility to run ImageMagick. On systems that can run `convert` utility from that package a wizard image should appear in the diagnostical web page. If test page displaying correctly, check your configuration file for mistakes and typos.