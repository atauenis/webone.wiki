WebOne have some support for playback YouTube videos on older PCs.

# Playback via Youtube-dl & FFmpeg
Best way if you have direct links to video (e.g. https://www.youtube.com/watch?v=xxxxxxx). This will download converted video file on attempt to open such link. This allows playing YouTube videos (but not streams) even on slow PCs which accepts only MPEG1 or similar codecs.

![](https://i.ibb.co/WnQBy6M/Youtube-DL.png)

## Prerequisites
Windows 7+, [youtube-dl.exe](https://github.com/ytdl-org/youtube-dl/releases), [ffmpeg.exe](https://www.ffmpeg.org/download.html#build-windows). All of these files are included in `Full` and `Full Self-Contained` builds of WebOne.

There are currently no support for this on Linux & macOS, but it will be added in future. You can help project by porting `yt.bat` script to bash syntax. :)

## How to enable
Find these lines in `webone.conf`, and uncomment them. Or copy them to new configuration file (say, `/etc/webone.conf.d/youtube.conf`).
``` INI
[Edit:^(http://www\.|http://)youtube.com/watch]
AddConvert=yt.bat
AddResponseHeader=Content-Type: video/x-ms-asf
```

## Configuring
This codec converting can be configured in two places:
### yt.bat configuration
The `yt.bat` script is short:
``` BAT
@youtube-dl "%1" -o - | ffmpeg -i pipe: -vcodec mpeg2video -acodec mp2 -f mpegts pipe:
```
You can change FFmpeg arguments to select container, codecs, resolution, bitrate and audio options.
### WebOne configuration
To allow the converted file be downloaded with right extension, set right MIME content type in WebOne configuration file in the section about YouTube download:
``` INI
AddResponseHeader=Content-Type: video/x-ms-asf
```
The example contains a bug. :) By default in WebOne 0.11.2 it reports that the file is Microsoft NetShow/ActiveMovie stream (ASF/ASX), however it really is a MPEG Transport Stream (TS). In WebOne 0.11.3 or 0.12 it will be corrected. However, you can fix it in any WebOne version yourself.

_Initially, WebOne 0.9 has yt.bat file, which used NetShow container by default (as it is supported by Windows Media Player 6.4). But later `yt.bat` had changed, and I've forget about `webone.conf` line. To be fixed in next WebOne version. :)_

# Playback via ViewTube
**Main article: [[Using with ViewTube]]**.

In 2019 I've developed a fork of sebaro's [ViewTube](http://sebaro.pro/viewtube/) user script (for Greasemonkey/Tampermonkey), which allowed viewing and downloading YouTube videos through WebOne and FFmpeg. Currently YouTube pages code has been changed, and my fork no longer works. I'm planning to update the user script when I'll have enough free time.

The original ViewTube also no longer works in Firefox 3.5/Opera 11.6 and similar browsers. So currently it is not possible to watch YouTube videos via WebOne using this user script.