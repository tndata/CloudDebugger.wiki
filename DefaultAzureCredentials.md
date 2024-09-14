# DefaultAzureCredentials

## Overview
This tool leverages **DefaultAzureCredentials** to acquire an access token from **Entra ID**. It displays detailed internal logs and information about how the access token was acquired, providing valuable insights.

## Purpose
The tool was created to help users better understand how **DefaultAzureCredentials** operates and to assist in troubleshooting when the process fails to acquire an access token.

## Implementation. 
By default, gaining insights into how **DefaultAzureCredentials** works is challenging. To address this, we created a custom version called **MyDefaultAzureCredentials**, which includes additional mechanisms to extract crucial information about its internal workings.
