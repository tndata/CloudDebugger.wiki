# Health Endpoint

## Overview
This tool exposes and health endpoint, that you can control from within this application and that in some Azure services can be monitored by the application host service (like App Services, Container Instances...)

The helth endpoint is reachable from **/health** and **/healthz**.

**What is the difference? **
* **/healthz**: The endpoint /healthz originated from Google's internal practices and was adopted by Kubernetes. The "z" at the end was used to differentiate internal health checks from those intended for external use. This naming convention helps prevent conflicts with any user-defined /health endpoints that applications might expose.

 * **/health**: This is a more general and commonly used endpoint name for health checks in web applications and services. It follows standard RESTful practices and is intuitive for both developers and system administrators.


## Purpose







## Resources
* [Health checks in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks)
* [AspNetCore.Diagnostics.HealthChecks](https://github.com/Xabaril/AspNetCore.Diagnostics.HealthChecks) This repository offers a wide collection of ASP.NET Core Health Check packages for widely used services and platforms.