# HTTP(s) Request Logger

## Overview
This tool lets you view all the requests made to the CloudDeubbugger application. It logs not only HTML page requests but also internal requests, authentication, health, and other requests.

For each request, it will log the header


## Implementation details
Two parts are involved in logging the request and response details.
1. Custom HttpLogging middleware
2. Custom middleware to capture the request body

### Custom HttpLogging middleware
* First, we took the source code from the ASP.NET Core [Http Logging](https://github.com/dotnet/aspnetcore/tree/main/src/Middleware/HttpLogging) middleware and converted it into a custom class library. We changed the namespace to **Microsoft.AspNetCore.MyHttpLogging** to avoid any namespace collisions. 
* We added some custom code (most of it can be found in the CustomCode folder). This code logs each request received. We remember the 50 latest requests. 
* We force it to log everything to a custom **ILoggger<T>** we provide named **RequestLogger**. From the CloudDebugger, we can then query these logs and display the log on the screen.
* It will truncate the request and response body if the size is more than 5000 characters.

### Custom HttpLogging middleware
the UseRequsetBodyCapture custom middleware is a helper middleware that captures the raw request body and stores it in the HttpContext Items dictionary for later use in the custom HttpLogging middleware.

### Ignored requests
To avoid filling up the logs, we ignore the following requests:
* /favicon.ico
* /robots.txt
* /requestlog

We also ignore the following file extensions: .css,.js, .png, .jpg, .jpeg, .gif, .ico, .svg, .woff, .woff2, .ttf, .eot, .map

This filtering is done in the RequestLog class found in the MyHttpLogging class library.


