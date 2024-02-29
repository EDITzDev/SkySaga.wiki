# Launching Client
The client has a built in environment variable system, there are two ways the client processes the environment variables.

### Preferred Method

Setting environment variables using a file.
> Launch.bat
> ```bash
> SkySaga.exe envvarsfromfile=1
> ```

> autoexec.cmd
> ```ini
> auth="Test123"
> 
> ws_host="localhost"
> ws_port=5164
> 
> allowim=1
> devimip="localhost"
> manport=5164
> 
> multiApp=1
> 
> useAnalytics=0
> 
> windowtitle="SkySaga: Infinite Isles | EDITz"
> ```

### Alternative Method

Using the special separator character `•`, [see more](https://bytetool.web.app/en/ascii/code/0x95).
> Note: Using this method is tricky because the separator needs to be encoded as [Windows-1252](https://wikipedia.org/wiki/Windows-1252).

> Launch.bat
> ```bash
> SkySaga.exe ws_host="localhost"•ws_port=5164•allowim=1•devimip="localhost"•manport=5164•multiApp=1•useAnalytics=0
> ```

## Known Commands
:warning: WIP

| Variable | Alternative | Data Type | Default Value | Notes |
|:-|:-|:-|:-|:-|
| auth | | `string` | | When set the Frontend State SGLogin is used. |
