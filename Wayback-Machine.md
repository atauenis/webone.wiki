[Internet Archive (Archive.org)](http://archive.org) founders launched the Wayback Machine in 2001. The service enables users to see archived versions of web pages across time. The Wayback Machine lives at http://web.archive.org, so another unofficial name of it is Web Archive. Their crawler is indexing all publicly available Internet resources since 1996, making copies of the WWW on every year.

All copies are static, so server-side scripts weren't saved and only their cached outputs are available. Some client-side scripts are saved and adapted to work in Web Archive environment but many of them gets broken. However, the text and most of graphics and linked files is saved and is available to see.

## Archived copy URLs
All copies have URL in the fixed format: `https://web.archive.org/web/YYYYMMDDHHMMSS/URL`. Date-time-stamp can be shortened by removing last sections and the nearest copy will be used. In such cases Web Archive gives a 302 redirection to a URL with full timestamp. Even the current year may be used to get most latest available copy (including cases where the last copy is from 2005).

WebOne can open archived copies of pages on dead links. If this feature is enabled (via [[configuration file]]), on 404 File Not Found errors or when remote server's domain name is unresolveable WebOne tries to search requested URL in the Web Archive database. It's do via [Archive.org Availability API](https://archive.org/help/wayback_api.php). In case of availability of an archived copy, the proxy server makes a redirection to that archived copy. Then client's browser continues to work with Web Archive instead of real WWW (World Wide Wastebasket :) ). Otherwise client sees the error as is.

## Another possible URLs
Web Archive addresses can contain wildcards to get list of archived content.

To get list of all archived copies of the website, replace the timestamp with an `*`. It is some more powerful than the "timeline bar" on the top of all archived pages and is working even in that old browsers which can't display "timeline bar". Example: [`https://web.archive.org/web/*/http://google.com`](https://web.archive.org/web/*/http://google.com).

Blue links indicates successfully created copies. Orange indicates that the URL was not found at crawl time. Green indicates redirects at crawl time.

To get list of all files in directory, enter wildcard in both timestamp and address part. Example: [`https://web.archive.org/web/*/http://web.ukonline.co.uk/cliff.lawson/*`](https://web.archive.org/web/*/http://web.ukonline.co.uk/cliff.lawson/*). This might be useful for searching for binary files or for URLs with arguments (like `http://example.com/index.php?page=index&captcha=12345`). Note that date of the last copy is not meaning that the file was remover shortly after creation of the copy. This may mean that the Web Archive robot haven't downloaded this file again due to tasteless file type or another excuses.