# Exploring Access Token Caching

## Overview
This tool is designed to demonstrate the behavior and effects of calling `GetAccessToken` on **DefaultAzureCredentials** multiple times, under two scenarios: 
1. Reusing the same instance of **DefaultAzureCredentials**.
2. Creating a new instance for each request.

The purpose of this tool is to analyze the performance and caching implications of reusing versus recreating **DefaultAzureCredentials** in real-world applications.

## Token Caching Behavior Across Credential Types
It's important to note that the token caching behavior can vary significantly across different types of **TokenCredential** sources. For example, **ManagedIdentityCredential** typically caches tokens automatically, reusing them until they are near expiration. On the other hand, credentials like **ClientSecretCredential** or **ClientCertificateCredential** usually do not implement token caching out of the box, meaning a fresh token will be acquired with each request unless a custom caching mechanism is implemented. Similarly, **AzureCliCredential** and **InteractiveBrowserCredential** rely on external token caching, such as local storage or session-based caching.

When using **DefaultAzureCredential**, which aggregates several credential types, the underlying credential provider will determine whether token caching is enabled. Understanding these differences is essential when optimizing performance, as repeated token acquisitions from **Entra ID** can introduce unnecessary latency.

## Findings
After testing both scenarios, it becomes evident that reusing an instance of **DefaultAzureCredentials** has significant performance advantages, primarily due to the token caching mechanisms it employs.

## Conclusions
To optimize performance, it's recommended to always reuse an instance of a **TokenCredential** (such as **DefaultAzureCredentials**) whenever possible. This allows the tool to take full advantage of token caching (if supported), which minimizes the need to repeatedly request new access tokens from **Entra ID**. 

Requesting a new token each time can be time-consuming, especially when the application frequently accesses protected resources. By utilizing token caching, you reduce unnecessary network overhead and improve the responsiveness of your application, as obtaining a cached token is much faster than acquiring a new one from **Entra ID**.
