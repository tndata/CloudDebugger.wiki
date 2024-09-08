# Redis Explorer

## Summary
This tool allows you to read and write keys to a Redis instance. It supports both Managed Identity and the use of an access key to authenticate.

## How to use using the access key
1. Create an instance of **Azure Cache for Redis**
   * Choose the **Basic Cache SKU** and the smallest cache size to save cost.
   * Under advanced, enable **Access Keys Authentication.**
2. After creation, navigate to **Settings -> Authentication -> Access key** and copy the **Primary connection string** to a text editor. 



## How to use using managed identity
1. Create an instance of Azure Cache for Redis
  * Choose the **Basic Cache SKU** and the smallest cache size to save cost.
  * Under advanced, enable **Microsoft Entra Authentication.**
2. After creation, navigate to **Settings -> Authentication**.

