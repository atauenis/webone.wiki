Different browsers have different possibilities. Browsers from last years (like Firefox 12) requiring less patches on traffic to display content, older browsers needing more "old-school" formatted content.

There are ready to use WebOne configuration rules for particular web browsers capabilities. If your browser is not listed here, try to mix rules of near versions.

## Browser capabilities
### Netscape
Version|Year|UTF8|WebP|PNG|jQuery|Bootstrap|Notes
-------|----|----|----|---|------|---------|-----
3.0    |1996| No | No |No |  No  |    No   |Disable JavaScript at all
4.0    |1997|Yes | No |No |  No  |    No   |--//--
4.5    |1999|Yes | No |Yes|  No  |    No   |--//--
6.0    |2001|Yes | No |Yes|1.9.1 |  2.3.1  |=Mozilla 0.9
7.x    |2004|Yes | No |Yes|1.9.1 |  2.3.1  |=Mozilla 1.7
9.0    |2006|Yes | No |Yes|1.9.1 |  2.3.1  |=Firefox 2.0

### Mozilla Firefox
Version|Year|UTF8|WebP|PNG|jQuery|Bootstrap|Notes
-------|----|----|----|---|------|---------|-----
1.0    |2004|Yes | No |Yes|1.9.1 |  2.3.1  |=Mozilla 1.7
1.5/2.0|2005|Yes | No |Yes|1.9.1 |  2.3.1  |=SeaMonkey 1.x
3.x    |2008|Yes | No |Yes|1.9.1 |  2.3.1  |=SeaMonkey 2.0

For newer versions try to use other framework versions.

### Opera
Version|Year|UTF8|WebP|PNG|jQuery|Bootstrap|Notes
-------|----|----|----|---|------|---------|-----
3.62   |2000|No  | No |No |  No  |    No   |Disable JavaScript at all
9.64   |2006|Yes | No |Yes|1.9.1 |  2.3.1  |
12.02  |2012|Yes | Yes|Yes| Yes  |   Yes   |Disable HSTS at all

### DosLynx
Version|Year|UTF8|WebP|PNG|jQuery|Bootstrap|Notes
-------|----|----|----|---|------|---------|-----
0.43b  |2012| No | No |No |  No  |    No   |[Don't know Microsoft computer name](https://github.com/atauenis/webone/wiki/Typical-configurations#dont-know-microsoft-computer-name)

### Microsoft Internet Explorer
Version|Year|UTF8|WebP|PNG|jQuery|Bootstrap|Notes
-------|----|----|----|---|------|---------|-----
1.x/2.0|1995| No | No |No |  No  |    No   |Won't work with FTP with WebOne enabled
3.0    |1996| No | No |No |  No  |    No   |Disable JavaScript at all
4.0    |1997| Yes| No |Yes|  No  |    No   |Disable JavaScript at all
5.0    |1999| Yes| No |Yes|  No  |    No   |
5.5    |2000| Yes| No |Yes|1.9.1 |  2.3.1  |
6      |2001| Yes| No |Yes|1.9.1 |  2.3.1  |
7/8    |2006| Yes| No |Yes|1.9.1 |  2.3.1  |

## Available patch rules
If the browser...
### Don't know UTF-8
WebOne should convert Unicode-encoded content to older code page.
```
[Server]
OutputEncoding=Windows
```
Or set any other encoding valid for client OS: http://proxyhost/!codepages/.

### Don't know Microsoft computer name
WebOne should not use Microsoft Network computer name to call itself in traffic.
```
[Server]
DefaultHostName=192.168.1.5
```
Set `192.168.1.5` to real IP of proxy server PC.

**This rule should be always used with non Windows95+ clients, not depending on used browser.**

### Don't know WebP graphics
WebOne should convert WebP graphics to PNG or GIF (if the browser don't understand PNG format).
```
[FixableType:image/webp]
IfUrl=.*
NotUrl=webdav
Redirect=http://%Proxy%/!convert/?url=%Url%&dest=png&type=image/png
;   can be changed to GIF                        ^^^    here    ^^^
```

### Don't know PNG graphics
WebOne should convert PNG graphics to GIF.
```
[FixableType:image/png]
IfUrl=.*
NotUrl=webdav
Redirect=http://%Proxy%/!convert/?url=%Url%&dest=gif&type=image/gif
```

### Need older jQuery
WebOne should downgrade jQuery framework used on pages.
```
[FixableURL:jquery.min.js]
ValidMask=1.9.1
Redirect=http://ajax.googleapis.com/ajax/libs/jquery/1.9.1/jquery.min.js
```
Version may be changed.

### Need older Twitter-Bootstrap
WebOne should downgrade Bootstrap framework used on pages.
```
[FixableURL:bootstrap.min.js]
ValidMask=2.3.1
Redirect=http://maxcdn.bootstrapcdn.com/bootstrap/2.3.1/js/bootstrap.min.js
```
Version may be changed.