# App Services tools

## Overview
This tool provides tools for Azure App Services.




### Show the file system
This tool will show the content of the most essential directories in an App Service, including:
* Home directory
* Temp directory
* Application Directory

This is useful for exploring what is stored on the file system.

### Local cache
This tool will display details about the App Services Local Cache feature, if it is enabled or not. It will display the content of these environment variables:
* WEBSITE_LOCALCACHE_ENABLED
* WEBSITE_LOCALCACHE_READY
* WEBSITE_LOCAL_CACHE_OPTION
* WEBSITE_LOCAL_CACHE_SIZEINMB
* WEBSITE_LOCAL_CACHE_READWRITE_OPTION

To enable the cache, set the environment variable WEBSITE_LOCAL_CACHE_OPTION=Always. Important: This feature is only available for non-container-based Apps.


For more details about the local cache, visit: [Azure App Services Local Cache Overview](https://learn.microsoft.com/en-us/azure/app-service/overview-local-cache)



