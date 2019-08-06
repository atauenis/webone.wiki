The WebOne Proxy Server is HTTP 1.0 server that gets requests from Internet browsers, makes a new request to requested remote server (using HTTP 1.1 and all security things just like Firefox Quantum or Edge) and returns the requested content with adaptations need to show it in "elderly" browser.

The list of possible adaptations of traffic in WebOne 0.8 below. Note that the version 0.8 currently is not released and is available only as unstable code in Git repository.

## Network adaptations
All HTTP traffic from browser is sent to real HTTP and HTTPS servers. If the server can't work in insecure mode, the Proxy retries the request in HTTPS mode. But for client it continues to look like the protocol (regular HTTP 1.0) hasn't changed. So all sites being available again via insecure HTTP protocol.

## Content editing
All content that are text-based (like HTML, CSS, JS) being edited by WebOne. Binary files are transfered pass-through as is. Links to HTTPS resources are editing to HTTP, because WebOne currently cannot receive Secure requests. List of MIME types of content which should be touched by content editing is set in _TextTypes_ configuration file option.

## Codepage convertion
If _OutputEncoding_ option is set to `AsIs`, the content encoding (code page) aren't changing. Most of modern web is encoded in UTF8. But if you want to use non UTF-aware browser, WebOne can convert text content to any available encoding. Set the option to `Windows` to enable converting to system local ("ANSI") code page or enter any possible code page name here. List of available code pages can be found at http://localhost:port/!codepages/ URL. For non-English-speaking people all encodings that are for system language are underlined in the list.

All content from remote servers is downloaded by WebOne using encoding said in Content-type header or by finding Byte Order Mark. But for servers with invalid UTF-8 content you may set forced downloading using selected code page in webone.conf. _Currently it's ForceUtf8 section but probably it will be changed in later nightly builds_

## Content replacing using 302 Redirections
To replace some linked content on pages or to use archived copy of some URLs instead of real web it is possible to use FixableURL sections of config file.

## Automatic loading of archived copy of dead sites
In case of unavailability of the site due to content removal (on Server Not Found or 404 errors), WebOne tries to get the content from [Internet Archive Wayback Machine](http://web.archive.org/). If there are chances to see something, browser gets a redirection to archived copy. This behavior may be enabled or disabled via _SearchInArchive_ option.

Older browsers cannot correctly display "Wayback Machine doesn't have that page archived" messages from Internet Archive. For them there are possibility to replace the message with built into WebOne. To disable 404 message replacing, unset _ShortenArchiveErrors_ option.

## Currently not implemented features
* Content editing using external samples. Just like "find & replace" feature of any text editor.
* Picture file converting and compressing (i.e. replacing any PNGs with GIFs and recompressing all large JPEGs for very slow computers).

They are planned to future releases.