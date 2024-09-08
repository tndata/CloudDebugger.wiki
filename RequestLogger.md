# HTTP(s) Request Logger

## Overview
This tool lets you view all the requests made to the CloudDeubbugger application. This tool will not only log all the HTML page requests as well as all internal requests, including authentication, health, and other requests.



## Implementation details
To implement this, we had to do a few hacks. 
* First, we took the source code from the ASP.NET Core [Http Logging](https://github.com/dotnet/aspnetcore/tree/main/src/Middleware/HttpLogging) middleware and converted it into a custom class library. We changed the namespace to **Microsoft.AspNetCore.MyHttpLogging** to avoid any namespace collisions. 
* We added some custom code (most of it can be found in the CustomCode folder). This code logs each request received. We remember the 50 latest requests. 
* We force it to log everything to a custom **ILoggger<T>** we provide named **RequestLogger**. We can then, from the CloudDebugger, query these logs and display the log on the screen.



### Ignored requests
To avoid filling up the logs, we ignore the following requests:
* /favicon.ico
* /robots.txt
* /requestlog

We also ignore the following file extensions: .css,.js, .png, .jpg, .jpeg, .gif, .ico, .svg, .woff, .woff2, .ttf, .eot, .map

This filtering is done in the RequestLog class found in the MyHttpLogging class library.


