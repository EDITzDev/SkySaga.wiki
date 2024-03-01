The client has a built in variable system, see [full list](Client-Variables).

There are two ways the client processes the variables.

### Method 1
Setting variables using command-line arguments.
> Launch.bat
> ```bash
> SkySaga.exe ws_host="localhost" ws_port=5164 allowim=1 devimip="localhost" manport=5164 multiApp=1 useAnalytics=0
> ```

### Method 2
Setting variables using command-line arguments and a file.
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