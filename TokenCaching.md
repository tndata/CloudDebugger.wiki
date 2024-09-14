# Exploring Access Token Caching

## Overview
This tool is designed to demonstrate the behavior and effects of calling `GetAccessToken` on **DefaultAzureCredentials** multiple times, under two scenarios: 
1. Reusing the same instance of **DefaultAzureCredentials**.
2. Creating a new instance for each request. 

## Purpose
The purpose of this tool is to explore the performance and caching implications of reusing versus recreating **DefaultAzureCredentials** in real-world applications.

## Findings
After testing both scenarios, it becomes evident that reusing an instance of **DefaultAzureCredentials** has significant performance advantages, primarily due to the token caching mechanisms it employs.

## Conclusions
To optimize performance, it's recommended to always reuse an instance of a **TokenCredential** (such as **DefaultAzureCredentials**) whenever possible. This allows the tool to take full advantage of token caching (if supported), which minimizes the need to repeatedly request new access tokens from **Entra ID**. 

Requesting a new token each time can be time-consuming, especially when the application frequently accesses protected resources. By utilizing token caching, you reduce unnecessary network overhead and improve the responsiveness of your application, as obtaining a cached token is much faster than acquiring a new one from **Entra ID**.
