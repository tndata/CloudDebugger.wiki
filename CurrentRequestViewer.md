# HTTP(s) Request Viewer

## Overview
This tool provides detailed insights into the current HTTP(s) request.

## Purpose
The tool enables you to examine various details about the current request, including HTTPS information and request headers. In some cases, Azure may append its own headers to incoming requests. This viewer allows you to investigate and explore those additional headers to better understand what has been added.


# Raw Request details
Besides displaying the request details, it also captures and displays details about the raw request as it was received by ASP.NET Core. Some middleware modules including the Forwarded Header middleware might modify the incoming request and  this tool tries to display the request before and after these modifications.

# Implementation
The tool depends on a custom middleware module named RawRequestCaptureMiddleware that captures the request early in the pipeline and stores the data in the HttpContext.Items collection. 







