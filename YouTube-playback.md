WebOne have some support for playback YouTube videos on older PCs.

# Prerequisites
YouTube video downloading feature requires Youtube-dl and FFmpeg programs.

* On Linux when installing WebOne from **deb** package, `ffmpeg` and `youtube-dl` are recommended packages, and are installing automatically except if WebOne is installed with `--no-install-recommends` argument.
* On Linux when installing WebOne from **rpm** package, install `ffmpeg` and `youtube-dl` packages manually.
* On Windows, get them here: [youtube-dl.exe](https://github.com/ytdl-org/youtube-dl/releases), [ffmpeg.exe](https://www.ffmpeg.org/download.html#build-windows). Or use `Full` and `Full Self-Contained` builds of WebOne, as they're containing all this.
* On macOS, get them here: [Youtube-dl](https://github.com/ytdl-org/youtube-dl/releases), [FFmpeg](https://www.ffmpeg.org/download.html#build-mac).

# Playback via Retro Online Video Player
This feature is new to WebOne 0.15.0 release. You can open http://proxy:port/!player/ page and watch videos through a web browser. This allows playing YouTube videos (but not live streams) even on slow PCs which accepts only MPEG or similar codecs. The toolbar on the page operates video options.

![YouTubeWO015](https://user-images.githubusercontent.com/4800266/216696802-eadd831a-5f4e-4b1c-824a-7d9a3ba12091.png)

- **Video**: URL of the video. YouTube is not only service supported, you may try some other popular sites too.
- **Format**: Container for the video. It must be supported by media player, used to play the video. In "Embed" mode the player is selecting automatically.
- **Video options**: Codec and resolution for video. See notes below. The optimal choose rely on system performance and installed set of codecs.
- **Audio options**: Codec and stereo/mono switch for audio. Monophonic videos plays on weaker systems smoothly.
- **Mode**: Select here the way how to display the video.
  - **Embed**
    - Let's browser select how to display the content.
    - Supported by almost all browsers for **AVI, ASF, MPEG TS, Flash** content types.
  - **WMP**
    - Use Windows Media Player 6.4/7/8/9/10/11 plug-in for playback. Compatible with either Microsoft Internet Explorer and Mozilla (with WMP NPAPI plug-in installed).
    - It's a good idea to have K-Lite Codec Pack been installed, as it installs full support for almost all codecs even with video card acceleration (DXVA).
  - **VLC**
    - Use VLC Media Player plug-in for playback. The plug-in supports many formats and containers, but is slow and have no playback controls at all. Last is limitation of VLC.
    - Cross-platform.
  - **WinMedia**
    - Internet Explorer only. Use Windows Media Player Control to play the video. Requires Windows Media Player 8 or newer and MSIE.
  - **NetShow**
    - Internet Explorer only. This is same as WinMedia, but intended for older versions of the control. The support includes even NetShow 2.x and Windows Media Player 6.0. However, on systems with WMP 9 and newer, doesn't work.
    - Limitations: consider use **ASF** format.
    - Limitations: Old versions of Microsoft NetShow Player don't display controls by default (this can be changed by right click on player box).
  - **DynImg**
    - Internet Explorer only. Experimental support for MSIE's [Dynamic Images](https://web.archive.org/web/19990117015933/http://www.microsoft.com/devonly/tech/amov1doc/amsdk008.htm). Requires at least Internet Explorer 2.0 up to 6.0. Seems that requires some MCI ActiveMovie codecs installed on the system (not newer DirectShow).
    - Limitations: video format must be **AVI**. Which codecs are supported is unknown. Untested well.
  - **HTML5**
    - This is better for browsers from 2010 and newer. Use the built-in video player in your web browser (Firefox 3.5+, Opera 11.5+, Safari 4.0+, Chrome 4+, Internet Explorer 9+).
    - Limitations: only **Ogg** and **WebM** formats are supported.
  - **Link**
    - Get a direct link to converted video. This is useful if you need to download the video file, and play it from hard disk.
  - **File**
    - Similar to **Link** mode, but automatically starts the download. Note that on video download errors you get the readable error message.

## Codec and format notes

Format |Support(default)      |Support(available)  |Notes|Best for
-------|----------------------|--------------------|-----|--------
AVI    |Embed/WMP/NS/VLC/Img  | ?                  |     |Download
MPEG1  |VLC                   |WMP 6               |     |
MPEG2  |VLC                   |WMP 6               |     |
MPEGTS |VLC/WMP 12            |WMP 9               |     |Windows Media Player 12
ASF    |Embed/WMP/NS/VLC      |all                 |     |Windows Media Player 6.x and NetShow Player
Ogg    |HTML5                 |VLC                 |Supports only **Theora** video and **Vorbis (stereo)** audio codecs|HTML5 playback in Firefox
WebM   |HTML5                 |VLC                 |Supports only **VP8**, **VP9** video and **Vorbis (stereo)**, **Opus** audio codecs|HTML5 playback in Chrome
Flash  |IE, Netscape, Mozilla | ?                  |Supports only **MJPEG** video and **MP3** audio codecs|Playback in Netscape 3.0/4.x, Mozilla, IE 5.0

Codec  |Support(default)      |Support(available)  |Notes|Best for
-------|----------------------|--------------------|-----|--------
MPEGs  |VLC                   |Windows Media Player|Good on slow machines|Retro PCs up to Pentium-4/AMD K8
H264   |WMP 12, VLC           |WMP                 |Good on slow machines|Retro PCs from Pentium-4 and up
H263   |NetShow, WMP, VLC     | ?                  |Support only 128x96, 176x144, 352x288, 704x576 sizes|Pre-installed on Windows 9x, NT
Video 1|NetShow, WMP, VLC     | ?                  |Support only 4:3 video format|Pre-installed on Windows 9x, NT
WMV v7 |WMP 7+, VLС           |WMP 6.x             ||Great for Windows Media Player 6
MJPEG  |VLС                   |may be WMP          ||Great for Macromedia Flash-based player

Codec  |Support(default)      |Support(available)  |Notes|Best for
-------|----------------------|--------------------|-----|--------
Vorbis |HTML5 browsers        |VLC                 |**Stereo** sound format is only supported

## Quick access
Add `&play=1` or `&dl=1` to end of the YouTube page address.

### Bookmarklet
To simplify, you may add a button on bookmark toolbar: `javascript:document.location+='&play=1'` (create a bookmark with this URL). It will help with YouTube video downloading.

# Configuring
You may add all `youtube-dl` and `ffmpeg` options as URL arguments for video download page. Default options are set in WebOne's [[configuration files|configuration file#WebVideoOptions-section]].

# Configuring
**WebOne 0.14.0 only.**
This codec converting can be configured via editing `yt.bat` batch script:
``` BAT
@youtube-dl "%1" -o - | ffmpeg -i pipe: -vcodec mpeg2video -acodec mp2 -f mpegts pipe:
```
You can change FFmpeg arguments to select container, codecs, resolution, bitrate and audio options. Also Youtube-dl can be configured to use options other than default.

## Linux & macOS notes
On GNU/Linux and Apple macOS systems, use `yt.sh` instead of `yt.bat`. Its format is similar to BAT script, but uses UNIX Shell syntax. On Linux systems it is located at `/usr/share/webone/`, on macOS it's in application directory.

# Playback via ViewTube
**Main article: [[Using with ViewTube]]**.

In 2019 I've developed a fork of sebaro's [ViewTube](http://sebaro.pro/viewtube/) user script (for Greasemonkey/Tampermonkey), which allowed viewing and downloading YouTube videos through WebOne and FFmpeg. Currently YouTube pages code has been changed, and my fork no longer works. I'm planning to update the user script when I'll have enough free time.

The original ViewTube also no longer works in Firefox 3.5/Opera 11.6 and similar browsers. So currently it is not possible to watch YouTube videos via WebOne using this user script.