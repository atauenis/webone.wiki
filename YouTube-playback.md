WebOne have some support for playback YouTube videos on older PCs.

# Playback via Youtube-dl & FFmpeg
Best way if you have direct links to video (e.g. https://www.youtube.com/watch?v=xxxxxxx). This will download converted video file on attempt to open such link. This allows playing YouTube videos (but not live streams) even on slow PCs which accepts only MPEG or similar codecs.

![](https://i.ibb.co/WnQBy6M/Youtube-DL.png)

## Prerequisites
Windows 7+, [youtube-dl.exe](https://github.com/ytdl-org/youtube-dl/releases), [ffmpeg.exe](https://www.ffmpeg.org/download.html#build-windows). All of these files are included in `Full` and `Full Self-Contained` builds of WebOne. Also Linux & macOS may be used with their versions of this software.

## How to enable
Find these lines in `webone.conf`, and uncomment them (remove "`;`" from lines). Or copy them to new configuration file (say, `/etc/webone.conf.d/youtube.conf`).
``` INI
[Edit:^(http://www\.|http://)youtube.com/watch]
AddConvert=yt.bat
AddResponseHeader=Content-Type: video/MP2T
```

## Configuring
This codec converting can be configured via editing `yt.bat` script:
``` BAT
@youtube-dl "%1" -o - | ffmpeg -i pipe: -vcodec mpeg2video -acodec mp2 -f mpegts pipe:
```
You can change FFmpeg arguments to select container, codecs, resolution, bitrate and audio options. Also Youtube-dl can be configured to use options other than default.

## Linux & macOS notes
On GNU/Linux and Apple macOS systems, use `yt.sh` instead of `yt.bat`.

# Playback via ViewTube
**Main article: [[Using with ViewTube]]**.

In 2019 I've developed a fork of sebaro's [ViewTube](http://sebaro.pro/viewtube/) user script (for Greasemonkey/Tampermonkey), which allowed viewing and downloading YouTube videos through WebOne and FFmpeg. Currently YouTube pages code has been changed, and my fork no longer works. I'm planning to update the user script when I'll have enough free time.

The original ViewTube also no longer works in Firefox 3.5/Opera 11.6 and similar browsers. So currently it is not possible to watch YouTube videos via WebOne using this user script.