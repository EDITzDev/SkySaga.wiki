The client has a built in environment variable system, there are two ways the client processes the environment variables.

### Method 1
Setting environment variables using command-line arguments.
> Launch.bat
> ```bash
> SkySaga.exe ws_host="localhost" ws_port=5164 allowim=1 devimip="localhost" manport=5164 multiApp=1 useAnalytics=0
> ```

### Method 2
Setting environment variables using command-line arguments and a file.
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

## Known Variables

> Note: Double quotes are optional but recommended for strings.

| Variable | Alternative | Data Type | Default Value | Notes |
|:-|:-|:-|:-|:-|
| auth | | `string` | | When set the Frontend State SGLogin is used. |

> :warning: Table is being worked on.