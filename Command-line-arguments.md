# Syntax
```
webone [PORT] [CONFIG FILE] [--ARGUMENT 1] [--ARGUMENT 2] ... [--ARGUMENT N]
```
All arguments, including Port number and Configuration file name are optional.

# Arguments
## Port selection
`webone -p X` , `webone --port X`, `webone --http-port X`, `webone X` - override Port number set in configuration file, and run HTTP Proxy on port **`X`**.

## Configuration file selection
`webone NAME.EXT` - use **`NAME.EXT`** configuration file instead of default webone.conf (and all files in webone.conf.d or program installation directory). May be used together with other arguments, even with both port selection: `webone 8080 configa.txt`.

## Log file 
`webone -l X`, `webone --log X` - write operation log to file **`X`**. Equivalent to `LogFile` option of configuration file. To disable logging, use `webone -l no`, `webone --log no`.

## Temporary directory 
`webone -t X`, `webone --temp X` - specify a directory **`X`** for temporary files. Equivalent to `TemporaryDirectory` option of configuration file.

## Host name
`webone -h X`, `webone --host X`, `webone --hostname X` - override `DefaultHostName` setting in configuration file. May be useful with dynamic IP addresses of server and DDNS.

## Proxy authentication
`webone -a login:password`, `webone --proxy-authenticate login:password` - override or set `Authenticate` setting in configuration file. This may be used to set a dynamic password for the proxy, created from scripts. If configuration file(s) is (are) containing multiple authorization credentials, all of them will be overriden by single login:password pair set by this argument.

## Header or body dumping
`webone --dump-headers filename-%Url%-.log` or `webone --dump-requests filename-%Url%-.log` - add dumping of all headers or POST requests to a file, named through mask **`filename-%Url%-.log`** (`%Url%` will be replaced with actual URLs of that requests). See [[AddHeaderDumping|Sets of edits#addheaderdumping]] edit set rule for details and precautions.

## Daemon mode
`webone --daemon` - don't write log messages to console (STDOUT). This may be used to enlarge perfomance on high load or to prevent flooding in `/var/log/syslog` file on *nix when using systemd. All log messages will still writing to active log file. But if the log file cannot be opened for write, WebOne will report the error to console and then quit.