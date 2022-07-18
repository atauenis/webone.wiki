WebOne have some support for playback YouTube videos on older PCs.

# Playback via Youtube-dl & FFmpeg
Best way if you have direct links to video (e.g. https://www.youtube.com/watch?v=xxxxxxx). This will download converted video file on attempt to open such link. This allows playing YouTube videos (but not live streams) even on slow PCs which accepts only MPEG or similar codecs.

![](https://i.ibb.co/WnQBy6M/Youtube-DL.png)

## Prerequisites
YouTube video downloading feature requires Youtube-dl and FFmpeg programs.

* On Linux when installing WebOne from **deb** package, `ffmpeg` and `youtube-dl` are recommended packages, and are installing automatically except if WebOne is installed with `--no-install-recommends` argument.
* On Linux when installing WebOne from **rpm** package, install `ffmpeg` and `youtube-dl` packages manually.
* On Windows, get them here: [youtube-dl.exe](https://github.com/ytdl-org/youtube-dl/releases), [ffmpeg.exe](https://www.ffmpeg.org/download.html#build-windows). Or use `Full` and `Full Self-Contained` builds of WebOne, as they're containing all this.
* On macOS, get them here: [Youtube-dl](https://github.com/ytdl-org/youtube-dl/releases), [FFmpeg](https://www.ffmpeg.org/download.html#build-mac).

## How to use
Add `&dl` to end of the YouTube page address.

### Bookmarklet
To simplify, you may add a button on bookmark toolbar: `javascript:document.location+='&dl'` (create a bookmark with this URL). It will help with YouTube video downloading.

## Configuring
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